# Kindred — Low-Pressure Campus Social App

> [!NOTE]
> **This is a code bundle for High-Fidelity UI Design.**
>
> **Original Figma Design Link:** **[https://www.figma.com/design/OQNp4oAwoONU94XtArBjgc/High-Fidelity-UI-Design](https://www.figma.com/design/OQNp4oAwoONU94XtArBjgc/High-Fidelity-UI-Design)**
>
> **Figma Make Prototype Link:** **[https://www.figma.com/make/fMX0v0UqDK7Lh75EWcdm2h/High-Fidelity-UI-Design-Kindered](https://www.figma.com/make/fMX0v0UqDK7Lh75EWcdm2h/High-Fidelity-UI-Design-Kindered?t=ph1Hfp65eOZqLwOV-1)**

---

## Why This App Was Made

College campuses can feel surprisingly isolating even when thousands of students live and study side by side. Mainstream social networks and dating apps often amplify social anxiety through appearance-based swiping, follower counts, read-receipt pressure, and public rejection.

**Kindred** is a **low-pressure, anonymous-first campus interaction web application** built for college students (such as IIIT Hyderabad and peer Indian universities) to form genuine friendships and study companionship around **shared interests and emotional state**—with zero pressure to perform or reply immediately.

---

## Key Features & Why Each Was Added

| Feature | Why It Was Added |
|---|---|
| **Campus-Verified Onboarding & Demo Auth** (`onb-01`–`onb-04`) | Confirms students belong to the same campus (`.ac.in` / `.edu` / `.edu.in`) to build safety and trust while keeping their real email private. Includes a `"Keep me logged in"` session prompt and 3 one-tap Demo Student Accounts for easy testing. |
| **Spotify-Style Branching Interest Discovery** (`onb-05`, `prof-02`) | Picking broad categories can feel flat; tapping any interest pops up a `"More like this"` shelf of related niche tags so students can express specific tastes effortlessly. |
| **Daily Mood Check & Feeling Board** (`onb-06`, `home-02`, `home-03`) | Lets students optionally share how they feel today (`Happy`, `Calm`, `Down`, `Anxious`, `Thoughtful`) anonymously for 24 hours and connect with peers in a similar headspace. |
| **Anonymous Soft-Match Discovery & Queue** (`disc-01`–`disc-06`) | Shows shared interests and compatibility *before* revealing usernames or identities. Skips are completely silent (never shown to the other user) and include a 3.5-second **Undo**. |
| **Simultaneous Ice Breakers** (`disc-07`–`disc-09`) | Removes the awkwardness of starting a cold chat—both matches answer a swappable prompt independently, and answers unlock together only after both respond. |
| **Small Interest Circles & AI Triads** (`circ-01`, `circ-02`) | Supports low-key group conversations (`Sci-Fi Enthusiasts`, anonymous `Night Owls`, and 3-person interaction-based suggestions) with Prompts, Members safety tools, and Leave/Rejoin. |
| **Slow Chat & Shared Silence Mode** (`chat-01`–`chat-03`) | Offers conversation starters, calm 1:1 messaging, and a **Shared Silence** co-studying timer with gentle emoji reactions (`👍`, `☕`, `📚`) and silent exit—allowing companionship without small-talk fatigue. |
| **Privacy, Safety & Data Control** (`prof-03`, `prof-04`, `SafetySheet`) | Gives students clear agency: live *"Who can see what"* matrix, Quiet Hours, one-tap Report/Block, explicit irreversible Identity Reveal confirmation, and JSON data export. |
| **Local Two-Browser Live Sync** (`vite.live-sync.ts`) | Lets two users test real cross-browser discovery, mutual matching, simultaneous ice-breaker locking, and live chat locally (with seamless fallback to demo mode on Vercel/Netlify). |

---

## UIUDP (User Interface & Usability of Digital Products) Concepts Applied

Kindred is structured around core **UIUDP usability heuristics and interaction design principles**:

- **Progressive Disclosure**: Complex onboarding and safety controls are broken into focused single-purpose steps (College → Verification → Pseudonym → Interests → Mood), and personal details stay hidden until mutual match and explicit consent.
- **Calm Visual Hierarchy & Semantic Color System**: Uses a soft **violet + cyan** palette on clean light surfaces (`violet` for primary actions, `cyan` for positive/selected/online states, mood-coded gradients, and zero harsh red/green dating cues—replacing heart icons with `MessageCircle` conversation cues).
- **Error Prevention & Forgiving Design**: Live form validation with helpful inline hints, a pseudonym generator (`Suggest a name`), 3.5-second **Undo** on skips, and confirmation bottom sheets before destructive or irreversible actions (Block, Reveal Identity, Leave Circle, Delete Account).
- **Visibility of System Status & Feedback**: Subtle skeleton loaders (`ChatListScreen`), non-intrusive in-frame toasts, animated progress bars, `Sent`/`Seen` states, and a custom space-free overlay scroll indicator (`src/styles/scrollbar.css`).
- **Accessibility & Ergonomics**: Semantic `role="switch"` toggles, `aria-pressed` chips, `aria-live` progress updates, keyboard-accessible cards (`Enter`/`Space`), visible `focus-visible` rings, and a responsive `393×852` mobile viewport frame.
- **Reduced Cognitive & Social Load**: No photo DPs (`AnonymousAvatar` silhouettes), no public follower counts, no streaks, and silent exits in Shared Silence mode.

---

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite 6
- **Styling**: Tailwind CSS v4 (`@theme inline` design tokens in `src/styles/theme.css` & `src/styles/design-tokens.css`)
- **Icons & Visuals**: `lucide-react` + custom inline SVGs (`Logo`, mood faces, `TriangleAvatars`, `AnonymousAvatar`)
- **State & Persistence**: React Context (`src/app/context/AppContext.tsx`) with `sessionStorage` + `localStorage`
- **Local Multi-Browser Sync**: Vite dev middleware (`vite.live-sync.ts`) using REST + Server-Sent Events (`/api/live/*`)
- **Deployment**: Configured for **Vercel** (`vercel.json`) and **Netlify** (`netlify.toml`)

---

## How to Run Locally

### Prerequisites
- **Node.js** `v20+` (tested on `v22.19.0`)
- **pnpm** (`v10+`) or **npm**

### 1. Install Dependencies & Start Dev Server
```bash
pnpm install
pnpm dev
```
*(Or with npm: `npm install && npm run dev`)*

Open the local URL shown in the terminal (e.g. `http://localhost:5173`).

### 2. Testing Two-Browser Live Matching Locally
1. Open `http://localhost:5173` in **Browser 1** (e.g., Chrome) and sign in (pick **IIIT Hyderabad**).
2. Open `http://localhost:5173` in **Browser 2** (e.g., Firefox or Incognito) and sign in with a different username at **IIIT Hyderabad**.
3. Use **Discovery → Start Discovery** in Browser 1 and **Match Queue** in Browser 2 to mutually match, answer the Ice Breaker simultaneously, and chat live in real time.

### 3. Type-Check & Production Build
```bash
pnpm exec tsc --noEmit
pnpm build
```
The production static bundle is output to `dist/` and can be previewed with `pnpm preview`.

---

## Additional Documentation

- **[Full Evolution, Reference Screenshots & Flow Diagrams](./docs/README.md)** — Documents the complete progression from the original *Softline* / *Kindred* wireframes to the final Hi-Fi build, with archived screenshots and standalone SVG flow diagrams.
- **[Hi-Fi Prototype Guide](./HIFI_PROTOTYPE_GUIDE.md)** & **[Refinement Summary](./REFINEMENT_SUMMARY.md)** — Design system and visual polish notes.
