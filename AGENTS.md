# EXAMFORGE AI — Agent Instructions

## Product
EXAMFORGE AI is a personal university examination preparation platform. Prioritize correctness, traceability, security, accessibility, maintainability, mobile usability, and low operating cost.

## Mandatory language and framework rules
- JavaScript ES6+ only. Use `.js` and `.jsx`.
- Never create `.ts` or `.tsx` files, TypeScript configuration, or a separate Vite app.
- Use Next.js App Router. Keep server-only code out of client components.
- Use JSDoc for non-obvious contracts where useful.
- Do not add dependencies or upgrade packages without a clear need.

## Workflow
1. Inspect the repository and read `AGENTS.md`, `PROJECT_ROADMAP.md`, and `PROJECT_STATUS.md` before changes.
2. Understand existing patterns and dependencies. Do not replace working code or scaffold over an existing app.
3. Make one coherent, scoped change at a time. Avoid unrelated refactors.
4. Validate inputs at trust boundaries; enforce authorization on the server and in database policies.
5. Run relevant tests, lint, and build checks. Report exactly what ran and what failed.
6. Update project status and roadmap after each completed phase or meaningful handoff.
7. Never claim an unimplemented or untested feature works.

## Architecture boundaries
- UI components render and collect input; business rules belong in domain modules/services.
- Keep data access, validation, integrations, and domain calculations separate.
- Use Supabase Auth, PostgreSQL, Storage, and Row Level Security. Never expose service-role credentials.
- AI calls run server-side. Provider keys are environment variables, never client bundles.
- AI is optional: core academic features must remain useful when AI is disabled or unavailable.
- Document processing must preserve original files and source locations (page/slide). Isolate OCR/parsing behind a service interface; add a separate Python service only when needed.
- Historical question analytics must derive exclusively from uploaded and processed source papers. Store provenance and distinguish exact duplicates, similar wording, shared topics, and generated practice.
- Clearly label estimated, confirmed, manually entered, and projected academic values.
- Make grading scales and assessment structures configurable; do not hardcode university rules into calculation logic.

## Academic calculation integrity
- Validate marks against each assessment's maximum.
- Do not treat missing marks as zero unless the user explicitly chooses that interpretation.
- Prevent division by zero and invalid/negative credits.
- Semester GPA is credit weighted.
- CGPA projections require both prior CGPA and prior completed credits; never invent either.
- Keep pure calculation functions deterministic and unit tested.
- Display whether outputs are confirmed, estimated, projected, or incomplete.

## Security and privacy
- Treat all client input, uploaded files, AI output, and extracted content as untrusted.
- Validate file type, size, ownership, and access before processing or download.
- Apply RLS to every user-owned table and private storage access.
- Verify the authenticated user on every protected server operation; never trust a client-supplied user ID.
- Avoid logging secrets, document contents, or sensitive academic records.
- Return safe errors without leaking stack traces or credentials.
- Do not commit secrets. Keep `.env.local` ignored and maintain a sanitized `.env.example`.

## UX and accessibility
- Calm, minimal, responsive, mobile-first interface.
- Warm off-white, charcoal, muted sage, and slate-blue visual direction.
- Support light and dark themes, keyboard navigation, visible focus, semantic controls, accessible contrast, and reduced motion.
- Include loading, empty, error, and success states. Confirm destructive actions.
- Dashboard prioritizes the next useful study action; analytics belong in their own section.
- Avoid decorative charts, excessive cards, and fabricated metrics.

## Data and migrations
- Use versioned Supabase SQL migrations for schema and RLS changes.
- Keep constraints, indexes, and policies alongside schema changes.
- Prefer explicit relationships and constraints; avoid speculative tables.
- Seed only clearly identified editable sample/initial profile data. Never seed fabricated performance history.
- Make migrations safe to review and document any manual Supabase setup.

## Testing and delivery
- Add tests for domain logic and regression cases.
- Test authorization boundaries and ownership isolation for protected workflows.
- Run available lint, tests, and production build after relevant changes.
- Check that no TypeScript files were introduced.
- Summarize changed files, behavior, test commands/results, migration/setup steps, and blockers concisely.
- Update `PROJECT_STATUS.md` and `PROJECT_ROADMAP.md` at each phase handoff.
