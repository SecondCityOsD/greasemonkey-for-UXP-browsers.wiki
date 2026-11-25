# Troubleshooting

## A script doesn't run

Check, in this order:

1. **Greasemonkey is on:** the toolbar button's menu, **Enabled** ticked.
2. **The script is on:** ticked in the toolbar menu on that page, or **Enable** in the Add-ons Manager.
3. **It's meant to run on this page:** the toolbar menu lists the scripts that run on the current page. If yours isn't there, its rules don't match the address. Open its **Options** and look at **Pages** (the script's `@match` / `@include` / `@exclude`) and **User Preferences** (your own rules), and at Preferences › **Global Excludes**.
4. **It was installed with warnings:** a `@match` Greasemonkey can't use (without a path, say: `https://example.com` instead of `https://example.com/*`) is skipped. If none of its patterns can be used, the script runs on no page. Add your own `@match` in its Options, or fix it in the editor.
5. **Its files are all there:** Options › **Externals**. "Missing" or "Waiting to download" means a `@require` the script needs isn't there yet; see [below](#a-script-is-switched-off-and-its-files-are-missing).
6. **The Browser Console** (Ctrl+Shift+J) shows the script's errors, with its name and line.

Pages Greasemonkey never runs on: `about:` pages (except `about:blank`), the browser's own pages, add-on pages, and by default `file:`, `data:` and `view-source:` addresses (see [Hidden settings](Hidden-settings#where-scripts-may-run)).

## A script runs, but the page doesn't react to it

Many scripts written for Violentmonkey or Tampermonkey give the page something to use (functions, objects) or replace the page's own functions. That only works in **page** mode, the default. If you switched to **content** (in Preferences, the script's Options or its `@inject-into`), try **page**. A script written for classic Greasemonkey may need the opposite. See [Injection modes](Injection-modes).

## A script is switched off, and its files are missing

At startup, Greasemonkey checks each script's files. A script whose files are gone (deleted, or a backup restored without them) is switched off, and the Browser Console names the missing files. It isn't removed.

- **Download Again** in its Options › **Externals** fetches every file from its address again. When they all arrive, the script is repaired and switched back on.
- Otherwise, reinstall the script from its page (GreasyFork, OpenUserJS…).

An imported script that couldn't get its files keeps trying at each start; after three failures it is switched off the same way. Importing the backup again replaces it.

## "Doesn't match its pin" / an install refused for a hash

The script pins a file's hash (`…/lib.js#sha256=…`), and the file at that address has changed. Greasemonkey refuses a file that doesn't match, because it isn't the one the author checked. The script's author needs to update the pin; until then, the script can't install or update that file. Options › **Externals** › **Integrity** shows which file it is.

## An update doesn't come

- Preferences › **Check for script updates every *N* day(s)** must not be 0; **Check now** checks at once.
- The script needs an `@updateURL` or `@downloadURL`, and with **Require secure updates** on, it must be `https://`. `@downloadURL none` means never.
- A script you edited yourself isn't updated automatically, so your changes aren't lost: its **Automatic updates** in Options is set to Off. Update it by hand from the Add-ons Manager (**Find Updates**), which asks before overwriting your edits.

## Scripts are missing after a crash or a restore

- **After a crash during an import**, the next start adds back the scripts the import had installed, with their settings.
- **Recover Orphans** appears above the User Scripts list when Greasemonkey finds script folders that its list of scripts doesn't know (`gm_scripts/<folder>` with a `.user.js` in it). It reinstalls them from those files. The folders it recovers are kept, renamed `….recovered`, until you delete them.

## Where the files are

Everything lives in your browser profile's `gm_scripts` folder (Help › Troubleshooting Information › **Profile Folder**):

| | |
|--|--|
| `gm_scripts/config.xml` | The list of scripts and their settings |
| `gm_scripts/<folder>/` | One folder per script: its `.user.js`, `@require` and `@resource` files, icon |
| `gm_scripts/<folder>.db` | The script's stored values (`GM_setValue`) |

**Open Folder** (in Scratchpad, or the Add-ons Manager's right-click **Show Containing Folder**) opens a script's folder. Edit scripts through Greasemonkey's editor or your own (Preferences › Editor) rather than by hand in `config.xml`.

## Reporting a bug

Use the [Issues](https://github.com/SecondCityOsD/greasemonkey-for-UXP-browsers/issues) page (also the toolbar menu's **Web sites...** › **Report a bug**). It helps to include:

- your browser and its version (Pale Moon or Basilisk), and Greasemonkey's version;
- the script (or a link to it) and the page you used it on;
- what the Browser Console (Ctrl+Shift+J) says.
