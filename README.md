# タイムバンク - シェアオフィス

Time Bank System for Shared Office Spaces.

A mobile-first PWA built with React + Tailwind CSS (single-file, no build step).

## Features

- **Time Credit Economy** - Earn and spend TC (Time Credits) for helping others
- **Task Board** - Post help requests or browse available tasks
- **Transaction Ledger** - Track your earnings and spending history
- **Rewards Exchange** - Redeem TC for office perks and services
- **Profile & Skills** - Showcase your skills and manage your account
- **QR Scan** - Check-in/check-out for shared office resources

## Design

Japanese minimalist design inspired by Muji, LINE, and PayPay:

- Single accent color (indigo) against white backgrounds
- Clean typography with Hiragino Sans + system fonts
- Rounded corners, no decorative clutter
- Subtle animations (fade + slide transitions)
- Mobile-first layout (max 480px, bottom nav, safe areas)

## Tech Stack

- React 18 (via CDN)
- Tailwind CSS 3 (via CDN)
- Babel Standalone (for JSX)
- PWA: manifest.json + Service Worker

## Deployment

This is a static PWA - deploy to any static hosting:

### GitHub Pages
```bash
git remote add origin https://github.com/YOUR_USERNAME/timebank-shared-office.git
git branch -M main
git push -u origin main
```
Then enable GitHub Pages in repo settings (Source: main branch, root folder).

### Live Demo
Once deployed, the app will be available at:
`https://YOUR_USERNAME.github.io/timebank-shared-office/`

## Local Usage

Simply open `index.html` in a browser. No build tools needed.

## Project Structure

```
timebank-shared-office/
├── index.html       # Main app (React SPA, ~42KB)
├── manifest.json    # PWA manifest
└── sw.js            # Service Worker
```
