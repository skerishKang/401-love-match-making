# Base44 Resonance Build-Off — Workspace and Browser Runbook

## Authority

- Parent product Issue: #1
- Operations Issue: #2
- Workspace-baseline Issue: #4
- Repository: `skerishKang/401-love-match-making`
- Target branch: `feat/base44-resonance-buildoff`

## Purpose

Allow the Local Validator to handle routine Base44 workspace, app, CLI, and browser operations while keeping passwords, two-factor authentication, billing, OAuth consent, and final contest submission under owner control.

The Local Validator should perform the work, not merely tell the owner where to click. Owner assistance is the fallback when an interactive security boundary blocks automation.

## Observed workspace baseline

From the owner-provided Base44 Settings → Overview screen:

- current plan: Free;
- current role: Owner;
- workspace members: 1;
- current workspace name: personal default name;
- workspace description: blank;
- data residency shown: US;
- data-residency edit unavailable on the current screen.

Treat this screenshot as an initial observation, not proof of current credit balance or app configuration.

## Credit-bearing workspace rule

Do not create a second workspace during the contest bootstrap.

Before changing metadata or creating the app:

1. Open Settings → Credit usage.
2. Verify that the reported 2,000 promotional credits are visible in the active workspace.
3. Record message-credit and integration-credit balances separately.
4. Capture a redacted screenshot or text record.
5. If the credits are not in the active workspace, stop and report. Do not move forward by creating another workspace.

Credits, plans, and apps are workspace-scoped. The project must remain in the workspace that owns the promotional balance.

## Approved workspace metadata

After the credit check confirms the correct workspace, the Local Validator may set:

- Workspace name: `AI Revenue Lab · Base44 Build-Off`
- Workspace description: `AI Revenue Lab의 Base44 Dev Build-Off 전용 워크스페이스입니다. 공명(Resonance) 앱의 개발·검증·배포와 대회 제출 증거 관리에 사용합니다.`

After saving, reload the page and verify the values persist.

## Settings ownership matrix

| Setting | Local Validator | Owner checkpoint | Bootstrap action |
|---|---|---|---|
| Workspace name and description | May edit | Not required after credit check | Set approved values |
| Plan and billing | Read only | Required for any change | No change |
| Credit usage | May inspect and record | Not required | Record baseline and deltas |
| Members | Read only | Required to invite/remove | Keep one member |
| Workspace authentication / SSO | Read only | Required | No change |
| Governance | Read only | Required | No change |
| Connectors | May inspect | Required before adding OAuth connector | None initially |
| Custom integrations | Read only | Required before secrets/keys | None initially |
| Workspace Skills | May inspect | Required if plan/credits are affected | Do not add during bootstrap |
| Account API key | Never reveal or copy | Owner only | No action |
| Two-factor authentication | Never automate | Owner only | No action |
| Data residency | Read only | Owner and plan decision | Preserve US baseline |
| Browser notifications | May enable in temporary automation profile | Owner may approve browser prompt | Optional |

## App settings after scaffold

The Base44 app must be configured primarily from repository-controlled files and CLI commands.

During later implementation slices, the Local Validator may:

- pull and inspect auth configuration;
- enable email/password login locally;
- push auth configuration after CTO approval;
- set app visibility according to the approved release slice;
- inspect the app dashboard, deployment status, and logs;
- use CLI commands for entities, functions, auth, site, scripts, and deployment.

Do not enable social login, OAuth connectors, public production access, or paid features without a separate CTO instruction.

## Browser-control strategy

### Mode A — CLI device-code login

Preferred for Base44 CLI authentication.

1. Run `base44 login`.
2. Record the displayed device-code URL and code without committing either.
3. Open the authorization page in the dedicated browser profile.
4. Owner completes account sign-in or 2FA if required.
5. Local Validator resumes and runs `base44 whoami`.
6. Never read or commit `~/.base44/auth/auth.json`.

### Mode B — Local browser automation through Playwright/CDP

Use this mode for routine settings pages, app dashboard actions, screenshots, and deployed-app validation.

Use a separate temporary Chrome profile. Do not connect automation to the owner's normal browser profile.

Example Windows launch command:

```bat
start "" "C:\Program Files\Google\Chrome\Application\chrome.exe" ^
  --remote-debugging-port=9222 ^
  --user-data-dir="%TEMP%\base44-resonance-browser" ^
  --no-first-run
```

If Chrome is installed elsewhere, resolve the actual executable path first. Do not guess.

Automation may then attach to:

```text
http://127.0.0.1:9222
```

The automation worker must:

- verify it attached to the temporary profile;
- avoid reading unrelated tabs, cookies, history, or saved passwords;
- keep screenshots scoped to the Base44 app and redact account identifiers when evidence is shared;
- collect console errors, page errors, failed same-origin requests, and viewport overflow;
- close the temporary profile after the validation session.

### Mode C — Owner-assisted checkpoint

Use only when Modes A or B reach an interactive security boundary.

The Local Validator reports:

1. exact current URL or screen name;
2. exact action required from the owner;
3. expected visible success state;
4. whether the action may affect credits, billing, permissions, authentication, or deployment.

The owner performs that single action and reports the visible result. The Local Validator then resumes.

## Actions that must remain owner-controlled

- entering account password;
- entering a one-time 2FA code;
- accepting an OAuth permission grant;
- changing plan or billing details;
- regenerating or copying workspace/account API keys;
- changing data residency;
- inviting or removing members;
- authorizing a paid connector or paid feature;
- final contest enrollment and submission confirmation.

The Local Validator may navigate to these screens and explain the exact pending action, but must not claim completion without owner confirmation.

## MCP clarification

Base44 account MCP connections let Base44's own AI chat use external MCP tools. They are not the mechanism by which the Local Validator controls Chrome.

For this project:

- browser control uses Playwright/CDP or another explicit local browser automation interface;
- Base44 MCP connections remain empty during bootstrap;
- no custom MCP server, API header, or OAuth MCP connection may be added without a later CTO decision.

## Credit accounting

Record a credit ledger at these checkpoints:

1. before workspace metadata changes;
2. after Base44 app creation;
3. after first backend deployment;
4. after first real AI fingerprint call;
5. after final deployed smoke test;
6. immediately before contest submission.

For each checkpoint, record:

- timestamp;
- remaining message credits;
- remaining integration credits;
- action just completed;
- approximate credit delta;
- whether the delta was expected.

Do not run repeated builder prompts or real AI calls merely to test visual states. Prefer deterministic fixtures and mocked outputs until the final smoke slice.

## Bootstrap settings checklist

- [ ] Active workspace contains the reported promotional credits.
- [ ] No second workspace was created.
- [ ] Workspace name set to `AI Revenue Lab · Base44 Build-Off`.
- [ ] Workspace description saved and persists after reload.
- [ ] Plan remains Free.
- [ ] Data residency remains unchanged.
- [ ] Members remain 1.
- [ ] No connector, custom integration, MCP, API key, or paid skill was added.
- [ ] Dedicated browser automation profile established, or owner-assisted mode documented.
- [ ] CLI identity verified with `base44 whoami`.
- [ ] Credit baseline recorded.

## Evidence required

- redacted screenshot of Overview after metadata save;
- redacted screenshot or text record of Credit usage baseline;
- browser-control mode used;
- exact Chrome launch/connection method if Mode B was used;
- Base44 CLI login and `whoami` result with email redacted;
- list of settings changed;
- explicit list of settings inspected but not changed;
- confirmation that no password, 2FA code, API key, auth token, or billing data was stored in the repository.

## Stop conditions

Stop and report immediately if:

- the 2,000 promotional credits are not visible in the active workspace;
- a second workspace or duplicate app appears likely to be created;
- a setting requires plan upgrade or payment;
- the browser automation session opens the owner's normal profile rather than the temporary profile;
- Base44 requests API-key exposure or an unexpected OAuth scope;
- any operation would change billing, membership, data residency, or account security.
