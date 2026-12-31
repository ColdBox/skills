---
name: contentbox-boxlang-two-factor-authentication
description: "Use this skill when implementing or customizing ContentBox two-factor authentication providers, trusted device flows, enrollment/verification UX, enforcement policies, and provider lifecycle handling."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Two-Factor Authentication (BoxLang)

ContentBox 7 has a pluggable two-factor (2FA) system with trusted devices and global enforcement. It ships one provider: **email** (`name = "email"`).

## Components

| Component | Location |
|-----------|----------|
| `ITwoFactorProvider.cfc` | `modules/contentbox/models/security/twofactor/` |
| `BaseTwoFactorProvider.cfc` | same folder |
| `TwoFactorService.cfc` | same folder |
| Email provider | `contentbox-admin/modules/contentbox-security/modules/contentbox-email-twofactor/` |
| Login and enrollment screens | `contentbox-admin/modules/contentbox-security/` |

## TwoFactorService

```boxlang
property name="twoFactorService" inject="twoFactorService@contentbox";

twoFactorService.registerProvider( provider );
twoFactorService.unRegisterProvider( "name" );
twoFactorService.hasProvider( "name" );
twoFactorService.getProvider( "name" );
twoFactorService.getRegisteredProviders();      // names
twoFactorService.getRegisteredProvidersMap();   // [ { name, displayName } ]

twoFactorService.isForceTwoFactorAuth();
twoFactorService.getDefaultProvider();
twoFactorService.getDefaultProviderObject();
twoFactorService.getTrustedDeviceTimespan();    // days

twoFactorService.canChallenge( author );        // should this login be challenged?
twoFactorService.sendChallenge( author );
twoFactorService.verifyChallenge( code, author );
twoFactorService.setTrustedDevice( author.getAuthorID() );
twoFactorService.isTrustedDevice( author.getAuthorID() );
```

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `cb_security_2factorAuth_force` | `false` | Every user must enroll |
| `cb_security_2factorAuth_provider` | `email` | Provider used for all users |
| `cb_security_2factorAuth_trusted_days` | `30` | Trusted device lifetime, `0` disables |

Changing the provider from the admin settings un-enrolls all users (`UnenrollTwoFactorOnProviderChange`), so they enroll again with the new one.

## Author Data

The only 2FA property on `Author` is the enrollment flag:

```boxlang
author.getIs2FactorAuth();
author.setIs2FactorAuth( true );
```

Keep provider specific data in author preferences (`getPreference()`, `setPreference()`).

## Flows

**Login:** password check, then (if the user is enrolled, or 2FA is forced) `sendChallenge()`, the verification screen, `verifyChallenge()`, `finalize()`, and only then is the login persisted.

**Enrollment:** the setup form posts fields named `preference.<key>`, which are saved as the author's preferences. A challenge is sent and, once verified, `is2FactorAuth` is set. Note that enrollment replaces the author's preferences with the submitted ones.

**Forced enrollment:** `CheckForForceTwoFactorEnrollment` sends signed in users who are not enrolled to `cbadmin/security/twofactorEnrollment/forceEnrollment`.

**Trusted devices:** when the provider's `allowTrustedDevice()` is true and the user ticks "trust this device", a random token is stored server side (hashed) and in a cookie. It is replaced on each use.

## Provider Contract

| Method | Returns |
|--------|---------|
| `getName()` | Internal unique name |
| `getDisplayName()` | UI label |
| `getAuthorSetupForm( author )` | HTML for setup fields, may be empty |
| `getAuthorSetupHelp( author )` | Setup help text |
| `getVerificationHelp()` | Verification screen help |
| `boolean allowTrustedDevice()` | Allow trusted devices |
| `struct sendChallenge( author )` | `{ error : boolean, messages : string }` |
| `struct verifyChallenge( code, author )` | `{ error : boolean, messages : string }` |
| `finalize( code, author )` | Cleanup after success |

`BaseTwoFactorProvider` injects `log`, `settingService`, `securityService`, `siteService`, `renderer` and `CBHelper`, and adds `getAllSettings()`, `getDefaultSite()` and `discoverSite()`.

## Custom Provider

`SMSClient@mymodule` below stands for your own delivery model.

```boxlang
// modules_app/contentbox-custom/_modules/mymodule/models/SMSTwoFactorProvider.cfc
component
	extends="contentbox.models.security.twofactor.BaseTwoFactorProvider"
	implements="contentbox.models.security.twofactor.ITwoFactorProvider"
	singleton
	threadsafe
{

	property name="cache" inject="cachebox:template";
	property name="smsClient" inject="SMSClient@mymodule";

	function getName(){
		return "sms";
	}

	function getDisplayName(){
		return "Text Message";
	}

	function getAuthorSetupForm( required author ){
		var phone = encodeForHTMLAttribute( arguments.author.getPreference( "phone", "" ) );
		return "<label for='phone'>Mobile number</label>
			<input class='form-control' id='phone' name='preference.phone' value='#phone#'>";
	}

	function getAuthorSetupHelp( required author ){
		return "Enter the mobile number that will receive your codes.";
	}

	function getVerificationHelp(){
		return "Enter the code we sent to your phone.";
	}

	boolean function allowTrustedDevice(){
		return true;
	}

	struct function sendChallenge( required author ){
		var code = uCase( variables.securityService.generateSecureToken( 6 ) );

		// Store a hash, with an expiry and an attempt counter
		store( arguments.author, {
			"hash"     : hash( code, "SHA-256" ),
			"attempts" : 0,
			"expires"  : dateAdd( "n", 5, now() )
		} );

		try {
			variables.smsClient.send( arguments.author.getPreference( "phone", "" ), "Your code: #code#" );
		} catch( any e ){
			variables.log.error( "Could not send 2FA code: #e.message#", e );
			return { error : true, messages : "We could not send your code." };
		}

		return { error : false, messages : "Code sent." };
	}

	struct function verifyChallenge( required string code, required author ){
		var key       = cacheKey( arguments.author );
		var challenge = variables.cache.get( key );

		if( !isNull( challenge ) && dateCompare( now(), challenge.expires ) < 0 ){
			if( challenge.hash == hash( uCase( trim( arguments.code ) ), "SHA-256" ) ){
				return { error : false, messages : "Code verified." };
			}
			// Limit guesses
			challenge.attempts++;
			if( challenge.attempts >= 5 ){
				variables.cache.clear( key );
			} else {
				store( arguments.author, challenge );
			}
		}

		return { error : true, messages : "Invalid code, please try again." };
	}

	function finalize( required string code, required author ){
		// A code works once
		variables.cache.clear( cacheKey( arguments.author ) );
	}

	private string function cacheKey( required author ){
		return "sms-twofactor-#arguments.author.getAuthorID()#";
	}

	private function store( required author, required struct challenge ){
		variables.cache.set( cacheKey( arguments.author ), arguments.challenge, 5, 5 );
	}

}
```

## Registering a Provider

```boxlang
// modules_app/contentbox-custom/_modules/mymodule/ModuleConfig.cfc
component {

	this.modelNamespace = "mymodule";

	function configure(){
	}

	function onLoad(){
		wirebox.getInstance( "twoFactorService@contentbox" )
			.registerProvider( wirebox.getInstance( "SMSTwoFactorProvider@mymodule" ) );
	}

	function onUnload(){
		wirebox.getInstance( "twoFactorService@contentbox" ).unRegisterProvider( "sms" );
	}

}
```

Then select the provider in the admin login options settings. Switch back to another provider **before** deactivating your module, so the setting never names a missing provider.

## Interception Points

| Point | When |
|-------|------|
| `cbadmin_beforeTwoFactorForm`, `cbadmin_afterTwoFactorForm` | Verification screen HTML |
| `cbadmin_onValidTwoFactor`, `cbadmin_onInvalidTwoFactor` | Result, data `{ author }` |
| `cbadmin_onAuthorTwoFactorOptions` | Extra HTML on the enrollment forms |
| `cbadmin_onTwoFactorSettingsPanel` | Extra HTML in the login options settings |

## Best Practices

1. Expire codes quickly, limit attempts, and make them single use
2. Store only hashes of codes
3. Escape any author value you put into setup HTML
4. Return errors in the result struct and log details, not codes
5. Test enrollment, login, resend, trusted device and forced enrollment
