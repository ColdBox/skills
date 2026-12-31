---
name: contentbox-boxlang-content-types
description: "Use this skill when working with ContentBox entries, pages and content store items: querying, creating and rendering content, versions, custom fields, content helpers, renderers and lifecycle events."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Content Types and Custom Fields (BoxLang)

## Content Types

All three extend `BaseContent` and share one `cb_content` table with a `contentType` discriminator.

| Type | Entity name | Service | Own properties |
|------|-------------|---------|----------------|
| Entry (blog post) | `cbEntry` | `entryService@contentbox` | `excerpt` |
| Page (hierarchical) | `cbPage` | `pageService@contentbox` | `excerpt`, `layout`, `order`, `showInMenu` |
| Content Store (reusable block) | `cbContentStore` | `contentStoreService@contentbox` | `description`, `order` |

Shared properties include `title`, `slug`, `publishedDate`, `expireDate`, `isPublished`,
`passwordProtection`, `allowComments`, `markup`, `showInSearch`, `featuredImage`, the `HTML*` SEO
fields and the cache settings. Relationships: `creator`, `site`, `parent`, `children`, `categories`,
`customFields`, `comments`, `contentVersions`, `relatedContent`, `linkedContent`, `contentTemplate`.

## Reading Content

```js
property name="entryService" inject="entryService@contentbox";

// Published, unexpired, not password protected. Returns { count, content }
var results = entryService.findPublishedContent(
	siteID     : site.getSiteID(),
	category   : "news",
	searchTerm : "boxlang",
	max        : 10,
	offset     : 0,
	sortOrder  : "publishedDate DESC"
);

// Returns a new unsaved object when not found
var entry = entryService.findBySlug( slug : "my-post", siteID : site.getSiteID() );
if ( entry.isLoaded() && !entry.isPasswordProtected() ) {
	var html = entry.renderContent();
}
```

`findBySlug()` skips unpublished and expired content unless `showUnpublished` is true. It does not
check password protection, so check `isPasswordProtected()` before showing the body.

`pageService.findPublishedContent()` also takes `parent`, `slugPrefix` and `showInMenu`. The
`search()` method of each service is for admin style filtering, including drafts.

In themes and widgets use `CBHelper@contentbox`:

```js
cb.getCurrentEntry();
cb.getCurrentPage();
cb.contentStore( "footer-text", "default text" );  // rendered published content
cb.contentStoreObject( "footer-text" );            // the object, published or not
cb.getCustomField( "subtitle", "" );               // of the current page or entry
```

## Useful Object Methods

```js
content.getContent();           // raw active version
content.renderContent();        // rendered and cached
content.getAuthor();            // author of the active version
content.getCreator();
content.getCategoriesList();
content.isContentPublished();   // published and the publish date has passed
content.isExpired();
content.getFeaturedImageURL();
content.getNumberOfApprovedComments();
content.getNumberOfHits();
page.getLayoutWithInheritance();
entry.renderExcerpt();          // entries and pages
```

## Creating Content

Body text lives in versions, so add a version instead of setting content on the object.

```js
property name="categoryService" inject="categoryService@contentbox";
property name="securityService" inject="securityService@contentbox";

var author = securityService.getAuthorSession();
var entry  = entryService.new( { title : "Hello", slug : "hello" } );
entry.setSite( site );
entry.setCreator( author );
entry.addNewContentVersion( content : "<p>Body</p>", changelog : "Created", author : author );
entry.addCategories( categoryService.getOrCreateBySlug( "news", site ) );
entry.setPublishedDate( now() );
entryService.save( entry );
```

Pass the original slug as the second argument of `save()` when you rename published content, so
ContentBox records a relocation: `pageService.save( page, originalSlug )`. For pages this also
updates the child page slugs.

Services do not validate on save. Validate first (`validateOrFail( entry )` in a handler); the
constraints check title, slug uniqueness per site and type, and field sizes.

## Custom Fields

Custom fields are key/value string pairs stored per content item. There are no field definitions or
field types. Content templates can predefine field names with default values for the editor.

```js
property name="customFieldService" inject="customFieldService@contentbox";

entry.addCustomField(
	customFieldService.new( { key : "subtitle", value : "Welcome", relatedContent : entry } )
);
entryService.save( entry );

entry.getCustomField( "subtitle", "" );  // throws InvalidCustomField with no default
entry.getCustomFieldsAsStruct();
```

## Content Templates

`ContentTemplate` records (admin, per site) hold a JSON definition of default values for new
content: title, body, markup, excerpt, SEO fields, layout, categories, custom fields and child
template. A template can be restricted to a content type, assigned to a page for its children, or
marked global for a type.

## Rendering

`renderContent()` announces `cb_onContentRendering` with a Java `StringBuilder` (`data.builder`) and
the object (`data.content`). The core renderers run in this order:

| Renderer | Syntax |
|----------|--------|
| Link | `page:[slug]`, `pagessl:[slug]`, `entry:[slug]`, `entryssl:[slug]`, `root:[]` (theme root) |
| Widget | `{{{WidgetName arg='value'}}}`, `{{{~ThemeWidget}}}`, `{{{Widget@module}}}`, `<widget widgetname="..." widgettype="...">` |
| Setting | `${cb_site_email}`, `${rc:key}`, `${prc:key}`, `${i18n:key@bundle}` (secrets are masked) |
| Markdown | Converts the body when `markup` is `Markdown` |

Wrap text in `<escape></escape>` to show `${...}` or `{{{...}}}` literally.

Add your own renderer as an interceptor in a module:

```js
component {
	void function cb_onContentRendering( event, data ){
		var html = arguments.data.builder.toString().replace( "[year]", year( now() ), "all" );
		arguments.data.builder.setLength( 0 );
		arguments.data.builder.append( html );
	}
}
```

## Content Helpers (Mixins)

Add methods to every content object with `contentHelpers` in `config/modules/contentbox.cfc`:

```js
// config/modules/contentbox.cfc, inside configure()'s returned struct
"contentHelpers" : [ "includes/contentHelpers.bxm" ]
```

```js
// includes/contentHelpers.bxm
<bx:script>
function getReadingMinutes(){
	return ceiling( listLen( getContent(), " " ) / 200 );
}
</bx:script>
```

## Admin Lifecycle Events

`Entry`, `Page` and `ContentStore` each have:

- `cbadmin_pre{Type}Save`, `cbadmin_post{Type}Save`: data `content`, `isNew`, `originalSlug`
- `cbadmin_pre{Type}Remove` (data `content`), `cbadmin_post{Type}Remove` (data `contentID`)
- `cbadmin_on{Type}StatusUpdate`: data `contentID`, `status`

These fire from the admin only, not from the API or your own service calls.

## Best Practices

1. Always filter and save by site
2. Use `findPublishedContent()` for anything visitors see
3. Content bodies render as HTML, so let only trusted authors edit; encode custom field values on output
4. Keep renderers fast, their output is cached per content item
5. Use custom fields for small string values, not structured data
