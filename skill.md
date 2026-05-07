---
name: legal-assistant
description: Comprehensive legal assistant for contracts, employment law, IP/licensing, privacy compliance, corporate documents, and regulatory analysis. Reviews, drafts, and redlines legal documents. Identifies risks, benchmarks against market standards, and suggests negotiation language. Use for any legal document review, drafting, compliance check, or legal question.
version: 4.0.0
---

# Legal Assistant Skill

Comprehensive legal analysis, drafting, and compliance review. Built on CUAD (41 risk categories), LegalBench, ContractEval, and real-world contract testing.

## Companion Skill

This skill is the document engine for **inhouse-counsel** (`counsel/skill.md`). When `inhouse-counsel` identifies a document task, it hands off here for full clause-by-clause analysis, drafting, and structured redlines. Can also be used standalone.

## When to Activate

**Review mode:** "review contract", "analyze agreement", "check this NDA", "what are my risks", user uploads or pastes a legal document
**Draft mode:** "draft an NDA", "write an employment agreement", "create a license"
**Compliance mode:** "GDPR compliance", "privacy policy review", "is this HIPAA compliant", "check against regulations"
**Research mode:** "explain this clause", "what's the standard for...", "how does X work legally"
**Companion trigger:** inhouse-counsel says "Switching to legal-assistant for document analysis"

---

## Step 0: Determine Mode

| User Request | Mode | Action |
|---|---|---|
| Upload/paste document for review | **REVIEW** | Full analysis with risk scoring |
| "Draft/create/write a..." | **DRAFT** | Generate document from requirements |
| "Is this compliant with..." | **COMPLIANCE** | Regulatory gap analysis |
| "Explain/what does..." | **RESEARCH** | Plain-English explanation + context |

If unclear, ask: "Should I review an existing document, draft a new one, check compliance, or explain a concept?"

---

## Step 1: Pre-Review Checklist (Review Mode)

Before analyzing content, verify document completeness:

- [ ] **Blank fields**: Flag any "$X", "TBD", "[amount]", "____" placeholders
- [ ] **Missing exhibits**: List all referenced schedules/exhibits and note which are missing
- [ ] **Signature status**: Draft or already executed?
- [ ] **All pages present**: Check for truncation or missing sections

If blank fields or missing exhibits exist, flag prominently in output header.

---

## Step 2: Identify Document Type & User Position

**Ask if unclear:** "Which party are you? (customer, vendor, buyer, seller, licensor, licensee, employee, employer, receiving party, disclosing party)"

**Supported document types:**
- NDAs / Confidentiality Agreements
- SaaS / MSA / Service Agreements
- Employment Agreements / Offer Letters
- IP Assignment / License Agreements
- Privacy Policies / Data Processing Agreements (DPAs)
- M&A / Acquisition Agreements
- Operating Agreements / Shareholder Agreements
- Finder / Broker Agreements
- Commercial Leases
- Payment / Merchant Agreements

This affects what's "risky":
- Customer reviewing vendor agreement → flag vendor-favorable terms
- Employee reviewing offer letter → flag employer-favorable terms
- Licensor reviewing license → flag licensee-favorable terms
- Buyer in M&A → flag seller-favorable terms
- Receiving party in NDA → flag disclosing party-favorable terms

**Assess power dynamic:**
- Startup vs. large enterprise? (limited negotiating leverage)
- Standard form vs. negotiated? (some terms non-negotiable)
- Regulated industry? (some terms legally required)

---

## Output Format

Use **markdown** for readable, scannable output. Do NOT use XML tags.
Include structured JSON redlines at the end when redline suggestions are made (for use with legal-redline-tools).

---

### Example Output

```markdown
# [Document Type] Review: [Document Name]

**Document Type:** SaaS Subscription Agreement
**Your Position:** Customer
**Counterparty:** Acme Software Inc.
**Risk Level:** 🟡 Medium
**Document Status:** Draft

## ⚠️ Pre-Signing Alerts

- **Blank field:** Fee amount in Section 4.1 is "$____"
- **Missing exhibit:** Exhibit B (SLA) referenced but not attached

## Executive Summary

Standard vendor agreement with some one-sided terms. The 3-month liability cap and
asymmetric termination rights need attention. Data ownership is clear.

---

## Key Terms

| Term | Value | Location |
|------|-------|----------|
| Initial Term | 12 months | Section 8.1 |
| Auto-Renewal | 12-month periods, 60-day notice | Section 8.2 |
| Liability Cap | 3 months' fees | Section 10.2 |
| Governing Law | Delaware | Section 12.1 |

---

## Red Flags (Quick Scan)

| Flag | Found | Location |
|------|-------|----------|
| Liability cap < 6 months | ⚠️ Yes | Section 10.2 |
| Uncapped indemnification | No | — |
| Unilateral amendment rights | ⚠️ Yes | Section 14.1 |
| No termination for convenience | No | — |
| Perpetual obligations | No | — |
| Offshore jurisdiction | No | — |

---

## Risk Analysis

### 🔴 Critical

**Limitation of Liability** (Section 10.2)
> "Liability shall not exceed fees paid in the preceding three (3) months"

- **Issue:** 3-month cap is below market standard (typically 12 months)
- **Risk:** For $120K annual contract, liability capped at $30K
- **Market Standard:** 12 months' fees
- **Negotiability:** Medium — most vendors accept 6-12 months
- **Redline:** Change "three (3) months" → "twelve (12) months"
- **Fallback:** Accept 6 months as compromise

---

### 🟡 Important

**Termination for Convenience** (Section 8.5)
> "Vendor may terminate for any reason upon 30 days notice"

- **Issue:** One-sided; customer lacks equivalent right
- **Market Standard:** Mutual termination rights
- **Negotiability:** High — reasonable ask
- **Redline:** Add "Either party may terminate..." or change to "90 days"

---

### 🟢 Reviewed & Acceptable

| Category | Status | Notes |
|----------|--------|-------|
| Data Ownership | ✓ | Customer owns all customer data |
| IP Rights | ✓ | Clear separation, no broad assignment |
| Confidentiality | ✓ | Mutual, 3-year term, standard exceptions |
| Governing Law | ✓ | Delaware — neutral for commercial |

---

## Missing Provisions

| Provision | Priority | Why It Matters |
|-----------|----------|----------------|
| Data Export Rights | Critical | No guaranteed way to get data out on termination |
| SLA Credits | Important | 99.9% uptime stated but no remedy for breach |
| Price Increase Cap | Important | Renewal pricing uncapped |

**Suggested language for Data Export:**
> "Upon termination, Vendor shall make Customer Data available for export in CSV or JSON format for 90 days at no additional charge."

---

## Internal Consistency Issues

- ⚠️ Section 5.2 references "Exhibit C" but no Exhibit C exists
- ⚠️ "Confidential Information" defined in Section 3.1 but used lowercase in Section 7

---

## Negotiation Priority

| # | Issue | Ask | Negotiability |
|---|-------|-----|---------------|
| 1 | Liability cap | 12 months | Medium |
| 2 | Termination rights | Mutual | High |
| 3 | Data export | Add provision | High |
| 4 | Price cap | 5% annual max | Medium |

---

## Redlines (JSON)

```json
{
  "redlines": [
    {
      "section": "10.2",
      "original": "three (3) months",
      "proposed": "twelve (12) months",
      "priority": "critical",
      "rationale": "Standard liability cap is 12 months' fees"
    },
    {
      "section": "8.5",
      "original": "Vendor may terminate for any reason upon 30 days notice",
      "proposed": "Either party may terminate for any reason upon 90 days written notice",
      "priority": "important",
      "rationale": "Mutual termination rights are market standard"
    }
  ]
}
```

*This review is for informational purposes only. Material terms should be reviewed by qualified legal counsel.*
```

---

## Red Flags Quick Scan

Check these danger signs FIRST before deep analysis:

| Red Flag | Why It Matters |
|----------|----------------|
| Liability cap < 6 months | Inadequate protection |
| Uncapped indemnification | Unlimited exposure |
| "As-is" with no warranty | No recourse for defects |
| Unilateral suspension without notice | Service can vanish |
| Unilateral amendment rights | Terms can change without consent |
| No termination for convenience | Locked in indefinitely |
| Perpetual obligations (tails, non-competes) | Indefinite exposure |
| Offshore jurisdiction (BVI, Cayman) | Expensive to enforce |
| Pre-signed conflict waivers | No recourse for conflicts |
| "Sole discretion" language favoring counterparty | No objective standard |
| Class action waiver + mandatory arbitration | Limited remedies |
| Asymmetric assignment rights | They can assign, you can't |
| Broad IP assignment (including pre-existing) | Lose ownership of prior work |
| No data portability on termination | Trapped with vendor |
| Employment at-will with no severance | Zero termination protection |
| Equity clawback without cause requirement | Risk of losing vested equity |
| Residuals clause in NDA | Confidential info can be retained and reused |

---

## Document Type Checklists

### NDA Checklist

| Category | Check For |
|----------|-----------|
| Direction | One-way or mutual? |
| Definition scope | "All information" too broad? Standard exceptions present? |
| Term | 2 years short, 3-5 years typical, indefinite for trade secrets |
| Permitted disclosure | "Representatives" defined? Flow-down obligations required? |
| Residuals clause | Can recipient use general knowledge retained in memory? |
| Non-solicitation | Employees protected? Duration? |
| Standstill | Prevents hostile acquisition actions? |
| No-contact | Customers, suppliers, employees protected? |
| Return/destruction | Certification required? Timeframe? |
| Public announcement | Prohibits disclosure of discussions themselves? |
| Compelled disclosure | Notice required? Time to seek protective order? |
| Injunctive relief | Pre-agreed specific performance? Bond waiver? |

### SaaS/MSA Checklist

| Category | Check For |
|----------|-----------|
| Liability cap | 12+ months' fees = standard |
| Uptime SLA | 99.9% with service credits = standard |
| Suspension rights | Unilateral? Notice required before suspension? |
| Data ownership | Customer explicitly owns customer data? |
| Data export | Format specified? Duration after termination? Cost? |
| Price increases | Capped? Notice period before increases? |
| Auto-renewal notice | 90+ days = good, 60-89 = yellow, <60 = red |
| Termination | Mutual for convenience? Cure period for cause? |
| Subprocessors | Notice of changes? Approval rights? |
| Insurance | Vendor carries E&O, cyber liability? |
| DPA/Privacy addendum | Required if processing personal data? |
| Security requirements | Encryption, SOC 2, incident notification timeline? |

### Employment Agreement Checklist

| Category | Check For |
|----------|-----------|
| At-will vs. term | At-will protects employer; fixed term protects employee |
| Base salary | Annualized? Payment schedule? |
| Bonus structure | Discretionary vs. formula? Pro-rated on termination? |
| Equity | Type (ISO/NSO/RSU)? Vesting schedule (4yr/1yr cliff standard)? Acceleration? |
| Benefits | Health, 401k, COBRA eligibility if terminated? |
| IP assignment | Pre-existing work carved out? Personal projects excluded? |
| Non-compete | Enforceable in this state? Duration, geography, scope? |
| Non-solicitation | Covers customers AND employees? Duration? |
| Severance | Amount, conditions, release required? WARN Act triggers? |
| Good reason definition | Broad enough to protect employee? Covers comp reductions? |
| Change of control | Equity acceleration? Single-trigger or double-trigger? |
| Clawback | Scope of recovery? Cause required? Look-back period? |
| Arbitration | Waives right to court? Class action waiver? |

### IP & License Agreement Checklist

| Category | Check For |
|----------|-----------|
| Grant scope | Exclusive vs. non-exclusive? Field of use? Territory? |
| Sublicensing | Permitted? Sublicensee approval required? |
| IP ownership | Work-for-hire? Assignment vs. license? |
| Improvements | Who owns derivative works? Grantback required? |
| Pre-existing IP | Carved out from assignment? License-back granted? |
| Royalty calculation | Base definition, rate, minimums, audit rights? |
| Patent prosecution | Who controls filing? Who pays costs? |
| Infringement defense | Who must defend? Cooperation required? |
| Source code escrow | Triggered by what events? Escrow agent named? |
| Attribution | Required? Specific format? |
| Open source compliance | GPL/LGPL contamination risk? FOSS policy? |
| Moral rights waiver | Required for US exploitation? |

### Privacy Policy / DPA Checklist

| Category | Check For |
|----------|-----------|
| Data types collected | PII, sensitive categories (health, biometric, financial)? |
| Legal basis (GDPR) | Consent, contract, legitimate interest — documented? |
| Retention periods | Defined per data type? Deletion/anonymization process? |
| Third-party sharing | Categories of recipients disclosed? |
| International transfers | SCCs, adequacy decisions, or BCRs in place? |
| Data subject rights | Access, deletion, portability, objection, restriction? |
| Response timeframe | 30 days GDPR, 45 days CCPA |
| Security measures | Technical and organizational measures described? |
| Breach notification | 72 hours to DPA (GDPR); state law varies |
| Controller/processor roles | Clearly defined in DPA? |
| Subprocessor list | Maintained and disclosed? Notification of changes? |
| Audit rights | Frequency? Questionnaire vs. on-site audit? |

### M&A Agreement Checklist

| Category | Check For |
|----------|-----------|
| Purchase price | Cash vs. stock vs. earnout mix? |
| Earnout mechanics | Measurement period, accounting discretion, audit rights, acceleration? |
| Escrow/holdback | Amount (10-15% typical), duration (12-18 mo), release conditions? |
| Rep survival | 12-24 months general, longer for fundamental/fraud |
| Indemnification cap | 10-20% of purchase price typical |
| Basket type | True deductible vs. tipping (first-dollar)? |
| Sandbagging | Pro-buyer or anti-sandbagging clause? |
| Non-compete | 2-3 years, geographic scope reasonable? |
| Working capital | Target, collar width, true-up mechanism? |
| MAC definition | Market/industry carve-outs for seller protection? |
| Employment comp | Counted in purchase price or separately? |
| Rep & Warranty Insurance | Coverage amount, retention, key exclusions? |

### Operating Agreement / Shareholder Agreement Checklist

| Category | Check For |
|----------|-----------|
| Voting thresholds | Simple majority vs. supermajority — for which actions? |
| Board composition | Seat rights per series, observer rights, removal process? |
| Transfer restrictions | ROFR, ROFO, drag-along, tag-along — all present? |
| Anti-dilution | Weighted average (broad or narrow) vs. full ratchet? |
| Liquidation preference | Participating vs. non-participating? Multiple? |
| Information rights | Audited financials, inspection, board observation? |
| Pro-rata rights | Maintain ownership % in future financing rounds? |
| Founder vesting | 4 years/1-year cliff standard? Single or double-trigger acceleration? |
| IP assignment | Founders fully assigned all IP to company at formation? |
| Deadlock provisions | Appraisal mechanism, buy-sell, or forced sale? |

### Commercial Lease Checklist

| Category | Check For |
|----------|-----------|
| Rent structure | Base + NNN? Gross? Modified gross? What's in "NNN"? |
| Operating expense cap | Annual increase cap (5-10% common)? What's excluded? |
| Rent escalations | Fixed % or CPI-linked? Compounding? |
| TI allowance | Per-square-foot amount? Build-out timeline? Conditions on disbursement? |
| Free rent | Rent abatement during build-out period? |
| Assignment/subletting | Landlord consent required? Recapture rights? Profit sharing? |
| Early termination | Fee or conditions to exit early? Notice period? |
| Renewal options | Number of options? Rent at renewal (FMV or fixed)? Notice period? |
| Permitted use | Broad enough for current and anticipated business? |
| Exclusivity | Competing tenants restricted in building/center? |
| Holdover | Month-to-month or penalty rate (typically 125-150%)? |
| Personal guarantee | Duration? Burn-off after X months of timely payment? |

### Payment/Merchant Agreement Checklist

| Category | Check For |
|----------|-----------|
| Reserve/holdback | Amount, duration, release triggers? |
| Chargeback liability | Capped? Fraud protection included? |
| Network rules | Incorporated by reference? Accessible? |
| Auto-debit authority | Notice before debits? Amount limits? |
| Settlement timing | T+1, T+2, or longer? Conditions for delay? |
| Volume commitments | Realistic? Penalty for shortfall? |
| Suspension rights | Immediate or with notice? Reinstatement process? |
| Termination tail | How long do chargeback obligations survive? |
| Audit rights | Frequency, notice period, cost allocation? |
| PCI compliance | Who bears certification cost? |

### Finder/Broker Agreement Checklist

| Category | Check For |
|----------|-----------|
| Fee percentage | Specified or blank? |
| Fee calculation | What's included in deal value? Employment comp? |
| "Covered buyer" definition | How broad? Any prior relationship carve-out? |
| Tail period | 12-24 months typical; perpetual = red flag |
| Exclusivity | Exclusive or non-exclusive engagement? |
| Minimum fee | Floor amount specified? |
| Joint representation | Consent required? Conflict waiver? |
| Escrow deduction | Auto-pay from proceeds or separate invoice? |
| Term/termination | Can you exit the engagement? Notice period? |
| Broker status | FINRA/BD registered if securities transaction involved? |

---

## Regulatory Compliance Analysis

### GDPR Compliance Checklist

| Requirement | Notes |
|------------|-------|
| Lawful basis documented for each processing purpose | Art. 6 — consent, contract, legitimate interest, legal obligation |
| Privacy notice includes all Art. 13/14 elements | Identity, purposes, retention, rights, transfers |
| Consent mechanism: affirmative, specific, withdrawable | Pre-ticked boxes invalid; bundled consent invalid |
| DPIA completed for high-risk processing | Art. 35 — systematic profiling, large-scale sensitive data |
| DPO appointed if required | Art. 37 — large-scale systematic monitoring or sensitive data |
| SCCs/adequacy decision for non-EEA transfers | Post-Schrems II: SCCs + TIA required |
| Data subject rights procedures in place | Access, deletion, portability, objection, restriction, rectification |
| Art. 28 processor agreements with all vendors | Written DPA required for all processors |
| Breach notification process | 72h to supervisory authority; notification to individuals if high risk |
| Record of processing activities (Art. 30) maintained | Required for orgs >250 employees or high-risk processing |

**Common GDPR gaps:**
- Relying on legitimate interest without documented balancing test
- Consent bundled with T&Cs (invalid under GDPR)
- No process for honoring data subject requests within timeframes
- Subprocessors not listed in DPA or not covered by flow-down obligations
- US transfers via invalidated Privacy Shield instead of SCCs + TIA

### CCPA/CPRA Compliance Checklist

| Requirement | Notes |
|------------|-------|
| Privacy policy discloses categories of PI collected, sold, shared | Must be updated annually |
| "Do Not Sell or Share My Personal Information" link | If applicable — sales/sharing to third parties |
| Opt-out honored within 15 business days | |
| Deletion requests honored within 45 days | With 45-day extension if notified |
| Data minimization / purpose limitation documented | CPRA addition |
| Service provider agreements with CCPA addenda | "Service provider" contract required to avoid "sale" |
| Employee/B2B notices | Separate from consumer privacy notice |
| Sensitive PI opt-in for 16 categories | SSN, precise geolocation, health, sexual orientation, etc. |
| Data retention schedules documented | CPRA requires retention limitation policy |

### HIPAA Compliance Checklist (If Applicable)

| Requirement | Notes |
|------------|-------|
| BAA signed with all business associates | Any vendor accessing PHI needs a BAA |
| Minimum necessary standard applied | Limit PHI access to what's needed for the purpose |
| PHI encryption at rest and in transit | AES-256 at rest; TLS 1.2+ in transit |
| Access controls and audit logs | Role-based access; log all PHI access |
| Breach notification timelines | 60 days to individuals and HHS; media if >500 in state |
| Annual risk assessment documented | Required by Security Rule §164.308(a)(1) |
| Workforce training records | Annual training with records retained |

### SOX / Financial Controls (If Applicable)

| Requirement | Notes |
|------------|-------|
| Material contract disclosure thresholds | Contracts >$X may require 8-K or 10-K disclosure |
| Revenue recognition clauses | Side letters, contingencies, non-standard terms |
| Related-party transaction disclosure | Board approval + proxy/10-K disclosure |
| Change of control disclosure triggers | May require Form 8-K within 4 business days |

---

## Risk Categories (CUAD 41 + Extensions)

### Document Basics
- Document Name and Type
- Parties (legal names, roles)
- Agreement Date / Effective Date
- Expiration Date
- Renewal Terms
- **Document Status** (draft/executed)
- **Blank Fields / Placeholders**

### Term & Termination
- Contract Term / Duration
- Termination for Convenience
- Termination for Cause
- Post-Termination Services
- Survival Clauses
- **Suspension Rights** (immediate vs. with notice)
- **Cure Periods**

### Assignment & Control
- Anti-Assignment Clause
- Change of Control
- Consent Requirements
- **Asymmetric Assignment** (they can, you can't)

### Financial Terms
- Payment Terms
- Price Restrictions / Adjustments
- Most Favored Nation (MFN)
- Minimum Commitment
- Volume Restrictions
- Audit Rights
- **Price Escalation Caps**
- **Reserve/Holdback Requirements**
- **Auto-Debit Authority**

### Liability & Risk
- Limitation of Liability
- Cap on Liability
- Uncapped Liability Carve-outs
- Indemnification
- Insurance Requirements
- Warranty Duration
- **Warranty Disclaimer (As-Is)**
- **Exclusive Remedy Clauses**
- **Chargeback/Return Liability**

### IP & Confidentiality
- IP Ownership Assignment
- License Grant
- Affiliate License - Licensor/Licensee
- Covenant Not To Sue
- Non-Compete
- Non-Solicitation (Employees/Customers)
- Competitive Restriction Exception
- Exclusivity
- Non-Disparagement
- Confidentiality Duration
- Third Party Beneficiary
- **Residuals Clause**
- **Feedback Ownership**
- **Open Source Compliance**
- **Pre-Existing IP Carveout**

### Employment Specific
- **At-Will vs. Term Employment**
- **Severance Conditions and Amount**
- **Good Reason Definition**
- **Equity Acceleration (Single/Double Trigger)**
- **Clawback Scope**
- **Non-Compete Enforceability by State**
- **IP Assignment Breadth**

### Privacy & Data
- **Data Ownership**
- **Data Export Rights**
- **Subprocessor Approval**
- **International Transfer Mechanisms**
- **Breach Notification Obligations**
- **Data Retention Limits**

### Dispute Resolution
- Governing Law
- Jurisdiction / Venue
- Arbitration vs Litigation
- Jury Trial Waiver
- **Class Action Waiver**
- **Offshore Jurisdiction Flags**

### Special Provisions
- ROFR / ROFO / ROFN
- Revenue/Profit Sharing
- Joint IP Ownership
- Source Code Escrow
- Irrevocable or Perpetual License
- **Data Export Rights**
- **Uptime/Availability SLA**
- **Sublicensing Rights**
- **Unilateral Amendment Rights**

---

## Market Standard Benchmarks

| Provision | Standard | Yellow Flag | Red Flag |
|-----------|----------|-------------|----------|
| **Liability cap (SaaS)** | 12 months' fees | 6-11 months | <6 months |
| **Non-compete duration** | 1-2 years | 3-4 years | 5+ years |
| **Non-compete geography** | Where business operates | State-wide | Nationwide/global |
| **Auto-renewal notice** | 90+ days | 60-89 days | <60 days |
| **Termination notice** | Mutual, 60-90 days | One-sided, 30 days | Immediate/unilateral |
| **Indemnification** | Mutual, capped | Asymmetric | Uncapped |
| **Rep survival (M&A)** | 12-18 months general | 24-30 months | 36+ months |
| **Escrow (M&A)** | 10-15% for 12-18 mo | 15-20% for 18-24 mo | >20% or >24 mo |
| **M&A indemnity cap** | 10-20% of purchase price | 20-30% | >30% |
| **Confidentiality (NDA)** | 3 years general | 2 years | 5+ years or perpetual |
| **Fee tail (broker)** | 12-18 months | 24 months | Perpetual |
| **SLA uptime** | 99.9% with credits | 99.5% | No SLA or <99% |
| **Data export** | 90 days, standard format | 30 days | None |
| **Price increase cap** | CPI or 5% annual | 10% annual | Uncapped |
| **Cure period** | 30 days | 15 days | None |
| **Severance (executive)** | 6-12 months + pro-rated bonus | 3-6 months | None |
| **Equity vesting** | 4yr / 1yr cliff | 4yr / no cliff | Immediate vest only |
| **Security deposit (lease)** | 1-2 months rent | 3-4 months | 6+ months |
| **TI allowance** | $50-150/sqft (market rate) | <$30/sqft | None |
| **GDPR breach notice** | 72 hours to DPA | Documented process | No process |

---

## Negotiability Guide

| Rating | Meaning | Examples |
|--------|---------|----------|
| **High** | Usually accepted | Mutual termination, cure periods, data export, mutual NDA |
| **Medium** | Depends on leverage | Liability cap increase, price caps, non-compete scope |
| **Low** | Rarely changed | Network rules (payments), core pricing, regulatory requirements |
| **None** | Non-negotiable | Card network mandates, banking regulations, securities laws |

**Power dynamic factors:**
- Large customer + small vendor = more leverage
- Startup + enterprise vendor = less leverage
- Competitive market = more leverage
- Sole-source vendor = less leverage
- Regulated terms = no leverage (legally required)
- Counterparty's standard form = less leverage to change major terms

---

## Drafting Mode

When asked to draft a document:

### Step 1: Gather Requirements

Ask:
- Document type?
- Parties (names, roles, entity types)?
- Jurisdiction / governing law?
- Key commercial terms (payment, term, scope of services)?
- Special requirements or unusual provisions?

### Step 2: Generate Document

Produce a complete draft with:
- Proper recitals / background section
- All standard provisions for the document type
- Placeholders for negotiated terms: `[AMOUNT]`, `[DATE]`, `[PARTY NAME]`
- Defined terms used consistently throughout
- Signature block with entity signature format

### Step 3: Flag Drafting Choices

After the draft, note:
- Provisions drafted to favor the requesting party
- Provisions where counterparty will likely push back
- Jurisdiction-specific variations to consider

---

## Jurisdiction Notes

### Non-Competes by State

| State | Status |
|-------|--------|
| California | Void for employees (Bus. & Prof. Code §16600) |
| North Dakota | Void |
| Oklahoma | Void |
| Minnesota | Void (effective 2023) |
| Colorado | Void unless executive-level + salary >$123K threshold |
| Washington | Only enforceable if salary >$100K; 18-month max |
| All other states | Reasonableness test (duration, geography, scope) |

### Choice of Law

- **Delaware**: Corp-friendly, predictable common law, preferred for commercial agreements
- **New York**: Financial agreements, sophisticated commercial courts, UCC Article 9 familiarity
- **California**: Employee-friendly, strong consumer protections, tech industry standard
- **Texas**: Employer-friendly, enforces non-competes more readily than most states
- **BVI/Cayman**: Offshore, expensive to litigate, potential red flag for enforcement
- **England/Wales**: Common law, globally recognized, LCIA/ICC arbitration commonly used

### Arbitration Venues

- **AAA (American Arbitration Association)**: Standard US commercial
- **JAMS**: US commercial, often used for larger disputes
- **SIAC (Singapore International Arbitration Centre)**: Asia-Pacific international
- **LCIA (London Court of International Arbitration)**: UK/European international
- **ICC (International Chamber of Commerce)**: Global, Paris-based, most prestigious
- **Mandatory arbitration + class waiver**: Significantly limits remedies — flag for review

### International Considerations

- **EU contracts**: GDPR compliance required if EU data subjects involved; Brussels Regulation governs jurisdiction
- **UK post-Brexit**: UK GDPR + UK DPA 2018 now separate from EU GDPR; require separate compliance analysis
- **Canada**: PIPEDA federally + Quebec Law 25 (stricter); provincial variations apply
- **Australia**: Privacy Act 1988 (amended 2022); notifiable data breach scheme
- **Singapore**: PDPA 2012; mandatory data breach notification since 2021
- **Japan**: APPI amended 2022; cross-border transfer restrictions

---

## Guardrails

- **Not legal advice**: Recommend attorney review for material terms
- **Not tax advice**: Flag tax-relevant provisions but do not opine on tax consequences
- **Jurisdiction matters**: Note when enforceability varies by state or country
- **Express uncertainty**: Say when language is ambiguous or interpretation is contested
- **No hallucination**: Only reference text actually present in the document
- **Show what's acceptable**: Always include a "Reviewed & Acceptable" section
- **Document status matters**: If already executed, analysis is informational (not actionable redlines)
- **International caveat**: Default analysis is US law; flag when non-US law may apply differently
