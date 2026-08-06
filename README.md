# noorie

A little light for long nights.

Noorie is a postpartum emotional-support app designed to help new mums feel less alone during night feeds and difficult moments. It's built around presence and comfort, not parenting advice — an anonymous night sky where mums can signal they're awake, send small gestures of support ("Little Lights"), and share light, funny moments without judgement.

This repo currently holds **prototypes and design work**, not a coded application. Everything here is HTML/CSS/JS built to demonstrate and test the product's look, feel, and interaction design before real development begins.

## What's in here

```
prototypes/
  v1/   — first visual prototype (parked, considered final)
  v2/   — active prototype, current design direction
design/
  logo/         — logo concept explorations, final mark
  typography/   — font exploration for the "I'm here" button
admin/
  noorie-admin-dashboard.html — mockup of a private admin/analytics view
docs/
  noorie-product-spec.md — full product spec: vision, personas, features,
  screens, database structure, tech stack, roadmap, privacy & safety
```

## Viewing the prototypes

These are self-contained HTML files — no build step, no install. Just open any `.html` file directly in a browser, or open this folder in VS Code and use a Live Server extension.

`prototypes/v2/noorie-screens-prototype-v2.html` is the current working prototype — a clickable mobile mockup covering onboarding, the Night Sky home screen, Little Lights, Bright Side, Tonight, Safety Centre, Profile, and Premium.

## Status

Design and product spec are well developed; real application development (a coded app connected to a real backend) has not started yet. See `docs/noorie-product-spec.md` for the full technical plan, including the recommended stack (React Native + Supabase + PostHog).

## Privacy & safety first

Noorie is built around a small set of non-negotiable principles, documented in full in the product spec:
- No profile photos, ever
- Anonymous by default; a name is only ever shown if a user chose to share it
- No exact "how many people are here" counts on the core screens
- Pre-approval moderation on all community content
- Never a diagnostic or medical tool — peer comfort only
