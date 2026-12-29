# Grape Focus

Grape Focus is a minimalist habit-tracking and focus application built with Flutter, Supabase, and the Gemini API. It combines daily streak tracking with structured crisis-intervention flows designed to prevent burnout and preserve long-term consistency.

> **Repository Visibility Notice:** The production source repository is currently kept private ahead of store release. Full source code access and a live architecture walkthrough are available upon request during technical interviews and portfolio reviews.

## Preview

| Home (Dark) | Home (Light) | SOS Crisis Mode |
| :---: | :---: | :---: |
| ![Home screen in dark theme](screenshots/home-dark.png) | ![Home screen in light theme](screenshots/home-light.png) | ![Two-stage SOS crisis intervention flow](screenshots/sos-mode.png) |

## Core Features

- **Two-Stage SOS Crisis Mode**
  - **2-Second Hold Confirmation:** Crisis options require a deliberate two-second press with tactile confirmation (`HapticFeedback`) to prevent accidental triggers.
  - **Cooldown Mode:** For acute impulses, launches a 60-second countdown rendered with `FontFeature.tabularFigures()` alongside a guided 4-4-4 breathing cycle and haptic cues.
  - **Rest Mode:** For genuine burnout, temporarily pauses medium and hard habits for the day while keeping active streaks intact, leaving a single easy habit active (or enabling an Emergency Rest Day when none remain) with a persistent `RestModeBanner`.
- **Modular Theme System & Dynamic Brand Assets**
  - Supports `Minimal`, `Zen`, and `Vibrant` visual styles across Light, Dark, and System modes, persisted locally via `SharedPreferences`.
  - Switches themed in-app emblems dynamically via `DynamicLogo`, paired with Android adaptive/monochrome launcher icons and light/dark native splash screens (including Android 12+ SplashScreen API support).
- **Server-Side Daily Insights (Gemini API)**
  - Generates personalized multi-day motivation and interest-based micro-facts using the user's preferred tone, active habits, and recent mood check-ins.
  - All Gemini API calls execute strictly behind a Supabase Edge Function; client apps never hold or invoke model credentials directly.
- **Permission-Aware Local Notifications**
  - Requests Android 13+ (`POST_NOTIFICATIONS`) runtime permission on initial authenticated launch and enforces a daily notification cap (maximum 2 scheduled reminders per day) with boot-resilient rescheduling.

## Architecture & Tech Stack

- **Mobile Client:** Flutter & Dart (Material 3) organized into a modular feature structure:
  - `screens/` — Authentication gate, login/registration, home dashboard, archive, statistics, and reminder settings.
  - `widgets/` — Reusable sheets, crisis modals, banners, drawers, and dynamic branding components.
  - `services/` — Streak evaluation, crisis planning, Edge Function client, local notification scheduling, and locale-aware date formatting.
  - `theme/` — Reactive `ThemeController` and style configuration tokens.
- **Backend & Data:** Supabase (PostgreSQL with Row Level Security, Auth, and Deno-based Edge Functions).
- **AI Layer:** Gemini API consumed exclusively within Supabase Edge Functions.
- **Key Packages:** `supabase_flutter`, `intl`, `flutter_localizations`, `flutter_local_notifications`, `timezone`, `shared_preferences`.
- **Verification:** Static analysis enforced via `dart analyze` (0 issues) and automated unit tests via `flutter test` covering streak logic, crisis rest-mode planning, dynamic asset resolution, locale formatting, and timezone-accurate notification scheduling.

## Selected Engineering Highlights

- **Resolving Async Widget Lifecycle Crashes (`_dependents.isEmpty`):** Updating user metadata via `supabase.auth.updateUser` emits `userUpdated` and `tokenRefreshed` auth events. Refactoring the root auth gate into a stateful listener that transitions only on `signedIn`, `signedOut`, and `initialSession` state changes—combined with `StatefulWidget`-owned modal `TextEditingController` disposal and safe `mounted` / `Navigator.pop` ordering—eliminated tree teardown assertions during active modal animations.
- **Android 13+ Notification Reliability & Timezone Synchronization:** Configured core library desugaring (`desugar_jdk_libs`), R8 resource keep rules, and boot receivers for scheduled notifications. Implemented deterministic `tz.local` resolution from the device's `DateTime.now().timeZoneOffset` and `timeZoneName` so reminders fire at exact local wall-clock time without UTC drift, backed by `SharedPreferences` persistence.
- **Locale-Aware Date Formatting:** Integrated `flutter_localizations` and `intl` (`DateFormat.yMd`) driven by `Localizations.localeOf(context)` so birth date pickers and formatted displays automatically adapt to regional conventions (e.g., `DD.MM.YYYY` for `tr_TR`, `M/D/YYYY` for `en_US`).
- **Strict Secret Isolation:** Client builds contain only the public Supabase project endpoint and publishable client key. Privileged keys (`SUPABASE_SERVICE_ROLE_KEY`, `GEMINI_API_KEY`) live strictly in Edge Function environment secrets, while `.env`, Android keystores, and release artifacts are excluded from version control.

## Roadmap

- **v1.0 (Current Release Candidate):** Modular client architecture, two-stage SOS Crisis Mode, themed brand/splash assets, locale-aware formatting, Android 13+ timezone-accurate notifications, and signed release pipeline readiness.
- **v1.1 (Planned):** Goal-oriented focus countdown timer, non-blocking contextual onboarding tips, and native home screen widgets.

---

All Rights Reserved — Shared for portfolio and technical review purposes only.
