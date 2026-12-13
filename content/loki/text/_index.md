+++
title = 'Loki Text'
description = 'AppThere Loki Text is an open-source word processor for phones, tablets, Chromebooks and desktops.'
lead = 'An open-source word processor for phones, tablets, Chromebooks and desktops.'
icon = 'loki-text'
status = 'Early development (version 0.1.0). There are no published releases yet; you can build it from source.'
repo = 'https://github.com/AppThere/loki-text'
guide = '/loki/text/guide/'
+++

## Goals

- **Mobile and tablet first.** One responsive app that works well with touch on a phone or tablet, and with a keyboard and mouse on a Chromebook or desktop.
- **A full word processor.** Every editing command reachable at every window size, aiming to match mainstream desktop word processors.
- **Faithful documents.** Open and save `.docx` files without losing what's in them.
- **Open, private and offline.** MIT or Apache 2.0 licensed, with no account. Writing and editing don't depend on a network connection.
- **Light, fast and safe.** A Rust editing engine under a Kotlin interface built with Compose Multiplatform.
- **Usable by everyone.** Meet [AppThere's goals](/about/) for accessibility and internationalization, both in the app and in the documents you make with it.

## Where it stands

| Platform | Current state |
|---|---|
| Android and ChromeOS | Release builds have been tried on a Chromebook and a Fire HD 8 tablet. Several features are still untried on a device. |
| Desktop (JVM) | Builds and runs; not yet tried as a whole. |
| iOS | Builds and opens on the simulator; otherwise untried, including on a real device. |

All of the engine's commands can be reached from the app. Many currently open a generated form instead of a dedicated dialog.

**Accessibility and languages are still in progress.** The goals above are not yet met. The app is English only unless built with the engine's translation data, and some of the app's own text is not yet translatable.

Status as of November 2026. The [project README](https://github.com/AppThere/loki-text#readme) and [issue tracker](https://github.com/AppThere/loki-text/issues) have the latest.

## User guide

The [Loki Text user guide](/loki/text/guide/) explains how to use the app as it is today: getting started, writing and formatting, tables and pictures, references and reviewing, views, files, keyboard shortcuts and settings. It says where a feature is unfinished or not yet tried on a device.

## How it's built

The interface is written in Kotlin and shared across Android, iOS and desktop. It talks to the Rust engine, which handles the document model, layout, file formats and rendering, through a narrow C interface. The engine's workspace forbids `unsafe` Rust; the bridge to the interface needs it, so it is kept separate.

The repository also includes `wordcraft-cli`, which converts and edits documents without a window and can run an MCP server for AI agents.

## Credits and license

Loki Text uses the engine from [WordCraft](https://github.com/storytold/wordcraft), the work of the WordCraft authors and contributors, and continues to merge their changes. Loki Text and the engine are available under the MIT License or the Apache License 2.0, at your option. Fonts, icons and other assets keep their own open licenses.
