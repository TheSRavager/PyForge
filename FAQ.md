# Frequently Asked Questions

## Is PyForge free?

Yes. PyForge is intended to provide free access to its learning experience.

## Do I need to install Python?

No local Python installation is required for the browser-based learning and coding features. PyForge loads Pyodide in the browser.

## Where does my progress go?

The current version saves progress and preferences in your browser's localStorage. It is not automatically synced between devices or browsers.

## Will I lose my progress?

Clearing site data, using private browsing, or changing devices/browsers can make locally saved progress unavailable. Use the app's progress export feature when available and store the export somewhere safe.

## Does PyForge send my Python code to its own server?

The current repository implementation executes Python in a browser Web Worker using Pyodide. It does not send submitted code to a PyForge application backend. Your browser does contact external hosting/CDN services to load the website and Pyodide runtime.

## Why does the Python runtime take time to load?

The browser may need to download Pyodide and its runtime files from the CDN, especially on the first visit or after browser cache is cleared. Network speed and device performance affect load time.

## Is the terminal a real computer terminal?

No. The terminal-style interface is part of the learning website. Do not assume it provides a full operating-system shell.

## Can I contribute?

Yes. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## How do I report a security issue?

Follow the private reporting instructions in [SECURITY.md](SECURITY.md). Do not post sensitive vulnerability details in a public issue.

## Where can I report a bug or suggest an improvement?

Use the repository's GitHub Issues and select the relevant template.
