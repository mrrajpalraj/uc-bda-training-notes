# UC Training Portal - Design Plan

## Audience / Purpose
**Who:** Urban Company city managers, BDS (Business Development Specialists), CMs (Cluster Managers), Trainers, and onboarding teams
**Purpose:** A single authoritative reference for the complete partner onboarding lifecycle — from lead sourcing through STT certification. Readers should be able to:
- Look up any process step, metric threshold, or policy in < 10 seconds
- Understand the end-to-end flow and handoffs between roles
- Train new team members using this as the canonical source

---

## Short Design Directions (Brainstorm)

### Direction 1: "Operations Control Room" — Dark, data-dense, mission-control aesthetic
- **Color:** Deep charcoal `#0D1117`, `#161B22`, accent `#58A6FF` (telemetry blue), `#F78166` (alert orange), `#3FB950` (go green), `#D29922` (warning amber)
- **Type:** Display — `JetBrains Mono` (technical, monospace for numbers/codes); Body — `IBM Plex Sans` (clean, legible at density)
- **Layout:** Single-page dashboard with collapsible "panels" — each major process (Sourcing, Screening, Training, Shadowing, STT, Commission) is a panel. Left rail = persistent nav (mission log). Right rail = live "KPI telemetry" (85% GR threshold, strike counts, block limits).
- **Signature:** A live "pipeline flow" animation — particles moving through the 9 sourcing channels → screening → training → shadow → STT → live, with real-time counters.

### Direction 2: "Field Operations Manual" — Clean, paper-like, high-contrast, reference-first
- **Color:** Warm paper `#FDFBF7`, ink `#1A1A2E`, accent `#C41E3A` (UC red), `#0066CC` (process blue), `#2D7D32` (success green), `#E65100` (warning)
- **Type:** Display — `Fraunces` (editorial, distinctive serif for section heads); Body — `Inter` (modern, excellent readability); Mono — `JetBrains Mono` for codes/amounts
- **Layout:** Vertical scroll with sticky chapter navigator. Each major process = a "chapter" with numbered sections, marginal glosses for key terms (PID, PR, STT, GR, POW). Side margin holds quick-reference cards (commission slabs, EMI, down-payment).
- **Signature:** A "process spine" — a thin vertical line running the full height with milestone markers that highlight on scroll (scroll-spy), showing where you are in the lifecycle.

### Direction 3: "Partner Journey Map" — Visual, narrative, card-based, mobile-friendly
- **Color:** Light `#FAFAFA`, dark `#0F172A`, UC brand `#FF3B30` (primary), `#34C759` (success), `#FF9F0A` (progress), `#5856D6` (training), `#FF2D92` (quality)
- **Type:** Display — `Plus Jakarta Sans` (friendly, geometric); Body — `DM Sans` (warm, readable); UI — `SF Pro`/`system-ui` for controls
- **Layout:** Horizontal swipe cards on desktop (scroll-snap), vertical stack on mobile. Each card = one lifecycle stage with illustration, key metrics, and "tap to expand" detail. Bottom bar = persistent "Quick Lookup" (search + filter).
- **Signature:** An illustrated partner avatar that progresses visually through the journey (fresh lead → screened → training → shadowing → STT → live partner), with micro-animations at each transition.

---

## Relative Uniqueness Review

| Direction | Default-pattern Risks | Revisions Made |
|-----------|----------------------|----------------|
| 1 | "Dashboard" defaults to generic admin panels with cards/tables | **Revised:** Make it a *narrative* control room — panels tell the story in sequence, not parallel widgets. The "pipeline flow" is the hero, not a sidebar chart. |
| 2 | "Manual" defaults to dense PDF-like text walls | **Revised:** Marginal gloss system + process spine make it scannable. Each chapter has a "decision card" summarizing the go/no-go gate. Not a wall of text. |
| 3 | "Journey map" defaults to marketing fluff | **Revised:** Every card leads with hard thresholds (₹ amounts, % targets, day counts). Illustrations are functional (showing kit contents, POW photo requirements), not decorative. |

**Selected Direction: 2 — Field Operations Manual** with Direction 1's telemetry spine.
**Why:** The content is procedural, reference-heavy, and used by operators who need precision. A manual metaphor with a live "process spine" (borrowed from Direction 1) gives both scannability and spatial orientation. The marginal gloss system directly serves the 30+ acronyms/terms in the source material.

---

## Hero / Above-the-Fold Strategy

**Opening Element:** A full-width "Process Spine" — a vertical timeline anchored left, showing the 11 canonical lead states in order:
`Lead Created → Scheduled → Screening Qualified → PR Done → Profile Complete → Training Scheduled → In Training → Training Passed → Shadowing → STT → Live`

Each node shows: state name, mandatory gate (e.g., "PR ₹1,500"), typical duration. The spine is interactive — clicking a node jumps to that chapter. Current user's scroll position highlights the active node.

**Supporting Copy:** One-sentence mission statement: *"Every partner on Urban Company passes through these 11 gates. This manual defines each gate, its threshold, and who owns it."*

**Visual Treatment:** Paper texture background (subtle), UC red accent line for the spine, Fraunces display type for "UC Partner Onboarding Operations Manual", Inter body for the mission statement.

---

## Information Architecture & Page Topology

### Global Structure
```
<header>          // Sticky: Logo + Title + Search
<nav class="chapter-nav">  // Sticky left rail: 8 chapters + Quick Reference
<main>
  <section id="spine">      // Process spine (always visible on desktop, collapsible mobile)
  <article id="ch-sourcing">     // Chapter 1: 9 Sourcing Channels
  <article id="ch-screening">    // Chapter 2: Screening & Documentation
  <article id="ch-finance">      // Chapter 3: PR, Down Payment, Kit, EMI
  <article id="ch-training">     // Chapter 4: Training (4-day/3-day), Modules, Videos
  <article id="ch-shadowing">    // Chapter 5: Shadowing (5 jobs), Mentor Assignment
  <article id="ch-stt">          // Chapter 6: STT Evaluation & Go-Live
  <article id="ch-commission">   // Chapter 7: Commission Slabs, Surge, Earnings
  <article id="ch-quality">      // Chapter 8: PSP Metrics, Strikes, Blocks, RT
  <aside id="quick-ref">         // Right rail (desktop): Commission table, EMI calc, State definitions
</main>
<footer>          // Version, last updated, contact
```

### Chapter Template (repeated for consistency)
```
<article class="chapter">
  <header class="chapter-head">
    <span class="chap-num">01</span>
    <h2>Chapter Title</h2>
    <p class="chap-purpose">One-line: what this chapter decides</p>
  </header>
  <div class="chapter-body">
    <section class="gate-card">           // The go/no-go decision for this phase
    <section class="process-steps">       // Numbered steps with marginal glosses
    <section class="thresholds">          // Hard numbers in a styled table
    <section class="handoff">             // Who hands off to whom, with what artifacts
    <section class="faq">                 // 3-5 common questions from recordings
  </div>
  <footer class="chapter-nav-links">      // Prev / Next chapter
</article>
```

### Marginal Gloss System
Right margin (desktop) / inline expandable (mobile) for terms:
- **PID** — Provider ID (auto-generated unique key)
- **PR** — Partner Registration fee (₹1,500)
- **GR** — Gross Request (delivery target)
- **POW** — Proof of Work (before/after photos)
- **STT** — Skill/Technical Test
- **RT** — Re-Training (auto-batched)
- **UCM** — Urban Company Master (referral tier)
- **PSP** — Partner Service Provider (ranking: Diamond/Gold/Silver/Bronze)
- **LMS** — Learning Management System
- **NACH** — National Automated Clearing House (loan mandate)

---

## Navigation Strategy
- **Desktop:** Sticky left rail (chapter list) + sticky right rail (quick reference). Chapter rail highlights active chapter via scroll-spy on the process spine.
- **Mobile:** Bottom sheet drawer for chapters (tap hamburger). Process spine collapses to a horizontal stepper at top. Quick reference moves to a modal "🔍 Quick Lookup" sheet.
- **Keyboard:** `←`/`→` = prev/next chapter; `/` = focus search; `Esc` = close drawers.

---

## Chapter Content Design

### Chapter 1: Sourcing Channels (9 Channels)
| Content Shape | Chapter Layout | Presentation | Typography |
|---------------|----------------|--------------|------------|
| 9 distinct channels, each with mechanism, owner, conversion note | Gate card → 9-channel grid → thresholds table | Channel cards: icon + name + 1-line mechanism + conversion tip. Hover/tap expands to full detail. | Channel names in Fraunces; mechanism in Inter; conversion % in JetBrains Mono (right-aligned) |

**Gate Card:** "All leads enter here. No lead advances without a PID and source tag."

**Thresholds Table:**
| Channel | Owner | Target/Month | Cooling Period |
|---------|-------|--------------|----------------|
| LMS Reference | BDS | 3 referrals/partner | — |
| UCM Referral | UCM | — | — |
| Cross-Category | BDS | — | — |
| Reactivation | BDS | — | — |
| Organic | — | — | — |
| Third-Party | Central | — | — |
| Screening Fail | BDS | — | 1 month |
| Friends & Family | BDS | — | — |
| On-Ground | BDS | — | — |

---

### Chapter 2: Screening & Documentation
| Content Shape | Chapter Layout | Presentation | Typography |
|---------------|----------------|--------------|------------|
| Sequential steps, document checklist, mode definitions | Gate card → Stepper (7 steps) → Doc checklist table → Mode cards | Stepper with marginal gloss for each term. Doc checklist: ✓/✗ icons. Mode cards: Online Office / Online Outside / Offline F2F. | Step numbers in Fraunces; body in Inter; amounts/codes in JetBrains Mono |

**Gate Card:** "Screening Qualified = PID generated + PR ₹1,500 paid + Aadhaar/PAN verified + Category corrected (Tier-2 → PCS/I3)."

**Thresholds:**
- PR Deposit: ₹1,500 (non-negotiable, before training slot)
- Aadhaar: Must have active OTP-linked mobile
- PAN: Name + DOB must match Aadhaar exactly
- Current Address: Must be within operating city (video-verified)

---

### Chapter 3: Finance — PR, Down Payment, Kit, EMI
| Content Shape | Chapter Layout | Presentation | Typography |
|---------------|----------------|--------------|------------|
| Tiered pricing, formulas, wallet mechanics | Gate card → Tier tables → EMI calculator widget → EasyOrder explainer | Two-column tables (UCM vs Non-UCM). EMI widget: input job count → shows monthly deduction. EasyOrder: flow diagram (job close → inventory count → 3-5 day trigger → auto-order). | All ₹ amounts in JetBrains Mono. Tables: Fraunces headers, Inter body. |

**Gate Card:** "Kit ships only after down payment clears. EMI deducts ₹72–73/job from earnings. Partner takes home ~65% gross during repayment."

**Thresholds Table:**
| Tier | Down Payment | Kit Cost | Tenure | EMI/Job | Monthly EMI (est.) |
|------|-------------|----------|--------|---------|-------------------|
| UCM | ₹3,500 | ₹14,000–15,000 | 3 mo | ₹72–73 | ~₹4,000–5,000 |
| Non-UCM | ₹7,500 | ₹14,000–15,000 | 3 mo | ₹72–73 | ~₹4,000–5,000 |

**EasyOrder:** 11% of job earnings → wallet → auto-reorder at 3–5 day supply.

---

### Chapter 4: Training (Offline 4-day / Online 3-day)
| Content Shape | Chapter Layout | Presentation | Typography |
|---------------|----------------|--------------|------------|
| Day-by-day agenda, module pass rules, video questionnaire, NACH form | Gate card → Day accordions → Module table → NACH checklist → Video Q&A | Day accordions expand to show sessions. Module table: Module | Pass Criteria | Owner. NACH: 9 signatures / 3 columns visual. Video: 8 modules with practical demo requirements. | Day headers in Fraunces. Module names in Inter. Pass/fail in color (green/red). |

**Gate Card:** "Training Pass = All modules passed + Training Center videos (8) completed + NACH submitted. Only then → Mentor assignment."

**Thresholds:**
- Offline: 4 days | Online: 3 days
- Attire: White shirt + black trousers (mandatory)
- NACH: 9 signatures across 3 columns — complete BEFORE batch start
- Training Center Videos: 8 modules, must complete by batch end (6 PM last day)

---

### Chapter 5: Shadowing (5 Jobs) & Mentor Assignment
| Content Shape | Chapter Layout | Presentation | Typography |
|---------------|----------------|--------------|------------|
| Mentor-mentee matching rules, 5-job sequence, WhatsApp flow, incentives | Gate card → Matching rules → 5-job tracker → Mentor incentive card | Matching: Same hub mandatory (else switch). 5-job tracker: visual stepper 1→5 with STT gate at end. Incentive card: ₹5,000 split (₹2k on live + ₹3k at 10×5★). | Stepper numbers in Fraunches. Amounts in JetBrains Mono. |

**Gate Card:** "Mentor assigned ONLY after Training Pass + Training Center videos done. 5 shadow jobs → STT. Mentor & mentee must share hub."

**Thresholds:**
- 5 shadow jobs mandatory
- 3 of 5 must pass STT criteria
- Mentor incentive: ₹5,000 (₹2,000 on mentee live + ₹3,000 at 10 five-star ratings)
- Mentee earns during shadowing (paid to mentor)

---

### Chapter 6: STT Evaluation & Go-Live
| Content Shape | Chapter Layout | Presentation | Typography |
|---------------|----------------|--------------|------------|
| STT criteria, same-day result, down payment (final), ID live timeline | Gate card → STT rubric → Result flow → Go-live checklist | STT rubric: 4-5 questions (chemical qty, 10 good practices, customer comms, stain ID). Result: same day. Down payment: UCM ₹3,500 / Non-UCM ₹7,500. Kit arrives 5 days → ID live. | Rubric items in Inter. Amounts in JetBrains Mono. |

**Gate Card:** "STT Pass = 3/5 shadow jobs passed + STT questions cleared. Then final down payment → Kit order → 5 days → ID Live."

**Thresholds:**
- STT Questions: Chemical usage (25ml), 10 good practices, customer permission flow, stain identification
- Result: Same day
- Kit delivery: 5 days post down payment
- Block limit: City must avoid double-digit blocked partners

---

### Chapter 7: Commission Structure & Earnings
| Content Shape | Chapter Layout | Presentation | Typography |
|---------------|----------------|--------------|------------|
| Slab table, surge rules, earnings projection by job volume, wallet split | Gate card → Slab table → Surge card → Earnings projector → Wallet split | Slab table: 4 tiers. Surge: 50/50 split partner/company (winter 8-9 AM). Earnings projector: slider for jobs/month → projected earnings. Wallet: Commission wallet + EasyOrder wallet (11%). | Slab headers in Fraunces. ₹ in JetBrains Mono. Projector: live calculation. |

**Gate Card:** "Commission is per-job, tiered by booking value. Surge applies to peak slots. 11% → EasyOrder wallet. Partner nets ~65% during EMI phase."

**Slabs:**
| Booking Value | Commission |
|---------------|------------|
| ₹0–750 | 16% |
| ₹751–1,000 | 21% |
| ₹1,001–1,500 | 24% |
| > ₹1,500 | 25% |

**Surge:** Winter 8–9 AM slot → 50/50 partner:company split.

**Earnings Projection:**
| Jobs/Month | Earnings Range |
|------------|----------------|
| 10–20 | ₹5,000–10,000 |
| 30–40 | ₹15,000–20,000 |
| 50–60 | ₹25,000–30,000 |
| 60+ | ₹30,000+ |

---

### Chapter 8: Quality — PSP Metrics, Strikes, Blocks, RT
| Content Shape | Chapter Layout | Presentation | Typography |
|---------------|----------------|--------------|------------|
| Metric definitions, strike progression, block triggers, RT auto-batch, POW mandate | Gate card → Metric dashboard → Strike ladder → Block rules → RT flow → POW card | Metric cards: Rating, Cancellation, SOP, Calendar. Strike ladder: visual steps (Strike 1→2→3 → Archive). Block: double-digit = supply risk. RT: auto-batch → attendance mandatory. POW: before/after per fixture. | Metric names in Fraunces. Thresholds in JetBrains Mono. Strike steps in Fraunches with color coding. |

**Gate Card:** "85% GR delivery floor. Strike → RT → Archive. POW (before/after photos) mandatory per fixture — prevents false refunds."

**Thresholds:**
- GR Delivery: ≥ 85% (hard floor, escalation below)
- Rating: Bronze ≥ 4.6 | Silver/Gold/Diamond higher
- Cancellation: Must maintain calendar marking
- SOP Compliance: POW upload mandatory (WC, basin, shower)
- Block Limit: No double-digit blocked partners per city
- RT: Auto-batched — manager must ensure attendance to unblock

---

## Design Contract (Tokens, Typography, Grid, Motion)

### Color Tokens (CSS Custom Properties)
```css
:root {
  /* Paper & Ink */
  --paper: #FDFBF7;
  --paper-dark: #F5F0E8;
  --ink: #1A1A2E;
  --ink-muted: #4A4A5A;
  --ink-light: #6B6B7A;

  /* UC Brand */
  --uc-red: #C41E3A;
  --uc-red-light: #E84D5A;
  --uc-red-dark: #8B1528;

  /* Process Colors */
  --process-blue: #0066CC;
  --success-green: #2D7D32;
  --warning-amber: #E65100;
  --info-gray: #5C5C6C;

  /* State Colors (for spine nodes) */
  --state-pending: #9CA3AF;
  --state-active: #0066CC;
  --state-complete: #2D7D32;
  --state-blocked: #C41E3A;

  /* UI */
  --border: #E5DFD6;
  --border-strong: #D4C9BB;
  --shadow-soft: rgba(26,26,46,0.08);
  --shadow-medium: rgba(26,26,46,0.12);
  --shadow-strong: rgba(26,26,46,0.18);

  /* Reduced Motion / Transparency */
  --transition-fast: 120ms ease-out;
  --transition-base: 200ms ease-out;
  --transition-slow: 350ms ease-out;
}
@media (prefers-reduced-motion: reduce) {
  :root { --transition-fast: 0ms; --transition-base: 0ms; --transition-slow: 0ms; }
}
@media (prefers-reduced-transparency: reduce) {
  :root { --paper: #FFFFFF; --paper-dark: #F5F5F5; }
}
@media (prefers-contrast: more) {
  :root { --ink: #000000; --border: #999999; --uc-red: #8B0000; }
}
```

### Typography Roles
```css
:root {
  --font-display: 'Fraunces', 'Georgia', serif;
  --font-body: 'Inter', 'system-ui', sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;
  --font-ui: 'Inter', 'system-ui', sans-serif;

  /* Scale */
  --text-xs: 0.7rem;    /* 11.2px */
  --text-sm: 0.8125rem; /* 13px */
  --text-base: 0.9375rem; /* 15px */
  --text-lg: 1.125rem;  /* 18px */
  --text-xl: 1.375rem;  /* 22px */
  --text-2xl: 1.75rem;  /* 28px */
  --text-3xl: 2.375rem; /* 38px */
  --text-4xl: 3.25rem;  /* 52px */

  /* Leading */
  --leading-tight: 1.1;
  --leading-snug: 1.35;
  --leading-normal: 1.6;
  --leading-relaxed: 1.8;

  /* Tracking */
  --tracking-tight: -0.02em;
  --tracking-normal: 0;
  --tracking-wide: 0.02em;
}
```

### Grid & Width Slots
```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 24px;
  --space-6: 32px;
  --space-8: 48px;
  --space-10: 64px;
  --space-12: 96px;

  --width-content: 720px;    /* Article prose */
  --width-wide: 1040px;      /* Tables, wide cards */
  --width-full: 100%;        /* Spine, hero */
  --sidebar-width: 280px;    /* Chapter nav */
  --quickref-width: 320px;   /* Right rail */
  --gutter: 32px;
}
```

### Layout (Desktop ≥ 1024px)
```
|<-- sidebar (280px) -->|<-- gutter (32px) -->|<-- main (flex-1, max 1040px) -->|<-- gutter (32px) -->|<-- quickref (320px) -->|
```
- Main content centered at `--width-content` for prose, `--width-wide` for tables
- Process spine fixed left in main area (top 120px), 24px wide track
- Chapter rail: position: sticky; top: 100px
- Quick ref: position: sticky; top: 100px; align-self: start

### Layout (Tablet 768–1023px)
- Sidebar collapses to hamburger drawer
- Quick ref moves to bottom sheet (tap "🔍 Quick Lookup")
- Process spine becomes horizontal stepper at top of main

### Layout (Mobile < 768px)
- Single column
- Chapter nav: bottom sheet drawer
- Process spine: horizontal scroll-snap stepper (tap to jump)
- Quick ref: modal sheet
- Tables: horizontal scroll with shadow fade indicator

---

## Motion Strategy (Restrained, Purposeful)
| Motion | Purpose | Spec |
|--------|---------|------|
| Spine node highlight on scroll | Spatial orientation | `transition: background-color var(--transition-fast), transform var(--transition-fast);` |
| Chapter rail active indicator | Wayfinding | Slide indicator bar (height 3px) between items |
| Gate card expand (mobile) | Progressive disclosure | `max-height` + `opacity` spring (damping 1.0, response 0.3) |
| Table row hover | Affordance | `background: var(--paper-dark)` instant |
| Search results dropdown | Feedback | Fade + slide down (120ms) |
| **No** parallax, **no** auto-animations, **no** looping | Respect reduced-motion | All motion behind `@media (prefers-reduced-motion: no-preference)` |

---

## Accessibility Checklist
- [ ] Semantic HTML: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`
- [ ] Heading hierarchy: h1 (page title) → h2 (chapters) → h3 (sections) → h4 (sub-sections)
- [ ] Color contrast: All text ≥ 4.5:1 (AA) / 7:1 (AAA for body)
- [ ] Focus visible: `outline: 2px solid var(--uc-red); outline-offset: 2px;`
- [ ] Skip link: "Skip to main content" as first focusable element
- [ ] ARIA: `aria-current="page"` on active chapter; `aria-expanded` on drawers; `role="tablist"` on spine stepper
- [ ] Reduced motion: All transitions disabled via media query
- [ ] Reduced transparency: Solid backgrounds via media query
- [ ] High contrast: Enhanced borders/colors via media query
- [ ] Keyboard: All interactive elements reachable; `Esc` closes drawers; arrow keys navigate spine stepper

---

## Anti-Template Self-Check
- [ ] No generic "card grid with icons" — every card has a unique content shape (stepper, table, calculator, rubric)
- [ ] No decorative illustrations — only functional diagrams (EasyOrder flow, NACH signature map, STT rubric)
- [ ] No placeholder lorem ipsum — every word from source recordings
- [ ] No arbitrary numbering — only where sequence carries meaning (lead states, training days, shadow jobs, strike steps)
- [ ] Marginal glosses are functional definitions, not tooltips
- [ ] Process spine is the structural backbone, not a decoration
- [ ] Color encodes state (pending/active/complete/blocked), not decoration

---

## Checklist (Pre-Flight)
- [ ] All 8 chapters have: Gate card, Process steps, Thresholds table, Handoff, FAQ
- [ ] All 30+ glossary terms defined in marginal system
- [ ] All ₹ amounts in JetBrains Mono, right-aligned in tables
- [ ] Process spine has 11 nodes matching source lead states
- [ ] EMI calculator widget functional (JS)
- [ ] Earnings projector widget functional (JS)
- [ ] Search indexes all chapter content
- [ ] Mobile drawers work with keyboard + touch
- [ ] Print stylesheet hides nav/drawers, shows full content
- [ ] Version/date in footer
- [ ] No external dependencies (fonts self-hosted or system fallback)
- [ ] Single-file HTML with inline CSS/JS