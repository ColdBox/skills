---
name: contentbox-boxlang-module-development
description: "Use this skill when building ContentBox modules: module locations and lifecycle, ModuleConfig, admin menu and admin pages, permissions, interceptors, module widgets and ORM entities."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Module Development (BoxLang)

A ContentBox module is a ColdBox module that ContentBox discovers, records in the database and lets an
administrator activate, deactivate and remove from the Modules page.

## Locations

| Folder | Use |
|--------|-----|
| `modules_app/contentbox-custom/_modules/{name}/` | Your own modules, kept with your site |
| `modules/contentbox/modules_user/{name}/` | ContentBox managed modules, for example installed packages |

Do not edit `modules/contentbox/modules/`, that is ContentBox itself.

Scaffold a module from the site root with the ContentBox CLI:

```bash
box contentbox create module myModule
```

## ModuleConfig.cfc

ContentBox only registers a folder that has a `ModuleConfig.cfc`. Use script `component` syntax; a
`ModuleConfig.bx` is not picked up.

```boxlang
// modules_app/contentbox-custom/_modules/myModule/ModuleConfig.cfc
component {

	this.title       = "My Module"
	this.author      = "Your Name"
	this.webURL      = "https://example.com"
	this.description = "What the module does"
	this.version     = "1.0.0"
	// Keep the entry point equal to the folder name
	this.entryPoint  = "myModule"

	function configure(){
		settings = { greeting : "Hello" }

		routes = [
			{ pattern : "/", handler : "home", action : "index" },
			{ pattern : "/:handler/:action?" }
		]

		interceptorSettings = { customInterceptionPoints : "onMyModuleEvent" }

		interceptors = [
			{ class : "#moduleMapping#.interceptors.ContentListener" }
		]
	}

	// ColdBox lifecycle: the module is loaded / unloaded
	function onLoad(){}
	function onUnload(){}

	// ContentBox lifecycle: an administrator acts on the module
	function onActivate(){}
	function onDeactivate(){}
	function onDelete(){}

}
```

ContentBox reads `title`, `author`, `webURL`, `description`, `version`, `entryPoint` and `forgeboxSlug`
into the module record.

## Lifecycle

1. A new module found on disk is registered as inactive.
2. Activate it in the admin (**Modules**); use the rescan action there if it is not listed.
3. `onActivate()` runs after ColdBox activates it. If it throws, the module is left inactive.
4. `onDeactivate()` runs before the module is unloaded. Errors are logged.
5. Removing a module calls `onDelete()` and then **deletes its folder**.

## Layout

```
myModule/
├── ModuleConfig.cfc
├── box.json
├── handlers/
├── models/
├── views/
├── interceptors/
└── widgets/        ContentBox widgets (*.cfc)
```

## Admin Menu

Add menu entries in `onLoad()` and remove them in `onUnload()` with `AdminMenuService@contentbox`.

```boxlang
function onLoad(){
	var menuService = controller.getWireBox().getInstance( "AdminMenuService@contentbox" )
	menuService.addSubMenu(
		topMenu     = menuService.MODULES,
		name        = "myModule",
		label       = "My Module",
		href        = menuService.buildModuleLink( "myModule", "home.index" ),
		permissions = "MODULES_ADMIN"
	)
}

function onUnload(){
	var menuService = controller.getWireBox().getInstance( "AdminMenuService@contentbox" )
	menuService.removeSubMenu( topMenu = menuService.MODULES, name = "myModule" )
}
```

The service also has `addTopMenu()`, `addHeaderMenu()`, `addHeaderSubMenu()`, `removeTopMenu()`,
`removeHeaderMenu()` and `removeHeaderSubMenu()`.

## Admin Pages and Permissions

Admin module pages are served through the admin at `cbadmin/module/{entryPoint}/{handler}/{action}`.
That proxy requires the `MODULES_ADMIN` permission. The same handlers are also reachable through the
module's own entry point, so protect both paths:

```boxlang
// handlers/home.cfc
component {

	// `secured` protects direct requests to this action
	function index( event, rc, prc ) secured="MODULES_ADMIN" {
		event.setView( "home/index" )
	}

	function purge( event, rc, prc ) secured="MODULES_ADMIN" {
		// The annotation is not evaluated for calls proxied by the admin, so check
		// any narrower permission inside the action
		if ( !prc.oCurrentAuthor.hasPermission( "RELOAD_CACHES" ) ) {
			event.renderData( data = "Not allowed", statusCode = 403 )
			return
		}
		// do the work
	}

}
```

Put no handler behind the admin menu that relies on the menu entry being hidden for its security.

To build a link to a module event in views use `cb.buildModuleLink( "myModule", "home.index" )`; to
relocate use `cb.moduleRelocate( module = "myModule", event = "home.index" )`.

## Interceptors

```boxlang
// interceptors/ContentListener.cfc
component {

	// Runs when content is rendered; `data.builder` is a java.lang.StringBuilder, `data.content` the object
	function cb_onContentRendering( event, data ){
		data.builder.append( "<!-- rendered by myModule -->" )
	}

}
```

Public site points are prefixed `cbui_` (for example `cbui_onEntry`, `cbui_onPage`, `cbui_footer`,
`cbui_beforeHeadEnd`), admin points `cbadmin_`. They are declared in the `ModuleConfig.cfc` of
`contentbox-ui` and `contentbox-admin`; check there for the full list.

## Module Widgets

Put widgets in `widgets/`. They are available while the module is active and are addressed as
`WidgetName@myModule`, for example `cb.widget( "Hello@myModule" )`. See the widget development skill.

## ORM Entities

The default ORM settings scan `modules_app` and `modules/contentbox/modules_user`, so module entities
are picked up. Restart or reinit the application after adding one.

```boxlang
// models/Note.cfc
component persistent="true" entityname="myNote" table="my_note" extends="contentbox.models.BaseEntity" {

	property name="noteID" column="noteID" fieldtype="id" generator="uuid" length="36" ormtype="string" update="false";
	property name="title" column="title" length="255" notnull="true";

}
```

`BaseEntity` maps `createdDate`, `modifiedDate` and `isDeleted`, so your table needs those columns.
ContentBox runs its own migrations only. Create and version your module's tables with your own
cfmigrations setup.

## ContentBox Services

```boxlang
property name="entryService"   inject="entryService@contentbox"
property name="pageService"    inject="pageService@contentbox"
property name="settingService" inject="settingService@contentbox"
property name="siteService"    inject="siteService@contentbox"
property name="cb"             inject="CBHelper@contentbox"
```

## Best Practices

1. Keep your modules in `_modules` under source control.
2. Declare `secured` on every admin action and check narrow permissions in the action.
3. Undo in `onUnload()` what `onLoad()` added.
4. Encode all user supplied output (`encodeForHTML`, `encodeForHTMLAttribute`).
5. Never edit ContentBox core files.
