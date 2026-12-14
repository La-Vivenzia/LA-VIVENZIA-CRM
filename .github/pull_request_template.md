<!--
Follow Conventional Commits without AI attribution trailers.
Complete every section before requesting review from Karan Patil.
-->

## Summary

<!-- What does this PR change, and why? -->

**Ticket:** <!-- LA-XX, or "none" -->

## Files Changed & Scope

<!-- List changed files; confirm no unrequested core Twenty edits, translation `.po` churn, or scratch scripts. -->

-

## Standards, Design Patterns & Verification

- [ ] `npx tsc -p tsconfig.json --noEmit`, `npx oxlint -c .oxlintrc.json .`, and `npx vitest run --project unit` pass in `packages/twenty-apps/internal/lavivenzia-crm`
- [ ] Follows `AGENTS.md` + `CLAUDE.md` (no `any`, no `@ts-ignore`, named exports only, reuses `twenty-shared/utils`, no duplicate helpers)
- [ ] Zero secrets, `.env*`, `.notes/*`, or dev credentials (`ci-lavivenzia.yaml` secret check clean)
- [ ] Commit messages contain no AI co-author trailers

## Working Proof (Required for Review)

<!-- Paste terminal check output AND attach a short working screen video or CRM logic-function trace proving end-to-end execution. -->
