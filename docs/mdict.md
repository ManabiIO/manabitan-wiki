---
title: Importing MDict dictionaries
description: Import MDX definitions and MDD resources into Manabitan, check the result, and troubleshoot missing images or entries.
---

# Importing MDict dictionaries

**Select the `.mdx` file and all its matching `.mdd` files together.** Manabitan starts importing as soon as you choose local files. You cannot attach resources afterward.

MDict support is experimental. Keep your originals. Manabitan converts a copy in the extension without uploading your local files to a conversion service.

## Choose the right files

The `.mdx` file contains definitions. A text-only dictionary may have just this file. If the publisher includes `.mdd` files, select them too. They can contain images, stylesheets, and other resources.

This example has three resource files. Select all four files together.

```text
Book.2024.mdx
Book.2024.mdd
Book.2024.1.mdd
Book.2024.2.mdd
```

Keep the original filenames. Here, `2024` is part of the dictionary name, and `.1` and `.2` identify additional resource volumes. If you downloaded a ZIP containing these files, extract it first. Keep a [Yomitan-format dictionary ZIP](dictionaries.md#importing-packages) zipped.

## Import local files

1. Open **Settings → Dictionaries → Configure installed and enabled dictionaries… → Import**.
2. Drop the complete set onto **Drag and drop dictionaries to import**, or click there and choose all the files in one selection.
3. Keep Settings open until installation finishes. Conversion can reach 100% while installation is still in progress.
4. Check that the dictionary appears in the installed list and is enabled for your active profile.

For offline help, click **MDict import guide and troubleshooting** in the import dialog.

## Import from a URL

1. Turn on **Advanced** in Settings and open the same **Import** dialog.
2. Under **Import from URLs**, paste a direct link to the `.mdx` file or a directory page that links to one `.mdx` file and its matching `.mdd` files.
3. Click **Add URLs**. Review **Pending URL imports**, then click **Import** to start.

URL imports make network requests. Manabitan looks for matching resource links on the same site and in the same directory. A direct MDX link can work even when Manabitan cannot find the resources. If the page lists several dictionaries or hosts resources elsewhere, download the complete set and [import the files locally](#import-local-files).

## Check the result

Open **Search** and look up a word you know the dictionary contains. Check the dictionary name on the result. Try an alternate spelling that redirects to another entry and an entry with an image or table, if available. Repeat the lookup in a fresh Search page.

**Dictionary audio is disabled during import**, even when an MDD contains recordings. You can still configure [pronunciation audio](advanced.md#audio) separately. Layout and styling may differ from the original. Scripts and interactive widgets do not carry over.

## Troubleshooting

### Images or styles are missing

Check the original download for extra MDD volumes or separate files. Manabitan cannot import an MDD by itself. If you left out a volume, first [back up your setup](dictionaries.md#backups-and-settings) and confirm you have the complete set. Remove only the affected dictionary, then import the MDX and all its MDD files together. Avoid **Delete All**, which removes other dictionaries too.

### The importer cannot match the files

Select one dictionary at a time, remove duplicates from your selection, and keep the publisher's filenames. If two dictionaries have similar names, keep their files in separate folders.

### Conversion notes appear

Save the notes before starting another import. Check installation status separately.

| Message | What to check |
| --- | --- |
| Skipped definitions | Some entries could not be converted. Try a fresh copy of the dictionary. |
| Unresolved aliases | Search for the target headword directly. Its definition may still be available. |
| Missing referenced resources | Check for omitted MDD files. The count refers to resource paths, so one missing image can affect several entries. |
| Failed resource reads | Check that the resource files are complete and belong to this edition. |

### Import fails or times out

For truncated data or an integrity error, download a fresh copy of the complete set. For a timeout, try one dictionary at a time. Some compression and encryption formats are unsupported. A compatible converter that produces a Yomitan-format ZIP may help.

### The dictionary is installed but a lookup fails

Check the active profile, the dictionary's enabled switch, and the selected language. Try an exact headword from the original dictionary and check the conversion notes for skipped definitions or unresolved aliases.

If the problem persists, [report it](support.md#reporting-a-problem) with your Manabitan version, the exact MDX and MDD filenames, any error or conversion notes, and an example headword. Omit private paths and proprietary dictionary contents.
