---
name: contentbox-boxlang-security-permissions
description: "Use this skill when implementing ContentBox security and permissions, including roles, permission modeling, cbSecurity integration, authorization checks, CSRF/rate-limiting protections, and hardening patterns."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Security & Permissions (BoxLang)

ContentBox 7 uses cbsecurity. Users are `Author` entities whose permissions come from their role, their permission groups and permissions assigned directly to them.

Classes live in `modules/contentbox/models/security/`.

## How Access Is Enforced

1. **Core firewall rules, in code.** The core `ModuleConfig.cfc` puts two rules ahead of all others: the admin (`contentbox-admin:`, except the security screens) requires `CONTENTBOX_ADMIN`, and the file browser (`contentbox-filebrowser:`) requires `MEDIAMANAGER_ADMIN`.
2. **`secured` annotations.** Admin handlers and actions declare their permission in code.
3. **Database security rules** (`securityRuleService@contentbox`) apply to your own front-end and module events. They do not govern admin pages.

The validator is `SecurityValidator@contentbox`.

```boxlang
component {

	// Handler level
	function index( event, rc, prc ) secured="MYMODULE_ACCESS" {
		event.setView( "home/index" );
	}

	// Any one of the listed permissions is enough
	function save( event, rc, prc ) secured="MYMODULE_ADMIN,MYMODULE_EDITOR" {
		// ...
	}

}
```

Always add `secured` to your own module handlers. Being under `/cbadmin` is not by itself a permission check for your module's direct routes. See the admin extension skill.

## Checking Permissions in Code

```boxlang
property name="securityService" inject="securityService@contentbox";

var author = securityService.getAuthorSession(); // never null, may be a guest

if( author.isLoggedIn() && author.hasPermission( "ENTRIES_ADMIN" ) ){
	// ...
}

// A list or array means ANY of them
author.hasPermission( "ENTRIES_ADMIN,ENTRIES_EDITOR" );

author.getRoleName();
author.getFullName();
```

## Core Permissions

| Area | Permissions |
|------|-------------|
| Admin access | `CONTENTBOX_ADMIN`, `GLOBAL_SEARCH` |
| Content | `ENTRIES_ADMIN`, `ENTRIES_EDITOR`, `PAGES_ADMIN`, `PAGES_EDITOR`, `CONTENTSTORE_ADMIN`, `CONTENTSTORE_EDITOR`, `CATEGORIES_ADMIN`, `COMMENTS_ADMIN`, `MENUS_ADMIN`, `GLOBALHTML_ADMIN`, `EMAIL_TEMPLATE_ADMIN` |
| Editor panels | `EDITORS_*` |
| Media | `MEDIAMANAGER_ADMIN`, `MEDIAMANAGER_LIBRARY_SWITCHER` |
| Versions | `VERSIONS_DELETE`, `VERSIONS_ROLLBACK` |
| Users | `AUTHOR_ADMIN`, `ROLES_ADMIN`, `PERMISSIONS_ADMIN` |
| Look and feel, modules | `THEME_ADMIN`, `WIDGET_ADMIN`, `MODULES_ADMIN`, `FORGEBOX_ADMIN` |
| System | `SYSTEM_TAB`, `SYSTEM_RAW_SETTINGS`, `SYSTEM_SAVE_CONFIGURATION`, `SYSTEM_AUTH_LOGS`, `SYSTEM_UPDATES`, `SITES_ADMIN`, `SECURITYRULES_ADMIN`, `RELOAD_CACHES`, `RELOAD_MODULES` |
| Tools | `TOOLS_IMPORT`, `TOOLS_EXPORT` |

## Creating Permissions, Groups and Roles

```boxlang
property name="permissionService" inject="permissionService@contentbox";
property name="permissionGroupService" inject="permissionGroupService@contentbox";
property name="roleService" inject="roleService@contentbox";

var permission = permissionService.new( {
	permission  : "MYMODULE_ACCESS",
	description : "Access to my module"
} );
permissionService.save( permission );

var group = permissionGroupService.new( { name : "My Module", description : "My module users" } );
group.addPermissions( permission );
permissionGroupService.save( group );

var role = roleService.new( { role : "Reviewer", description : "Reviews entries" } );
role.addPermissions( permissionService.findByPermission( "CONTENTBOX_ADMIN" ) );
role.addPermissions( permissionService.findByPermission( "ENTRIES_EDITOR" ) );
roleService.save( role );
```

The role's name property is `role`. A permission's is `permission`.

## Population Control

Entities limit which fields `new()` and `populate()` can fill from data. IDs, record flags, role and permission assignments, core setting flags and comment moderation fields are set explicitly. For an `Author`, only `firstName`, `lastName`, `email`, `username` and `biography` can be populated.

Check permissions, then set sensitive values yourself:

```boxlang
populate( model = oAuthor, exclude = "authorID" );

if( prc.oCurrentAuthor.hasPermission( "AUTHOR_ADMIN" ) ){
	oAuthor.setRole( roleService.get( rc.roleID ) );
}
```

Trusted code (seeders, importers) can pass `ignoreTargetLists = true`. Never pass it with request data.

## Authentication

```boxlang
try {
	var author = securityService.authenticate( username = rc.username, password = rc.password );
} catch( "InvalidCredentials" e ){
	// generic "invalid credentials" message
}

securityService.login( author );        // this request only (API style)
securityService.login( author, true );  // persist in the session, rotates the session ID
securityService.isLoggedIn();
securityService.logout();
```

`authenticate()` only checks the password. Before persisting a login in your own flow, honor `author.getIsPasswordReset()` and two-factor (`twoFactorService.canChallenge( author )` and forced enrollment), as the admin login does.

Only redirect to an address that came from input if it is on this site:

```boxlang
if( securityService.isSafeRedirect( rc._securedURL ) ){
	relocate( uri = rc._securedURL );
}
```

## Remember Me

Remembered browsers use server side `RememberToken` records; only a hash of each token is stored, and a token is replaced when used.

```boxlang
securityService.rememberUser( author );  // no-op if the admin disabled remember me
securityService.clearRememberedUser();

property name="rememberTokenService" inject="rememberTokenService@contentbox";
rememberTokenService.revokeTokensForAuthor( author.getAuthorID() );
rememberTokenService.revokeAllTokens();
```

Settings: `cb_security_rememberme_allow`, `cb_security_rememberme_days`. Administrators can also revoke remembered logins from the admin.

## Passwords

Passwords are hashed with the `bx-password-encrypt` BoxLang module (`BCryptHash`, `BCryptVerify`). Reset tokens come from `securityService.generateResetToken( author )` and are completed with `securityService.resetUserPassword( token, author, password )`.

Settings: `cb_security_min_password_length`, `cb_security_password_reset_expiration` (minutes).

## Brute Force Protection

| Feature | Settings |
|---------|----------|
| Login blocker (admin and API logins; API answers 429) | `cb_security_login_blocker`, `cb_security_max_attempts`, `cb_security_blocktime` (minutes), `cb_security_max_auth_logs` |
| Rate limiter (`RateLimiter@contentbox`) | `cb_security_rate_limiter`, `_count`, `_duration`, `_bots_only`, `_logging`, `_message`, `_redirectURL` |

For a custom login flow, use `loginTrackerService@contentbox`: `getLockout( username, ip )`, `recordFailedLogin( username, ip )`, `recordSuccessfulLogin( username, ip )`, with `securityService.getRealIP()`.

## CSRF

Verify every state changing form post yourself.

```boxlang
// view
#csrfField()#

// handler
if( !csrfVerify( event.getValue( "csrf", "" ) ) ){
	// reject
}
```

`csrfToken()` returns the raw token if you build your own field, as core does with a `_csrftoken` hidden field.

## Security Rules for Your Own Events

```boxlang
property name="securityRuleService" inject="securityRuleService@contentbox";

var rule = securityRuleService.new( {
	match       : "event",
	securelist  : "^mymodule:reports\.",
	permissions : "MYMODULE_ACCESS",
	redirect    : "cbadmin/security/login",
	action      : "redirect"
} );
securityRuleService.save( rule );
```

Other fields: `whitelist`, `roles` (role names), `overrideEvent`, `useSSL`, `httpMethods`, `allowedIPs`, `order`, `message`, `messageType`, `module`.

## Secrets and Deployment

- Secret settings (encryption key, salt, mail password) are masked in the admin and left out of exports. Encryption keys cannot be changed from the admin.
- Set `JWT_SECRET` and, if you need `?fwreinit`, `COLDBOX_REINITPASSWORD`.
- Set `cb_admin_ssl` to require SSL for the admin.

## Best Practices

1. Declare `secured` on every handler action that changes or exposes data
2. Check permissions, not role names
3. Set sensitive entity fields explicitly after a permission check
4. Verify CSRF tokens on form posts and use POST for state changes
5. Use `isSafeRedirect()` for redirect targets from input
6. Test each action with a user who lacks the permission
