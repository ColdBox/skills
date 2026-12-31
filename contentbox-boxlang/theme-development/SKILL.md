---
name: contentbox-boxlang-theme-development
description: "Use this skill when creating or customizing ContentBox themes: theme structure, the Theme.cfc descriptor and settings, layouts and views, collection templates, theme widgets and lifecycle callbacks."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Theme Development (BoxLang)

A theme renders the public site. The core theme lives in `modules/contentbox/themes/default` and is the
best reference. Put your own themes in `modules_app/contentbox-custom/_themes/{themeName}/`; a custom
theme with the same folder name as a core theme replaces it.

```bash
box contentbox create theme myTheme
```

## File Types

ContentBox looks for these exact extensions:

- `Theme.cfc` (or `{themeName}.cfc`), script `component` syntax
- layouts, views and templates: `.cfm` files (CFML tags, run by BoxLang)
- widgets: `.cfc`

## Structure

```
myTheme/
├── Theme.cfc
├── screenshot.png
├── layouts/
│   ├── blog.cfm            required
│   ├── pages.cfm           required
│   ├── search.cfm          optional, else pages
│   └── maintenance.cfm     optional, else pages
├── views/
│   ├── index.cfm           blog home
│   ├── entry.cfm           single entry
│   ├── page.cfm            single page
│   ├── archives.cfm
│   ├── search.cfm          content search results
│   ├── notfound.cfm
│   ├── error.cfm
│   └── maintenance.cfm     optional
├── templates/              entry.cfm, category.cfm, comment.cfm
├── widgets/                theme widgets
└── includes/               assets, help files
```

A layout may have export variants named `{layout}_{format}.cfm` (the default theme ships `print`,
`pdf` and `doc`).

## Theme.cfc

```boxlang
component {

	// All five are read at registration
	this.name          = "My Theme"
	this.description   = "A custom theme"
	this.version       = "1.0.0"
	this.author        = "Your Name"
	this.authorURL     = "https://example.com"
	// Relative to the theme folder
	this.screenShotURL = "screenshot.png"

	this.settings = [
		{ name : "footerText", defaultValue : "", type : "textarea", label : "Footer Text:", group : "Footer" },
		{ name : "showSearch", defaultValue : "true", type : "boolean", label : "Show Search", group : "Header" },
		{ name : "accent", defaultValue : "blue", type : "select", label : "Accent:", optionsUDF : "getAccents", group : "Header" }
	]

	array function getAccents(){
		return [ "blue", "green" ]
	}

	function onActivation(){}
	function onDeactivation(){}
	function onDelete(){}

}
```

`onActivation()` also runs each time ContentBox starts the theme for a site (application startup and
site saves), so make it safe to run repeatedly. `onDeactivation()` runs when the site switches away,
`onDelete()` when a custom theme is removed.

The descriptor is created through WireBox and registered as an interceptor, so it can use
`property ... inject` and define interception methods such as `cbui_footer()`. Declare your own points
in `this.customInterceptionPoints`.

### Setting Keys

| Key | Notes |
|-----|-------|
| `name`, `defaultValue` | Required |
| `type` | `text` (default), `textarea`, `boolean` (true/false select), `select`, `color` |
| `label`, `title` | Control label and HTML title |
| `required` | Adds a validation constraint |
| `options` / `optionsUDF` | For `select`: list, array, or array of `{ name, value }`; or the name of a descriptor method |
| `group`, `groupIntro` | Panel grouping; keep settings of a group together |
| `fieldDescription`, `fieldHelp` | Help text, and HTML for a help modal |

Settings are stored per site as `cb_theme_{themeName}_{settingName}`. Read them with:

```cfml
#cb.themeSetting( "footerText" )#
<cfif cb.themeSetting( "showSearch", true )> ... </cfif>
```

Without a default value, `themeSetting()` throws for an unknown setting.

## Layouts

`cb`, `event`, `rc`, `prc` and `html` are available in layouts and views.

```cfml
<cfoutput>
<cfparam name="args.sidebar" default="true">
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>#encodeForHTML( cb.getContentTitle() )#</title>
	#cb.event( "cbui_beforeHeadEnd" )#
</head>
<body>
	#cb.event( "cbui_afterBodyStart" )#
	#cb.quickView( "_header" )#

	#cb.event( "cbui_beforeContent" )#
	#cb.mainView( args = args )#
	#cb.event( "cbui_afterContent" )#

	#cb.quickView( "_footer" )#
	#cb.event( "cbui_beforeBodyEnd" )#
</body>
</html>
</cfoutput>
```

Announce the `cbui_` points so modules can inject into your theme (also `cbui_footer`,
`cbui_beforeSideBar`, `cbui_afterSideBar`).

## Views

```cfml
<!--- views/index.cfm --->
<cfoutput>
	#cb.event( "cbui_preIndexDisplay" )#
	#cb.quickEntries()#
	<cfif prc.entriesCount>
		#cb.quickPaging()#
	</cfif>
	#cb.event( "cbui_postIndexDisplay" )#
</cfoutput>
```

```cfml
<!--- views/entry.cfm --->
<cfoutput>
<article>
	<h1>#encodeForHTML( prc.entry.getTitle() )#</h1>
	<p>#encodeForHTML( prc.entry.getAuthorName() )#, #prc.entry.getDisplayPublishedDate()#</p>
	#prc.entry.renderContent()#
	<p>#cb.quickCategoryLinks( prc.entry )#</p>

	<cfif cb.isCommentsEnabled( prc.entry )>
		#cb.quickCommentForm( prc.entry )#
	</cfif>
	#cb.quickComments()#
</article>
</cfoutput>
```

`views/page.cfm` uses `prc.page` the same way. In `views/search.cfm` use
`cb.getSearchResultsContent()` and `cb.quickSearchPaging()`.

## Collection Templates

`quickEntries()`, `quickCategories()`, `quickComments()` and `quickRelatedContent()` render
`templates/{name}.cfm` once per item. The item variable is `entry`, `category`, `comment` or
`relatedContent`, with `_counter` and `_items`. Each helper accepts `template`, `collectionAs` and
`args`.

```cfml
<!--- templates/entry.cfm --->
<cfoutput>
<article>
	<h2><a href="#cb.linkEntry( entry )#">#encodeForHTML( entry.getTitle() )#</a></h2>
	<cfif entry.hasExcerpt()>
		#entry.renderExcerpt()#
	<cfelse>
		#entry.renderContent()#
	</cfif>
</article>
</cfoutput>
```

## CB Helper Reference

| Need | Methods |
|------|---------|
| Site | `site()`, `siteName()`, `siteTagLine()`, `siteRoot()`, `siteBaseURL()`, `themeRoot()` |
| Links | `linkHome()`, `linkBlog()`, `linkEntry()`, `linkPage()`, `linkCategory()`, `linkSearch()`, `linkRSS()` |
| Current | `getCurrentEntry()`, `getCurrentPage()`, `getCurrentEntries()`, `isEntryView()`, `isPageView()`, `isBlogView()`, `isHomePage()` |
| Render | `quickView()`, `quickLayout()`, `mainView()`, `widget()`, `contentStore( slug )` |
| Navigation | `menu( slug )`, `rootMenu()`, `subPageMenu()`, `breadCrumbs()` |
| Meta | `getContentTitle()`, `getContentDescription()`, `getContentKeywords()`, `getOpenGraphMeta()` |
| Other | `themeSetting()`, `getCustomField( key, defaultValue )` |

## Theme Widgets

A widget in the theme's `widgets/` folder is available while the theme is in use. `~Name` addresses it
explicitly. A plain name resolves in this order: custom widget, theme widget, core widget. So a theme
widget overrides a core widget of the same name, but not one in `_widgets`.

## Activating

New theme folders are registered at application startup, so reinit after adding one. Then choose the
theme for the current site in the admin under **Themes**.

## Best Practices

1. Encode titles, author input, query values and settings used as text or attributes.
2. Build every URL with `cb` link methods.
3. Announce the `cbui_` points.
4. Keep `onActivation()` idempotent.
5. Test blog, page, search, not found and maintenance views.
