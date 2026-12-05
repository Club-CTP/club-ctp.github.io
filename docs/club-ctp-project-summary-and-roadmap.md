# Club CTP — Project Summary and Development Roadmap

**Status: Front door live. Back end not built. Nothing below marked Done is a promise about a date — phases run in order, and each phase starts only when the one before it is done.**

Public site: https://club-ctp.github.io/
Contact: info@ctp-energy.com

---

## 1. What Club CTP is

Club CTP is the membership community of the CTPVerse, and the one shared back end that serves every CTPVerse site.

- **Joining is direct support for the work.** Members fund CTP by being members. Dues are the capital that builds the work, and membership is the participation.
- **Members are the capital and the crowd.** They are the venture capital behind the venture and the crowd that funds it and spreads it.
- **Never equity, never returns, never ownership of the company.** A membership is a stake in the club, not a share of the company.
- **Every member gets an affiliate ID**, programmed into the back end for CTP affiliate marketing.
- **Access to the CTPVerse systems.** Membership opens the door to CTPETEAMS, CTP Energy Nexus Networking (CTPENN), and the other CTPVerse systems.
- **Event discounts.** Members get discounts on events, including future CTP music festivals and psytrance events. The dues fund those discounts.

## 2. Who it is for

People who want to support CTP directly and belong to the community building it — not investors, not customers of a product, but members. The front door is public and free to read; the inside is for members.

## 3. Membership tiers (decided)

| Tier | Price | Benefits |
| --- | --- | --- |
| Explorer | Free | The front door: public principles, the CTPVerse sites, the community |
| Member | $5/month | CTPSci info, chat rooms, forums, internal networks, 5% discounts |
| Premium | $15/month | 10% discounts, partner health and spiritual site discounts, CTP video access, CTP Dating |
| Patron | $50/month | Weekly CTP Health magazine, CTP Positive Television streaming, 15% discounts |
| Founder's Circle | Custom | By invitation |

## 4. Where things stand — honest status

| Item | Status |
| --- | --- |
| Public front door site (tiers, principles, links) | **Done** — live since Dec 3, 2026 |
| All Club CTP links across the CTPVerse sites pointing to club-ctp.github.io | **Done** |
| Favicon, CTP Ads rotator (CTP-EOS banners only, no Grind Ridder) | **Done** |
| Sign-up, login, member accounts | **Planned** — not built |
| Member wall, dashboard, member area | **Planned** — not built |
| Social networking engine | **Planned** — not built |
| Back end (Node.js on Vercel + Supabase) | **Planned** — not built |
| One login across all sites | **Planned** — not built |
| Dues billing, tier upgrades, store discounts | **Planned** — not built |

Nothing on the Planned rows exists yet. None of it is presented anywhere as built or shipped.

---

## 5. Architecture — how the front and the back fit together

This is the standing architecture for Club CTP and for every CTPVerse system that uses it. It applies to all three projects in this roadmap set.

- **GitHub Pages is the front public face.** The public site lives on GitHub Pages. People read it, learn the tiers, and sign in FROM it.
- **Vercel is the back end, not a public site.** The member application and the back end live on Vercel. The Vercel URL is not a public destination.
- **Sign-in happens from the public front end.** The sign-in form lives on the GitHub Pages site and authenticates against the back end (Supabase Auth). A member signs in on the public site and is taken into the member application.
- **Vercel serves members only.** Every route in the Vercel application checks for a valid member session. An anonymous visitor gets the login screen only — no member content, no member data, no application.
- **Current state: Vercel team SSO is a dev-time lock, not the member gate.** The Vercel deployments are currently locked with Vercel team SSO (team-only). That lock stays on until member auth is built. It is replaced, not removed, by the Club CTP member gate in Phase 2 below. The Vercel URL is never opened to the public unprotected.
- **One login across all sites.** A person joins once and has the same profile on every CTPVerse site — no re-joining per site. When the login lands, the member's theme lives in their profile and follows them everywhere.
- **Stack:** Node.js on Vercel + Supabase (Postgres + Auth, row-level security) + Cloudflare R2 for media storage.

## 6. Roadmap — phases in order

### Phase 1 — Auth foundation

**What it requires:** a Supabase project (Postgres + Auth, row-level security); sign-up and login flows; member profiles with tier and affiliate ID; session handling between the GitHub Pages front end and the Vercel back end.

**Depends on:** a Supabase account and project; the Vercel team plan decision (below).

**Done looks like:** a person can create an account, log in, and see their own tier and affiliate ID. No member features exist yet — only identity.

### Phase 2 — Member gate on Vercel

**What it requires:** the session check on every Vercel route; anonymous visitors get the login screen only; the Vercel team SSO lock is replaced by the member gate; the sign-in entry point on the GitHub Pages front door is wired to it.

**Depends on:** Phase 1.

**Done looks like:** the Vercel URL is usable by a logged-in member and useless to an anonymous visitor. The team SSO lock is off, and nothing leaks through the gate.

### Phase 3 — Member area and the social networking engine

**What it requires:** member wall, dashboard, member profiles, posting, following, feeds — the social networking engine that Club CTP is the back end for.

**Depends on:** Phases 1 and 2.

**Done looks like:** members can post, follow each other, and see a feed. The wall is the inside of Club CTP, and it is real member activity, not sample data.

### Phase 4 — One login everywhere

**What it requires:** the Club CTP login embedded in every CTPVerse site front end; tier-gated access to CTPETEAMS and CTPENN; theme stored in the member profile and applied across sites.

**Depends on:** Phase 3, plus the CTPETEAMS and CTPENN auth work in their own roadmaps.

**Done looks like:** a member signs in once, on any CTPVerse site, and is recognised everywhere with the same profile, tier, and theme.

### Phase 5 — Dues, billing, and tier benefits

**What it requires:** dues billing for the paid tiers; tier upgrades and downgrades; event discounts; store coupons and discounts tied to tiers (5% / 10% / 15% by tier); affiliate ID tracking in the back end.

**Depends on:** Phases 1 and 3; a payment processor decision (see open questions).

**Done looks like:** paid tiers bill, members can change tier, and tier discounts apply to events and CTPVerse products.

### Phase 6 — Patron benefits and scale

**What it requires:** the Patron tier benefits (weekly CTP Health magazine, CTP Positive Television streaming); Founder's Circle invitations; moderation tooling; media storage on Cloudflare R2.

**Depends on:** Phases 3–5.

**Done looks like:** every tier's listed benefits are actually delivered, and the community can grow without the member area breaking.

## 7. What this project does not include

- Club CTP is not an investor vehicle. No equity, no returns, no ownership of the company — for members or anyone else.
- Club CTP is not a public social network. The public sees the front door; the inside is members only.
- The Vercel back end is not a second public site. It is the member application, gated by login.

## 8. Branding

The corporate mark is the circular CTP Energy logo — the LENS logo: a black disc/lens with C at top, T bottom left, P bottom right, ENERGY across the middle, in an alien-encounters-style font. It conveys the entire science — the C, T and P and the physical energy; the disc below is the atom in the outer electron shell, and also the craft in the field that emanates from the craft itself. The logo is both the craft and CTP Energy itself.

It is the CTP Energy logo, NOT the CTP-EOS logo — CTP-EOS is the triangular logo with the letters. Never present the lens logo as the CTP-EOS logo.

Club CTP's own logo slot is still open — Resofactor generates the Club CTP logo himself. The lens logo is the corporate mark the Club sits under, not the Club CTP logo.

File: `~/workspace/ctpverse-dashboard/artwork/ctp-energy-logo.jpg` (640×640).

## 9. Open questions — decisions needed

1. **Payment processor for dues** — which processor bills the paid tiers, and when does billing start?
2. **Vercel plan step** — the team is on the Hobby plan; the back end is commercial, and the Pro plan ($20/seat/month) is the eventual step. When do we step up?
3. **Affiliate terms** — what does an affiliate ID earn, and how is it paid?
4. **Founder's Circle criteria** — who is invited, and what does the tier include beyond the Patron benefits?
5. **When do sign-ups open** — only after the back end and the member gate are real, or is there an earlier waitlist?
6. **Moderation** — who moderates the member wall, and what are the rules?
7. **Calendar dates** — phases are sequenced here, not dated. Dates are set when each phase is ordered, not before.
