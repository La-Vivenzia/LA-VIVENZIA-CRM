@CLAUDE.md

---

# La Vivenzia CRM — Organization Standards & PR Rules

In addition to Twenty's upstream house rules in `CLAUDE.md`, **every developer and every tool** (AI assistant or manual editor) working in `La-Vivenzia/LA-VIVENZIA-CRM` must enforce:

## 1. Universal Coding & Design Pattern Discipline

- **Application Focus:** Keep La Vivenzia custom modules inside `packages/twenty-apps/internal/lavivenzia-crm/` (`lv-*`) rather than scattering fork edits into Twenty core packages unless explicitly approved.
- **Strict TypeScript:** Zero `any`, zero `@ts-ignore` / `@ts-expect-error`, zero `eslint` / `oxlint` rule disables (`CLAUDE.md` house rules).
- **Reuse Existing Guards & Modules:** Always reuse `twenty-shared/utils` (`isDefined`, `isNonEmptyString`, etc.) and existing CRM helpers rather than reimplementing utilities.
- **Boundary Validation & Fail-Open Safety:** Validate webhook/external payloads cleanly and keep external integrations (WhatsApp, Platform webhooks, AI helpers) timeout-guarded and resilient.

## 2. Security, Credentials & Commit Hygiene

- **Zero Secrets:** Never commit `.env*`, API tokens, `Lv!...` dev passwords, `.notes/` files, or scratch debug scripts (`check_*.js`, `bump_*.js`).
- **Clean Build Configs:** Never inject `createRequire`, dynamic `eval`, or obfuscated scripts inside build or bundler configs.
- **No AI Trailers in Commits:** Never add co-author AI trailers or "Generated with..." lines in commit messages (`CLAUDE.md`).

## 3. Mandatory Verification & PR Working Proof

Before requesting review from Karan Patil on any PR targeting `main`:
1. In `packages/twenty-apps/internal/lavivenzia-crm`, verify:
   - `npx tsc -p tsconfig.json --noEmit`
   - `npx oxlint -c .oxlintrc.json .`
   - `npx vitest run --project unit`
2. Keep `git diff --name-only` strictly scoped (no unrequested `locales/*.po` or core churn).
3. Attach passing terminal output **and** a brief working demo video or logic-function trace proving end-to-end execution.
