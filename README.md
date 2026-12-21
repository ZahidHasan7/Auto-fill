# Personal Autofill Assistant

Local-first Chrome Manifest V3 extension for one-click form analysis and autofill.

## Release v1.8.0

This repository contains the complete TypeScript source, automated tests, demo form, CI workflow, documentation, and installable extension package under `releases/v1.8.0/`.

## Install

1. Download and extract `releases/v1.8.0/Personal-Autofill-Assistant.zip`.
2. Open `chrome://extensions`.
3. Enable Developer mode and choose **Load unpacked**.
4. Select the extracted folder containing `manifest.json`.
5. Add your own profile information in the dashboard.
6. Open a form and click **Scan & autofill**.

The public release starts with an empty profile. No real applicant identity data is bundled.

## Build and test

```bash
npm install
npm test
npm run build
```

## Privacy

The password-free release stores data locally without encryption. Do not store passwords, authentication tokens, payment credentials, or secrets. See [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md).

The extension does not request broad host permissions, upload profile data, call external AI APIs, submit forms, or automatically upload documents.

## Verification

Build and automated tests are included. Live Chrome testing against every website is not claimed. Review autofilled fields before submitting any application.
