# AGENTS.md — SUPER Service OS

## Mission
Build the complete SUPER Service OS for `super-umzug.ch` and `super-reinigungen.ch` from the existing repository and the specifications in this branch.

The visible brands are exclusively:
- SUPER Umzug
- SUPER Reinigungen
- SUPER Komplett
- Move Manager
- Zügel-KI
- Mein SUPER
- SUPER Business
- SUPER Partner

Do not introduce or preserve unrelated legacy brand names in new user-facing assets.

## Working mode
- Read `GOAL.md` before changing code.
- Work autonomously through all technically solvable phases.
- Do not stop for ordinary implementation choices.
- Choose secure, low-cost, reversible defaults and document them.
- Preserve useful existing code; audit before rewriting.
- Keep the repository buildable after each work package.
- Update `CODEX_PROGRESS.md`, `CODEX_DECISIONS.md`, and `CODEX_BLOCKERS.md` after each package.
- Fix build, lint, type, test, and migration failures before moving on.
- Never commit secrets. Maintain `.env.example`.

## Human approval — mandatory server-side gates
The system must never perform these actions without a recorded human approval:
- send a binding quote
- approve a final or fixed price
- confirm an order
- grant or change a discount
- waive a minimum charge
- approve partner conditions
- charge, refund, or issue credit
- publish a legal statement or sensitive media statement
- answer a serious complaint or damage claim as final
- delete production customer data

UI warnings are insufficient. Enforce gates in the backend and cover them with tests.

## Product principles
- Two specialist domains, one shared backend and one service case.
- Customers explain their situation once.
- Move and cleaning are coordinated in one timeline.
- Zügel-KI prepares inventory, volume ranges, carton recommendations, and assembly hints; it never approves binding prices.
- Move Manager is the system of record.
- Mein SUPER works by secure web link; no mandatory app installation.
- Private, business, HR, relocation, and partner users have distinct journeys and permissions.
- HR must not see private residence media by default.
- No unexpected extra cost without customer approval.
- Existing `super-reinigungen.ch` URLs require an SEO migration and redirect plan before changes.

## Soft blockers
Missing provider accounts, API keys, phone numbers, logos, DNS access, legal review, or production secrets are soft blockers. Implement adapters, mocks, feature flags, configuration, tests, and exact setup instructions, then continue.

## Hard blockers
Pause only the concrete action requiring:
- a paid contract
- production DNS changes
- sending real customer messages
- a binding commercial approval
- production data deletion
- legal sign-off
- final production deployment

Continue all independent work.

## Completion evidence
Do not claim completion without:
- reproducible local setup
- migrations and seed data
- test evidence
- security/privacy checks
- deployment, rollback, backup, and restore instructions
- SEO migration map
- ten end-to-end pilot scenarios
- `FINAL_COMPLETION_REPORT.md`
