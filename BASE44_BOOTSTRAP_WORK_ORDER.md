# Base44 Resonance Build-Off — Bootstrap Work Order

## Authority

- Parent Issue: #1
- Workspace and browser operations: #2
- Workspace baseline values: #4
- Repository: `skerishKang/401-love-match-making`
- Starting commit: `b3a7f5bf0d787012211488c6492cb40cb39a836c`
- Target branch: `feat/base44-resonance-buildoff`
- Current workflow state: `BOOTSTRAP_REQUIRED`
- Required runbook: `BASE44_WORKSPACE_AND_BROWSER_RUNBOOK.md`

This first slice is infrastructure scaffolding and operational setup only. Do not implement the full product in this slice.

## Goal

1. Verify and normalize the existing credit-bearing Base44 workspace.
2. Establish safe CLI and browser access for the Local Validator.
3. Create exactly one Base44 full-stack project under:

`base44-resonance/`

The generated project must use the Base44 backend-and-client template and remain isolated from the existing Next.js application.

## Required local procedure

1. Clone or fetch the repository.
2. Checkout `feat/base44-resonance-buildoff`.
3. Confirm the branch contains:
   - `BASE44_BOOTSTRAP_WORK_ORDER.md`;
   - `BASE44_WORKSPACE_AND_BROWSER_RUNBOOK.md`.
4. Read both documents before performing any Base44 action.
5. Record:
   - `git rev-parse HEAD`;
   - `git status --short`;
   - `node --version`;
   - `npm --version`.
6. Node.js must be at least 20.19.0.
7. Install or invoke the current official Base44 CLI:
   - preferred: `npx base44@latest --version`;
   - global installation is acceptable if needed.
8. If supported by the local coding agent, install official Base44 skills:
   - `npx skills add base44/skills -g`.
9. Run `base44 login` or `npx base44@latest login`.
10. Use the browser-control strategy in `BASE44_WORKSPACE_AND_BROWSER_RUNBOOK.md`:
    - preferred: CLI device-code login plus dedicated temporary Chrome profile;
    - routine browser actions: Playwright/CDP when available;
    - owner-assisted checkpoint only for password, 2FA, OAuth consent, billing, or other protected actions.
11. Verify CLI identity with `base44 whoami`; redact the email in evidence.
12. In the active Base44 workspace, open Settings → Credit usage and confirm the reported 2,000 promotional credits belong to this workspace.
13. Record message-credit and integration-credit balances separately.
14. Do not create a new workspace. If the credits are not visible, stop and report.
15. After confirming the correct workspace, set and verify:
    - Workspace name: `AI Revenue Lab · Base44 Build-Off`;
    - Workspace description: `AI Revenue Lab의 Base44 Dev Build-Off 전용 워크스페이스입니다. 공명(Resonance) 앱의 개발·검증·배포와 대회 제출 증거 관리에 사용합니다.`
16. Confirm after reload:
    - Plan remains Free;
    - role remains Owner;
    - members remain 1;
    - data residency remains unchanged;
    - no connector, custom integration, MCP connection, API key, paid skill, governance, billing, or authentication policy was added or changed.
17. After workspace verification, run from repository root:

```bash
base44 create resonance-buildoff --path ./base44-resonance --template backend-and-client
```

Do not add `--deploy`.

18. If the project already exists or the command proposes creating a second remote app, stop and report the exact output. Do not create duplicates.
19. Inspect the generated project. Do not edit generated product files except for secret/build hygiene needed for the bootstrap commit.
20. Confirm `.gitignore` excludes credentials, sessions, `.env*`, dependency folders, and build outputs.
21. Run the generated install and baseline checks documented by the template.
22. Record credit balances again after app creation and calculate the observed delta.
23. Commit the deterministic generated files on the target branch.
24. Push the branch.

## Browser automation requirements

Where local browser automation is available, the Local Validator should directly perform routine navigation, input, save, reload, screenshot, console, network, and viewport checks.

Use a dedicated temporary browser profile. Do not attach automation to the owner's normal Chrome profile.

When browser automation cannot proceed, report only:

1. current URL or screen name;
2. exact action the owner must perform;
3. expected visible success state;
4. whether the action affects credits, permissions, authentication, billing, or deployment.

Wait for the owner's reported result, then continue. Do not guess or bypass authentication.

## Prohibited in this slice

- product feature implementation;
- AI generation calls;
- Base44 deploy;
- duplicate Base44 app or workspace creation;
- plan upgrade or billing change;
- data-residency change;
- membership changes;
- connector, MCP, OAuth, custom integration, or API-key setup;
- importing existing Neon data;
- deleting or rewriting existing Next.js files;
- committing tokens, credentials, sessions, `.env`, test accounts, private data, `node_modules`, or build output;
- attaching browser automation to the owner's normal profile;
- claiming browser, settings, credit, or deployment success without direct evidence.

## Owner-controlled actions

The Local Validator may navigate to these checkpoints but the owner must complete or explicitly approve:

- password entry;
- 2FA code entry;
- OAuth permission consent;
- billing or plan change;
- API-key generation or exposure;
- data-residency change;
- member invitation/removal;
- final contest enrollment and submission.

## Required bootstrap report

Return all of the following:

- exact starting HEAD and final HEAD;
- branch name;
- Node, npm, and Base44 CLI versions;
- browser-control mode used;
- exact temporary Chrome launch/connection method if automation was used;
- whether owner assistance was used and for which protected action;
- CLI `whoami` result with email redacted;
- active workspace name before and after;
- workspace description after save;
- plan, role, member count, and data-residency observation;
- credit balances before and after app creation, separated by type;
- exact create command and exit status;
- remote Base44 app/project name and non-secret identifier;
- generated file tree;
- changed-file list and diff statistics;
- baseline install/build/test commands with exact results;
- redacted Overview and Credit usage evidence;
- `git status --short` after commit;
- confirmation that no deployment or AI/integration call occurred;
- confirmation that no secret, password, 2FA code, API key, auth token, billing data, or private user data was committed;
- any blocker or unexpected CLI/browser behavior.

## Stop condition

After the workspace setup, project scaffold, baseline checks, and bootstrap commit are pushed, stop. The Web CTO will inspect the generated structure and issue the next implementation slice.
