---
name: contentbox-boxlang-overview
description: "Use this skill when understanding ContentBox architecture, core modules, service layer, multi-site behavior, security foundations, and the recommended extension points for building or maintaining ContentBox solutions."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox CMS Overview (BoxLang)

ContentBox 7 is an open source, modular CMS built on ColdBox. It works as a traditional CMS (themes, widgets, admin) and as a headless CMS (REST API). ContentBox 7 runs on BoxLang only.

Core stack: ColdBox 8, bx-orm 2 (Hibernate 7), cborm, qb, cfmigrations, cbsecurity, mementifier.

ContentBox's own classes are `.cfc` files written in script `component` syntax, and its views and layouts are `.cfm` files.

## Layout

```
/                                 Host ColdBox application
├── modules/contentbox/           ContentBox core module
│   ├── ModuleConfig.cfc
│   ├── models/                   Entities and services
│   ├── widgets/                  Core widgets
│   ├── themes/default/           Default theme
│   ├── migrations/               cfmigrations schema migrations
│   └── modules/
│       ├── contentbox-admin/     Admin (entry point: cbadmin)
│       ├── contentbox-api/       REST API (contentbox-api-v1)
│       ├── contentbox-ui/        Public site
│       └── contentbox-deps/      Dependencies
└── modules_app/contentbox-custom/
    ├── _content/                 Media and site content
    ├── _modules/                 Your ContentBox modules
    ├── _themes/                  Your themes
    └── _widgets/                 Your widgets
```

Put your code in `modules_app/contentbox-custom/`. Do not edit core files.

## Setup

There is no web installer. Set ContentBox up in one of these ways:

- `contentbox-cli`: `box contentbox install` builds a new site, `box contentbox setup` sets up an existing one.
- Environment variables: set `CONTENTBOX_ADMIN_USERNAME`, `CONTENTBOX_ADMIN_EMAIL` and `CONTENTBOX_ADMIN_PASSWORD`. On start, if ContentBox is not set up yet, `SetupService` creates the administrator and default site.

`CONTENTBOX_AUTO_MIGRATE=true` runs the database migrations at startup (off by default). PostgreSQL needs a lowercase grammar for migrations: auto migrate picks it, and `contentbox install` writes `DB_GRAMMAR` for the CLI.

## Content Types

| Type | Entity | Description |
|------|--------|-------------|
| Entry | `Entry` | Blog posts, with categories and comments |
| Page | `Page` | Hierarchical pages |
| ContentStore | `ContentStore` | Reusable content blocks looked up by slug |

ContentBox is multi-site: content, menus and site settings belong to a site.

## Core Services

Models are mapped under the `@contentbox` namespace.

| Injection ID | Purpose |
|--------------|---------|
| `entryService@contentbox` | Blog entries |
| `pageService@contentbox` | Pages |
| `contentStoreService@contentbox` | ContentStore |
| `contentService@contentbox` | All content types |
| `categoryService@contentbox` | Categories |
| `menuService@contentbox` | Menus |
| `siteService@contentbox` | Sites |
| `settingService@contentbox` | Settings |
| `authorService@contentbox` | Users |
| `securityService@contentbox` | Authentication |
| `twoFactorService@contentbox` | Two-factor providers |
| `mediaService@contentbox` | Media providers |
| `widgetService@contentbox` | Widgets |
| `themeService@contentbox` | Themes |
| `moduleService@contentbox` | ContentBox modules |
| `CBHelper@contentbox` | Theme and UI helper |

## CBHelper

In themes it is available as `cb`. Elsewhere inject it.

```boxlang
property name="cb" inject="CBHelper@contentbox";

cb.site()                       // Current site entity
cb.siteName()
cb.siteRoot()

cb.getCurrentEntry()
cb.getCurrentPage()

cb.linkHome()
cb.linkBlog()
cb.linkEntry( entry )
cb.linkPage( page )
cb.linkCategory( category )
cb.linkSearch()
cb.linkRSS()

cb.themeSetting( "name", "default" )
cb.widget( "RecentEntries", {} )
cb.menu( "main" )               // Menu slug
cb.contentStore( "my-slug" )    // Rendered ContentStore content
cb.quickView( "_header" )       // Theme view
```

## Extension Points

### Widgets

Widgets extend `contentbox.models.ui.BaseWidget` and implement `renderIt()`. Core widgets are in `modules/contentbox/widgets`. A plain widget name resolves to a custom widget first, then a theme widget, then a core widget. Use `name@module` for a module widget and `~name` for a theme widget.

### Themes

A theme is a folder with a `Theme.cfc` descriptor (or `<themeName>.cfc`), plus `layouts/`, `views/` and optional `widgets/` and `modules/`. Layouts, views and widgets are discovered by the `.cfm` and `.cfc` extensions. Use `modules/contentbox/themes/default` as the reference.

### Modules

A ContentBox module lives in `modules_app/contentbox-custom/_modules/<name>/` and needs a `ModuleConfig.cfc`. Activate it in the admin module manager.

### Interception Points

- Core: `cb_onContentRendering`, `cb_onContentStoreRendering`
- Public site: `cbui_*`, for example `cbui_beforeHeadEnd`, `cbui_footer`, `cbui_onEntry`, `cbui_onPage`, `cbui_onCommentPost`
- Admin: `cbadmin_*`, see the admin extension skill

## Security

- cbsecurity firewall plus `secured` annotations on admin handlers and actions
- Role, permission group and per-user permissions
- Optional two-factor authentication, login blocker, rate limiter and server side remember me tokens

See the security and two-factor skills.

## REST API

The API is at `/cbapi/v1` and authenticates with JWT (`POST /cbapi/v1/login`). Set `JWT_SECRET`. Most content resources are nested under a site:

```
/cbapi/v1/sites/:site/entries
/cbapi/v1/sites/:site/pages
/cbapi/v1/sites/:site/contentStore
/cbapi/v1/sites/:site/categories
/cbapi/v1/sites/:site/menus
/cbapi/v1/sites
/cbapi/v1/authors
```

Some reads of entries, pages and content store are public and return only published, unexpired, unprotected content. See the headless API skill.

## Development Commands (ContentBox repository)

```bash
box run-script contentbox:install         # install dependencies
box server start                          # server-boxlang-cfml@1.json, port 8589
box run-script contentbox:migrate:create YourMigration
box run-script contentbox:migrate
box run-script contentbox:migrate:down
box run-script format
box run-script format:check

npm run dev
npm run watch
npm run prod
npm run build-dev
npm run build-prod
```

Tests run from `tests/runner.cfm` (web) and `tests/runner-api.cfm` (API). Base classes are `tests/resources/BaseTest.cfc` and `tests/resources/BaseApiTest.cfc`.

## Best Practices

1. Keep custom code in `modules_app/contentbox-custom/`
2. Extend through interception points, widgets, themes and modules
3. Change the schema only through cfmigrations
4. Declare a permission on every admin facing action

## References

- Documentation: https://contentbox.ortusbooks.com/
- Source: https://github.com/Ortus-Solutions/ContentBox
- Community: https://community.ortussolutions.com/c/communities/contentbox/15
- Issues: https://ortussolutions.atlassian.net/browse/CONTENTBOX
