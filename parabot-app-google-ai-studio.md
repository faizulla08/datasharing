# Parabot app: complete details for Google AI Studio

**What this file is:** everything needed to rebuild the Parabot app. Parabot is a Bengaluru home-rental, property-management and new-home channel-partner app. The file has three parts:

- **Part A: build prompt.** Paste it into Google AI Studio (Build mode) together with this file.
- **Part B: full specification.** Brand, screens, exact wording, sample data, formulas, WhatsApp messages and acceptance tests.
- **Part C: reference source code.** The original Android + iOS app (Expo / React Native, TypeScript), every file in full. It passes typecheck and lint.

> **Sample data warning:** all listings, projects, fees, the phone number (+91 00000 00000) and the email address are placeholders. Replace them before launch. Section B11 lists every placeholder.

---

## Part A: build prompt (copy this into Google AI Studio)

```text
Build "Parabot", a mobile-first web app for a Bengaluru home-rental and real-estate
company. The attached file "parabot-app-google-ai-studio.md" is the full specification.
Follow Part B exactly: the screens, the wording, the sample data, the formulas and the
WhatsApp messages. Part C is the original React Native source code. Use it as the
reference for behaviour and wording, but build this version as a React + TypeScript
web app.

Requirements:
- React + TypeScript. Plain CSS or Tailwind. No backend, no login, no database, and no
  Gemini or AI API calls. All data is local sample data held in a single file
  (data/listings.ts).
- Mobile-first layout. Centre the content in a column at most 480px wide on desktop. Use a
  fixed bottom tab bar with 4 tabs: Rent, Owners, Buy, Contact.
- Routes: "/" (Rent), "/listing/:id" (home details, opened from a listing card),
  "/owners", "/buy", "/contact". Use hash routing so the app works on static hosting.
- Every enquiry opens WhatsApp: https://wa.me/<number>?text=<URL-encoded message>, in a
  new tab. "Call" uses a tel: link and "Email" uses a mailto: link.
- Keep the colour palette, type scale, the components (chips, cards, FAQ accordion,
  numbered steps, dark-green callout, amber "sample" note) and the accessibility rules
  in Part B.
- Every money amount uses Indian digit grouping, for example ₹72,00,000, through one
  inr() helper.
- Put the placeholders (WhatsApp number, phone, email, hours, office, fees) in one
  config file so the owner can change them in one place.
- Show the amber sample-data note at the bottom of every screen.
- Do not add features, screens or text that are not in the specification.
When you finish, check every item in the acceptance tests in section B12.
```

**Tip:** if AI Studio refuses a `.md` upload, rename the file to `.txt`. The content is plain text.

---

## Part B: full specification

### B1. Product overview

| Item | Detail |
|---|---|
| App name | Parabot |
| Business | Home rentals with no brokerage, property management for owners, and new-home sales as a builder channel partner |
| City | Bengaluru, Karnataka, India |
| Users | 1) Tenants looking for a flat, private room or shared bed. 2) Property owners who want their home rented out and managed. 3) Renters who are ready to buy a new home. |
| One app, both sides | Tenants and owners use the same app. There is no login. The tabs separate the journeys. |
| How enquiries work | Each action opens WhatsApp with a pre-filled message to the company number. There is no backend yet. |
| Platforms (original) | Android + iOS (Expo SDK 58, React Native 0.88, Expo Router). App id `in.parabot.app`. A web export also works. |
| Platform (AI Studio version) | Mobile-first React + TypeScript web app |
| Tone | Clean and trustworthy. Plain, short sentences. No hype. |

### B2. Brand and design system

**Colours**

| Token | Hex | Use |
|---|---|---|
| green900 | `#0b3d33` | Headings, titles, prices, callout background |
| green700 | `#0f5c4a` | Primary buttons, selected chips, active tab, step numbers, logo background |
| green600 | `#157a62` | Eyebrow labels, area names |
| green50 | `#eaf4f0` | Hero backgrounds, result boxes, amenity pills, image placeholder background |
| greenLine | `#cfe5dc` | Border of green tags |
| amber | `#f2a93b` | Accent (logo dot, illustrations) |
| amber50 | `#fff6e6` | Sample note and sample tag background |
| amberLine | `#f3dcb0` | Sample note and tag border |
| amberText | `#7a520f` | Sample note and tag text |
| ink | `#1b2421` | Form labels, input text |
| muted | `#56655f` | Body text, secondary text, inactive tab |
| line | `#e2e8e5` | Card and chip borders, bottom-bar top border |
| bg / white | `#ffffff` | Page background |
| bgSoft | `#f6f8f7` | Alternate ("soft") section background |
| error | `#a2453f` | Form error text |
| input border | `#c9d4cf` | Text input border |
| placeholder | `#8a9893` | Input placeholder text |
| callout body | `#d6e7e1` | Body text on the dark-green callout |

**Type scale.** Use the system font stack. Weights 800, 700, 600, 500 and 400.

| Style | Size / line height | Weight | Colour |
|---|---|---|---|
| h1 | 28 / 34 | 800 | green900 |
| h2 | 22 / 28 | 800 | green900 |
| h3 | 17 / 22 | 700 | green900 |
| lead | 16 / 24 | 400 | muted |
| body | 15 / 22 | 400 | muted |
| price | 22 | 800 | green900 |
| eyebrow | 12, letter-spacing 1, UPPERCASE | 700 | green600 |
| small | 13 / 19 | 400 | muted |

**Spacing and shape.**
- Screen gutter is 16px. Card radius is 14px, button and input radius 10px, and chips and pills are fully rounded (999).
- Sections have 28px vertical padding with 14px gaps.
- Tap targets are at least 48px high. Chips are at least 40px high.

**Logo.** A green (`#0f5c4a`) rounded square with a white house outline: the roof is a chevron and the walls are an open-topped box. An amber (`#f2a93b`) dot sits in the doorway. The SVG is in Part C, `src/data/art.ts` (`LOGO_SVG`). App icon: the same mark on a full green square.

**Illustrations.** There are no photos yet. Listing cards use one of 6 simple flat room illustrations (sofa, window, plant, picture). Each has its own colour set, a to f. New-home projects use one building illustration. All are inline SVG strings in `src/data/art.ts`.

### B3. Reusable components

| Component | Look and behaviour |
|---|---|
| **Button** | Min height 48, 18px horizontal padding, radius 10, 2px border, bold 16px label, centred. Variants: **primary** (green700 fill, white text), **outline** (white fill, green700 border, green900 text), **light** (white fill and border, green900 text; used on the dark callout). Pressed: opacity 0.8. Role: button. |
| **Chip** | Pill, min height 40, 14px horizontal padding, 1px `line` border, white background, green900 600-weight 14px text. **Selected:** green700 fill, white text, and `aria-pressed`/selected state set. |
| **ChipRow** | A single horizontal row of chips that scrolls sideways, with 8px gaps and the 16px gutter. Used for the Rent filters. |
| **ChipWrap** | Chips that wrap onto several lines, with 8px gaps. |
| **Card** | White background, 1px `line` border, radius 14, 18px padding, 8px gap between children. |
| **Section** | 16px horizontal padding, 28px vertical padding, 14px gap. The `soft` variant has a `bgSoft` background. |
| **SectionHeader** | An eyebrow (uppercase), an h2 title and an optional lead line. |
| **Row** | A label on the left (muted) and a value on the right (ink). The `strong` variant makes the value bold green900. Used for money breakdowns. |
| **Bullet** | A green "✓" and then body text. |
| **Tag** | A small pill. **amber** (default): amber50 background, amberLine border, amberText bold 12px text. **green**: green50 background, greenLine border, green700 text. |
| **SampleNote** | An amber box (amber50 background, amberLine border, radius 10, 10px padding, 13px amberText). Text: "Sample data: listings, fees and the phone number are placeholders. Replace them before launch." It sits at the bottom of every screen. |
| **Faq** | An accordion. Each item is a white bordered box (radius 12). The question row is bold green900 15px with "+" on the right, or "–" when open. Only one item is open at a time; tapping an open item closes it. Use the `aria-expanded` state. |
| **Steps** | Numbered cards: a 32px green700 circle with a white bold number, then an h3 title and body text. |
| **Callout** | A dark green900 box (radius 18, 20px padding) with a white h2 title, `#d6e7e1` body text and a **light** button. |
| **Field** | A bold 14px ink label above a text input. The input is min height 48, has a 1px `#c9d4cf` border, radius 10, 14px padding and 17px text. |
| **ListingCard** | See B5. |

### B4. Navigation

- **Bottom tab bar** with 4 tabs. The active tab is green700 and inactive tabs are muted. Labels are 12px, weight 600. Each tab has an outline icon (SVG paths in Part C, `src/components/icons.tsx`).

| Tab label | Header title | Icon | Route |
|---|---|---|---|
| Rent | Parabot | House | `/` |
| Owners | For owners | Key | `/owners` |
| Buy | Buy a new home | Building | `/buy` |
| Contact | Talk to us | Chat bubble | `/contact` |

- **Home details** (`/listing/:id`) is pushed on top of the tabs. Its header shows the listing id (for example `PB-WHF-301`) and a Back button. While it is open, the tab bar is hidden and a sticky bottom action bar is shown instead.
- Headers are white with no shadow line. Header titles are green900, weight 800.

### B5. Screen: Rent (tab 1, `/`)

The whole screen is one scrolling list.

1. **Hero** (green50 background):
   - Eyebrow: `HOMES FOR RENT IN BENGALURU`
   - h1: `Rent without paying a broker`
   - Lead: `Flats, private rooms and shared beds, all visited by our team. Book a visit on WhatsApp.`
2. **Filters** (green50 background). There are three labelled rows of chips. Each row is single-select.
   - `Type of home`: `All homes` (default), `Shared bed`, `Private room`, `Whole home`
   - `Area`: `All areas` (default), `HSR Layout`, `Koramangala`, `Whitefield`, `Electronic City`, `Marathahalli & Bellandur`
   - `Monthly rent`: `Any budget` (default), `Under ₹15k` (0–14,999), `₹15k–30k` (15,000–30,000), `Over ₹30k` (30,001 and up)
   - All filters combine with AND.
3. **Result count**, muted 14px, weight 600, as a polite live region: `12 homes found`. Use `1 home found` for exactly one.
4. **Listing cards**, with 14px gaps between them. Each card shows:
   - The illustration at a 16:9 ratio.
   - An amber Tag: `Sample listing · PB-HSR-101`.
   - The title (17px, bold, green900).
   - The area name (green600).
   - The rent: `₹38,000` in 22px weight 800, followed by `/ month` in muted text.
   - Meta line 1: `Whole home · Semi-furnished`.
   - Meta line 2: `Deposit ₹76,000 · For families or working professionals · Available 1 Dec 2026`. "Best for" is shown in lowercase. When available is "Now", show "Available now".
   - The whole card is a button. It opens `/listing/:id`. Accessible name: `<title>, <area>, ₹<rent> a month`.
5. **Empty state**, shown when no listing matches:
   - h3: `No homes match these filters`
   - Body: `Try another area or budget, or tell us what you need and we’ll look for you.`
   - A chip, `Clear filters`, that resets all three filters to their defaults.
6. **Footer callout:**
   - Title: `Can't find the right home?`
   - Body: `Tell us your area, budget and move-in date. We'll send you homes that match, usually the same day.`
   - Button: `Tell us on WhatsApp`. It sends the "Rent request" WhatsApp message (B10).
7. SampleNote.

### B6. Screen: Home details (`/listing/:id`)

- **Unknown id:** the header reads `Not found`. Show the h2 `This home is no longer listed` and the body `It may have been rented. Go back to see other homes.`
- **Illustration**, full width, 16:10 ratio.
- An amber Tag (`Sample listing · <id>`), the h2 title, `<Area>, Bengaluru` in green600, and the price `₹42,000 / month`.
- **Card "The basics":** rows for Type, Furnishing, Best for, Available, Minimum stay = `6 months`, and Agreement = `11 months, e-stamped`.
- **Card "What you pay":**
  - Monthly rent = the rent.
  - `Refundable deposit (2 months)` = rent × 2.
  - Brokerage = `₹0`.
  - **To move in** (strong) = deposit + rent.
  - Small text below: `You get a photo report at move-in, so any deposit deduction at move-out is shown and explained.`
- **What’s included:** amenity pills (green50 background, green900 text, weight 600, 14px).
  - Whole home, fully furnished: Furnished bedrooms, Sofa and dining table, Fridge, Washing machine, Power backup, Parking.
  - Whole home, semi-furnished: Wardrobes, Kitchen cabinets, Fans and lights, Power backup, Parking.
  - Private room or shared bed: Bed and mattress, Wardrobe, Wi-Fi, Fridge, Washing machine, Common-area cleaning.
- **About <Area>:** the area intro text (B9a).
- **When would you like to visit?:** single-select chips `Today`, `Tomorrow` (default), `This weekend`, `Next week`.
- SampleNote. Add bottom padding so the sticky bar never covers content.
- **Sticky bottom bar:** white, with a 1px top border and the safe-area inset.
  - Left: a 52×48 outline square button with a phone icon. It calls the company (tel: link). Accessible name `Call Parabot`.
  - Right: a primary button that fills the remaining width, `Book a visit on WhatsApp`. It sends the "Book a visit" message (B10) with the chosen visit time.

**Example (PB-WHF-301):** rent ₹42,000, deposit ₹84,000, brokerage ₹0, to move in ₹1,26,000.

### B7. Screen: Owners (tab 2, `/owners`)

1. **Hero** (green50):
   - Eyebrow: `FOR PROPERTY OWNERS`
   - h1: `Rent out your Bengaluru home. We handle the rest.`
   - Lead: `We find and check tenants, collect the rent, look after repairs and settle the deposit at move-out. No upfront fee and no lock-in.`
   - Bullets: `No upfront fee`, `Tenant police verification`, `Leave any time with 30 days’ notice`.
2. **Plans** section. Eyebrow `Plans and fees`, title `Simple, published pricing`, lead `GST at 18% applies to all fees.` Three plan cards:

| Plan | Price line | Unit line | Features |
|---|---|---|---|
| Tenant Find | Half a month's rent | one-time, when the tenant moves in | Photos, listing and visits · Tenant ID, employment and police checks · E-stamped rental agreement · Move-in report with photos |
| **Full Management** (green Tag "Most popular", 2px green700 border) | 8% of rent | each month, from rent collected | Everything in Tenant Find · Rent paid to you by the 7th · Repairs and maintenance handled · Move-out inspection and deposit settlement · New tenant found at no extra fee |
| Room by Room | 15% of rent | each month, from rent collected | Everything in Full Management · Each room let separately to checked professionals · Furnishing advice and house rules · Common-area cleaning arranged |

   The price line is 24px weight 800. The unit line is muted 14px. Below the cards, small text reads: `Sample fees. Set your own rates in src/config.ts before launch.` (In the web build, name the web app's own config file.)

3. **Rent calculator** (soft section). Eyebrow `Rent calculator`, title `See what you'd earn`.
   - One numeric field: `Expected monthly rent (₹)`, default `30000`.
   - Results update as the owner types. They appear in a green50 box with 4 rows:
     - `Tenant Find fee (one-time, incl. GST)`
     - `Full Management fee (monthly, incl. GST)`
     - **`You receive each month`** (strong)
     - `Over an 11-month agreement`
   - Formulas are in B8.
4. **List your property** form. Eyebrow `List your property`, title `Tell us about your home`, lead `We'll call you back to arrange a visit. Sending opens WhatsApp with your details filled in.`
   - `Your name`: text, placeholder `Full name`, autocomplete name.
   - `Phone number`: tel input, placeholder `10-digit mobile number`.
   - `Area`: chips for the 5 areas plus `Other area`. Single-select, none selected at first.
   - `Size`: chips `1 BHK`, `2 BHK`, `3 BHK`, `4+ BHK`. None selected at first.
   - `Expected rent (₹ a month, optional)`: numeric, placeholder `e.g. 30000`.
   - `Plan`: chips Tenant Find, Full Management (default), Room by Room.
   - **Validation** on submit: the name must not be blank, the phone must have at least 10 digits once non-digits are removed, and an area and a size must be chosen. If not, show the error in `#a2453f`, bold 14px, as a polite live region: `Add your name, a 10-digit phone number, the area and the BHK.` If it passes, clear the error and send the "List my property" message (B10).
   - Button: `Send on WhatsApp`.
5. **How it works** (soft section). Eyebrow `How it works`, title `Listed in five steps`:
   1. Message us: Send your area, BHK and expected rent.
   2. Home visit: We visit, photograph the home and suggest the right rent.
   3. Sign online: Choose a plan and sign the agreement online.
   4. Tenant moves in: We list the home, run visits and check every tenant.
   5. Get paid: Rent reaches your bank account by the 7th of every month.
6. **Callout:**
   - Title: `Switching from another rental manager?`
   - Body: `We take over your tenancy with no lock-in, re-list the home for free if it's empty, and you can leave with 30 days’ notice.`
   - Button: `Switch to Parabot`. It sends the "Switch" message.
7. **FAQ.** Eyebrow `Questions`, title `Owner questions`:
   - **Is listing free?** There is no upfront fee. You pay only once a tenant moves in: a one-time fee on Tenant Find, or a share of the rent collected on Full Management and Room by Room.
   - **When do I get the rent?** By the 7th of each month, once the tenant has paid. We chase late payments, and your monthly statement shows every rupee.
   - **How do you check tenants?** We check government ID and employment or college, take a reference from the last landlord where possible, and run police verification.
   - **Who pays society maintenance?** You decide before listing: it is either included in the rent or paid by the tenant. Either way, it is written into the agreement.
   - **Can I end the contract?** Yes. Give 30 days’ notice. There is no exit fee.
8. SampleNote.

### B8. Screen: Buy (tab 3, `/buy`) and both formulas

1. **Hero** (green50):
   - Eyebrow: `BUY A NEW HOME`
   - h1: `Ready to stop renting?`
   - Lead: `We compare new projects for you, arrange site visits and help with the home loan and paperwork. As a channel partner, we’re paid by the developer, so our help costs you nothing.`
   - Bullets: `Only RERA-registered projects`, `Free site visits`, `Home loan help`.
   - Primary button: `Talk to a home advisor`. It sends the "Buy" message.
2. **Featured projects.** Eyebrow `Featured projects`, title `New homes we can show you this week`. There are 3 project cards:
   - Building illustration at 16:9.
   - Amber Tag `Sample project`.
   - h3 `<title> · <location>`.
   - The price in price style.
   - The status line.
   - The line `Project RERA no.: add before publishing`.
   - Outline button `Plan a site visit`. It sends the "Site visit" message. Replace "&" in the title with "and" in that message.
3. **Rent vs buy calculator** (soft section). Eyebrow `Rent vs buy`, title `Compare your rent with a home loan EMI`, lead `A guide only. Banks set the final rate and loan amount.` Fields:
   - `Home price (₹ lakh)`, default `90`
   - `Down payment (%)`, default `20`
   - `Interest rate (% a year)`, default `8.5`
   - `Loan term (years)`, default `20`
   - `Your rent today (₹ a month)`, default `35000`

   Results appear in a green50 box:
   - Loan amount
   - **Monthly EMI** (strong)
   - Your rent today
   - `EMI compared with rent`, shown as `₹27,483 more` or `₹X less`

   Small text below: `Unlike rent, every EMI builds ownership of your home.`
4. **How we help.** Eyebrow `How we help`, title `From shortlist to registration`:
   1. Shortlist: Tell us your budget, area and timeline. We shortlist RERA-registered projects that fit.
   2. Site visits: We plan visits to several projects in one day and come along to ask the hard questions.
   3. Offer and loan: We help you compare offers and connect you with banks for the best loan terms.
   4. Paperwork: We help with the booking, the agreement for sale and registration.
5. **FAQ** (soft section). Eyebrow `Questions`, title `Buying with Parabot`:
   - **What is a channel partner?** A real estate agent appointed by developers to help sell their projects. The developer pays our fee when you buy, so our help costs you nothing.
   - **Will I pay more than booking directly?** No. You pay the developer's price. Our fee comes from the developer, not from you.
   - **How do I check a project is RERA-registered?** Search for the project name or RERA number on the Karnataka RERA website, rera.karnataka.gov.in. We only show registered projects.
   - **Can you help with a home loan?** Yes. We connect you with several banks, help you compare offers and help you prepare the documents.

   Small text below: `Parabot agent RERA registration no.: add your Karnataka RERA agent number before publishing.`
6. SampleNote.

**Formulas.** Any empty or invalid input counts as 0. Strip every character except digits and "." before parsing.

```text
Owner estimate (rent = monthly rent, never below 0):
  tenantFindFee    = rent × 0.5  × (1 + 0.18)     // one-time, incl. GST
  managementFee    = rent × 0.08 × (1 + 0.18)     // monthly, incl. GST
  managementPayout = rent − managementFee          // "You receive each month"
  agreementPayout  = managementPayout × 11         // "Over an 11-month agreement"

EMI (standard reducing-balance formula):
  loan = priceLakh × 100000 × (1 − min(100, downPercent) / 100)
  n = round(years × 12);  r = annualRate / 1200
  if loan <= 0 or n <= 0 → 0;  if r == 0 → loan / n
  EMI = loan × r × (1+r)^n / ((1+r)^n − 1)
  gap = EMI − rentToday → "₹|gap| more" if gap >= 0, else "₹|gap| less"
```

**Worked examples.** Use these as test values. All amounts are rounded to whole rupees for display.

| Input | Result |
|---|---|
| Owner rent 30,000 (default) | Tenant Find ₹17,700 · Management ₹2,832 · You receive ₹27,168 · 11 months ₹2,98,848 |
| Owner rent 45,000 | Tenant Find ₹26,550 · Management ₹4,248 · You receive ₹40,752 · 11 months ₹4,48,272 |
| EMI defaults (90 lakh, 20%, 8.5%, 20 yrs, rent 35,000) | Loan ₹72,00,000 · EMI ₹62,483 · Rent ₹35,000 · ₹27,483 more |

**inr() helper:** round to a whole number, then group digits the Indian way: the last 3 digits, then groups of 2. Add a leading "-" for negatives and the "₹" sign. Examples: 7200000 → `₹72,00,000`; 298848 → `₹2,98,848`; 0 → `₹0`.

### B9. Screen: Contact (tab 4, `/contact`)

1. **Hero** (green50): the logo at 56×56, the h1 `Talk to Parabot`, and the lead `WhatsApp is the fastest way to reach us. We reply between 9 am and 9 pm, every day.`
2. **Three reason cards.** Each has an h3, body text and a primary button:
   - `I'm looking for a home` · `Tell us your area, budget and move-in date.` · button `Message about renting` (sends the "Rent request" message)
   - `I own a property` · `Tell us the area, BHK and the rent you expect.` · button `Message about listing` (sends the "Owner quick" message)
   - `I want to buy` · `Tell us your budget, preferred area and when you want to move.` · button `Message about buying` (sends the "Buy" message)
3. **Soft section:**
   - Card `Other ways to reach us`, with:
     - Outline button `Call +91 00000 00000` (tel: link)
     - Outline button `Email hello@parabot.in` (mailto: link, subject `Hello Parabot`)
     - Text `Hours: 9 am – 9 pm, Monday to Sunday`
   - Card `Office`: `Add your office address here, Bengaluru, Karnataka.` and the small text `Visits by appointment. Message us first so someone is there to meet you.`
4. SampleNote.

### B9a. Sample data

**Areas (5)**

| id | Name | Intro |
|---|---|---|
| hsr-layout | HSR Layout | Planned sectors, wide roads and a short ride to the Outer Ring Road tech parks. |
| koramangala | Koramangala | Bengaluru's start-up district, full of cafés and offices, with good bus links to the city centre. |
| whitefield | Whitefield | Close to ITPL and the big tech parks, with the Purple Line metro running into the city. |
| electronic-city | Electronic City | Home to large IT campuses, with some of the lowest rents in the city. |
| marathahalli-bellandur | Marathahalli & Bellandur | On the Outer Ring Road tech corridor, with short commutes to the tech parks along it. |

**Listings (12).** Deposit = 2 months' rent. Minimum stay 6 months. Agreement 11 months, e-stamped.

| id | Area | Title | Type | Rent ₹ | Furnishing | Best for | Available | Art |
|---|---|---|---|---|---|---|---|---|
| PB-HSR-101 | HSR Layout | 2 BHK flat near 27th Main | Whole home | 38,000 | Semi-furnished | Families or working professionals | 1 Dec 2026 | a |
| PB-HSR-102 | HSR Layout | Private room in a 3 BHK, Sector 2 | Private room | 16,500 | Fully furnished | Women | Now | b |
| PB-HSR-103 | HSR Layout | Shared bed in a 3 BHK, Sector 6 | Shared bed | 9,000 | Fully furnished | Men | Now | c |
| PB-KOR-201 | Koramangala | 1 BHK flat, 5th Block | Whole home | 30,000 | Fully furnished | Anyone | 15 Dec 2026 | d |
| PB-KOR-202 | Koramangala | Private room in a 2 BHK, 6th Block | Private room | 18,000 | Fully furnished | Anyone | Now | e |
| PB-WHF-301 | Whitefield | 3 BHK flat near ITPL | Whole home | 42,000 | Semi-furnished | Families | 1 Jan 2027 | f |
| PB-WHF-302 | Whitefield | 2 BHK flat, Hope Farm | Whole home | 28,000 | Semi-furnished | Families or working professionals | Now | a |
| PB-WHF-303 | Whitefield | Private room in a 3 BHK, Kundalahalli | Private room | 13,500 | Fully furnished | Men | Now | b |
| PB-ECY-401 | Electronic City | 2 BHK flat, Phase 1 | Whole home | 21,000 | Semi-furnished | Families | Now | c |
| PB-ECY-402 | Electronic City | Shared bed in a 3 BHK, Neeladri Nagar | Shared bed | 7,500 | Fully furnished | Men | Now | d |
| PB-MAR-501 | Marathahalli & Bellandur | 1 BHK flat near Outer Ring Road, Marathahalli | Whole home | 20,000 | Semi-furnished | Anyone | Now | e |
| PB-BEL-502 | Marathahalli & Bellandur | Private room in a 3 BHK, Bellandur | Private room | 15,000 | Fully furnished | Women | Now | f |

**New-home projects (3)**

| id | Title | Location | Price | Status |
|---|---|---|---|---|
| P1 | 2 & 3 BHK apartments | Sarjapur Road | From ₹95 lakh | Possession: Dec 2028 |
| P2 | 3 BHK apartments | Whitefield | From ₹1.4 crore | Ready to move in |
| P3 | 2 BHK apartments | Electronic City | From ₹68 lakh | Possession: Jun 2028 |

### B10. WhatsApp messages (exact text)

Every message goes to `https://wa.me/910000000000?text=` + `encodeURIComponent(message)`. Open it in a new tab. If opening fails, show an alert: `Could not open` with the message `Message us on WhatsApp at +91 00000 00000.` Do the same for calls and email, with their own fallback text.

| Name | Where | Message |
|---|---|---|
| Rent request | Rent footer callout, Contact card 1 | `Hi Parabot, I am looking for a home to rent. Area: , Budget: , Move-in date: ` |
| Book a visit | Home details bar | `Hi Parabot, I'd like to visit {id}: {title}, {area name}. Preferred time: {visit time}.` |
| List my property | Owners form | Seven lines joined with a newline: `Hi Parabot, I want to list my property.` / `Name: {name}` / `Phone: {phone}` / `Area: {area}` / `Size: {bhk}` / `Expected rent: {inr(expected) or "Not sure"}` / `Plan: {plan}` |
| Switch | Owners callout | `Hi Parabot, I want to switch my property to Parabot.` |
| Owner quick | Contact card 2 | `Hi Parabot, I want to list my property. Area: , BHK: , Expected rent: ` |
| Buy | Buy hero, Contact card 3 | `Hi Parabot, I want to buy a home. Budget: , Preferred area: ` |
| Site visit | Each project card | `Hi Parabot, I would like a site visit: {title with & replaced by "and"}, {location}.` |

Example of a full "Book a visit" link:
`https://wa.me/910000000000?text=Hi%20Parabot%2C%20I%27d%20like%20to%20visit%20PB-WHF-301%3A%203%20BHK%20flat%20near%20ITPL%2C%20Whitefield.%20Preferred%20time%3A%20This%20weekend.`

### B11. Placeholders to replace before launch

| Setting | Current placeholder | Where |
|---|---|---|
| WhatsApp number | `910000000000` (country code + number, no "+") | config |
| Phone (display / tel) | `+91 00000 00000` / `+910000000000` | config |
| Email | `hello@parabot.in` | config |
| Website | `https://parabot.in` | config |
| Hours | `9 am – 9 pm, Monday to Sunday` | config |
| Office address | `Add your office address here, Bengaluru, Karnataka.` | config |
| Fees | Tenant Find 0.5 month · Full Management 8% · Room by Room 15% · GST 18% · agreement 11 months | config |
| Listings, areas, projects | All sample | data/listings |
| Project RERA numbers | "add before publishing" | Buy screen |
| Agent RERA number | "add your Karnataka RERA agent number" | Buy screen |
| Photos | Flat illustrations | Replace with real photos |

### B12. Acceptance tests

Items 1, 2 and 4 to 9 match the original app's automated browser test, run at a 390×844 phone size with no console errors. The other items are expected behaviour to check by hand.

1. The Rent tab first shows **12 homes found**.
2. Tap **Whitefield**: **3 homes found**. Then tap **Under ₹15k**: **1 home found** (PB-WHF-303). Then tap **Over ₹30k**: **1 home found** (PB-WHF-301).
3. Choose a filter combination with no matches: the empty state appears, and **Clear filters** brings back 12 homes.
4. Tap the card "3 BHK flat near ITPL": the route is `/listing/PB-WHF-301` and the screen shows "What you pay" with a deposit of ₹84,000 and ₹1,26,000 to move in.
5. On that screen, pick **This weekend** and tap **Book a visit on WhatsApp**: the opened URL is the example link in B10.
6. On Owners, set rent to 45000: **You receive each month ₹40,752**. The default (30000) shows ₹27,168.
7. On the owner form, tap **Send on WhatsApp** with the fields empty: the validation error shows and WhatsApp does not open.
8. Fill the form with name "Test Owner", phone 9876543210, Koramangala, 2 BHK, rent 32000 and Full Management, then send. The WhatsApp text contains each of those lines, and the rent is shown as `₹32,000`.
9. Buy tab defaults: **Monthly EMI ₹62,483**, loan ₹72,00,000, "₹27,483 more".
10. The FAQ opens one item at a time, and "+" changes to "–".
11. Every screen ends with the amber sample-data note.
12. Keyboard and screen reader: every chip and button is a real button with a visible focus ring. Selected chips set the selected (pressed) state. The result count and the form error are announced. All text meets WCAG AA contrast.

### B13. Accessibility and quality rules

- Tap targets are at least 48px (chips at least 40px). Inputs are at least 48px high with 17px text, so iOS doesn't zoom in.
- Use real `<button>` or `<a>` elements, never clickable `<div>`s.
- Set the right input types: `inputmode="numeric"` for rent, `tel` for phone, `decimal` for price, rate and percent. Use autocomplete `name` and `tel`.
- Listing cards have a full accessible name (B5). The phone icon button is labelled `Call Parabot`.
- Use typographic apostrophes (’) in displayed text where the original uses them.
- There must be no horizontal scrolling at 360px width, except inside the filter chip rows.

### B14. Security and privacy notes

These apply now and when a backend is added.

- Do not put secret keys in the app. Anything shipped to a phone or browser can be read.
- When adding a backend: use OTP login, collect only the data you need, use row-level security, and take payments through a licensed gateway (for example Razorpay). Never show "pay to this personal UPI" messages. Follow India's DPDP Act 2023.
- In the app and on the website, tell users that Parabot never asks for payment before a site visit or signed agreement.

### B15. Later phases (do not build now)

These are for later only, so leave them out of the AI Studio build unless the owner asks:
- A real backend (listings API, saved homes, visit booking, owner dashboard with rent statements).
- Real photos and video walkthroughs.
- Online rent payment and agreement e-signing.
- More cities.

### B16. Original project facts (Expo version)

| Item | Value |
|---|---|
| Framework | Expo SDK 58 (`expo ~58.0.26`), React Native 0.88.1, React 19.3.0, TypeScript ~6.0.3 |
| Navigation | Expo Router ~58.0.32. Routes are in `src/app/`: a tabs group plus a `listing/[id]` stack screen. |
| Other packages | react-native-svg 15.16.0, react-native-safe-area-context, react-native-screens, expo-linking, expo-constants, expo-status-bar, react-native-web, react-dom, @expo/metro-runtime |
| App ids | iOS bundle id and Android package `in.parabot.app`. URL scheme `parabot`. |
| Builds | EAS: `development`, `preview` (Android APK for testing) and `production` profiles in `eas.json` |
| Checks | `npx tsc --noEmit` passes. `npx eslint .` (eslint-config-expo) passes. The web export runs. |
| Store costs | Google Play: one-time US$25. Apple Developer Program: US$99 a year. |

To run the original app: `npm install`, then `npx expo start` (scan the QR code with Expo Go), or `npx expo start --web`.

---

## Part C: reference source code (Expo / React Native, TypeScript)

These are all the hand-written files of the original app, in full. Image assets (PNG icons) are not included. They are the logo mark from B2 rendered at 1024×1024 (app icon and Android foreground/monochrome) and at 48×48 (favicon).

**File list:**

1. `package.json`
2. `app.json`
3. `tsconfig.json`
4. `eas.json`
5. `eslint.config.js`
6. `src/theme.ts`
7. `src/config.ts`
8. `src/lib/format.ts`
9. `src/lib/calc.ts`
10. `src/lib/contact.ts`
11. `src/data/listings.ts`
12. `src/data/art.ts`
13. `src/components/ui.tsx`
14. `src/components/icons.tsx`
15. `src/components/ListingCard.tsx`
16. `src/app/_layout.tsx`
17. `src/app/(tabs)/_layout.tsx`
18. `src/app/(tabs)/index.tsx`
19. `src/app/listing/[id].tsx`
20. `src/app/(tabs)/owners.tsx`
21. `src/app/(tabs)/buy.tsx`
22. `src/app/(tabs)/contact.tsx`
23. `README.md`

### C1. `package.json`

````json
{
  "name": "parabot",
  "version": "1.0.0",
  "main": "expo-router/entry",
  "dependencies": {
    "@expo/metro-runtime": "~58.0.17",
    "expo": "~58.0.26",
    "expo-constants": "~58.0.16",
    "expo-linking": "~58.0.17",
    "expo-router": "~58.0.32",
    "expo-status-bar": "~58.0.5",
    "react": "19.3.0",
    "react-dom": "19.3.0",
    "react-native": "0.88.1",
    "react-native-safe-area-context": "~5.11.1",
    "react-native-screens": "~4.30.1",
    "react-native-svg": "15.16.0",
    "react-native-web": "~0.21.4"
  },
  "devDependencies": {
    "@types/react": "~19.3.0",
    "eslint": "^9.39.5",
    "eslint-config-expo": "~58.0.4",
    "typescript": "~6.0.3"
  },
  "scripts": {
    "start": "expo start",
    "android": "expo start --android",
    "ios": "expo start --ios",
    "web": "expo start --web",
    "typecheck": "tsc --noEmit",
    "export:web": "expo export --platform web"
  },
  "private": true
}
````

### C2. `app.json`

````json
{
  "expo": {
    "name": "Parabot",
    "slug": "parabot",
    "scheme": "parabot",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "light",
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "in.parabot.app"
    },
    "android": {
      "package": "in.parabot.app",
      "adaptiveIcon": {
        "backgroundColor": "#0F5C4A",
        "foregroundImage": "./assets/android-icon-foreground.png",
        "monochromeImage": "./assets/android-icon-monochrome.png"
      },
      "predictiveBackGestureEnabled": false
    },
    "web": {
      "favicon": "./assets/favicon.png",
      "bundler": "metro",
      "output": "single"
    },
    "plugins": [
      "expo-router"
    ],
    "experiments": {
      "typedRoutes": false
    }
  }
}
````

### C3. `tsconfig.json`

````json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true
  }
}
````

### C4. `eas.json`

````json
{
  "cli": {
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {}
  }
}
````

### C5. `eslint.config.js`

````js
// https://docs.expo.dev/guides/using-eslint/
const { defineConfig } = require('eslint/config');
const expoConfig = require('eslint-config-expo/flat');

module.exports = defineConfig([
  expoConfig,
  {
    ignores: ['dist/*'],
  },
]);
````

### C6. `src/theme.ts`

````ts
export const colors = {
  green900: '#0b3d33',
  green700: '#0f5c4a',
  green600: '#157a62',
  green50: '#eaf4f0',
  greenLine: '#cfe5dc',
  amber: '#f2a93b',
  amber50: '#fff6e6',
  amberLine: '#f3dcb0',
  amberText: '#7a520f',
  ink: '#1b2421',
  muted: '#56655f',
  line: '#e2e8e5',
  bg: '#ffffff',
  bgSoft: '#f6f8f7',
  white: '#ffffff',
};

export const radius = 14;
export const gutter = 16;
````

### C7. `src/config.ts`

````ts
// Business settings for the app. Replace the placeholders before publishing.

export const CONTACT = {
  /** WhatsApp number in international format without "+" (placeholder). */
  whatsapp: '910000000000',
  phoneDisplay: '+91 00000 00000',
  phoneTel: '+910000000000',
  email: 'hello@parabot.in',
  website: 'https://parabot.in',
  hours: '9 am – 9 pm, Monday to Sunday',
  office: 'Add your office address here, Bengaluru, Karnataka.',
};

/** Owner fees shown on the Owners screen (sample values). */
export const FEES = {
  tenantFindMonths: 0.5, // one-time fee, as a share of one month's rent
  fullManagementRate: 0.08, // share of monthly rent collected
  roomByRoomRate: 0.15, // share of monthly rent collected
  gst: 0.18,
  agreementMonths: 11,
};

/** Shown on screens while listings, fees and contact details are samples. */
export const SAMPLE_DATA_NOTE =
  'Sample data: listings, fees and the phone number are placeholders. Replace them before launch.';
````

### C8. `src/lib/format.ts`

````ts
/** Formats a number in Indian digit grouping, e.g. 7200000 -> "₹72,00,000". */
export function inr(value: number): string {
  const n = Math.round(Math.abs(value));
  const s = String(n);
  let grouped = s;
  if (s.length > 3) {
    const last3 = s.slice(-3);
    let rest = s.slice(0, -3);
    const parts: string[] = [];
    while (rest.length > 2) {
      parts.unshift(rest.slice(-2));
      rest = rest.slice(0, -2);
    }
    if (rest) parts.unshift(rest);
    grouped = `${parts.join(',')},${last3}`;
  }
  return `${value < 0 ? '-' : ''}₹${grouped}`;
}

/** Parses user-typed numbers such as "30,000" or "8.5". Returns 0 when empty. */
export function parseNumber(text: string): number {
  const n = parseFloat(text.replace(/[^0-9.]/g, ''));
  return Number.isFinite(n) ? n : 0;
}
````

### C9. `src/lib/calc.ts`

````ts
import { FEES } from '../config';

export type OwnerEstimate = {
  tenantFindFee: number; // one-time, incl. GST
  managementFee: number; // monthly, incl. GST
  managementPayout: number; // owner receives each month on Full Management
  agreementPayout: number; // over the whole agreement on Full Management
};

export function ownerEstimate(monthlyRent: number): OwnerEstimate {
  const rent = Math.max(0, monthlyRent);
  const tenantFindFee = rent * FEES.tenantFindMonths * (1 + FEES.gst);
  const managementFee = rent * FEES.fullManagementRate * (1 + FEES.gst);
  const managementPayout = rent - managementFee;
  return {
    tenantFindFee,
    managementFee,
    managementPayout,
    agreementPayout: managementPayout * FEES.agreementMonths,
  };
}

/** Monthly EMI for a loan, using the standard reducing-balance formula. */
export function emi(principal: number, annualRatePercent: number, years: number): number {
  const n = Math.round(years * 12);
  if (principal <= 0 || n <= 0) return 0;
  const r = annualRatePercent / 1200;
  if (r === 0) return principal / n;
  const f = Math.pow(1 + r, n);
  return (principal * r * f) / (f - 1);
}
````

### C10. `src/lib/contact.ts`

````ts
import { Alert, Linking } from 'react-native';

import { CONTACT } from '../config';

async function open(url: string, fallbackMessage: string) {
  try {
    await Linking.openURL(url);
  } catch {
    Alert.alert('Could not open', fallbackMessage);
  }
}

export function openWhatsApp(text: string) {
  const url = `https://wa.me/${CONTACT.whatsapp}?text=${encodeURIComponent(text)}`;
  return open(url, `Message us on WhatsApp at ${CONTACT.phoneDisplay}.`);
}

export function callUs() {
  return open(`tel:${CONTACT.phoneTel}`, `Call us on ${CONTACT.phoneDisplay}.`);
}

export function emailUs(subject = 'Hello Parabot') {
  return open(`mailto:${CONTACT.email}?subject=${encodeURIComponent(subject)}`, `Email us at ${CONTACT.email}.`);
}
````

### C11. `src/data/listings.ts`

````ts
// Sample data. Swap this file for an API call when the backend is ready.

export type AreaId = 'hsr-layout' | 'koramangala' | 'whitefield' | 'electronic-city' | 'marathahalli-bellandur';
export type HomeKind = 'Shared bed' | 'Private room' | 'Whole home';
export type RoomArt = 'a' | 'b' | 'c' | 'd' | 'e' | 'f';

export type Area = { id: AreaId; name: string; intro: string };

export type Listing = {
  id: string;
  area: AreaId;
  title: string;
  kind: HomeKind;
  rent: number;
  furnishing: 'Fully furnished' | 'Semi-furnished';
  bestFor: string;
  available: string;
  art: RoomArt;
};

export const AREAS: Area[] = [
  {
    id: 'hsr-layout',
    name: 'HSR Layout',
    intro: 'Planned sectors, wide roads and a short ride to the Outer Ring Road tech parks.',
  },
  {
    id: 'koramangala',
    name: 'Koramangala',
    intro: "Bengaluru's start-up district, full of cafés and offices, with good bus links to the city centre.",
  },
  {
    id: 'whitefield',
    name: 'Whitefield',
    intro: 'Close to ITPL and the big tech parks, with the Purple Line metro running into the city.',
  },
  {
    id: 'electronic-city',
    name: 'Electronic City',
    intro: 'Home to large IT campuses, with some of the lowest rents in the city.',
  },
  {
    id: 'marathahalli-bellandur',
    name: 'Marathahalli & Bellandur',
    intro: 'On the Outer Ring Road tech corridor, with short commutes to the tech parks along it.',
  },
];

export const LISTINGS: Listing[] = [
  { id: 'PB-HSR-101', area: 'hsr-layout', title: '2 BHK flat near 27th Main', kind: 'Whole home', rent: 38000, furnishing: 'Semi-furnished', bestFor: 'Families or working professionals', available: '1 Dec 2026', art: 'a' },
  { id: 'PB-HSR-102', area: 'hsr-layout', title: 'Private room in a 3 BHK, Sector 2', kind: 'Private room', rent: 16500, furnishing: 'Fully furnished', bestFor: 'Women', available: 'Now', art: 'b' },
  { id: 'PB-HSR-103', area: 'hsr-layout', title: 'Shared bed in a 3 BHK, Sector 6', kind: 'Shared bed', rent: 9000, furnishing: 'Fully furnished', bestFor: 'Men', available: 'Now', art: 'c' },
  { id: 'PB-KOR-201', area: 'koramangala', title: '1 BHK flat, 5th Block', kind: 'Whole home', rent: 30000, furnishing: 'Fully furnished', bestFor: 'Anyone', available: '15 Dec 2026', art: 'd' },
  { id: 'PB-KOR-202', area: 'koramangala', title: 'Private room in a 2 BHK, 6th Block', kind: 'Private room', rent: 18000, furnishing: 'Fully furnished', bestFor: 'Anyone', available: 'Now', art: 'e' },
  { id: 'PB-WHF-301', area: 'whitefield', title: '3 BHK flat near ITPL', kind: 'Whole home', rent: 42000, furnishing: 'Semi-furnished', bestFor: 'Families', available: '1 Jan 2027', art: 'f' },
  { id: 'PB-WHF-302', area: 'whitefield', title: '2 BHK flat, Hope Farm', kind: 'Whole home', rent: 28000, furnishing: 'Semi-furnished', bestFor: 'Families or working professionals', available: 'Now', art: 'a' },
  { id: 'PB-WHF-303', area: 'whitefield', title: 'Private room in a 3 BHK, Kundalahalli', kind: 'Private room', rent: 13500, furnishing: 'Fully furnished', bestFor: 'Men', available: 'Now', art: 'b' },
  { id: 'PB-ECY-401', area: 'electronic-city', title: '2 BHK flat, Phase 1', kind: 'Whole home', rent: 21000, furnishing: 'Semi-furnished', bestFor: 'Families', available: 'Now', art: 'c' },
  { id: 'PB-ECY-402', area: 'electronic-city', title: 'Shared bed in a 3 BHK, Neeladri Nagar', kind: 'Shared bed', rent: 7500, furnishing: 'Fully furnished', bestFor: 'Men', available: 'Now', art: 'd' },
  { id: 'PB-MAR-501', area: 'marathahalli-bellandur', title: '1 BHK flat near Outer Ring Road, Marathahalli', kind: 'Whole home', rent: 20000, furnishing: 'Semi-furnished', bestFor: 'Anyone', available: 'Now', art: 'e' },
  { id: 'PB-BEL-502', area: 'marathahalli-bellandur', title: 'Private room in a 3 BHK, Bellandur', kind: 'Private room', rent: 15000, furnishing: 'Fully furnished', bestFor: 'Women', available: 'Now', art: 'f' },
];

export const DEPOSIT_MONTHS = 2;
export const MIN_STAY = '6 months';
export const AGREEMENT = '11 months, e-stamped';

export function areaName(id: AreaId): string {
  return AREAS.find((a) => a.id === id)?.name ?? id;
}

export function getListing(id: string): Listing | undefined {
  return LISTINGS.find((l) => l.id === id);
}

export function amenitiesFor(listing: Listing): string[] {
  if (listing.kind === 'Whole home') {
    return listing.furnishing === 'Fully furnished'
      ? ['Furnished bedrooms', 'Sofa and dining table', 'Fridge', 'Washing machine', 'Power backup', 'Parking']
      : ['Wardrobes', 'Kitchen cabinets', 'Fans and lights', 'Power backup', 'Parking'];
  }
  return ['Bed and mattress', 'Wardrobe', 'Wi-Fi', 'Fridge', 'Washing machine', 'Common-area cleaning'];
}

export type BudgetId = 'any' | 'under-15' | '15-30' | 'over-30';
export const BUDGETS: { id: BudgetId; label: string; min: number; max: number }[] = [
  { id: 'any', label: 'Any budget', min: 0, max: Infinity },
  { id: 'under-15', label: 'Under ₹15k', min: 0, max: 14999 },
  { id: '15-30', label: '₹15k–30k', min: 15000, max: 30000 },
  { id: 'over-30', label: 'Over ₹30k', min: 30001, max: Infinity },
];

export type Project = { id: string; title: string; location: string; price: string; status: string };

export const PROJECTS: Project[] = [
  { id: 'P1', title: '2 & 3 BHK apartments', location: 'Sarjapur Road', price: 'From ₹95 lakh', status: 'Possession: Dec 2028' },
  { id: 'P2', title: '3 BHK apartments', location: 'Whitefield', price: 'From ₹1.4 crore', status: 'Ready to move in' },
  { id: 'P3', title: '2 BHK apartments', location: 'Electronic City', price: 'From ₹68 lakh', status: 'Possession: Jun 2028' },
];
````

### C12. `src/data/art.ts`

````ts
import type { RoomArt } from './listings';

// Illustrations shared with the website. Replace with real photos when available.

const ROOM_COLOURS: Record<RoomArt, [string, string, string]> = {
  a: ['#eaf4f0', '#0f5c4a', '#f2a93b'],
  b: ['#fff6e6', '#b5761a', '#0f5c4a'],
  c: ['#eef1fb', '#3b4f9b', '#f2a93b'],
  d: ['#fdeeee', '#a2453f', '#0f5c4a'],
  e: ['#f1f5ea', '#557a2a', '#f2a93b'],
  f: ['#eef6f8', '#1f6b80', '#f2a93b'],
};

export function roomSvg(art: RoomArt): string {
  const [bg, main, accent] = ROOM_COLOURS[art];
  return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400">
<rect width="640" height="400" fill="${bg}"/>
<rect x="0" y="300" width="640" height="100" fill="${main}" opacity="0.18"/>
<rect x="390" y="60" width="170" height="150" rx="8" fill="#ffffff" stroke="${main}" stroke-width="8"/>
<line x1="475" y1="60" x2="475" y2="210" stroke="${main}" stroke-width="6"/>
<line x1="390" y1="135" x2="560" y2="135" stroke="${main}" stroke-width="6"/>
<rect x="70" y="210" width="260" height="90" rx="14" fill="${main}"/>
<rect x="70" y="170" width="260" height="60" rx="14" fill="${main}" opacity="0.75"/>
<rect x="95" y="190" width="80" height="30" rx="10" fill="#ffffff" opacity="0.9"/>
<rect x="90" y="300" width="14" height="30" fill="${main}"/><rect x="296" y="300" width="14" height="30" fill="${main}"/>
<circle cx="560" cy="290" r="34" fill="${accent}"/>
<rect x="552" y="300" width="16" height="50" fill="${main}"/>
<rect x="80" y="70" width="110" height="70" rx="6" fill="${accent}" opacity="0.85"/>
</svg>`;
}

export const PROJECT_SVG = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400">
<rect width="640" height="400" fill="#eaf4f0"/>
<circle cx="540" cy="80" r="40" fill="#f2a93b" opacity="0.85"/>
<rect x="150" y="70" width="140" height="300" rx="8" fill="#0b3d33"/>
<rect x="310" y="120" width="140" height="250" rx="8" fill="#0f5c4a"/>
<g fill="#ffffff" opacity="0.9">
<rect x="170" y="95" width="100" height="16" rx="4"/><rect x="170" y="130" width="100" height="16" rx="4"/>
<rect x="170" y="165" width="100" height="16" rx="4"/><rect x="170" y="200" width="100" height="16" rx="4"/>
<rect x="170" y="235" width="100" height="16" rx="4"/><rect x="170" y="270" width="100" height="16" rx="4"/>
<rect x="330" y="145" width="100" height="16" rx="4"/><rect x="330" y="180" width="100" height="16" rx="4"/>
<rect x="330" y="215" width="100" height="16" rx="4"/><rect x="330" y="250" width="100" height="16" rx="4"/>
</g>
<rect x="470" y="200" width="10" height="170" fill="#b5761a"/>
<rect x="470" y="200" width="110" height="10" fill="#b5761a"/>
<rect x="560" y="210" width="4" height="40" fill="#b5761a"/>
<rect x="0" y="366" width="640" height="34" fill="#0b3d33" opacity="0.2"/>
</svg>`;

export const LOGO_SVG = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64">
<rect width="64" height="64" rx="16" fill="#0f5c4a"/>
<path d="M14 32 L32 17 L50 32" fill="none" stroke="#fff" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>
<path d="M20 30 V47 H44 V30" fill="none" stroke="#fff" stroke-width="5" stroke-linejoin="round"/>
<circle cx="32" cy="38" r="4.5" fill="#f2a93b"/>
</svg>`;
````

### C13. `src/components/ui.tsx`

````tsx
import { useState, type ReactNode } from 'react';
import {
  Pressable,
  ScrollView,
  StyleSheet,
  Text,
  TextInput,
  View,
  type StyleProp,
  type TextInputProps,
  type ViewStyle,
} from 'react-native';

import { SAMPLE_DATA_NOTE } from '../config';
import { colors, gutter, radius } from '../theme';

type ButtonVariant = 'primary' | 'outline' | 'light';

export function Button({
  label,
  onPress,
  variant = 'primary',
  style,
  accessibilityHint,
}: {
  label: string;
  onPress: () => void;
  variant?: ButtonVariant;
  style?: StyleProp<ViewStyle>;
  accessibilityHint?: string;
}) {
  return (
    <Pressable
      accessibilityRole="button"
      accessibilityHint={accessibilityHint}
      onPress={onPress}
      style={({ pressed }) => [styles.button, buttonVariants[variant], pressed && styles.pressed, style]}>
      <Text style={[styles.buttonText, variant !== 'primary' && styles.buttonTextAlt]}>{label}</Text>
    </Pressable>
  );
}

export function Chip({ label, selected, onPress }: { label: string; selected?: boolean; onPress: () => void }) {
  return (
    <Pressable
      accessibilityRole="button"
      accessibilityState={{ selected: !!selected }}
      onPress={onPress}
      style={({ pressed }) => [styles.chip, selected && styles.chipSelected, pressed && styles.pressed]}>
      <Text style={[styles.chipText, selected && styles.chipTextSelected]}>{label}</Text>
    </Pressable>
  );
}

export function ChipRow({ children }: { children: ReactNode }) {
  return (
    <ScrollView horizontal showsHorizontalScrollIndicator={false} contentContainerStyle={styles.chipRow}>
      {children}
    </ScrollView>
  );
}

export function ChipWrap({ children }: { children: ReactNode }) {
  return <View style={styles.chipWrap}>{children}</View>;
}

export function Card({ children, style }: { children: ReactNode; style?: StyleProp<ViewStyle> }) {
  return <View style={[styles.card, style]}>{children}</View>;
}

export function Section({ children, soft }: { children: ReactNode; soft?: boolean }) {
  return <View style={[styles.section, soft && styles.sectionSoft]}>{children}</View>;
}

export function SectionHeader({ eyebrow, title, lead }: { eyebrow?: string; title: string; lead?: string }) {
  return (
    <View style={styles.sectionHeader}>
      {eyebrow ? <Text style={styles.eyebrow}>{eyebrow.toUpperCase()}</Text> : null}
      <Text style={styles.h2} accessibilityRole="header">
        {title}
      </Text>
      {lead ? <Text style={styles.lead}>{lead}</Text> : null}
    </View>
  );
}

export function SampleNote() {
  return (
    <View style={styles.note}>
      <Text style={styles.noteText}>{SAMPLE_DATA_NOTE}</Text>
    </View>
  );
}

export function Tag({ label, tone = 'amber' }: { label: string; tone?: 'amber' | 'green' }) {
  return (
    <View style={[styles.tag, tone === 'green' && styles.tagGreen]}>
      <Text style={[styles.tagText, tone === 'green' && styles.tagTextGreen]}>{label}</Text>
    </View>
  );
}

export function Faq({ items }: { items: [string, string][] }) {
  const [open, setOpen] = useState<number | null>(null);
  return (
    <View style={{ gap: 10 }}>
      {items.map(([q, a], i) => (
        <View key={q} style={styles.faqItem}>
          <Pressable
            accessibilityRole="button"
            accessibilityState={{ expanded: open === i }}
            onPress={() => setOpen(open === i ? null : i)}
            style={styles.faqQ}>
            <Text style={styles.faqQText}>{q}</Text>
            <Text style={styles.faqSign}>{open === i ? '–' : '+'}</Text>
          </Pressable>
          {open === i ? <Text style={styles.faqA}>{a}</Text> : null}
        </View>
      ))}
    </View>
  );
}

export function Steps({ items }: { items: [string, string][] }) {
  return (
    <View style={{ gap: 12 }}>
      {items.map(([title, body], i) => (
        <View key={title} style={styles.step}>
          <View style={styles.stepNum}>
            <Text style={styles.stepNumText}>{i + 1}</Text>
          </View>
          <View style={{ flex: 1 }}>
            <Text style={styles.h3}>{title}</Text>
            <Text style={styles.body}>{body}</Text>
          </View>
        </View>
      ))}
    </View>
  );
}

export function Callout({
  title,
  body,
  action,
  onPress,
}: {
  title: string;
  body: string;
  action: string;
  onPress: () => void;
}) {
  return (
    <View style={styles.callout}>
      <Text style={[styles.h2, { color: colors.white }]}>{title}</Text>
      <Text style={styles.calloutBody}>{body}</Text>
      <Button label={action} variant="light" onPress={onPress} style={{ alignSelf: 'flex-start' }} />
    </View>
  );
}

export function Field({ label, ...input }: { label: string } & TextInputProps) {
  return (
    <View style={{ gap: 6 }}>
      <Text style={styles.label}>{label}</Text>
      <TextInput placeholderTextColor="#8a9893" style={styles.input} {...input} />
    </View>
  );
}

export function Row({ label, value, strong }: { label: string; value: string; strong?: boolean }) {
  return (
    <View style={styles.row}>
      <Text style={styles.rowLabel}>{label}</Text>
      <Text style={[styles.rowValue, strong && styles.rowValueStrong]}>{value}</Text>
    </View>
  );
}

export function Bullet({ children }: { children: string }) {
  return (
    <View style={styles.bullet}>
      <Text style={styles.bulletDot}>✓</Text>
      <Text style={[styles.body, { flex: 1 }]}>{children}</Text>
    </View>
  );
}

const buttonVariants = StyleSheet.create({
  primary: { backgroundColor: colors.green700, borderColor: colors.green700 },
  outline: { backgroundColor: colors.white, borderColor: colors.green700 },
  light: { backgroundColor: colors.white, borderColor: colors.white },
});

export const text = StyleSheet.create({
  h1: { fontSize: 28, lineHeight: 34, fontWeight: '800', color: colors.green900 },
  h2: { fontSize: 22, lineHeight: 28, fontWeight: '800', color: colors.green900 },
  h3: { fontSize: 17, lineHeight: 22, fontWeight: '700', color: colors.green900 },
  body: { fontSize: 15, lineHeight: 22, color: colors.muted },
  lead: { fontSize: 16, lineHeight: 24, color: colors.muted },
  price: { fontSize: 22, fontWeight: '800', color: colors.green900 },
});

const styles = StyleSheet.create({
  ...text,
  button: {
    minHeight: 48,
    paddingHorizontal: 18,
    paddingVertical: 12,
    borderRadius: 10,
    borderWidth: 2,
    alignItems: 'center',
    justifyContent: 'center',
  },
  buttonText: { color: colors.white, fontWeight: '700', fontSize: 16, textAlign: 'center' },
  buttonTextAlt: { color: colors.green900 },
  pressed: { opacity: 0.8 },
  chip: {
    minHeight: 40,
    paddingHorizontal: 14,
    paddingVertical: 8,
    borderRadius: 999,
    borderWidth: 1,
    borderColor: colors.line,
    backgroundColor: colors.white,
    justifyContent: 'center',
  },
  chipSelected: { backgroundColor: colors.green700, borderColor: colors.green700 },
  chipText: { fontSize: 14, fontWeight: '600', color: colors.green900 },
  chipTextSelected: { color: colors.white },
  chipRow: { gap: 8, paddingHorizontal: gutter },
  chipWrap: { flexDirection: 'row', flexWrap: 'wrap', gap: 8 },
  card: {
    backgroundColor: colors.white,
    borderRadius: radius,
    borderWidth: 1,
    borderColor: colors.line,
    padding: 18,
    gap: 8,
  },
  section: { paddingHorizontal: gutter, paddingVertical: 28, gap: 14 },
  sectionSoft: { backgroundColor: colors.bgSoft },
  sectionHeader: { gap: 6 },
  eyebrow: { fontSize: 12, fontWeight: '700', letterSpacing: 1, color: colors.green600 },
  note: {
    backgroundColor: colors.amber50,
    borderColor: colors.amberLine,
    borderWidth: 1,
    borderRadius: 10,
    padding: 10,
    marginHorizontal: gutter,
    marginTop: 12,
  },
  noteText: { fontSize: 13, lineHeight: 18, color: colors.amberText },
  tag: {
    alignSelf: 'flex-start',
    backgroundColor: colors.amber50,
    borderColor: colors.amberLine,
    borderWidth: 1,
    borderRadius: 999,
    paddingHorizontal: 9,
    paddingVertical: 3,
  },
  tagGreen: { backgroundColor: colors.green50, borderColor: colors.greenLine },
  tagText: { fontSize: 12, fontWeight: '700', color: colors.amberText },
  tagTextGreen: { color: colors.green700 },
  faqItem: { backgroundColor: colors.white, borderColor: colors.line, borderWidth: 1, borderRadius: 12 },
  faqQ: { flexDirection: 'row', alignItems: 'center', gap: 12, padding: 16, minHeight: 48 },
  faqQText: { flex: 1, fontSize: 15, fontWeight: '700', color: colors.green900 },
  faqSign: { fontSize: 20, fontWeight: '700', color: colors.green700 },
  faqA: { paddingHorizontal: 16, paddingBottom: 16, fontSize: 15, lineHeight: 22, color: colors.muted },
  step: {
    flexDirection: 'row',
    gap: 12,
    backgroundColor: colors.white,
    borderColor: colors.line,
    borderWidth: 1,
    borderRadius: radius,
    padding: 16,
  },
  stepNum: {
    width: 32,
    height: 32,
    borderRadius: 16,
    backgroundColor: colors.green700,
    alignItems: 'center',
    justifyContent: 'center',
  },
  stepNumText: { color: colors.white, fontWeight: '800' },
  callout: { backgroundColor: colors.green900, borderRadius: 18, padding: 20, gap: 10 },
  calloutBody: { fontSize: 15, lineHeight: 22, color: '#d6e7e1' },
  label: { fontSize: 14, fontWeight: '700', color: colors.ink },
  input: {
    minHeight: 48,
    borderWidth: 1,
    borderColor: '#c9d4cf',
    borderRadius: 10,
    paddingHorizontal: 14,
    fontSize: 17,
    color: colors.ink,
    backgroundColor: colors.white,
  },
  row: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'baseline', gap: 12, paddingVertical: 4 },
  rowLabel: { flex: 1, fontSize: 15, color: colors.muted },
  rowValue: { fontSize: 15, fontWeight: '700', color: colors.green900 },
  rowValueStrong: { fontSize: 20, fontWeight: '800' },
  bullet: { flexDirection: 'row', gap: 8 },
  bulletDot: { color: colors.green600, fontWeight: '800', fontSize: 15, lineHeight: 22 },
});
````

### C14. `src/components/icons.tsx`

````tsx
import type { ColorValue } from 'react-native';
import Svg, { Circle, Path, Rect } from 'react-native-svg';

type IconProps = { color: ColorValue; size?: number };

export function HomeIcon({ color, size = 24 }: IconProps) {
  return (
    <Svg width={size} height={size} viewBox="0 0 24 24" fill="none">
      <Path d="M3 11.5 12 4l9 7.5" stroke={color} strokeWidth={2} strokeLinecap="round" strokeLinejoin="round" />
      <Path d="M5.5 10v9.5h13V10" stroke={color} strokeWidth={2} strokeLinejoin="round" />
      <Rect x={10} y={13.5} width={4} height={6} rx={1} fill={color} />
    </Svg>
  );
}

export function KeyIcon({ color, size = 24 }: IconProps) {
  return (
    <Svg width={size} height={size} viewBox="0 0 24 24" fill="none">
      <Circle cx={8} cy={12} r={4} stroke={color} strokeWidth={2} />
      <Path d="M12 12h9M18 12v3M21 12v2" stroke={color} strokeWidth={2} strokeLinecap="round" />
    </Svg>
  );
}

export function BuildingIcon({ color, size = 24 }: IconProps) {
  return (
    <Svg width={size} height={size} viewBox="0 0 24 24" fill="none">
      <Rect x={4} y={3} width={10} height={18} rx={1.5} stroke={color} strokeWidth={2} />
      <Path d="M14 9h5a1 1 0 0 1 1 1v11H14" stroke={color} strokeWidth={2} strokeLinejoin="round" />
      <Path d="M7.5 7h3M7.5 11h3M7.5 15h3" stroke={color} strokeWidth={2} strokeLinecap="round" />
    </Svg>
  );
}

export function ChatIcon({ color, size = 24 }: IconProps) {
  return (
    <Svg width={size} height={size} viewBox="0 0 24 24" fill="none">
      <Path
        d="M4 5.5A1.5 1.5 0 0 1 5.5 4h13A1.5 1.5 0 0 1 20 5.5v9a1.5 1.5 0 0 1-1.5 1.5H10l-4.5 4v-4h0A1.5 1.5 0 0 1 4 14.5z"
        stroke={color}
        strokeWidth={2}
        strokeLinejoin="round"
      />
      <Path d="M8 9h8M8 12h5" stroke={color} strokeWidth={2} strokeLinecap="round" />
    </Svg>
  );
}

export function PhoneIcon({ color, size = 22 }: IconProps) {
  return (
    <Svg width={size} height={size} viewBox="0 0 24 24" fill="none">
      <Path
        d="M6.6 3.5h2.6l1.4 4-2 1.3a11 11 0 0 0 6.6 6.6l1.3-2 4 1.4v2.6a2 2 0 0 1-2.2 2A16.5 16.5 0 0 1 4.6 5.7a2 2 0 0 1 2-2.2z"
        stroke={color}
        strokeWidth={2}
        strokeLinejoin="round"
      />
    </Svg>
  );
}
````

### C15. `src/components/ListingCard.tsx`

````tsx
import { router } from 'expo-router';
import { Pressable, StyleSheet, Text, View } from 'react-native';
import { SvgXml } from 'react-native-svg';

import { roomSvg } from '../data/art';
import { areaName, DEPOSIT_MONTHS, type Listing } from '../data/listings';
import { inr } from '../lib/format';
import { colors, radius } from '../theme';
import { Tag } from './ui';

export function ListingCard({ listing }: { listing: Listing }) {
  return (
    <Pressable
      accessibilityRole="button"
      accessibilityLabel={`${listing.title}, ${areaName(listing.area)}, ${inr(listing.rent)} a month`}
      onPress={() => router.push({ pathname: '/listing/[id]', params: { id: listing.id } })}
      style={({ pressed }) => [styles.card, pressed && { opacity: 0.85 }]}>
      <View style={styles.art}>
        <SvgXml xml={roomSvg(listing.art)} width="100%" height="100%" preserveAspectRatio="xMidYMid slice" />
      </View>
      <View style={styles.body}>
        <Tag label={`Sample listing · ${listing.id}`} />
        <Text style={styles.title}>{listing.title}</Text>
        <Text style={styles.area}>{areaName(listing.area)}</Text>
        <Text style={styles.rent}>
          {inr(listing.rent)} <Text style={styles.per}>/ month</Text>
        </Text>
        <Text style={styles.meta}>
          {listing.kind} · {listing.furnishing}
        </Text>
        <Text style={styles.meta}>
          Deposit {inr(listing.rent * DEPOSIT_MONTHS)} · For {listing.bestFor.toLowerCase()} · Available{' '}
          {listing.available === 'Now' ? 'now' : listing.available}
        </Text>
      </View>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: colors.white,
    borderRadius: radius,
    borderWidth: 1,
    borderColor: colors.line,
    overflow: 'hidden',
  },
  art: { width: '100%', aspectRatio: 16 / 9, backgroundColor: colors.green50 },
  body: { padding: 16, gap: 4 },
  title: { fontSize: 17, lineHeight: 22, fontWeight: '700', color: colors.green900, marginTop: 6 },
  area: { fontSize: 14, color: colors.green600, fontWeight: '600' },
  rent: { fontSize: 22, fontWeight: '800', color: colors.green900, marginTop: 4 },
  per: { fontSize: 14, fontWeight: '500', color: colors.muted },
  meta: { fontSize: 14, lineHeight: 20, color: colors.muted },
});
````

### C16. `src/app/_layout.tsx`

````tsx
import { Stack } from 'expo-router';
import { StatusBar } from 'expo-status-bar';

import { colors } from '../theme';

export default function RootLayout() {
  return (
    <>
      <StatusBar style="dark" />
      <Stack
        screenOptions={{
          headerTintColor: colors.green900,
          headerTitleStyle: { fontWeight: '700' },
          headerStyle: { backgroundColor: colors.white },
          contentStyle: { backgroundColor: colors.bg },
        }}>
        <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
        <Stack.Screen name="listing/[id]" options={{ title: 'Home details', headerBackTitle: 'Back' }} />
      </Stack>
    </>
  );
}
````

### C17. `src/app/(tabs)/_layout.tsx`

````tsx
import { Tabs } from 'expo-router';

import { BuildingIcon, ChatIcon, HomeIcon, KeyIcon } from '../../components/icons';
import { colors } from '../../theme';

export default function TabsLayout() {
  return (
    <Tabs
      screenOptions={{
        tabBarActiveTintColor: colors.green700,
        tabBarInactiveTintColor: colors.muted,
        tabBarLabelStyle: { fontSize: 12, fontWeight: '600' },
        headerTintColor: colors.green900,
        headerTitleStyle: { fontWeight: '800', color: colors.green900 },
        headerShadowVisible: false,
        sceneStyle: { backgroundColor: colors.bg },
      }}>
      <Tabs.Screen
        name="index"
        options={{ title: 'Rent', headerTitle: 'Parabot', tabBarIcon: ({ color }) => <HomeIcon color={color} /> }}
      />
      <Tabs.Screen
        name="owners"
        options={{ title: 'Owners', headerTitle: 'For owners', tabBarIcon: ({ color }) => <KeyIcon color={color} /> }}
      />
      <Tabs.Screen
        name="buy"
        options={{ title: 'Buy', headerTitle: 'Buy a new home', tabBarIcon: ({ color }) => <BuildingIcon color={color} /> }}
      />
      <Tabs.Screen
        name="contact"
        options={{ title: 'Contact', headerTitle: 'Talk to us', tabBarIcon: ({ color }) => <ChatIcon color={color} /> }}
      />
    </Tabs>
  );
}
````

### C18. `src/app/(tabs)/index.tsx`

````tsx
import { useMemo, useState } from 'react';
import { FlatList, StyleSheet, Text, View } from 'react-native';

import { ListingCard } from '../../components/ListingCard';
import { Callout, Chip, ChipRow, SampleNote, text } from '../../components/ui';
import { AREAS, BUDGETS, LISTINGS, type AreaId, type BudgetId, type HomeKind } from '../../data/listings';
import { openWhatsApp } from '../../lib/contact';
import { colors, gutter } from '../../theme';

const KINDS: ('All' | HomeKind)[] = ['All', 'Shared bed', 'Private room', 'Whole home'];

export default function RentScreen() {
  const [kind, setKind] = useState<'All' | HomeKind>('All');
  const [area, setArea] = useState<AreaId | 'all'>('all');
  const [budget, setBudget] = useState<BudgetId>('any');

  const results = useMemo(() => {
    const b = BUDGETS.find((x) => x.id === budget) ?? BUDGETS[0];
    return LISTINGS.filter(
      (l) =>
        (kind === 'All' || l.kind === kind) &&
        (area === 'all' || l.area === area) &&
        l.rent >= b.min &&
        l.rent <= b.max,
    );
  }, [kind, area, budget]);

  const clearFilters = () => {
    setKind('All');
    setArea('all');
    setBudget('any');
  };

  return (
    <FlatList
      data={results}
      keyExtractor={(l) => l.id}
      contentContainerStyle={styles.list}
      ItemSeparatorComponent={() => <View style={{ height: 14 }} />}
      renderItem={({ item }) => (
        <View style={styles.item}>
          <ListingCard listing={item} />
        </View>
      )}
      ListHeaderComponent={
        <View>
          <View style={styles.hero}>
            <Text style={styles.eyebrow}>HOMES FOR RENT IN BENGALURU</Text>
            <Text style={text.h1}>Rent without paying a broker</Text>
            <Text style={text.lead}>
              Flats, private rooms and shared beds, all visited by our team. Book a visit on WhatsApp.
            </Text>
          </View>
          <View style={styles.filters}>
            <Text style={styles.filterLabel}>Type of home</Text>
            <ChipRow>
              {KINDS.map((k) => (
                <Chip key={k} label={k === 'All' ? 'All homes' : k} selected={kind === k} onPress={() => setKind(k)} />
              ))}
            </ChipRow>
            <Text style={styles.filterLabel}>Area</Text>
            <ChipRow>
              <Chip label="All areas" selected={area === 'all'} onPress={() => setArea('all')} />
              {AREAS.map((a) => (
                <Chip key={a.id} label={a.name} selected={area === a.id} onPress={() => setArea(a.id)} />
              ))}
            </ChipRow>
            <Text style={styles.filterLabel}>Monthly rent</Text>
            <ChipRow>
              {BUDGETS.map((b) => (
                <Chip key={b.id} label={b.label} selected={budget === b.id} onPress={() => setBudget(b.id)} />
              ))}
            </ChipRow>
          </View>
          <Text style={styles.count} accessibilityLiveRegion="polite">
            {results.length} {results.length === 1 ? 'home' : 'homes'} found
          </Text>
        </View>
      }
      ListEmptyComponent={
        <View style={[styles.item, styles.empty]}>
          <Text style={text.h3}>No homes match these filters</Text>
          <Text style={text.body}>Try another area or budget, or tell us what you need and we’ll look for you.</Text>
          <Chip label="Clear filters" onPress={clearFilters} />
        </View>
      }
      ListFooterComponent={
        <View style={{ marginTop: 24 }}>
          <View style={styles.item}>
            <Callout
              title="Can't find the right home?"
              body="Tell us your area, budget and move-in date. We'll send you homes that match, usually the same day."
              action="Tell us on WhatsApp"
              onPress={() =>
                openWhatsApp('Hi Parabot, I am looking for a home to rent. Area: , Budget: , Move-in date: ')
              }
            />
          </View>
          <SampleNote />
        </View>
      }
    />
  );
}

const styles = StyleSheet.create({
  list: { paddingBottom: 32, backgroundColor: colors.bg },
  hero: { paddingHorizontal: gutter, paddingTop: 16, paddingBottom: 8, gap: 8, backgroundColor: colors.green50 },
  eyebrow: { fontSize: 12, fontWeight: '700', letterSpacing: 1, color: colors.green600 },
  filters: { paddingTop: 12, paddingBottom: 4, gap: 8, backgroundColor: colors.green50 },
  filterLabel: { paddingHorizontal: gutter, fontSize: 13, fontWeight: '700', color: colors.ink, marginTop: 4 },
  count: { paddingHorizontal: gutter, paddingTop: 16, paddingBottom: 10, fontSize: 14, fontWeight: '600', color: colors.muted },
  item: { paddingHorizontal: gutter },
  empty: { gap: 8, alignItems: 'flex-start' },
});
````

### C19. `src/app/listing/[id].tsx`

````tsx
import { Stack, useLocalSearchParams } from 'expo-router';
import { useState } from 'react';
import { Pressable, ScrollView, StyleSheet, Text, View } from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';
import { SvgXml } from 'react-native-svg';

import { PhoneIcon } from '../../components/icons';
import { Button, Card, Chip, ChipWrap, Row, SampleNote, Tag, text } from '../../components/ui';
import { roomSvg } from '../../data/art';
import { AGREEMENT, amenitiesFor, AREAS, DEPOSIT_MONTHS, getListing, MIN_STAY } from '../../data/listings';
import { callUs, openWhatsApp } from '../../lib/contact';
import { inr } from '../../lib/format';
import { colors, gutter } from '../../theme';

const VISIT_TIMES = ['Today', 'Tomorrow', 'This weekend', 'Next week'];

export default function ListingScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const listing = getListing(String(id));
  const insets = useSafeAreaInsets();
  const [when, setWhen] = useState(VISIT_TIMES[1]);

  if (!listing) {
    return (
      <View style={[styles.pad, { gap: 8 }]}>
        <Stack.Screen options={{ title: 'Not found' }} />
        <Text style={text.h2}>This home is no longer listed</Text>
        <Text style={text.body}>It may have been rented. Go back to see other homes.</Text>
      </View>
    );
  }

  const area = AREAS.find((a) => a.id === listing.area);
  const deposit = listing.rent * DEPOSIT_MONTHS;
  const book = () =>
    openWhatsApp(
      `Hi Parabot, I'd like to visit ${listing.id}: ${listing.title}, ${area?.name ?? ''}. Preferred time: ${when}.`,
    );

  return (
    <View style={{ flex: 1, backgroundColor: colors.bg }}>
      <Stack.Screen options={{ title: listing.id }} />
      <ScrollView contentContainerStyle={{ paddingBottom: 120 }}>
        <View style={styles.art}>
          <SvgXml xml={roomSvg(listing.art)} width="100%" height="100%" preserveAspectRatio="xMidYMid slice" />
        </View>
        <View style={[styles.pad, { gap: 6 }]}>
          <Tag label={`Sample listing · ${listing.id}`} />
          <Text style={text.h2}>{listing.title}</Text>
          <Text style={styles.area}>{area?.name}, Bengaluru</Text>
          <Text style={[text.price, { marginTop: 4 }]}>
            {inr(listing.rent)} <Text style={styles.per}>/ month</Text>
          </Text>
        </View>

        <View style={styles.pad}>
          <Card>
            <Text style={text.h3}>The basics</Text>
            <Row label="Type" value={listing.kind} />
            <Row label="Furnishing" value={listing.furnishing} />
            <Row label="Best for" value={listing.bestFor} />
            <Row label="Available" value={listing.available} />
            <Row label="Minimum stay" value={MIN_STAY} />
            <Row label="Agreement" value={AGREEMENT} />
          </Card>
        </View>

        <View style={styles.pad}>
          <Card>
            <Text style={text.h3}>What you pay</Text>
            <Row label="Monthly rent" value={inr(listing.rent)} />
            <Row label={`Refundable deposit (${DEPOSIT_MONTHS} months)`} value={inr(deposit)} />
            <Row label="Brokerage" value="₹0" />
            <Row label="To move in" value={inr(deposit + listing.rent)} strong />
            <Text style={styles.small}>
              You get a photo report at move-in, so any deposit deduction at move-out is shown and explained.
            </Text>
          </Card>
        </View>

        <View style={[styles.pad, { gap: 10 }]}>
          <Text style={text.h3}>What’s included</Text>
          <ChipWrap>
            {amenitiesFor(listing).map((a) => (
              <View key={a} style={styles.amenity}>
                <Text style={styles.amenityText}>{a}</Text>
              </View>
            ))}
          </ChipWrap>
        </View>

        {area ? (
          <View style={[styles.pad, { gap: 6 }]}>
            <Text style={text.h3}>About {area.name}</Text>
            <Text style={text.body}>{area.intro}</Text>
          </View>
        ) : null}

        <View style={[styles.pad, { gap: 10 }]}>
          <Text style={text.h3}>When would you like to visit?</Text>
          <ChipWrap>
            {VISIT_TIMES.map((t) => (
              <Chip key={t} label={t} selected={when === t} onPress={() => setWhen(t)} />
            ))}
          </ChipWrap>
        </View>
        <SampleNote />
      </ScrollView>

      <View style={[styles.bar, { paddingBottom: Math.max(insets.bottom, 12) }]}>
        <Pressable
          accessibilityRole="button"
          accessibilityLabel="Call Parabot"
          onPress={callUs}
          style={({ pressed }) => [styles.call, pressed && { opacity: 0.8 }]}>
          <PhoneIcon color={colors.green700} />
        </Pressable>
        <Button label="Book a visit on WhatsApp" onPress={book} style={{ flex: 1 }} />
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  pad: { paddingHorizontal: gutter, paddingTop: 16 },
  art: { width: '100%', aspectRatio: 16 / 10, backgroundColor: colors.green50 },
  area: { fontSize: 15, fontWeight: '600', color: colors.green600 },
  per: { fontSize: 15, fontWeight: '500', color: colors.muted },
  small: { fontSize: 13, lineHeight: 19, color: colors.muted, marginTop: 6 },
  amenity: {
    backgroundColor: colors.green50,
    borderRadius: 999,
    paddingHorizontal: 12,
    paddingVertical: 6,
  },
  amenityText: { fontSize: 14, color: colors.green900, fontWeight: '600' },
  bar: {
    position: 'absolute',
    left: 0,
    right: 0,
    bottom: 0,
    flexDirection: 'row',
    gap: 10,
    paddingHorizontal: gutter,
    paddingTop: 12,
    backgroundColor: colors.white,
    borderTopWidth: 1,
    borderTopColor: colors.line,
  },
  call: {
    width: 52,
    height: 48,
    borderRadius: 10,
    borderWidth: 2,
    borderColor: colors.green700,
    alignItems: 'center',
    justifyContent: 'center',
  },
});
````

### C20. `src/app/(tabs)/owners.tsx`

````tsx
import { useState } from 'react';
import { KeyboardAvoidingView, Platform, ScrollView, StyleSheet, Text, View } from 'react-native';

import {
  Bullet,
  Button,
  Callout,
  Card,
  Chip,
  ChipWrap,
  Faq,
  Field,
  Row,
  SampleNote,
  Section,
  SectionHeader,
  Steps,
  Tag,
  text,
} from '../../components/ui';
import { FEES } from '../../config';
import { AREAS } from '../../data/listings';
import { ownerEstimate } from '../../lib/calc';
import { openWhatsApp } from '../../lib/contact';
import { inr, parseNumber } from '../../lib/format';
import { colors, gutter } from '../../theme';

const PLANS = [
  {
    name: 'Tenant Find',
    price: "Half a month's rent",
    unit: 'one-time, when the tenant moves in',
    features: ['Photos, listing and visits', 'Tenant ID, employment and police checks', 'E-stamped rental agreement', 'Move-in report with photos'],
  },
  {
    name: 'Full Management',
    price: `${Math.round(FEES.fullManagementRate * 100)}% of rent`,
    unit: 'each month, from rent collected',
    popular: true,
    features: ['Everything in Tenant Find', 'Rent paid to you by the 7th', 'Repairs and maintenance handled', 'Move-out inspection and deposit settlement', 'New tenant found at no extra fee'],
  },
  {
    name: 'Room by Room',
    price: `${Math.round(FEES.roomByRoomRate * 100)}% of rent`,
    unit: 'each month, from rent collected',
    features: ['Everything in Full Management', 'Each room let separately to checked professionals', 'Furnishing advice and house rules', 'Common-area cleaning arranged'],
  },
];

const BHK = ['1 BHK', '2 BHK', '3 BHK', '4+ BHK'];

export default function OwnersScreen() {
  const [rentText, setRentText] = useState('30000');
  const estimate = ownerEstimate(parseNumber(rentText));

  const [name, setName] = useState('');
  const [phone, setPhone] = useState('');
  const [area, setArea] = useState<string>('');
  const [bhk, setBhk] = useState<string>('');
  const [expected, setExpected] = useState('');
  const [plan, setPlan] = useState<string>('Full Management');
  const [error, setError] = useState('');

  const submit = () => {
    const digits = phone.replace(/\D/g, '');
    if (!name.trim() || digits.length < 10 || !area || !bhk) {
      setError('Add your name, a 10-digit phone number, the area and the BHK.');
      return;
    }
    setError('');
    openWhatsApp(
      [
        'Hi Parabot, I want to list my property.',
        `Name: ${name.trim()}`,
        `Phone: ${phone.trim()}`,
        `Area: ${area}`,
        `Size: ${bhk}`,
        `Expected rent: ${expected ? inr(parseNumber(expected)) : 'Not sure'}`,
        `Plan: ${plan}`,
      ].join('\n'),
    );
  };

  return (
    <KeyboardAvoidingView style={{ flex: 1 }} behavior={Platform.OS === 'ios' ? 'padding' : undefined}>
      <ScrollView keyboardShouldPersistTaps="handled" contentContainerStyle={{ paddingBottom: 32 }}>
        <View style={styles.hero}>
          <Text style={styles.eyebrow}>FOR PROPERTY OWNERS</Text>
          <Text style={text.h1}>Rent out your Bengaluru home. We handle the rest.</Text>
          <Text style={text.lead}>
            We find and check tenants, collect the rent, look after repairs and settle the deposit at move-out. No
            upfront fee and no lock-in.
          </Text>
          <View style={{ gap: 6, marginTop: 4 }}>
            <Bullet>No upfront fee</Bullet>
            <Bullet>Tenant police verification</Bullet>
            <Bullet>Leave any time with 30 days’ notice</Bullet>
          </View>
        </View>

        <Section>
          <SectionHeader eyebrow="Plans and fees" title="Simple, published pricing" lead={`GST at ${Math.round(FEES.gst * 100)}% applies to all fees.`} />
          {PLANS.map((p) => (
            <Card key={p.name} style={p.popular ? styles.popular : undefined}>
              {p.popular ? <Tag label="Most popular" tone="green" /> : null}
              <Text style={text.h3}>{p.name}</Text>
              <Text style={styles.planPrice}>{p.price}</Text>
              <Text style={styles.planUnit}>{p.unit}</Text>
              <View style={{ gap: 4 }}>
                {p.features.map((f) => (
                  <Bullet key={f}>{f}</Bullet>
                ))}
              </View>
            </Card>
          ))}
          <Text style={styles.small}>Sample fees. Set your own rates in src/config.ts before launch.</Text>
        </Section>

        <Section soft>
          <SectionHeader eyebrow="Rent calculator" title="See what you'd earn" />
          <Card>
            <Field
              label="Expected monthly rent (₹)"
              value={rentText}
              onChangeText={setRentText}
              keyboardType="number-pad"
              inputMode="numeric"
              accessibilityLabel="Expected monthly rent in rupees"
            />
            <View style={styles.result}>
              <Row label="Tenant Find fee (one-time, incl. GST)" value={inr(estimate.tenantFindFee)} />
              <Row label="Full Management fee (monthly, incl. GST)" value={inr(estimate.managementFee)} />
              <Row label="You receive each month" value={inr(estimate.managementPayout)} strong />
              <Row label={`Over an ${FEES.agreementMonths}-month agreement`} value={inr(estimate.agreementPayout)} />
            </View>
          </Card>
        </Section>

        <Section>
          <SectionHeader eyebrow="List your property" title="Tell us about your home" lead="We'll call you back to arrange a visit. Sending opens WhatsApp with your details filled in." />
          <Card style={{ gap: 14 }}>
            <Field label="Your name" value={name} onChangeText={setName} autoComplete="name" textContentType="name" placeholder="Full name" />
            <Field label="Phone number" value={phone} onChangeText={setPhone} keyboardType="phone-pad" inputMode="tel" autoComplete="tel" textContentType="telephoneNumber" placeholder="10-digit mobile number" />
            <View style={{ gap: 6 }}>
              <Text style={styles.label}>Area</Text>
              <ChipWrap>
                {AREAS.map((a) => (
                  <Chip key={a.id} label={a.name} selected={area === a.name} onPress={() => setArea(a.name)} />
                ))}
                <Chip label="Other area" selected={area === 'Other'} onPress={() => setArea('Other')} />
              </ChipWrap>
            </View>
            <View style={{ gap: 6 }}>
              <Text style={styles.label}>Size</Text>
              <ChipWrap>
                {BHK.map((b) => (
                  <Chip key={b} label={b} selected={bhk === b} onPress={() => setBhk(b)} />
                ))}
              </ChipWrap>
            </View>
            <Field label="Expected rent (₹ a month, optional)" value={expected} onChangeText={setExpected} keyboardType="number-pad" inputMode="numeric" placeholder="e.g. 30000" />
            <View style={{ gap: 6 }}>
              <Text style={styles.label}>Plan</Text>
              <ChipWrap>
                {PLANS.map((p) => (
                  <Chip key={p.name} label={p.name} selected={plan === p.name} onPress={() => setPlan(p.name)} />
                ))}
              </ChipWrap>
            </View>
            {error ? (
              <Text style={styles.error} accessibilityLiveRegion="polite">
                {error}
              </Text>
            ) : null}
            <Button label="Send on WhatsApp" onPress={submit} />
          </Card>
        </Section>

        <Section soft>
          <SectionHeader eyebrow="How it works" title="Listed in five steps" />
          <Steps
            items={[
              ['Message us', 'Send your area, BHK and expected rent.'],
              ['Home visit', 'We visit, photograph the home and suggest the right rent.'],
              ['Sign online', 'Choose a plan and sign the agreement online.'],
              ['Tenant moves in', 'We list the home, run visits and check every tenant.'],
              ['Get paid', 'Rent reaches your bank account by the 7th of every month.'],
            ]}
          />
        </Section>

        <View style={{ paddingHorizontal: gutter, paddingTop: 28 }}>
          <Callout
            title="Switching from another rental manager?"
            body="We take over your tenancy with no lock-in, re-list the home for free if it's empty, and you can leave with 30 days’ notice."
            action="Switch to Parabot"
            onPress={() => openWhatsApp('Hi Parabot, I want to switch my property to Parabot.')}
          />
        </View>

        <Section>
          <SectionHeader eyebrow="Questions" title="Owner questions" />
          <Faq
            items={[
              ['Is listing free?', 'There is no upfront fee. You pay only once a tenant moves in: a one-time fee on Tenant Find, or a share of the rent collected on Full Management and Room by Room.'],
              ['When do I get the rent?', 'By the 7th of each month, once the tenant has paid. We chase late payments, and your monthly statement shows every rupee.'],
              ['How do you check tenants?', 'We check government ID and employment or college, take a reference from the last landlord where possible, and run police verification.'],
              ['Who pays society maintenance?', 'You decide before listing: it is either included in the rent or paid by the tenant. Either way, it is written into the agreement.'],
              ['Can I end the contract?', "Yes. Give 30 days’ notice. There is no exit fee."],
            ]}
          />
        </Section>
        <SampleNote />
      </ScrollView>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  hero: { paddingHorizontal: gutter, paddingTop: 16, paddingBottom: 20, gap: 8, backgroundColor: colors.green50 },
  eyebrow: { fontSize: 12, fontWeight: '700', letterSpacing: 1, color: colors.green600 },
  popular: { borderColor: colors.green700, borderWidth: 2 },
  planPrice: { fontSize: 24, fontWeight: '800', color: colors.green900 },
  planUnit: { fontSize: 14, color: colors.muted, marginBottom: 4 },
  small: { fontSize: 13, color: colors.muted },
  result: { backgroundColor: colors.green50, borderRadius: 12, padding: 14, marginTop: 6, gap: 2 },
  label: { fontSize: 14, fontWeight: '700', color: colors.ink },
  error: { color: '#a2453f', fontSize: 14, fontWeight: '600' },
});
````

### C21. `src/app/(tabs)/buy.tsx`

````tsx
import { useState } from 'react';
import { KeyboardAvoidingView, Platform, ScrollView, StyleSheet, Text, View } from 'react-native';
import { SvgXml } from 'react-native-svg';

import { Bullet, Button, Card, Faq, Field, Row, SampleNote, Section, SectionHeader, Steps, Tag, text } from '../../components/ui';
import { PROJECT_SVG } from '../../data/art';
import { PROJECTS } from '../../data/listings';
import { emi } from '../../lib/calc';
import { openWhatsApp } from '../../lib/contact';
import { inr, parseNumber } from '../../lib/format';
import { colors, gutter, radius } from '../../theme';

export default function BuyScreen() {
  const [price, setPrice] = useState('90');
  const [down, setDown] = useState('20');
  const [rate, setRate] = useState('8.5');
  const [years, setYears] = useState('20');
  const [rent, setRent] = useState('35000');

  const loan = parseNumber(price) * 100000 * (1 - Math.min(100, parseNumber(down)) / 100);
  const monthly = emi(loan, parseNumber(rate), parseNumber(years));
  const currentRent = parseNumber(rent);
  const gap = monthly - currentRent;

  return (
    <KeyboardAvoidingView style={{ flex: 1 }} behavior={Platform.OS === 'ios' ? 'padding' : undefined}>
      <ScrollView keyboardShouldPersistTaps="handled" contentContainerStyle={{ paddingBottom: 32 }}>
        <View style={styles.hero}>
          <Text style={styles.eyebrow}>BUY A NEW HOME</Text>
          <Text style={text.h1}>Ready to stop renting?</Text>
          <Text style={text.lead}>
            We compare new projects for you, arrange site visits and help with the home loan and paperwork. As a
            channel partner, we’re paid by the developer, so our help costs you nothing.
          </Text>
          <View style={{ gap: 6 }}>
            <Bullet>Only RERA-registered projects</Bullet>
            <Bullet>Free site visits</Bullet>
            <Bullet>Home loan help</Bullet>
          </View>
          <Button
            label="Talk to a home advisor"
            onPress={() => openWhatsApp('Hi Parabot, I want to buy a home. Budget: , Preferred area: ')}
            style={{ marginTop: 6 }}
          />
        </View>

        <Section>
          <SectionHeader eyebrow="Featured projects" title="New homes we can show you this week" />
          {PROJECTS.map((p) => (
            <View key={p.id} style={styles.project}>
              <View style={styles.art}>
                <SvgXml xml={PROJECT_SVG} width="100%" height="100%" preserveAspectRatio="xMidYMid slice" />
              </View>
              <View style={{ padding: 16, gap: 4 }}>
                <Tag label="Sample project" />
                <Text style={[text.h3, { marginTop: 6 }]}>
                  {p.title} · {p.location}
                </Text>
                <Text style={text.price}>{p.price}</Text>
                <Text style={text.body}>{p.status}</Text>
                <Text style={text.body}>Project RERA no.: add before publishing</Text>
                <Button
                  label="Plan a site visit"
                  variant="outline"
                  style={{ marginTop: 8 }}
                  onPress={() => openWhatsApp(`Hi Parabot, I would like a site visit: ${p.title.replace('&', 'and')}, ${p.location}.`)}
                />
              </View>
            </View>
          ))}
        </Section>

        <Section soft>
          <SectionHeader
            eyebrow="Rent vs buy"
            title="Compare your rent with a home loan EMI"
            lead="A guide only. Banks set the final rate and loan amount."
          />
          <Card style={{ gap: 12 }}>
            <Field label="Home price (₹ lakh)" value={price} onChangeText={setPrice} keyboardType="decimal-pad" inputMode="decimal" />
            <Field label="Down payment (%)" value={down} onChangeText={setDown} keyboardType="decimal-pad" inputMode="decimal" />
            <Field label="Interest rate (% a year)" value={rate} onChangeText={setRate} keyboardType="decimal-pad" inputMode="decimal" />
            <Field label="Loan term (years)" value={years} onChangeText={setYears} keyboardType="number-pad" inputMode="numeric" />
            <Field label="Your rent today (₹ a month)" value={rent} onChangeText={setRent} keyboardType="number-pad" inputMode="numeric" />
            <View style={styles.result}>
              <Row label="Loan amount" value={inr(loan)} />
              <Row label="Monthly EMI" value={inr(monthly)} strong />
              <Row label="Your rent today" value={inr(currentRent)} />
              <Row label="EMI compared with rent" value={`${inr(Math.abs(gap))} ${gap >= 0 ? 'more' : 'less'}`} />
            </View>
            <Text style={styles.small}>Unlike rent, every EMI builds ownership of your home.</Text>
          </Card>
        </Section>

        <Section>
          <SectionHeader eyebrow="How we help" title="From shortlist to registration" />
          <Steps
            items={[
              ['Shortlist', 'Tell us your budget, area and timeline. We shortlist RERA-registered projects that fit.'],
              ['Site visits', 'We plan visits to several projects in one day and come along to ask the hard questions.'],
              ['Offer and loan', 'We help you compare offers and connect you with banks for the best loan terms.'],
              ['Paperwork', 'We help with the booking, the agreement for sale and registration.'],
            ]}
          />
        </Section>

        <Section soft>
          <SectionHeader eyebrow="Questions" title="Buying with Parabot" />
          <Faq
            items={[
              ['What is a channel partner?', 'A real estate agent appointed by developers to help sell their projects. The developer pays our fee when you buy, so our help costs you nothing.'],
              ['Will I pay more than booking directly?', "No. You pay the developer's price. Our fee comes from the developer, not from you."],
              ['How do I check a project is RERA-registered?', 'Search for the project name or RERA number on the Karnataka RERA website, rera.karnataka.gov.in. We only show registered projects.'],
              ['Can you help with a home loan?', 'Yes. We connect you with several banks, help you compare offers and help you prepare the documents.'],
            ]}
          />
          <Text style={styles.small}>Parabot agent RERA registration no.: add your Karnataka RERA agent number before publishing.</Text>
        </Section>
        <SampleNote />
      </ScrollView>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  hero: { paddingHorizontal: gutter, paddingTop: 16, paddingBottom: 20, gap: 8, backgroundColor: colors.green50 },
  eyebrow: { fontSize: 12, fontWeight: '700', letterSpacing: 1, color: colors.green600 },
  project: { backgroundColor: colors.white, borderRadius: radius, borderWidth: 1, borderColor: colors.line, overflow: 'hidden' },
  art: { width: '100%', aspectRatio: 16 / 9, backgroundColor: colors.green50 },
  result: { backgroundColor: colors.green50, borderRadius: 12, padding: 14, gap: 2 },
  small: { fontSize: 13, lineHeight: 19, color: colors.muted },
});
````

### C22. `src/app/(tabs)/contact.tsx`

````tsx
import { ScrollView, StyleSheet, Text, View } from 'react-native';
import { SvgXml } from 'react-native-svg';

import { Button, Card, SampleNote, Section, text } from '../../components/ui';
import { CONTACT } from '../../config';
import { LOGO_SVG } from '../../data/art';
import { callUs, emailUs, openWhatsApp } from '../../lib/contact';
import { colors, gutter } from '../../theme';

const REASONS: { title: string; body: string; action: string; message: string }[] = [
  {
    title: "I'm looking for a home",
    body: 'Tell us your area, budget and move-in date.',
    action: 'Message about renting',
    message: 'Hi Parabot, I am looking for a home to rent. Area: , Budget: , Move-in date: ',
  },
  {
    title: 'I own a property',
    body: 'Tell us the area, BHK and the rent you expect.',
    action: 'Message about listing',
    message: 'Hi Parabot, I want to list my property. Area: , BHK: , Expected rent: ',
  },
  {
    title: 'I want to buy',
    body: 'Tell us your budget, preferred area and when you want to move.',
    action: 'Message about buying',
    message: 'Hi Parabot, I want to buy a home. Budget: , Preferred area: ',
  },
];

export default function ContactScreen() {
  return (
    <ScrollView contentContainerStyle={{ paddingBottom: 32 }}>
      <View style={styles.hero}>
        <SvgXml xml={LOGO_SVG} width={56} height={56} />
        <Text style={text.h1}>Talk to Parabot</Text>
        <Text style={text.lead}>WhatsApp is the fastest way to reach us. We reply between 9 am and 9 pm, every day.</Text>
      </View>

      <Section>
        {REASONS.map((r) => (
          <Card key={r.title}>
            <Text style={text.h3}>{r.title}</Text>
            <Text style={text.body}>{r.body}</Text>
            <Button label={r.action} onPress={() => openWhatsApp(r.message)} style={{ marginTop: 4 }} />
          </Card>
        ))}
      </Section>

      <Section soft>
        <Card style={{ gap: 12 }}>
          <Text style={text.h3}>Other ways to reach us</Text>
          <Button label={`Call ${CONTACT.phoneDisplay}`} variant="outline" onPress={callUs} />
          <Button label={`Email ${CONTACT.email}`} variant="outline" onPress={() => emailUs()} />
          <Text style={text.body}>Hours: {CONTACT.hours}</Text>
        </Card>
        <Card>
          <Text style={text.h3}>Office</Text>
          <Text style={text.body}>{CONTACT.office}</Text>
          <Text style={styles.small}>Visits by appointment. Message us first so someone is there to meet you.</Text>
        </Card>
      </Section>
      <SampleNote />
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  hero: { paddingHorizontal: gutter, paddingTop: 20, paddingBottom: 20, gap: 8, backgroundColor: colors.green50 },
  small: { fontSize: 13, lineHeight: 19, color: colors.muted },
});
````

### C23. `README.md`

````markdown
# Parabot app

The Parabot mobile app for Android and iOS, built with Expo (React Native) and Expo Router. It matches the Parabot website: zero-brokerage rentals in Bengaluru, owner property management, and new-home sales as a channel partner.

## What's in the app

| Tab | What it does |
|---|---|
| **Rent** | Filter homes by type (shared bed, private room, whole home), area and budget. Tap a home to see rent, deposit, what's included and the area, pick a visit time, and book on WhatsApp or call. |
| **Owners** | Published plans and fees, a rent calculator, a "list your property" form that sends the details on WhatsApp, the five-step process and owner FAQs. |
| **Buy** | Sample new projects with site-visit requests, a rent-vs-EMI calculator, the channel-partner process and FAQs. |
| **Contact** | WhatsApp shortcuts for renters, owners and buyers, plus call, email and office details. |

All listings, fees and contact details are **samples**. A note on every screen says so.

## Before you publish: replace the samples

| What | Where |
|---|---|
| WhatsApp number, phone, email, hours, office | `src/config.ts` → `CONTACT` |
| Owner fees and GST | `src/config.ts` → `FEES` |
| Listings, areas, budgets, new projects | `src/data/listings.ts` |
| Illustrations (swap for real photos later) | `src/data/art.ts` |
| Remove the "Sample data" note | `src/components/ui.tsx` → `SampleNote` (or stop using it in the screens) |
| RERA numbers on the Buy tab | `src/app/(tabs)/buy.tsx` |

## Run it on your phone

```bash
npm install
npx expo start
```

Scan the QR code with the **Expo Go** app (Android) or the Camera app (iPhone).

Checks:

```bash
npm run typecheck
npx eslint .
```

## Build and publish with EAS

You need an [Expo account](https://expo.dev/signup), plus a **Google Play Console** account (one-time US$25) for Android and an **Apple Developer Program** membership (US$99 a year) for iOS.

```bash
npx eas-cli@latest login
npx eas-cli@latest init                                       # links the project to your Expo account

# Test APK you can install on any Android phone
npx eas-cli@latest build --platform android --profile preview

# Store builds
npx eas-cli@latest build --platform android --profile production   # .aab for Google Play
npx eas-cli@latest build --platform ios --profile production       # for the App Store

# Upload to the stores
npx eas-cli@latest submit --platform android
npx eas-cli@latest submit --platform ios
```

App IDs are set in `app.json`: `in.parabot.app` for both Android and iOS. Change them before your first store upload if you want different ones. They can't be changed after publishing.

The stores also ask for a privacy policy URL (host one on parabot.in), screenshots, a short and a full description, and Google Play's Data safety form.

## Next step: a real backend

Today the listings are bundled in the app, and every form opens WhatsApp. To go live at scale:

1. Put listings in a database (for example Supabase or Firebase) and load them in place of `LISTINGS`.
2. Add phone-number login (OTP) for tenants and owners.
3. Save owner submissions and visit bookings to the database as well as sending them on WhatsApp.
4. Add rent payments (UPI) and owner statements.

## Project layout

```
src/
  app/                 screens (Expo Router: every file is a route)
    (tabs)/            Rent, Owners, Buy, Contact
    listing/[id].tsx   home details
  components/          shared UI
  data/                sample listings, projects and illustrations
  lib/                 formatting, calculators, WhatsApp/call/email links
  config.ts            contact details and fees
  theme.ts             colours
```
````

---

*End of file.*
