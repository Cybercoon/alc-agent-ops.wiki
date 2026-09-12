# ICP Definition — Advantage Leadership Consulting (ALC)

**Last updated:** 2026-09-12
**Geography:** Within 1 hour driving radius of Omaha, Nebraska

---

## Segment A — Digital Presence

**Target:** Small businesses operating without a meaningful digital presence.

| Field | Value |
|---|---|
| **Employee count** | <10 employees |
| **Digital presence** | Little to none (no website, minimal social media) |
| **Geography** | Within 1 hour of Omaha, NE |
| **ALC offer** | Digital presence build-out |
| **Pain point** | Invisible online — losing business to competitors who are findable |

**Good fit signals:**
- No website or placeholder/broken site
- No Google Business listing
- No active social media
- Owner is primary operator with no dedicated marketing

**Bad fit signals:**
- Has an in-house marketing team
- Already working with a digital agency
- >10 employees

---

## Segment B — Cybersecurity Assessment + Retainer

**Target:** Established small-to-mid businesses with real cybersecurity exposure but no IT executive or CISO.

| Field | Value |
|---|---|
| **Employee count** | 10–200 employees |
| **Industry** | No restriction |
| **Geography** | Within 1 hour of Omaha, NE |
| **ALC offer** | Cybersecurity assessment + ongoing retainer |
| **Pain point** | Real cyber risk with no dedicated security leadership |

**Good fit signals:**
- 10–200 employees
- Handles customer data, financial records, or sensitive operations
- No IT director or CISO on staff
- No current cybersecurity program or vendor relationship

**Bad fit signals:**
- Has a dedicated IT executive or CISO
- >200 employees
- <10 employees

---

## Contact Requirements

Every prospect record must include:
- **Company name** and verified address
- **Contact name** — decision-maker (owner, CEO, COO, or equivalent)
- **Title**
- **Phone number**
- **Email address**

---

## ML Feature Schema

| Field | Description |
|---|---|
| `segment` | A or B |
| `employee_count` | Verified or estimated headcount |
| `digital_presence_score` | 1–10 (1=none, 10=strong) |
| `geo_distance_omaha_miles` | Driving distance from Omaha city center |
| `industry` | Industry category |
| `founding_year` | Year established (if known) |
| `has_website` | true/false |
| `has_it_exec` | true/false |
| `fit_score` | 1–10 composite ICP score |
| `recommendation` | pursue / hold / disqualify |

---

## Out of Scope

- Companies outside 1-hour Omaha radius
- Companies with >200 employees
- Companies with dedicated IT/security leadership
- Any personal or non-business contacts
