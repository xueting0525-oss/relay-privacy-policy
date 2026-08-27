# Relay

Relay is a local-first Chrome extension prototype for saving structured work checkpoints in ChatGPT and resuming them in Gemini.

## What works

- Adds a **Save checkpoint** control to ChatGPT conversation pages.
- Captures the visible conversation and visible file references.
- Creates an editable Workspace Snapshot with project, goal, current state, completed work, confirmed decisions, prior AI analysis, open questions, next steps, and categorized workspace items.
- Classifies workspace items as Source Files, Working Files, or Generated Artifacts and preserves explicit pages, sheets, sections, versions, replacement status, and version changes.
- Stores checkpoints in `chrome.storage.local`.
- Adds a **Resume** control to Gemini with a hover preview of the latest checkpoint.
- Creates a selective handoff prompt where the user chooses goal, current state, completed work, decisions, questions, next steps, AI context, individual files/artifacts, and optionally the recent transcript.
- Copies the complete handoff prompt with one click and shows immediate **Copied** feedback.

Checkpoint extraction uses the Relay backend and a strict JSON Schema. If the backend is unavailable, Relay saves a clearly labelled local fallback so the capture is not lost.

## Use AI extraction with DeepSeek

Relay sends checkpoint extraction requests through its server to the DeepSeek API. The DeepSeek key stays in the server environment and is never placed in the extension, browser storage, or client-side source code.

1. Copy the environment template and add your own server-side DeepSeek API key:

```sh
cp .env.example .env
```

The default model routing is:

```text
Text-only checkpoint → deepseek-v4-flash
Checkpoint with images → deepseek-v4-flash-vision-exp
```

The current browser capture transfers visible conversation text and file references only, not file binaries. It therefore normally uses the text model. The vision route is ready for the later image-transfer feature.

2. Start the local Relay backend:

```sh
npm run server
```

The local development server listens on `http://127.0.0.1:8787`. Keep the terminal running while using AI extraction. A successful start prints:

```text
Relay backend listening on http://127.0.0.1:8787
AI extraction: DeepSeek API (check /api/health for configuration status)
```

You can verify the connection at `http://127.0.0.1:8787/api/health`. `aiConfigured` should be `true`. Then reload the extension at `chrome://extensions` and refresh ChatGPT.

Keep the terminal running while using AI extraction. Do not expose this local development server directly to the public internet. A public release should deploy it behind HTTPS with authentication, per-user quotas, production rate limiting, and an origin allowlist for the published extension ID.

## Load the extension

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer mode**.
3. Choose **Load unpacked**.
4. Select this project directory.
5. Pin Relay if you want one-click access to the side panel.

After editing extension files, choose **Reload** on the extension card and refresh any open ChatGPT or Gemini tabs.

## Try the flow

1. Open a conversation at `https://chatgpt.com/`.
2. Choose **Save checkpoint** in the lower-right corner.
3. Review and edit the generated state in Relay's side panel.
4. Choose **Prepare resume**.
5. Open a conversation at `https://gemini.google.com/` while keeping the side panel open.
6. Hover over **Resume** to inspect the latest checkpoint.
7. Click **Resume**, then paste the copied handoff into Gemini.

## Validate locally

```sh
npm run check
```

No package installation is required.

## Privacy behavior

- Capturing happens only after the user chooses **Save checkpoint**.
- Checkpoints remain in browser-local extension storage.
- When AI extraction is configured, the captured conversation is sent to the loopback-only Relay backend, which calls the DeepSeek API.
- The DeepSeek API key remains server-side and is never returned to Relay's extension UI.
- Model output is requested as JSON and validated against Relay's checkpoint structure before it is stored.
- Relay never sends a message to an AI service automatically.
- File entries are references extracted from visible page text; original file binaries are not copied.
- File references are explicitly marked `reference only` in the handoff so the destination AI never assumes it has received the original file.

## Checkpoint v2 shape

```text
Workspace Snapshot
├── Project
├── Goal
├── Current State
├── Completed
├── Confirmed Decisions
├── Prior AI Insights
├── Tentative Ideas
├── Open Questions
├── Next Steps
├── Source Files
├── Working Files
└── Generated Artifacts
```

Each workspace item can include its type, summary, relevant pages/sheets/sections, version, whether it is current or superseded, and explicit changes from the previous version. Cross-checkpoint automatic diffing and original file transfer are not part of this MVP yet.

## Architecture

```text
ChatGPT content script
        ↓
Extension service worker
        ├────────→ Relay backend ────────→ DeepSeek API
        │          key stored server-side
        ↓
chrome.storage.local
        ↓
Relay side panel → editable checkpoint → resume prompt
        ↓
Gemini content script
```

Platform-specific DOM code lives in `content/content-script.js`. The next refactor should split it into adapters before adding Gemini or other destinations.
