# Hidden settings (about:config)

Every Greasemonkey setting lives in `about:config` under `extensions.greasemonkey.`; the names below leave that prefix out. Those with a [Preferences](Preferences) checkbox or field are easiest changed there; the rest are only here.

To change one: open `about:config`, search for `extensions.greasemonkey.`, double-click the setting (or right-click › **Modify**). **Reset** brings back the default. Most take effect at once; those marked *restart* need the browser restarted.

> ⚠️ Settings marked **security** change how far scripts can reach. Leave them alone unless you know why you need the change, and don't copy them from a forum post without reading what they do.

## Set in Preferences

| Setting | Default | In Preferences |
|---------|---------|----------------|
| `update.intervalDays` | `1` | General › Check for script updates every *N* day(s) |
| `requireSecureUpdates` | `true` | General › Require secure updates |
| `requireDisabledScriptsUpdates` | `false` | General › Disabled scripts are checked for automatic updates |
| `requireTimeoutUpdates` · `timeoutUpdatesInSeconds` | `true` · `45` | General › Require timeout updates (1–60 seconds) |
| `sync.enabled` | `true` | General › Enable Pale Moon Sync for User Scripts |
| `editor` | *(empty: Scratchpad)* | General › Editor (the path of the program) |
| `globalExcludes` | `[]` | General › Global Excludes (a JSON list) |
| `newScript.template` · `newScript.removeUnused` | *(a template)* · `true` | General › New script template |
| `notification.muted.script.updated` | *(unset: shown)* | Advanced › Notify script updates (`true` = not shown) |
| `toolbarMenu.autoReload` | `false` | Advanced › Reload current tab after switching on/off a script from menu |
| `toolbarMenu.disabledScripts` | `show` | Advanced › Disabled scripts: `show`, `group` or `hide` |
| `toolbarBadge.show` · `toolbarBadge.color` | `unique` · `#d90000` | Advanced › Badge (`unique`, `total` or `none`) and Color |
| `injectInto.default` | `page` | Advanced › Injection mode: `page` or `content` ([Injection modes](Injection-modes)) |
| `api.GM_cookie.exposeHttpOnly` | `false` | Advanced › Allow GM_cookie to access HTTP-only cookies (**security**) |
| `api.GM_download.browserApi` | `false` | Advanced › Use browser download API |
| `scratchpad.enhanced` | `true` | Advanced › Enhance the Scratchpad editor |

## Only here

### Script APIs

| Setting | Default | What it does |
|---------|---------|--------------|
| `api.GM_cookie` | `true` | `false` takes `GM_cookie` away from every script. |
| `api.GM_download` | `true` | `false` takes `GM_download` away from every script. |
| `api.GM_getTab` | `true` | `false` takes away `GM_getTab`, `GM_saveTab` and `GM_getTabs` (a script's own data for each tab, as in Tampermonkey). |
| `api.object.polyfill` | `true` | The `GM.*` functions (the Promise-based API of Greasemonkey 4: `GM.getValue`, `GM.xmlHttpRequest`…). `false` leaves only the `GM_*` ones. |
| `api.window.onurlchange` | `true` | `window.onurlchange` and the `urlchange` event, for sites that change address without loading a new page. `false` turns them off. |
| `api.unsafeWindow.grant` | `false` | **security.** `true`: a script gets the page's real window as `unsafeWindow` only if it declares `@grant unsafeWindow`; without it, `unsafeWindow` is the script's own window. |
| `xmlhttprequest.allowAllHostsWithoutConnect` | `false` | **security.** A script with no `@connect` may send `GM_xmlhttpRequest` requests only to the page's own site, as in Violentmonkey and Tampermonkey. `true` lets it reach any site, as older versions did. |
| `xmlhttprequest.forceThirdPartyCookies` | `true` | **security.** A script's request to another site carries your cookies for that site, even when the browser blocks third-party cookies (as older versions did). `false` follows the browser's third-party cookie setting. |

### Script rules

| Setting | Default | What it does |
|---------|---------|--------------|
| `api.@match.hash` | `true` | `@match` patterns are tested against the whole address, `#fragment` included. `false` leaves the fragment out. |
| `api.@match.better` | `false` | A stricter `@match` parser (that of the browser's own match patterns): a pattern needs a host, except for `file:` addresses. *restart* |
| `sniffGrants` | `false` | For a script with no `@grant` line. `false`: it runs as `@grant none`, with no GM APIs. `true`: Greasemonkey guesses its grants from the GM names in its code, as very old versions did. |
| `showGrantsWarning` | `true` | Show a notice when an installed script has no `@grant` line. |

### Where scripts may run

By default scripts run on `http:`, `https:` and `ftp:` pages (and `about:blank`). These let them run on more kinds of address:

| Setting | Default | Lets scripts run on |
|---------|---------|---------------------|
| `fileIsGreaseable` | `false` | `file:` (files on your computer) |
| `dataIsGreaseable` | `false` | `data:` addresses |
| `jarIsGreaseable` | `false` | `jar:` addresses |
| `unmhtIsGreaseable` | `false` | `unmht:` (saved MHT web archives) |
| `view-sourceIsGreaseable` | `false` | `view-source:` pages |

### Installing and updating

| Setting | Default | What it does |
|---------|---------|--------------|
| `installDelay` | `2` | The install window's countdown before **Install** can be pressed, in steps of 0.4 seconds (2 = 0.8 s). It starts again when the window loses the focus. |
| `requireSecureDependencies` | `false` | **security.** `true` refuses a script whose `@require` or `@resource` comes from an `http:` address. A file whose address pins a hash (`#sha256=…`) is always checked, whatever this says. |
| `fileDependencyUrlIsDescendantOfDownloadUrl` | `false` | **security.** For a script installed from your disk: its `file:` `@require` and `@resource` files must be in its own folder or below. |
| `enableScriptRefreshing` | `true` | An installed script edited outside Greasemonkey (in another editor) is read again when a page it runs on loads. |

### Sync

| Setting | Default | What it does |
|---------|---------|--------------|
| `sync.values` | `false` | Also sync scripts' stored values (`GM_setValue`). |
| `sync.values.maxSizePerScript` | `65536` | A script whose values are bigger than this (in bytes) has them left out of Sync. |
| `sync.values.deleteNonExistentValues` | `false` | When values come in from Sync, delete the local ones the other device doesn't have. |

### Add-ons Manager and editors

| Setting | Default | What it does |
|---------|---------|--------------|
| `manager.importExport.enabled` | `true` | Show **Export All…** and **Import…** above the User Scripts list. |
| `manager.search.enabled` | `true` | Show the User Scripts list's own search box. |
| `manager.responsiveHeader.enabled` | `true` | When the window is narrow (or zoomed in), the header above the list wraps onto two rows instead of cutting off the sort buttons. |
| `manager.newScript.classicDialog.enabled` | `false` | **New...** › **Create new userscript** and **New User Script...** open the classic dialog asking for a name and namespace, instead of the editor with a named script. |
| `scratchpad.metadata` | `true` | Scratchpad's Metadata summary (its **Metadata** button), with **Enhance the Scratchpad editor** on. |
| `sourceViewer.theme` | `auto` | The source viewer's colours: `auto` (the browser's), `light` or `dark`. Its toolbar sets this. |
| `backup.asyncExport` | `true` | **Export All…** compresses in the background. `false` does it in one go (the browser may pause). |

### Changing page headers (CORS and CSP)

**security.** These rewrite security headers of the pages you visit, so a script can do what the site forbids: read another site's answers (CORS) or run code the site's Content Security Policy blocks (CSP). They weaken the site's protection for **every** page they apply to, so limit them to the sites you need, and prefer a script's own `GM_xmlhttpRequest`, which isn't bound by CORS.

All of them are off. Three switches decide whether anything happens:

1. **What to rewrite:** `cors_override` (CORS headers) and/or `csp_override` (the Content Security Policy).
2. **Where:** at least one site filter, each a switch with a JSON list in `.value`:
   - `cors_csp_override.includes` with `cors_csp_override.includes.value` (patterns as in `@include`; the default list is `["*"]`, every site)
   - `cors_csp_override.matches` with `cors_csp_override.matches.value` (as in `@match`)
   - `cors_csp_override.excludes` with `cors_csp_override.excludes.value` (sites left alone)
3. **Which parts:**
   - CORS: `cors_override.[all]`, or one header at a time: `cors_override.access-control-allow-origin` (and `-allow-headers`, `-allow-methods`, `-expose-headers`), `cors_override.x-frame-options`, `cors_override.x-content-type-options`.
   - CSP: `csp_override.[all].…`, or one directive at a time, as `csp_override.<directive>.<option>`: for example `csp_override.script-src.unsafe-eval`, `csp_override.connect-src.[source-list]` (with its `.value`, `blob: data:` by default) or `csp_override.frame-ancestors.[all-allow]`.

For example, to allow `eval` on one site only: `csp_override` = `true`, `cors_csp_override.matches` = `true`, `cors_csp_override.matches.value` = `["https://example.com/*"]`, and `csp_override.script-src.unsafe-eval` = `true`.

Scripts that need `eval` on such sites usually don't need this: in [page mode](Injection-modes), and with `@grant none`, Greasemonkey already lets them use `eval` while the page's own code stays bound by its policy.

## Kept by Greasemonkey itself

Leave these alone; Greasemonkey sets them as it goes.

| Setting | What it is |
|---------|------------|
| `enabled` | Greasemonkey on or off (the toolbar button's **Enabled**) |
| `menuCommands.collapsed` | Scripts whose commands are folded in the User Script Commands menu |
| `newScript.counter` · `newScript.namespace` | The *N* of the next "New User Script *N*"; the classic dialog's last namespace |
| `sortBy` | How the User Scripts list is sorted |
| `update.lastCheck` | When scripts were last checked for updates |
| `enqueuedRemovals` | Files to delete at the next start |
| `haveInsertedToolbarbutton` · `version` · `menuCommanderEventNameSuffix` | Startup bookkeeping |
| `backup.auto.*` | For scheduled backups, which are not in this version |
