# Money Planner

A simple, private money planner that runs in your phone's browser and installs like an app. Amounts are in Indian rupees (₹). No account, no ads, no cost.

**Live app:** https://ak0425906-star.github.io/money-planner/

## What it does

- Log spending and income in a few taps, with quick-add shortcuts for things you buy often
- Daily "safe to spend" figure based on your monthly budget
- Payday setup: add each income source with the day of the month it arrives
- Repeating entries for rent, EMIs and subscriptions
- Category limits with warnings at 80% and when you go over
- Bills, savings goals and net worth tracking
- Insights with a short summary of the month
- Undo after deleting an entry
- Optional fingerprint or phone-unlock lock
- Optional automatic backup to your own Google Drive
- Copy and paste bridge to ChatGPT for entering and reviewing data by chat
- Light and dark themes, works offline

## Install on your phone

1. Open the live app link in Chrome (Android) or Safari (iPhone).
2. Android: open the browser menu and choose Install app or Add to Home screen.
3. iPhone: tap Share, then Add to Home Screen.

It then opens full screen like a normal app. After an update, close and reopen the app once. To see a new icon, remove the old shortcut and add it again.

## Your data

All data stays on your device, in the browser's local storage. Nothing is sent to a server. If you turn on Google Drive backup, a single backup file is stored in a private app folder in your own Drive that only this app can access.

Clearing the browser's site data erases the app's data, so keep the Drive backup on.

## Files

- index.html is the whole app (HTML, CSS and JavaScript in one file)
- manifest.webmanifest holds the app name, colors and icon
- sw.js is the service worker that makes offline use possible

## Hosting

The app is served for free by GitHub Pages from the main branch. Any change pushed to main goes live within a couple of minutes.

## License

Personal project, all rights reserved.
