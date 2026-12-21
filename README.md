# Pastecove — Mac Clipboard Manager, Screenshot OCR & Local MCP

**Free for a limited time.** Press `⌥C` to search clipboard history on your Mac, or copy text from screenshots with on-device OCR.

[Official Website](https://pastecove.fuzonga.com/) · [简体中文](README.zh-CN.md) · [Local MCP Page](https://pastecove.fuzonga.com/mcp) · [FAQ](https://pastecove.fuzonga.com/faq) · [Comparisons](https://pastecove.fuzonga.com/compare/)

> Everything you copied. One keystroke away.  
> Press `⌥C` to open a clipboard shelf from the top of your Mac screen—preview screenshots, find earlier links, pin captures, hide cluttered menu bar icons, and optionally expose read-only history & OCR to Codex or Claude Code via local MCP.

![Pastecove clipboard shelf with search, filters and recent copies](images/clipboard-history.png)

---

## Download v0.3.4

Open **Apple menu → About This Mac**. If you see **Chip** with an Apple M-series name, choose **Apple Silicon (arm64)**. If you see **Processor** with an Intel name, choose **Intel (x86_64)**.

- **Latest version:** `v0.3.4` (requires **macOS 14 Sonoma or later**, Apple Silicon & Intel)
- **Price:** **Free for a limited time** — every feature included, no account, no in-app analytics
- **Direct download:** [https://pastecove.fuzonga.com/](https://pastecove.fuzonga.com/)
  - [Apple Silicon DMG](https://pastecove.fuzonga.com/downloads/Pastecove-0.3.4-arm64.dmg) (4.6 MB)
  - [Intel DMG](https://pastecove.fuzonga.com/downloads/Pastecove-0.3.4-x86_64.dmg) (4.9 MB)
- **Security & signing:** Signed with **Developer ID** and **notarized by Apple**. See the [FAQ](https://pastecove.fuzonga.com/faq) for SHA-256 checksums, installation and permissions.

Open the DMG, drag **Pastecove** into **Applications**, then open it from there. Copy a link and press `⌥C` to find it on the shelf. [Release notes](https://github.com/frankxiongsir/pastecove/releases/tag/v0.3.4)

---

## Key Features

- **Clipboard History Shelf (`⌥C`)**: Instant top-bar shelf for text, code, links, colors, images (OCR searchable), and files. Supports `⌘1–9` quick paste, plain-text paste, large preview, collections, paste stack (`⌥⇧⌘V`), Paste As transforms (JSON, case, clean links, Base64), and text snippets. Password-manager copies are skipped automatically.
- **Screenshots & On-Device OCR**: Area (`⌥⇧⌘4` with magnifier & color picker), window (`⌥⇧⌘5`), fullscreen (`⌥⇧⌘3`), scrolling / long screenshots (`⌥⇧⌘6` with auto-scroll & sticky-header handling), delayed capture (`⌥⇧⌘D`), and on-device Apple Vision OCR + QR/barcode recognition (`⌥⇧⌘T`).
- **Screenshot Editor & Pins**: Arrows, shapes, pen, highlighter, text, numbered steps, pixelate, blur, spotlight, crop, **edit words inside a screenshot (`E`)**, automatic sensitive-data redaction (emails, phone numbers, keys/tokens, card/ID numbers, IP, IBAN), custom watermarks, social/presentation backgrounds, and floating pins with Live Text & click-through.
- **Screen Recording**: Record area, window, or screen to MP4 (`⌥⇧⌘8`) or looping GIF (`⌥⇧⌘9`) with pause, system audio/mic, and click/keystroke overlays.
- **Menu Bar Manager & System Monitor**: Hide icons behind an arrow or always-hidden zone, quick hidden-items panel (`⌥⇧⌘H`), Search Menu Bar (`⌥⇧⌘M`, including behind the notch), and compact CPU/memory/network/battery monitor.
- **Optional Local MCP Server (`v0.3.0+`)**: Connect Codex, Claude Code, WorkBuddy, or other local MCP clients to query your clipboard history, screenshot OCR, pinned items, and snippets via **7 read-only tools**—strictly local stdio, no network or listening port, off by default.

---

## Built-in Local MCP Server

![Local MCP access and Copy setup prompt in Clipboard settings](images/mcp-en.webp)

Only enable access for trusted clients. A cloud AI client may send results to its provider.

Pastecove ships a native macOS local MCP helper inside the app bundle. See the [official Local MCP page](https://pastecove.fuzonga.com/mcp) or [MCP.md](MCP.md) for full details and tutorial videos.

1. Open **Pastecove → Settings → Clipboard → MCP** and enable local MCP access.
2. Click **Copy setup prompt** and paste it into Codex, Claude Code, or your trusted MCP client—or configure it manually:

```json
{
  "mcpServers": {
    "pastecove": {
      "command": "/Applications/Pastecove.app/Contents/MacOS/pastecove-mcp",
      "args": []
    }
  }
}
```

- **Read-only by design:** 7 read-only tools cannot write, edit, or delete data.
- **Zero network surface:** Local stdio helper with no open port.
- **Privacy controls:** Off by default; toggling off blocks calls immediately. Filters known password managers, private copies, verification codes, and excluded apps.

---

## How Pastecove Compares

Full side-by-side comparisons checked against official product websites:

| Comparison | Highlights | Link |
|---|---|---|
| **Pastecove vs Paste** | Local Mac tool (free for a limited time) + screenshots + local MCP vs subscription clipboard manager with iCloud sync | [Read comparison](https://pastecove.fuzonga.com/compare/paste) |
| **Pastecove vs CleanShot X** | Clipboard shelf (free for a limited time) + screenshots + menu bar manager vs paid screenshot suite | [Read comparison](https://pastecove.fuzonga.com/compare/cleanshot-x) |
| **Pastecove vs Shottr** | Clipboard history + scrolling screenshots + recording + MCP | [Read comparison](https://pastecove.fuzonga.com/compare/shottr) |
| **Pastecove vs Snipaste** | Native macOS Swift UI + clipboard shelf + OCR + menu bar manager | [Read comparison](https://pastecove.fuzonga.com/compare/snipaste) |
| **Pastecove vs Bartender & Ice** | Menu bar hiding + hidden-items panel combined with clipboard & capture | [Read comparison](https://pastecove.fuzonga.com/compare/bartender-ice) |

---

## Languages & Privacy

- **Interface languages:** English, Simplified Chinese (`简体中文`), Japanese (`日本語`), German (`Deutsch`)
- **Privacy:** Local storage on your Mac, no account required, no cloud sync, no in-app telemetry. See [Privacy Policy](https://pastecove.fuzonga.com/privacy).
- **Custom Setup & Support:** Need tailored workflows or team configuration packs (`.pastecoveconfig`)? See [custom setup](https://pastecove.fuzonga.com/#custom), follow updates on X ([@A_Xlove](https://x.com/A_Xlove)), or visit [Support](https://pastecove.fuzonga.com/support).

*This repository is the public home, documentation, and MCP directory entry for Pastecove.*
