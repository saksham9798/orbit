# Orbit

Orbit is a small, browser-based AI chat app. It uses AI Horde's free community inference network; no account or API key is required.

## Run locally

From this folder, start a static web server:

```powershell
py -m http.server 8000
```

Then open <http://localhost:8000>. A local server is needed because browsers restrict network requests from pages opened directly as files.

## Features

- Community-worker AI chat and conversation history saved in this browser.
- Live weather lookup via Open-Meteo (no API key); ask about weather for a named city, or allow browser location access.
- An approximate active-chat prompt-size meter; prompts are limited to 16,000 characters and replies can use up to 1,024 tokens per generation.
- Attach up to five text files (up to 1 MB each) or PDFs (up to 8 MB each).
- PDF text is extracted in the browser with PDF.js; scanned/image-only PDFs are not supported.
- Messages and extracted attachment text are sent to AI Horde and may be processed by independent community workers. Weather questions are answered directly from Open-Meteo; the chosen city or browser-approved location is sent to Open-Meteo. Do not submit sensitive information.

## Free community inference

AI Horde is a volunteer-operated inference network. Orbit uses its public anonymous account, so requests may queue and model availability or response times can change with worker activity. The app chooses an available chat model, limits each request to 200 kudos, and requests up to 1,024 tokens per generation when supported by the selected worker. If a worker reports that it stopped because it reached the output limit, Orbit automatically asks it to continue, up to six times. Requests that exceed the service cap are rejected with an actionable message.

The prompt meter estimates the serialized request size; Orbit stops prompts above 16,000 characters before sending. Older chat turns may be dropped by AI Horde to fit an available worker's context window.

This model is text-only; image uploads are not supported. An internet connection is needed for the AI service, Google Fonts, and PDF.js (loaded from jsDelivr when a PDF is attached).

Weather requests use the free Open-Meteo geocoding and forecast APIs. Include a city or town for best results; if you omit it, Orbit asks the browser for permission to use your current location.
