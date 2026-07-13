# Click Counter

A tiny click-counter app, built two ways so you can compare portability approaches on a locked-down work PC.

```
click-counter/
├── web/         → single-file HTML version (open in any browser)
└── electron/    → Electron desktop-app version (real .exe / .app)
```

Both show the same UI: a big button, a live count, a **Reset** button, and the
count is saved automatically (it survives closing and reopening). You can also
press **Space** or **Enter** to count without the mouse.

---

## `web/` — the HTML version

A **single file**, `web/index.html`. No installation, no dependencies, no admin
rights. Works on any computer with a browser (Chrome, Edge, Safari, Firefox).

**Run it:** double-click `web/index.html` — it opens in your default browser.

**Move it to another PC:** you only need that one file — download it from GitHub,
copy it to a USB stick, whatever. Nothing gets installed on the machine. This is
the most portable option and the safest bet for a locked-down work PC.

---

## `electron/` — the Electron version

A real desktop app (its own window, dock/taskbar icon, no browser chrome). This
is heavier than the HTML file, but it's what "a proper app" usually means.

**Run it on this Mac (development mode):**

```bash
cd electron
npm install      # one-time: downloads the Electron runtime
npm start        # opens the app window
```

**Make a portable build (a standalone app you can hand to another machine):**

```bash
cd electron
npm run dist:win   # Windows: produces dist/ClickCounter-portable-1.0.0.exe (a single, no-install .exe)
npm run dist:mac   # macOS:   produces a .dmg in dist/
```

> ⚠️ **Portability caveat for the work PC:** unlike the HTML file, an Electron
> app is **platform-specific**. A build made on macOS produces a Mac app; to get
> a Windows `.exe` you build with the Windows target (`npm run dist:win`).
> Cross-building Windows from a Mac needs extra tooling, so the clean path is to
> build the Windows `.exe` on Windows or via GitHub Actions (CI) — something we
> can set up once the repo is on GitHub.

The Windows `portable` target produces one self-contained `.exe` that runs
without installation or admin rights — the Electron equivalent of the single
HTML file.
