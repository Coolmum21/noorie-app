# Noorie — Product Spec

*"A little light for long nights."*

*Noorie means "light" — a name chosen with real meaning behind it, which the brand direction (a little light in the dark) draws on directly.*

---

## 1. Product Vision

Noorie is the companion app for the hours a new mum spends awake and alone — feeding, rocking, worrying, at 2am — when no advice app, tracker, or forum actually meets the moment. It doesn't tell her what to do. It tells her she's not the only one awake, and that's enough to make the night feel shorter.

**Vision statement:** *Noorie helps new mums feel less alone in the dark — not through advice, but through quiet presence, warmth, and connection with other mums going through the same thing, right now.*

**What Noorie is not:** a parenting encyclopedia, a feeding/sleep tracker, a place to get judged or advised. If a feature's main value is "information," it doesn't belong in Noorie — that's what a thousand other apps already do.

Your brand direction (navy + warm yellow, rounded, soft, dark-mode-first, "little light in the dark") is genuinely strong and well-matched to the concept. I'd protect it fiercely — it's rare for a wellness app brand to be this coherent this early.

**Design principles:** every screen should feel warm, calm, safe, gentle, hopeful, and quiet — never overwhelming. If a feature or piece of copy doesn't fit that list, it doesn't belong, regardless of how useful it might seem.

---

## 2. Personas

**Amara, 29 — First-time mum, 6 weeks postpartum**
Exclusively breastfeeding, up every 2–3 hours. Partner works early shifts and sleeps through most nights. She's not depressed, just profoundly lonely at 3am — her friends are asleep, her mum lives abroad. She doesn't want tips; she's read every article already. She wants to feel like someone's *there*.

**Priya, 34 — Second baby, but first was 6 years ago**
Feels like she's "supposed to know this already" and is embarrassed to ask questions in mainstream parenting groups. Wants light, funny, low-stakes connection more than deep emotional support — she's not struggling, she's just tired and wants company.

**Grace, 24 — Feeling low, possibly early PPD, hasn't told anyone**
Scrolling at night partly to avoid her own thoughts. Needs the app to be gentle enough that it doesn't feel like one more failure, but should nudge her toward real support if her check-ins show a worrying pattern. This persona is the reason your moderation, tone, and screening design matter more than any single feature.

Design every screen against Amara by default, and stress-test every feature against Grace.

---

## 3. Core User Journeys

**Journey A — The 3am moment (core loop)**
Wakes for feed → opens app in bed → dark, dim UI already active → sees the night sky → taps "I'm awake" → sees soft ambient presence of others (not identities) → optionally sends/receives a wordless comforting gesture → puts phone down, feeds baby, done. Total interaction: under 30 seconds if she wants it to be.

**Illustrated walkthrough — Scenario: a mum wakes at 3:12am**

*Before Noorie:* baby wakes, she feels exhausted and alone, opens social media, sees curated-perfect parenting content, feels more alone than before she opened her phone.

*With Noorie:*
1. **Opens the app.** She sees a calm night sky and a soft greeting ("Good morning, or good night 💛") — no wall of text, no loading spinner that makes the moment feel clinical.
2. **Taps "I'm awake."** A small light joins the sky — hers, among others.
3. **Receives comfort.** A few gestures arrive from other mums awake right now — 🌙 a couple of "thinking of you," 💛 a hug, ⭐ a "you've got this" — nothing she has to reply to or manage.
4. **Visits Bright Side**, if she wants to. A short, genuinely funny story from another mum makes her laugh for a second.
5. **Leaves feeling lighter.** Not because she scrolled for twenty minutes, but because the whole interaction took under a minute and left her with "I feel less alone" rather than "everyone else has this figured out."

That gap — between the comparison spiral of generic social media and a 60-second, low-pressure moment of company — is the entire product thesis in miniature. It's worth keeping this exact scenario as a north star during design: every screen should make this 60-second version of the night easier, never longer or more complicated.

**Journey B — Knowing help exists, without the app pushing it**
She never has to be prompted or asked how she's feeling. A small, calm crisis/support icon sits quietly on every main screen. If and when she wants it — because she's not okay, or just wants to know what's there — she taps it and finds country-localized, real support lines, with no judgment, no questions asked, and no record of her having looked.

**Journey C — Wanting lightness, not heaviness**
Opens app in daytime → Bright Side → scrolls a few posts, reacts with emoji → maybe posts her own → closes app feeling lighter, not judged.

**Journey D — First-time onboarding**
Download → one warm welcome screen (no wall of text) → mum's age + baby's age + optional anonymous mode → one question about how she's feeling right now → straight into the Night Presence home screen, already populated with warmth (never an empty state on day one).

---

## 4. Night Presence — Original Concept Design

You're right to avoid anything location-based — proximity features in a vulnerable-new-mum app are a real safety liability (stalking, partner surveillance risk in unsafe home situations), and they add nothing emotionally that global/anonymous presence doesn't already give. Here's how I'd design it instead.

**Core mechanic:** Tapping "I'm awake" doesn't reveal *who* or *where* — it adds one soft point of light to a shared, living visualization that every awake mum in the world is contributing to at that moment. The comfort comes from *scale and warmth*, not identity or proximity.

**Four visual concepts to choose from:**

1. **The Window** — A stylised night sky (navy, your primary colour) fills the screen. Each "I'm awake" tap lights a small warm-yellow star. Over the session, stars gently pulse in sync with a slow breathing rhythm — a literal "little light in the dark." Tapping a nearby star sends a wordless gesture (a soft glow-pulse back). No numbers, no names — just light density conveying "you are not alone."

2. **The Hearth** — A single collective flame/lantern that grows warmer, taller, and more animated as more mums check in worldwide right now. It never goes out (even off-peak, base warmth is maintained by comfort-library ambience, so it never feels "dead" at low-traffic times — solves the cold-start problem).

3. **Ripples** — Concentric soft ripples spreading from the center like a pond at night, one ripple per "I'm awake" tap globally, fading over ~90 seconds. Rather than a static count, motion itself communicates "someone, somewhere, just like you."

4. **Companion Dots** — A softly drifting field of small warm dots (each anonymous, no persistent identity) representing currently-awake mums. Users can send a "hug" which shows as a gentle pulse traveling between two dots before both settle. This is the most literally social of the four — closest to your original ask — but keep it dot-based, never map-based.

**My recommendation: The Window**, for three reasons — it fits your existing brand metaphor perfectly ("a little light in the dark" becomes literal), it scales gracefully from 1 user to 1 million without ever looking empty or overwhelming, and stars-in-a-night-sky is universally legible without any onboarding explanation needed.

**One thing to change from your brief:** don't show an exact count of "340 mums awake." Real-time counts create pressure to compare and can feel hollow on a slow night (what does it say to Amara if only 4 stars are lit at 3am on a Tuesday?). Let the *visual density* imply scale without a literal number — this also removes the temptation to game or fake numbers early on when traffic is low.

**Gestures:** finalized as a set of five tap-only, wordless gestures — no free text, no direct messages of any kind in V1:
- 💛 Hug
- 🌙 Thinking of you
- ⭐ You've got this
- ☕ I see you
- 🤍 Me too

No open-ended messaging between anonymous strangers at 3am — that stays out of V1 entirely (and possibly beyond), since it's a real risk surface (harassment, inappropriate contact) that needs proper moderation infrastructure and trust built up first, not something to rush into for the sake of "more connection."

---

## 5. Feature List (Full)

**Core (MVP)**
- Account creation (email + verification, secure sign-in — see Privacy & Security)
- Night Presence (The Window)
- Bright Side (community, text + emoji reactions; posts go into a pending queue and only go live after moderator approval — see moderation flow below)
- Basic block, mute, and report (per-user) — moved up from post-MVP: pre-approval protects the public feed, but block/mute/report protect individual interactions between two mums once content is live, which is a different safety layer and too important to delay
- Basic profile (display name — doesn't have to be real name, mum's age, baby's age, country, interests, anonymous mode toggle, night owl badge, star icon avatar — no profile photos, no phone number collected)
- Privacy settings (easy to find and understand — data access/export/deletion, consent controls; see Privacy & Security)
- Crisis/support resource access (always one tap away)

**Post-MVP (v1.x)**
- Personalized comfort recommendations based on mood trends
- Advanced moderation tools (more nuanced reporting categories, appeals)
- Push notification opt-in scheduling ("check in with me tonight?")
- Shared stories / "someone else felt this too" matching by mum's age, baby's age, or feeling

**Premium (£2.99/month — designed now, not built until Phase 3)**
- Note: subscription payment infrastructure (RevenueCat integration, billing) is deliberately not part of the V1 build — it's designed here so the roadmap is clear, but V1 launches with no payment processing at all, keeping the initial build simpler and faster to ship.
- Comfort Library (curated text, visual, and haptic comfort content, organized by feeling, with optional audio; deferred out of V1 until the content strategy is developed, then launched as a premium feature — not part of the free version's core loop)
- Ad-free / sponsor-free experience if you ever introduce partner content
- Custom Night Presence themes (different night-sky palettes, still on-brand)
- Mood insights over time (gentle trend view — "you've felt brighter this week" — never clinical charts)
- Priority access to live or scheduled community events (e.g. a monthly "night owls" audio hangout)
- Multiple baby profiles (for mums with more than one child, or twins)

I'd challenge charging for anything that touches safety or core emotional support (Night Presence, crisis resources, baseline Bright Side access) — those should always be free. Gate *depth and polish*, not *access to feeling less alone*. Your instinct that premium shouldn't make free feel limited is correct — the way to guarantee that is: free version is the complete emotional-support product; premium is enrichment on top.

---

## 6. What Should NOT Be in V1

- **Real-time chat / DMs** — huge moderation burden, safety risk with a vulnerable, sleep-deprived, anonymous user base. Add only once you have trust & safety infrastructure and a moderation team.
- **Exact location or proximity features** — already addressed above; genuinely avoid this entirely, not just at launch.
- **Baby/feed/sleep tracking, and baby milestone trackers** — tempting to add since it's "expected" in this category, but it pulls you back into being a parenting-logistics app, which dilutes your differentiation. If you must, it's a v2+ decision, not v1.
- **Voice messages** — a step beyond the 5-gesture set toward open communication between strangers; holds the same risk as chat/DMs, so it waits for the same trust & safety maturity.
- **Groups** — sub-communities add real moderation surface area before you've proven the core single-feed model works; revisit once Bright Side moderation is running smoothly.
- **Parenting advice or tips content of any kind** — even from other users. This needs to be an enforced community rule from day one, not just a value.
- **Gamification/streaks** — as discussed, this can read as guilt-inducing for a postpartum audience. Skip badges-for-consistency entirely; the "night owl badge" is fine as a one-time warm acknowledgment, not a streak mechanic.
- **Comfort Library** — hold off until the content strategy (tone, authorship, format) is properly worked out; launch it later as a premium feature rather than rushing it into the free V1 core loop.
- **Profile photos of any kind** — no photo uploads anywhere in the app, including profile pictures. Mums choose a star icon instead (see Profile screen) — this removes appearance-based comparison entirely and keeps the whole app anonymous-feeling and low-pressure, not just Bright Side.
- **AI chatbot "companion"** — tempting given current trends, but it risks two things: (1) making the product feel like a cheaper alternative to real human connection when human connection is the entire value prop, and (2) giving unqualified "support" to a clinically vulnerable population. If you explore AI at all, keep it invisible infrastructure (e.g. matching, gentle mood-pattern detection) — never a talking presence pretending to care.

---

## 7. Screens (Text Wireframes)

**Onboarding (3 screens max)**
1. Welcome — logo, tagline, single soft "Begin" button, night-sky background already animated
2. Quick setup — display name (not required to be her real name), mum's age, baby's age, country (optional), anonymous mode toggle, interests (optional, skippable), choose a star icon (no photo option offered — this is the only avatar type)
3. First feeling check — one tap emoji mood question → straight into Home

**Home (Night Presence / The Window)**
- Full-bleed navy night-sky background, animated stars
- Top: soft greeting, time-aware ("Still up?")
- Center: "I'm awake" primary CTA (large, single thumb reach)
- Tapping reveals: your star joins the sky, gentle ambient motion, and a set of five wordless gesture options to send (💛 Hug, 🌙 Thinking of you, ⭐ You've got this, ☕ I see you, 🤍 Me too) — no free text, no direct messages
- Bottom nav: Home / Bright Side / Profile

**Bright Side**
- Simple vertical feed, warm card design, rounded corners
- Post composer: text + emoji only — no photo uploads anywhere in Bright Side (reduces pressure/comparison)
- **Moderation flow (pre-approval, not post-then-remove), in three levels:**
  - **Level 1 — Automated:** every submission is scanned before it ever reaches a human, flagging hate speech, harassment, sexual content, threats, and spam. Obviously clean submissions can move faster through the queue; anything flagged gets held for human review rather than auto-rejected, since automated tools miss context easily and false rejections would feel cold and unfair.
  - **Level 2 — Community reports:** once live, any mum can flag a post that slipped through — this is the same Report button used everywhere else in the app, not a separate mechanism.
  - **Level 3 — Human review:** a moderator makes the actual call on anything flagged by Level 1 or reported via Level 2, plus every first-time submission at MVP scale. Checks against simple, fast criteria: is it actually funny/light, free of advice, free of sadness or distress, free of anything judgmental. Approved posts go live and notify her; rejected posts get a brief, kind explanation (never a cold "removed" notice) and are never shown publicly.
  - At small scale this is a human moderator working through a simple internal review dashboard; the automated Level 1 pass matters more as volume grows, but shouldn't be built as a hard gate before you have real submissions to tune it against.
- Reactions: emoji only, comments limited to supportive-tag presets plus free text, moderated the same way
- Report, Block, and Mute options visible on every post, one tap, not hidden in a menu (see Community Guidelines)

**Profile**
- Display name (not her real name unless she chooses), mum's age, baby's age, country, interests, anonymous mode toggle, night owl badge display
- **Star icon avatar:** a small set of star variants to choose from (e.g. different shapes, warm-yellow tones, or subtle animations like a gentle twinkle) instead of a photo — ties directly back to the Night Presence visual language, so her identity in the app is literally "a light," never a face. No photo upload option exists anywhere, by design.
- Report, Block, and Mute options visible on every profile she views, same as posts
- Settings: notification preferences, crisis resources (always visible, not buried), premium upgrade

**Crisis/Support Screen** (accessible from every main screen via a small persistent icon, not alarming, not hidden)
- Warm, non-clinical framing, direct links to real support lines and professional resources
- **Localized by country:** uses the country field from her profile to show relevant local crisis/support lines by default; if country isn't set (e.g. anonymous mode), a simple one-time picker asks and remembers her choice. A manual "change country" option stays on the screen for mums traveling or living abroad. Countries without curated local resources yet fall back to major international/multilingual crisis lines rather than showing nothing. This requires an ongoing, maintained per-country resource dataset, not a one-time hardcoded list.

---

## 8. Navigation Structure

Bottom tab bar, 3 items for V1 (Comfort Library deferred to a later premium release, so no tab for it yet), thumb-friendly:

```
[ Home ]   [ Bright Side ]   [ Profile ]
 (Night        (community)     (settings,
  Presence)                     badges)
```

Crisis-support access is a small persistent icon (top corner, every screen) rather than a 5th tab — important enough to always be visible, not important enough to compete for primary nav real estate. It's passive by design: nothing prompts her to open it, it's simply always there.

---

## 9. Database Structure (high-level)

```
auth.users (managed by auth provider, e.g. Supabase Auth)
  id, email (hashed/encrypted at rest), created_at
  -- kept entirely separate from the public-facing profile table below;
     no app feature, community view, or API response ever exposes it

users (public profile — no email or phone number field here)
  id, created_at, display_name, mum_age, baby_age_months, country (optional),
  interests[], anonymous_mode (bool), night_owl_badge (bool),
  star_icon (enum — no photo field exists),
  subscription_status, notification_prefs

presence_events
  id, user_id (hashed/anonymized), created_at, expires_at
  -- ephemeral records, auto-purged after ~90 sec, used only
     to compute aggregate "sky density," never stored long-term
     or tied to identity in any user-facing way
  -- does NOT store: GPS coordinates, exact location, or any
     location data of any kind

gestures
  id, from_user_id (hashed), to_user_id (hashed) or "broadcast",
  type (enum: hug/thinking_of_you/you_got_this/i_see_you/me_too), created_at

bright_side_posts
  id, user_id, text, created_at,
  reaction_counts (json), moderation_status

comments
  id, post_id, user_id, text, created_at, moderation_status

comfort_content
  id, feeling_tag, type (audio/text), duration_seconds,
  title, media_url, is_premium (bool)

reports
  id, reporter_id, target_type (post/comment/user),
  target_id, reason, status, created_at

user_relations
  id, user_id, target_user_id, relation_type (block/mute), created_at
  -- one row per block or mute; queried to filter what a user sees,
     never surfaced to the target user
```

Key design choice: **presence data is ephemeral and never persisted with identity attached.** This is both a privacy safeguard and a technical simplification — you're aggregating, not storing a social graph of who was awake when.

---

## 10. Privacy & Security

Given how vulnerable and personal this app's context is, privacy isn't a compliance checkbox here — it's core to why mums would trust Noorie enough to open up at all, and it's a genuine selling point, not just a background requirement.

**Basic technical protections**
- Email verification on sign-up.
- Passwords never stored in plain text — hashed with a modern algorithm (e.g. bcrypt or Argon2), never reversible.
- HTTPS/TLS encrypts all connections between the app and servers.
- Encryption at rest for sensitive stored data (Supabase provides this by default on Postgres).
- Rate limiting on sign-up, posting, and gestures to stop spam and automated abuse.
- Protection against fake accounts and bots — email verification plus lightweight bot-detection (e.g. device/behavioral signals, not intrusive CAPTCHAs that add friction at 3am) at sign-up.
- Two-factor authentication offered as an optional extra, never required — most mums won't want the friction, but it should be there for anyone who wants the extra security.
- Role-based access control internally — e.g. moderators can see pending Bright Side posts for review, but never email addresses or account credentials.

**Email & authentication**
- Email is used only for sign-in/account recovery — never shown to any other user, never used inside the app's social features, and never sold, shared, or used for third-party marketing.
- Stored in a separate auth table from the public profile data (see schema above), encrypted, and only accessible to the authentication system itself.
- Passwordless sign-in (magic link) or Sign in with Apple/Google offered as options — reduces password-reuse risk and means mums don't have to remember another password at 3am.

**Identity & contact privacy — the finalized rules**
- Default safety posture for every account: anonymous-capable, no photo, no location, no online/active status indicator — nobody can see whether she's "online now," which matters both for comfort (no pressure to respond) and safety (no signal of exactly when she's on her phone).
- No profile photos, anywhere.
- No photo or video sharing in posts, comments, or any future messaging feature — text and emoji only.
- No personal addresses shared or requested anywhere in the app.
- Email addresses are never visible to other users, never shown in-app anywhere.
- No phone numbers are collected or shared — phone number isn't part of sign-up or profile at all.
- Users choose a **display name** on sign-up — not required to be her real name, and never enforced or verified against one.
- Full anonymous mode remains available, hiding even the display name and optional profile details from other users.

**Data minimization & retention**
- Noorie collects the minimum personal information necessary to run the app — nothing gathered "in case it's useful later."
- Presence data is ephemeral (auto-purged ~90 seconds, never tied to identity).
- Every piece of data collected should have a clear, statable reason — this should be explained in plain language in the Privacy Policy, not buried in legalese.

**User rights and controls**
- **Instant account deletion** — not a request queued for manual processing, but something she can do herself, immediately, from the app.
- **Download her data** — a straightforward data export, not an email request that takes days to fulfil.
- **Access and correct her data** — she can see and edit what's stored about her at any time.
- **Withdraw consent** where applicable (e.g. optional data like interests or country).
- **Block and mute users** — block hides someone entirely and is reversible; mute is a lighter-touch option to quietly stop seeing someone's posts without the more final step of blocking. Both need to be simple to find and use, not just technically available.
- Privacy settings presented in plain, simple language — no dense settings menus that bury the controls that matter.

**Compliance**
- Respect UK GDPR and, where applicable, EU GDPR: clear consent on sign-up, a real Privacy Policy and Terms & Conditions written in plain language, and the data rights above built into the product itself, not just promised in a document.
- Keeping mood check-ins and pattern detection out of the app (as decided) simplifies this considerably — there's no health-adjacent data being collected or analyzed, which lowers both privacy risk and the chance of the app being read as a clinical tool.
- Use reputable, established providers for hosting, authentication, and payments (e.g. Supabase, RevenueCat, as already recommended) — this matters for both security and for being able to honestly tell mums their data is well looked after.

**Community & moderation safety**
- All Bright Side and comment content goes through pre-approval moderation, which also functions as a safety layer, catching content that could reveal personal or identifying information she didn't mean to share.
- Basic block, mute, and report are all in V1 (see Feature List) — pre-approval moderation protects the public feed, but these tools protect individual interactions once content is live, which matters too much for this audience to delay.

---

## 11. Community Guidelines

These apply to Bright Side (and any future community surface) and should be shown clearly during onboarding and linked from every post/profile — not buried in a settings page nobody reads. Enforced through a three-level moderation system (automated scanning, community reports, human review — see Screens for the full flow) plus block/mute, not just stated as values.

**Not allowed — conduct:**
- Bullying or harassment of any kind
- Hate speech
- Threats
- Shaming other parents, in any form
- Judgement of feeding choices (breast, bottle, combo — no exceptions)
- Political debates

**Not allowed — content:**
- Photos or videos of any kind — including baby photos, photos of children, and profile pictures (text and emoji only, everywhere in the app)
- Personal addresses or other identifying location details
- Medical misinformation, or medical advice presented as fact
- Violent or pornographic content
- Illegal content
- Selling products, self-promotion, or commercial posts
- Fundraising or solicitation
- Fake giveaways or scams
- Spam

This list also gives moderators a concrete checklist to review submissions against, rather than a vague "is this nice enough" judgment call — makes the pre-approval queue faster and more consistent, and it's worth surfacing a short, friendly version of it during onboarding so mums know what to expect before they ever post.

**Report, Block, and Mute — always visible, not buried:**
- Every post and every profile has clearly visible Report, Block, and Mute options, one tap away — not hidden behind a menu.
- Reporting a post removes it from her own view immediately and flags it for moderator review, without waiting for a response.
- Blocking a user hides all of that user's posts, comments, and gestures from her permanently, and is fully reversible if she changes her mind — she never has to explain why.
- Muting is the lighter-touch option — it quietly stops her seeing someone's posts without the more final step of blocking, useful when nothing's actually wrong, she just doesn't want to see that content.
- All three actions are anonymous to the other user — nobody is notified who reported, blocked, or muted them.

---

## 12. Accessibility

The whole app needs to work for someone half-asleep, holding a baby, in the dark. This isn't a nice-to-have layer added at the end — it should shape core design decisions from the start.

- **One-handed use** — every primary action reachable with a thumb, no two-handed gestures required anywhere in the core loop (Night Presence, Bright Side, gestures).
- **Large tap targets** — generous hit areas throughout, not just on primary buttons; small fiddly controls fail badly at 3am.
- **High contrast, dark mode by default** — already core to the brand direction, and functionally important for eyes adjusting from sleep in a dark room.
- **Adjustable font sizes** — respects system-level text size settings rather than fighting them.
- **Simple navigation** — the 3-tab structure (Home / Bright Side / Profile) stays flat and shallow; avoid deep nested menus.
- **Minimal typing** — tap-based interactions wherever possible (the 5-gesture set, emoji reactions, one-tap actions); optional text fields stay genuinely optional, never required to complete a core action.

---

## 13. Responsible Mental Health Approach

This stays one of the most important principles in the product, even in its simpler form. Noorie should never diagnose, screen, detect, or treat — and, per your decision, it also doesn't actively monitor mood or nudge anyone toward support. It simply makes sure real help is easy to find for anyone who goes looking.

**The approach, kept deliberately simple**
- No mood tracking, no pattern detection, no algorithm watching for signs of distress. Nothing in the app is scanning what she does or writes.
- Crisis/Support access (already country-localized, per your earlier request) sits quietly on every screen via a small persistent icon — always available, never pushed, never triggered by anything she does.
- No prompts, no pop-ups, no "are you okay?" interruptions. She finds it if and when she wants it, entirely on her own terms.
- The tone of that screen itself stays warm and non-clinical, but its presence is passive by design — the app never initiates the conversation about how she's feeling.

**Why this is a reasonable, lower-risk design**
- Without mood data collection or pattern-based nudging, there's no health-adjacent data being gathered or acted on — which meaningfully simplifies both privacy exposure and the risk of the app being read as a clinical or diagnostic tool.
- Being explicit in your privacy policy and app store description that Noorie is a peer-support and comfort app, not a mental health screening or treatment service, remains a good idea regardless — it's a straightforward, low-cost thing to get right yourself (plain language, no clinical claims) without needing legal help to write it.
- If the app later grows to include anything closer to detection or personalized mental-health-adjacent features, that's the point where getting a legal opinion becomes genuinely worth the cost — not before.

---

## 14. Recommended Tech Stack

- **App framework:** React Native (Expo) — fastest path to iOS + Android from one codebase, strong ecosystem for the smooth animations this brand needs (Reanimated, Skia for the night-sky visualization)
- **Backend:** Supabase (Postgres + realtime + auth) — realtime subscriptions are a natural fit for live presence counts/star density, and Postgres gives you clean relational structure for the schema above without vendor lock-in
- **Push notifications:** Expo Notifications / Firebase Cloud Messaging — needed for the opt-in "check in tonight?" nudges
- **Audio:** Expo AV or a lightweight native audio library for the Comfort Library
- **Moderation:** start with a human moderation queue (even manual/Slack-based at MVP scale) before investing in AI moderation tooling — with anonymous users, community trust is fragile and needs a real human touch early
- **Analytics:** privacy-conscious tooling (e.g. PostHog self-hosted or Plausible) — given the sensitivity of your users, avoid heavy third-party trackers
- **Payments:** RevenueCat on top of native App Store/Play Billing for the £2.99/month tier — handles subscription logic across both platforms without you building it twice

---

## 15. Development Roadmap

**Phase 0 — Foundation (2–3 weeks)**
Brand system in code (colors, type, motion library), navigation shell, auth, base profile.

**Phase 1 — MVP core (6–8 weeks)**
Night Presence (The Window, aggregate-only, the 5-gesture set), Profile, Crisis resource screen. This alone should be launchable as a private beta.

**Phase 2 — Community (4–6 weeks)**
Bright Side with moderation queue, reporting/blocking, reaction system. Don't launch Night Presence and open community simultaneously — get comfortable with moderation load on a smaller surface first.

**Phase 3 — Retention & premium (4 weeks)**
Notification scheduling, mood trend insights, premium tier + RevenueCat integration, and the Comfort Library — its content strategy (tone, authorship, format) should be worked out during Phase 2 so it's ready to build here.

**Phase 4 — Depth (ongoing)**
Personalized comfort matching, community events, possible multi-baby profiles.

Suggested sequencing principle: **ship Night Presence alone first**, even before Bright Side. It's your true differentiator, it's technically the riskiest (get the visualization and ephemeral-presence architecture right early), and it validates the core emotional hypothesis before you invest in community moderation infrastructure.

---

## 16. What Makes Noorie Genuinely Unique

- **Presence without profile.** Nearly every "connection" feature in existing apps (Peanut, mum forums, Facebook groups) is built around identity, matching, and browsing people. Noorie's core loop requires *no* browsing, matching, or profile-viewing at all — that's rare and hard to copy.
- **Ephemeral by design.** Presence data disappearing after ~90 seconds isn't just a privacy choice, it's emotionally honest — it mirrors the actual experience of a night feed: a brief, passing companionship, not a permanent social graph.
- **Organized by feeling, not by topic.** The Comfort Library's feeling-based taxonomy (overwhelmed, touched-out, grieving-old-me) is something no tracker or advice app does — most content apps organize by subject matter, which assumes she knows what she needs. You're designing for a state, not a search query.
- **A brand that doesn't perform positivity.** "A little light for long nights" acknowledges the night is long and hard — it doesn't pretend everything's fine. That emotional honesty, paired with genuine warmth, is a tone very few apps in this category get right (most oscillate between clinical and saccharine).
- **No faces, only light.** Every identity in the app is a star icon, never a photo — no profile pictures anywhere, no appearance-based comparison. It reinforces the brand metaphor at the identity level, not just visually: she isn't a face to be judged, she's a light among other lights.
- **No advice, enforced structurally, not just as a value statement.** Bright Side's "no advice" rule is backed by actual product decisions (no comment threading that invites debate, no "tips" content type) — not just community guidelines nobody reads.

---

*Where I'd push back most, if you want one thing to reconsider: drop the real-time "awake count" number, and resist adding any tracking feature even in v2 — those are the two decisions most likely to quietly turn Noorie into "just another parenting app" if left unchecked.*
