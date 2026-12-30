# Automation Command Hub (PWA)

A clean, banner-free, mobile-first Progressive Web App for daily AI news, automation/testing skills, and a curated **To Do** video learning queue — backed by your own Google Sheet via a token-protected Google Apps Script API.

## Security Model
- This repository contains **zero personal data, zero Spreadsheet IDs, and zero tokens**.
- Your Google Apps Script API URL and private `API_TOKEN` are entered once per device in the app's **Connect** screen and stored locally in `localStorage`.
- All API calls (`doGet` and `doPost`) verify the token against `PropertiesService.getScriptProperties().getProperty('API_TOKEN')`.

## Setup
1. In your Google Apps Script project (**Project Settings → Script Properties**), add:
   - Key: `API_TOKEN`
   - Value: a strong random passphrase/token
2. Deploy the Apps Script web app as:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone` (requests without a valid `API_TOKEN` are rejected)
3. Open your GitHub Pages URL on laptop or mobile, enter your Apps Script `/exec` URL and `API_TOKEN`, and tap **Connect**.
4. On mobile, use **Add to Home Screen** for a full-screen, banner-free app experience.
