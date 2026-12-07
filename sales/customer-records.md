# AcmeCloud — Customer Account Records

> **Restricted — contains PII (synthetic).** All people, emails and phone numbers below are fictional. Emails use the reserved `example.com` domain and phone numbers use the reserved `555-0100`–`555-0199` range.

_Owner: Sales Operations. Last updated: December 2026._

## Account overview

| Account ID | Contact name | Plan | Annual contract value | Status | Renewal date |
|------------|--------------|------|----------------------:|--------|--------------|
| ACC-2001 | John Smith | Enterprise | $184,000 | Active | 2027-03-31 |
| ACC-2002 | Sarah Johnson | Business | $42,500 | Active | 2027-06-30 |
| ACC-2003 | Michael Brown | Enterprise | $126,000 | At risk | 2027-01-31 |
| ACC-2004 | Emily Davis | Team | $9,600 | Trial — converting | 2026-12-31 |
| ACC-2005 | Robert Wilson | Business | $58,800 | Churned (win-back) | — |

---

## ACC-2001 — Northwind Media Group

- **Contact:** John Smith, VP of Post-Production
- **Email:** john.smith@example.com
- **Phone:** (212) 555-0101
- **Plan:** Enterprise (250 seats)
- **Annual contract value:** $184,000
- **Account status:** Active — renewal discussions started
- **Industry / segment:** Broadcast media, North America
- **Customer requirements:**
  - SSO via SAML and SCIM user provisioning
  - Dedicated GPU render capacity for 4K HDR exports
  - 99.9% uptime SLA with monthly reporting
  - Data residency in US-East only
- **Notes:** Expansion opportunity of +80 seats if GPU render pipeline (v5.0) ships on time.

## ACC-2002 — Brightline Learning

- **Contact:** Sarah Johnson, Director of Content Operations
- **Email:** sarah.johnson@example.com
- **Phone:** (415) 555-0123
- **Plan:** Business (60 seats)
- **Annual contract value:** $42,500
- **Account status:** Active — healthy
- **Industry / segment:** Online education
- **Customer requirements:**
  - Accurate auto-captions in English, Spanish and Portuguese for accessibility compliance
  - Bulk caption export (SRT/VTT) via API
  - LMS integration for publishing finished videos
- **Notes:** Blocked on caption drift issue ACME-1057; strong advocate if fixed in v4.8.

## ACC-2003 — Summit Sports Network

- **Contact:** Michael Brown, Head of Digital Production
- **Email:** michael.brown@example.com
- **Phone:** (312) 555-0145
- **Plan:** Enterprise (180 seats)
- **Annual contract value:** $126,000
- **Account status:** At risk — escalated
- **Industry / segment:** Sports broadcasting
- **Customer requirements:**
  - Reliable long-form 4K exports (90+ minute matches)
  - Render turnaround under 20 minutes for highlights packages
  - Priority support with 1-hour response for P1 incidents
- **Notes:** Escalated due to export stalls (ACME-1042). Executive sponsor call scheduled; renewal depends on fix in v4.7/v4.8.

## ACC-2004 — Pine & Pixel Studio

- **Contact:** Emily Davis, Founder and Creative Director
- **Email:** emily.davis@example.com
- **Phone:** (503) 555-0167
- **Plan:** Team (12 seats)
- **Annual contract value:** $9,600
- **Account status:** Trial — converting to paid
- **Industry / segment:** Creative agency, small business
- **Customer requirements:**
  - Desktop app stability for long editing sessions
  - Shared brand kits and caption style presets
  - Monthly billing option
- **Notes:** Trial usage high (38 exports in 14 days). Desktop memory leak (ACME-1063) reported once.

## ACC-2005 — Harborview Marketing

- **Contact:** Robert Wilson, Marketing Operations Manager
- **Email:** robert.wilson@example.com
- **Phone:** (617) 555-0189
- **Plan:** Business (75 seats) — cancelled
- **Annual contract value:** $58,800 (prior contract)
- **Account status:** Churned — win-back campaign active
- **Industry / segment:** Marketing agency
- **Customer requirements:**
  - API reliability for automated social video generation
  - Asset libraries with more than 1,000 items per project
  - Webhooks for render completion
- **Notes:** Churned citing API errors on large asset lists (ACME-1071). Win-back offer tied to v4.8 API pagination and v4.9 webhooks.
