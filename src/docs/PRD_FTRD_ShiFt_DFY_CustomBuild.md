# ShiFt DFY Custom System Build — Landing Page PRD + FTRD
**Version:** 1.0  
**Date:** 2026-06-17  
**Author:** ShiFt NeuralOS Platform Team  
**Stack:** React 18 · Vite · Tailwind CSS · JSX · React Router v6  
**Route:** `/DFYCustomBuild`  
**Navbar:** Convert (default) — no product-specific override needed  

---

## TABLE OF CONTENTS

1. [Product Overview](#1-product-overview)
2. [Strategic Positioning](#2-strategic-positioning)
3. [Page Architecture & Sections](#3-page-architecture--sections)
4. [Section-by-Section FTRD](#4-section-by-section-ftrd)
5. [Interactive Components](#5-interactive-components)
6. [Copy & Messaging](#6-copy--messaging)
7. [Design Tokens & Styling](#7-design-tokens--styling)
8. [File Structure](#8-file-structure)
9. [Routing & App Integration](#9-routing--app-integration)
10. [SEO & Meta](#10-seo--meta)
11. [Conversion Strategy](#11-conversion-strategy)

---

## 1. PRODUCT OVERVIEW

### 1.1 What Is the DFY Custom System Build?

The **ShiFt DFY (Done-For-You) Custom System Build** is a premium, white-glove service where ShiFt's team designs, builds, and deploys a fully bespoke AI revenue system combining **ShiFt Attract** (lead generation) and **ShiFt Convert** (lead conversion) — configured specifically to a single client's business requirements, existing tech stack, target market, and revenue goals.

This is **not a packaged SaaS plan**. This is a custom engineering and implementation engagement.

### 1.2 Target Audience (ICP)

| Attribute | Profile |
|---|---|
| Revenue | $7M–$25M+ annually |
| Operation Type | Multi-location, multi-crew, enterprise-grade roofing operations |
| Pain | Standard software doesn't fit their workflow / scale / complexity |
| Decision Maker | Owner, COO, VP of Sales, or Revenue Leader |
| Budget Signal | Already spending $5K–$20K/mo on marketing/software with poor ROI |
| Motivation | Wants exclusivity, a system no competitor has, and measurable revenue attribution |

### 1.3 Core Value Proposition

> "We don't sell you software. We build your unfair advantage — a custom AI revenue system designed around your specific business, your leads, and your market. No templates. No generic playbooks. Just a system engineered to make your company win."

### 1.4 Pricing Signal (Page Should Communicate)

- Investment: **$25,000–$75,000+** one-time build fee (scoped per discovery)
- Monthly operation: Negotiated retainer post-build (typically $5K–$15K/mo)
- Timeline: **45–90 days** from signed agreement to go-live
- Exclusivity: **Exclusive per market** — one build per major metro area

---

## 2. STRATEGIC POSITIONING

### 2.1 Competitive Differentiation

| Standard Plans (ACTIVATE / AMPLIFY / DOMINATE) | DFY Custom Build |
|---|---|
| Fixed feature set | Built to spec — your requirements |
| Shared playbooks | Proprietary system for your market |
| Self-serve onboarding | Dedicated build team + project manager |
| 7-day go-live | 45–90 day full custom deployment |
| 1–3 market exclusivity | True exclusivity — 1 client per metro |
| Monthly subscription | One-time build fee + operating retainer |
| AI trained on general roofing | AI trained on YOUR leads, YOUR data, YOUR sales voice |

### 2.2 Emotional Positioning

The DFY page must communicate **prestige, exclusivity, and partnership** — not sales software. The language should feel like a high-end consulting engagement, not a SaaS sign-up. Prospects should feel:

- **Seen**: "They understand my complexity."
- **Confident**: "This team can actually build something that fits us."
- **Exclusive**: "This isn't for everyone — I want to be one of the few."
- **Urgent**: "Market exclusivity means if a competitor gets this first, I've lost my window."

---

## 3. PAGE ARCHITECTURE & SECTIONS

### 3.1 Page Route

```
/DFYCustomBuild
```

### 3.2 Section Order

```
1.  Hero                      — Exclusivity hook + CTA
2.  Who This Is For           — ICP qualification section
3.  What Gets Built           — The full deliverable breakdown (Attract + Convert)
4.  The Build Process         — 5-phase engagement timeline
5.  Custom Configuration      — What gets tailored for your business
6.  The Technology Stack      — Technical credibility for sophisticated buyers
7.  Case Study / Proof        — Enterprise-tier social proof
8.  Investment & Exclusivity  — Pricing signal + scarcity
9.  FAQ                       — 6 objection-handling questions
10. Application CTA           — Gate with application form (not a calendly link)
```

### 3.3 Page Behavior

- **No standard nav CTA override** — use existing Convert Navbar
- **Sticky side progress indicator** on desktop (dots showing scroll progress through sections)
- **No scrolljack** — standard scroll behavior
- **Dark background throughout** (`#070820` / `#0D0F33` alternating sections)
- Page does **not** show pricing in fixed packages — instead shows investment range and "scoped per discovery"

---

## 4. SECTION-BY-SECTION FTRD

---

### 4.1 HERO SECTION

**File:** `components/dfy/DFYHero.jsx`

#### Layout
- Full viewport height minimum (`min-h-screen`)
- Centered content column, max-width 900px
- Background: `#070820` with dual radial glow — gold top-left, coral bottom-right

#### Elements (top to bottom)

**Exclusivity Badge**
```
[gold dot pulse] · ACCEPTING 3 NEW CUSTOM BUILDS IN Q3 2026
```
- Font: JetBrains Mono, 11px, uppercase, 0.2em spacing
- Color: `#FFD700`
- Dot: pulsing gold with `box-shadow: 0 0 8px #FFD700`
- Container: `border: 1px solid rgba(255,215,0,0.2)`, glass card, inline-flex

**H1 Headline**
```
Your Business Is Too Complex for Off-the-Shelf AI.
So We Build Yours From Scratch.
```
- Font: Montserrat Alternates, `clamp(2.5rem, 6vw, 4rem)`, weight 900
- Color: white
- "From Scratch" in gold-to-orange gradient text

**Subheadline**
```
ShiFt DFY is a custom engineering engagement where we design, build, 
and deploy a complete AI revenue system — Attract AND Convert — 
configured specifically around your operations, your market, 
and your revenue targets. Nothing off the shelf. Nothing generic.
```
- Font: DM Sans, 1.125rem, weight 400
- Color: `rgba(255,255,255,0.7)`
- Max-width: 680px, centered

**Two CTAs (horizontal row)**
1. Primary: `Apply for a Custom Build →` 
   - Style: gradient (`#F54A48` → `#FA982F`)
   - Size: large (py-4 px-8)
   - Scrolls to Application CTA section (`#apply`)
   - Framer Motion hover scale 1.02
2. Secondary: `See What Gets Built ↓`
   - Style: outline, white border, white text
   - Scrolls to "What Gets Built" section (`#deliverables`)

**Trust Signal Strip (below CTAs)**
```
[ 🏗 Custom Engineered ] [ 🔒 1 Build Per Market ] [ ⏱ 45–90 Day Deployment ] [ 🧠 AI Trained on YOUR Data ]
```
- Font: JetBrains Mono, 10px, uppercase
- Color: `rgba(255,255,255,0.5)`
- Separator: `·`
- Horizontal row, centered, flexwrap on mobile

---

### 4.2 WHO THIS IS FOR (QUALIFICATION SECTION)

**File:** `components/dfy/DFYQualification.jsx`

#### Layout
- Section label (mono): "IS THIS YOU?"
- H2: "This Build Is **Not For Everyone**"
- Body: "ShiFt DFY is an exclusive engagement for roofing operations that have outgrown generic software."
- Two columns: **"Built For"** (✓ green) | **"Not a Fit"** (✗ muted red)
- Alternating background: `#0D0F33`

#### "Built For" Column (left, ✓ green `#48BB78`)

1. $5M+ annual revenue operations
2. Multi-location or multi-crew complexity
3. Existing CRM/tech stack that needs deep integration
4. Brands with unique sales process or qualification criteria
5. Markets where being first to deploy AI is a strategic advantage
6. Companies spending $5K+/mo on marketing with unclear ROI
7. Leadership teams who want full ownership of their system design

#### "Not a Fit" Column (right, ✗ muted `rgba(245,74,72,0.6)`)

1. Contractors under $3M revenue (→ ACTIVATE plan)
2. Looking for a quick plug-and-play setup
3. Not yet tracking leads in a CRM
4. Not willing to invest 45–90 days in the build process
5. Need results in under 2 weeks

**Bottom CTA link:** "Not sure which tier is right for you? → Compare all plans" → `/RevenueEnginePlans`

---

### 4.3 WHAT GETS BUILT ("THE DELIVERABLES")

**File:** `components/dfy/DFYDeliverables.jsx`  
**Anchor:** `id="deliverables"`

#### Layout
- Section label: "THE DELIVERABLES"
- H2: "A Complete AI Revenue System. **Built for You.**"
- Body: "Every DFY build includes the full ShiFt stack — both Attract and Convert — engineered to your specifications."
- Two large product delivery cards side-by-side (stacked on mobile)

#### Card 1: ShiFt Attract (Custom Build)
- Top accent bar: orange gradient
- Icon: 🧲
- Title: "Custom ShiFt Attract"
- Subtitle: "Pipeline Generation System"
- Bullet list (8 items):
  1. Custom AI campaign architecture for YOUR market and weather patterns
  2. Google Business Profile optimization + local SEO build-out
  3. Paid search + LSA campaign setup (Google Ads, Meta)
  4. Storm data integration — hyper-local targeting triggered by weather events
  5. Custom lead scoring criteria based on your avg ticket and ICP
  6. Multi-channel outreach sequences (email, SMS, retargeting)
  7. Audience segment builds from your past customer data
  8. Attribution model setup — know which dollar of ad spend produces which job

#### Card 2: ShiFt Convert (Custom Build)
- Top accent bar: coral gradient
- Icon: 🎯
- Title: "Custom ShiFt Convert"
- Subtitle: "Lead Conversion Engine"
- Bullet list (8 items):
  1. AI conversation flows trained on YOUR sales scripts and objection patterns
  2. Custom qualification logic for your job types (residential, commercial, storm, etc.)
  3. CRM integration — direct to your platform (HubSpot, JobNimbus, AccuLynx, GHL, Salesforce, custom)
  4. Calendar sync + custom booking rules (crew availability, territory, job type)
  5. After-hours AI with your brand voice and escalation protocols
  6. Custom follow-up sequences (email + SMS) with your tone and timing
  7. Lead score model tuned to your historical close data
  8. Revenue attribution dashboard configured to your KPIs

#### Below cards: "Plus the Build Itself"
- Three horizontal items (glass card strip):
  1. 📋 **Discovery & Strategy** — Deep-dive into your business before we write a line of code
  2. 🏗 **Custom Engineering** — System architecture, integrations, and AI training
  3. 🚀 **Launch & Handoff** — Full deployment, team training, and operating documentation

---

### 4.4 THE BUILD PROCESS

**File:** `components/dfy/DFYProcess.jsx`

#### Layout
- Section label: "THE PROCESS"
- H2: "**Five Phases.** One Custom System."
- Alternating background: `#0D0F33`
- Vertical timeline layout (desktop: left-aligned timeline with alternating cards; mobile: stacked)
- Phase connector line: gradient, vertical, `2px` width

#### Phase Cards (5)

**Phase 1 — Discovery & Requirements (Week 1–2)**
- Icon: 🔍
- Badge color: gold `#FFD700`
- Content:
  - Revenue and lead data audit
  - CRM + tech stack inventory
  - Sales process mapping and objection library
  - Market and competitor analysis
  - Custom KPI and success metric definition
  - Signed scope of work and build agreement

**Phase 2 — Architecture & Design (Week 2–3)**
- Icon: 🏗
- Badge color: coral `#F54A48`
- Content:
  - AI conversation flow design (custom to your brand voice)
  - Lead scoring model design (custom to your ICP)
  - Integration architecture diagram
  - Campaign strategy and channel plan
  - Attract targeting framework with weather + storm triggers
  - Client review and approval before build begins

**Phase 3 — Build & Integration (Week 3–7)**
- Icon: ⚙️
- Badge color: orange `#FA982F`
- Content:
  - AI model training on your historical leads and sales calls
  - CRM integration and data pipeline setup
  - Calendar and booking system integration
  - Google Ads, Meta, and LSA campaign build
  - GBP optimization and local SEO implementation
  - Custom dashboard and reporting setup
  - QA and testing cycles (2 rounds minimum)

**Phase 4 — Calibration & Testing (Week 7–9)**
- Icon: 🧪
- Badge color: `#63B3ED` (blue)
- Content:
  - Live lead simulation testing (100+ test conversations)
  - Conversion rate baseline measurement
  - AI response calibration and edge case training
  - Integration end-to-end testing (lead in → CRM booked)
  - Client UAT (user acceptance testing) and sign-off
  - Performance benchmark documentation

**Phase 5 — Launch & Optimization (Week 9–12)**
- Icon: 🚀
- Badge color: `#48BB78` (green)
- Content:
  - Full system go-live
  - Team training sessions (sales, ops, admin)
  - 30-day post-launch monitoring and calibration
  - Operating documentation and runbooks
  - Monthly performance review cadence established
  - Transition to ongoing operating retainer

---

### 4.5 CUSTOM CONFIGURATION

**File:** `components/dfy/DFYConfiguration.jsx`

#### Layout
- Section label: "WHAT GETS CUSTOMIZED"
- H2: "Everything Is Built Around **Your Business**"
- Body: "Unlike packaged plans, nothing in a DFY build starts from a template. Every component is designed based on what we learn about your specific operation."
- Grid of 9 configuration cards (3×3 desktop, 1 col mobile)

#### Configuration Cards

1. **Your Brand Voice**  
   Icon: 🗣  
   "AI conversations that sound like your best salesperson — not a robot."

2. **Your CRM**  
   Icon: 🔗  
   "Deep native integration with your existing CRM — HubSpot, JobNimbus, AccuLynx, GHL, Salesforce, or custom."

3. **Your Sales Process**  
   Icon: 🔄  
   "Qualification questions and scoring built around your specific job types and revenue thresholds."

4. **Your Market**  
   Icon: 📍  
   "Targeting and campaign strategy specific to your geography, weather patterns, and local competitive dynamics."

5. **Your Data**  
   Icon: 📊  
   "AI trained on YOUR past leads, wins, and losses — not generic roofing industry data."

6. **Your Calendar**  
   Icon: 📅  
   "Booking logic that respects your crew capacity, territory rules, and job type restrictions."

7. **Your Escalation Rules**  
   Icon: ⚡  
   "Custom protocols for when and how the AI escalates to a human — your team, your rules."

8. **Your Attribution Model**  
   Icon: 💰  
   "Revenue tracking built around your definition of a job — ticket size, margin, job type, source."

9. **Your Success Metrics**  
   Icon: 🎯  
   "KPIs and reporting dashboards defined by what winning looks like for YOUR business."

---

### 4.6 TECHNOLOGY STACK

**File:** `components/dfy/DFYTechStack.jsx`

#### Layout
- Section label: "THE TECHNOLOGY"
- H2: "Enterprise-Grade Infrastructure. **Custom Configured.**"
- Alternating background: `#0D0F33`
- Two-column layout: left = stack description, right = integration logos/grid

#### Left Column — Stack Description

Five tech pillar rows:

| Pillar | Description |
|---|---|
| **AI Conversation Layer** | Custom-trained conversational AI for inbound lead handling, qualification, and booking — trained on your sales data |
| **Lead Intelligence Layer** | Prospect scoring engine using property data, weather triggers, and behavioral signals |
| **Integration Layer** | Native API connections to your CRM, calendar, and communication platforms |
| **Campaign Layer** | Multi-channel paid and organic campaign infrastructure with real-time optimization |
| **Intelligence Layer** | Custom revenue attribution dashboard + monthly performance reporting |

#### Right Column — Compatible Integrations

Grid of integration logos (text badges in glass cards):

**CRM / Sales:** HubSpot · Salesforce · GoHighLevel · JobNimbus · AccuLynx · Contractor+ · Custom API  
**Scheduling:** Google Calendar · Calendly · Housecall Pro · ServiceTitan  
**Communication:** Twilio · Vonage · Slack · Gmail · SMS  
**Advertising:** Google Ads · Meta Ads · LSA · GBP  
**Data / Weather:** Storm data feeds · Property APIs · Zillow · CoreLogic  
**Workflow:** Zapier · Make · REST API · Webhooks  

---

### 4.7 PROOF / CASE STUDY

**File:** `components/dfy/DFYProof.jsx`

#### Layout
- Section label: "PROOF"
- H2: "What a Custom Build Actually Produces"
- Large glass card with full case study

#### Primary Case Study

**Company:** (Redacted by request — Enterprise NDA)  
**Market:** Multi-location, Texas Gulf Coast  
**Size at engagement:** $9.2M annual revenue, 3 locations  
**ICP:** Storm restoration + residential re-roof  
**Build type:** Full DFY Custom — both Attract and Convert

**The Problem:**
- Using 3 separate software tools that didn't talk to each other
- Sales team manually qualifying leads — 4+ hour average response time
- No storm-trigger lead generation — relying entirely on door knockers
- Losing 60%+ of inbound leads after hours
- No attribution — couldn't tell which marketing channel produced revenue

**The Build:**
- Custom AI trained on 18 months of their historical call recordings
- Storm-triggered Attract campaigns wired to NOAA weather data
- Native JobNimbus integration with custom job-type booking logic
- Full after-hours Convert AI with brand voice matching
- Custom revenue attribution dashboard linking ad spend → conversation → job → revenue

**The Results (90 days post-launch):**
```
Lead Response Time:    4+ hours  →  23 seconds
After-Hours Capture:  0%        →  94%
Monthly Conversations AI Handled:       340+
Appointments Booked:              47/mo average
Monthly Revenue Attributed:       $412,000
ROI on Build:                     22×
Pipeline Predictability:          First time in company history
```

**Quote:**
> "We'd tried three different AI tools before ShiFt. None of them fit how we actually work. The DFY build was different — they learned our business before they built anything. The result is a system that feels like it was designed by someone who's been inside our company for years."
>
> — COO, Multi-Location Gulf Coast Roofing Operation (NDA)

**Stats strip below quote:**
- `23s` AI response time
- `$412K` monthly attributed revenue
- `22×` ROI on build investment
- `90 days` to full deployment

---

### 4.8 INVESTMENT & EXCLUSIVITY

**File:** `components/dfy/DFYInvestment.jsx`

#### Layout
- Section label: "THE INVESTMENT"
- H2: "Built for Businesses That Are **Serious About Winning**"
- Alternating background: `#0D0F33`
- Two-column: left = investment details, right = exclusivity callout

#### Left — Investment Details

**Glass card with gold top accent bar:**

```
BUILD INVESTMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Custom-scoped per discovery session

Investment Range:   $25,000 – $75,000+
Timeline to go-live: 45–90 days
Operating Retainer: Negotiated post-build

What's included in the build fee:
✓ Full discovery and requirements phase
✓ Custom AI conversation flow design + training
✓ CRM integration and data pipeline build
✓ Campaign architecture (Attract + Convert)
✓ QA testing (100+ lead simulations)
✓ Team training and documentation
✓ 30 days post-launch monitoring
✓ Handoff to operating retainer

Ad spend: Paid directly by client (not included)
```

- Note below: "*Exact investment is defined during discovery. We only take builds we know we can win for you — if the math doesn't work, we'll tell you.*"

#### Right — Exclusivity Callout

**Glass card with bold border gradient:**

```
🔒 MARKET EXCLUSIVITY

One DFY Custom Build per major metro area.

If a competitor in your market locks this in
before you do, we cannot build you the same
system in the same geography.

This is not artificial scarcity.
This is how we protect your investment.

Accepting: 3 New Builds in Q3 2026

[Check Your Market Availability →]
```

- CTA scrolls to `#apply`
- Badge: pulsing gold dot + "3 SPOTS REMAINING Q3 2026"

---

### 4.9 FAQ SECTION

**File:** `components/dfy/DFYFAQ.jsx`

Six accordion FAQs:

1. **How is the DFY Custom Build different from your standard plans?**  
   "Standard plans are powerful packaged products designed for most roofing contractors. The DFY Custom Build is for businesses whose complexity, scale, or strategic requirements go beyond what a packaged plan can serve. Every component — from the AI conversation flows to the campaign strategy to the CRM integration — is built specifically for you. No templates. No shared playbooks."

2. **How does the scoping and pricing process work?**  
   "We start with a no-cost discovery session where our team audits your revenue stack, CRM, current marketing, and business model. From that session, we produce a custom scope of work with a fixed build investment and go-live timeline. You know exactly what you're getting, what it costs, and when it'll be live before you sign anything."

3. **What if we already have some AI tools in place?**  
   "That's fine — and common. Most DFY clients come with an existing tech stack. We audit what you have, identify what should stay, what should be replaced, and how everything should connect. We integrate with or migrate from whatever systems you're currently using."

4. **What does 'market exclusivity' actually mean?**  
   "Once your build is in production for your market, we will not build the same Attract + Convert system for any direct competitor in your geography. We define 'same market' by primary service territory. This exclusivity is written into your build agreement."

5. **What does the operating retainer include after go-live?**  
   "Post-launch, we operate your system — monitoring AI performance, optimizing campaigns, recalibrating conversation flows, managing integrations, and providing monthly performance reporting. The retainer is scoped based on the complexity of what was built. Typically $5,000–$15,000/month depending on channel activity and system scope."

6. **What's the 90-Day Revenue Floor for DFY builds?**  
   "The same guarantee applies: if the system we build does not generate incremental revenue above your pre-build baseline within 90 days of go-live, monthly billing on the operating retainer pauses until it does. The system keeps running. You only pay the retainer when it's producing results. The build investment is non-refundable per the scope agreement."

---

### 4.10 APPLICATION CTA (FINAL SECTION)

**File:** `components/dfy/DFYApplication.jsx`  
**Anchor:** `id="apply"`

#### Layout
- Full-width section, `#070820` background
- Large radial gold glow behind content
- Max-width 700px centered content column

#### Elements

**Section label:** "APPLY"  
**H2:** "Ready to Build Your **Unfair Advantage?**"  
**Body:** "We accept a limited number of DFY Custom Builds each quarter. The first step is a no-cost, no-obligation discovery call where our team will assess your business and tell you honestly whether a custom build makes sense for your situation."

**Application Form (glass card)**

Fields:
1. First + Last Name (text, required)
2. Company Name (text, required)
3. Phone Number (tel, required)
4. Email Address (email, required)
5. Website URL (url, optional)
6. Annual Revenue (select dropdown):
   - Under $3M
   - $3M–$7M
   - $7M–$15M
   - $15M–$25M
   - $25M+
7. Primary Market / City (text, required)
8. Current CRM (select dropdown):
   - HubSpot
   - Salesforce
   - GoHighLevel
   - JobNimbus
   - AccuLynx
   - ServiceTitan
   - Contractor+
   - None / Spreadsheets
   - Other (specify)
9. What's your biggest revenue challenge right now? (textarea, required, placeholder: "Describe your current biggest issue with lead generation, conversion, or revenue predictability...")
10. How did you hear about ShiFt? (select: Google · Referral · Social Media · Podcast · LinkedIn · Other)

**Submit Button:**
```
Apply for My Custom Build →
```
- Full width
- Gradient (`#F54A48` → `#FA982F`)
- Size: large (py-4)
- On submit: form state = "submitted" → show success message

**Success State (after submit):**
```
✅ Application Received

Thank you, [First Name]. Our team will review your application 
and reach out within 1 business day to schedule your discovery session.

In the meantime:
[ View Revenue Engine Plans ] [ Calculate Your Revenue Leak ]
```

**Below form:**  
`🔒 Your information is never shared or sold. We review every application personally.`

---

## 5. INTERACTIVE COMPONENTS

### 5.1 Sticky Section Progress Indicator

**File:** `components/dfy/DFYProgressDots.jsx`

- Desktop only (`hidden md:flex`)
- Fixed right side, vertically centered
- 8 dots (one per section)
- Active dot: filled gradient, larger
- Inactive dots: outline white, 8px
- On dot click: smooth scroll to section
- Uses `IntersectionObserver` to track active section

### 5.2 Application Form

**State management:** Local React state (no entity needed — submissions go via email/webhook)  
**Submission:** On submit, call `base44.integrations.Core.SendEmail` to notify ShiFt team  
**Validation:** All required fields must be filled; email and phone format validated  
**Loading state:** Button shows spinner while submitting  
**Error state:** Generic error message with retry option  

### 5.3 Phase Timeline (DFYProcess)

**Animation:** Framer Motion — phases animate in as user scrolls into view  
**IntersectionObserver** or Framer `whileInView` prop  
**Timeline connector:** Gradient vertical line, `2px` wide, `#F54A48` → `#FA982F`  

---

## 6. COPY & MESSAGING

### 6.1 Primary Headline Options

Primary (selected):
> "Your Business Is Too Complex for Off-the-Shelf AI. So We Build Yours From Scratch."

Alternates (for A/B):
> "One Build. One Market. Your Unfair Advantage."  
> "We Don't Sell You Software. We Build Your Revenue System."

### 6.2 Key Message Pillars

| Pillar | Message |
|---|---|
| Exclusivity | "One build per market. Once it's taken, it's taken." |
| Customization | "Trained on your data. Built around your process." |
| Partnership | "We learn your business before we write a single line of code." |
| Results | "22× ROI. 23-second response time. First pipeline predictability ever." |
| Trust | "If the math doesn't work for you, we'll tell you before you sign." |

### 6.3 Objection Handling in Copy

| Objection | Counter-message |
|---|---|
| "It's too expensive" | Frame against current revenue leakage cost and ROI multiple |
| "It'll take too long" | 45–90 days vs years of patchwork software investment |
| "We already have AI tools" | "Most DFY clients come with existing tools. We audit, integrate, or replace." |
| "What if it doesn't work?" | 90-Day Revenue Floor guarantee — retainer pauses if no results |
| "We're not ready" | Qualification filter — not everyone is ready, and that's okay |

### 6.4 Tone of Voice

- **Premium but direct** — no corporate fluff
- **Confident without arrogance** — we know it works, but we're selective
- **Empathetic to complexity** — acknowledge that large operations have real constraints
- **No tech jargon** — describe what it does, not how it works

---

## 7. DESIGN TOKENS & STYLING

### 7.1 Color Usage (DFY-Specific)

| Element | Color |
|---|---|
| Primary accent / CTA | Gradient `#F54A48 → #FA982F` |
| Exclusivity / prestige signals | Gold `#FFD700` |
| Success / green checks | `#48BB78` |
| Section label dots | Gold (this page uses gold as primary signal) |
| Phase 1 badge | Gold |
| Phase 2 badge | Coral `#F54A48` |
| Phase 3 badge | Orange `#FA982F` |
| Phase 4 badge | Blue `#63B3ED` |
| Phase 5 badge | Green `#48BB78` |

### 7.2 Glass Card Variant (Premium)

For DFY page, use a slightly elevated glass style:
```css
background: rgba(255,255,255,0.05);
border: 1px solid rgba(255,255,255,0.1);
border-radius: 20px;
padding: 40px;
backdrop-filter: blur(16px);
```
Hover:
```css
transform: translateY(-4px);
border-color: rgba(255,215,0,0.2);  /* gold hover for this page */
```

### 7.3 Section Alternating Backgrounds

- Odd sections: `#070820`
- Even sections: `#0D0F33`

### 7.4 Timeline Connector

```css
.phase-line {
  width: 2px;
  background: linear-gradient(180deg, #F54A48, #FA982F, #48BB78);
  margin: 0 auto;
}
```

---

## 8. FILE STRUCTURE

### 8.1 New Files to Create

```
src/
├── pages/
│   └── DFYCustomBuild.jsx           # Page component (assembles all sections)
├── components/
│   └── dfy/
│       ├── DFYHero.jsx              # Section 1
│       ├── DFYQualification.jsx     # Section 2
│       ├── DFYDeliverables.jsx      # Section 3
│       ├── DFYProcess.jsx           # Section 4
│       ├── DFYConfiguration.jsx     # Section 5
│       ├── DFYTechStack.jsx         # Section 6
│       ├── DFYProof.jsx             # Section 7
│       ├── DFYInvestment.jsx        # Section 8
│       ├── DFYFAQ.jsx               # Section 9
│       ├── DFYApplication.jsx       # Section 10
│       └── DFYProgressDots.jsx      # Sticky progress indicator
```

### 8.2 Shared Components Used (No Modification)

- `components/shared/SectionWrapper.jsx` — wraps each section
- `components/shared/GradientButton.jsx` — CTAs
- `components/landing/Navbar.jsx` — Convert navbar (default)
- `components/landing/Footer.jsx` — standard footer

### 8.3 Page Assembler (`pages/DFYCustomBuild.jsx`)

```jsx
import DFYHero from '@/components/dfy/DFYHero';
import DFYQualification from '@/components/dfy/DFYQualification';
import DFYDeliverables from '@/components/dfy/DFYDeliverables';
import DFYProcess from '@/components/dfy/DFYProcess';
import DFYConfiguration from '@/components/dfy/DFYConfiguration';
import DFYTechStack from '@/components/dfy/DFYTechStack';
import DFYProof from '@/components/dfy/DFYProof';
import DFYInvestment from '@/components/dfy/DFYInvestment';
import DFYFAQ from '@/components/dfy/DFYFAQ';
import DFYApplication from '@/components/dfy/DFYApplication';
import DFYProgressDots from '@/components/dfy/DFYProgressDots';

export default function DFYCustomBuild() {
  return (
    <div style={{ background: '#070820', minHeight: '100vh' }}>
      <DFYProgressDots />
      <DFYHero />
      <DFYQualification />
      <DFYDeliverables />
      <DFYProcess />
      <DFYConfiguration />
      <DFYTechStack />
      <DFYProof />
      <DFYInvestment />
      <DFYFAQ />
      <DFYApplication />
    </div>
  );
}
```

---

## 9. ROUTING & APP INTEGRATION

### 9.1 App.jsx Changes Required

Add to `App.jsx`:

```jsx
// Import at top
import DFYCustomBuild from './pages/DFYCustomBuild';

// Route inside AuthenticatedApp Routes
<Route path="/DFYCustomBuild" 
  element={<LayoutWrapper currentPageName="DFYCustomBuild"><DFYCustomBuild /></LayoutWrapper>} 
/>
```

### 9.2 Navbar Link (Optional — Add to Convert Navbar)

In `components/landing/Navbar.jsx`, add to nav links:
```js
{ label: 'Custom Build', href: '/DFYCustomBuild' }
```
Position: after "Revenue Engine Plans" link, before product pills.

### 9.3 Footer Link (Add to Product Column)

In `components/landing/Footer.jsx`, add to Product links:
```js
{ label: 'DFY Custom Build', href: '/DFYCustomBuild' }
```

### 9.4 RevenueEnginePlans Cross-Link

On `/RevenueEnginePlans` page, add a callout below the DOMINATE package:
```
"Need something beyond DOMINATE? → DFY Custom Build"
```
Link to `/DFYCustomBuild`.

---

## 10. SEO & META

### 10.1 Page-Level Meta (via layout.jsx schema logic)

Add `DFYCustomBuild` to the layout's page detection and serve `SoftwareApplication` schema.

### 10.2 Recommended Title Tag

```html
<title>ShiFt DFY Custom Build | Custom AI Revenue System for Roofing Contractors</title>
```

### 10.3 Recommended Meta Description

```
ShiFt DFY is a custom AI revenue system build — designed, engineered, and deployed specifically for your roofing operation. Custom Attract + Convert. 1 build per market. 45–90 day deployment.
```

### 10.4 Target Keywords

- `custom ai system for roofing contractors`
- `done for you ai roofing`
- `custom crm integration roofing`
- `ai lead conversion roofing enterprise`
- `roofing contractor ai build`

### 10.5 Sitemap Addition

Add to `public/sitemap.xml`:
```xml
<url>
  <loc>https://shiftnow.io/DFYCustomBuild</loc>
  <changefreq>weekly</changefreq>
  <priority>0.9</priority>
</url>
```

### 10.6 Robots.txt

No changes needed — `/DFYCustomBuild` should be crawlable.

---

## 11. CONVERSION STRATEGY

### 11.1 Primary Conversion Goal

**Submit the application form** (`#apply`) — qualified leads enter ShiFt's sales pipeline for discovery session scheduling.

### 11.2 Secondary Conversion Goals (in priority order)

1. Book a strategy call → Calendly (from Investment section CTA)
2. Check market availability → scroll to form
3. View Revenue Engine Plans → `/RevenueEnginePlans` (down-sell for under-qualified)
4. Calculate Revenue Leak → `/Calculator` (awareness CTA)

### 11.3 Lead Qualification Built Into UX

The qualification section (Section 2) is intentionally designed to self-select visitors:
- Shows "Built For" criteria — qualifies prospects
- Shows "Not a Fit" criteria — filters out poor-fit prospects
- Links unqualified visitors to `/RevenueEnginePlans` — captures them in a lower tier

This reduces sales team time spent on unqualified discovery calls.

### 11.4 Scarcity / Urgency Mechanics

- Hero badge: "ACCEPTING 3 NEW CUSTOM BUILDS IN Q3 2026"
- Investment section: "3 SPOTS REMAINING Q3 2026"
- Update these numbers each quarter
- These are factual capacity signals, not fake scarcity

### 11.5 Form Submission Flow

```
User submits form
  ↓
base44.integrations.Core.SendEmail({
  to: 'builds@shiftnow.io',
  subject: 'New DFY Custom Build Application — [Company Name]',
  body: [all form fields formatted]
})
  ↓
Show success state with next steps
  ↓
ShiFt team reviews within 1 business day
  ↓
Qualified: Schedule discovery session → Calendly
  ↓
Discovery session → Custom scope of work produced → Proposal → Signed agreement → Build begins
```

### 11.6 A/B Test Candidates (Future Iteration)

| Element | Variant A | Variant B |
|---|---|---|
| Hero CTA | "Apply for a Custom Build →" | "Check My Market Availability →" |
| Pricing display | Range shown ($25K–$75K+) | No pricing, discovery-first only |
| Form gate | Full form on page | Simple email capture → follow-up |
| Proof section | NDA case study (current) | Named client case study (if approved) |

---

## APPENDIX A: LAUNCH CHECKLIST

- [ ] All 11 component files created
- [ ] Page assembled in `pages/DFYCustomBuild.jsx`
- [ ] Route added to `App.jsx`
- [ ] Navbar link added (Convert Navbar)
- [ ] Footer link added
- [ ] RevenueEnginePlans cross-link added
- [ ] Form submission email configured
- [ ] Sitemap updated
- [ ] Mobile responsive QA (all 10 sections)
- [ ] Framer Motion animations QA
- [ ] Progress dots IntersectionObserver tested
- [ ] Form validation tested (required fields, email format, phone format)
- [ ] Success state tested
- [ ] Cross-browser QA (Chrome, Safari, Firefox)

---

## APPENDIX B: CONTENT DEPENDENCIES

| Item | Owner | Status |
|---|---|---|
| Case study proof stats | ShiFt team (from client data) | Placeholder — use NDA version until approved |
| Q3 2026 capacity number | ShiFt leadership | Confirm and update each quarter |
| Build investment range | ShiFt leadership | Confirm $25K–$75K+ range is accurate |
| Operating retainer range | ShiFt leadership | Confirm $5K–$15K/mo range |
| Form submission email address | ShiFt ops | Confirm `builds@shiftnow.io` or preferred alias |
| Market exclusivity definition | ShiFt legal | Define "metro market" boundaries for agreements |

---

*End of PRD + FTRD — ShiFt DFY Custom System Build Landing Page v1.0*