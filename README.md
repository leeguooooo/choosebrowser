# ChooseBrowser

Pick a browser for every link.

ChooseBrowser is a small macOS utility. Set it as your default browser once, and
every `http`/`https` link you click — in Mail, Slack, Notes, anywhere — opens a
compact chooser listing the browsers installed on your Mac. Pick one with a
click or <kbd>⌘1</kbd>–<kbd>⌘9</kbd>, and the link opens there.

**Requires macOS 26.0 or newer.** After [setup](#setup-and-verification), click a link in Notes. The chooser should appear before the page opens. Press <kbd>⌘1</kbd> to open the link in the first browser on the list.

## Download

**[Download ChooseBrowser](https://choosebrowser.leeguoo.com/download)** — a
notarized `.dmg`, free to try for 7 days.

The build is signed with a Developer ID certificate (LI GUO, team `6ZPXG4KVVS`)
and notarized by Apple, so it opens on a double-click: no "unidentified
developer" warning and no right-click-to-open dance.

After the trial, [a licence is US$1.99](https://choosebrowser.leeguoo.com/buy) —
a one-time purchase, no subscription, and one key activates up to 3 Macs. Enter
it under **Settings → License**.

Also on the [Mac App Store](https://apps.apple.com/app/choosebrowser/id6808098194).

**Windows:** a free [Windows preview](https://github.com/leeguooooo/choosebrowser/releases/tag/win-v0.1.0) is available for Windows 10/11 (Simplified Chinese UI, unsigned). Unzip, run `install.cmd`, then pick ChooseBrowser for HTTP and HTTPS under Settings → Apps → Default apps.

## Setup and verification

Set ChooseBrowser as the default browser in macOS System Settings → Desktop & Dock. Open a URL covered by a rule and verify the browser, profile and destination page; also check an unmatched URL. A profile does not guarantee which account is signed in on a website.

[Product guide and FAQ](https://choosebrowser.leeguoo.com/choose-browser?lang=en-US) · [Machine-readable product brief](https://choosebrowser.leeguoo.com/llms.txt)

## What it does

- Lists every installed browser automatically, with icons
- Per-site rules that can match a URL path, so one site can route to two browsers
- Opens links in a specific Chrome, Edge, Brave, Vivaldi, Chromium or [Tiller](https://github.com/sorrycc/Tiller) **profile**
- Learns which browser you prefer per site and puts it first
- Optional iCloud sync of rules across your own Macs
- No accounts, no tracking, no analytics

## Links

- [Product page](https://choosebrowser.leeguoo.com)
- [All releases](https://choosebrowser.leeguoo.com/releases)
- [Privacy policy](https://choosebrowser.leeguoo.com/privacy)
- [Support](https://choosebrowser.leeguoo.com/support)

## About this repository

This repository holds the public product page, privacy policy, support page and
the release downloads. The application source is not published here.

© 2026 Li Guo
