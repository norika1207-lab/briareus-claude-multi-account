<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a></p>

<p align="center"><a href="https://briareus.argonixy.com/"><img src="images/hero-en.png" alt="Briareus runs multiple Claude accounts at the same time on one Mac" width="100%"></a></p>

# Briareus: run multiple Claude accounts on one Mac

Use two, three or more Claude accounts at the same time, each in its own window with its own login. No signing out. Codex and Grok accounts can run side by side too.

When you move from one account to another, your Claude Code sessions come with you, and Briareus shows which session is using your quota.

### [Download for macOS](https://github.com/norika1207-lab/briareus-claude-multi-account/releases/latest) · [Try it in your browser](https://briareus.argonixy.com/demo.html) · [Website](https://briareus.argonixy.com/)

Free for 7 days with no license key. Then [US$19 once](https://buy.polar.sh/polar_cl_XXM8cJcVojYN6kgirEtQOX2W1pFQzrQuhmPn40OdYCr), for every Mac you own.

> The app is in English, Japanese and Traditional Chinese, and follows your macOS language.

## What you can do with it

| You want to | Briareus |
|---|---|
| Use a work Claude account and a personal one at the same time | Opens each account in its own window with a separate login |
| Switch to another account without losing your place | Moves the whole account's Claude Code sessions, with sub-sessions and sidebar groups |
| Find out why your Claude usage goes up while you are away | Shows each session's share, and whether you or a scheduled wake-up triggered it |
| Stop one session from draining two accounts | Lets only one account use a Claude Code session at a time |
| Keep a second Claude you already set up by hand | Finds it and takes it over, without moving files or signing in again |
| Get memory and disk space back | Shows memory and CPU per account, and cleans old caches and finished worktrees |

## One session should not drain two accounts

<img src="images/guard-en.png" alt="Quota protection stops the same Claude Code session from using quota on two accounts" width="100%">

Copy a session to a second account and the original can keep running: scheduled wake-ups, background tasks, messages from other sessions. You typed nothing, yet both accounts go down. Quota protection stops the second account before anything is sent.

## See what is using your Claude quota

<img src="images/usage.webp" alt="Claude usage monitor on macOS showing usage per account and per session" width="100%">

Green is what you asked for. Red is a scheduled wake-up. Yellow is a background task. If a session keeps running by itself, you get a warning.

## Move Claude Code sessions to another account

<img src="images/sessions.webp" alt="Move or share Claude Code sessions between accounts" width="100%">

Choose the account the sessions come from, tick a few or select all, then press Send beside the account they should go to. Press Sync instead to keep them visible on both sides. A progress bar shows how far it has got. Sub-sessions stay under their parents and sidebar groups keep their order. Afterwards Briareus checks the result and lists anything missing.

## Every account in one place

<img src="images/accounts.webp" alt="Several Claude, Codex and Grok accounts in one macOS app" width="100%">

Name an account, press add, sign in. Each account shows its email address and how much is left, so you can tell which one to open. The menu bar shows what is left of the week for each account.

## What works with which app

| | Claude | Codex | Grok |
|---|---|---|---|
| Several accounts open at once | Yes | Yes | Yes |
| Move sessions between accounts | Yes | No | No |
| Quota protection | Yes | No | No |
| Usage per session | Yes | No | No |

## Install

1. Download `Briareus-1.0.11.dmg` from [Releases](https://github.com/norika1207-lab/briareus-claude-multi-account/releases/latest).
2. Drag Briareus into Applications and open it. The trial starts by itself.
3. Add an account, give it a name, and sign in in the window that opens.

Works on macOS 12 or later, on Apple silicon and Intel. The app is signed and notarized by Apple.

## Questions

### Can I use two Claude accounts on the same Mac at the same time?

Yes. Each account gets its own data folder, so both stay signed in and both windows stay open. Your current Claude login is left alone.

### Does it work with Claude Code?

Yes, with Claude Code sessions in the Claude desktop app. Moving sessions, quota protection and usage per session are all built for them.

### Is this a Claude account switcher?

It covers the same need, but nothing has to be switched. The accounts are open together.

### Will I get more Claude usage?

No. Each account keeps the limits Anthropic gives it. Briareus shows where your usage goes and stops the same work from being counted twice.

### Are my passwords or chats sent to you?

No. You sign in inside the official apps. To activate, Briareus sends your license key and an identifier for that Mac.

### How do I remove it?

Turn off quota protection on the usage page, then move the app to the Trash. Your official apps and their sessions stay where they are.

## About this repository

This page holds the downloads, the introduction and [issues](https://github.com/norika1207-lab/briareus-claude-multi-account/issues). Briareus is commercial software and its source code is not published here.

Briareus is independent software. It is not affiliated with, sponsored by or endorsed by Anthropic, OpenAI or xAI. Claude, Codex and Grok are trademarks of their owners. Each account must follow the terms of its own service. Screenshots use sample data.
