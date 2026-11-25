# Backups and importing

**Export All…** and **Import…** are above the User Scripts list in the Add-ons Manager (Tools › Add-ons › User Scripts).

## Export All…

Saves every installed script into one `.zip` file. It holds, for each script:

- its `.user.js`;
- its settings: on or off, your own rules (User Preferences), Run at / No frames / Inject into, automatic updates, its update addresses, the HTTP-only cookie choice, and when it was first installed and when this version was;
- its stored values (`GM_setValue`);
- its `@require`, `@resource` and icon files, so a restore works even when their addresses no longer do.

It also carries some of your Preferences: update checks, the new script template, and a few more of the same kind. The editor's path and Sync are left out, as they belong to one computer.

The file's layout follows Violentmonkey's and Tampermonkey's, so either can read the scripts in it.

## Import…

Reads a `.zip` made by **Export All…** here, or by Violentmonkey or Tampermonkey (their settings for each script are translated: rules, on/off, updates, stored values).

- Scripts install at once, and the list shows them when the import is done. **Import…** shows its progress meanwhile, and the browser stays usable.
- Scripts whose files weren't in the backup install first and fetch their `@require` files and icons afterwards, a few at a time; they start working as those arrive. The summary at the end says how many are still fetching.
- A script that's already installed (same `@name` and `@namespace`) is skipped, unless the installed copy is broken or still waiting for its files: then the backup's replaces it.
- A file that can't be downloaded is tried again at the next start; after three failures, the script is switched off (see [Troubleshooting](Troubleshooting#a-script-is-switched-off-and-its-files-are-missing)).
- If the browser closes or crashes during an import, the scripts it had installed are kept, with their settings, and the ones still fetching files get them at the next start. Import the backup again for the rest.

## Recover Orphans

If Greasemonkey finds script folders in its `gm_scripts` folder that its list of scripts doesn't know (after a crash, or a profile copied without its `config.xml`), **Recover *N* orphan(s)...** appears above the User Scripts list. It reinstalls those scripts from their folders, using the `@require` files already there. A recovered folder is kept, renamed `….recovered`, until you delete it; the list says which were recovered and which couldn't be.

## Sync

With Preferences › **Enable Pale Moon Sync for User Scripts**, your scripts follow you to your other devices through the browser's Sync. Their stored values only do with `sync.values` on in `about:config` (see [Hidden settings](Hidden-settings#sync)).
