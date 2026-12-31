---
name: contentbox-boxlang-widget-development
description: "Use this skill when building ContentBox widgets: BaseWidget, renderIt(), argument annotations for the widget editor, widget locations and naming, using widgets in content and themes, and safe output."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Widget Development (BoxLang)

A widget is a component that returns markup and can be placed in content or called from a theme.
Widgets extend `contentbox.models.ui.BaseWidget`. They must be `.cfc` files (script `component`
syntax); `.bx` widget files are not discovered.

```bash
box contentbox create widget myWidget
```

## Locations and Names

| Location | Name used to call it |
|----------|----------------------|
| `modules_app/contentbox-custom/_widgets/` (your widgets) | `Name` |
| `{theme}/widgets/` | `~Name`, or `Name` |
| `modules/contentbox/widgets/` (core, do not edit) | `Name` |
| `{contentbox module}/widgets/` (active modules) | `Name@moduleName` |

A plain `Name` resolves as: custom, then theme, then core.

## A Widget

```boxlang
// modules_app/contentbox-custom/_widgets/LatestPosts.cfc
component extends="contentbox.models.ui.BaseWidget" singleton {

	function init(){
		setName( "LatestPosts" )
		setVersion( "1.0.0" )
		setDescription( "Lists the latest published blog entries" )
		setAuthor( "Your Name" )
		setAuthorURL( "https://example.com" )
		setIcon( "list" )
		setCategory( "Blog" )
		return this
	}

	/**
	 * List the latest entries
	 *
	 * @max                      How many entries to show
	 * @title                    Optional heading
	 * @title.label              Heading
	 * @category                 Categories to filter on
	 * @category.multiOptionsUDF getCategorySlugs
	 * @sortOrder.label          Sort Order
	 * @sortOrder.options        Most Recent,Most Popular
	 */
	any function renderIt(
		numeric max      = 5,
		string title     = "",
		string category  = "",
		string sortOrder = "Most Recent"
	){
		var results = entryService.findPublishedContent(
			max       : arguments.max,
			category  : arguments.category,
			sortOrder : arguments.sortOrder == "Most Popular" ? "hits DESC" : "publishedDate DESC",
			siteID    : getSite().getSiteID()
		)

		var html = ""
		if ( len( arguments.title ) ) {
			html &= "<h2>#encodeForHTML( arguments.title )#</h2>"
		}
		html &= "<ul>"
		for ( var entry in results.content ) {
			html &= "<li><a href='#cb.linkEntry( entry )#'>#encodeForHTML( entry.getTitle() )#</a></li>"
		}
		return html & "</ul>"
	}

	/**
	 * Options for the editor, not a render method
	 *
	 * @cbignore
	 */
	array function getCategorySlugs(){
		return categoryService.getAllSlugs()
	}

}
```

`findPublishedContent()` returns `{ count, content }` and only includes published, unexpired content
without password protection.

## What BaseWidget Gives You

Injected: `siteService`, `categoryService`, `entryService`, `pageService`, `contentService`,
`contentVersionService`, `authorService`, `commentService`, `contentStoreService`, `menuService`, `cb`,
`securityService`, `html`, `controller`, `log`. Add more with `property ... inject`.

Metadata setters: `setName`, `setVersion`, `setDescription`, `setAuthor`, `setAuthorURL`,
`setForgeBoxSlug`, `setCategory`, `setIcon`.

`getSite()` returns the site being edited in the admin, and the visited site on the public side.

It extends ColdBox's `FrameworkSupertype`, so `view()`, `getInstance()` and `getRequestContext()` work,
for example `view( view = "widgets/card", module = "myModule", args = { title : "Hi" } )`.

## Render Methods

`renderIt()` is required and returns a string. Every other public method is also offered in the editor
as an alternative render method. Keep helpers `private`, or mark them `@cbignore` when the editor must
call them (option UDFs).

## Argument Annotations

Written as `@argumentName.annotation value` in the method comment:

| Annotation | Effect in the editor |
|------------|----------------------|
| `label` | Field label |
| `hint` | Help text (a plain `@argumentName text` comment also serves as the hint) |
| `options` | Single select from a comma list |
| `optionsUDF` | Single select from a widget method |
| `multiOptions` | Multi select from a comma list |
| `multiOptionsUDF` | Multi select from a widget method |

The argument's type, `required` flag and default are used too; `boolean` renders a true/false select.

## Using Widgets

From a theme or view:

```cfml
#cb.widget( "LatestPosts", { max : 3, title : "News" } )#
#cb.widget( "~Today" )#
#cb.widget( "Hello@myModule" )#
```

Inside page or entry content, use the editor's widget button, or the triple mustache syntax:

```
{{{LatestPosts max='3' title='News'}}}
{{{~Today}}}
{{{Hello@myModule}}}
{{{LatestPosts.otherMethod max='3'}}}
```

In code:

```boxlang
property name="widgetService" inject="widgetService@contentbox"

var widget = widgetService.getWidgetByDiscovery( "LatestPosts" )
var html   = widget.renderIt( max : 3 )
var all    = widgetService.getWidgets( reload = true ) // query of every widget
```

## Core Widgets

`Archives`, `Categories`, `CommentForm`, `ContentStore`, `EntryInclude`, `Menu`, `Meta`, `PageInclude`,
`RSS`, `RecentComments`, `RecentEntries`, `RecentPages`, `RelatedContent`, `Relocate`, `Renderview`,
`SearchForm`, `SubPageMenu`, `Viewlet`, `cb`. Read the source for their arguments.

## Best Practices

1. Encode every argument and stored value you output; arguments come from content editors.
2. Validate arguments that select tags, sort orders or events against a fixed list.
3. Widgets are singletons: use `var` or `local` inside methods, never component state per request.
4. Filter by `getSite().getSiteID()` so multi-site installs stay separate.
5. Reinit or reload widgets after adding a file.
