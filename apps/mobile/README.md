# Don't Text Your Ex — Expo app

Shared **web / iOS / Android** shell (Expo SDK 58 + Expo Router).

## Run

```bash
cp .env.example .env   # add restricted Firebase web config
npm install
npx expo start
```

Then press `w` for web, or scan with Expo Go for device.

## Layout

| Path | Purpose |
|---|---|
| `app/(tabs)/` | Today, Plan, SOS, Vault, Checklist — saved on device |
| `app/(auth)/` | Continue on device, email sign-in/up, guest upgrade |
| `app/comments.tsx` | Live feedback feed (writes `uid`) |
| `src/lib/analyzeDraft.ts` | On-device SOS verdict (draft is not stored unless saved to the vault) |
| `src/lib/progress.tsx` | Streak, mood, vault, checklist via AsyncStorage |
| `src/lib/auth.ts` | Email/password, anonymous, link/upgrade, reset |
| `src/lib/firebase.ts` | Public Firebase config (no privileged keys) |
| `src/lib/crisis.ts` | 988 / Crisis Text Line copy |

Day 1 is today until you personalize the plan. Progress survives refresh on this device and is not uploaded with the account yet. SOS stays unlimited and on-device — there is no paywall in this app.

```bash
npm test
npx tsc --noEmit
```

Legacy GitHub Pages demo remains at the repo root (`index.html`).

Firestore rules: `../../firebase/firestore.rules` — deploy from Console/CLI after Pages serves the Phase 2 HTML (see root README).
