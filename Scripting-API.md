# Scripting API and metadata

What a user script can use in Greasemonkey for UXP: its metadata keys and its GM APIs. Scripts written for Violentmonkey or Tampermonkey run as they are in most cases; the differences are listed at the end.

## Metadata

The block at the top of a script, between `// ==UserScript==` and `// ==/UserScript==`. Lines may be indented.

### What it is

| Key | |
|-----|--|
| `@name` · `@namespace` | Together they identify the script: no two installed scripts may share both. `@name:de` and the like give a translated name. |
| `@description` · `@version` · `@author` · `@copyright` | Shown in the Add-ons Manager and Options. `@description:de` and the like are translations. |
| `@icon` · `@icon64` | The script's icon (an address, or a `data:image/…` one). `@icon64` is used when there is no `@icon`. |
| `@homepageURL` (or `@homepage`, `@website`, `@source`) · `@supportURL` · `@contributionURL` | Links in the Options window. |
| `@antifeature` | Something the script does that you may not want (ads, tracking, mining…), shown at install and in Options. |

### Where and when it runs

| Key | |
|-----|--|
| `@match` | A match pattern, as in Chrome and Violentmonkey: `*://*.example.com/*`. `http*://` stands for http and https. A pattern Greasemonkey can't use (no path, say) is skipped with a warning; the rest of the script installs. |
| `@include` · `@exclude` | Addresses with `*` wildcards (`.tld` stands for any top-level domain: `https://www.google.tld/*`), or a regular expression between slashes. |
| `@exclude-match` | A match pattern where the script doesn't run. |
| `@run-at` | `document-start` (before the page's own scripts), `document-body` (when `<body>` appears), `document-end` (when the page is parsed; the default) or `document-idle` (just after `document-end`). |
| `@noframes` | Not in frames, only the top page. |
| `@inject-into` | `page`, `content` or `auto`: see [Injection modes](Injection-modes). |
| `@topLevelAwait` | Lets the script use `await` outside a function. |

A script with no `@match` or `@include` runs everywhere. Preferences › **Global Excludes** and the script's own Options (your rules) come on top of these.

### What it may use

| Key | |
|-----|--|
| `@grant` | The GM APIs it uses, one per line (`@grant GM_getValue`). Either form gives both: `@grant GM.getValue` also gives `GM_getValue`. `@grant none` gives no GM API and runs the script in the page itself. `@grant window.close`, `window.focus` and `window.onurlchange` are accepted too. A script with no `@grant` at all runs as `@grant none`. |
| `@connect` | The sites `GM_xmlhttpRequest` may reach besides the page's own: a host (`example.com`, which includes its subdomains), `self` (the page's site), `localhost` (this computer), or `*` for any site on the web (your own computer and local network still need their own line). Without `@connect`, only the page's own site. Redirects are checked too. |
| `@require` | A library loaded before the script. Downloaded once, at install. |
| `@resource name address` | A file the script reads with `GM_getResourceText` or `GM_getResourceURL`. Downloaded at install. |

An `@require` or `@resource` address may pin the file's hash, as in Tampermonkey: `…/lib.js#sha256=<hex>` or `#sha256-<base64>` (also sha384, sha512). A file that doesn't match is refused, and the install with it.

### Updates

| Key | |
|-----|--|
| `@updateURL` | Where to look for a newer `@version` (often a `.meta.js`). |
| `@downloadURL` (or `@installURL`) | Where the new version comes from. `@downloadURL none`: the script is never updated. |

## GM APIs

Each is available as `GM_name` and as `GM.name` (the Greasemonkey 4 form, which returns a Promise), once granted. `GM_info` and `GM.info` are always there.

| API | What it does |
|-----|--------------|
| `GM_info` | About the script and Greasemonkey: `script` (its metadata), `scriptMetaStr`, `scriptHandler`, `version`, `uuid`, `scriptWillUpdate`, `injectInto` (where it actually runs: `page` or `content`), `platform` (`os`, `arch`…), `userAgent`. |
| `GM_getValue(key, default)` · `GM_setValue(key, value)` · `GM_deleteValue(key)` · `GM_listValues()` | The script's own stored values: text, numbers, true/false, lists and objects. |
| `GM_getValues` · `GM_setValues` · `GM_deleteValues` | Several at once (an object of keys and values, or a list of keys). |
| `GM_addValueChangeListener(key, fn)` · `GM_removeValueChangeListener(id)` | Called when a value changes, in this tab or another: `fn(key, oldValue, newValue, remote)`. |
| `GM_getResourceText(name)` · `GM_getResourceURL(name)` | An `@resource`'s text, or an address the page can load it from. (`GM.getResourceUrl` in the `GM.` form.) |
| `GM_addStyle(css)` | Adds a `<style>`; returns it. |
| `GM_addElement([parent,] tag, attributes)` | Adds an element (`script`, `style`, `img`…); a `<script>` or `<style>` passes sites' strict security policies. |
| `GM_xmlhttpRequest(details)` | A request to any site allowed by `@connect`, with your cookies for it: `method`, `url`, `headers`, `data`, `responseType`, `timeout`, `anonymous`, `user`/`password`, `overrideMimeType`, `redirectionLimit`, `context`, and `onload`, `onerror`, `onprogress`, `onreadystatechange`, `ontimeout`, `onabort`, `upload.on…`. Returns an object with `abort()`. |
| `GM_download(details)` or `(url, name)` | Saves a file: `url`, `name`, `headers`, `saveAs`, `conflictAction`, `timeout`, `onload`, `onerror`, `onprogress`, `ontimeout`, `onabort`. Where it goes: see Preferences › **Use browser download API**. |
| `GM_cookie.list(details, cb)` · `.set(details, cb)` · `.delete(details, cb)` | The site's cookies, as in Tampermonkey. HTTP-only cookies only when both Preferences and the script's Options allow it. |
| `GM_openInTab(url, options)` | Opens a tab: `active`, `insert`, `setParent` (or `true` for a background tab). Returns an object with `close()`, `closed` and `onclose`. |
| `GM_notification(details)` or `(text, title, image, onclick)` | A notification: `text`, `title`, `image`, `timeout`, `tag`, `silent`, `highlight`, `onclick`, `ondone`. |
| `GM_setClipboard(data, type)` | Copies to the clipboard: text, or `html` (as `"html"` or `{type: "html"}`). |
| `GM_registerMenuCommand(name, fn, options)` · `GM_unregisterMenuCommand(id)` | A command in the toolbar menu's **User Script Commands**: `options` may give `id`, `title`, `accessKey`, `autoClose`. |
| `GM_getTab(cb)` · `GM_saveTab(tab)` · `GM_getTabs(cb)` | An object of the script's own for each tab, kept while the tab is open (as in Tampermonkey). |
| `GM_log(…)` | Writes to the Browser Console. |
| `GM_windowClose()` · `GM_windowFocus()` | Closes or focuses the tab (also as `window.close` / `window.focus` grants). |
| `unsafeWindow` | The page's own `window`, its variables and functions. |
| `window.onurlchange` | With `@grant window.onurlchange`: an event when a single-page site changes its address without loading a new page. |

## Compared with Violentmonkey and Tampermonkey

- **Where scripts run.** As in both, scripts with GM APIs run in the page's own world by default; the classic Greasemonkey sandbox is a choice away. See [Injection modes](Injection-modes).
- **Not supported:** Tampermonkey's `GM_webRequest`, `GM_audio`, `@sandbox`, `@webRequest` and `@run-at context-menu`. Such a key is ignored; such a function isn't there.
- **`@unwrap`** is accepted but changes nothing.
- **Sites' security policies:** `eval` and `new Function` work in scripts, in both modes, on sites whose policy forbids them; the page's own code stays bound by its policy.
