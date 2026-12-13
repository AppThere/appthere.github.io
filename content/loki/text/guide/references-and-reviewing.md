+++
title = 'References and reviewing'
description = 'Tables of contents, notes, citations, comments, tracked changes, spelling, reading aloud and mail merge in Loki Text.'
lead = 'Build the parts of a long document, work on it with others, and check it before it goes out.'
weight = 40
+++

## Tables of contents

A table of contents is built from the headings in your document, so first give your headings the **Heading 1**, **Heading 2** and **Heading 3** styles (see [Styles](/loki/text/guide/writing-and-formatting/#styles)).

- **References › Table of Contents** inserts one at the caret.
- **Update Table** brings it up to date after you change the document. It doesn't change by itself.
- **Add Text** sets the level a paragraph has in the table without changing its style.
- **Remove Table of Contents** takes it out.

## Footnotes and endnotes

**Insert Footnote** puts a note at the foot of the page, and **Insert Endnote** one at the end of the document, with a number at the caret. **Next Footnote** moves between them and **Show Notes** goes to the notes. **Convert Notes** turns footnotes into endnotes or back, and **Footnote and Endnote** sets their numbering and place.

## Captions, indexes and other lists

- **Insert Caption** numbers a figure, table or equation ("Figure 1"), and **Insert Table of Figures** lists the captions.
- **Mark Entry** marks a word for the index, **Insert Index** builds the index, and **Update Index** refreshes it.
- **Mark Citation** and **Insert Table of Authorities** list the legal sources cited in a document.

## Citations and bibliography

**References › Citations & Bibliography** keeps a list of sources in the document:

- **Manage Sources** adds and edits sources (books, articles, websites and so on);
- **Insert Citation** cites a source at the caret, in the **Style** you choose;
- **Bibliography** lists the sources you cited.

### With Zotero

On the desktop, the **Citations** tab works with the free reference manager [Zotero](https://www.zotero.org), running on the same computer. **Add/Edit Citation** and **Add/Edit Bibliography** open Zotero's own windows to choose sources; **Add Note** adds a citation in a footnote; **Refresh** updates every citation; **Unlink Citations** turns them into plain text; and **Document Preferences** sets the citation style. While Zotero is working, the status bar says so, and any question Zotero asks appears as a dialog.

On Android and iPhone or iPad, these commands say that there is no Zotero on the device. With Zotero, the commands have no keyboard shortcuts and can't be added to the ribbon or given keys. This has been tried against a stand-in for Zotero, not yet against Zotero itself.

## Comments

- **New Comment** (in Review › Comments, in the menu over the page, or **Ctrl+Alt+M**) adds a comment on the selection. Your name on comments and changes comes from File › Options › General › **User name**.
- The **Comments** pane lists them all. Each comment has **Reply**, **Edit**, **Resolve** (or **Reopen**), **Delete** and **Go to**.
- **Next** and **Previous** move between comments, and **Show Comments** shows or hides them on the page.
- **Delete** in Review › Comments removes the comment at the caret, every resolved comment, or every comment.

## Tracking changes

Turn on **Review › Track Changes** (**Ctrl+Shift+E**) to record every insertion, deletion and formatting change with who made it and when.

- **Display for Review** shows or hides the markup. With it hidden, you see the document as it would be with the changes made.
- **Show Markup** chooses which kinds of changes are marked.
- **Accept** and **Reject** decide the change at the caret and move to the next; their menus also decide just this change, or every change in the document. **Next Change** and **Previous Change** move between them.
- The **Reviewing** pane lists every change, with Accept and Reject for each.
- **Track Changes Options** sets how insertions, deletions, moves and changed lines are marked and colored, and whether formatting and moves are tracked.

## Spelling, grammar and words

- Words that may be misspelled are underlined as you type. Right-click, or press and hold, for suggestions, **Ignore All** and **Add to Dictionary**.
- **Review › Spelling & Grammar** (**F7**) goes through the document's possible mistakes one by one. **Proofing Issues** lists them.
- **Thesaurus** (**Shift+F7**) shows synonyms of the word at the caret. Synonyms also appear in the menu over the page.
- **Word Count** gives the counts of pages, words, characters, paragraphs and lines. The status bar always shows the word count.
- **Language** sets the language a passage is checked in.

Spelling dictionaries come with the app. File › Options › Proofing can point the app to a folder of your own dictionaries (Hunspell `.aff` and `.dic` files), and to a custom dictionary file.

## Accessibility

**Review › Check Accessibility** looks for problems that make a document hard to use with a screen reader or other assistive technology, such as pictures without alt text. The **Accessibility** pane lists them, and the **Alt Text** pane is a quick way to describe every picture and shape.

## Reading aloud

**Review › Read Aloud** reads the document from the caret, selecting each sentence as it goes so the page follows along. A bar appears with **Play**/**Pause**, **Previous** and **Next** sentence, and **Stop**. **Reading Speed** sets the pace, and **Skip Citations and Bibliography** leaves those out.

- **Android:** the device's own text-to-speech voice reads.
- **Desktop:** the engine's built-in voice reads.
- **iPhone and iPad:** uses the system voice; untried.

## Comparing documents

**Review › Compare** compares this document with a revised version and shows the differences as tracked changes. **Combine** brings two people's changes to the same document together. Each asks for the other document.

## Restricting editing

**Review › Restrict Editing** limits what others can change: reading only, adding comments, making tracked changes, or filling in forms, optionally with a password to lift the limit. To require a password to open a document, see [Passwords](/loki/text/guide/files/#passwords).

## Mail merge

The **Mailings** tab makes letters, envelopes or labels for a list of people.

1. **Start Mail Merge** chooses the kind of document.
2. **Select Recipients** picks a list. **Edit Recipient List** opens the list as a table: **Add field** adds a column, **Add record** adds a person, and you can filter and sort it.
3. Put fields in the document with **Insert Merge Field**, **Address Block** and **Greeting Line**. **Rules** adds conditions, and **Highlight Merge Fields** shows where the fields are.
4. **Preview Results** shows the document filled in for each person, with buttons to move through them and **Find Recipient**.
5. **Check for Errors**, then **Finish & Merge** makes the documents or prints them.

**Envelopes** and **Labels** set up a single envelope or a sheet of labels.

[Back to the Loki Text user guide](/loki/text/guide/)
