# Clinic Wait-Time Checker

A single-page wait-time display for a community health clinic. Patients check
wait time with no login; staff post updates with one tap.

## Design spec

**User flows**
- *Patient checks wait time* — open link → status visible with zero
  interaction → optional language toggle → act.
- *Staff posts an update* — open link → "Staff update" → PIN → one preset tap
  → confirmation → back to patient view.
- *Recovery* — stale/missing/closed states each show a distinct message and a
  concrete next action (call the desk), never a dead end.

**Information hierarchy**
1. Status (open / closed / unavailable)
2. The number, if open
3. Recency ("updated 3 min ago")
4. Secondary nav (language, staff link)

**Interaction patterns**
One-tap presets, not typed input. Polling, not push. Distinct plain-language
states for empty / closed / stale — never blended.

## ⚠️ Known limitation: storage

This app was originally built inside a Claude artifact using a shared,
cross-device key-value store (`window.storage`). That API does not exist
outside that environment. This build falls back to `localStorage`, which is
**per-browser** — a staff update on a front-desk tablet will not reach a
patient's phone. This is fine for local demoing; **it is not sufficient for
real deployment.**

### Making this real
To actually deploy this for patients, replace the storage adapter in
`index.html` (search for `storageAdapter`) with calls to a small shared
backend — options roughly in order of effort:
- A free-tier Firebase Realtime Database or Supabase table (a few lines of
  JS, no server to run).
- A tiny serverless function (Cloudflare Worker / Vercel Edge Function)
  backed by KV storage.
- A basic Node/Express server with a JSON file, if the clinic can host one.

Whichever you pick, keep the same two calls the app already expects:
`get(key)` returning the stored JSON, and `set(key, value)` writing it —
swap the implementation, not the app logic above it.

## Accessibility

Audited for color contrast (WCAG AA), screen reader behavior (`lang`
switching, live regions, labeled inputs, `aria-pressed` states), and keyboard
navigation (`:focus-visible`). See project history for the full audit.

## Files

- `index.html` — the whole app, no build step, no dependencies.
