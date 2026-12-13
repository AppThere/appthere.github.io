+++
title = 'Writing and formatting'
description = 'Type, select, find and format text in Loki Text: fonts, paragraphs, lists, styles, page setup, headers and footers.'
lead = 'Type, select and find text, and shape how it looks on the page.'
weight = 20
+++

## Typing and selecting

Shortcuts in this guide are written for Windows, Linux, ChromeOS and Android. On a Mac, use **⌘** for **Ctrl** and **Option** for **Alt**; a few keys differ, as [Keyboard shortcuts](/loki/text/guide/commands-and-shortcuts/#keyboard-shortcuts) lists.

Type anywhere in the document. **Enter** starts a new paragraph and **Shift+Enter** a new line in the same paragraph. **Ctrl+Enter** starts a new page.

To select text:

- with touch, tap twice for a word and three times for a paragraph, or press and hold a word, then drag the handles at each end;
- with a mouse, drag, double-click for a word or triple-click for a paragraph. Hold **Ctrl** and click for a sentence, and hold **Alt** and drag to select a column of text. Clicking in the left margin selects lines;
- with the keyboard, hold **Shift** while you move the caret. **Ctrl+A** selects everything.

Typing over a selection replaces it. You can turn that off in File › Options › Advanced, where you can also turn on overtype.

**Undo** (**Ctrl+Z**) and **Redo** (**Ctrl+Y**) are on the Quick Access Toolbar. **Repeat** does the last action again at the caret.

## The clipboard

**Cut**, **Copy** and **Paste** are on Home › Clipboard, in the menu over the page, and on **Ctrl+X**, **Ctrl+C** and **Ctrl+V**. The Paste button's menu also has:

- **Keep Text Only**, which pastes plain text in the formatting around the caret,
- **Merge Formatting**, which keeps bold, italic and the like but takes the font and paragraph from where you paste,
- **Paste Special…**, which asks which form of what you copied to paste.

Formatting comes with text you copy and paste within Loki Text. Between Loki Text and other apps, only the plain text goes across for now.

The **Clipboard** pane (the corner of Home › Clipboard) keeps a list of what you have copied in this session, so you can paste an older item, paste them all, or clear the list.

**Format Painter** copies the formatting of the selection. Then select other text to give it the same formatting.

## Find, replace and go to

- **Find** (**Ctrl+F**) opens a bar above the page. Type, then step through the matches with the arrows. Turn on **Match case**, **Whole word** or **Regex** (regular expressions) to narrow the search.
- **Replace** (**Ctrl+H**) adds a **Replace with** box. **Replace** changes the current match and says how many are left; **All** changes every match.
- **Go To** (**F5** or **Ctrl+Alt+G**) jumps to a page, a paragraph number or a bookmark.
- **Find Next** (**Ctrl+G** or **F3**) and **Find Previous** (**Ctrl+Page Up**) repeat the last search without the bar.
- **Esc** closes the bar.

The **Navigation** pane (View › Show › Navigation Pane) has a search box too, and lists the document's headings so you can jump to them, and fold and unfold them in the list. Headings appear there once you use the Heading styles.

## Character formatting

Home › Font has the font and size boxes, **Increase** and **Decrease Font Size**, bold, italic, underline (with double, words-only and colored underlines in its menu), strikethrough, subscript and superscript, font color, highlight color, **Change Case**, **Text Effects** and **Clear All Formatting**.

The **Font** dialog (the corner of Home › Font, or **Ctrl+D**) sets the font, size, color, bold, italic, underline, strikethrough, subscript and superscript, small caps, all caps, hidden text and character spacing in one place. Character scale and position are commands of their own (search for them), and start blank.

**Missing fonts.** If a document asks for a font your device doesn't have, Loki Text draws it with a close substitute and keeps the font's name in the document, so the right font is used again on a device that has it. Some substitutes, such as Carlito for Calibri, take up the same space as the original; others don't, so line and page breaks can differ from where the document was made. To see which fonts are missing and what is drawn instead, search for **Missing Fonts** in the [list of all commands](/loki/text/guide/commands-and-shortcuts/#finding-any-command). To use the fonts installed on your device, run **Load System Installed Fonts…** (Home › Font). **Add Font…** adds a font file of your own.

## Paragraphs

Home › Paragraph has alignment (left, center, right, justify), line and paragraph spacing, indents, bullets, numbering and multilevel lists, shading and borders, sorting, and **Show/Hide ¶**, which shows paragraph marks, spaces and tabs.

The **Paragraph** dialog (the corner of Home › Paragraph or Layout › Paragraph) sets:

- alignment,
- left, right and first-line indents,
- space before and after, line spacing, and whether to leave out space between paragraphs of the same style,
- line and page breaks: **Widow/orphan control**, **Keep with next**, **Keep lines together** and **Page break before**.

Other paragraph dialogs:

- **Tabs** sets tab stops with their alignment and leader, clears them, and sets the default spacing. On wider windows the ruler also sets tabs (see [Views and windows](/loki/text/guide/views-and-windows/#the-ruler)).
- **Borders and Shading** (Home › Borders › Borders and Shading…) draws lines on the paragraph's sides and fills it with a color, with a preview. It has no page border or "apply to text" settings yet; for page borders, use Design › Page Borders.

**Paragraph Tools** (Home › Paragraph) tidy pasted text: they convert line breaks to paragraphs, remove blank paragraphs, leading and extra spaces, and convert between spaces and indents.

## Lists

**Bullets** and **Numbering** start a list, or end it when the paragraph is already in one. **Tab** at the start of a list item moves it down a level, and **Shift+Tab** moves it back up. **Increase Indent** and **Decrease Indent** do the same.

For your own designs, use **Define New Bullet**, **Define New Number Format** and **Define New Multilevel List**. **Restart at 1** and **Set Numbering Value** change where numbering starts.

## Styles

A style is a named set of formatting, such as Heading 1 or Normal. Styles keep a document consistent, build its table of contents, and fill the Navigation pane.

- **Apply a style** from the gallery in Home › Styles, which shows each style as it looks. **Ctrl+Alt+1**, **2** and **3** apply Heading 1, 2 and 3, and **Ctrl+Shift+N** applies Normal.
- **The Styles pane** (the corner of Home › Styles) lists every style.
- **Manage Styles** shows the document's styles, sorted as recommended or alphabetically, with **New…**, **Modify…** and **Delete**.
- **Modify Style** changes a style's font, size, color, bold and italic, spacing, whether it shows in the gallery, and whether it is hidden. An empty box leaves that setting to the style it is based on.
- **New Style** makes a paragraph, character, linked or table style, optionally starting from the selection's formatting.
- **Update Style to Match Selection** makes a style look like the selected text.
- **Style Inspector** shows which styles and direct formatting make up the text at the caret.

## Page setup

Layout › Page Setup sets **Margins**, **Orientation**, paper **Size**, **Columns**, **Breaks** (page, column and section breaks), **Line Numbers** and **Hyphenation**. The **Page Setup** dialog (the corner of the group) sets the margins and gutter, orientation, paper size and vertical alignment in one place, and warns when the margins leave no room for text.

**Columns › More Columns…** opens the Columns dialog: presets, the number of columns, each column's width and spacing, equal widths, a line between columns, which part of the document it applies to, and a picture of the page.

A section break starts a new section, which can have its own margins, orientation, columns, and headers and footers.

## Headers, footers and page numbers

- **Insert › Header** or **Footer** adds one in a ready-made design (Blank, Blank with three columns, or Title).
- **Insert › Page Number** puts the page number at the top or bottom of the page, on the left, center or right. **Format Page Numbers** sets the number style and where numbering starts.
- To edit a header or footer, double-click or tap twice on it. The **Header & Footer** tab then offers **Different First Page**, **Different Odd & Even Pages**, **Link to Previous** (for sections), moving to the next or previous section, and **Close Header and Footer**. Double-clicking the body text also closes it.

## Document design

The **Design** tab changes the whole document at once:

- **Themes**, **Colors**, **Fonts** and **Effects** set the document's theme;
- **Style Set** and **Paragraph Spacing** restyle the text;
- **Set as Default** keeps the current design for new documents;
- **Watermark**, **Page Color** and **Page Borders** decorate the pages.

## Languages and direction

**Review › Language** sets the language used to check spelling. Paragraphs can run right to left or left to right (Home › Paragraph), and **Right-to-Left Section** and **Text Direction** (Layout › Page Setup) change a whole section.

[Back to the Loki Text user guide](/loki/text/guide/)
