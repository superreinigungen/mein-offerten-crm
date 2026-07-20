# GOAL.md — SUPER Service OS

## 1. End goal
Transform the current repository into a production-ready, testable and documented operating system for two connected Swiss service brands:

- `super-umzug.ch`: moving, transport, packing, assembly, private moves, business moves, HR/employee moves, relocation and expat services.
- `super-reinigungen.ch`: move-out cleaning, final cleaning, handover-oriented cleaning, office and facility cleaning.

The two domains remain specialist brands but share one backend, one customer record, one approval system, one calendar, one portal and one agent architecture.

Public promise:
- SUPER Umzug: **Umzug super einfach gemacht.**
- SUPER Reinigungen: **Sauber bis zur Abnahme.**
- SUPER Komplett: **Umziehen. Reinigen. Abgeben. Super einfach.**

The system must support private customers, companies, HR teams, relocation agencies, expats and recurring business partners.

## 2. Existing code first
Audit the complete repository before rewriting anything.

Create an evidence-based inventory of:
- framework, package versions and build commands
- existing screens, models, providers and services
- working, partial, simulated and dead features
- demo login, local storage and placeholder email behavior
- current price rules and duplicated constants
- security risks, secrets and client-side provider calls
- tests, missing tests and build failures
- reusable CRM, quote, order, design and statistics components
- any actual Move Manager or Zügel-KI code present locally or in sibling folders

If the real Move Manager/Zügel-KI source exists, integrate it through adapters and preserve useful modules. If it is absent, implement compatible production modules from the contracts below and leave a documented legacy import adapter.

## 3. Product architecture
Create one shared `ServiceCase` as the system of record.

A case may contain:
- person and organisation
- persona: private, business, HR, relocation, partner
- brand: move, cleaning, complete
- start and destination addresses
- floors, lift, walking distance and parking
- survey and uploaded media
- Zügel-KI analysis runs
- versioned inventory
- cleaning scope
- calculation and quote versions
- approvals
- appointments
- move, cleaning and handover service orders
- communications
- documents and invoices
- audit events

Do not create separate duplicate leads for move and cleaning.

## 4. Public websites
Build or prepare production-grade applications for both domains with one shared design system and separate personalities.

### super-umzug.ch minimum pages
- homepage
- private move Zurich
- moving prices Zurich
- moving quote Zurich
- business move Zurich
- small office move Zurich
- large company move Zurich
- internal office relocation
- employee move for HR
- relocation move Zurich
- expat moving Zurich in English
- moving plus cleaning Zurich
- partner programme
- Zügel-KI / digital survey
- Move Manager / Mein SUPER explanation
- contact, about, privacy, terms

### super-reinigungen.ch minimum pages
- homepage
- move-out cleaning Zurich
- final cleaning Zurich
- cleaning with defined handover guarantee
- residential cleaning Zurich
- office cleaning Zurich
- building and facility cleaning
- cleaning for property managers
- cleaning for relocation agencies
- cleaning plus move
- prices and quote
- contact, about, privacy, terms

### Shared UX
- service router: private, business, HR/relocation, partner
- visible telephone, WhatsApp and consultation option
- calendar popup for free, non-binding consultation
- short dynamic forms, not one long universal form
- digital start with photos/video where appropriate
- personal on-site consultation for complex business cases
- cross-domain navigation that clearly identifies the sister brand

## 5. Business request router
The first business question is always the situation:
- small office move / individual transport
- large company or site move
- internal relocation / facility task
- HR employee move
- relocation / expat
- practice, law firm or sensitive operation
- recurring cleaning
- partner programme

Open only 5–7 relevant questions per route. Keep direct call, WhatsApp and calendar help visible.

## 6. Zügel-KI
Zügel-KI replaces unnecessary standard site visits for suitable private, employee and expat moves.

### Input
- photos
- short videos
- optional manual inventory
- addresses and access details

### Output
- rooms
- object list and quantities
- volume range per item and total
- confidence values
- evidence links
- assembly/disassembly hints
- packing hints
- recommended cartons
- heavy/special-object flags
- missing-room and uncertainty flags

### Required workflow
1. secure upload
2. asynchronous processing
3. customer room-by-room review
4. corrections and exclusions
5. versioned confirmation
6. human operational review when thresholds require it
7. pricing recommendation
8. human price approval

Never communicate false precision or guaranteed AI accuracy. Low-confidence, high-risk, heavy, art, archive or complex-access cases must escalate to video call or on-site review.

### Privacy
- signed, expiring upload/download URLs
- file type and size validation
- malware checks
- retention and deletion policies
- access logging
- no model-training use of customer media by default
- optional automatic redaction of faces, documents and screens
- HR cannot access private home media unless the employee explicitly grants it

## 7. Move Manager
Move Manager must become the operating cockpit for:
- leads and service cases
- customer and organisation records
- inventory and media review
- cleaning scope
- quotes and revisions
- approval queue
- calendar and dispatch
- move, cleaning and handover jobs
- team assignments
- customer communication
- invoices and documents
- partner accounts
- review, complaint and damage workflows
- reporting and audit log

## 8. Mein SUPER
Extend the existing quote-link idea into a secure portal without mandatory app installation.

Users can:
- review inventory
- upload missing media
- view and discuss quotes
- approve or reject allowed changes
- see appointments and tasks
- follow move, cleaning and handover progress
- view the assigned captain/team where configured
- approve additional scope before it is performed
- report a problem or damage
- download documents and handover dossier
- view invoices and aftercare

Sensitive actions require stronger verification. Magic links must expire and be revocable.

## 9. HR and relocation journey
HR creates a case with employee identity, service allowance, budget/freigabe level, deadlines and billing details.

The employee receives a private German/English link and completes Zügel-KI, inventory confirmation and personal scheduling.

HR may see:
- case completeness
- business-relevant volume class
- quote and approval status
- appointment and job status
- invoice

HR must not see private photos, videos, personal objects or unrelated notes by default.

## 10. SUPER Komplett
A combined customer journey produces one coordinated plan with three linked service orders:
- move order
- cleaning order
- handover order

Required digital handover between teams:
- property empty
- cellar/attic/balcony status
- keys transferred
- damage documented
- cleaning authorised to start
- handover date confirmed

The customer must not mediate information between the teams.

## 11. Pricing and approvals
Use deterministic pricing rules for:
- team and vehicle
- volume
- estimated work time
- distance and travel
- floors, lift and walking distance
- parking
- assembly and packing
- special objects
- cleaning and material
- evening/weekend rules
- minimum charge
- partner conditions
- discounts and risk reserve

Initial moving reference rates to store as configurable, not hard-coded duplicates:
- 1 person + 20 m³ truck: CHF 129/h
- 2 people + 20 m³ truck: CHF 195/h
- 3 people + 20 m³ truck: CHF 249/h
- 4 people + 40 m³ truck: CHF 329/h
- 5 people + 40 m³ truck: CHF 419/h

The final legal entity, VAT status, minimum charge and exclusions remain configuration and approval items.

Every quote must clearly show:
1. included
2. excluded
3. assumptions
4. detected risks
5. optional services

No extra cost may be charged without an explained scope change and customer approval.

## 12. Partner programme
Implement configurable partner tiers for HR, relocation, property, facility and recurring business clients.

Planned benefits, subject to human approval and contractual conditions:
- no standard three-hour minimum for defined partner micro-jobs
- 10% partner discount on qualifying move work from four hours
- personal contact
- simplified requests
- customer portal
- employee/expat workflow
- move and cleaning coordination
- monthly overview and optional consolidated billing

All exceptions and discounts must be auditable and server-side approved.

## 13. Backend and data
Implement a production backend with:
- PostgreSQL
- migrations
- repository/service layer
- server-side validation
- authentication and role-based authorisation
- audit events
- object storage
- job queue/worker for media and AI
- rate limits
- idempotency
- error handling and retries
- backup and restore process

Replace local/demo persistence through adapters. Keep a demo adapter only for local showcase where useful.

## 14. Integrations
Create provider interfaces and working mock/sandbox implementations for:
- transactional email
- Google/Microsoft calendar
- maps, geocoding, routes and distances
- object storage
- AI vision and text providers
- WhatsApp/business messaging
- PDF/document generation
- invoices and Swiss QR bill
- analytics, monitoring and error tracking

Missing production credentials must not stop implementation.

## 15. Agent system
Prepare controlled agents for:
- inbox routing
- lead qualification
- advisory/sales voice
- quote drafting
- calendar and parking
- move planning
- cleaning scope and handover
- HR/relocation
- partner management
- SEO growth and local SEO
- content, UX writing and internal linking
- brand, image, social and quiz creation
- reviews and reputation
- PR and data journalism
- compliance, platform policy and audit

Agents may research, draft, classify, schedule and recommend. Binding or sensitive actions use human approval.

## 16. SEO and migration
Create a complete SEO implementation and migration plan.

Requirements:
- preserve valuable existing `super-reinigungen.ch` URLs where possible
- crawl/export old URLs before launch
- map every changed URL to a relevant 301 target
- one primary search intent per page
- prevent cross-domain cannibalisation
- self-referencing canonicals
- XML sitemaps, robots, breadcrumbs and internal links
- structured data for organisation, local business, moving company, cleaning service, services, FAQs, articles and video where valid
- German and English relocation content
- Google Search Console and Bing setup checklist
- local pages only with real local utility
- no scaled thin content or fake reviews

Produce page maps, metadata, content briefs, schema and acceptance tests.

## 17. Design and brand
Create one SUPER family, not identical cloned websites.

Shared:
- typography
- grid
- form system
- buttons
- icon language
- portal components
- quality and trust modules

SUPER Umzug personality:
- active, organised and spatial
- primary route blue with restrained energetic accent

SUPER Reinigungen personality:
- precise, calm and premium
- lake teal/mint palette

Combined pages use a controlled move-to-clean transition. Avoid falling back to the same yellow/black dashboard treatment used in earlier drafts.

Provide at least three materially different design explorations before freezing the final design system.

## 18. Security and Swiss privacy
Implement privacy by design:
- data minimisation
- explicit purpose and retention
- role-based media access
- deletion workflow
- data export
- processor/provider register template
- consent and legal-basis recording where required
- encryption in transit and at rest through chosen providers
- secret management
- security headers
- dependency and secret scans
- incident runbook

Terms, guarantee wording and legal notices must be treated as drafts pending Swiss legal review.

## 19. Testing
Required:
- unit tests
- integration tests
- API/contract tests
- database migration tests
- role and privacy tests
- upload/media tests
- E2E tests
- accessibility tests
- performance budgets
- security and secret scans
- backup/restore test
- AI evaluation set for inventory, volume, carton and assembly outputs

Ten mandatory pilot scenarios:
1. small private move
2. 3.5-room move
3. move plus cleaning and handover
4. HR employee move
5. English-speaking expat
6. small office move
7. large company move
8. low-confidence AI case
9. approved scope change on job day
10. complaint or damage case

## 20. Delivery phases
Execute in order and continue autonomously:
- P00 audit and baseline
- P01 repository safeguards and architecture decision records
- P02 shared domain model and API contracts
- P03 production persistence and auth
- P04 secure media pipeline
- P05 Zügel-KI analysis and evaluation
- P06 customer inventory review/versioning
- P07 deterministic pricing and human approval
- P08 Move Manager integration
- P09 cleaning scope and SUPER Komplett
- P10 Mein SUPER
- P11 HR/relocation and privacy separation
- P12 business router and partner programme
- P13 both websites and shared design system
- P14 SEO migration, schema and content
- P15 integrations, agents and operational dashboards
- P16 security, backup, monitoring and runbooks
- P17 ten pilot scenarios and fixes
- P18 staging-ready release and final report

## 21. Required persistent files
Maintain throughout execution:
- `CODEX_PROGRESS.md`
- `CODEX_DECISIONS.md`
- `CODEX_BLOCKERS.md`
- `OWNER_ACTIONS.md`
- `CHANGELOG.md`

## 22. Definition of done
The goal is complete only when:
- the repository builds from documented clean setup
- production paths do not rely on demo login or local-only persistence
- both brands and all target personas have working journeys
- Zügel-KI produces reviewable versioned inventories
- human approval is enforced server-side
- combined move/cleaning/handover cases work
- portals enforce correct role visibility
- tests and ten pilot scenarios pass
- SEO migration and redirect plan is complete
- security, privacy, backup, restore, deploy and rollback documentation exists
- a reviewer can run the system locally or on staging
- `FINAL_COMPLETION_REPORT.md` lists implementation, evidence, limitations, provider assumptions and exact remaining owner actions

Missing production secrets, DNS changes or legal approval do not prevent technical completion if integrations are implemented, tested in sandbox/mock mode and documented as exact final actions.
