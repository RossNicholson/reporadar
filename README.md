<p align="center">
  <img src="docs/icon.png" alt="Repo Radar icon: a little radar dish with a smiling face" width="128" height="128">
</p>

<h1 align="center">Repo Radar</h1>

<p align="center">
  <strong>Every repo with work you haven't pushed, in your menu bar.</strong><br>
  An open-source Mac menu bar app. Point it at the folder your projects live in and it finds every git repo inside, then shows the ones with changes you haven't committed, commits you haven't pushed, repos with no remote at all, and anything stuck halfway through a merge or rebase.
</p>

<p align="center">
  <a href="https://github.com/RossNicholson/reporadar/releases/latest"><img src="https://img.shields.io/github/v/release/RossNicholson/reporadar?label=release&color=F6E2A4&labelColor=232428" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-C2E6D6?labelColor=232428" alt="macOS 14 or later">
  <img src="https://img.shields.io/badge/Swift-6-F6C3B4?labelColor=232428" alt="Swift 6">
  <img src="https://img.shields.io/badge/signed%20%26%20notarized-yes-C3C7F6?labelColor=232428" alt="Signed and notarized">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-DCD2F0?labelColor=232428" alt="MIT licence"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/panel-dark.png">
    <img src="docs/panel.png" alt="Repo Radar's menu bar panel: repos as pastel cards, such as weather-app with 4 changed, 2 new and 3 unpushed, and portfolio-site stuck mid-rebase" width="330">
  </picture>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#what-it-flags">What it flags</a> ·
  <a href="#features">Features</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#build-from-source">Build</a>
</p>

---

## Install

```bash
brew tap RossNicholson/tap
brew trust --cask rossnicholson/tap/reporadar
brew install --cask reporadar
```

Homebrew 7 asks you to trust casks from other taps before installing them. On older versions of Homebrew, skip the `brew trust` line.

**Requirements:** macOS 14 Sonoma or later, and git: Homebrew's, or Apple's from the Command Line Tools (Repo Radar offers to install them if neither is there).

## What it flags

The menu bar shows how many repos need you. Those are the ones with work that isn't safe on a remote yet:

| Tag | Means |
|---|---|
| **Merging / Rebasing / Cherry-picking** | git is partway through something. Finish it or abort it. |
| **Conflicts** | files with merge conflicts |
| **Changed** | tracked files with changes, staged or not |
| **New** | files and folders git isn't tracking yet |
| **Unpushed** | commits on *any* local branch that aren't on any remote, so a forgotten feature branch counts too |
| **No remote** | a repo with commits but nowhere to push them: nothing in it is backed up |

Under **Worth a look**, without counting in the menu bar: **Behind** (commits on the remote you haven't pulled, as of the last fetch), **Upstream gone** (the branch was deleted on the remote, often after a merged pull request) and **Stashes**. Repos that are committed and pushed fold away under **All clear**.

## Features

<p align="center">
  <img src="docs/row-details.png" alt="weather-app opened: two branches not on a remote and six files not committed, with a Push button" width="330">
</p>

- **Finds your repos.** Watch one folder or several. It skips `node_modules`, Unity's `Library`, `DerivedData`, build folders and the like, and doesn't count a repo inside another one.
- **Live.** It watches the folders, so the list updates as you work, commit and push. A watched drive that's unplugged shows as *not connected* until it's back.
- **See what's loose.** Open a repo's card for the branches with commits no remote has, and the files that aren't committed. Each card says how long its oldest loose end has been waiting.
- **Push, Pull, Put on GitHub.** Fix the common ones in a click: **Push** sends every branch with unpushed commits (never forced), **Pull** brings in commits when it's a fast-forward, and **Put on GitHub** creates a GitHub repo for one with no remote, through [GitHub CLI](https://cli.github.com) if you have it.
- **Open from the list.** Click a repo to open it in Finder, your terminal or your editor (you choose which). Hover for quick buttons, or right-click for Open on GitHub, Copy Path, Snooze and Ignore.
- **Fetch.** **Fetch all** in the footer, or in the background every 15 minutes or hour, so the behind counts are right. Fetching never changes your files or branches.
- **End-of-day reminder.** A notification at a time you pick if repos still have loose ends, oldest first.
- **Snooze or ignore.** Snooze a repo for a day or a week, or ignore it for good (Settings lists ignored repos so you can bring them back).

Repo Radar only reads, until you click Push, Pull or Put on GitHub. It never commits, never force-pushes, and Pull only fast-forwards, so it can't overwrite your work or rewrite history. Otherwise `git fetch` is the only command it runs that talks to a remote, and that only updates remote-tracking branches.

<p align="center">
  <img src="docs/settings.png" alt="Repo Radar's settings: watched folders, where clicking a repo opens it, background fetch, the end-of-day reminder, ignored repos, launch at login and updates" width="300">
</p>

## Privacy

Repo Radar has no accounts and no analytics. It runs git on your Mac and keeps its settings in its own preferences. The only network traffic is git talking to your own remotes, using your existing git sign-in: `git fetch` (when you fetch, or in the background if you turn that on) and Push or Pull when you click them; GitHub CLI creating a repo when you click Put on GitHub; and **Check for updates** in Settings, only when you press it (through Homebrew, or GitHub if you downloaded the app directly).

## Build from source

```bash
brew install xcodegen
git clone https://github.com/RossNicholson/reporadar.git
cd reporadar
make test        # unit tests, including real git against throwaway repos
make build       # unsigned debug build
```

`make run` builds a signed debug copy and opens it (it signs with Ross's Developer ID; change `DEVELOPMENT_TEAM` in the Makefile for yours). Launch with `-demo YES` for sample repos. `make screenshots` renders the panel with demo data into `build/screenshots`.

The look comes from [HouseStyle](https://github.com/RossNicholson/mac-house-style), shared with Ross's other Mac apps: [BrewDock](https://github.com/RossNicholson/brewdock), [ClawdBar](https://github.com/RossNicholson/clawdbar), [Mop Up](https://github.com/RossNicholson/mop-up), [KeyBar](https://github.com/RossNicholson/keybar) and [MacPing](https://github.com/RossNicholson/macping).

## Support

Repo Radar is made by [Ross Nicholson](https://rossnicholson.dev). For help, see the [support page](https://rossnicholson.dev/support) or email support@rossnicholson.dev.

If Repo Radar helps you tie up loose ends, you can [buy me a coffee](https://buymeacoffee.com/rossnicholson) ☕

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20Ross-F6E2A4?logo=buy-me-a-coffee&labelColor=232428)](https://buymeacoffee.com/rossnicholson)

---

## Licence

MIT. See [LICENSE](LICENSE).
