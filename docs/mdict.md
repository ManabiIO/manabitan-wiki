---
title: Importing MDict dictionaries
description: Import MDX definitions and MDD resources into Manabitan, check the result, and troubleshoot missing images or entries.
---

# Importing MDict dictionaries

**Choose the `.mdx` file and all matching `.mdd` files together.** Local import starts immediately. You cannot attach resources later.

[Choose files](#choose-the-right-files) · [Import from a URL](#import-from-a-url) · [Troubleshooting](#troubleshooting)

## Import local files

1. Open **Settings → Dictionaries → Configure installed and enabled dictionaries…** and click **Import**.
2. Drop the complete set into the dialog, or click the drop area and select all the files at once. A text-only dictionary may have just an `.mdx` file.
3. Keep Settings open until the dictionary appears in the installed list. Conversion can reach 100% before installation finishes.
4. Enable the dictionary in your active profile and [check a lookup](#check-the-result).

MDict support is experimental. Keep the originals. Manabitan converts a copy locally without uploading your files. For offline help, open **MDict import guide and troubleshooting** in the import dialog.

## Choose the right files

The `.mdx` file contains definitions. Matching `.mdd` files can supply images, stylesheets, and [linked media](#media-links-and-playback).

If a ZIP contains an MDX file, extract it and any matching MDD files first. A [Yomitan-format dictionary ZIP](dictionaries.md#importing-packages) is ready to import as downloaded.

Keep the publisher's filenames and select files from the same folder. For this example, choose all four files in any order.

```text
Book.2024.mdx
Book.2024.mdd
Book.2024.1.mdd
Book.2024.2.mdd
```

Here, `2024` belongs to the dictionary name. The last two files are extra resource volumes.

## Import from a URL

1. Turn on **Advanced** in Settings. Open **Dictionaries → Configure installed and enabled dictionaries… → Import**.
2. Under **Import from URLs**, paste a direct MDX link or a directory page listing one MDX and its matching MDD files. Use one URL per line. Omit individual MDD links.
3. Click **Add URLs** to download the files. Under **Pending URL imports**, check each filename and resource count. The example above should show **MDX dictionary with 3 matching MDD files**. **MDX dictionary** alone means no resource files were found.
4. If every set is complete, click **Import** to install all pending dictionaries. Then [check the result](#check-the-result).

**Expected more MDD files?** A direct MDX link can work even if the server hides the directory listing. Manabitan only finds resource links in the same directory on the same site. In **Pending URL imports**, click **Remove** beside the incomplete set. This leaves the other downloads ready to install. Then [import the complete set locally](#import-local-files).

If your version has no **Remove** button, wait until all downloads and imports finish. Reloading Settings clears **all** pending downloads. You will need to add any other URLs again.

**Only some URLs downloaded?** Check the pending list before retrying. If the failed links remain in the text box, correct them and click **Add URLs** again. For an MDD error, use the matching MDX link or the directory page.

## Check the result

Open **Search** from the Manabitan toolbar menu. Look up a word from the original dictionary and check the dictionary name beside the definition. If available, try an alternate spelling and an entry with an image or table. Repeat the lookup in a fresh Search page.

### Media links and playback

A definition can link directly to a file in the MDD, such as a WAV recording. Click the link to open the file in a new tab. Playback depends on the file format and your browser.

The Settings importer disables MDict `sound://` links and embedded `<audio>` players. Their labels may still appear in the definition. To use the pronunciation button, [configure an audio source](advanced.md#audio) separately.

## Troubleshooting

### Images or styles are missing

Check the original download for extra MDD volumes. If you already included them all, check the [conversion notes](#conversion-notes-appear). Some dictionaries rely on separate files, scripts, or interactive widgets that Manabitan cannot import. Layout and styling may differ.

If you left out a volume, you need to import the complete set again.

1. Confirm you have all the source files and [back up your setup](dictionaries.md#backups-and-settings).
2. In the installed list, open the **⋮** menu beside the affected dictionary and choose **Delete**. Check the dictionary name and affected profiles before confirming. **Delete All** removes other dictionaries too.
3. [Import the complete set](#import-local-files) and check the dictionary in each profile that used it.

### The importer cannot match the files

Choose one dictionary at a time and remove duplicate selections. An MDD needs a matching MDX in the same selection. Exact names take priority. For example, if you select both `Book.mdx` and `Book.1.mdx`, Manabitan pairs `Book.1.mdd` with `Book.1.mdx`.

### Conversion notes appear

Save the notes before the next import clears them. Check the installed list separately to confirm installation.

| Conversion note | What to check |
| --- | --- |
| Skipped definitions | Some entries could not be converted. Try a fresh copy of the dictionary. |
| Unresolved aliases | Search for the target headword directly. Its definition may still be available. |
| Missing referenced resources | Check for omitted MDD files. The count refers to resource paths, so one missing image can affect several entries. |
| Failed resource reads | Check that the resource files are complete and belong to this edition. |

### Import fails or times out

**One dictionary failed to convert.** Manabitan can still install other dictionaries in the same batch. Wait for the import to finish, then check the installed list and [try a lookup](#check-the-result). Retry only the missing dictionaries, each with its matching MDD files.

**Settings could not read a dropped file.** A file read error stops the entire drop before import begins. Use the file picker to retry each dictionary from the drop. Select its MDX and all matching MDD files together, even if the error named only one file.

For truncated data or an integrity error, download a fresh copy of the complete set. For a timeout, try one dictionary at a time. Some compression and encryption formats are unsupported. A compatible converter that produces a Yomitan-format ZIP may help.

### The dictionary is installed but a lookup fails

Check the active profile, the dictionary's enabled switch, and the selected language. Try an exact headword from the original dictionary and check the conversion notes for skipped definitions or unresolved aliases.

If the problem persists, [report it](support.md#reporting-a-problem) with your Manabitan version, the exact MDX and MDD filenames, any error or conversion notes, and an example headword. Omit private paths and proprietary dictionary contents.
