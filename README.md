# Pixel Quest — GitHub Edition

A mobile-first, installable Progressive Web App (PWA) study RPG. This version runs on GitHub Pages and can be added to an Android home screen.

## IMPORTANT: How the ZIP works

GitHub does **not** unpack a ZIP and run it as an app when you upload the ZIP. Extract this ZIP first, then upload the files and folders inside it to the root of your GitHub repository. Keep the `.github` folder.

## Publish from Android

1. Download and extract `PixelQuest_GitHub_App.zip` on your Android device.
2. Open https://github.com/new and create a repository named `pixel-quest`. Public or private is your choice; GitHub Pages availability depends on your account/repository plan and settings.
3. In the repository, tap **Add file → Upload files**.
4. Select and upload the extracted project contents: `index.html`, `manifest.webmanifest`, `sw.js`, `assets/`, `.github/`, and this `README.md`. Do not upload only the ZIP.
5. Commit the files to the `main` branch.
6. Open **Settings → Pages**. If prompted, enable GitHub Actions as the build/deploy source. The included workflow deploys the site on each push to `main`.
7. Open the **Actions** tab and wait for “Deploy Pixel Quest to GitHub Pages” to finish successfully.
8. Open the Pages URL shown in the workflow deployment or Settings → Pages.
9. In Android Chrome, open the published URL, tap the browser menu, then choose **Install app** or **Add to Home screen**.

## Features that work now

- Mobile-first Pixel Quest interface
- Focus timer (25, 45 and 60 minutes)
- XP, levels, sessions, daily stats and study streak
- Daily quests with XP rewards
- Physics, Chemistry and Mathematics chapter checklists
- Unlockable/equippable companions
- Achievement milestones
- Player display name
- Local save in the same browser/device
- Offline app shell after first successful load (PWA service worker)

## What is not online yet

This is a working **single-device PWA**, not a true multiplayer service. The study-room screen is a UI preview. GitHub Pages is static hosting and cannot itself provide:
- User sign-in and secure account management
- Shared cross-device progress
- Real-time public/private rooms or live participant counts
- Chat, reporting, moderation or server-side XP validation

Those features require a backend (for example Firebase). Do not treat the room preview as live multiplayer. For a safe public-room launch, add reporting/moderation and privacy controls before enabling open interaction.

## Project files

- `index.html` — app UI and application logic
- `manifest.webmanifest` — installable PWA metadata
- `sw.js` — offline caching
- `assets/icon.svg` — app icon
- `.github/workflows/deploy.yml` — automatic GitHub Pages deployment
