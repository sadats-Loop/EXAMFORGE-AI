# EXAMFORGE AI — Project Roadmap

Status key: `[ ]` Not started · `[~]` In progress · `[x]` Verified complete · `[!]` Blocked

## Phase 1 — Foundation
- [ ] Inspect repository and establish Next.js App Router JavaScript-only application.
- [ ] Configure Tailwind, shared design tokens, accessible UI primitives, and responsive application shell.
- [ ] Implement light/dark theme persistence.
- [ ] Add environment variable validation and sanitized `.env.example`.
- [ ] Add Supabase browser/server client boundaries and connection health handling (no secrets in client).
- [ ] Add linting, formatting conventions, and baseline tests.
- [ ] Add manifest and installable PWA baseline; document actual offline limits.
- [ ] Verify production build and absence of TypeScript files.
- [ ] Update README, status, and roadmap.

## Phase 2 — Authentication and academic profile
- [ ] Supabase Auth sign-up, sign-in, sign-out, session handling, and protected routes.
- [ ] Profile and editable academic settings.
- [ ] Semester and subject CRUD, credits, chapters/topics.
- [ ] Configurable grading scale and assessment structures.
- [ ] Marks entry with estimated/confirmed/manual provenance.
- [ ] Tested marks, grade, semester GPA, CGPA, and what-if calculation engine.
- [ ] Prior completed credits required for cumulative projections.
- [ ] RLS policies and authorization tests for all user-owned records.

## Phase 3 — Document management
- [ ] Private upload and storage authorization.
- [ ] Document metadata, subject/semester association, processing states.
- [ ] PDF, DOCX, PPTX, TXT extraction with page/slide provenance.
- [ ] OCR for scanned documents with explicit confidence/failure states.
- [ ] Preview/download, retry, duplicate handling, and original-file retention.
- [ ] Decide and implement isolated Python processing service only where required.

## Phase 4 — Question intelligence and AI
- [ ] Extract individual questions with source-paper and page references.
- [ ] Classify question type, subject, chapter, and topic with review/edit support.
- [ ] Detect exact duplicates separately from similar questions and shared topics.
- [ ] Compute frequencies only from the user's processed source corpus.
- [ ] Source-grounded retrieval and citations for uploaded materials.
- [ ] Configurable server-side AI provider, budgets, timeouts, and graceful disabled state.
- [ ] Label AI-generated practice distinctly from historical questions.

## Phase 5 — Study planner
- [ ] Availability and exam-date inputs.
- [ ] Editable daily/weekly task planning and breaks.
- [ ] Transparent prioritization from weakness, difficulty, completion, and exam proximity.
- [ ] Task completion, missed-task rescheduling, and manual overrides.
- [ ] Spaced repetition and revision history.

## Phase 6 — Question bank and testing
- [ ] Searchable question bank and bookmarks.
- [ ] Daily test generation with configurable filters.
- [ ] Objective grading and answer explanations.
- [ ] Descriptive rubric feedback labeled as AI estimate.
- [ ] Mistake notebook and revision workflow.

## Phase 7 — Mock examinations
- [ ] Configurable exam structure and timed attempt lifecycle.
- [ ] Autosave, navigation, mark-for-review, and submission confirmation.
- [ ] Recovery of interrupted attempts where feasible.
- [ ] Objective grading and rubric-based descriptive feedback.
- [ ] Results and time-management review.

## Phase 8 — Analytics and release
- [ ] Evidence-based study and performance analytics.
- [ ] Explainable readiness score using recorded data only.
- [ ] Security/RLS/storage review and critical workflow tests.
- [ ] Responsive, accessibility, and PWA installation checks.
- [ ] Production environment and deployment documentation.
- [ ] Backup/export and operational failure guidance.
- [ ] Final release checklist and handoff.

## Cross-phase quality gates
- [ ] No `.ts` or `.tsx` files.
- [ ] No exposed secrets or service-role key in browser bundles.
- [ ] All protected data paths enforce ownership.
- [ ] Academic calculations have boundary and missing-data tests.
- [ ] AI/document failures do not break core study workflows.
- [ ] No fabricated historical analytics, marks, or readiness values.
- [ ] Status and documentation match verified implementation.
