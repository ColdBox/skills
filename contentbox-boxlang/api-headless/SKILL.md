---
name: contentbox-boxlang-api-headless
description: "Use this skill when using ContentBox headless: the /cbapi/v1 REST API, JWT authentication, public versus protected reads, content writes, permissions, and adding your own API endpoints."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox API and Headless Development (BoxLang)

ContentBox 7 ships a REST API at `/cbapi/v1`, secured with JWT through cbsecurity. The code is in
`modules/contentbox/modules/contentbox-api/modules/contentbox-api-v1/` (routes in `config/Router.cfc`).
Without URL rewrites, prefix URLs with `/index.cfm`.

## Configuration

- Set the `JWT_SECRET` environment variable. Without it a secret is generated, so tokens do not
  survive restarts and are not shared between servers.
- Access tokens last 60 minutes, refresh tokens 7 days (`jwt` block in `config/modules/cbsecurity.cfc`).

## Authentication

| Method and URL | Purpose |
|----------------|---------|
| `POST /cbapi/v1/login` | `username`, `password`. Returns `data.tokens` and `data.author` |
| `POST /cbapi/v1/logout` | Invalidate the current token |
| `POST /cbapi/v1/refreshToken` | New tokens, send the refresh token in `x-refresh-token` |
| `GET /cbapi/v1/whoami` | The authenticated author |

Send the access token as `Authorization: Bearer <token>` (or in the `x-auth-token` header).

Failed logins count toward the same login blocker as the admin, and a locked out login gets `429`.
An author flagged to reset their password must do so in the admin before using the API.

```js
const login = await fetch( "/cbapi/v1/login", {
	method : "POST",
	headers : { "Content-Type" : "application/json" },
	body : JSON.stringify( { username, password } )
} );
const { data } = await login.json();
const headers = { Authorization : `Bearer ${data.tokens.access_token}` };
```

## Endpoints

`:site` and `:id` accept an ID or a slug unless noted.

| URL (under `/cbapi/v1`) | Permission for writes |
|-------------------------|-----------------------|
| `/sites/:site/entries` | `ENTRIES_ADMIN` or `ENTRIES_EDITOR`; delete `ENTRIES_ADMIN` |
| `/sites/:site/pages` | `PAGES_ADMIN` or `PAGES_EDITOR`; delete `PAGES_ADMIN` |
| `/sites/:site/contentStore` | `CONTENTSTORE_ADMIN` or `CONTENTSTORE_EDITOR`; delete `CONTENTSTORE_ADMIN` |
| `/sites/:site/categories` | `CATEGORIES_ADMIN` |
| `/sites/:site/entries/:contentIdOrSlug/comments` (also under `pages`) | Any token to create; `COMMENTS_ADMIN` to update or delete |
| `/sites/:site/entries/:contentIdOrSlug/versions` (also `pages`, `contentStore`) | Content admin or editor to read; `VERSIONS_DELETE` to delete |
| `/sites/:site/menus` | `MENUS_ADMIN` (reads too) |
| `/sites/:site/relocations` | `PAGES_ADMIN` or `PAGES_EDITOR` (reads too) |
| `/content-templates` | `PAGES_ADMIN` |
| `/authors` | `AUTHOR_ADMIN` (reads too) |
| `/sites`, `/sites/:slug/settings` | `SITES_ADMIN` (reads too; settings take the slug only) |
| `/settings` | Read only, `SYSTEM_RAW_SETTINGS`; secret settings are left out |

Resources follow ColdBox REST verbs: `GET` list, `POST` create, `GET /:id` show,
`PUT`/`PATCH /:id` update, `DELETE /:id` remove. Versions have no create or update.

## Public Reads

Only these work without a token: `GET /cbapi/v1`, and list and show for entries, pages and
contentStore. Everything else needs a token.

Callers without the content type's `_ADMIN` or `_EDITOR` permission can only show content that is
published, not expired, and not password protected, on an active site. Anything else returns `404`.
Lists return only published content for every caller. Comments are visible to callers without
`COMMENTS_ADMIN` only once approved, without the commenter's email and IP.

```js
const list = await fetch( "/cbapi/v1/sites/default/entries?page=1&maxRows=10&category=news" );
const one  = await fetch( "/cbapi/v1/sites/default/entries/my-first-post" );
// Nested page slugs contain "/", so pass them as a query parameter
const page = await fetch( "/cbapi/v1/sites/default/pages?slug=products/widgets" );
```

## Query Parameters

| Parameter | Applies to |
|-----------|------------|
| `page`, `maxRows` (default 25, limit 500) | Lists |
| `sortOrder` | Lists, for example `publishedDate DESC` |
| `includes`, `excludes`, `ignoreDefaults` | Shape of the returned objects (mementifier) |
| `search`, `category`, `author` | Entries, pages, contentStore lists |
| `parent`, `slugPrefix`, `slug` | Pages, contentStore lists |
| `showInMenu` | Pages list |
| `slugSearch` | ContentStore list |

Page and contentStore lists return only root items unless you pass `parent`, `search`, `category`,
`author`, `slugPrefix` or `slugSearch`.

## Response Format

```json
{
	"error" : false,
	"messages" : [],
	"data" : [],
	"pagination" : { "totalRecords" : 42, "maxRows" : 25, "totalPages" : 2, "page" : 1, "offset" : 0 }
}
```

## Creating and Updating Content

`content` is required on create. Each save with `content` adds a new version.

```js
await fetch( "/cbapi/v1/sites/default/entries", {
	method : "POST",
	headers : { ...headers, "Content-Type" : "application/json" },
	body : JSON.stringify( {
		title : "Hello",
		slug : "hello",
		content : "<p>Body</p>",
		changelog : "First draft",
		isPublished : false,
		categories : [ "news" ], // slugs, created if missing
		customFields : [ { key : "subtitle", value : "Welcome" } ]
	} )
} );
```

## Adding Your Own Endpoints

Put them in a ContentBox custom module (`modules_app/contentbox-custom/_modules/<name>/`). The module
declares `ModuleConfig.cfc` and its own JWT firewall rule, so it behaves like the core API.

```js
// ModuleConfig.cfc
component {
	this.title      = "My API";
	this.entryPoint = "/myapi/v1";

	function configure(){
		settings = {
			cbsecurity : {
				firewall : {
					invalidAuthenticationEvent  : "contentbox-api-v1:auth.onAuthenticationFailure",
					defaultAuthenticationAction : "override",
					invalidAuthorizationEvent   : "contentbox-api-v1:auth.onAuthorizationFailure",
					defaultAuthorizationAction  : "override",
					rules     : [ { match : "event", secureList : "myapi\:.*" } ],
					validator : "JwtAuthValidator@cbSecurity"
				}
			}
		};
	}
}
```

```js
// config/Router.cfc
component {
	function configure(){
		get( "/sites/:site/latest", "latest.index" );
	}
}

// handlers/latest.cfc
component extends="coldbox.system.RestHandler" {

	property name="siteService" inject="siteService@contentbox";
	property name="entryService" inject="entryService@contentbox";

	function index( event, rc, prc ) secured="ENTRIES_ADMIN,ENTRIES_EDITOR" {
		var site    = siteService.getBySlugOrFail( rc.site );
		var results = entryService.findPublishedContent( siteID : site.getSiteID(), max : 5 );
		event.getResponse().setData(
			results.content.map( ( entry ) => entry.getMemento( profile : "response" ) )
		);
	}

}
```

The folder name (`myapi` above) is the module name used in event patterns.

For full CRUD over an ORM service, extend `contentbox-api-v1.handlers.baseHandler` (built on the
cborm resources handler), inject the service as `ormService`, and set `variables.entity` and
`variables.sortOrder`. It exposes `index`, `create`, `show`, `update` and `delete`, so put a `secured`
annotation on every action you do not mean to open to all token holders.

## Best Practices

1. Give API users only the permissions they need
2. Never ship credentials or refresh tokens in public frontend code; use public reads there
3. Add `secured` to every custom action that changes data
4. Populate from `rc` with explicit `include` lists
5. Use `event.getResponse()` so your responses match the core format
6. Serve the API over HTTPS
