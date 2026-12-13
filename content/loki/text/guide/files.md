+++
title = 'Files'
description = 'Open, save, export and print documents in Loki Text, start from templates, recover unsaved work, and the file formats it reads and writes.'
lead = 'Open, save, export and print documents, and get back work you didn’t save.'
weight = 60
+++

## Opening a document

**File › Open…** (**Ctrl+O**) or **Open…** on the start screen asks for a document with your device's own file picker. You can also reopen a document from **Recent** on the start screen.

If the window already has a document in it, the other document opens in a window of its own; a blank, untouched window is reused. Where there is only one window (iPhone and iPad), the app first asks what to do with unsaved changes.

On Android and ChromeOS, Loki Text keeps permission to reach the documents you pick, so it can reopen them from the Recent list later. Some storage providers don't allow that; the app then reopens the copy it made when you last opened the document.

**Password-protected documents can't be opened yet.** The engine can read them, but the app doesn't yet ask for the password.

## Saving

- **Save** (**Ctrl+S**) writes the document back to its file. A new document asks where to save it first, and suggests a Word document (`.docx`).
- **Save As…** saves under a new name or in a new place, and the document from then on is that file. The format comes from the file name's extension. If you choose a format that can't hold everything in the document (plain text, for example), the app keeps the document marked as unsaved and offers **Save as Word Document** when you close it, so nothing is lost by accident.
- **Export a Copy…** writes a copy in another format, a Word document, an OpenDocument text file (`.odt`) or Rich Text Format (`.rtf`), and leaves the document you are working on, and its own file, as they are. This is the safest way to send someone a document in another format.

If you close a window or open another document with unsaved changes, Loki Text asks whether to **Save**, **Don't save** or **Cancel**.

### Saving on Android, iPhone and iPad

Phones and tablets hand apps documents rather than ordinary files, so Loki Text writes into its own storage first and then sends the result to the document you picked. While that is going on:

- the status bar says **Saving…**, and the window waits to close or change documents until the save is finished;
- the document stays marked as unsaved until your file holds all of it;
- if sending fails, a dialog says so, and the work that didn't reach your file is kept; when you next open the document, that version opens as unsaved, and says so.

This has been tried on Android with files on the device. It is untried with cloud storage providers, and on iPhone and iPad.

## Exporting

- **File › Export PDF…** writes a PDF of the document.
- **File › Export Page as PNG…** writes the current page as a picture.
- **Print Markup** (File › Print) chooses whether comments and tracked changes show in exported PDFs and pictures.

## Printing

**File › Print…** (**Ctrl+P**) opens the Print dialog, with a preview of the pages and these options:

- which pages: all, the current page, the selection, or pages you list (like `1-3,5`),
- odd pages, even pages or both,
- how many pages on each sheet, the paper size and the number of copies,
- what the print comes to, for example "3 pages on 2 sheets".

The dialog then hands a PDF to the system:

- **Android and ChromeOS**: the system print dialog, where you choose the printer.
- **Desktop**: the system's print command, or, where the system only offers to open PDFs, your PDF viewer, which has its own Print button.
- **iPhone and iPad**: the system print sheet; untried.

The preview shows the pages the window has already drawn, so a page far from where you are may show only its number.

## Templates

A template is a document to start new documents from.

- **File › New from Template…** opens the template gallery: **Blank document**, a sample studio handbook, **Letter**, **Résumé** and **Report**, with a picture of each first page. Your own templates are listed under **Personal**. **Search templates** finds one by name and **Browse for a template…** opens one from anywhere.
- **File › Save as Template…** saves the current document as a template (`.dotx`).
- Your templates are kept in the app's Templates folder, or the folder set in File › Options › Save › **Personal templates folder**.

## Recent documents

The start screen lists the documents you have opened or saved, newest first, with their folder and when you last opened them. **Remove** takes one off the list; the file isn't touched.

## Recovering unsaved work

While you work, Loki Text keeps a copy of your unsaved changes in its own storage: at most every ten seconds, and straight away when the app goes out of sight. If the app stops before you save, because it crashed, your device closed it, or the battery ran out:

1. Open Loki Text again. The start screen lists the work under **Unsaved documents**. **File › Recover Unsaved Documents…** shows the same list at any time.
2. Choose **Restore**. The work opens as an unsaved document.
3. Save it.

Choosing **Don't save** when you close a document deletes its recovery copy. This has been tried on an Android device by typing, waiting, closing the app from the system and restoring.

## Passwords

**File › Info › Protect Document › Encrypt with Password** saves the document encrypted, so it needs the password to open. This works for Word documents and OpenDocument text files. Remember that Loki Text can't yet open password-protected documents itself.

## Document information

- **File › Info** shows the document's facts: its file, whether it is saved, its pages, words, paragraphs and sections, whether changes are tracked, whether it has a password, and when it was created and last changed, and by whom.
- **File › Properties…** edits its title, subject, author, keywords, category and comments.
- **Check Compatibility** reports anything that older word processors may not show the same way, and **Inspect Document** finds comments, tracked changes, document properties, hidden text and headers and footers before you share a document, and can remove them.

## File formats

| Format | Extensions | Open | Save and Save As | Export a Copy |
|---|---|---|---|---|
| Word document, macro-enabled document and templates | `.docx`, `.docm`, `.dotx`, `.dotm` | Yes | Yes, keeps everything | `.docx` |
| Older Word document and template | `.doc`, `.dot` | Yes | No; save as `.docx` | |
| OpenDocument text and template | `.odt`, `.ott`, `.fodt` | Yes | Yes | `.odt` |
| Rich Text Format | `.rtf` | Yes | Yes | `.rtf` |
| Web page | `.html`, `.htm`, `.mht`, `.mhtml` | Yes | `.html` | |
| Markdown | `.md`, `.markdown` | Yes | Yes | |
| Plain text | `.txt` | Yes | Yes | |
| LaTeX | `.tex`, `.latex`, `.ltx` | Yes | `.tex` | |
| Word XML document | `.xml` | Yes | Yes | |
| PDF | `.pdf` | No | Export PDF | |
| PNG picture | `.png` | No | Export Page as PNG | |

Only the Word package formats keep everything a document can hold. Every other format keeps what it is able to, and the app warns you as described in [Saving](#saving). Files are recognized by their contents as well as their names, so a file with the wrong extension usually still opens.

[Back to the Loki Text user guide](/loki/text/guide/)
