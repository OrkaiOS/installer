# orkai — install

Official **orkai** CLI binaries for **macOS**, **Linux**, and **Windows**.

**orkai** keeps your engineering workflow with you across every AI coding tool — **Claude**, **Cursor**, **Codex**, and **OpenCode**. AI tools will change; your process won't. Everything runs on your machine.

**[Start free trial →](https://getorkai.com/pricing)**

| | |
|---|---|
| **Website** | [getorkai.com](https://getorkai.com) |
| **Pricing & trial** | [getorkai.com/pricing](https://getorkai.com/pricing) |
| **Quick start** | [getorkai.com/docs/quick-start](https://getorkai.com/docs/quick-start) |
| **Install guide** | [getorkai.com/docs/install](https://getorkai.com/docs/install) |
| **Support** | [support@getorkai.com](mailto:support@getorkai.com) |

> **Free runs without a key.** Installing the binary does **not** include a license, and `orkai start` is all the Free plan needs. To unlock Pro, start a free 7-day trial or buy a key at [getorkai.com/pricing](https://getorkai.com/pricing), then run `orkai activate <KEY>`. Free uses `opencode` only, keyword search, 2 projects, and has no web UI, `orkai review` or `orkai work`. See [getorkai.com/docs/license](https://getorkai.com/docs/license).

---

## Install script (recommended)

### macOS and Linux

```bash
curl -fsSL https://raw.githubusercontent.com/OrkaiOS/installer/main/scripts/install.sh | bash
```

Pin a version (git tag on this repo):

```bash
ORKAI_VERSION=v1.0.1 curl -fsSL https://raw.githubusercontent.com/OrkaiOS/installer/main/scripts/install.sh | bash
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/OrkaiOS/installer/main/scripts/install.ps1 | iex
```

---

## Manual download

Pick the file for your platform from this repository (root directory or [Releases](https://github.com/OrkaiOS/installer/releases)):

| File | Platform |
|------|----------|
| `orkai-darwin-arm64` | macOS Apple Silicon (M1/M2/M3/M4) |
| `orkai-darwin-amd64` | macOS Intel |
| `orkai-linux-amd64` | Linux x86_64 |
| `orkai-linux-arm64` | Linux ARM64 (Graviton, Raspberry Pi 4+) |
| `orkai-windows-amd64.exe` | Windows 64-bit |

**macOS / Linux** — make executable and move onto your PATH:

```bash
chmod +x orkai-darwin-arm64   # use your platform file name
sudo mv orkai-darwin-arm64 /usr/local/bin/orkai
orkai version
```

**Windows** — place `orkai-windows-amd64.exe` on your PATH (e.g. `%LOCALAPPDATA%\Programs\orkai\`) and rename to `orkai.exe`.

Verify checksums when `SHA256SUMS` is present:

```bash
shasum -a 256 -c SHA256SUMS
```

---

## After install

1. **Free: skip to step 4.** To unlock Pro, **get a license** — [getorkai.com/pricing](https://getorkai.com/pricing)
2. **Pro: get your key from the Polar email** — after checkout, Polar emails a receipt. The email does NOT include the key inline. Click the **Access Purchase** button in the email to view your key on Polar's dashboard. Keys start with `ORKAI_`.
3. **Pro: activate** — `orkai activate ORKAI_your_key_here`
4. **Start** — `orkai start` starts the daemon and prints the plan. On Free that is the whole setup. On Pro the first run also opens the web setup hub (`/setup`)
5. **Pro: web setup** — choose Embeddings (and optional Review / Work / Annotations), then **Save and restart**
6. **Project** — in a project folder, one of: `orkai init`, `orkai init -y`, `orkai init --starter-pack`, `orkai init -y --starter-pack`
7. **Connect your editor** — `orkai mcp-config` → paste the section for your client (Claude Code, Cursor, VS Code Copilot, Codex, …). VS Code: `orkai mcp-config --client vscode`
8. **Daily use** — `orkai start` / `orkai stop` (and `orkai open` on Pro)

TTY-only first-run: `orkai setup --terminal`. After unlock, `orkai config embedding` still works.

Full walkthrough: [getorkai.com/docs/quick-start](https://getorkai.com/docs/quick-start)

---

## What you get

- Embedded SQLite + vector search + full-text search — no Docker required
- MCP server for AI agents (`overview()`, standards, sessions, code search)
- Local web dashboard at `http://localhost:9090`
- `orkai index`, `orkai search`, `orkai review`, and more

Product source and development happen in the main orkai codebase; **this repository publishes installable releases only.**

---

## Version

Current release: **[`VERSION`](VERSION)** (semver, e.g. `0.2.0`).

Maintainers bump in the product monorepo with `make release-installer` (default: minor bump). Pin installs with `ORKAI_VERSION=v0.2.0` on the install script.
