---
name: contentbox-boxlang-media-management
description: "Use this skill when working with ContentBox media: the media manager, cbfs disks, public __media delivery, featured images, media providers, upload settings and file events."
applyTo: "**/*.{bx,bxm,cfc,cfm,cfml}"
---

# ContentBox Media Management (BoxLang)

Media are plain files on cbfs disks. There is no media database entity.

## Pieces

| Piece | Role |
|-------|------|
| `cbadmin/mediamanager` | Admin library (the `contentbox-filebrowser` module), needs `MEDIAMANAGER_ADMIN` |
| cbfs disks | Storage. The default is `contentbox` |
| `__media` route | Public delivery |
| `MediaService@contentbox` | Media root, path validation and delivery providers |

## Disks

The `contentbox` disk is registered in `config/modules/cbfs.cfc` and points to
`modules_app/contentbox-custom/_content`. The `cb_media_directoryRoot` setting is the media root used
by the providers for plain paths, so keep the two pointing at the same place.

```js
property name="diskService" inject="DiskService@cbfs";

var disk = diskService.get( "contentbox" );
disk.create( path : "reports/summary.txt", contents : "Hello", overwrite : true );
disk.exists( "reports/summary.txt" );
disk.url( "reports/summary.txt" );
disk.delete( "reports/summary.txt" );
```

In handlers, views and interceptors the `cbfs( "contentbox" )` helper does the same as `get()`.

### A Disk per Site

Each site has a `mediaDisk` (default `contentbox`), chosen in the site editor from the registered
disks. The media manager then works on that disk. Add disks to `config/modules/cbfs.cfc`, keeping the
`contentbox` one:

```js
"disks" : {
	// ... keep "contentbox"
	"marketing" : {
		provider   : "Local",
		properties : { path : getSystemSetting( "MARKETING_MEDIA_PATH" ) }
	}
}
```

cbfs also ships `Ram` and `S3` providers. Keep S3 keys in environment variables.

## Public Delivery

```
/__media/path/to/file.jpg          file under the media root
/__media/marketing:hero/a.jpg      "disk:path" on the contentbox disk or a site's media disk
```

- Paths are validated; other disks and traversal attempts return `404`.
- Anything reachable here is public. Never store private files or backups on a media disk.
- Caching headers are sent when `cb_media_provider_caching` is true; `?cbcache=true` disables them.
- There is no on the fly resizing and there are no size variants.

In a theme:

```html
<bx:output>
<img src="#cb.siteBaseURL()#__media/images/logo.png" alt="Logo">
</bx:output>
```

## Featured Images

Content stores `featuredImage` as a string path (a `disk:path` value works too).

```html
<bx:output>
<bx:if len( entry.getFeaturedImageURL() )>
	<img src="#cb.siteBaseURL()##entry.getFeaturedImageURL()#" alt="#encodeForHTMLAttribute( entry.getTitle() )#">
</bx:if>
</bx:output>
```

`cb.getContentImageURL()` returns the current page or entry image as a full URL, or the URL set with
`cb.setMetaImageURL()`.

## Media Settings

| Setting | Meaning | Default |
|---------|---------|---------|
| `cb_media_directoryRoot` | Media root folder | `/contentbox-custom/_content` |
| `cb_media_allowUploads` / `allowDelete` / `allowDownloads` | Media manager features | `true` |
| `cb_media_createFolders` | Allow new folders | `true` |
| `cb_media_acceptMimeTypes` | Allowed upload types, empty means any | empty |
| `cb_media_html5uploads_maxFileSize` | Max size in MB | `100` |
| `cb_media_html5uploads_maxFiles` | Files per batch | `25` |
| `cb_media_provider` | Delivery provider | `CFContentMediaProvider` |
| `cb_media_provider_caching` | Send caching headers | `true` |

In the setting names with slashes, each part takes the `cb_media_` prefix. Set
`cb_media_acceptMimeTypes` to the types your editors actually need, above all on web accessible media
roots.

## Media Providers

| Provider | Behavior |
|----------|----------|
| `CFContentMediaProvider` | Streams the file (default) |
| `RelocationMediaProvider` | 302 redirect to the file's public URL |
| `ForwardMediaProvider` | Fetches the public URL and streams it back |

The last two need publicly reachable file URLs. A custom provider extends `BaseProvider`:

```js
component extends="contentbox.models.media.BaseProvider" accessors="true" singleton {

	function init(){
		variables.name        = "CdnMediaProvider";
		variables.displayName = "CDN Provider";
		variables.description = "Redirects media to a CDN";
		return this;
	}

	function deliverMedia( required mediaPath ){
		location( url : "https://cdn.example.com/#arguments.mediaPath#", addToken : false );
	}

}
```

Register it from your module's `onLoad()`, then select it in the admin media settings:

```js
wirebox.getInstance( "MediaService@contentbox" )
	.registerProvider( wirebox.getInstance( "CdnMediaProvider@mymodule" ) );
```

## Events

| Event | Data |
|-------|------|
| `cbui_onMediaRequest` | `mediaPath`, `mediaProvider` |
| `cbui_onInvalidMediaRequest` | `mediaPath` |
| `fb_preFileUpload`, `fb_postFileUpload` | `path`, `fileField` (post adds `results`) |
| `fb_preFileRemoval`, `fb_postFileRemoval` | `path` |
| `fb_onFileUploadError` | `path`, `fileField`, `exception` |

The media manager also announces pre and post events for folder creation, rename and download.

```js
component {
	void function fb_postFileUpload( event, data ){
		log.info( "Media uploaded to #arguments.data.path#" );
	}
}
```

## Best Practices

1. Use cbfs disks instead of direct file functions
2. Validate any user supplied path with `mediaService.resolveMediaPath()`; it returns an empty string
   when the path must be refused
3. Restrict upload types and give `MEDIAMANAGER_ADMIN` only to trusted users
4. Size images before uploading, or use the media manager image editor
5. Back up media folders together with the database
