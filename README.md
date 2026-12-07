# Health Guide Apps

A family of bilingual (English ⇄ Bengali) health-guide apps — built to replace health myths with simple, science-based guidance in the user's own language. The project began as two offline apps, one for men and one for women, and grew into a single online app that merges both.

| App | Version | Folder |
| --- | --- | --- |
| Men's Health Guide (offline) | APK v1.1 | [`mens-health-guide/`](mens-health-guide/) |
| Women's Health Guide (offline) | APK v1.0 | [`womens-health-guide/`](womens-health-guide/) |
| Health Guide — Public (online, Firebase edition) | v1.0 | [`health-guide-public/`](health-guide-public/) |

## The three apps

### Men's Health Guide & Women's Health Guide (offline editions)

Two standalone Android apps with the same structure, each with its own content library:

- **Profiles & family dashboards** — name + age profiles (no password), a separate dashboard for every family member
- **Body explorer** — tappable body map with a problem library (cause / what works / what doesn't / red flags for seeing a doctor)
- **Menstrual cycle tracker** (Women's app) — period logging with next-period prediction calculated on-device
- **Fully offline, privacy by design** — all data stays on the phone; nothing is uploaded anywhere

### Health Guide — Public (online edition)

The two offline apps **merged into one app**. At sign-up the user picks their gender, and the whole app — problem library, exercises, trackers — adapts to men's or women's content automatically.

- **Online accounts** — sign up / log in with a name and a 4-digit PIN (stored only as a hash)
- **Family invite system** — create a family, share a 6-character invite code, and family members join from their own phones; everyone's daily activity syncs into a shared family dashboard and weekly leaderboard
- **Backend** — Firebase **Cloud Firestore** (project `health-guide-97eb5`) stores profiles, families, activity and logs

## Shared features

- **Gender-adaptive content** — men's or women's problem library, body explorer, exercises and age guidance, served per profile
- **Exercise Hub** — 6 categories (General, Cardio, Zumba, Gym, Meditation, Yoga) with guided sessions, timers, breathing phases and pose holds
- **Real sensor-based rep counting** — the phone's accelerometer counts exercise reps; if no motion data arrives, the app honestly switches to manual mode instead of faking numbers. Step counts are labelled as estimates
- **Game Zone** — daily missions, points, streaks, a True-or-Myth quiz and a family weekly leaderboard
- **Health trackers** — weight (with chart), sleep, water, exercise and notes
- **Bilingual** — full English ⇄ Bengali switching, English by default
- **Honest by design** — no fake AI diagnosis, clear "not a diagnosis — see a doctor" disclaimers, and stated limitations

## Privacy model (online edition)

- **Private by default** — detailed health logs (weight, sleep, water, notes) are visible only to their owner
- **Summary-only family sharing** — family members see only missions done, points and streak; a per-member toggle can hide even that
- **Period data is never shared** — there is no sharing option for it at all
- **Invite code is the only way in** — no public listing of families or profiles
- **Full deletion** — any member can permanently delete their profile and all their data from Settings

## Tech

- Every app is a **single self-contained HTML/CSS/JS file** (`index.html`)
- The offline editions are packaged into real Android APKs with a WebView wrapper; on-device storage via `localStorage`; motion sensing via the `DeviceMotion` API (minimum Android 7.0 / API 24, target API 34)
- The online edition uses the Firebase Web SDK with **Cloud Firestore** as its only backend
- No tracking, no ads

## APK downloads

The Android APK files are **binary** and are distributed separately — they are not stored in this repository. This repo holds the complete source (`index.html`) of all three apps.

## Author

**Debojit Das** — B.Tech CSE (2nd year), Ideal Institute of Engineering
