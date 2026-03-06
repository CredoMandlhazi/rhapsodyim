# Rhapsody of Realities — Vite + React + TypeScript

A full-featured mobile-first devotional app.

## Stack

- **Vite 5** — lightning-fast dev server & build tool
- **React 18** + **TypeScript 5**
- **Lucide React** icons
- **No CSS framework** — all styles via CSS-in-JS (GlobalCSS.tsx)

## Project Structure

```
rhapsody-vite/
├── index.html                  ← Vite entry (root level)
├── vite.config.ts
├── tsconfig.json
├── package.json
└── src/
    ├── main.tsx                ← React root mount
    ├── App.tsx                 ← App shell + routing
    ├── vite-env.d.ts           ← Vite type reference
    ├── types/
    │   └── index.ts            ← All 50+ TypeScript interfaces
    ├── constants/              ← Typed data (no magic strings)
    │   ├── logo.ts             ← Base64 app logo
    │   ├── languages.ts        ← 13 supported languages
    │   ├── translations.ts     ← i18n strings + tr() helper
    │   ├── appData.ts          ← Books, transactions, notifications
    │   ├── mediaData.ts        ← Live channels, videos, music, news
    │   ├── communityData.ts    ← Posts, groups, testimonials, notes
    │   ├── kidsData.ts         ← Stories, memory verses, activities
    │   ├── teevoData.ts        ← Teen challenges, clubs, leaderboard
    │   └── plansData.ts        ← Plans, prayer, events, giving
    ├── hooks/
    │   └── useToast.ts         ← Reusable toast hook
    ├── styles/
    │   └── GlobalCSS.tsx       ← All CSS-in-JS variables & rules
    ├── navigation/
    │   └── navConfig.tsx       ← Bottom nav tab definitions (adult/teen/kids)
    ├── components/
    │   ├── ui/
    │   │   ├── Sheet.tsx       ← Bottom-sheet modal
    │   │   ├── Inp.tsx         ← Styled input field
    │   │   ├── Toasts.tsx      ← Toast notification renderer
    │   │   └── QA.tsx          ← Quick-action button
    │   ├── layout/
    │   │   ├── Header.tsx      ← Top app bar
    │   │   ├── PageHeader.tsx  ← Sub-page back header
    │   │   └── BottomNav.tsx   ← Bottom navigation bar
    │   └── overlays/
    │       ├── NotifSheet.tsx  ← Notification panel
    │       ├── SearchSheet.tsx ← Global search
    │       └── LangSheet.tsx   ← Language switcher
    └── pages/
        ├── auth/               Splash · Welcome · Login · Register · Otp · AgePicker
        ├── home/               HomePage
        ├── store/              StorePage · BookDetailSheet · PurchaseSheet · ReaderSheet
        ├── media/              MediaPage · VideoPlayerSheet · ArticleSheet · ShortsSheet
        ├── wallet/             WalletPage · TopUpSheet · SendSheet · HistorySheet · BtcSheet
        ├── social/             CommunityPage (Stories + Shorts + Feed)
        ├── groups/             GroupsPage
        ├── testimonials/       TestimonialsPage
        ├── notes/              NotesPage
        ├── prayer/             PrayerPage
        ├── plans/              PlansPage
        ├── events/             EventsPage
        ├── give/               GivePage
        ├── subscription/       SubscriptionPage
        ├── settings/           SettingsPage
        ├── profile/            ProfilePage
        ├── more/               MorePage
        ├── teevo/              TeevoPage (Teen Zone)
        └── kids/               KidsPage (RORK TV + Kids Zone)
```

## Quick Start

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Build for Production

```bash
npm run build
# Output goes to dist/
npm run preview  # preview the build locally
```

## Deploy to GitHub Pages

1. Edit `package.json` — set homepage (used by gh-pages):
   ```json
   "homepage": "https://CredoMandlhazi.github.io/rhapsodyim"
   ```

2. In `vite.config.ts` — update base to match your repo name:
   ```ts
   base: '/rhapsodyim/',
   ```

3. Deploy:
   ```bash
   npm run deploy
   ```

This builds to `dist/` and pushes to the `gh-pages` branch automatically.
Enable GitHub Pages → Source: **gh-pages branch** in your repo settings.

## Features

- 13-language support (i18n with `tr()` helper)
- Age-based profiles: Kids / Teen / Adult with separate navigation
- Digital Wallet (USD + BTC) with transaction history
- Media Hub: Live TV, Music, YouTube Shorts, News
- Social Feed with 24-hour Stories
- Store with book reader
- Prayer Wall, Bible Plans, Events, Giving
- Groups, Testimonials, Notes
- Kids Zone (RORK TV) + Teen Zone (Teevo)
- Subscription management
- Settings, Notifications, Global Search
# rhapsodyim
