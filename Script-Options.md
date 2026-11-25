# Script Options

Each script has an Options window of its own. Open it with **Options** on the script's row (or its details page) in the Add-ons Manager, **Options** in Scratchpad while editing it, or Shift+right-click on the script in the toolbar menu. A window that is already open comes to the front instead of opening twice.

Changes apply when you press **OK**; **Cancel** drops them. Below the tabs, **Edit this User Script** opens it in your editor, and **Disable script** / **Enable script** switches it off or on at once.

## Settings

### Metadata

What the script says about itself: name, namespace, version, author, description, its links (homepage, its page on GreasyFork or OpenUserJS, support, contribution), where it updates from, when it was installed and last updated, and its size. Right-click a value to copy it. A script made in the editor, or dropped in from a file, shows "none (installed from a file)" for its update addresses.

### Behavior

| Setting | |
|---------|--|
| **Run at** | When it runs, instead of its `@run-at`: `document-start`, `document-body`, `document-end` or `document-idle`. |
| **No frames** · Skip child frames | Only on the top page, not in frames, whatever its `@noframes`. |
| **Inject into** | *Auto* (follow Preferences and its `@inject-into`), *Page context* or *Content (sandbox)*. See [Injection modes](Injection-modes). |
| **Allow GM_cookie to access HTTP-only cookies** | Shown for a script that uses `GM_cookie`. Only works with the same setting on in Preferences. |
| **Automatic updates** | *Default* (as the Add-ons Manager says for all add-ons), *On* or *Off*. A script you edited yourself is set to Off, so an update doesn't overwrite your changes; turning it back on asks first. A script that can't be updated (no web address, or `@downloadURL none`) says why instead. |
| **Execution position** | Its place in the order scripts run on a page ("2 of 10"). |

Your choices override the script's own metadata, and stay when the script updates.

### Pages and Permissions

Read-only: the script's own `@include`, `@match` and `@exclude`; its `@grant`, `@connect`, `@require`, `@resource` and `@antifeature`. A file whose address pins a hash shows a small **SHA** link; click it to see the hash.

## User Preferences

Your own rules for where the script runs, on top of its own: **Included Pages**, **Matched Pages** and **Excluded Pages**, each with **Add...**, **Edit...** and **Remove**. Tick **Disable this script's rules and only use the user defined ones** to replace the script's rules with yours. Your rules stay when the script updates.

## Values

What the script has stored with `GM_setValue`: each key, its type and its value. **Add…**, **Edit…** and **Delete** change them; the editor saves either **Text** (exactly as typed) or **JSON** (a number, true or false, null, a list, an object, or text in quotes). Double-click a row to edit it.

## Externals

The script's `@require` and `@resource` files, as in Violentmonkey:

| Column | |
|--------|--|
| **Type** | `@require`, or `@resource` and its name |
| **Address** | Where it comes from |
| **Size** | Its downloaded copy's |
| **State** | *Downloaded*, *Waiting to download* (an import fetches files after installing), or *Missing* |
| **Integrity** | For a file whose address pins a hash: whether the copy matches it (*SHA-256 matches* / *doesn't match*) |

- **View** (or double-click) opens a file's copy read-only in a browser tab: text in the source viewer, an image as the browser shows it.
- Right-click › **Copy Address**.
- **Download Again** fetches every file from its address again, checking pinned hashes. If a file can't be had, a working script stays as it was; a script whose files went missing is repaired and switched back on.
