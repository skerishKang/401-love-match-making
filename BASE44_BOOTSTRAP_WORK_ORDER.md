# Base44 Resonance Build-Off — Bootstrap Work Order

## Authority

- Parent Issue: #1
- Repository: `skerishKang/401-love-match-making`
- Starting commit: `b3a7f5bf0d787012211488c6492cb40cb39a836c`
- Target branch: `feat/base44-resonance-buildoff`
- Current workflow state: `BOOTSTRAP_REQUIRED`

This first slice is infrastructure scaffolding only. Do not implement the full product in this slice.

## Goal

Create exactly one Base44 full-stack project under:

`base44-resonance/`

The generated project must use the Base44 backend-and-client template and remain isolated from the existing Next.js application.

## Required local procedure

1. Clone or fetch the repository.
2. Checkout `feat/base44-resonance-buildoff`.
3. Confirm the branch contains this work-order file.
4. Record:
   - `git rev-parse HEAD`
   - `git status --short`
   - `node --version`
   - `npm --version`
5. Node.js must be at least 20.19.0.
6. Install or invoke the current official Base44 CLI:
   - preferred: `npx base44@latest --version`
   - global installation is acceptable if needed.
7. If supported by the local coding agent, install official Base44 skills:
   - `npx skills add base44/skills -g`
8. Run `base44 login` or `npx base44@latest login`.
9. Stop for owner browser assistance if interactive login is required.
10. After successful login, run from repository root:

```bash
base44 create resonance-buildoff --path ./base44-resonance --template backend-and-client
```

Do not add `--deploy`.

11. If the project already exists or the command proposes creating a second remote app, stop and report the exact output. Do not create duplicates.
12. Inspect the generated project. Do not edit generated product files except for secret/build hygiene needed for the bootstrap commit.
13. Confirm `.gitignore` excludes credentials, sessions, `.env*`, dependency folders, and build outputs.
14. Run the generated install and baseline checks documented by the template.
15. Commit the deterministic generated files on the target branch.
16. Push the branch.

## Prohibited in this slice

- product feature implementation;
- AI generation calls;
- Base44 deploy;
- duplicate Base44 app creation;
- importing existing Neon data;
- deleting or rewriting existing Next.js files;
- committing tokens, credentials, sessions, `.env`, test accounts, private data, `node_modules`, or build output;
- claiming browser or deployment success without direct evidence.

## Owner browser-assistance protocol

If a browser step cannot be completed automatically, report only:

1. current URL or Base44 screen name;
2. exact action the owner must perform;
3. expected visible success state.

Wait for the owner's reported result, then continue. Do not guess or bypass authentication.

## Required bootstrap report

Return all of the following:

- exact starting HEAD and final HEAD;
- branch name;
- Node, npm, and Base44 CLI versions;
- exact create command and exit status;
- whether owner browser assistance was used;
- remote Base44 app/project name and non-secret identifier;
- generated file tree;
- changed-file list and diff statistics;
- baseline install/build/test commands with exact results;
- `git status --short` after commit;
- confirmation that no deployment or AI/integration call occurred;
- confirmation that no secret or private data was committed;
- any blocker or unexpected CLI behavior.

## Stop condition

After the bootstrap commit is pushed, stop. The Web CTO will inspect the generated structure and issue the next implementation slice.