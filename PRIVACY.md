# PyForge Privacy Notice

Last reviewed: 7 December 2026

## Overview

PyForge is a browser-based Python learning project. This notice describes the behaviour visible in the current repository source. It is not a promise that hosting providers or third-party services collect no technical data.

## Information stored in your browser

The current application saves learning state in the browser's `localStorage`, using the key `pyforge_state_v2`. This can include lesson completion, study time, challenge results, code drafts, timer settings, execution-timeout preference, and theme preference.

This data is stored by your browser on your device. It is not the same as a cloud account or a server-side backup. Clearing site data, using private browsing, changing browsers, or changing devices may remove or make this information unavailable. The app includes progress export/import functionality; keep exported files private because they may contain your learning data and code drafts.

## Python code execution

Python execution is provided by Pyodide in a Web Worker in your browser. The application source sends the code and supplied input values to that worker for execution. The current implementation does not send the submitted Python code to a PyForge application backend.

Python code can still perform actions within the capabilities of the Pyodide runtime and browser environment. Do not use PyForge to run code you do not trust, and do not enter passwords, API keys, personal information, or other secrets into code or input prompts.

## Third-party services and network requests

The current source loads Pyodide version 0.27.7 from jsDelivr's CDN at `cdn.jsdelivr.net`. Your browser must contact that service to download the runtime and its required files. The website is also delivered through its hosting provider. Those providers may process technical information such as IP address, browser details, request metadata, and security logs under their own policies.

PyForge does not control the privacy practices of those providers. Review their policies if you want to understand their data handling.

## Analytics, accounts, and payments

The current repository version does not implement a PyForge user account or payment flow. This notice does not cover any future integrations, analytics, forms, or external services that may be added later.

## Your choices

- You can clear PyForge's site data through your browser settings.
- You can avoid entering personal or confidential information.
- You can choose not to use the online runtime if you do not want your browser to download Pyodide from its CDN.
- Keep progress exports secure and delete them when no longer needed.

## Changes

This notice should be updated whenever the app's data handling, hosting, dependencies, or integrations change. The live website may differ from the source reviewed for this notice.

## Contact

For privacy questions, contact: virajsehgal29@gmail.com

---

This document is informational and is not legal advice.
