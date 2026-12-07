# PyForge Architecture

## Project shape

The current application is primarily a single-page frontend in `index.html`, built with HTML, CSS, and JavaScript. It does not require a PyForge application server for the core learning interface.

## Main components

- **User interface:** dashboard, learning path, command encyclopedia, problem-solving arena, Free Coding Mode, and settings.
- **Course data:** lesson and challenge content is defined in the frontend source.
- **Progress and preferences:** JavaScript state is serialized to browser `localStorage` under `pyforge_state_v2`. The source also attempts to migrate state from `pyforge_state_v1`.
- **Python runtime:** Pyodide 0.27.7 is loaded from jsDelivr.
- **Execution worker:** a Web Worker runs Python so long-running code is less likely to block the main page. The page communicates with the worker using messages and applies an execution timeout.
- **Hosting:** the live deployment is hosted separately from this repository's browser-side execution logic.

## Runtime flow

1. The browser loads the PyForge page.
2. The frontend reads saved state from localStorage.
3. When Python execution is requested, the frontend prepares the code and any input values.
4. The Web Worker loads/uses Pyodide and executes the code.
5. The worker sends output or an error back to the frontend.
6. The frontend displays the result.

## Important boundaries

- The terminal-like interface is part of the website UI; it should not be described as a general-purpose operating-system shell.
- Browser localStorage is device/browser-specific and is not a cloud sync service.
- The Python runtime is a third-party dependency fetched from a CDN.
- A Web Worker improves responsiveness but is not, by itself, a complete security sandbox or a guarantee that arbitrary code is harmless.
- This document describes the repository source and may become outdated when the implementation changes.

## Updating this document

When changing the runtime, storage, external scripts, hosting, or application structure, update this document and the privacy notice together.
