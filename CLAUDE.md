# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

MötesAI Pro is a single-file Swedish-language PWA for Mockfjärdsskolan F–9 (Gagnefs kommun) that records meetings via the browser's Web Speech API, then sends the transcript to the Anthropic Claude API to generate structured meeting documentation. The entire application lives in `Index.html` — there is no build system, no package manager, and no test suite.

## Running the App

Open `Index.html` directly in a browser, or serve it with any static file server:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/Index.html
```

Voice recording only works reliably in Safari on iOS and Chrome on desktop (both require HTTPS or localhost). The app will show a "not supported" message in other browsers.

## Architecture

Everything — HTML structure, CSS, and JavaScript — is in one file (`Index.html`). There are no external JS dependencies; the only external resource is the Inter font from Google Fonts.

### Four views (tab-based SPA)
- **Spela in** (`view-record`) — template picker, record button, live transcript, process button
- **Resultat** (`view-result`) — spinner while processing, rendered AI output, copy/save actions
- **Historik** (`view-history`) — list of saved meetings from `localStorage`
- **Inställningar** (`view-settings`) — API key input, school info display

View switching is done by toggling the `.active` class via `showView(name)`.

### Recording flow
`startRecording()` creates a `SpeechRecognition` (or `webkitSpeechRecognition`) instance set to `sv-SE`, `continuous: true`, `interimResults: true`. The `onend` handler restarts the recogniser while `isRecording` is true to keep it alive indefinitely. Final text accumulates in `finalTranscript`; interim text is shown greyed out. On stop, if the combined transcript is >10 chars the process bar appears.

### AI processing (`processWithAI`)
Calls `https://api.anthropic.com/v1/messages` directly from the browser using the key stored in `localStorage` (`motesai_apikey`). Model: `claude-sonnet-4-20250514`, `max_tokens: 2000`. The system prompt is selected by `buildSystemPrompt(template)` which returns one of 8 Swedish template strings (protokoll, medarbetarsamtal, eht, arbetslagsmote, atp, vardnadshavare, actions, fri).

### Persistence
Two `localStorage` keys:
- `motesai_apikey` — the raw Anthropic API key (validated client-side for `sk-ant-` prefix)
- `motesai_history` — JSON array of up to 50 result objects `{ id, template, date, time, content, transcript }`

### Markdown rendering
`simpleMarkdown(text)` is a hand-rolled renderer (no library). It handles `##`/`###` headings, `**bold**`, `---`, pipe tables, and `-`/`•`/numbered lists. Changes to output formatting go here.

## Key Conventions

- The UI language is **Swedish throughout** — all labels, prompts, toast messages, and AI outputs are in Swedish.
- The app is **hardcoded to Mockfjärdsskolan F–9** and principal **Saulius Andrekus**. These appear in the header, settings, system prompts, and generated documents.
- CSS uses four CSS custom properties for the stone colour palette (`--stone-white`, `--stone-light`, `--stone-mid`, `--stone-dark`) plus `--orange: #C96B30`. Keep all new UI within this palette.
- The layout is capped at `max-width: 480px`, centred, designed for mobile-first (iPhone Safari PWA).
- The app has **no CORS proxy** — the Anthropic API must allow browser-direct calls via the key the user provides. The `anthropic-version: 2023-06-01` header is required by the API.
