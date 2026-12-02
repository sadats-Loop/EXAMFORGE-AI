# EXAMFORGE AI — Project Status

Last updated: 2026-12-03

## Current state
- Repository: `sadats-Loop/EXAMFORGE-AI`
- Default branch: `main`
- Repository was confirmed empty during initialization.
- No application code, dependencies, migrations, or tests have been verified yet.
- Initial project governance documents are being established.
- Current phase: **Phase 1 — Foundation**
- Current implementation status: **Not started**

## Product constraints
- Next.js App Router; JavaScript/JSX only (`.js`, `.jsx`). No TypeScript.
- Supabase Auth, PostgreSQL, Storage, and RLS.
- Vercel deployment target.
- AI is provider-independent, server-side, optional, and cost-conscious.
- User timezone: `Asia/Dhaka`; currency: BDT.
- Academic defaults are editable profile inputs, not permanent calculation assumptions.
- CGPA projections require prior completed credits; never infer missing credits.
- Historical question insights must be traceable to uploaded papers.

## Initial academic profile defaults
- University: Daffodil International University
- Department: Software Engineering
- Current CGPA: 2.65 (editable)
- Target CGPA: 3.30 (editable)
- Target semester GPA: 3.30 (editable)
- Tuition waiver threshold: 3.25 semester GPA and 35% target, supplied by user and not independently verified.
- Current semester subjects and mark estimates are specified in the project brief; they must be entered as editable estimated values, not treated as confirmed results.
- Prior completed credits: **unknown; must be entered by user before exact cumulative projections**.

## Architecture direction
- Separate UI, domain logic, data access, validation, and integrations.
- Pure, tested academic calculation modules.
- Supabase migrations and RLS for every user-owned data domain.
- Document processing isolated behind a service interface; separate Python service only if justified.
- Preserve document/page/slide provenance for extracted content and questions.
- Core application remains usable without AI.

## Immediate next action
Run the Phase 1 Codex repository-inspection and foundation task. Inspect the existing local checkout before scaffolding, then implement only the verified missing foundation. Do not overwrite user work.

## Blockers / unknowns
- Confirm that the local VS Code workspace is cloned from this repository.
- Supabase project and credentials are not yet configured.
- No AI provider or API key has been selected; AI must remain disabled gracefully until configured.
- No exam dates or study availability have been supplied; do not fabricate a schedule.
- No existing local files, scripts, tests, or build status have been inspected.

## Latest handoff
Repository discovery found the user's empty GitHub repository and confirmed write access. Initial architecture and project governance are established; no application feature is claimed as implemented.
