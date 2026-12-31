---
name: contentbox-boxlang-multi-site
description: "Use this skill when setting up or coding against ContentBox multi-site: the Site entity, how the current site is resolved, per site content, themes, settings and menus, and creating sites."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Multi-Site Management (BoxLang)

One installation serves many sites. Entries, pages, content store items, categories, menus, content
templates and site settings belong to a site. Authors and global settings are shared.

## Site Entity

`modules/contentbox/models/system/Site.cfc`, service `siteService@contentbox`.

| Property | Notes |
|----------|-------|
| `siteID`, `slug`, `name` | `slug` is unique. The site with slug `default` is the fallback |
| `domain` | Used to build site URLs |
| `domainRegex` | Matched against the incoming full URL |
| `domainAliases` | Array of `{ domain, domainRegex }` (stored as JSON) |
| `activeTheme`, `mediaDisk` | Per site theme and cbfs disk |
| `homepage` | Page slug, or `cbBlog` |
| `isBlogEnabled`, `isSitemapEnabled`, `isSSL`, `isActive`, `adminBar`, `poweredByHeader` | Flags |
| `tagline`, `description`, `keywords` | Metadata |

```js
property name="siteService" inject="siteService@contentbox";

siteService.getAll( sortOrder : "name asc" );
siteService.getAllFlat( isActive : true );
siteService.getBySlugOrFail( "default" );
siteService.getOrFail( siteID );
siteService.getDefaultSite();
siteService.getCurrentWorkingSite();   // admin
siteService.discoverSite();            // current request
```

## How the Current Site Is Resolved

`discoverSite()` checks, in order:

1. Admin requests: the site selected in the admin
2. `rc.siteID` or the `x-contentbox-site` header (a site ID)
3. `rc.siteSlug`
4. `domainRegex` of each active site and its aliases against the full URL
5. The `default` site

Steps 2 to 4 only match active sites. Write anchored, escaped regexes such as
`^https?://blog\.example\.com(:\d+)?(/|$)` so one domain cannot match another.

```js
property name="cb" inject="CBHelper@contentbox";

var site = cb.site();          // current site
var other = cb.site( siteID ); // a specific site by ID
cb.siteName();
cb.siteRoot();
cb.siteBaseURL();
```

In widgets use `getSite()`, which returns the admin's working site inside the admin and the visited
site elsewhere.

Behind a proxy, `getSiteRoot()` honors `x-forwarded-host` and `x-forwarded-port`, so make sure your
proxy sets or strips them itself.

## Site Scoped Content

```js
property name="entryService" inject="entryService@contentbox";
property name="pageService" inject="pageService@contentbox";
property name="menuService" inject="menuService@contentbox";

var results = entryService.findPublishedContent( siteID : site.getSiteID(), max : 10 );
var page    = pageService.findBySlug( slug : "about", siteID : site.getSiteID() );
var menu    = menuService.findBySlug( slug : "main", siteID : site.getSiteID() );
cb.menu( "main" ); // renders the current site's menu

var entry = entryService.new( { title : "Hello", slug : "hello" } );
entry.setSite( site ); // set the relationship, not a siteID value
```

Slugs are unique per site, so always pass `siteID` when looking content up by slug.

## Settings

Global settings apply to every site. Site settings (comment options, the `cb_html_*` snippets and
theme settings) are stored per site.

```js
cb.setting( "cb_site_blog_entrypoint" );         // global
cb.siteSetting( "cb_comments_enabled" );         // current site, during a UI request
cb.themeSetting( "headerColor", "blue" );        // theme setting of the current site

settingService.getSetting( "cb_site_email" );
settingService.getSiteSetting( "default", "cb_comments_enabled", "true" );

// Update settings that already exist for a site; flushes the cache
settingService.bulkSave( { "cb_comments_enabled" : "false" }, site );
```

Global values can be overridden in `config/modules/contentbox.cfc` (`settings.global`) or with
`contentbox_<settingName>` environment variables. Per site overrides from config or the environment
are not applied, so change site settings in the admin or with `bulkSave()`.

## Themes

```js
property name="themeService" inject="themeService@contentbox";

themeService.getThemes();                // registry of available themes
themeService.getActiveTheme();           // admin working site
themeService.activateTheme( "default" ); // admin working site

// Any site
site.setActiveTheme( "default" );
siteService.save( site );
```

## Creating a Site

In the admin, use **Sites** (`cbadmin/sites`, needs `SITES_ADMIN`), then switch the working site with
the admin's site selector. In code, supply the required fields and validate first:

```js
var site = siteService.new( {
	name        : "Docs",
	slug        : "docs",
	domain      : "docs.example.com",
	domainRegex : "^https?://docs\.example\.com(:\d+)?(/|$)",
	activeTheme : "default",
	homepage    : "cbBlog"
} );
validateOrFail( site ); // in a handler
siteService.save( site );
```

`save()` creates the default site settings, starts the theme and creates the site media folder. A new
site has no content.

Over the API: `/cbapi/v1/sites` (`SITES_ADMIN`). The slug cannot be changed through an API update.

## Removing a Site

`siteService.delete( site )` removes the site **and its content, categories, menus and settings**.
Export it first (Sites screen, needs `TOOLS_EXPORT`) and never delete the `default` site. To take a
site offline instead, set `isActive` to false.

## Events

Announced by the admin Sites screen: `cbadmin_preSiteSave` (`site`, `siteID`), `cbadmin_postSiteSave`
(`site`), `cbadmin_preSiteRemove` (`site`), `cbadmin_postSiteRemove` (`siteID`).

## Best Practices

1. Pass `siteID` in every content query
2. Use `cb.site()` or `getSite()`, never a hard coded site ID
3. Keep domain regexes specific and test each domain and alias
4. Give a site its own media disk when teams must not share files
5. Test with at least two sites before shipping a theme, widget or module
