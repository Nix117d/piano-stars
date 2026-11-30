# Import Piano Stars on the Fedora workstation

How to onboard Piano Stars into your Claude projects folder on Fedora (the folder where all your
projects are listed and documented), so Claude knows about it whenever you open that folder.

In short: clone the repository into the folder, check it works, then open Claude in the folder and
let it add Piano Stars to your project list from the handoff. Steps 1–4 are needed. Steps 5–7 are
optional.

## 1. Install the tools (once)

```bash
sudo dnf install git gh nodejs
```

```bash
node -v
```

Node must be **22.22.2 or newer**, **24.15 or newer** or **26 or newer**. If Fedora's version is older,
`dnf search nodejs` lists the versions Fedora offers. Install a newer one from that list.

If you'll push changes or deploy from Fedora, sign in to GitHub (cloning works without it, because the
repository is public):

```bash
gh auth login
```

```bash
gh auth setup-git
```

## 2. Clone it into your Claude projects folder

Open a terminal in your Claude projects folder, then:

```bash
git clone https://github.com/Nix117d/piano-stars.git
```

Use the same commit name and address as on the Mac (the GitHub no-reply address, so your real email
never appears in the public history):

```bash
cd piano-stars && git config user.name "Nix117d" && git config user.email "329533450+Nix117d@users.noreply.github.com"
```

## 3. Check it works

Still in `piano-stars/`:

```bash
npm ci
```

```bash
npm test
```

You should see **26 test files and 225 tests passed**. Then:

```bash
npx tsc --noEmit && npm run build
```

Both should finish without errors. If something fails, carry on with step 4 anyway and paste the error
to Claude.

## 4. Let Claude onboard it

1. Open Claude Code in your **Claude projects folder** (not inside `piano-stars/`), so it sees your
   project list and the folder's `CLAUDE.md`.
2. Send:

   > Onboard the new project in piano-stars/. Read piano-stars/docs/handoff-fedora.md and follow it.

Claude will:
- check the setup;
- add Piano Stars to your project list in the same format as your other projects;
- write its project entry;
- make sure the folder's `CLAUDE.md` lists it (or points to the list), so every new session knows
  about it.

It shows you the changes before committing anything. After that, any Claude session you open in that
folder knows about Piano Stars.

## 5. Optional: run the app on Fedora

```bash
npm run dev
```

Open `http://localhost:5173/?fake` in Chrome or Chromium (`sudo dnf install chromium`). The keys
`a s d f g h j k` play C4 to C5, and `0` plugs the pretend keyboard in and out. Use a Chromium-based
browser: it has Web MIDI built in.

For the dev-server preview inside the Claude desktop app, add this to `.claude/launch.json` in your
Claude projects folder (merge it into the `configurations` list if the file already exists):

```json
{
  "version": "0.0.1",
  "configurations": [
    { "name": "piano-stars-dev", "runtimeExecutable": "npm", "runtimeArgs": ["--prefix", "piano-stars", "run", "dev"], "port": 5173 }
  ]
}
```

## 6. Optional: use the real keyboard on Fedora

Plug the Yamaha PSR-E373 into the workstation with its USB cable (Storage Mode, Function 056, OFF).
Check that Fedora sees it:

```bash
sudo dnf install alsa-utils
```

```bash
amidi -l
```

The keyboard should be listed. Then open `http://localhost:5173` (without `?fake`) in Chromium and
allow MIDI when asked.

## 7. Optional: test on the tablet from Fedora

The README's two options work the same from Fedora. For the adb option:

```bash
sudo dnf install android-tools
```

Pair and connect the tablet (`adb pair`, `adb connect`), then:

```bash
adb reverse tcp:5173 tcp:5173
```

The tablet's `http://localhost:5173` now reaches the workstation.

## Keeping the Mac and Fedora in step

- Run `git pull` before you start and push when you're done, on either machine.
- Deploy (`npm run deploy`) from one machine at a time, from an up-to-date `main`. The last deploy wins.
- The tablet keeps its own songs and stars. Nothing on it depends on which computer you use.
