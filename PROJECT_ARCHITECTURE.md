# MedFlow Agents - Project Architecture

**Version:** 2.0  
**Last Updated:** August 29, 2026  
**Status:** ✅ CORRECTED — Reflects Actual Production State

---

## ⚠️ ARCHITECTURE CORRECTION (Aug 29, 2026)

**Previous documentation incorrectly identified `medflow-practicelaunch` as the authoritative project.**

**REALITY:** `medflow-new-structure` IS the production project serving `medflowagents.com`.

This document has been updated to reflect the actual state of the infrastructure.

---

## Executive Summary

This document establishes the **single source of truth** for the MedFlow Agents website architecture. All team members must follow these rules for all future development.

---

## ✅ AUTHORITATIVE PROJECT (PRODUCTION)

| Property | Value |
|----------|-------|
| **Project Name** | `medflow-new-structure` |
| **Project ID** | `prj_ynYWZ2oH4ORmkVgdIsTOPLDRQCTC` |
| **Vercel Team** | vcentralprocure-2350s-projects |
| **Status** | ✅ **PRODUCTION — LIVE** |
| **Created** | August 2, 2026 |
| **Live Domain** | `medflowagents.com` |
| **Also Serves** | `www.medflowagents.com` |

### Production Deployment
- **Current Deployment:** Live at `https://medflowagents.com`
- **Custom Domain:** `medflowagents.com` ✅ ACTIVE
- **WWW Redirect:** `www.medflowagents.com` → `medflowagents.com` ✅ ACTIVE
- **SSL:** Auto-provisioned by Vercel ✅

---

## Production Domain Strategy

### Primary Domain (ACTIVE)
```
https://medflowagents.com/
```

### URL Structure
All content uses this architecture:

```
https://medflowagents.com/                          (Homepage)
https://medflowagents.com/pages/blog/[article].html (Blog articles)
https://medflowagents.com/pages/resources/          (Resources)
https://medflowagents.com/pages/contact.html        (Contact)
https://medflowagents.com/pages/privacy.html        (Privacy)
https://medflowagents.com/pages/terms.html          (Terms)
https://medflowagents.com/assets/                   (Static assets)
```

### Domain Status
| Domain | Project | Status | Notes |
|--------|---------|--------|-------|
| `medflowagents.com` | `medflow-new-structure` | ✅ **ACTIVE** | Primary production domain |
| `www.medflowagents.com` | `medflow-new-structure` | ✅ **ACTIVE** | Redirects to root |
| `practicelaunch.medflowagents.com` | `medflow-practicelaunch` | ⚠️ **UNUSED** | Orphaned project, no domain assigned |

---

## Deprecated Project Reference

### medflow-practicelaunch (DEPRECATED — DO NOT USE)
| Property | Value |
|----------|-------|
| **Project Name** | `medflow-practicelaunch` |
| **Project ID** | `prj_oouY0Woj7XIRFCe44n9Zj3BkAgPs` |
| **Status** | ⚠️ **DEPRECATED — DO NOT USE** |
| **Created** | July 26, 2026 |
| **Current Domain** | NONE (not assigned) |
| **Content** | Only `index.html` (outdated) |

### Why This Project Exists
- Created as initial attempt before proper structure
- Never had domain assigned
- Contains only outdated homepage
- **DO NOT** deploy new content here
- **DO NOT** use for production
- **MAY** be deleted or kept for historical reference only

---

## Critical Rules

### Rule 1: NEVER Create Another MedFlow Vercel Project
```
STATUS: MANDATORY
```
- All future MedFlow Agents website work MUST use `medflow-new-structure`
- No exceptions for testing, experiments, or new features
- Use preview deployments within this project for testing

### Rule 2: ALL Production Content Must Use medflowagents.com
```
STATUS: MANDATORY
```
- All canonical URLs must use `https://medflowagents.com/`
- All internal links must use root domain paths
- No subdomain references in production content
- Update all hardcoded URLs to use root domain

### Rule 3: Preview Deployments Allowed, Production Stays Fixed
```
STATUS: MANDATORY
```
- Preview deployments: ✅ ALLOWED for testing
- Production domain: ✅ FIXED to medflowagents.com
- Never deploy production content to preview URLs
- Always verify project name before production deployment

### Rule 4: Verify Before Every Deployment
```
STATUS: MANDATORY
```
Pre-deployment checklist:
- [ ] Confirm project name is `medflow-new-structure`
- [ ] Confirm production domain will be `medflowagents.com`
- [ ] Confirm no files will be lost or overwritten
- [ ] Run QA verification after deployment

### Rule 5: Do Not Use Deprecated Project
```
STATUS: MANDATORY
```
- Do NOT deploy to `medflow-practicelaunch`
- Do NOT modify `medflow-practicelaunch`
- Keep for reference only or delete when convenient
- All work happens in `medflow-new-structure`

---

## Current Content Inventory

### Verified Live Pages (medflow-new-structure)
| Page | URL Path | Status | Last Updated |
|------|----------|--------|--------------|
| Homepage | `/index.html` | ✅ Live | Aug 4, 2026 |
| Contact | `/pages/contact.html` | ✅ Live | Aug 13, 2026 |
| Privacy | `/pages/privacy.html` | ✅ Live | Aug 13, 2026 |
| Terms | `/pages/terms.html` | ✅ Live | Aug 13, 2026 |
| Pillar Article | `/pages/blog/automating-patient-intake.html` | ✅ Live | Aug 13, 2026 |
| Article #1 | `/pages/blog/missed-call-cost-calculator.html` | ✅ Live | Aug 13, 2026 |
| Article #2 | `/pages/blog/hipaa-compliance-ai-voice-agents.html` | ✅ Live | **Aug 20, 2026** |
| Article #3 | `/pages/blog/emr-integration-ai-intake.html` | ✅ Live | **Aug 31, 2026** |

### Assets & Configuration
| Type | Location | Status |
|------|----------|--------|
| CSS | `/styles.css` | ✅ Live |
| JavaScript | `/js/script.js` | ✅ Live |
| Documentation | `/content/` | ✅ In repo |
| Components | `/components/` | ✅ In repo |
| Data/Config | `/data/` | ✅ In repo |

---

## Supporting Articles Status

| Article | Priority | Status | Target Keyword | Live URL |
|---------|----------|--------|----------------|----------|
| Missed Call Cost Calculator | High | ✅ **PUBLISHED** | "cost of missed calls medical practice" | [Live](https://medflowagents.com/pages/blog/missed-call-cost-calculator.html) |
| HIPAA Compliance Checklist | High | ✅ **PUBLISHED** | "HIPAA compliant AI phone system" | [Live](https://medflowagents.com/pages/blog/hipaa-compliance-ai-voice-agents.html) |
| EMR Integration Guide | Medium | ✅ **PUBLISHED** | "EMR integration automation" | [Live](https://medflowagents.com/pages/blog/emr-integration-ai-intake.html) |
| EMR Integration Guide | Medium | 📝 Planned | "EMR integration automation" | — |
| 30-Day Pilot Playbook | High | 📝 Planned | "AI phone agent pilot program" | — |
| Healthcare Automation ROI | Medium | 📝 Planned | "healthcare automation ROI" | — |
| AI vs IVR Comparison | Medium | 📝 Planned | "AI vs IVR healthcare" | — |

---

## Internal Linking Status

### Completed
- [x] Pillar page links to Calendly (CARE Assessment)
- [x] All pages link to homepage sections
- [x] Navigation consistent across all pages
- [x] Footer links to legal pages
- [x] Article 1 → Pillar Section 1 (link in pillar link box)
- [x] Article 2 → Pillar Section 4 (HIPAA section)

### Pending (Supporting Articles)
- [ ] Reciprocal link: Pillar Section 1 → Article 1
- [ ] Reciprocal link: Pillar Section 4 → Article 2
- [ ] Article 3 → Pillar Section 3
- [ ] Article 4 → Pillar Section 6
- [ ] Article 5 → Pillar Section 5
- [ ] Article 6 → Pillar Section 2

---

## QA Checklist

### Links & Navigation
- [x] No broken internal links
- [x] Navigation works from all pages
- [x] Homepage links work correctly
- [x] External links open in new tab
- [x] Calendly CTA links functional

### CSS & Styling
- [x] Styles load on all pages
- [x] No visual regressions
- [x] Responsive breakpoints intact
- [x] Brand colors consistent

### Mobile Responsiveness
- [x] Navigation collapses on mobile
- [x] Blog content readable on mobile
- [x] Tables scroll horizontally on mobile
- [x] CTAs tappable on touch devices

### Metadata
- [x] Title tags present on all pages
- [x] Meta descriptions present
- [x] Canonical URLs updated
- [x] Viewport meta tag present

### Content
- [x] No duplicate content issues
- [x] Pillar content comprehensive
- [x] All external citations linked
- [x] CTA present in conclusion

---

## Next Steps

### Immediate (Ready to Work)
1. [ ] Write and publish Article 3 (EMR Integration Guide)
2. [ ] Add reciprocal internal links (Pillar → Articles)
3. [ ] Create downloadable PDF checklist for Article 2

### Short-term
1. [ ] Publish Article 4 (30-Day Pilot Playbook)
2. [ ] Add analytics tracking
3. [ ] Create ROI calculator tool

### Medium-term
1. [ ] Publish remaining supporting articles (5 & 6)
2. [ ] Comprehensive internal linking audit
3. [ ] Content freshness review

---

## Emergency Contacts & Procedures

### If Deployment Issues
1. **STOP** immediately
2. Do NOT panic
3. Verify which project was affected (must be `medflow-new-structure`)
4. Check Vercel dashboard for deployment status
5. Rollback if necessary via Vercel dashboard

### If Domain Issues
1. Check Vercel dashboard for domain status
2. Verify DNS configuration
3. Check deployment aliases
4. Contact Vercel support if needed

---

## Audit Trail

| Date | Action | Performed By |
|------|--------|--------------|
| Aug 2, 2026 | `medflow-new-structure` project created | — |
| Aug 4, 2026 | Homepage deployed | — |
| Aug 13, 2026 | Pillar article + Article #1 published | OpenClaw |
| Aug 13, 2026 | PROJECT_ARCHITECTURE.md created (incorrect) | OpenClaw |
| Aug 20, 2026 | Article #2 (HIPAA) published | OpenClaw |
| Aug 29, 2026 | **Architecture audit completed — corrected documentation** | OpenClaw |

---

## Approval

This architecture is approved by:

- [ ] Technical Lead: _________________ Date: _______
- [ ] Product Owner: _________________ Date: _______

---

**END OF DOCUMENT**

*Any changes to this architecture require explicit written approval.*
