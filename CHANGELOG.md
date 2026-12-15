# Changelog

All notable changes to the Open-Source AI Adoption Playbook will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.3] - 2026-12-15

### Fixed

- The site builds again: the workflows use Node.js 20 and `engines.node` asks for 20 or later, as Docusaurus requires (B-005).

## [1.1.2] - 2026-12-15

### Security

- The repository was rebuilt with a fresh history, so the documents removed in 1.1.0 can no longer be reached through
  old commits. The tags of 1.0.0, 1.1.0 and 1.1.1 went with that history; their notes stay below (B-004).

## [1.1.1] - 2026-12-15

### Fixed

- The MIT copyright line names Steff Vanhaverbeke, the only author, instead of an anonymous contributors group (B-003).

## [1.1.0] - 2026-12-15

### Added

- `TRADEMARKS.md`: the CoachSteff name and signature are all rights reserved, the content stays MIT (B-001).
- `BACKLOG.md` (B-001).
- A README top with release, licence, brand and educational-example badges, and the educational-example notice (B-001).

### Changed

- `CONTRIBUTING.md` says the repository takes no contributions and may be copied under the MIT licence (B-001).
- The README, the AI context files and the site no longer invite contributions: no "edit this page" links, no
  Discussions link (B-001).
- `SECURITY.md` no longer carries a placeholder email; it points to coachsteff.live (B-001).
- GitHub issues and projects are off, the repository has a homepage and topics (B-001).

### Removed

- `CODE_OF_CONDUCT.md` (an unfilled template), the issue templates and the pull request template (B-001).
- Four documents from `sources/` that are not for open publication: the book "Being Replaced" (all rights reserved),
  the two Cognitive Agility papers and the AI Explorers course text. They remain in the git history (B-001).

## [1.0.0] - 2025-01-27

### Added

**Core Documentation:**
- Complete documentation structure with 5 major sections
- Getting Started guide with overview and 2025 AI adoption mandate
- Comprehensive Governance & Compliance section:
  - EU AI Act practical compliance path
  - Gartner's AI TRiSM framework
  - NIS2 Directive integration for AI systems
  - Digital sovereignty strategy
  - Agentic AI governance framework
- Human-Centric Adoption section:
  - Employee Value Proposition for AI era
  - Change management playbook based on McKinsey's "Rewired" framework
  - 6-step upskilling framework for HR
  - 4-step Shadow AI management playbook
- Adoption Engine with 5-phase framework:
  - AI maturity assessment tool
  - Strategic prioritization frameworks (6 models)
  - 7-workstream AI roadmap (Gartner framework)
  - Multi-dimensional value measurement (ROI/ROE/ROF)
  - Pilot-to-production scaling guide with ModelOps
- Role-specific checklists:
  - CTO/CAIO actionable checklist
  - HR Business Partner checklist
  - Business Owner checklist
  - McKinsey's 12 adoption practices

**Project Infrastructure:**
- Docusaurus 3.1 documentation site
- GitHub Pages deployment configuration
- MIT License
- Professional README with badges and quick start
- Complete navigation structure

**Community Files:**
- Comprehensive CONTRIBUTING.md with guidelines
- CODE_OF_CONDUCT.md (Contributor Covenant 2.1)
- SECURITY.md for vulnerability reporting
- GitHub issue and PR templates

**Technical Setup:**
- Automated GitHub Actions deployment workflow
- Proper gitignore configuration
- Package.json with all dependencies
- Build and development scripts

### Documentation Stats
- **24 documentation pages** across 5 major sections
- **10,000+ words** of original content
- **80+ citations** to authoritative sources (McKinsey, Gartner, Deloitte, EU regulations)
- **20+ frameworks and tools** for practical implementation

### Key Features
- Evidence-based approach grounded in 2024-2025 research
- EU-specific focus with comprehensive regulatory coverage
- Human-centric methodology addressing the 81% of failures caused by human factors
- Role-based guidance for entrepreneurs, HR, CTOs, and change agents
- Actionable checklists and frameworks, not just theory

---

## Future Releases

### Planned for v1.1.0
- Interactive maturity assessment tool
- Use case prioritization calculator
- Case studies section
- Context engineering guide
- Cognitive agility framework

### Planned for v1.2.0
- AI-powered interactive assistant
- Workshop facilitation guides
- Additional translations (DE, FR, ES, NL, IT)
- Video tutorials
- Downloadable templates

### Planned for v2.0.0
- Community contributions integration
- Real-world case study database
- Interactive tools and calculators
- Multi-language support
- Community forums

---

## Release Notes Format

Each release will document:
- **Added**: New features, documentation, or capabilities
- **Changed**: Updates to existing content or functionality
- **Deprecated**: Features being phased out
- **Removed**: Deleted features or content
- **Fixed**: Bug fixes and corrections
- **Security**: Security-related changes

---

[Unreleased]: https://github.com/CoachSteff/ai-adoption/compare/v1.1.3...HEAD
[1.1.3]: https://github.com/CoachSteff/ai-adoption/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/CoachSteff/ai-adoption/releases/tag/v1.1.2
