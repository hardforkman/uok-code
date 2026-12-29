# UOK Code

**UOK Code** is a desktop orchestrator, multi-provider LLM router, and local gateway (`:4820` Control Center / `:4821` OpenAI & Anthropic Proxy) for AI coding agents.

> Looking for the standalone CLI rules/skills/hooks kit (**UOK Kit v1**)? See [`hardforkman/uok`](https://github.com/hardforkman/uok).

---

## Download & Install (macOS)

Download the latest `.zip` for your Mac from [**Releases**](https://github.com/hardforkman/uok-code/releases/latest) (self-contained Python 3.12 runtime included — no external Python required):

| Mac Architecture | Download |
|---|---|
| **Apple Silicon (M1 or later)** | `UOK-Code-vX.Y.Z-macos-arm64.zip` |
| **Intel Mac (`x86_64`)** | `UOK-Code-vX.Y.Z-macos-x86_64.zip` |

### First Launch on macOS (Unsigned Open-Source Build)
1. Unpack the downloaded `.zip` and drag **UOK Code.app** into **Applications** (`/Applications`).
2. Because open-source builds are not signed with a paid Apple Developer ID certificate, macOS Gatekeeper may warn *"unidentified developer"* or *"app is damaged"*. Clear the quarantine flag once in Terminal:

```bash
xattr -cr "/Applications/UOK Code.app"
```

3. Launch **UOK Code** from Applications or Spotlight.

---

## Windows (via WSL2)

UOK Code has no native Windows app yet. Windows runs the engine inside WSL2 (Ubuntu) and opens the Control Center in your browser. Open **PowerShell** and run:

```powershell
irm https://github.com/hardforkman/uok-code/releases/latest/download/install-windows.ps1 | iex
```

The script checks for WSL2, installs UOK Code, and creates Start-menu and Desktop shortcuts. You get your own local engine; nothing connects to anyone else's server. The installer is tested on clean Ubuntu 24.04 and 26.04 but **not yet on a real Windows computer**; please report problems in Issues.

## Linux server

Run the engine on your own Ubuntu 24.04+ server:

```bash
curl -fsSLO https://github.com/hardforkman/uok-code/releases/latest/download/install-linux.sh
bash install-linux.sh
```

## Built-in browser

Press the globe button or `⌘⇧B` to open a browser beside the chat, with tabs and a live page you can click and type in.

- **Shared with agents.** Codex and Claude open their own tab, fill forms, upload files and check the result while you watch. Sites where you signed in are signed in for them too, so use a separate account if you do not want an agent to act under yours.
- **Your dev server.** `localhost` in the address bar is the computer the agents run on, including a remote VPS. **Live** shows that server directly on your Mac through the SSH tunnel.
- **Not supported yet:** choosing a file to upload by hand, downloads, and sound.

## Phone access

Control sessions from your phone: in **Settings, Phone**, choose all sessions or one, press the button, and scan the QR code. The code works once and is valid for 15 minutes; the same section shows a new one at any time. Needs [Tailscale](https://tailscale.com) on the server and the phone.

---

## Key Features

- **Intelligent Complexity & Criticality Auto-Routing:** Automatically classifies prompts (`MICRO` / `STANDARD` / `CRITICAL`) and routes routine queries to ultra-cheap models, coding tasks to zero-marginal-cost CLI subscriptions (OpenAI Codex OAuth, Claude Code, Grok Build CLI, Antigravity), and critical tasks (migrations, billing, auth/security, architecture) to multi-stage orchestrated pipelines (`Architect -> Parallel Specialists -> Implementer -> Verifier`).
- **Auto-Discovery & 8-Provider Web-Fallback (Playwright):** Detects local CLIs automatically and supports authenticated headless Web-Fallback for DeepSeek, Qwen, Kimi, Claude Web, Gemini, ChatGPT, Perplexity, and Grok.
- **Built-In Browser for You and Agents:** Tabs beside the chat, sign-ins that last between restarts, form filling and file uploads by Codex and Claude, and previews of dev servers on a remote VPS.
- **Session-Bound Git Worktrees & Native PR Creation:** Semantic session titles, Conventional-Commit branch slugs (`feat/`, `fix/`, `refactor/`), deferred draft branch renaming, and one-click Pull Request creation via Forgejo / Gitea / GitHub API.
- **View Usage Telemetry & Tariff Radar:** Real-time DeepSeek OFF-PEAK `-50%` countdown, unified CLI + API token analytics, top-channel breakdown, local timezone daily charts, and CSV/JSON export.
- **Built-In Auto-Updater:** Checks [`hardforkman/uok-code/releases/latest`](https://github.com/hardforkman/uok-code/releases/latest) anonymously and updates in one click.
