# Handoff: Piano Stars on the Fedora workstation

**Written:** 2026-11-30, on the Mac
**Purpose:** onboard Piano Stars into the Claude projects folder on the Fedora workstation: add it to the list of projects there and document it, so every Claude session on Fedora knows about it.
**Setup steps for the person:** [fedora-import.md](fedora-import.md)

> **For a Claude session on Fedora:** start here. The app itself is finished and documented in this
> repository, so your job is (1) to check that the checkout works on this machine and (2) to onboard it
> into the Claude projects folder: add it to the project list and write its entry. Read the files in "Read first", run the checks
> in "Check the setup", then do "Your task". Ask the user before you commit, push or deploy.

---

## 1. What Piano Stars is

An offline piano-learning web app (Preact + TypeScript, installable PWA) for a child. It runs in
Chrome on a Samsung Galaxy Tab S7+ with a Yamaha PSR-E373 keyboard connected over USB (Web MIDI). The
next key glows with the right-hand finger number, the child earns stars, and a hidden parent area
manages songs and settings. v1 was finished on 2026-11-25 and is in daily use.

## 2. Read first (in this order)

1. [README.md](../README.md): what it does, the parent quick start, how to run, test and deploy.
2. [HANDOFF.md](HANDOFF.md): the state at v1, the decisions made during the build and how the app was built.
3. [BACKLOG.md](BACKLOG.md): everything still open.
4. [songs-sources.md](songs-sources.md): where each built-in melody comes from, and why some songs are left out.

Don't copy these into the projects folder's docs. Link to them, so there is only one copy to keep current.

## 3. Project card

Use this as the basis of the project's entry in the Claude projects folder.

| | |
|---|---|
| **Name** | Piano Stars |
| **What** | Offline piano-learning PWA for a child, with a parent area |
| **Status** | v1 finished 2026-11-25, in use. No active development; backlog items are optional |
| **Users** | The child (Dutch interface), the parent (English interface, behind a 3-second hold) |
| **Hardware** | Samsung Galaxy Tab S7+ (Chrome), Yamaha PSR-E373 over USB |
| **Stack** | Preact 11, TypeScript 7, Vite 8, vite-plugin-pwa, Vitest 5. MIDI parsing with `@tonejs/midi`, MusicXML `.mxl` unzipping with `fflate`, storage with `idb` |
| **Node** | 22.22.2+, 24.15+ or 26+ (jsdom and Vitest need this). The Mac uses Node 26.13.1, npm 11.20 |
| **Repository** | https://github.com/Nix117d/piano-stars (public). `main` is current |
| **Live app** | https://nix117d.github.io/piano-stars/ (GitHub Pages, served from the `gh-pages` branch) |
| **Branches** | `main` (current), `gh-pages` (built site, written by `npm run deploy`), `build/v1` (old, can be deleted) |
| **Data** | Songs, stars and settings are stored in the browser (IndexedDB) on the tablet, separately for each web address. Nothing is sent anywhere. No accounts, no server |
| **Commands** | `npm ci` · `npm run dev` · `npm test` · `npx tsc --noEmit` · `npm run build` · `npm run deploy` |
| **Health (2026-11-30, Mac)** | 26 test files, 225 tests pass. Type check clean |
| **Commit identity** | GitHub no-reply address of the `Nix117d` account |
| **Content rules** | Built-in melodies only from printed public-domain sources, never from memory. No lyrics stored anywhere |

## 4. Check the setup

Run these in `piano-stars/` and compare:

- `node -v` is 22.22.2+, 24.15+ or 26+.
- `git status -sb` shows `## main...origin/main` with nothing changed.
- `git log --oneline -1` shows `0341068 docs: correct where to get MIDI/MusicXML from MuseScore` or a newer commit.
- `npm test` ends with 225 passed tests (26 files).
- `npx tsc --noEmit` prints nothing.
- `npm run build` finishes without errors.

If a check fails, tell the user what failed before writing any documentation. Don't change the app to make a check pass.

## 5. Your task: onboard it into the Claude projects folder

The user keeps one folder on Fedora where all their projects are onboarded and documented, with a
list of the projects. Piano Stars has been cloned into it (`piano-stars/`), and you were started in
that folder.

1. Find how the folder onboards projects: the project list or index, the folder's `CLAUDE.md` (or
   `AGENTS.md`), and any existing per-project docs or handoff files. Follow their format exactly. If
   you can't tell where Piano Stars belongs, ask the user before you create anything.
2. Add Piano Stars to the project list, in the same format as the other entries.
3. Write its project entry or doc from the project card above, with the links from "Read first", the
   "Open threads" below and the result of the setup checks, with the date.
4. Make sure Claude will know about the project in every new session here: the folder's `CLAUDE.md`
   must list Piano Stars or point to the list that does. Add one line if it doesn't.
5. Note that the project also lives on the Mac in `~/Documents/Claude/IT environment/piano-stars`,
   and both machines work from the same GitHub repository.
6. Show the user what you changed before you commit anything.

## 6. Changes since the v1 handoff

- **2026-11-25, commit `0341068`:** the README's "Where to find a file" bullet was corrected. Only
  MuseScore **community** scores can be downloaded as MIDI or MusicXML (with MuseScore Pro). MuseScore
  **Official** scores can't be downloaded in those formats on any plan. Shop PDFs need **Type notes**.

## 7. Open threads

- **Finding song files (researched 2026-11-25, nothing downloaded):**
  - *Serbian traditional songs.* No trustworthy ready-made MIDI collection was found. The best sources
    are public-domain scores (Mokranjac's arrangements, Bartók's *Serbo-Croatian Folk Songs*, Jenko's
    1870 collection on Wikimedia Commons, IMSLP's Serbian folk songs category) and ABC tunes on
    folktunefinder (for example Djatchko Kolo, Homojanka Kolo). "Tamo daleko" is treated as still under
    copyright in the README, so leave it out unless the user says otherwise.
  - *Offered, not started:* make `.mid` files of Serbian folk tunes from those public-domain sources,
    the same way the built-in songs were made. The user said "not now". Only do it if they ask.
  - *Classic rock and the Pirates of the Caribbean theme.* All still under copyright. Free MIDI sites
    host unlicensed copies, so don't download from them. Legal routes: MuseScore community scores
    (MIDI or MusicXML with Pro), or bought easy-piano sheet music typed in with **Type notes**.
- **Backlog:** see [BACKLOG.md](BACKLOG.md). The parent has parked the "Save for keyboard" test on the
  Yamaha. The most useful next items are saving songs to a file, accepting only MIDI channel 1, and
  blocking the Android back gesture mid-song.
- **Small doc fix:** [HANDOFF.md](HANDOFF.md) says `build/v1` is the same commit as `main`. It isn't any
  more (it's at `ce8a1ec`, two commits behind). It can simply be deleted, with the user's OK.

## 8. Working on two machines

- Run `git pull` before working and push when done, so the Mac and Fedora stay in step.
- `npm run deploy` force-pushes the built site to `gh-pages`, so the last deploy wins. Deploy only from
  an up-to-date `main`, and only with the user's OK.
- Nothing else has to be copied from the Mac. The build log in `.superpowers/` is empty, Claude has no
  saved memory for this project, and the one local Claude setting (the dev-server preview) is
  recreated in [fedora-import.md](fedora-import.md). The tablet keeps its own songs and stars whichever
  machine you use.
