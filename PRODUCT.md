# Product

## Register

brand

## Users
Friends and acquaintances of the Cognitra owner, receiving a shared link cold — no prior context. They open it on a phone or laptop, in a casual moment (a chat link, not a sales meeting). The job to be done: understand, in seconds, "if I brought Cognitra a client at price X, what would I personally earn," and decide whether that's interesting enough to reply or ask more.

## Product Purpose
A single-page, dependency-free interactive calculator that demonstrates Cognitra's commission model for referring/selling websites. It exists to be forwarded widely to gauge interest from non-technical friends in becoming informal sales partners. Success = a cold recipient understands the payout curve and sees their own number within ~5 seconds, with no sense that the page was built for someone else.

## Brand Personality
Calm, artisanal, precise. Quiet confidence — the interface should feel like careful craft, not a pitch deck. Restraint over spectacle.

## Anti-references
- Generic AI/SaaS landing page: cream/parchment background, purple gradients, a tiny tracked eyebrow above every section, hero-metric-with-gradient-text clichés.
- Toy-like maximalist claymorphism: bright saturated 3D blobs, bouncy Duolingo-style shapes. Clay should read as a restrained material (soft dual-tone shadow, subtle depth) applied to a minimal layout, not a colorful toy skin.

## Design Principles
1. Precision over decoration — every soft shadow or shape must read as deliberate craft, not a default template choice.
2. Instant clarity for a cold reader — no prior context is assumed; the personal commission number is the hero and must be legible at a glance.
3. Quiet confidence — claymorphism as restrained material (shadow-driven depth), never loud or playful-to-a-fault.
4. Universal framing — copy addresses "you" in general; nothing implies the page was built for one named recipient.
5. Both appearance modes are first-class — dark and light via `prefers-color-scheme` must each feel intentional, not like a mechanical inversion.

## Accessibility & Inclusion
WCAG AA contrast (body text ≥4.5:1 against background in both light and dark modes). Full keyboard operability for the new preset buttons (focus-visible states). Respect `prefers-reduced-motion` (already used for the number count-up; extend to any new transitions). Existing chart `aria-label` describing the curve shape should be preserved/updated to match new copy.
