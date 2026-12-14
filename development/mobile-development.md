# Mobile Development Standards

> Authoritative mobile development standards for Expo/React Native applications across all projects.

## Purpose

Establish consistent patterns for building, testing, and distributing mobile applications using Expo and React Native within a monorepo environment. How the app looks and behaves (navigation, sheets, feedback, states, motion) is in [Mobile Design](/standards/governance/mobile-design).

The rules here are grounded in the reference monorepo's Expo apps (`apps/*-mobile`: a reading tracker, a task planner, a collection tracker and the starter template). Where a rule names a file or command from the reference monorepo, other projects follow the same rule with their own equivalent.

## Core Principles

1. **Platform conventions first**: follow the iOS Human Interface Guidelines and Material Design patterns.
2. **Shared-first architecture**: reuse business logic, types, and API clients across web and mobile.
3. **Native when needed**: use native modules (dev builds) for hardware features; Expo Go for pure-JS development.
4. **Offline-first**: screens read local data first and work without a connection; the network refreshes and syncs behind them (see [Offline-First Data](#offline-first-data)).
5. **Permission-respectful**: request only necessary permissions, at the moment they are needed, with explanations in the user's words.
6. **The phone is a client, not an authority**: the server decides who is signed in, what is valid and what is stored; the phone caches, queues and displays.

## Contents

| Area | Sections |
|------|----------|
| Foundations | [Project Structure](#project-structure), [Environment Configuration](#environment-configuration), [Native Permissions and Plugins](#native-permissions-and-plugins) |
| Accounts | [Authentication on Phones](#authentication-on-phones), [Account Deletion and Data Export](#account-deletion-and-data-export) |
| Data | [API Client Standards](#api-client-standards), [Offline-First Data](#offline-first-data) |
| Features | [Navigation Patterns](#navigation-patterns), [Deep Links and Universal Links](#deep-links-and-universal-links), [Push Notifications and Background Work](#push-notifications-and-background-work), [Barcode and Camera Integration](#barcode-and-camera-integration), [In-App Purchases (IAP)](#in-app-purchases-iap) |
| Quality | [Accessibility and Localisation](#accessibility-and-localisation), [Performance Guidelines](#performance-guidelines), [Crash Reporting, Logging and Analytics](#crash-reporting-logging-and-analytics), [Testing](#testing) |
| Shipping | [Privacy and App Store Compliance](#privacy-and-app-store-compliance), [Versions, Builds and OTA Updates](#versions-builds-and-ota-updates), [EAS Build Gotchas](#eas-build-gotchas), [Code Signing and Distribution](#code-signing-and-distribution), [Monorepo Integration](#monorepo-integration) |
| Checklists | [Security Checklist](#security-checklist), [Mobile Release Checklist](#mobile-release-checklist) |

---

## Project Structure

### Standard Mobile App Layout

```
apps/{app-name}/
├── App.tsx                  # Root component (providers, navigation)
├── index.js                 # Custom entry point (NOT expo/AppEntry)
├── app.config.ts            # Expo config (dynamic, TypeScript)
├── eas.json                 # EAS Build profiles per environment
├── metro.config.js          # Metro bundler config
├── babel.config.js          # Babel config
├── tsconfig.json            # TypeScript config
├── package.json             # Dependencies
├── .env.example             # The env contract (API_URL and friends); .env.local is gitignored
├── assets/                  # Static assets (icons, splash)
├── src/
│   ├── components/          # Reusable UI components
│   ├── screens/             # Screen components (one per route)
│   ├── navigation/          # Navigator definitions and the linking config
│   ├── hooks/               # Custom hooks (data fetching, state)
│   ├── lib/                 # Pure, unit-tested decision logic (no React, no I/O)
│   ├── services/            # API client, sync service, external service wrappers
│   ├── db/                  # Local SQLite schema, migrations and queries (offline apps)
│   ├── contexts/            # React context providers (auth, sync, purchases)
│   ├── native/              # Seams to optional native features (Live Activities, widgets)
│   ├── types/               # TypeScript type definitions
│   └── theme/               # Theme configuration
└── __tests__/               # Test files
```

`src/lib/` holds the decisions (what is due, what is locked, what changed) as pure functions; screens only render their results. This keeps the hard logic testable without a device (the task planner: `src/lib/today.ts`, `src/lib/session-clock.ts`).

### Entry Point

**Never use `"main": "expo/AppEntry"`** in monorepo environments with pnpm. The hardcoded `../../App` relative import breaks with pnpm's symlinked `node_modules` structure.

```js
// index.js: custom entry point
import { registerRootComponent } from 'expo';
import App from './App';

registerRootComponent(App);
```

Set `"main": "index.js"` in `package.json`.

---

## Environment Configuration

### API URL Management

API URLs must be configurable per build profile. Never hardcode production URLs in source code.

- The fallback in `app.config.ts` is the **development** API (the dev tunnel), never production and never `localhost` (a phone cannot reach the Mac's `localhost`).
- Each `eas.json` build profile sets `API_URL` explicitly, names its EAS `environment` (so EAS secrets load) and its update `channel`.
- `eas.json` `env` applies to `eas build` only. `eas update` and local builds read `.env.local` instead (see [The OTA environment trap](#the-ota-environment-trap)).

```typescript
// app.config.ts
export default ({ config }: ConfigContext): ExpoConfig => ({
  ...config,
  extra: {
    apiUrl: process.env.API_URL || 'https://devapi-read.example.com',
  },
});
```

```json
// eas.json
{
  "cli": { "version": ">= 12.0.0", "appVersionSource": "remote" },
  "build": {
    "development": {
      "environment": "development",
      "developmentClient": true,
      "distribution": "internal",
      "env": { "API_URL": "https://devapi-read.example.com", "COREPACK_INTEGRITY_KEYS": "0" }
    },
    "preview": {
      "environment": "preview",
      "distribution": "internal",
      "channel": "preview",
      "env": { "API_URL": "https://readapi.example.com", "COREPACK_INTEGRITY_KEYS": "0" }
    },
    "production": {
      "environment": "production",
      "channel": "production",
      "autoIncrement": true,
      "env": { "API_URL": "https://readapi.example.com", "COREPACK_INTEGRITY_KEYS": "0" }
    }
  },
  "submit": { "production": {} }
}
```

An app is not releasable while any profile still holds a placeholder such as `{{PRODUCTION_API_URL}}` (the Starter template ships with these; `/forge:mobile-check` flags them).

### Physical Device Development

Simulators share the host machine's `localhost`, but physical devices cannot reach it. For physical device testing:

1. Point `API_URL` in `.env.local` (gitignored) at the dev tunnel (`https://devapi-<app>.example.com`, the `.env.example` value). The Mac's LAN address (`http://192.168.x.x:4002`) also works on the same Wi-Fi.
2. Restart Metro after changing it: a dev build reads `app.config.ts` when Metro starts.
3. A standalone Release build (`npx expo run:ios --device --configuration Release`) bakes the value in, so rebuild it after a change.

---

## Native Permissions and Plugins

### Permission Configuration

All native permissions must be declared in `app.config.ts` with usage strings that:

- name the app and the feature, in the user's words (no API or framework names);
- say what the person gets, not what the code does;
- cover every permission a native dependency can request, not only the ones you call directly. A missing string crashes the app on first request and is a rejection under App Store guideline 5.1.1.

```typescript
plugins: [
  ['expo-camera', {
    cameraPermission: 'This app uses the camera to scan the barcode on a book so you do not have to type its ISBN.',
  }],
  ['expo-location', {
    locationWhenInUsePermission: 'This app uses your location to show game stores near you.',
  }],
],
```

Ask at the moment of use (the scan button, not app launch), show a short explanation screen first, and keep the feature usable another way when the person says no (type the ISBN instead). See [Mobile Design: Forms and Input](/standards/governance/mobile-design#forms-and-input) for the copy style.

### Dev Builds vs Expo Go

| Feature | Expo Go | Dev Build |
|---------|---------|-----------|
| JS-only libraries | Yes | Yes |
| Native modules (camera, Google sign-in, IAP) | No | Yes |
| Custom native code | No | Yes |
| Setup required | None | `npx expo prebuild` |
| Distribution | QR scan | Install build |

**Rule**: any app using native modules (camera, biometrics, Google sign-in, IAP) must use dev builds. Update the app's `CLAUDE.md` when adding native dependencies. Where a screen can still be useful in Expo Go, load the native module lazily (see [Native Google sign-in](#native-google-sign-in)).

```bash
# Create/update native projects
npx expo prebuild --clean

# Build and run
npx expo run:ios           # simulator
npx expo run:ios --device  # physical device (requires code signing)
```

Adding or upgrading a native module, a config plugin or a permission is a native change: it needs a new build, never an OTA update (see [OTA or rebuild](#ota-or-rebuild)).

---

## Authentication on Phones

### Sign-In Methods

| Method | When | Notes |
|--------|------|-------|
| Email and password | Always | The fallback that works everywhere, including Expo Go and Android without Google Play |
| Google (native) | When the web app offers it | Native SDK, not a web view |
| Sign in with Apple | **Required on iOS whenever Google or any other third-party sign-in is offered** | App Store guideline 4.8 |

Every sign-in is its own session: signing in on the phone never signs the web app or the desktop out.

### Native Google Sign-In

Use `@react-native-google-signin/google-signin` with one OAuth client per platform:

- **One iOS OAuth client per bundle identifier** in Google Cloud. Its reversed client ID is the plugin's `iosUrlScheme`, and the client ID is passed as `iosClientId`.
- **`webClientId` is the web client the backend already accepts.** It sets the ID token's audience, so the backend verifies the phone's token with the same audience check as the web sign-in. No second audience, no trust in profile fields sent by the client.
- **Send the ID token, never profile fields.** The backend verifies the token's signature, issuer and audience and reads the email from it. Posting `email`, `name` and `googleId` from the phone lets anyone sign in as anyone.
- **Lazy-load the native module** so the app still runs in Expo Go. The button stays visible and explains the problem when tapped, rather than disappearing.
- Add the shared pods plugin (`scripts/expo/with-google-sign-in-pods.js` in the reference monorepo) or iOS builds fail on GoogleSignIn 9 (see [EAS Build Gotchas](#eas-build-gotchas)).

```typescript
// app.config.ts
plugins: [
  ['@react-native-google-signin/google-signin', {
    iosUrlScheme: 'com.googleusercontent.apps.<ios-client-id-prefix>',
  }],
  '../../scripts/expo/with-google-sign-in-pods',
],
extra: {
  googleWebClientId: '<web-client-id>.apps.googleusercontent.com',
  googleIosClientId: '<ios-client-id>.apps.googleusercontent.com',
},
```

```typescript
// LoginScreen.tsx
let GoogleSigninModule: typeof import('@react-native-google-signin/google-signin') | null = null;
try {
  GoogleSigninModule = require('@react-native-google-signin/google-signin');
} catch {
  // Expo Go: no native module. The button explains this when tapped.
}

GoogleSigninModule?.GoogleSignin.configure({ webClientId, iosClientId });

const response = await GoogleSignin.signIn();
if (isSuccessResponse(response) && response.data.idToken) {
  await loginWithGoogle(response.data.idToken); // POST /auth/google { credential: idToken }
}
```

On sign-out, also call `GoogleSignin.signOut()` so the next sign-in shows the account chooser instead of signing the same account straight back in.

### Sign in with Apple

App Store guideline 4.8: an app that offers a third-party sign-in (Google, Facebook, and so on) must also offer an equivalent privacy-preserving option, which in practice is Sign in with Apple. Missing it is one of the most common rejections.

- Use `expo-apple-authentication` with `ios.usesAppleSignIn: true` in `app.config.ts` (adds the capability; a native change).
- Show the native `AppleAuthenticationButton` on iOS only, at least as prominent as the Google button, above or beside it.
- Send the `identityToken` to the backend (`POST /auth/apple`). The backend verifies it against Apple's public keys with the **bundle identifier** as audience, then links by Apple's `sub`, not by email.
- Apple sends the name and email **only on the first sign-in**. Send them with that first request and store them; later sign-ins carry only the token.
- Expect private relay addresses (`...@privaterelay.appleid.com`). Never treat them as a reason to block or to ask for "a real email".
- When the account is deleted, revoke the Apple tokens through Apple's REST API (Apple requires this for Sign in with Apple accounts).

```typescript
const credential = await AppleAuthentication.signInAsync({
  requestedScopes: [
    AppleAuthentication.AppleAuthenticationScope.FULL_NAME,
    AppleAuthentication.AppleAuthenticationScope.EMAIL,
  ],
});
await loginWithApple({
  identityToken: credential.identityToken!,
  // Present only on the first sign-in: send now or lose it.
  ...(credential.fullName?.givenName ? { firstName: credential.fullName.givenName } : {}),
  ...(credential.email ? { email: credential.email } : {}),
});
```

### Email and Password

- `textContentType` / `autoComplete` set for email, password and new password, so iCloud Keychain and Google Password Manager fill and save them.
- Server messages are shown as written ("Incorrect email or password", "Too many attempts, try again in 15 minutes"); the app never decides why a sign-in failed.
- Password reset opens the web flow (`Linking.openURL`) unless the app has its own; the account it resets is the same account.

### Token Storage

- **Use `expo-secure-store`** for access token, refresh token and the cached user (keychain on iOS, Keystore on Android).
- **Never use AsyncStorage** for tokens or personal data (unencrypted).
- **Never log tokens**, not even in development.
- Every SecureStore read on launch sits inside the `try` whose `finally` clears the loading state. A keychain error outside it leaves the app on a blank screen for good (a real bug in the reading tracker).

### Refresh

- The API client attaches the access token and, on a 401, refreshes once and retries (see [API Client Standards](#api-client-standards)).
- Concurrent 401s share one refresh promise. The backend returns the same new tokens for a refresh repeated within 60 seconds of a rotation, so two racing requests do not sign the person out.

### Only the Server Ends a Session

The phone signs out on its own only when the server has refused the session. Offline, timeouts and 5xx keep the tokens and the cached user, and the app opens as the last known user.

```typescript
export function isSessionRejected(error: unknown): boolean {
  const status = axios.isAxiosError(error) ? error.response?.status : undefined;
  return status === 400 || status === 401 || status === 403;
}

// On launch
try {
  const { data } = await apiClient.get<User>('/auth/me');
  await cacheUser(data);
  setUser(data);
} catch (err) {
  if (cached && !isSessionRejected(err)) {
    setUser(cached); // offline or the API restarting mid-deploy: stay signed in
    return;
  }
  throw err; // refused: clear and show sign-in
}
```

Why: signing out wipes the local database, unsynced changes included. Signing out because the train went into a tunnel loses the person's work.

### Sign Out

1. Revoke the refresh token on the backend (best-effort; it may be unreachable).
2. Delete the access token, refresh token and cached user from SecureStore.
3. Clear the local database and caches, so the next account sees nothing of the last one.
4. Cancel scheduled local notifications and unregister the push token.
5. Sign out of Google (and any other SDK that remembers the account).
6. Reset state and show the sign-in screen.

---

## Account Deletion and Data Export

App Store guideline 5.1.1(v): an app that lets people create an account must let them **start deleting it inside the app**. Google Play also requires an in-app path and a web link for deletion.

- Put **Delete account** in the account or settings screen (the More tab), not only on the website. A link is acceptable only if it opens the deletion flow directly, not a help page.
- Confirm with the shared destructive pattern: say what is deleted (books, sessions, lists, purchases history), what is kept and for how long (invoices the law requires), and require typing to confirm, because it cannot be undone ([Notifications and Confirmations](/standards/governance/notifications-and-confirmations)).
- Call the same endpoint the web uses (`DELETE /users/me`). The backend deletes rows then files, revokes every session and, for Sign in with Apple accounts, revokes Apple's tokens.
- After success, run the full [sign-out](#sign-out) clean-up and show a confirmation on the sign-in screen.
- Deleting the account does not cancel an App Store subscription. Say so before confirming and link to the subscription settings (`https://apps.apple.com/account/subscriptions`).
- Deletion needs a connection. Offline, the button explains that it needs one rather than queueing (a queued deletion would run later, unseen).

**Data export:** offer **Export my data** next to deletion when the web app has it (UK GDPR right of access and portability). The phone requests the export from the server and either shares the file through the system share sheet or says it has been emailed; it never builds the export from its local cache, which may be partial.

---

## API Client Standards

### Request and Refresh Pattern

```typescript
export const apiClient = axios.create({
  baseURL: `${API_URL}/api/v1`,
  timeout: 30_000,
  headers: { 'Content-Type': 'application/json', 'X-Client-Source': 'mobile' },
});

// Attach the access token
apiClient.interceptors.request.use(async (config) => {
  const token = await SecureStore.getItemAsync(TOKEN_KEYS.access);
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Refresh once on 401, deduplicating concurrent attempts
let refreshPromise: Promise<RefreshOutcome> | null = null;

apiClient.interceptors.response.use(
  (response) => response,
  async (error: AxiosError) => {
    const original = error.config as InternalAxiosRequestConfig & { _retry?: boolean };
    if (error.response?.status !== 401 || original._retry) return Promise.reject(error);
    original._retry = true;
    refreshPromise ??= refreshTokens().finally(() => { refreshPromise = null; });
    const outcome = await refreshPromise;
    if (outcome.status === 'rejected') authEventEmitter.emit(); // the server refused: sign out
    if (outcome.status !== 'ok') return Promise.reject(error);   // unreachable: keep the session
    return apiClient(original);
  },
);
```

### Rules

- **The phone has no backend of its own.** It calls the same versioned endpoints as the web app. When a contract the phone uses changes, change the phone in the same piece of work and run `/forge:mobile-contracts`.
- **Identify the client** with `X-Client-Source: mobile` so logs and event history show where an action came from.
- **Installed apps lag the server.** Old versions stay installed for months, so endpoints keep accepting what released apps send; additive changes only, and versioning when a break is unavoidable ([API Versioning](/standards/development/api-versioning)).
- **Realtime is polling.** React Native's `fetch` cannot stream an SSE body. Poll a `since` endpoint while the app is in front (the task planner: every 15 s) and refresh when the app returns to the front; stop polling in the background.
- **Time comes from the server.** Derive timers from timestamps corrected by a server clock offset; never keep a ticking counter in state.

---

## Offline-First Data

Phones lose signal in lifts, trains and shops. Offline-first apps open instantly, show the person's data, and accept changes without a connection.

### Architecture

```
Screens ──→ Hooks ──→ Local SQLite (instant)
              └──→ API (background refresh, writes back to SQLite)

Mutations ──→ Local SQLite (optimistic)
              ├── Online  → API now
              └── Offline → sync_queue (replayed in order on reconnect and on foreground)
```

### Rules

1. **Local store**: `expo-sqlite` with `PRAGMA journal_mode = WAL` and `foreign_keys = ON`. Tables mirror the server's shapes for the data the app shows. AsyncStorage is for small preferences only.
2. **Local schema migrations** are versioned with `PRAGMA user_version` and run in order on open. Never rely on "try `ALTER TABLE` and ignore the error".
3. **Read local first.** Hooks return SQLite data immediately (no spinner when there is data), then refresh from the API and write the result back.
4. **Optimistic mutations.** Write to SQLite first, then call the API or enqueue. Creates made offline get a temporary client ID, replaced by the server's ID when the create syncs (and every queued item that refers to it is rewritten).
5. **An ordered replay queue.** Each item stores method, path, body, created time, status and attempt count. Replay strictly in insertion order, one at a time. A transient failure (offline, timeout, 5xx) stops the run and leaves the rest queued, so a later edit never reaches the server before the create it depends on.
6. **Conflict policy: the server wins.** A 404 or 409 on replay means the server has moved on: drop the item and re-pull that record. A 400 or 422 means the item can never succeed: mark it failed, show it ("1 change could not be saved") and let the person retry or discard it. Never drop a change silently, and never leave failed items invisible.
7. **Push before pull.** A full sync sends the queue first, then pulls, so the pull does not overwrite unsent local changes.
8. **Sync triggers**: app start, return to the front (`AppState`), reconnect (`@react-native-community/netinfo`) and pull to refresh. NetInfo is a hint; a failed request is the truth.
9. **Show the state, quietly.** An offline banner says "Offline · using saved data" or "Offline · 2 changes waiting"; items changed offline show a small "Waiting to sync" marker ([Mobile Design: Feedback and Status](/standards/governance/mobile-design#feedback-and-status)).
10. **Sign-out wipes the store**, queue included. That is why only the server may end a session.

### What Is Read-Only Offline

Decide per feature and write it in the app's `CLAUDE.md`. Typical split:

| Works offline | Needs a connection (explain why when tapped) |
|---------------|----------------------------------------------|
| Browsing everything already synced | First sign-in, account deletion, data export |
| Creating, editing, deleting the person's own items (queued) | Purchases and Restore Purchases |
| Search over local data and any bundled index | Search beyond local data (catalogue lookups) |
| Barcode lookup against the local cache or bundled index | Sharing with other people, invitations |

### Send Only What the Backend Accepts

NestJS backends validate with `whitelist` and `forbidNonWhitelisted`, so an unknown field or a `null` where the DTO expects a value rejects the whole request. A queued request that is rejected this way is a lost change.

- **Never send `null`.** Omit the key instead; clear a value with whatever the DTO defines for clearing.
- **Deploy backend DTO changes first**, then release the app that sends the new field. Old queued items must still pass the new DTO.
- Build bodies from an explicit list of fields, never by spreading a local row.

```typescript
// Wrong: a local row has nulls and local-only columns (syncStatus, tempId)
addToSyncQueue('PUT', `/books/${id}`, { ...localBook });

// Right: only DTO fields, only when they have a value
const body = pickDefined({ title, author, pageCount, finishedAt });
addToSyncQueue('PUT', `/books/${id}`, body);

function pickDefined<T extends object>(input: T): Partial<T> {
  return Object.fromEntries(
    Object.entries(input).filter(([, value]) => value !== null && value !== undefined),
  ) as Partial<T>;
}
```

---

## Navigation Patterns

### Bottom Tab + Stack Structure

```
Root (auth gate)
├── Login Screen
└── Main Tabs
    ├── Tab 1 → Stack Navigator
    │   ├── List Screen
    │   ├── Detail Screen
    │   └── Add/Edit Screen
    ├── Tab 2 → Stack Navigator
    │   └── ...
    └── More Tab → Account, Settings, Delete account
```

When navigating from one tab into a detail screen of another tab's stack, pass `initial: false` so the back button returns to that tab's list rather than leaving an orphaned detail screen (the reading tracker: Dashboard to BookDetail).

### Screen Mode Pattern

For screens with multiple input methods (search, manual entry, scan), use segmented controls:

```typescript
const [mode, setMode] = useState('search');

// Skip KeyboardAvoidingView for camera modes
if (mode === 'scan') {
  return (
    <View>
      <SegmentedButtons value={mode} onValueChange={setMode} buttons={MODES} />
      <ScanMode />
    </View>
  );
}

return (
  <KeyboardAvoidingView>
    <View>
      <SegmentedButtons value={mode} onValueChange={setMode} buttons={MODES} />
      {mode === 'search' ? <SearchMode /> : <ManualMode />}
    </View>
  </KeyboardAvoidingView>
);
```

---

## Deep Links and Universal Links

| Kind | Example | Set up |
|------|---------|--------|
| Custom scheme | `readrix://books/42` | `scheme: 'readrix'` in `app.config.ts` |
| Universal link (iOS) / App Link (Android) | `https://read.example.com/books/42` | Associated domains plus a file served by the website |

Rules:

- Every app sets a `scheme` (lowercase, the app's name). Adding or changing it is a native change.
- Shareable content uses **https links** that open the app when installed and the website when not. Custom schemes are for app-internal hand-offs (OAuth redirects, notifications).
- iOS: `ios.associatedDomains: ['applinks:read.example.com']` and `/.well-known/apple-app-site-association` (JSON, no extension, served over HTTPS without redirects, listing `<TeamID>.<bundleId>` and the paths). Android: `android.intentFilters` with `autoVerify: true` and `/.well-known/assetlinks.json` with the signing certificate fingerprint from Play App Signing.
- One linking config maps paths to screens, and the web uses the same paths, so a link works on both.
- A link that needs sign-in opens sign-in, then continues to the target. A link to something the person cannot see shows "not found", never another account's data.
- Treat every parameter as untrusted input: validate IDs before querying.

```typescript
const linking: LinkingOptions<RootParamList> = {
  prefixes: [Linking.createURL('/'), 'https://read.example.com'],
  config: {
    screens: {
      Main: {
        screens: {
          LibraryTab: { screens: { BookDetail: 'books/:id' } },
        },
      },
    },
  },
};

<NavigationContainer linking={linking}>...</NavigationContainer>
```

Test with `npx uri-scheme open readrix://books/42 --ios` and by tapping an https link in Notes (pasting into Safari's address bar does not trigger universal links).

---

## Push Notifications and Background Work

### Notifications

- **Local first.** Reminders the app can compute (a session ending, a daily nudge the person set) are local notifications scheduled with `expo-notifications`; they work offline and need no server (the task planner's lock-screen timer).
- **Ask at the right moment**, after the person turns on something that needs notifications ("Remind me at 9pm"), never at first launch. A refusal leaves the feature visible with a way to open Settings.
- **Quiet defaults.** Only what the person asked for is on. Each type has its own switch in Settings, and marketing is never sent as a notification.
- **Push tokens go to the backend** (`POST /devices` with the Expo push token, platform and app version), replaced when the token changes, deleted on sign-out and account deletion. The server sends through the Expo push service or APNs/FCM and removes tokens that come back as invalid.
- **Content is not secret-safe.** Lock screens show it: no amounts, health data or message bodies unless the person opted in.
- Tapping a notification deep links to the item (see [Deep Links and Universal Links](#deep-links-and-universal-links)).
- Reschedule or cancel local notifications whenever the underlying data changes, and cancel all on sign-out.

```typescript
await Notifications.scheduleNotificationAsync({
  identifier: 'session-end',
  content: { title: 'Focus block finished', body: 'Time for a break.' },
  trigger: { type: Notifications.SchedulableTriggerInputTypes.DATE, date: endsAt },
});
```

### Background Work Limits

- Assume the app gets **no** reliable background time. iOS decides when (and whether) a background fetch runs; Android defers it in Doze.
- Never depend on a background task for correctness. Sync on start and on return to the front; background fetch (`expo-background-task`) is only a bonus.
- Timers continue by timestamp, not by a running loop: on return to the front, recompute from the stored start time.
- Long uploads use the OS upload session (`expo-file-system` background upload), not a JavaScript loop.
- Live Activities and widgets need native targets (a dev build). Put them behind a `src/native/` seam that does nothing until registered, so the rest of the app ships without them.

---

## Barcode and Camera Integration

### Scanner Pattern

When implementing barcode/QR scanning:

1. **Use `expo-camera`** (`expo-barcode-scanner` was removed in SDK 52).
2. **Request permissions gracefully**: show an explanation before requesting, and provide a fallback (manual entry) when refused.
3. **Limit barcode types** to the use case (`['ean13']` for books and most retail products). Fewer types means faster, more accurate detection.
4. **Validate before lookup.** Check the code's format and check digit on the device. An invalid read (a price add-on, a store UPC, a partial read) is ignored silently and scanning continues; it never triggers a lookup or an error.
5. **Prevent double-scanning** with a ref-based lock, not state (state updates arrive a render late, so the camera fires twice).
6. **Look up locally first**: cache, then any bundled index, then the API. Offline, a local hit still works; a miss says "You're offline" rather than "Not found".
7. **Return a reason, not a boolean.** The lookup returns `found | not-found | offline | error`, and the scanner says which.
8. **Feedback on every accepted scan**: a haptic (`Haptics.notificationAsync(Success)`) or vibration plus a visual change; a warning haptic for not found.
9. **Unknown codes fall back to manual entry** with the code pre-filled, plus "Report missing" where the catalogue can learn from it.

### EAN-13 Check Digit

```typescript
/** True for a 13-digit EAN whose last digit matches the mod-10 check. */
export function isValidEan13(value: string): boolean {
  const code = value.replace(/[-\s]/g, '');
  if (!/^\d{13}$/.test(code)) return false;
  let sum = 0;
  for (let i = 0; i < 12; i++) sum += Number(code[i]) * (i % 2 === 0 ? 1 : 3);
  return (10 - (sum % 10)) % 10 === Number(code[12]);
}

// Books: EAN-13 in the Bookland range only
const isBookIsbn13 = (code: string) => /^97[89]/.test(code) && isValidEan13(code);
```

Unit-test the validator with real codes, a wrong check digit and an add-on code (the reading tracker: `__tests__/isbn.test.ts`).

### Rapid-Scan Mode

For adding many items in a row (a shelf of books, a box of miniatures):

- The camera stays open after each scan; results collect in a list under the viewfinder.
- **De-duplication window**: ignore the same code for 3 seconds after it is accepted, so one barcode held in view is one item. A different code is accepted at once.
- Each added row has **Undo** for a few seconds, and the list is editable before it is saved.
- A counter ("12 scanned") and a single Save or Done ends the run.

```typescript
const lastScan = useRef<{ code: string; at: number } | null>(null);
const DEDUP_MS = 3000;

function shouldAccept(code: string, now = Date.now()): boolean {
  const last = lastScan.current;
  if (last && last.code === code && now - last.at < DEDUP_MS) return false;
  lastScan.current = { code, at: now };
  return true;
}
```

### Scanner UX Flow

1. The person opens the scanner and the camera starts at once (if permission is granted).
2. A viewfinder overlay shows the scan area, with a hint ("Point at the ISBN barcode").
3. An invalid code is ignored and scanning continues.
4. A valid code gives a haptic and "Looking up..." straight away.
5. Found: a confirmation with details (single mode), or a new row in the list (rapid mode).
6. Not found or offline: the reason, "Enter manually" with the code filled in, and auto-reset after 3 seconds.
7. The person confirms, the action is taken, and the scanner closes (single mode).

---

## Accessibility and Localisation

Visual rules (contrast, Dynamic Type layouts, motion) are in [Mobile Design](/standards/governance/mobile-design#accessibility-on-mobile); these are the code rules that make them work.

### Accessibility

- Every touchable has `accessibilityRole` and `accessibilityLabel`; icon-only buttons always have a label. `accessibilityHint` only when the result is not obvious.
- State goes in `accessibilityState` (`selected`, `checked`, `disabled`, `expanded`) and progress in `accessibilityValue`, not in the label text.
- Group a row (`accessible` on the container) with one label that reads as a sentence; expose swipe and long-press actions as `accessibilityActions`.
- **Dynamic Type**: never set `allowFontScaling={false}` on body text; cap with `maxFontSizeMultiplier` only on fixed chrome such as tab labels.
- **Hit targets** at least 44 × 44 pt (48 × 48 dp on Android): use `hitSlop` for small icons.
- **Reduce Motion**: read `AccessibilityInfo.isReduceMotionEnabled()` (or Reanimated's `useReducedMotion`) and swap movement for fades.
- Announce results that appear away from focus (`AccessibilityInfo.announceForAccessibility('Book added')`).
- Test every new screen with VoiceOver (and TalkBack for Android releases) and at the largest text size.

### Localisation

- The default locale is **en-GB**: UK spelling in all copy, dates as `30 November 2026` or `30/11/2026`, 24-hour times where the platform setting asks for it, currency `£`.
- Format with `Intl` using the device locale from `expo-localization`, falling back to `en-GB`; never build dates or numbers by string concatenation.
- Store and send timestamps as UTC ISO 8601; format only for display, in the device time zone.
- Keep all user-facing strings in one place per feature so a later translation does not mean hunting through screens ([Internationalisation](/standards/development/internationalization)).
- Plurals through a helper (`1 change`, `2 changes`), never `change(s)`.

```typescript
const locale = Localization.getLocales()[0]?.languageTag ?? 'en-GB';
new Intl.DateTimeFormat(locale, { day: 'numeric', month: 'long', year: 'numeric' }).format(date);
new Intl.NumberFormat(locale, { style: 'currency', currency: 'GBP' }).format(12.5); // £12.50
```

Hermes ships `Intl`; check any formatter used against a release build, not only Metro.

---

## Performance Guidelines

### Lists

1. **Recycling lists for anything that can grow**: `@shopify/flash-list` (or `FlatList` with `getItemLayout` for fixed heights). Never `ScrollView` with `.map()` over data.
2. **Memoise rows** (`React.memo`) and pass stable callbacks (`useCallback`); give every row a stable `keyExtractor` from the item's ID.
3. **Paginate from SQLite** (`LIMIT`/`OFFSET` or keyset) rather than loading a whole table into state.

### Images

4. **`expo-image`** for every remote image: disk cache, `recyclingKey` in lists, `placeholder` (blurhash or tint) and a short `transition`. Request a size close to the slot (a thumbnail URL for list rows, not the full cover).

### Startup

5. **Show cached content first.** Keep the splash screen up only until auth state and the first local read are ready (`SplashScreen.preventAutoHideAsync`, then hide), never until the network answers.
6. Defer non-essential work (analytics, purchases SDK, a full sync) until after the first screen renders.
7. Load large bundled assets (an offline index) lazily and copy them once, not on every start.
8. **Lazy load screens**: React Navigation lazy-loads tabs by default; do not disable this.

### Memory and the Camera

9. Mount `CameraView` only while its screen is focused (`useIsFocused`) and unmount it when leaving; a camera left running in a background tab drains battery and memory.
10. Pause scanning (`onBarcodeScanned={undefined}`) while a lookup runs rather than processing frames you will discard.
11. Use refs for values that do not need a re-render (scan locks, timers, last scan).

### Measuring

Measure on a **release build on a mid-range phone**, not in development (dev mode is several times slower). Budgets are in [Performance Budgets](/standards/quality/performance-budgets).

---

## Crash Reporting, Logging and Analytics

### Crash Reporting

- Release builds report crashes and unhandled JS errors to one service (Sentry's `@sentry/react-native` is the default choice), tagged with app version, build number, OTA update ID and channel, so a crash can be tied to the exact bundle.
- Upload source maps for every build **and every OTA update**; a stack trace without them is useless.
- Track **release health** (crash-free sessions and users per version). An OTA that drops crash-free sessions is rolled back (see [Rollback](#rollback)).
- A top-level error boundary shows a friendly screen with "Try again", and reports the error.

### What to Log

- Log events and failures with context: screen, action, status code, duration, app version.
- **No personal data**: no tokens, passwords, emails, names, free text the person typed, barcodes tied to a person, or full URLs with query strings. Use IDs.
- `console.log` is stripped or silenced in release builds; never log in a hot path (scroll, frame callbacks).
- Server-side logs carry `X-Client-Source: mobile` and the app version, so phone problems can be found from the backend ([Observability Standards](/standards/reliability/observability-standards)).

### Analytics and Consent (UK GDPR and PECR)

- Analytics that store or read identifiers on the device need consent under PECR. **Analytics are off until the person opts in**, with the choice in Settings and changeable at any time.
- Crash reporting with no personal data can run by default as part of providing the service; say so in the privacy policy.
- Record what is collected in the App Store privacy label and the Play Data safety form, and keep both true when SDKs change.
- Use the same analytics project and event names as the web app (PostHog: [PostHog Configuration](/standards/reliability/posthog-configuration)), with `platform: 'ios' | 'android'` on every event.
- No advertising identifiers (IDFA/GAID) and no ad SDKs; that keeps App Tracking Transparency out of scope (see below).

---

## Privacy and App Store Compliance

### iOS Privacy Manifest

Apple rejects new uploads whose app or SDKs use **required-reason APIs** without a declared reason. React Native and Expo use several (UserDefaults, file timestamps, system boot time, disk space).

- Declare them in `app.config.ts` under `ios.privacyManifests` (Expo writes `PrivacyInfo.xcprivacy` at prebuild).
- After adding a native dependency, run `npx expo prebuild --clean` and check the generated manifest and the dependency's own manifest.

```typescript
ios: {
  privacyManifests: {
    NSPrivacyAccessedAPITypes: [
      { NSPrivacyAccessedAPIType: 'NSPrivacyAccessedAPICategoryUserDefaults', NSPrivacyAccessedAPITypeReasons: ['CA92.1'] },
      { NSPrivacyAccessedAPIType: 'NSPrivacyAccessedAPICategoryFileTimestamp', NSPrivacyAccessedAPITypeReasons: ['C617.1'] },
      { NSPrivacyAccessedAPIType: 'NSPrivacyAccessedAPICategorySystemBootTime', NSPrivacyAccessedAPITypeReasons: ['35F9.1'] },
      { NSPrivacyAccessedAPIType: 'NSPrivacyAccessedAPICategoryDiskSpace', NSPrivacyAccessedAPITypeReasons: ['E174.1'] },
    ],
  },
},
```

### App Tracking Transparency

Only needed when the app **tracks** (links its data with other companies' data for advertising, or shares it with data brokers). Our apps do not, so they do not show the ATT prompt and do not include `expo-tracking-transparency`. Adding an SDK that tracks requires ATT (guideline 5.1.2) and a decision recorded in the app's docs.

### Encryption Export Compliance

Apps that use only HTTPS and the OS's encryption declare it once, which removes the compliance question from every upload:

```typescript
ios: { infoPlist: { ITSAppUsesNonExemptEncryption: false } }
```

### Store Requirements That Apply to Every App

| Requirement | Guideline | Section |
|-------------|-----------|---------|
| Sign in with Apple wherever Google sign-in is offered | 4.8 | [Sign in with Apple](#sign-in-with-apple) |
| In-app account deletion | 5.1.1(v) | [Account Deletion and Data Export](#account-deletion-and-data-export) |
| Usage strings for every permission | 5.1.1 | [Permission Configuration](#permission-configuration) |
| Native IAP for digital goods | 3.1.1 | [In-App Purchases (IAP)](#in-app-purchases-iap) |
| A working demo account for App Review, with data and every gated feature reachable | 2.1 | [Mobile Release Checklist](#mobile-release-checklist) |
| Reachable privacy policy and support URLs | 5.1.1 | [Mobile Release Checklist](#mobile-release-checklist) |

`/forge:mobile-store-audit <app>` checks these read-only and rates each finding.

---

## Versions, Builds and OTA Updates

### Version and Build Numbers

- The marketing `version` lives in `app.config.ts` (and `package.json`), changed through a PR.
- Every store upload needs a **build number** higher than the last. Set `cli.appVersionSource: "remote"` and `"autoIncrement": true` on the `production` profile, so EAS stores and raises the iOS build number and Android `versionCode` itself (`eas build:version:get -p ios` shows it).
- With `appVersionSource: "local"` and no `ios.buildNumber`, `android.versionCode` or `autoIncrement` (the scaffolded default in the reference monorepo), every build is build 1 and App Store Connect refuses the second upload of a version. `/forge:mobile-release` proposes the switch as a one-time change.
- Bump `version` only with a native build (see `runtimeVersion` below). Tag the built commit `<app>-v<version>` (for example `readrix-mobile-v1.0.0`).

### runtimeVersion

Use `runtimeVersion: { policy: 'appVersion' }` everywhere. An OTA update reaches only binaries whose `version` equals the `version` in `app.config.ts` when the update is published.

- JS-only fix: keep `version` unchanged and publish an OTA.
- Native change: bump `version`, build, and ship through the store. An OTA published after the bump reaches nobody until that build is installed.
- The first OTA reaches only builds that already contained `expo-updates` with `updates.url` set.

### OTA or Rebuild

| Changed | Ship as |
|---------|---------|
| `.ts`/`.tsx` code, JS-imported images, copy | OTA (`eas update`) |
| `app.config.ts` (name, icon, splash, scheme, permissions, plugins, `infoPlist`, associated domains) | New build and store review |
| `eas.json` | New build |
| A native dependency added, removed or upgraded; Expo SDK upgrade | New build and store review |
| `version` | New build and store review |

```bash
git diff --name-only <last-release-tag>...HEAD -- apps/<app>-mobile
# Only src/ and assets used from JS? OTA. Anything else? Rebuild.
```

An OTA must not change behaviour Apple reviewed into something it would not approve (guideline 3.3.1(b) and 4.7): bug fixes and improvements, not a new app.

### Channels

| Build profile | Channel | Who has it |
|---------------|---------|------------|
| `development` | none | The developer (dev client, Metro) |
| `preview` | `preview` | Testers on ad hoc builds |
| `production` | `production` | TestFlight and the App Store |

Publish to `preview` first, check it on a tester's phone, then publish the same commit to `production`. A local Release build from `expo run:ios` has no channel and ignores OTA updates.

### Telling Preview Testers About a New Build

An OTA only reaches phones on the same `runtimeVersion`, and an ad hoc build cannot replace itself, so testers on an older native build never hear about a new one. Every phone app in the reference monorepo shows an "(app name) 0.3.0 is ready to install" card on its first screen when a newer preview build exists:

- After each `preview` build, run `node scripts/publish-preview-version.mjs <build page URL>` in the app. It writes `{ version, installUrl }` to `https://updates.example.com/<slug>/preview.json` (1Password must be unlocked for the upload; `--dry-run` prints the file instead).
- The app checks that file on open and when it returns to the foreground, at most every 6 hours, only on the `preview` channel. App Store and development builds never ask, and a failed check shows nothing.
- Install opens the build page; Later hides the card until the next launch. The card reaches only builds that already have it, so the first build with it is installed by hand.

### The OTA Environment Trap

`eas update` bundles **on your machine** and evaluates `app.config.ts` with your local environment (Expo loads `.env` and `.env.local`). The `env` blocks in `eas.json` apply to `eas build` only. A production OTA published from a dev checkout can ship the dev API address to every phone.

```bash
cd apps/<app>-mobile
API_URL=https://readapi.example.com npx expo config --type public | grep -A3 '"extra"'   # check apiUrl first
API_URL=https://readapi.example.com eas update --channel production --message "Fix scan error copy"
```

`/forge:mobile-update <app> <channel>` pins the URL, checks `runtimeVersion` reach and prints the rollback command.

### Rollback

- Re-point the channel at the previous update group: `eas update:republish --group <previous-group-id>`.
- Find the group with `eas update:list --branch <channel>`.
- Phones pick up the change on their next launch (or the one after, depending on the update check); say this when telling testers.
- A native build cannot be rolled back on installed phones: ship a fix forward, and use phased release in App Store Connect for risky versions.

---

## EAS Build Gotchas

Each of these has cost a failed build. Run `/forge:mobile-check <app> --eas <profile>` before spending a build; it builds the upload archive locally (`eas build:inspect -s archive`) and reproduces the pod install.

| Symptom | Cause | Fix |
|---------|-------|-----|
| "Install dependencies" runs `npm ci` and fails | EAS chooses the installer by lockfile at the workspace root (bun, yarn, npm, then pnpm); a stray `package-lock.json` wins | Delete it; the root `.gitignore` keeps it out |
| "Host key verification failed" on a `git fetch` | pnpm installs every workspace project, including private git dependencies pinned as `git+ssh`; the builder has no GitHub key | `eas-build-pre-install` runs `scripts/eas-pre-install.sh`, which rewrites GitHub URLs to HTTPS with the EAS secret `GITHUB_PACKAGES_TOKEN` (account scope, all three environments, read-only Contents). Every profile names its `environment` so the secret loads |
| 403 "Write access to repository not granted" | The token cannot see the repository at all | Fix the token's repository access or Contents permission; it is not a write problem |
| "Install pods": "Swift pods cannot yet be integrated as static libraries" (`AppCheckCore`) | GoogleSignIn 9 pulls in pods without modules | List `scripts/expo/with-google-sign-in-pods.js` in `app.config.ts` plugins |
| "Install dependencies" fails in about 20 s with "Unknown error" | Corepack's bundled signing keys have expired | `"COREPACK_INTEGRITY_KEYS": "0"` in every profile's `env` |
| Archive upload warning (768 MB and up) | EAS uploads everything `.gitignore` does not exclude, submodules and `.git` included | Accept it, or add `.easignore`, which **replaces** `.gitignore` and must re-list `node_modules/`, `dist/`, `.next/` |
| Build quota exhausted | Free plan: 15 iOS and 15 Android builds a month | Check with `eas account:usage`; errored builds do not count. Batch native changes into one build |
| First build of a profile stops at an Apple prompt | Credentials need an interactive Apple sign-in | Run the first build of each profile, and any iOS `preview` rebuild after registering phones, in your own terminal |
| Ad hoc build fails to sign: the provisioning profile lacks the push notification capability (`aps-environment`) | `expo-notifications` adds the push entitlement even when the app only schedules local notifications | Until the app uses remote push, add a config plugin that deletes `aps-environment` from the entitlements, listed **before** `'expo-notifications'` in `plugins` (mods run last plugin first) |
| Testers cannot install the ad hoc build | Their iPhone was registered after the build | `eas device:create` (or `/forge:mobile-testers add`), then rebuild `preview`; the provisioning profile only includes phones registered before the build |

---

## Code Signing and Distribution

### iOS Code Signing

| Account Type | Cost | Capabilities |
|--------------|------|-------------|
| Free Personal Team | $0 | Run on own device only (7-day cert) |
| Apple Developer Program | $99/year | TestFlight, App Store, ad hoc (100 devices per device type a year), year-long development builds |

#### Personal Team Setup (development only)

1. Xcode, Settings, Accounts: add your Apple ID.
2. Select the Personal Team in project signing.
3. Change the bundle identifier to a unique value.
4. Connect the device by USB.
5. Trust the developer certificate on the device: Settings, General, VPN & Device Management.

With the paid account, `/forge:mobile-device <app>` installs a standalone Release build on your own iPhone that lasts a year (needs an Apple Development certificate and Developer Mode on the phone).

### Distribution Methods

| Method | Platform | Cost | Audience | Limit |
|--------|----------|------|----------|-------|
| TestFlight | iOS | $99/yr | Email or public link | 10,000 testers |
| Ad hoc (EAS internal, `preview`) | iOS | $99/yr | Registered UDIDs | 100 devices a year |
| APK direct share | Android | Free | Anyone | Unlimited |
| Google Play Internal Testing | Android | $25 one-time | Email list | 100 testers |
| App Store | iOS | $99/yr | Public | Unlimited |
| Google Play Store | Android | $25 one-time | Public | Unlimited |

### EAS Build Commands

```bash
# Development build (dev client, internal distribution)
eas build --platform ios --profile development

# Preview build (production-like, ad hoc, channel preview)
eas build --platform ios --profile preview

# Production build (TestFlight/App Store)
eas build --platform ios --profile production

# Submit to TestFlight
eas submit --platform ios

# Android APK (free, no account needed)
eas build --platform android --profile preview
```

In the reference monorepo, use the commands that wrap these with their checks: `/forge:mobile-build` for builds, `/forge:mobile-testers` for ad hoc testers and `/forge:mobile-release` for store releases.

### TestFlight Workflow

1. Enrol in the Apple Developer Program ($99/year).
2. Check `eas.json` holds the production API URL and `app.config.ts` the new build number.
3. Build: `eas build --platform ios --profile production`.
4. Submit: `eas submit --platform ios`.
5. In App Store Connect, TestFlight: add testers by email or create a public link.
6. Testers install through the TestFlight app.

---

## Monorepo Integration

### pnpm Compatibility

Four issues when using Expo in a pnpm monorepo with `node-linker=isolated`:

1. **Custom entry point**: `expo/AppEntry` uses a hardcoded `../../App` relative path that breaks with pnpm's `.pnpm` store structure.
2. **Metro symlink support**: add `config.resolver.unstable_enableSymlinks = true` in `metro.config.js`.
3. **Lockfile staleness**: when recreating apps with the same package name, run `pnpm --filter @scope/app update <pkg>@<version>` to force re-resolution.
4. **EAS installs the whole workspace**: private dependencies of other apps must be reachable from the builder (see [EAS Build Gotchas](#eas-build-gotchas)).

### Shared Code Boundaries

Mobile apps typically **cannot** import web-only shared packages (Next.js, Prisma, MUI) directly. Use shared packages only for:

- TypeScript type definitions
- Pure utility functions (no Node.js or browser APIs)
- Validation schemas (Zod, if tree-shakeable)
- API client patterns (if abstracted from platform-specific storage)
- Design tokens (`nativeColors()` from `@your-org/design`)

For web-only packages, create mobile-specific implementations that follow the same interfaces.

---

## In-App Purchases (IAP)

### Apple App Store Requirements

**Guideline 3.1.1**: if your app gates features behind a subscription, you MUST use native in-app purchases on iOS. Linking to external purchase pages (for example Stripe checkout on your website) results in rejection.

| Allowed | Not Allowed |
|---------|-------------|
| Native IAP via StoreKit / RevenueCat | `Linking.openURL()` to an external payment page |
| "Reader" apps showing no purchase option | Buttons directing users to buy on your website |
| Mentioning premium exists without a link | Telling users about cheaper web pricing |

### Recommended Stack

Use [RevenueCat](https://www.revenuecat.com) (`react-native-purchases`) for IAP. It handles Apple/Google receipt validation, subscription management, and provides webhooks to your backend.

```bash
npx expo install react-native-purchases expo-dev-client
```

**Important**: IAP does NOT work in Expo Go or the iOS Simulator. You must use dev builds (`expo-dev-client`) or release builds on a physical device.

### Dual Subscription Architecture

If your app also offers web-based subscriptions (for example Stripe), both paths should update the same user field:

```
Mobile IAP (RevenueCat) ──→ POST /webhooks/revenuecat ──→ User.subscriptionTier = 'pro'
Web (Stripe)            ──→ POST /webhooks/stripe      ──→ User.subscriptionTier = 'pro'
```

- Either active subscription = premium access.
- IAP expiry should NOT downgrade if a Stripe sub is still active (and vice versa).
- Track subscription source to handle cancellation webhooks correctly.

### RevenueCat Integration Pattern

```typescript
// 1. Create a RevenueCat context
// - Initialise the SDK with the platform-specific API key
// - Identify the user by app user ID (sync with your auth system)
// - Track entitlement state via the CustomerInfo listener
// - Expose purchasePackage() and restorePurchases()

// 2. Gate features through one component that checks BOTH sources (the reading tracker: PlusGate)
const { isPremium } = useAuth();               // Server-side (Stripe)
const { hasIapEntitlement } = useRevenueCat(); // Client-side (IAP)
const hasPremium = isPremium || hasIapEntitlement;

// 3. Backend webhook endpoint
// - Receive RevenueCat events (INITIAL_PURCHASE, RENEWAL, CANCELLATION, etc.)
// - Update User.subscriptionTier accordingly
// - Verify the webhook auth header
```

### Testing IAP

- **Sandbox accounts**: create test Apple IDs in App Store Connect (Users and Access, Sandbox).
- **Accelerated renewals**: sandbox annual subscriptions renew every hour, monthly every 5 minutes.
- **RevenueCat dashboard**: shows all sandbox transactions in real time.
- **Physical device required**: sign in with the sandbox account on the phone (the person testing signs in, never an agent).
- **Restore Purchases** on a fresh install brings the entitlement back.

---

## Testing

### Layers

| Layer | What | Tools | Where |
|-------|------|-------|-------|
| Unit | Pure logic in `src/lib/` and `src/utils/`: validators, clocks, sync decisions, `isSessionRejected`, body builders | Jest (`jest-expo` preset) | `__tests__/lib/`, `__tests__/*.test.ts` |
| Component | A screen or component renders each state (loading, empty, error, offline, data) and responds to presses | `@testing-library/react-native` | `__tests__/screens/`, `__tests__/components/` |
| Contract | Every endpoint the phone calls still exists with the shape it expects | `/forge:mobile-contracts` | n/a |
| Device | The release build on real phones, against the real backend | A written device test plan | `/forge:mobile-release-test` |

Rules:

- **Decisions are pure functions with unit tests.** If a screen decides something (is the session locked, is this ISBN valid, should this item replay), move the decision to `src/lib/` and test it there.
- Mock the API client and SQLite at the module boundary; never call the real network in Jest.
- Run one package at a time: `pnpm --filter @your-org/<app>-mobile test -- --runInBand`, plus `type-check`.
- Bundling check without a device: `CI=1 npx expo export --platform ios --output-dir <scratch dir>`.

### Test Patterns

```typescript
// Always wrap in providers
function renderWithProviders(ui: React.ReactElement) {
  return render(
    <SafeAreaProvider>
      <PaperProvider>
        <NavigationContainer>
          {ui}
        </NavigationContainer>
      </PaperProvider>
    </SafeAreaProvider>
  );
}
```

### Device Test Plan

Before any store release, and before a preview build goes to testers, run a written plan on the release build. Each item has steps, an expected result and a severity:

- **Install and launch**: fresh install, cold launch, relaunch after force quit, return after ten minutes in the background, launch with no network.
- **Accounts**: create, sign out, email sign-in (wrong password message), Google, Sign in with Apple, delete the account in the app and confirm sign-in then fails.
- **Demo account** for App Review signs in and reaches every gated feature.
- **Payments**: paywall wording and links, purchase, Restore Purchases on a fresh install.
- **Core features**: one item per screen and primary action.
- **Offline**: airplane mode, browse, change something, reconnect, see it sync.
- **Permissions**: prompt only on use, deny and recover from Settings.
- **Devices and accessibility**: smallest and largest iPhone, iPad if `supportsTablet`, dark mode, largest text, VoiceOver.
- **Links**: privacy and support URLs, the `scheme` and universal links.
- **Updates**: the app stays on the newest bundle across two launches.

### The Release Path (reference monorepo)

| Step | Command |
|------|---------|
| Checks (type-check, tests, Expo dependency check, placeholders, bundling, EAS preflight) | `/forge:mobile-check <app> --eas <profile>` |
| What is on phones, what changed, OTA or build next | `/forge:mobile-status <app>` |
| Store readiness audit | `/forge:mobile-store-audit <app>` |
| Device test plan on the release build, with backend log checks | `/forge:mobile-release-test <app>` |
| Build and submit | `/forge:mobile-build <app> <profile> <platform>` |
| Full store release (version, release test, build, TestFlight, submission, tag) | `/forge:mobile-release <app>` |
| JS-only fix | `/forge:mobile-update <app> <channel>` |

---

## Security Checklist

- [ ] Tokens and the cached user stored in `expo-secure-store` (not AsyncStorage)
- [ ] Google and Apple sign-in send ID tokens that the backend verifies; no profile fields trusted
- [ ] Sign-out wipes tokens, local database, notifications and push token
- [ ] API URLs use HTTPS in all non-local environments
- [ ] No secrets in `app.config.ts`, `eas.json`, or committed `.env` files (public client IDs and RevenueCat public keys are not secrets)
- [ ] Deep link parameters validated before use
- [ ] No personal data or tokens in logs or crash reports
- [ ] Camera/location permissions have clear user-facing descriptions
- [ ] Certificate pinning considered for production API calls
- [ ] Biometric authentication for sensitive operations (if applicable), never the only way in
- [ ] Android release builds minified (`expo-build-properties`: `android.enableProguardInReleaseBuilds`)

---

## Mobile Release Checklist

Run before every store submission (`/forge:mobile-release` walks it). Each line links the section with the rule.

### Configuration

- [ ] No placeholders or `localhost` in any profile; production `API_URL` correct ([Environment Configuration](#environment-configuration))
- [ ] `version` bumped for a native change, build number raised for every upload ([Version and Build Numbers](#version-and-build-numbers))
- [ ] `runtimeVersion` policy `appVersion`; `updates.url` and EAS project ID set ([runtimeVersion](#runtimeversion))
- [ ] Production profile has a `channel`, an `environment` and no `developmentClient` ([Channels](#channels))
- [ ] EAS preflight passes ([EAS Build Gotchas](#eas-build-gotchas))

### Accounts and Privacy

- [ ] Sign in with Apple offered next to Google on iOS ([Sign in with Apple](#sign-in-with-apple))
- [ ] Delete account in the app, plus export where the web has it ([Account Deletion and Data Export](#account-deletion-and-data-export))
- [ ] Only the server ends a session ([Only the Server Ends a Session](#only-the-server-ends-a-session))
- [ ] Every permission has a usage string in the user's words ([Permission Configuration](#permission-configuration))
- [ ] Privacy manifest, `ITSAppUsesNonExemptEncryption`, no tracking ([Privacy and App Store Compliance](#privacy-and-app-store-compliance))
- [ ] Analytics off until consent; privacy label and Data safety form match the SDKs ([Analytics and Consent](#analytics-and-consent-uk-gdpr-and-pecr))
- [ ] Privacy policy and support URLs load

### Behaviour

- [ ] Works offline as documented; queue replays in order; no `null` in bodies ([Offline-First Data](#offline-first-data))
- [ ] Notifications asked for in context, with per-type switches ([Push Notifications and Background Work](#push-notifications-and-background-work))
- [ ] Deep links and universal links open the right screen ([Deep Links and Universal Links](#deep-links-and-universal-links))
- [ ] Scanner validates, gives feedback and falls back to manual entry ([Barcode and Camera Integration](#barcode-and-camera-integration))
- [ ] Native IAP, Restore Purchases reachable ([In-App Purchases (IAP)](#in-app-purchases-iap))
- [ ] VoiceOver labels, Dynamic Type, 44 pt targets, Reduce Motion, en-GB formatting ([Accessibility and Localisation](#accessibility-and-localisation))
- [ ] Release build smooth on a mid-range phone; camera unmounted off screen ([Performance Guidelines](#performance-guidelines))
- [ ] Crash reporting live with source maps for this build ([Crash Reporting, Logging and Analytics](#crash-reporting-logging-and-analytics))

### Testing and Store Listing

- [ ] Unit and component tests pass; contracts checked ([Testing](#testing))
- [ ] Device test plan passed on the release build ([Device Test Plan](#device-test-plan))
- [ ] App Review demo account with data, gated features reachable, review notes written
- [ ] 1024 × 1024 icon, screenshots for each required size (iPad when `supportsTablet` is true)
- [ ] Bundle identifier matches App Store Connect
- [ ] Google Play: content rating, target audience, Data safety, deletion web link, Play App Signing ([Code Signing and Distribution](#code-signing-and-distribution))
- [ ] The built commit tagged `<app>-v<version>` after approval
