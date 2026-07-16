# Chatbox Lite

A single-file, zero-backend browser chat app supporting OpenAI, Claude, Gemini, DeepSeek, Ollama, and any OpenAI-compatible provider.

## How to run

The workflow **"Start application"** serves the project with Python's built-in HTTP server on port 5000:

```
python3 -m http.server 5000
```

No build step or dependencies needed — everything is self-contained in `index.html`.

## Configuration

API keys are entered **inside the app** via the ⚙ Settings panel (bottom-left). They are stored only in your browser's `localStorage` and never sent anywhere except your chosen model API.

## Project structure

```
index.html            — the entire app (single file)
manifest.webmanifest  — PWA manifest (enables Chrome/Edge install)
sw.js                 — service worker (offline caching)
icon-192.png          — PWA icon
icon-512.png          — PWA icon
chatbox-lite/         — subfolder with original source files from the zip
```

## User preferences

<!-- Add personal preferences here -->
