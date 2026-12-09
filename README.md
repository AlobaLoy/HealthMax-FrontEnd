# HealthMax (Frontend)

Mobile app (Expo / React Native) for **HealthMax** — scan a packaged food's barcode to get an
instant, personalized health score (0–100, grade A–E), see why it scored that way, and get
healthier alternatives. Also tracks scan history, streaks/points, badges, and a leaderboard,
and lets you export your analytics as CSV.

Screens: login/register, home, barcode scanner (with result sheet + alternatives), scan
history, analytics (with CSV export), leaderboard, and profile (health goal / dietary
preference, used to personalize scoring).

This app talks to the [`healthmax-backend`](../healthmax-backend) API for everything —
auth, product/nutrition lookup, scoring, history, and gamification. **The backend must be
running** for login, scanning, and most other features to work.

## Requirements

- Node.js 18+
- The `healthmax-backend` API running somewhere reachable (see its README)
- One of:
  - A web browser (fastest way to try it, no device needed)
  - [Expo Go](https://expo.dev/go) on a physical phone (iOS/Android)
  - Android Studio (emulator) or Xcode (iOS Simulator, Mac only)

## Setup

```bash
npm install
```

### Point the app at your backend

The backend's address is set in `app/utils/api.ts`, and it auto-switches by platform:

```ts
export const API_BASE_URL = Platform.OS === 'web'
  ? 'http://localhost:3000'
  : 'http://192.168.4.142:3000';
```

Web uses `localhost` automatically (browser and backend are on the same machine). Native
(phone/emulator) uses the hardcoded LAN IP, since the device is a different host from your
dev machine — **update that IP** if your machine's address has changed (check with
`ipconfig` / `ifconfig`, see below). There's no `.env` file for the frontend; this is the
only thing you may need to edit.

## Running it

Start the backend first (`npm run dev` in `healthmax-backend`), then:

```bash
npx expo start
```

This opens Metro with a QR code and prints options for each target below. Press the
corresponding key in that terminal.

### Web (`w`) — easiest for day-to-day development

```bash
npx expo start --web
```

Works out of the box — web automatically uses `localhost`. Note: the camera/barcode-scanner
screen doesn't work in a browser (no camera API support in `expo-camera` for web); use this
for everything else.

### Physical phone via Expo Go (`press the QR code / scan it`)

1. Install [Expo Go](https://expo.dev/go) from the App Store / Play Store.
2. Find your computer's LAN IP:
   - Windows: `ipconfig` → look for the `IPv4 Address` under your active Wi-Fi/Ethernet adapter
   - Mac/Linux: `ifconfig` or `ip addr`
3. If it doesn't match the IP already in `API_BASE_URL`'s native branch, update it in
   `app/utils/api.ts` (e.g. `http://192.168.4.142:3000`). **Your phone and computer must be
   on the same Wi-Fi network.**
4. Scan the QR code Expo prints with Expo Go (Android) or the Camera app (iOS).

**Expo Go SDK version mismatch:** the App Store/Play Store always installs the *latest*
Expo Go, which only runs projects on a matching SDK version. This project targets Expo SDK
54 (see `expo` version in `package.json`). If Expo Go complains about an incompatible SDK,
you have two options:
- Use the web or simulator/emulator path instead (see below) — simulators can install an
  Expo Go build matching the exact SDK version.
- Upgrade the project to the SDK Expo Go currently expects (`npx expo install expo@latest`
  then `npx expo-doctor` to fix dependency versions) — a bigger change, not needed just to
  test on a device via simulator/web.

### Android emulator (`a`) / iOS Simulator (`i`, Mac only)

Same as the phone flow, except the emulator/simulator can install the exact Expo Go build
this project needs, so there's no SDK mismatch:
- Android: install Android Studio, create a virtual device, then press `a` in the Expo
  terminal.
- iOS (Mac only): install Xcode, then press `i`.
- `API_BASE_URL` uses the same LAN-IP branch as a physical device — both emulators can
  reach your machine through it as long as the emulator's network is up, so there's usually
  nothing to change here.

## Known non-issues (don't "fix" these)

- A console warning `[Layout children]: No route named "onboarding" exists` — harmless,
  pre-existing; there's a `Stack.Screen` reference to a screen that was never built.
- `expo export --platform web` (static export) fails with `invalid anchor '(tabs)'` — this
  only affects the static web-export build target, not the normal `expo start` dev flow
  used above.

## Project structure

```
app/                # expo-router file-based routes (each file/folder = a screen)
  utils/
    api.ts           # API_BASE_URL + all backend API calls
    storage.ts       # AsyncStorage helpers (auth token, cached data)
  _layout.tsx         # root navigation stack
  login.tsx / register.tsx / home.tsx
  scanner.tsx          # camera + barcode scan + result sheet
  history.tsx / analytics.tsx / leaderboard.tsx / profile.tsx
components/          # shared UI components
constants/, hooks/    # theme, color scheme helpers
```
