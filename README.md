# ChromatiKeys — Mobile (iOS + Android)

The React Native (Expo) build of ChromatiKeys. It shares an **identical pure-JS core** with the web
app (`src/core/` is copied verbatim), so theory, songs, instruments, and the difficulty model stay in
lockstep across platforms. Only the audio engine and the UI layer are platform-specific.

## ⚠️ Important: this needs a development build, not Expo Go

`react-native-audio-api` (the audio engine) ships native code, so the app **cannot run in the standard
Expo Go client**. Use a dev build (`expo run:ios` / `expo run:android`) or EAS Build.

## Prerequisites
- Node 18+
- For iOS: macOS + Xcode. For Android: Android Studio + an emulator or device.
- `npm i -g expo` (optional; `npx expo` works too)

## Quick start
```bash
npm install

# Align native deps to your installed Expo SDK (recommended — the versions in package.json are a baseline):
npx expo install expo-linear-gradient expo-status-bar react-native-svg \
  @react-native-community/slider react-native-audio-api lucide-react-native

# Run a dev build on a simulator/device:
npx expo run:ios          # or: npx expo run:android
```
First launch generates the native `ios/` and `android/` projects (prebuild). Audio starts on first tap.

## Project structure
```
chromatikeys-mobile/
├─ App.js                      # entry: header, settings, sheet panel, surface, modals + play-along engine
├─ app.json                    # Expo config (portrait, dark UI, iOS background-audio mode)
├─ babel.config.js
├─ src/
│  ├─ core/                    # SHARED, identical to the web build — DO NOT fork
│  │  ├─ theory.js  instruments.js  songs.js  themes.js
│  │  ├─ audio/nativeAudio.js  # same Web Audio graph via react-native-audio-api
│  │  ├─ components/
│  │  │  ├─ Sheet.js           # color-coded staff — react-native-svg
│  │  │  ├─ Surface.js         # keys / bars / pads — Pressable + expo-linear-gradient
│  │  │  └─ Panels.js          # settings, sheet panel, library drawer, theme + pro modals
│  │  └─ ui/glass.js           # liquid-glass styles
└─ SPECIFICATIONS.md
```

## Dependencies
`expo` · `react-native` · `react-native-audio-api` (audio) · `react-native-svg` (notation) ·
`expo-linear-gradient` (key/theme gradients) · `@react-native-community/slider` (tempo) ·
`lucide-react-native` (icons) · `expo-status-bar`.

## RN-specific deltas (vs. the web build)
These are intentional platform adaptations, documented so you know what to harden before shipping:

- **Touch model:** each key/bar/pad is a `Pressable` (`onPressIn`=note-on, `onPressOut`=note-off),
  which gives reliable multitouch. **Sliding/glissando across keys** is a planned enhancement —
  add `react-native-gesture-handler` hit-testing against measured layouts to match the web behavior.
- **Liquid glass:** RN has no `backdrop-filter`. `ui/glass.js` approximates with translucency + shadow.
  For true frosted blur, wrap panels in `<BlurView>` from `expo-blur`.
- **Theme color picker:** uses preset swatches (no native color input). For a full wheel, add
  `react-native-wheel-color-picker`.
- **Wood theme:** approximated as a 2-tone gradient (the web build uses a CSS wood-grain pattern).
- **Reverb:** `nativeAudio.js` guards `ConvolverNode` in try/catch and runs dry if a given
  `react-native-audio-api` version lacks it.

## Build for stores
Use **EAS Build** (`npx eas build -p ios` / `-p android`). Add app icons/splash to `assets/` and
reference them in `app.json` before release. iOS audio: `UIBackgroundModes: ["audio"]` is preset;
review `react-native-audio-api` docs for audio-session configuration.

## Notes
- Sheet music is generated from note data (no image assets). Shipped songs are public domain.
- Swap synth voices for sampled soundfonts for production (see SPECIFICATIONS → Audio).
