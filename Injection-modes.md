Greasemonkey for UXP can run a userscript in one of two places. **Preferences › Advanced › Injection mode** chooses where scripts that use GM APIs run; each script can override it.

## The two modes

### page — as in Violentmonkey and Tampermonkey (default)

- The script runs in the page's own world, so the page **can use** what the script gives it: objects and functions put on `unsafeWindow`, hooks on the page's own functions (`fetch`, `XMLHttpRequest`…).
- Its GM APIs stay private to the script: they are never on `window` or anywhere else the page can reach.
- `window` is the script's own view of the page. Reading gives the page's properties; writing `window.x` stays private (use `unsafeWindow.x` to share with the page); `window.addEventListener()` and the like act on the real window.
- The script keeps its own `Array`, `Object`, `Promise`…, so a page that tampers with its own can't affect the script, while `instanceof` still recognises the page's objects (`unsafeWindow.list instanceof Array`).

This is how Violentmonkey and Tampermonkey run scripts.

### content — the classic Greasemonkey sandbox

- Each script runs in a sandbox of its own, apart from the page.
- It sees the page through a protective view: the browser's own DOM functions, even where the page has replaced them. The page's own variables are reached through `unsafeWindow`.
- `window.x = …` stays private to the script.
- The page **can't use** objects or functions the script gives it, unless the script hands them over with `exportFunction` or `cloneInto`.

This is how Greasemonkey has always run scripts with GM APIs (1.x–3.x, and 4.x as a WebExtension), and what Violentmonkey calls "content".

## Which one should I use?

- **page** suits most scripts today, since they are written and tested on Violentmonkey and Tampermonkey. It is the default.
- **content** is for scripts written for classic Greasemonkey that count on the sandbox (see below). Set those scripts to content in their Options, or choose content in Preferences for all of them.
- You can mix them: one default in Preferences, and a different choice for some scripts.

## Setting it

| Where | What it does |
|-------|--------------|
| Preferences › Advanced › **Injection mode** | The default for scripts with GM APIs |
| A script's Options › **Inject into** | That script only: *Auto* (follow Preferences), *Page context* or *Content (sandbox)* |
| `// @inject-into page` (or `content`, `auto`) in the script | The script author's choice |

The script's Options win over its `@inject-into`, which wins over Preferences.

Scripts with `@grant none` always run in the page: they have no GM APIs to protect.

A script can tell where it runs from `GM_info.injectInto`: `"page"` or `"content"`.

## Scripts that may not work in page mode

Some scripts written for classic Greasemonkey count on the sandbox:

- Scripts that use `wrappedJSObject` (`document.wrappedJSObject.x`, `window.wrappedJSObject`). It only exists in the sandbox's protective view. (`window.wrappedJSObject || window` still works.)
- Scripts that count on the browser's own DOM functions where the page has replaced them.
- In page mode, an `@require` that throws stops the script, as in Violentmonkey; in content mode the script still runs.

If one stops working, set it to **Content (sandbox)** in its Options, under *Inject into*.

And the other way round, a script made for Violentmonkey or Tampermonkey may not fully work in **content**, for example when:

- the page has to use something the script provides (AdGuard Popup Blocker's options page stays blank),
- the script hooks the page's own functions,
- the Browser Console shows `Permission denied to access object` or `Permission denied to access property …` from the script.

## Security

- **page**: the page can't reach the script's GM APIs. Greasemonkey is tested against a hostile page that replaces its own built-in functions, walks the caller chain and reaches the script's sandbox looking for them. But the page **can** see anything else the script shares with it: objects on `unsafeWindow`, functions the script hands it, and values the script writes on its `window`. That is the same as in Violentmonkey and Tampermonkey.
- **content**: the script is kept apart from the page.

## Notes

- **Why no "auto"?** In Violentmonkey, *auto* means page, falling back to content when the site's security policy (CSP) blocks the injection. Greasemonkey for UXP injects in a way no site policy can block, so *auto* would always be the same as page.
- `eval` and `new Function` work for scripts in both modes, even on sites whose security policy forbids them. The page's own code stays bound by its policy.

## Compared with other userscript managers

| Manager | Scripts with GM APIs run in | Other choices |
|---------|-----------------------------|---------------|
| Greasemonkey for UXP | page by default | content: globally, per script, or `@inject-into content` |
| Violentmonkey | page ("auto") by default | content, per script or globally |
| Tampermonkey | page by default | an isolated mode in its settings |
| Greasemonkey 4 (WebExtension) | content, always | none |
