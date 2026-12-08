# Kindred: Hi-Fi Prototype

Anonymous campus social app for IIIT Hyderabad and other Indian colleges.
React + Vite + Tailwind, rendered inside a 393x852 phone frame (`src/app/App.tsx`).
Other docs: `HIFI_PROTOTYPE_GUIDE.md` (screen guide), `REFINEMENT_SUMMARY.md` (earlier polish pass), `guidelines/Guidelines.md`.

## Design language
- Soft premium **violet + cyan** palette on light backgrounds. **No green or emerald**: success, online and "selected" states use cyan; "Happy" mood uses yellow.
- Custom "K" logo: `components/hifi/Logo.tsx`.
- Shared primitives live in `components/hifi/HiFiComponents.tsx`:
  `Button, Card, Chip, Input, Toggle, BottomSheet, Skeleton, EmptyState, LoadingSpinner, Alert, Header, IconButton, BottomNav, ...`.
  Reuse these instead of writing one-off versions.
- Safety flow (report / block / reveal identity): `components/hifi/SafetySheet.tsx`.

## State (`src/app/context/AppContext.tsx`)
`useAppContext()` exposes:
| Member | Purpose |
|---|---|
| `appState` / `updateAppState` | college, username, interests, mood, verified email, notification + visibility prefs, blocked users, reports, `revealedTo` |
| `navigateTo(id)` / `goBack(fallback)` | screen navigation with history |
| `showToast(msg)` | toast inside the phone frame |
| `resetApp()` | clears saved data and restarts (used by Delete account) |

State and the current screen persist to `localStorage` (`kindred-prototype-v1`), so a refresh keeps progress.
Add new persisted fields to `defaultAppState`. Old saves are merged with the defaults.

## Changelog

### Must-have pass
- **Switch bug (root cause):** `ToggleRow` and the `Toggle` button both had `onClick`, so a click fired twice and cancelled itself. The shared `Toggle` now stops propagation. `pointer-events-none` on decorative layers was not the cause.
- **Accessibility:** `role="switch"` and `aria-checked`/`aria-label` on toggles; `aria-pressed` on chips; visible `focus-visible` rings on buttons, chips, icon buttons and nav; `aria-label` on every icon-only button; clickable cards are keyboard-operable (Enter/Space); `aria-current` on bottom nav.
- **Anonymity and safety:**
  - Chat menu (top right) opens `SafetySheet` with Report (reason required, anonymous), Block (confirmation) and Reveal identity (explicit, irreversible confirmation).
  - Blocked users disappear from the chat list.
  - Privacy & Safety has a "Who can see what" matrix, a blocked-users list with Unblock, and a report count.
- **Onboarding validation:**
  - Back button on every onboarding step.
  - College email field with `.ac.in` / `.edu` / `.edu.in` validation and error text.
  - Username max length and reserved names.
  - Interests need 5+ with a live "pick N more" hint, and they restore from saved state.
- **Persistent state:** preferences, privacy toggles, blocks, reports and onboarding data now live in `AppContext` and survive refresh.
- **Loading, empty and error states:** chat list skeleton loader and "No conversations yet" empty state; login error and loading states.
- **Mobile fit:** the phone frame scales down on small viewports; arrows and padding are responsive.
- **Palette cleanup:** all emerald and green classes replaced with cyan (or yellow for the Happy mood).

### Should-have pass
- **Scrollbars:** native scrollbars are hidden everywhere (they reserved a gutter that shifted content left and clipped the right edge). A thin violet-to-cyan overlay indicator appears only while scrolling and fades after about 0.7s. It takes no layout space (`styles/scrollbar.css`, listener in `main.tsx`).
- **Interest picker:** search, add your own interest (length and duplicate checks), per-category refresh of suggestions. Taxonomy moved to `src/app/data/interests.ts`.
- **Username step:** "Suggest a name" button (`suggestUsername`).
- **Chat:** real timestamps, Sent/Seen state, typing indicator, and tappable conversation starters.
- **Discovery:** Filters sheet (year, minimum shared interests, similar mood). It is saved in `appState.discoveryFilters`. The Soft Match screen has a "Why this match?" sheet. Skip can be undone for 3.5s before it takes effect.
- **Circles:** the circle room menu shows the rules and has Leave circle. A left circle shows a Rejoin card. State is `appState.leftCircles`.
- **Notifications:** Quiet hours toggle with from/to times (`appState.quietHours`).
- **No hearts:** all heart icons in Discovery, Home and Profile are now chat-bubble icons, since Kindred is about conversations, not romance. Use `MessageCircle` for match actions.
- **Consistency:** `Alert` now accepts `className`, and its info variant is violet instead of blue. This also fixed an old type error.

### Not done yet from the should-have list
- Profile edit mode and pseudonym or avatar generator beyond the username suggester.
- Replacing the remaining one-off cards with shared components; splitting the 450-900 line screen files.
- Filters are stored but the demo match is a fixed card, so they don't change which match appears.

### Logo consistency fix
- `Logo.tsx` had fixed offsets (126px left padding, 126px right margin, -16px top). They shifted the logo differently on each screen and squeezed the Home greeting. They are removed. The logo is now layout-neutral (`w-fit`); position it from the caller (`mx-auto mb-6`).
- Gradient ids are unique per instance (`useId`), so multiple logos on a page do not collide.
- The logo no longer appears on the violet Home and Profile header banners, where a violet tile on a violet gradient looked inconsistent. It appears on Splash, Login and Discovery Home, centred on light backgrounds.

### Known pre-existing issues (not changed)
- `tsc` reports `Cannot find namespace 'JSX'` in `App.tsx` and a type error in `vite.figma.config.ts`.
- The browser preview did not respond during verification, so the click-through of the switches and safety sheet is not yet confirmed visually.

## Backlog
**Should have:** interest search/custom/refresh; chat typing, read receipts and icebreakers; discovery filters and "why matched"; circle create/join/leave; profile edit mode; per-category notification granularity; shared components everywhere; split large screen files.
**Delighters:** mood-reactive gradient; animated K logo; match celebration; progressive-reveal chats; campus events feed; gentle prompts; micro-interactions; dark mode; multi-college theming.
