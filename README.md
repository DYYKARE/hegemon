# Hegemon

**English** · [Türkçe](README.tr.md)

Offline turn-based grand strategy game for Android. Pick a country, grow its economy, build an army and compete for world hegemony. Built with React, Vite and Capacitor. It runs fully offline and needs no API key or server.

Status: in the Google Play release process.

| World map | Declaring war | Economy | Diplomacy |
| --- | --- | --- | --- |
| ![World map](store-assets/ekran-goruntuleri/1-harita.png) | ![Declaring war](store-assets/ekran-goruntuleri/2-savas-ilan.png) | ![Economy](store-assets/ekran-goruntuleri/3-ekonomi.png) | ![Diplomacy](store-assets/ekran-goruntuleri/4-diplomasi.png) |

## Tech stack

React · TypeScript · Vite · Capacitor (Android) · Playwright

## Development

```bash
npm install
npm run dev          # http://localhost:3000
npm run android      # dev server on a connected device via adb reverse
```

## Tests

```bash
npm run lint             # TypeScript type check
npm test                 # engine play-test suite (headless Chrome, ~15 s)
npm run test:guide       # guide validation matrix (3 countries × difficulty × map)
npm run test:e2e         # Playwright E2E with page objects, 4 viewports (desktop, tablet, mobile landscape and portrait)
npm run test:e2e:headed  # run E2E while watching the browser
npm run test:all         # everything (the CI gate)
```

CI: `.github/workflows/playtest.yml` runs on every push and pull request. `.github/workflows/playwright.yml` runs on every push and pull request, and daily at 06:00 UTC.

## Android builds

```bash
npm run apk   # build a debug APK and install it on the connected device
npm run aab   # signed release AAB for the Play Store (see the release guide for signing setup)
```

## Documentation

The documents below are written in Turkish.

- [docs/oyun-mantigi.md](docs/oyun-mantigi.md): game loop, economy, combat maths and AI
- [docs/savas-matematigi.md](docs/savas-matematigi.md): design history of the combat system
- [docs/test-matrisi.md](docs/test-matrisi.md): test matrix
- [docs/play-store-yayin.md](docs/play-store-yayin.md): step-by-step Google Play release guide
- [docs/gizlilik-politikasi.md](docs/gizlilik-politikasi.md): privacy policy (Turkish and English)
