# Sixgree plugins

Plugins add features to [Sixgree](https://sixgree.com), the app that maps your professional network. You install them from inside the app: **Settings → Plugins**, turn on **Enable plugins**, then **Browse**. Each one shows what it does and what it risks before anything is installed, and nothing installs without your yes.

This repo holds the official plugin list (`catalog.json`) and the packages it points to (`packages/`).

## The plugins

| Plugin | What it does |
|---|---|
| **Auto scan** (`auto-scan`) | Reads the circles of people you know on LinkedIn by itself: it turns the pages on its own. Also brings Auto scan, Auto connect, Check for new and Dev mode. |
| **Manual scan** (`manual-scan`) | Reads those circles while you page through them yourself: you scroll each page and click Next, and it reads as you go, with chimes. |
| **LinkedIn browser** (`linkedin-browser`) | Adds a LinkedIn tab inside Sixgree (Feed, Messaging, Notifications, Jobs). |
| **AI assistants** (`ai-assistants`) | Lets an AI app on your computer (Claude Desktop, Claude Code, Cursor, VS Code) ask your network questions, read-only. What it reads goes to the company that runs that AI. Needs a Sixgree newer than 2.14.0: in 2.14.0 and earlier its card says Not for this version. |

Install either scanner or both. With only Manual scan, every circle scan is by hand.

The scanners (1.2.1) need **Sixgree 2.12.0 or later**: update the app first (Settings → Updates). A scanner you already have installed keeps working in the version of Sixgree you have.

1.2.1 adds Read the whole profile and Read my own page (both off until you ask for them), and a company scan whose page can't be read now says so instead of reporting nobody there.

## Read this before installing a scanner

Both scanners read LinkedIn pages with **your own account**, in Chrome on your computer. LinkedIn's User Agreement doesn't allow automated tools, and **LinkedIn can restrict accounts that use them**. Heavy days and fast paging are what get noticed: a few hundred search pages in a day, or pages loaded seconds apart.

The scanners keep a daily budget and stop the moment LinkedIn pushes back. Even with every limit lifted, Dev mode stops at 250 search pages a day. Use them slowly, on an account you're prepared to have restricted.

A plugin runs its own code on your computer, with the same access as Sixgree. Every package lists each of its files with a SHA-256 checksum, and Sixgree checks them before installing and again before every use.

## Reporting a problem

Open an issue on [blakeb056/six-degrees](https://github.com/blakeb056/six-degrees/issues).

## Licence

Free to download and use with Sixgree; not open source. See [LICENSE](LICENSE). Plugin versions up to and including 1.0.12 were released under the MIT License, and anyone who already has one of them keeps those rights for that version.
