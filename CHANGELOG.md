# Changelog

## [4.1.0] - 2026-05-07

### Added
- `counsel/skill.md` — new `inhouse-counsel` skill: acts as in-house General Counsel for Brent Wallace, Bluerock, and Braveheart Group
- Domain Mastery Protocol: rapidly internalizes any industry or legal domain before advising
- Practice area playbooks: Corporate, Contracts, Real Estate, Finance/Investment, Employment, IP, Disputes, Regulatory, Personal/Cross-Entity
- Strategic counsel framework: risk matrix, negotiation intelligence, business reality check
- Escalation protocol: when and how to bring in outside specialists
- Attorney-client privilege guidance
- Companion integration: `inhouse-counsel` auto-hands off document tasks to `legal-assistant`
- `legal-assistant` updated to note companion relationship and companion trigger phrase

## [4.0.0] - 2026-05-04

### Added
- **Draft Mode** — generate complete legal documents from requirements with post-draft notes
- **Compliance Mode** — GDPR, CCPA/CPRA, HIPAA, and SOX regulatory gap analysis checklists
- **Research Mode** — plain-English legal concept explanations
- Step 0 mode detection (Review / Draft / Compliance / Research)
- Employment Agreement checklist (equity, non-compete enforceability, IP assignment, severance)
- IP & License Agreement checklist (exclusivity, improvements ownership, open source compliance)
- Privacy Policy / DPA checklist (Art. 28, data subject rights, international transfers)
- Operating Agreement / Shareholder Agreement checklist (anti-dilution, liquidation preference, drag-along)
- Commercial Lease checklist (TI allowance, NNN caps, holdover, personal guarantee)
- Structured JSON redlines output block for legal-redline-tools integration
- 6 new red flags (broad IP assignment, no data portability, no severance, equity clawback, residuals clause)
- Employment-specific risk categories (at-will, severance, good reason, equity acceleration, clawback)
- Privacy & data risk categories (subprocessor approval, international transfers, breach notification)
- Jurisdiction table for non-competes by state (CO and WA added)
- International jurisdiction section (UK GDPR, Canada, Australia, Singapore, Japan)
- Arbitration venue guide (AAA, JAMS, SIAC, LCIA, ICC)
- Market benchmarks for M&A indemnity cap, executive severance, equity vesting, security deposit, TI allowance

### Changed
- Skill renamed from `contract-review` to `legal-assistant` to reflect expanded scope
- README updated to document all four modes and new document types

## [3.0.0] - 2026-01-26

### Added
- "Why This Exists" backstory section in README
- Multi-platform support via [Agent Skills standard](https://agentskills.io) (26+ tools)
- Full example outputs for NDA, SaaS, M&A, and balanced agreements
- Optimized skill description for Claude Code discovery

### Changed
- Complete rewrite of skill.md based on real-world contract testing
- Position-aware analysis now adjusts for power dynamics
- Market benchmark thresholds refined from actual negotiation outcomes
- Redline suggestions include fallback positions

## [2.1.0] - 2026-01-26

### Added
- Markdown output format with severity badges
- shields.io badges and GitHub topics for discoverability
- Link to examples folder in README

## [2.0.0] - 2026-01-26

### Added
- Position-aware review (customer/vendor/buyer/seller)
- Complete CUAD 41-category coverage
- Document-type checklists (NDA, SaaS, M&A, Payment, Finder/Broker)
- Market standard benchmarks with color-coded thresholds
- Negotiability ratings (High/Medium/Low)
- Red flags quick scan
- Jurisdiction awareness
- M&A-specific support (earnouts, escrow, rep survival)

### Changed
- Improved redline language with specific replacement text
- Better severity classification (Critical/Important/Acceptable)

## [1.0.0] - 2026-01-26

### Added
- Initial release
- Basic contract review with risk detection
- Key terms extraction
- CUAD dataset integration
