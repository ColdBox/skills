---
name: contentbox-boxlang-admin-extension
description: "Use this skill when extending the ContentBox admin UI with custom menus, views, interception points, editor integrations, workflows, and secure admin-only module behaviors."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Admin Extension (BoxLang)

The admin is the `contentbox-admin` module (entry point `cbadmin`). Extend it from your own ContentBox module in `modules_app/contentbox-custom/_modules/<name>/` using interceptors, admin menu contributions and module handlers. Do not edit core files.

ContentBox registers a module only if it has a `ModuleConfig.cfc`. Activate it in the admin module manager.

## Interceptors

The method name is the interception point name. Views announce HTML points; append your markup to `buffer`.

```boxlang
// interceptors/AdminAssets.cfc
component {

	function cbadmin_beforeHeadEnd( event, data, buffer, rc, prc ){
		buffer.append( '<link rel="stylesheet" href="#event.getModuleRoot( "mymodule" )#/includes/admin.css">' );
	}

	function cbadmin_beforeBodyEnd( event, data, buffer, rc, prc ){
		buffer.append( '<script src="#event.getModuleRoot( "mymodule" )#/includes/admin.js"></script>' );
	}

}
```

Register it in `ModuleConfig.cfc`:

```boxlang
function configure(){
	interceptors = [
		{ class : "#moduleMapping#.interceptors.AdminAssets", name : "AdminAssets@mymodule" }
	];
}
```

## Interception Points

### Layout

`cbadmin_beforeHeadEnd`, `cbadmin_afterBodyStart`, `cbadmin_beforeBodyEnd`, `cbadmin_beforeContent`, `cbadmin_afterContent`

### Login screens

`cbadmin_beforeLoginHeadEnd`, `cbadmin_afterLoginBodyStart`, `cbadmin_beforeLoginBodyEnd`, `cbadmin_loginFooter`, `cbadmin_beforeLoginContent`, `cbadmin_afterLoginContent`, `cbadmin_beforeLoginForm`, `cbadmin_afterLoginForm`, `cbadmin_afterLostPasswordForm`, `cbadmin_afterBackToLogin`

### Security events

`cbadmin_preLogin`, `cbadmin_onLogin`, `cbadmin_onBadLogin`, `cbadmin_onLogout`, `cbadmin_onPasswordReminder`, `cbadmin_onInvalidPasswordReminder`, `cbadmin_onPasswordReset`, `cbadmin_onInvalidPasswordReset`, `cbadmin_onGlobalPasswordReset`

### Content editor

`cbadmin_contentEditorSidebar`, `cbadmin_contentEditorSidebarAccordion`, `cbadmin_contentEditorSidebarFooter`, `cbadmin_contentEditorFooter`, `cbadmin_contentEditorInBody`, `cbadmin_contentEditorNavContent`

### Entry and page lifecycle

| Points | Data |
|--------|------|
| `cbadmin_preEntrySave`, `cbadmin_postEntrySave`, `cbadmin_prePageSave`, `cbadmin_postPageSave` | `content`, `isNew`, `originalSlug` |
| `cbadmin_preEntryRemove`, `cbadmin_prePageRemove` | `content` |
| `cbadmin_postEntryRemove`, `cbadmin_postPageRemove` | `contentID` |
| `cbadmin_onEntryStatusUpdate`, `cbadmin_onPageStatusUpdate` | `contentID`, `status` |

```boxlang
component {

	property name="log" inject="logbox:logger:{this}";

	function cbadmin_postEntrySave( event, data, buffer, rc, prc ){
		log.info( "Entry saved: #data.content.getTitle()# (new: #data.isNew#)" );
	}

}
```

### Authors

HTML: `cbadmin_onAuthorEditorNav`, `cbadmin_onAuthorEditorContent`, `cbadmin_onAuthorEditorSidebar`, `cbadmin_onAuthorEditorActions`, `cbadmin_UserPreferencePanel`, `cbadmin_onNewAuthorForm`, `cbadmin_onNewAuthorActions`

Events: `cbadmin_preNewAuthorSave`, `cbadmin_postNewAuthorSave`, `cbadmin_preAuthorSave`, `cbadmin_postAuthorSave`, `cbadmin_preAuthorRemove`, `cbadmin_postAuthorRemove`, `cbadmin_onAuthorPasswordChange`, `cbadmin_preAuthorPreferencesSave`, `cbadmin_postAuthorPreferencesSave`

The preference panel is inside the preferences form, and fields named `preference.<key>` are saved for you:

```boxlang
function cbadmin_UserPreferencePanel( event, data, buffer, rc, prc ){
	var value = encodeForHTMLAttribute( prc.author.getPreference( "department", "" ) );
	buffer.append( '<div class="form-group">
		<label for="preference.department">Department</label>
		<input class="form-control" name="preference.department" value="#value#">
	</div>' );
}
```

The author editor sidebar is not part of a form, so inputs placed there are not submitted.

### Other events

- Categories, permissions, permission groups, roles, menus, sites, security rules: `cbadmin_pre<Thing>Save`, `post<Thing>Save`, `pre<Thing>Remove`, `post<Thing>Remove` with `<Thing>` one of `Category`, `Permission`, `PermissionGroup`, `Role`, `Menu`, `Site`, `SecurityRules`
- Comments: `cbadmin_onCommentStatusUpdate`, `cbadmin_preCommentSave`, `cbadmin_postCommentSave`, `cbadmin_preCommentRemove`, `cbadmin_postCommentRemove`, `cbadmin_preCommentRemoveAllModerated`, `cbadmin_postCommentRemoveAllModerated`, `cbadmin_preCommentSettingsSave`, `cbadmin_postCommentSettingsSave`, `cbadmin_onCommentSettingsNav`, `cbadmin_onCommentSettingsContent`
- Settings: `cbadmin_preSettingsSave` (`oldSettings`, `newSettings`), `cbadmin_postSettingsSave`, `cbadmin_preSettingRemove`, `cbadmin_postSettingRemove`, `cbadmin_onSettingsNav`, `cbadmin_onSettingsContent`, `cbadmin_preGlobalHTMLSave`, `cbadmin_postGlobalHTMLSave`
- Themes: `cbadmin_onThemeActivation`, `cbadmin_onThemeDeactivation`, `cbadmin_preThemeSettingsSave`, `cbadmin_postThemeSettingsSave`, `cbadmin_onThemeSettings`, `cbadmin_onThemeInfo`
- Versions: `cbadmin_onVersionIndex`, `cbadmin_onVersionDiff`, `cbadmin_preContentVersionRemove`, `cbadmin_postContentVersionRemove`, `cbadmin_preContentVersionRollback`, `cbadmin_postContentVersionRollback`
- Dashboard: `cbadmin_onDashboard`, `cbadmin_preDashboardContent`, `cbadmin_postDashboardContent`, `cbadmin_preDashboardSideBar`, `cbadmin_postDashboardSideBar`, `cbadmin_onDashboardTabNav`, `cbadmin_preDashboardTabContent`, `cbadmin_postDashboardTabContent`
- Search and export: `onGlobalSearchRequest`, `onGlobalSearchDisplay`, `cbadmin_preStaticSiteExport`, `cbadmin_postStaticSiteExport`
- Two-factor: see the two-factor skill

## Admin Menu

Use `AdminMenuService@contentbox`. Add in `onLoad()` and remove in `onUnload()`.

```boxlang
function onLoad(){
	var menu = controller.getWireBox().getInstance( "AdminMenuService@contentbox" );
	menu.addSubMenu(
		topMenu     = menu.MODULES,
		name        = "myModule",
		label       = "My Module",
		href        = menu.buildModuleLink( "mymodule", "home.index" ),
		permissions = "MYMODULE_ACCESS"
	);
}

function onUnload(){
	var menu = controller.getWireBox().getInstance( "AdminMenuService@contentbox" );
	menu.removeSubMenu( topMenu = menu.MODULES, name = "myModule" );
}
```

- Top menus: `DASHBOARD`, `CONTENT`, `COMMENTS`, `LOOK_FEEL`, `MODULES`, `USERS`, `TOOLS`, `SYSTEM`
- Also: `addTopMenu()`, `removeTopMenu()`, `addHeaderMenu()`, `addHeaderSubMenu()`, `removeHeaderMenu()`, `removeHeaderSubMenu()`
- `permissions` only controls visibility. It does not secure the target.
- The `MODULES` top menu itself requires `MODULES_ADMIN`. Put links for other users under another top menu.

## Module Pages Inside the Admin

`/cbadmin/module/<entryPoint>/<handler>/<action>` runs your module event inside the admin layout. Always give the handler and action. This proxy requires `MODULES_ADMIN`. Your module's own entry point is also reachable directly, outside the admin, so secure the handler.

```boxlang
// ModuleConfig.cfc
this.entryPoint = "mymodule";

function configure(){
	routes = [ { pattern : "/:handler/:action?" } ];
}
```

```boxlang
// handlers/home.cfc
component {

	property name="securityService" inject="securityService@contentbox";

	this.allowedMethods = { save : "POST" };

	function index( event, rc, prc ) secured="MYMODULE_ACCESS" {
		event.setView( "home/index" );
	}

	function save( event, rc, prc ) secured="MYMODULE_ACCESS" {
		// The annotation is checked on direct requests. The admin proxy runs the
		// event internally, so check the permission here too.
		var author = securityService.getAuthorSession();
		if( !author.isLoggedIn() || !author.hasPermission( "MYMODULE_ACCESS" ) ){
			return relocate( "cbadmin" );
		}
		if( !csrfVerify( event.getValue( "csrf", "" ) ) ){
			return relocate( "cbadmin" );
		}
		// save ...
	}

}
```

Apply the same permission check in every action that shows or changes protected data, and put `#csrfField()#` in your forms.

To build links: `adminMenuService.buildModuleLink( module, to )` or `CBHelper.buildModuleLink()`.

## Best Practices

1. Use interception points instead of editing admin views
2. Secure handlers and check permissions in actions; menu permissions only hide links
3. POST plus CSRF verification for every change
4. Encode any data you append to `buffer`
5. Remove your menu entries in `onUnload()`
