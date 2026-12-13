+++
title = 'Settings and customizing'
description = 'Change Loki Text’s options, theme, interface size and language, and customize the ribbon, the Quick Access Toolbar and keyboard shortcuts.'
lead = 'Make Loki Text look and work the way you like.'
weight = 80
+++

## Options

**File › Options…** opens the app's options, a page at a time. On a narrow screen you see the list of pages first; tap one to open it, and **‹ Options** to go back. Nothing changes until you press **OK**.

- **General:** your user name and initials (used for comments and tracked changes), and the measurement units the app uses: follow the region, inches, centimeters, millimeters, points or picas.
- **Display:** formatting marks to show all the time, even with **Show/Hide ¶** off: tabs, spaces, paragraph marks and hidden text.
- **Proofing:** check spelling as you type, check grammar, and what to skip (words in uppercase, words with numbers, internet addresses). You can point it at a folder of Hunspell dictionaries for more languages, and at your own custom dictionary file.
- **Save:** the folder for your personal templates, which the template gallery shows under **Personal**.
- **Language:** your region, as a language tag such as `en-US` or `pl-PL`, which sets things like the default units and date formats.
- **Advanced:** whether typing replaces selected text, whether the Insert key switches to overtype, and overtype itself.

**AutoCorrect Options** is a separate command; find it by searching for "autocorrect" in the [list of all commands](/loki/text/guide/commands-and-shortcuts/#finding-any-command).

## Theme, interface size and language

These are on the File menu:

- **Theme:** System (follow the device), Light or Dark. This changes the app around the page. To darken the page itself, see [Views and windows](/loki/text/guide/views-and-windows/).
- **Interface Size:** Small, Normal, Large or Larger, to make the ribbon, menus and dialogs smaller or bigger than your device draws them. It doesn't change the document's zoom.
- **Interface Language…:** follow the system, or pick a language. Only English is included for now, so the list may offer nothing else. Commands' ids, your documents and file names are never translated.

## Customizing the ribbon

**Customize Ribbon** (search for it in the list of all commands) shows all the commands on one side and the ribbon on the other: its tabs, your own groups, and the Quick Access Toolbar.

- **New tab** and **New group** add your own. Commands can only be added to groups you made, or to the Quick Access Toolbar: select one of those, find a command with **Find a command**, and press **Add**.
- **Rename** and **Remove** work on what you added. A built-in tab can't be removed, but you can hide it by clearing its tick; hidden tabs say "(hidden)".
- Change the order by dragging a row's handle, or with **Move up** and **Move down**.
- **Reset ribbon** puts the ribbon back as it came.

The Customize Ribbon dialog has been tested in code but not yet tried on a device.

## Quick Access Toolbar

The Quick Access Toolbar is the row of small buttons beside the ribbon's tabs. It starts with **Save**, **Undo** and **Redo**. Add, remove and reorder its buttons in **Customize Ribbon**, under **Quick Access Toolbar**, and put it back with **Reset toolbar**.

Its buttons are numbered for [keytips](/loki/text/guide/commands-and-shortcuts/#keytips): press Alt, then 1 for the first button, 2 for the second, and so on.

## Customizing keyboard shortcuts

**Customize Keyboard** (search for it in the list of all commands) lets you give a key to any command, or take one away.

1. Use **Find a command** to pick the command.
2. Click **Press the keys…** and press the shortcut you want, or type it instead.
3. Press **Assign**.

The dialog lists the keys you've given to commands and the commands whose built-in keys you changed. **Reset the built-in keys** undoes all your changes. A few keys are handled by the app before any command sees them, such as Alt and F10 for keytips and Ctrl+F1 for the ribbon; see [Keys the app itself handles](/loki/text/guide/commands-and-shortcuts/#keys-the-app-itself-handles).

## What Loki Text remembers

On each device, Loki Text remembers your theme, interface size and language, your ribbon, toolbar and keyboard changes, your recent documents, and your view settings (such as the view, zoom, ruler and open panes). They're kept on that device only; they don't travel with your documents or to your other devices. If you have two windows open, a change you make to the ribbon or keys in one shows in the other.

## Updates and version

**File › Check for Updates…** shows which version you have.

- **Android and iOS:** updates come through Google Play and the App Store.
- **Desktop:** Loki Text doesn't check for or install updates. No releases have been published yet, so to update it, get the newer source from the [project page](https://github.com/AppThere/loki-text) and build it again.

**File › About Loki Text** shows the version and license.

[Back to the Loki Text user guide](/loki/text/guide/)
