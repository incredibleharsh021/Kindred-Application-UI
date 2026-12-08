# Kindred — Design Evolution, Flow Diagrams & Complete Documentation

> **Kindred** is a low-pressure, anonymous-first, interest-driven campus social web app built for college students (IIIT Hyderabad, IIT Bombay, IIT Delhi, BITS Pilani, NIT Trichy, VIT Vellore).
> **Figma Make Source**: [High-Fidelity-UI-Design-Kindered](https://www.figma.com/make/fMX0v0UqDK7Lh75EWcdm2h/High-Fidelity-UI-Design-Kindered?t=ph1Hfp65eOZqLwOV-1)
> This document records **everything from the earliest grayscale wireframes through the final interactive 27-screen application**, including **reference screenshots, visual flow diagrams, every change made, and the exact reason behind each decision**.

---

## Table of Contents
1. [Core Product Philosophy](#1-core-product-philosophy)
2. [Evolution Overview (Stages 0 → 4)](#2-evolution-overview-stages-0--4)
3. [Reference Images: From Wireframes to Hi-Fi](#3-reference-images-from-wireframes-to-hi-fi)
4. [Screen-by-Screen Mapping & Why Each Change Was Made](#4-screen-by-screen-mapping--why-each-change-was-made)
5. [End-to-End Flow Diagrams](#5-end-to-end-flow-diagrams)
6. [Engineering, UX & Sync Improvements Log](#6-engineering-ux--sync-improvements-log)
7. [Folder Structure & Hosting Guide (GitHub + Vercel / Netlify)](#7-folder-structure--hosting-guide-github--vercel--netlify)

---

## 1. Core Product Philosophy

Kindred was designed to solve campus social isolation without the anxiety of traditional social media or dating apps:
- **Campus-Verified, Pseudonym-First**: Students verify via `.ac.in` / `.edu` email, but their real name and email are never shown publicly.
- **No Photo DPs (Anonymous Silhouettes)**: Everyone appears as a clean silhouette avatar (`AnonymousAvatar`) so connections begin around shared interests rather than appearance bias.
- **Zero Rejection Pressure**: Skips are silent (the other person is never notified) and include a 3.5-second Undo window.
- **Simultaneous Ice Breakers**: Both matches answer an ice-breaker prompt independently; neither answer unlocks until both respond.
- **Slow Chat & Shared Silence**: No read-pressure shaming, optional conversation starters, quiet hours, and a **Shared Silence** co-studying timer with gentle emoji reactions and silent exit.

---

## 2. Evolution Overview (Stages 0 → 4)

![Kindred Project Evolution Map](./diagrams/01-project-evolution-map.svg)

```mermaid
flowchart LR
  S0["Stage 0: Softline<br/>Grayscale Wireframe Concept"] --> S1["Stage 1: Kindred Wireframes<br/>18 Screens (WF01–WF18)"]
  S1 --> S2["Stage 2: Early Mid-Fi & Hi-Fi v1<br/>Screen01–18 + Initial Hi-Fi"]
  S2 --> S3["Stage 3: Refined Hi-Fi<br/>27 Screens (Violet + Cyan)"]
  S3 --> S4["Stage 4: Connected & Live Sync<br/>Auth, Spotify Interests, 2-Browser Sync & Hosting"]
```

| Stage | Name / Files | What Existed | Key Limitations Solved in Next Stage |
|---|---|---|---|
| **Stage 0** | `Softline` (screenshots `01`–`02`) | Grayscale wireframe concept with serif headings (`"Softline — Find your people, quietly."`) | Generic name; no mood board, circles, or interactive navigation |
| **Stage 1** | `src/app/components/wireframes/WF01–WF18` | 18 grayscale screens rebranded to **Kindred**, introducing Soft Match, Ice Breaker wait/reveal, Slow Chat, and Mood Pulse | Static mockups without working state, validation, or safety tools |
| **Stage 2** | `src/app/components/screens/Screen01–18` & early Hi-Fi (`09-early-hifi-soft-match-v1.png`) | Added color, gradients, and initial React state | Used heart icons (felt like dating), emerald text, leaked department (`IIIT H • Computer Science`), and lacked shared state |
| **Stage 3** | `src/app/components/hifi/screens/*` + `AppContext.tsx` | Expanded to **27 screens** (added Circles, Circle Room, Match Queue, Silence Mode, Interest Passport, Preferences, Privacy & Safety); unified **violet + cyan** palette; added `SafetySheet` & `localStorage` | Missing `@theme` CSS tokens in Tailwind v4, several unwired buttons, disconnected flows across screens, no auth session prompt, and single-browser only |
| **Stage 4 (Current)** | Full connected app + `vite.live-sync.ts` + `docs/` + `vercel.json` / `netlify.toml` | Fixed `@theme` tokens, wired all flows & dead buttons, added Sign In + 3 Demo Accounts + Keep-Logged-In prompt, added Spotify-style similar interests pop-up, added real **2-Browser Live Sync**, and configured GitHub + Vercel/Netlify deployment | Production-ready prototype & showcase |

---

## 3. Reference Images: From Wireframes to Hi-Fi

All original reference screenshots from `src/imports/` are archived in [`docs/assets/`](./assets/) and documented below:

### Stage 0 — Original "Softline" Wireframe Screenshots

| Splash & College Select | Login & Username |
|---|---|
| ![Softline Splash & College](./assets/01-softline-wireframe-splash-college.png) | ![Softline Login & Username](./assets/02-softline-wireframe-login-username.png) |

**What changed & why:**
- **Brand rename (`Softline` → `Kindred`)**: "Kindred" communicates shared interests and belonging more clearly than "Softline", paired with a custom vector `"K"` gradient mark ([Logo.tsx](../src/app/components/hifi/Logo.tsx)).
- **College email verification**: Replaced the generic `"Continue with College SSO"` / `"Continue with Email"` buttons with an institutional email field enforcing `.ac.in`, `.edu`, or `.edu.in` domains plus a 4-digit campus verification code and demo accounts so non-campus emails cannot bypass campus trust.

---

### Stage 1 — Early "Kindred" Grayscale Wireframes (`WF01`–`WF18`)

| Splash (`WF01`) | Username (`WF04`) | Mood Pulse (`WF07`) |
|---|---|---|
| ![Kindred Wireframe Splash](./assets/03-kindred-wireframe-splash.png) | ![Kindred Wireframe Username](./assets/04-kindred-wireframe-username.png) | ![Kindred Wireframe Mood](./assets/05-kindred-wireframe-mood.png) |

| Ice Breaker (`WF12`) | Waiting for Answers (`WF13`) | Answer Reveal (`WF14`) |
|---|---|---|
| ![Kindred Wireframe Ice Prompt](./assets/06-kindred-wireframe-ice-prompt.png) | ![Kindred Wireframe Waiting Answers](./assets/07-kindred-wireframe-waiting-answers.png) | ![Kindred Wireframe Answer Reveal](./assets/08-kindred-wireframe-answer-reveal.png) |

**What changed & why:**
- **Mood Check (`WF07` → `onb-06`, `home-02`, `home-03`)**: Consolidated the 6 wireframe moods (`Happy`, `Calm`, `Down`, `Stressed`, `Thoughtful`, `Tired`) using identical placeholder smiley icons into **5 distinct custom SVG mood faces** (`Happy`, `Calm`, `Down`, `Anxious`, `Thoughtful`) with mood-specific gradients, and connected mood selection to a filterable **Feeling Board** (`home-02`) where students can also post anonymous notes.
- **Navigation (`3 tabs` → `5 tabs`)**: Expanded the early `Home | Chats | Settings` bottom bar into **`Home | Discovery | Circles | Chat | Profile`** so Discovery and small-group Circles are first-class destinations instead of being buried inside Chat.
- **Username (`WF04` → `onb-04`)**: Added validation (3–20 chars, alphanumeric/underscore, reserved-word check) and a **`Suggest a name`** pseudonym generator so hesitant students don't get stuck picking a handle.
- **Ice Breaker Flow (`WF12`–`WF14` → `disc-07`–`disc-09`)**: Connected question swapping (`5` prompts, `2` swaps) to `AppContext` and the live server so `AnswerRevealScreen` always displays the exact question you answered alongside your match's actual response, and `"Start conversation"` seeds that Q&A directly into the chat thread.

---

### Stage 2 → Stage 3 — Early Hi-Fi v1 vs. Refined Hi-Fi

| Early Hi-Fi `SoftMatch` (`image-3.png`) |
|---|
| ![Early Hi-Fi Soft Match](./assets/09-early-hifi-soft-match-v1.png) |

**Specific defects caught in this early Hi-Fi screenshot & why they were changed:**
1. **Heart icons (`♥`) removed**: Early Hi-Fi used heart icons on shared-interest chips and the `"I'm interested"` button, making Kindred look like a dating app. Replaced all hearts in Discovery, Home, and Profile with **chat-bubble icons (`MessageCircle`)** to reinforce friendship and conversation.
2. **Department leak (`IIIT H • Computer Science`) removed**: Showing branch/department on an anonymous card risked identifying students in small cohorts. Removed department info from anonymous match cards and kept only shared interests and general year/mood context.
3. **Green/emerald palette removed**: `"Great match!"` used emerald green; unified all success, online, and selection indicators on **violet + cyan** (with yellow reserved for the `Happy` mood).
4. **Match score clipping fixed**: The `75%` label clipped in the early screenshot was corrected with proper padding and responsive flex alignment.

---

## 4. Screen-by-Screen Mapping & Why Each Change Was Made

### A. Original 18 Screens (`WF01–WF18` / `Screen01–Screen18`) → Current 27 Hi-Fi Screens

| Original (`WF` / `Screen`) | Current Screen ID & Component | Change & Reason |
|---|---|---|
| `01 Splash` | `onb-01` `SplashScreen` | Added gradient `"K"` logo, clickable **Terms & Privacy Policy** sheet, `"Already verified? Sign in"` shortcut, and returning-session **`Keep Logged In as @username`** prompt. |
| `02 College` | `onb-02` `CollegeSelectScreen` | Added live search, 6 Indian colleges with student counts, and state restoration when navigating back. |
| `03 Login` | `onb-03` `LoginScreen` | Added `Sign In` / `New Student` mode toggle, `.ac.in`/`.edu` email validation, 4-digit campus verification code (`2026`), **"Keep me logged in"** toggle, and **3 one-tap Demo Accounts** (`night_owl_42`, `stellar_chai`, `pixel_drifter`). |
| `04 Username` | `onb-04` `UsernameScreen` | Added live validation + **`Suggest a name`** random pseudonym generator. |
| `05 Interests` + `06 SubInterests` | `onb-05` `InterestSelectionScreen` | Merged into a single progressive screen with 5+ progress bar, search, expandable AI sub-interests with refresh, custom tag creation, and **Spotify-style `"More like <interest>"` cascading pop-up**. |
| `07 Mood` | `onb-06` `MoodCheckScreen` + `home-03` `MoodReflectionScreen` + `home-02` `MoodBoardScreen` | Replaced generic smileys with custom SVGs; added Mood Reflection summary and a filterable, interactive **Feeling Board** with anonymous note posting. |
| `08 Searching` | `disc-01` `DiscoveryHomeScreen` | Replaced passive spinner with a calm 3-step onboarding card + **Filters sheet** (year, min shared interests, same mood) + live campus peer count. |
| `09 SoftMatch` | `disc-02` `SoftMatchScreen` | Removed heart icons & department leaks; added **`Why this match?`** sheet, **3.5s Undo on Skip**, and live cross-browser candidate matching. |
| `10 Waiting` | `disc-03` `MatchWaitingScreen` + `disc-06` `MatchQueueScreen` | Added a dedicated **Match Queue** (`disc-06`) to track pending sent interests, incoming `"Interested in you"` cards, and mutual matches; `MatchWaitingScreen` auto-reveals if the other browser accepts live. |
| `11 Reveal` | `disc-04` `MatchRevealScreen` + `disc-05` `NoMatchScreen` | Separated mutual celebration (`MatchRevealScreen`) from quiet skip reassurance (`NoMatchScreen`). |
| `12 IcePrompt` | `disc-07` `IceBreakerScreen` | Added Back navigation, character count guidance, and prompt locking once the first match submits in live 2-browser mode. |
| `13 WaitingAnswers` | `disc-08` `AnswerSubmittedScreen` | Enforces true simultaneous lock: waits for the real second browser (via SSE) when paired live, or simulates smoothly in single-browser demo mode. |
| `14 AnswerReveal` | `disc-09` `AnswerRevealScreen` | Dynamically displays the exact prompt & both real answers, then seeds that Q&A into the live 1:1 chat thread. |
| `15 SlowChat` | `chat-01` `ChatListScreen` + `chat-02` `ChatThreadScreen` + `chat-03` `SilenceModeScreen` | Split into active Chat List (with skeleton loader & empty state), live 1:1 Chat Thread (timestamps, `Sent`/`Seen`, emoji picker, starters, `SafetySheet`), and **Shared Silence** co-study timer with synced floating reactions. |
| `16 HomeMatches` + `17 SearchNew` | `home-01` `HomeScreen` + `circ-01` `CirclesHomeScreen` + `circ-02` `CircleRoomScreen` | Separated the Home dashboard (greeting, mood pills, matches, chats, circles) from **Circles** (AI-suggested 3-person `TriangleAvatars` groups, Circle Common Room with Chat/Prompts/Members, leave/rejoin). |
| `18 Settings` | `prof-01` `ProfileHomeScreen` + `prof-02` `InterestPassportScreen` + `prof-03` `PreferencesScreen` + `prof-04` `PrivacyScreen` | Expanded into 4 dedicated screens: Profile with dynamic college badge & Help FAQ sheet; Interest Passport with search + Spotify-style pop-up; Preferences with Quiet Hours; Privacy & Safety with live visibility matrix, unblock list, **JSON data export**, and account deletion. |

---

## 5. End-to-End Flow Diagrams

### 5.1 Onboarding, Auth Session & Spotify-Style Interests

![Onboarding and Auth Flow](./diagrams/02-onboarding-and-auth-flow.svg)

```mermaid
flowchart TD
  A["onb-01: SplashScreen"] -->|"Has saved login + keepLoggedIn"| B{"Ask to Keep Logged In?"}
  B -->|"Keep Logged In"| H["Resume lastActiveScreenId (keeps full context)"]
  B -->|"Switch Account / Fresh Login"| C["onb-02: CollegeSelectScreen"]
  A -->|"Fresh Browser: Get Started"| C
  A -->|"Already verified? Sign in"| D["onb-03: LoginScreen"]
  C --> D
  D -->|"Demo Account (1-tap)"| H1["home-01: HomeScreen"]
  D -->|".ac.in / .edu + OTP 2026"| E["onb-04: UsernameScreen"]
  E --> F["onb-05: InterestSelectionScreen (5+ + Spotify pop-up)"]
  F --> G["onb-06: MoodCheckScreen"]
  G -->|"Select Mood"| MR["home-03: MoodReflectionScreen"]
  G -->|"Skip"| H1
  MR --> MB["home-02: MoodBoardScreen"]
  MR --> D1["disc-01: DiscoveryHomeScreen"]
```

---

### 5.2 Low-Pressure Discovery, Mutual Match & Simultaneous Ice Breaker

![Discovery and Ice Breaker Flow](./diagrams/03-discovery-and-icebreaker-flow.svg)

```mermaid
sequenceDiagram
  autonumber
  participant A as Browser A (@user_1)
  participant S as Vite Live Sync (/api/live)
  participant B as Browser B (@user_2)

  A->>S: POST /upsert-user (IIIT Hyderabad, interests)
  B->>S: POST /upsert-user (IIIT Hyderabad, interests)
  A->>S: POST /match-action (I'm interested -> @user_2)
  S-->>B: SSE sync -> appears in Match Queue (Interested in you)
  B->>S: POST /match-action (Accept -> @user_1)
  S-->>A: SSE mutual_match -> Match Reveal (@user_2)
  S-->>B: SSE mutual_match -> Match Reveal (@user_1)
  A->>S: POST /ice-breaker (answer A)
  Note over A,S: Answer hidden until both respond
  B->>S: POST /ice-breaker (answer B)
  S-->>A: SSE sync -> Both answers unlocked!
  S-->>B: SSE sync -> Both answers unlocked!
  A->>S: POST /chat (live message)
  S-->>B: SSE sync -> Live ChatThread updates instantly
```

---

### 5.3 Circles, Live Chat, Shared Silence & Two-Browser Architecture

![Circles Chat Silence and Sync Flow](./diagrams/04-circles-chat-silence-and-sync-flow.svg)

---

## 6. Engineering, UX & Sync Improvements Log

1. **Tailwind v4 `@theme inline` Token Fix** ([theme.css](../src/styles/theme.css), [design-tokens.css](../src/styles/design-tokens.css))
   - *Problem*: `--color-primary-50..900` and `--color-secondary-50..900` existed only in `:root`, so Tailwind v4 compiled zero CSS classes for `bg-primary-600`, `text-primary-600`, `from-primary-500`, or `to-secondary-500`—making progress bars and headers invisible.
   - *Fix*: Mapped all `primary-*` and `secondary-*` scales into `@theme inline` and standardized `secondary-*` to cyan.
2. **TypeScript & Static Hosting Readiness** ([App.tsx](../src/app/App.tsx), [vite.figma.config.ts](../vite.figma.config.ts), [index.html](../index.html), [vercel.json](../vercel.json), [netlify.toml](../netlify.toml))
   - *Problem*: `tsc --noEmit` failed on `JSX.Element` (`@types/react` v19) and `userConfig(env)`; `index.html` contained raw `<!-- figma:title -->` placeholders.
   - *Fix*: Switched to `ReactElement`, typed `resolveUserConfig`, cleaned `index.html`, and added `vercel.json` and `netlify.toml` targeting `vite build --config vite.config.ts`.
3. **Unwired Buttons & Broken Diagrams Fixed**
   - Wired `Help & Support` FAQ sheet, `Download my data` real JSON export, `Emoji` pickers in Circle Room & Chat Thread, `Attach card` quick recommendations in Circle Room, clickable Circle Members → `SafetySheet`, and `SilenceModeScreen` options menu.
   - Fixed `TriangleAvatars` in [CirclesAndChatScreens.tsx](../src/app/components/hifi/screens/CirclesAndChatScreens.tsx) so connecting dashed SVG lines render behind the avatars and align with bottom avatar centers (`y2="60"`).
4. **Fresh Login vs. Keep-Logged-In Auth Flow** ([App.tsx](../src/app/App.tsx), [OnboardingScreens.tsx](../src/app/components/hifi/screens/OnboardingScreens.tsx))
   - Bumped storage key to `kindred-prototype-v2`, separated `sessionStorage` (same-tab refresh) from `localStorage` (persistent `keepLoggedIn`), added a returning-session prompt on `SplashScreen`, and added `Sign In / New Student` + OTP + 3 Demo Student Accounts on `LoginScreen`.
5. **Spotify-Style Branching Interest Pop-Up** ([interests.ts](../src/app/data/interests.ts), [SimilarInterestsPopup.tsx](../src/app/components/hifi/SimilarInterestsPopup.tsx))
   - Selecting any interest pops up closely related tags (`RELATED_INTERESTS` + `getSimilarInterests`) in both Onboarding and Interest Passport.
6. **Real Two-Browser Local Sync** ([vite.live-sync.ts](../vite.live-sync.ts), [liveSync.ts](../src/app/lib/liveSync.ts))
   - Added SSE + REST endpoints under `/api/live/*` inside Vite's dev middleware so two different browsers (e.g., Chrome + Firefox) can discover each other, match mutually, answer ice breakers simultaneously, chat live, and share Silence reactions—with automatic fallback to simulated mode on static hosts.

---

## 7. Folder Structure & Hosting Guide (GitHub + Vercel / Netlify)

### Key Project Directories
```text
High-Fidelity UI Design/
├── docs/
│   ├── README.md                          # This complete evolution & flow documentation
│   ├── assets/                            # Archived Stage 0–2 reference screenshots
│   └── diagrams/                          # Standalone SVG flow & architecture diagrams
├── src/
│   ├── main.tsx                           # App mount & custom overlay scrollbar indicator
│   ├── styles/                            # Tailwind v4, design-tokens.css, theme.css, scrollbar.css
│   ├── imports/                           # Original imported Figma screenshots
│   └── app/
│       ├── App.tsx                        # 27-screen router, phone frame, session & live-sync orchestration
│       ├── context/AppContext.tsx         # Shared app state + persistence contract
│       ├── data/
│       │   ├── interests.ts               # Categories, sub-interests & Spotify-style relatedness map
│       │   └── campusData.ts              # Colleges, demo accounts, candidates, mood posts, circles, chats
│       ├── lib/liveSync.ts                # Frontend client for /api/live/* SSE + REST
│       └── components/
│           ├── hifi/                      # Active Hi-Fi UI primitives, Logo, SafetySheet, SimilarInterestsPopup & 5 screen modules
│           ├── wireframes/                # Archived Stage 1 low-fi wireframes (WF01–WF18)
│           └── screens/                   # Archived Stage 2 early screens (Screen01–Screen18)
├── vite.config.ts                         # Standard Vite config + kindredLiveSyncPlugin (dev-only)
├── vite.live-sync.ts                      # Local 2-browser SSE + REST sync server plugin
├── vercel.json                            # Vercel build & SPA rewrite config
└── netlify.toml                           # Netlify build & SPA redirect config
```

### Verification Commands
```bash
pnpm exec tsc --noEmit                     # TypeScript check (0 errors)
npx vite build --config vite.config.ts     # Production static build -> dist/
```

### Push to GitHub & Deploy
```bash
git init
git add .
git commit -m "Kindred Hi-Fi app with connected flows, docs, diagrams, and hosting config"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
Then connect the GitHub repository in **Vercel** or **Netlify**—both automatically use [vercel.json](../vercel.json) / [netlify.toml](../netlify.toml) to build `dist/` and serve the app. *(Note: Two-browser local live sync runs in Vite dev mode; static Vercel/Netlify deployments run in single-browser demo mode with full `localStorage` persistence.)*
