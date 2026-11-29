+++
title = 'About AppThere'
description = 'The goals of the AppThere organization: lightweight, performant, cross-platform software in safe languages, built with accessibility and internationalization in mind.'
lead = 'AppThere builds open-source software that should work well wherever you are, on whatever you have, in the language you use and in the way you use it.'
+++

These are the goals we hold our software to. They are the standard we build toward, not a claim that every project already meets them. Each project reports its own current state.

## Lightweight

Software should ask no more of a device than its job requires. We want small downloads, modest memory use and no background machinery that doesn't serve the person using it. That keeps older computers, inexpensive tablets and low-power devices useful for longer.

## Performant

Speed is a feature. Opening a file, typing, scrolling and saving should feel immediate, including with large documents on limited hardware. We treat slowness, hangs and wasted battery as defects.

## Cross-platform

Your tools shouldn't depend on which device you own. We design for desktops, laptops, Chromebooks, tablets and phones, and keep emerging platforms such as e-paper devices and headsets in mind. Sharing the core of an application across platforms means its behavior and file handling can stay consistent, while the interface adapts to screen size and input method.

## Implemented in safe languages

We write software in memory-safe languages, such as Rust and Kotlin, which rule out or contain whole classes of crashes and security vulnerabilities. This matters most for programs that open files from other people. Where code has to cross an unsafe boundary, such as the interface between two languages, we aim to keep that boundary small, isolated and tested.

## Accessible

Accessibility is part of the design, not a finishing step. Our goals are:

- everything can be done with a keyboard, and with touch on touch devices;
- controls have meaningful names for screen readers;
- text stays legible, with sufficient contrast, scalable sizes and respect for system settings;
- color is never the only way to convey information;
- our tools help people make accessible documents, not just use an accessible app.

## Internationalized

Software should handle the world's languages as a matter of course. Our goals are correct Unicode text handling, right-to-left and complex scripts, East Asian text and input methods, interfaces that can be fully translated and mirrored, locale-aware formatting, and proofing tools beyond English.

## Open

AppThere's work is developed in public on [GitHub](https://github.com/AppThere). If one of these goals matters to you, bug reports, testing on real devices, translations and accessibility feedback are all valuable ways to help.
