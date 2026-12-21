# Build PBI — reference

## Paths

Unity workspace root (adjust if the clone root differs):

- Policy: `Pxp.Unity.Agents.Policy/`
- Routing: `Pxp.Unity.Agents.Policy/orchestration/routing.json` (readable view `routing.md`)
- Inventory: `Pxp.Unity.Agents.Policy/inventory/repositories.json`
- Scripts: `Pxp.Unity.Agents.Tooling/ado/` (confirm names in `ado/README.md`)
- Freshness: `Pxp.Unity.Agents.Tooling/workspace-setup/Test-PolicySnapshotFreshness.ps1`

- Edie skills (`<EDIE_SKILLS>`): the `skills/` folder of the installed Edie plugin; the DB checklist is `<EDIE_SKILLS>/review-db-pr/reference.md`; the Sonar rules are `<EDIE_SKILLS>/build-pbi/sonar-rules.md` ([sonar-rules.md](sonar-rules.md))

- Run folder: `.edie/build-pbi/<PBIId>/` at the workspace root (see [Run folder](#run-folder))

`AssignedTo`: Azure DevOps identity of the engineer running the session.

## Run folder

```
<workspace root>/.edie/build-pbi/<PBIId>/
  ledger.md            run state, rewritten at each checkpoint
  conditions.md        carried conditions and decisions
  inputs/              saved once: acceptance-criteria.txt, scope.txt, tid.txt, task-<TaskId>.txt,
                       followup-<n>-findings.md
  reports/             <TaskId>-<role>-r<round>.md, fu<n>-<role>-r<round>.md, qa-r<round>.md,
                       bump-<host>-<role>-r<round>.md
  pr/                  <TaskId>.md, followup-<n>.md, followup-<n>-plan.md, final.md,
                       bump-<host>.md
```

- It is a working copy, not authority. Azure DevOps and `origin` decide; the folder is corrected to match them.
- No PAN, secrets or tokens (`[GLB-040]`/`[GLB-041]`). Reports quote file and line, not secret values.
- It is never committed and never placed inside a repository clone.
- Routing is not stored as a decision. It is resolved again in every session; the ledger only notes what was resolved, for the report.

Ledger shape (rewrite the whole file at each checkpoint):

```markdown
# build-pbi <PBIId>: ledger

Updated: <UTC time>   Policy: InSync @ <sha>
Repo: <repo>   Default branch: <defaultBranch>   PBI branch: <PBI_BRANCH> @ <sha>
Routing (resolved this session, for the report only): primary <role>, lead <role>, classes <list>
Order: <TaskId>, <TaskId>, …   Excluded: <TaskIds and why>

| Task | State | Branch | PR | Head | Code | Other reviews | Round | Squash | Stage |
|---|---|---|---|---|---|---|---|---|---|
| <TaskId> | Done | (deleted) | !<id> | <sha> | PASS | security PASS | 2 | <sha> | merged |
| <TaskId> | In Progress | …-<TaskId> | !<id> | <sha> | PASS | security REWORK | 1 | - | rework |

QA: <not run | VERIFIED n/m @ sha | NOT VERIFIED @ sha, round n>   Linked: <no | yes: what>   Added by hand: <none | packages>
Final PR: <none | !id, status>
Follow-up PRs into the PBI branch: <none | n: source, !id, squash sha>

| Package | From repo | Host | Range | Locked (at load) | Published with merge | Bump PR | Host locks |
|---|---|---|---|---|---|---|---|
| <package> | <repo> | <host repo> | <range> | <version> @ <host sha> | <version, not yet, or unknown> | <none, or !id status> | <version> @ <host sha> |

(or `Packages: none (no slice ships as a package, or no host installs it)`)
Waiting on the user: <question, or none>
```

`Locked (at load)` is read once at load and never rewritten. `Host locks` is read again at `--bump` and `--close`.

`Stage` is one of: `not started`, `implementing`, `pr open`, `in review`, `rework`, `awaiting merge direction`, `merged`.

## Work item text

Quoted UI texts must reach `inputs/` exactly as the PBI has them. A Windows console with a non-UTF-8 code page damages dashes, middle dots and accented letters on the way through.

- Before calling the `ado/*` scripts: `[Console]::OutputEncoding = [Text.UTF8Encoding]::new(); $OutputEncoding = [Console]::OutputEncoding`.
- Write `inputs/` with `Set-Content -Encoding utf8` (or `Out-File -Encoding utf8`).
- Before saving, search the text for U+FFFD (`�`), for mojibake such as `â€`, `Â·` or `Ã`, and for a `?` where the PBI shows a non-ASCII character. On a hit, read again with the encoding fixed. Never save damaged text, and never "repair" it by guessing the character.

## Resume reconcile

| Azure DevOps and origin show | Stage | Next action |
|---|---|---|
| Task `Done`, PR completed, `AB#<TaskId>` commit on `origin/<PBI branch>` | merged | skip |
| PR completed, commit on the PBI branch, Task not `Done` | merged | set the Task `Done` |
| PR active, a verdict from every routed reviewer at the PR's head SHA, all PASS | awaiting merge direction | ask again |
| PR active, any verdict REWORK or FAIL at the head SHA | rework | dispatch the primary with the report paths |
| PR active, a verdict missing or recorded at an older SHA | in review | run the missing reviews |
| Task `In Progress`, task branch on origin, no PR | implementing | inspect the branch; finish, or open the PR |
| Task `In Progress`, no branch | not started | create the branch |
| Task `To Do` | not started | start the Task |
| PR abandoned | (stop) | ask the user |

A verdict counts only if the ledger records the head SHA it was given at and that SHA is still the PR's head.

## Handback

Every subagent ends with exactly the block for its role, at most 200 words, and nothing after it. The full report is in the file named in `REPORT`.

Implementer:

```text
RESULT: DONE | BLOCKED | STOP-CLASS-<n>
HEAD: <commit sha>
TESTS: <project>: <passed>/<failed>; …
REPORT: <path>
PR-DESCRIPTION: <path>
CONDITIONS: <id> met | <id> not applicable: <reason> | none
DEVIATIONS: <one line each, or none>
QUESTIONS: <only what a human must decide, one line each, or none>
```

Reviewer (code, security, any change-class reviewer):

```text
VERDICT: PASS | REWORK | FAIL | STOP-CLASS-1
HEAD: <sha reviewed>
REPORT: <path>
THREAD: <review_record thread id>
MUST-FIX: <n>. <file:line> <one line>   (or none)
NEW-CONDITIONS: <applies to: TaskId | all | final PR | approver> <one line>   (or none)
CONDITIONS-CHECKED: <id> met | <id> not met   (or none)
BEHAVIOUR: unchanged | changed: <one line>
QUESTIONS: <or none>
```

`BEHAVIOUR: unchanged` only when no request, response, stored value, log level or error outcome differs after the change.

QA:

```text
VERDICT: VERIFIED | NOT VERIFIED
HEAD: <sha>
REPORT: <path>
CRITERIA: <n> PASS, <n> FAIL, <n> UNVERIFIABLE
FAILED: <criterion number> <one line>   (or none)
NOT-EXERCISED: <one line each, or none>
LINKED: no | yes: <package> <how: npm link | file: | copied dist> into <host>. Does not prove deployment.
ADDED-BY-HAND: <package@version, one each, or none>
```

## Conditions file

```markdown
# build-pbi <PBIId>: conditions and decisions

## Conditions
| Id | From | Applies to | Condition | Status |
|---|---|---|---|---|
| C-001 | PR !<id> security r1 | <TaskId> | <one line> | met @ <sha> (code r1) |
| C-002 | PR !<id> architecture r2 | approver | <one line> | open |

## Decisions
| Id | Question | Answer | By | Date |
|---|---|---|---|---|
| D-001 | <one line> | <one line> | directing engineer | <date> |
```

- `Applies to` is a Task id, `all`, `final PR` or `approver`.
- `Status` is `open`, `met @ <sha> (<who confirmed>)`, `not applicable (<who agreed>)` or `dropped by D-<n>`.
- One line per row. Detail stays in the report the row came from.
- A decision that changes an earlier one adds a new row and marks the old one `superseded by D-<n>`.
- Only the orchestrator writes this file.

## Freshness gate

```powershell
$fresh = & ./Pxp.Unity.Agents.Tooling/workspace-setup/Test-PolicySnapshotFreshness.ps1 `
    -WorkspaceRoot <workspace root> -PolicyBranch main -Json | ConvertFrom-Json
$LASTEXITCODE   # 0 = InSync, 2 = Unreachable, other = stale
```

| Verdict | Action |
|---|---|
| `InSync` | Proceed. |
| `BehindRegenerate`, `BehindPull`, `Diverged`, `Inconsistent`, `NotGenerated`, `PolicyRepoMissing` | Stop. Show the JSON `Remediation` command (for `BehindRegenerate`: `pwsh -File <tooling>/workspace-setup/New-CursorWorkspace.ps1 -SkipClone <root>`) and ask the user to approve it. |
| `Unreachable` | Stop unless the user directs this one action. Then add to the PR description: `Policy freshness: Unreachable at <UTC time>; proceeded on human direction ([GLB-071], ADR-0033 D5).` |

Run it at every unit-of-work boundary: before the first ADO write, each Task start, each PR open, each merge, each state change.

Refreshing:

- The script's `Remediation` command omits `-EmitClaudeBindings`. When `<workspace root>/.claude/agents/` holds generated role files, add `-EmitClaudeBindings`, or the Claude subagents stay on the old policy while the gate reads `InSync`.
- Policy can move several times in one day. Once the user approves a refresh, that approval covers later refreshes of the same kind (the same command) in this session: run them and report each one in a line (`Policy refreshed: <old sha> → <new sha>, <UTC time>`). The approval ends with the session and is never recorded in the ledger as standing.
- After a refresh, resolve routing again before the next unit of work.

## Routing

Read `routing.json` once per repo slice and walk `resolution.steps`:

| Step | Do |
|---|---|
| RT-101 | `repositoryType` for the repo from `inventory/repositories.json`. |
| RT-102 | Matching `repoTypes[].outcome`: `primary`, `supporting`, `leadReviewer`. Unknown/unlisted type → `resolution.unknownType` / `unlistedType`. |
| RT-103 | Announce: "Adopting `<primary>` for `<repo>` (`<repositoryType>`, routing.json `<RT-2xx>`, [GLB-070])." |
| RT-104 | Evaluate each `changeClasses[]` trigger against the Task's change; union reviewers, human approver, gate. |
| RT-105 | Evaluate `overrides[]`; union reviewers; force `requiresChangeClasses`; settle conflicts by `resolution.conflict`. Apply `carveOuts[]`. |
| RT-106 | Triage-only outcome → stop, hand to lead reviewer. Else branch + PR + evidence to lead reviewer. |
| RT-107 | Merge only by human-directed completion once all gates pass. |

`separationOfDuty` (SOD-001 human author ≠ approver; SOD-002 authoring session ≠ reviewing session) applies to every verdict.

Subagent type: `<role>` when `.claude/agents/<role>.md` exists; else `general-purpose` with "Operate as `<role>`. Read `Pxp.Unity.Agents.Policy/agents/<role>.md` first."

## Implementer prompt

```text
Operate as <PRIMARY>. Read Pxp.Unity.Agents.Policy/agents/<primary>.md and
Pxp.Unity.Agents.Policy/orchestration/workflows/<implement-workflow>.md.
Follow the workflow except: the branch already exists and the PR target is
<PBI_BRANCH>, not the default branch. Do not open the PR; the orchestrator does.

Repository: <ABS_REPO>   Branch: <TASK_BRANCH> (checked out, from origin/<PBI_BRANCH>)
Task AB#<TaskId>: <title>   Parent PBI AB#<PBIId>
Run folder: <RUN_FOLDER>
Read from it: inputs/task-<TaskId>.txt, inputs/acceptance-criteria.txt (test oracle),
inputs/scope.txt, inputs/tid.txt, conditions.md.
Conditions: every open row that applies to Task <TaskId> or to "all" is in scope.
Every row under Decisions is settled; do not reopen it.

Implement only this Task's scope. Tests ship in the same change.
If the change adds or edits .cs files: read <EDIE_SKILLS>/build-pbi/sonar-rules.md,
write against its rules, and run its check before handing back. A rule hit on a new
line is not done.
Change only this repository. Never log PAN or secrets.
If the change hits ADR-0004 class 1 or 4, stop and say so.
Commit: "AB#<TaskId> <imperative intent>" with body "Parent PBI AB#<PBIId>."

Write the task PR description to pr/<TaskId>.md, under 4,000 characters, in this shape:
<Task PR description template>
Write your full report to reports/<TaskId>-impl-r<round>.md: files changed, tests added
and their result, the Sonar check result (projects checked, hits fixed), anything unknown. Never put PAN, secrets or tokens in it.
End with the implementer handback block and nothing else. Do not repeat the report.
<Handback: implementer block>
```

Rework round, add:

```text
Round <n>. Fix the must-fix items in: <report paths>. New commit
"AB#<TaskId> Address review: <intent>". Update pr/<TaskId>.md if the evidence changed.
```

## Code-review prompt

```text
You did not write this code. Operate as <LEAD_REVIEWER>.
Read Pxp.Unity.Agents.Policy/agents/<lead-reviewer>.md and
Pxp.Unity.Agents.Policy/orchestration/workflows/review-pull-request.md.

Repository: <ABS_REPO>
PR: !<id>  Source: <TASK_BRANCH>  Target: <PBI_BRANCH>
Diff: git diff origin/<PBI_BRANCH>...<TASK_BRANCH>

Task AB#<TaskId>: <title>   Parent PBI AB#<PBIId>
Run folder: <RUN_FOLDER>
Read from it: inputs/task-<TaskId>.txt, inputs/acceptance-criteria.txt, conditions.md.

Hunt: correctness, Task scope gaps, missing or hollow tests, contract breaks,
secrets/PAN, change-class triggers. Ignore formatter noise.
If the diff adds or edits .cs files: check every rule in
<EDIE_SKILLS>/build-pbi/sonar-rules.md on the added lines of the whole diff. Each hit
is a must-fix with file:line and the rule id.
Read every added loop for S3267, and the added lines for S3776, S3218, S3398, S3358,
S3871, S2219, S2583, S6605 and S6603 (Sonar-only; no local build shows them).
For S2583, look for a local assigned only inside a lambda and then tested or compared.
If the diff hides or shows UI by environment: name the gate it uses and its result on
Dev, QA, Stage and Production, and compare with the Task. A gate that means only "not
production" (it shows on Stage) where the Task says Stage hides it is a must-fix.
Compare every UI text the diff adds (template, translation file, constant) with the text
quoted in the inputs files, character for character (dashes, middle dots, quotes, case).
A difference is a must-fix.
You may add tests; do not change product behaviour. Say if you added tests.
Check the open conditions that apply to Task <TaskId> or to "all". Put anything a
later Task, the final PR or the approver must honour in NEW-CONDITIONS, one line each.

Verdict is PASS or REWORK; every must-fix item has file:line evidence.
<Reviewer closing lines>
```

Reviewer closing lines (code, security and change-class reviewers):

```text
Write your full report to <RUN_FOLDER>/reports/<TaskId>-<role>-r<round>.md.
Never put PAN, secrets or tokens in it.
Record your verdict yourself, in a comment that starts "review_record:" and stays
under 1,500 characters (verdict, head SHA, must-fix lines, new conditions):
  New-PullRequestThread.ps1 -Repo <repo> -PullRequestId <id> -Comment (Get-Content -Raw <file>)
End with the reviewer handback block and nothing else. Do not repeat the report.
<Handback: reviewer block>
```

Round 2 or later, add:

```text
Round <n>. The earlier report is <path>. Check its must-fix items and anything the
new commits touch.
```

## Security-review prompt

```text
You did not write this code. Operate as security-review-agent.
Read Pxp.Unity.Agents.Policy/agents/security-review-agent.md.

Repository: <ABS_REPO>
Diff: git diff origin/<PBI_BRANCH>...<TASK_BRANCH>
Routed because: <change class / override / always-on repo / diff touches X>

Class 1 (crypto, secrets, HSM, inter-service auth internals) = STOP.
PAN or secrets in the diff = FAIL. BIN prefixes only is fine.

Read <RUN_FOLDER>/conditions.md and check the open rows that apply to Task <TaskId> or to "all".

Verdict is PASS, FAIL or STOP-CLASS-1, with mitigations and evidence in the report.
<Reviewer closing lines>
```

## DB-review prompt

```text
You did not write this code. Operate as <LEAD_REVIEWER>, reviewing the database part only.
Read <EDIE_SKILLS>/review-db-pr/reference.md (rules A–F, severity, evidence gating in
<EDIE_SKILLS>/review-db-pr/SKILL.md "Hard rules") and
Pxp.Unity.Agents.Policy/guidelines/data-persistence-and-migrations.md.

Repository: <ABS_REPO>
Diff: git diff origin/<PBI_BRANCH>...<TASK_BRANCH>
DB files: <list>
Read in full: each new or changed table script, the parent tables its FKs reference,
the EF configuration and Dapper SQL for those tables, the repo's script tests.
Read <RUN_FOLDER>/conditions.md and check the open rows that apply to Task <TaskId> or to "all".

Apply every DBR rule to every table and column in the diff. Do not ask the user,
deploy anything, or post per-finding threads. Do not change code.
Verdict is PASS (no must-fix), REWORK, or STOP-CLASS-3 (Pxp.Unity.Db or cross-domain
change without a named per-domain owner). Every must-fix has file:line and a rule id.
<Reviewer closing lines>
```

## QA prompt

```text
You did not write this code. Operate as <LEAD_REVIEWER> in QA mode: an
independent verifier. Do not review source for style; exercise the running app.

PBI AB#<PBIId> acceptance criteria: <RUN_FOLDER>/inputs/acceptance-criteria.txt
(quote each line in your report).
Repository: <ABS_REPO> on origin/<PBI_BRANCH>.
How to run: repo README / AGENTS.md / docs. Do not invent hosts or ports.
Tools: HTTP client, browser tools, or the repo's test host, as evidenced.

For EACH criterion: PASS | FAIL | UNVERIFIABLE — criterion — what you did.
Never mark UNVERIFIABLE as PASS. Never install new tooling; missing tool =
UNVERIFIABLE. Never log PAN.

Operator UI (Portal / ngx-translate): FAIL any label criterion if the host app
(Portal localhost:1010) shows dotted keys instead of text.

If you run a host app with a branch-built package linked or copied into its
node_modules (npm link, file: path, copied dist), say so in LINKED and in the report:
this proves the code, not the deployed host, whose lock file may pin an older version.
List every package you had to add by hand to make the host start or build in
ADDED-BY-HAND, with the version you used. Each is a finding for the version bump.

VERIFIED only if every line is PASS.
Write your full report to <RUN_FOLDER>/reports/qa-r<round>.md, with one table row per
criterion and a list of what you did not exercise. Post nothing to Azure DevOps.
End with the QA handback block and nothing else. Do not repeat the report.
<Handback: QA block>
```

If the app cannot start, that is `NOT VERIFIED` and counts as a QA loop.

## PR threads (read)

No `Pxp.Unity.Agents.Tooling/ado/*` script lists PR threads yet. Read them through the Tooling shared module, which the `ado/*` scripts import too. The call is a GET (the default `-HttpMethod`); it writes nothing.

```powershell
$shared = './Pxp.Unity.Agents.Tooling/shared'
Import-Module (Join-Path $shared 'Logging.psm1')    -Force
Import-Module (Join-Path $shared 'Validation.psm1') -Force
Import-Module (Join-Path $shared 'Ado.psm1')        -Force
$threads = (Invoke-AdoDevOpsInvoke -Area git -Resource pullRequestThreads -RouteParameters @('project=Unity', 'repositoryId=<repo>', 'pullRequestId=<id>')).value
```

Filter by what you need:

- `--followup sonar`: `$threads | Where-Object { $_.comments[0].author.uniqueName -like 'svc_unity_sonar*' }`.
- Review records (resume rebuild of `conditions.md`): `$threads | Where-Object { $_.comments[0].content -like 'review_record:*' }`, on each task PR and the final PR.

Save the filtered threads unedited (`ConvertTo-Json -Depth 10`) to the run folder. Do not paste them into chat. Use only this GET; never post, reply or change a thread status this way.

If the import or the call fails (for example `az` is not signed in), fall back: ask the user to paste the findings or to approve another read.

A dedicated `Get-PullRequestThreads.ps1` belongs in `Pxp.Unity.Agents.Tooling/ado/`. That is a Tooling follow-up; until it exists, use the call above.

## Follow-up plan

`pr/followup-<n>-plan.md`, one row per finding:

```markdown
# Follow-up <n> on PR !<final id>: findings from <source>

| # | Thread | Finding (one line) | Class | Action or question |
|---|---|---|---|---|
| 1 | <thread id> | <finding> | fix | <what changes> |
| 2 | <thread id> | <finding> | decide | <the question for the user> |
| 3 | <thread id> | <finding> | separate item | <who raises it, where> |
| 4 | <thread id> | <finding> | not a change | Accepted as built |
```

Classes: `fix`, `settled`, `decide`, `separate item`, `not a change`.

For `--followup sonar`, a finding that matches a rule in [sonar-rules.md](sonar-rules.md) is `fix`, and the fix follows that rule's "Do instead".

Follow-up implementer, add to the implementer prompt (in place of the Task lines):

```text
This is follow-up <n> on the PBI's final PR, not a Task.
Findings: <RUN_FOLDER>/inputs/followup-<n>-findings.md
Plan: <RUN_FOLDER>/pr/followup-<n>-plan.md. Implement rows <numbers>. Leave every other row alone.
A test whose expectation changes must trace to a plan row; name the row in your report.
Commit: "AB#<PBIId> Address <source>: <intent>". PR description: pr/followup-<n>.md.
Report: reports/fu<n>-impl-r<round>.md.
```

Follow-up reviewers, add:

```text
This is follow-up <n>. Plan: <RUN_FOLDER>/pr/followup-<n>-plan.md.
Check each `fix` row is done and nothing outside the plan changed.
A changed test expectation with no plan row behind it is a must-fix.
Report: reports/fu<n>-<role>-r<round>.md.
```

## Bump

Why: merging a library's final PR publishes a new package version, but `npm install` in the host follows `package-lock.json`, not the `package.json` range. A range such as `>=<old>` looks satisfied and still installs the locked old version. Rebuilding the host does not help; only a lock file change does.

### Package and host

At load, for each repo slice:

1. Does it ship as a package? Look for a `package.json` with a `name` and a publish setup in the repo (for example `ng-packagr` / `ng-package.json`, a `projects/<lib>/package.json`, a `publishConfig`, or a pipeline YAML step that runs `npm publish`). For an embedded `<Repo>.Web/**` library, the package is the one under that folder. Record the package `name`.
2. Which hosts install it? Search the `package.json` of each repo cloned in the workspace, on `origin/<defaultBranch>` (`git show origin/<defaultBranch>:<path>/package.json`), for that name under `dependencies` or `devDependencies`. A host is a repo whose inventory `repositoryType` is a deployable app. If the PBI names a host (for example "shown in the Portal") and none is found, stop and ask.
3. For each host, read the range from `package.json` and the locked version from `package-lock.json` on `origin/<defaultBranch>`: `packages["node_modules/<name>"].version` (lockfile v2/v3) or `dependencies["<name>"].version` (v1). Record both with the host's head SHA.

No package, or no host: `Packages: none` in the ledger. The final report does not mention `--bump`.

### Published version

Tooling has no script that reads pipeline runs or npm feed versions. Read the feed with npm itself, read-only, from the host's folder so its `.npmrc` registry and the user's existing npm sign-in apply:

```powershell
npm view <name> versions --json          # what is published
npm view <name>@<version> gitHead time --json
```

The version "contains the merge" when one of these shows it, in this order:

1. `gitHead` of that version is the library's final-PR merge commit, or descends from it (`git merge-base --is-ancestor <merge sha> <gitHead>` in the library repo).
2. A git tag for that version in the library repo points at a commit that contains the merge (`git tag --contains <merge sha>`).
3. The library's published `package.json` on `origin/<defaultBranch>` at or after the merge carries that version, and `npm view` lists it.

If `npm view` fails (no sign-in, registry unreachable) or none of the three gives evidence, stop and ask the user for the version the library pipeline published from the merge, and where they read it. Do not call the Azure DevOps REST API by hand, do not invent a Tooling script, and do not take the newest version on trust. Not published yet: say so with the newest published version and stop; the user runs `--bump` again later.

### Bump rules

The host's primary (routing resolved on the host repo) makes the change in the bump worktree:

- **Range operator.** Keep the operator, change only the number: `">=<old>"` becomes `">=<new>"`, `"^<old>"` becomes `"^<new>"`. Never change the operator; an extra push to fix it resets reviewers' votes.
- **Scope.** Change only this package and what it needs. Run `npm install <name>@<new> --legacy-peer-deps` (or edit `package.json` and run `npm install --legacy-peer-deps`). Never `npm update`, never `npm audit fix`. Then `git diff package-lock.json`: every changed entry must be this package or one of its dependencies.
- **New third-party packages** (peer or direct dependencies the new version needs and the host lacks, and each `ADDED-BY-HAND` package from QA): use the version the library's own `package-lock.json` resolves at the merge, not the newest. The library was tested with that one; the newest may bring a release days old and dozens of extra packages.
- **npm version.** Read the npm (or Node) version from the host's `Dockerfile` (`FROM node:<v>`, `npm install -g npm@<v>`). After the change, run `npx -y npm@<that version> install --package-lock-only --legacy-peer-deps` and confirm `package-lock.json` does not change. If it does, use that npm for the change instead; a lock file the build image rewrites is not what was reviewed.
- Commit `AB#<PBIId> Bump <name> to <new>` with body `Parent PBI AB#<PBIId>.` and the old version.

### Change list

The bump ships every library change between the two locked versions, not only this PBI's.

1. Map `<old>` and `<new>` to library commits as in [Published version](#published-version). If `<old>` cannot be mapped, use the first library commit after `<old>`'s publish `time` and say so.
2. `git log --first-parent --format='%h %s' <old commit>..<new commit>` on the library's default branch: one row per merged PR, with its `AB#` work item.
3. For each row that changes UI, find how it is hidden by environment in source (the library's own environment or feature-flag gate) and record the result on Stage and Production: `hidden`, `shown`, or `unknown`. A gate that only means "not production" is `shown` on Stage.
4. Put the table in the PR, and list the `shown` rows other than this PBI's under "For the approver to confirm".

### Verify

In the bump worktree, before the PR:

- Every ngx-translate key the library's templates and code use exists in the host's `src/assets/i18n/en.json` (and in sibling locales that already have the parent block). A missing key is a fix in this PR, or a stop if its text is not in any PBI.
- Clean install (`npm ci`, after removing `node_modules`), production build (the host's documented production build command), unit tests (the host's documented test command, headless). All pass.
- The new component selectors from this PBI appear in the built bundle (`Get-ChildItem <dist> -Recurse -Filter *.js | Select-String -SimpleMatch '<selector>' -List`).
- Nothing linked or copied: `node_modules/<name>/package.json` shows `<new>` from the registry.

Record each result in `reports/bump-<host>-impl-r<round>.md`.

### Bump prompt

```text
Operate as <PRIMARY> for <host repo>. Read Pxp.Unity.Agents.Policy/agents/<primary>.md.
Worktree: <ABS_WORKTREE>   Branch: <PBI branch>-bump (from origin/<defaultBranch>)
Bump <name> from <old> (range "<range>") to <new>. Parent PBI AB#<PBIId>.
Run folder: <RUN_FOLDER>. Read <EDIE_SKILLS>/build-pbi/reference.md sections
"Bump rules", "Change list" and "Verify", and follow them exactly.
Library repo for the change list and its lock file: <ABS_LIBRARY_REPO> at <merge sha>.
Packages QA added by hand: <list or none>.
Change only package.json, package-lock.json and, if keys are missing, the host's
locale files. Never log secrets or npm tokens.
Write the PR description to pr/bump-<host>.md and the report to
reports/bump-<host>-impl-r<round>.md. End with the implementer handback block.
```

Review it as a task PR (code review prompt, diff `origin/<defaultBranch>...<PBI branch>-bump`), plus: "Check the range operator is unchanged, every lock file change belongs to `<name>` or its needs, new third-party versions match the library's lock file, and the change list's Stage and Production column is right."

### Bump PR description

```markdown
AB#<PBIId> — Bump <name> from <old> to <new> in <host>. Parent PBI AB#<PBIId>.

## Why
<host> locks <name> <old>. The library change from PR !<library final PR> is published in <new>;
without this PR it never reaches <host>.

## Changes
- package.json: "<range old>" → "<range new>" (operator unchanged)
- package-lock.json: <name> and its needs only; new packages: <name@version from the library lock, or none>
- Locale files: <keys added, or none>
- Lock file unchanged under npm <Dockerfile version>: yes

## Library changes this bump ships (<old> → <new>)
| Library PR | Work item | Change | Stage | Production |
|---|---|---|---|---|
| PR !<id> | AB#<id> | <one line> | hidden / shown / unknown | hidden / shown / unknown |

## Verification
Clean install, production build, unit tests: <results>. Selectors in bundle: <list>.
Translation keys present in en.json: <n of n>.

## For the approver to confirm
<every `shown` row other than this PBI's; or none>

## After merge
Dev deploy → a person runs the QA: Task AB#<id> → `build-pbi <PBIId> --close`.

## Gates
Reviewers: <list>. Policy freshness: <InSync @ sha | disclosure line>.
```

### Close checks

`--close` reads all of these before it stops, and reports every failure at once:

| Check | Read with | Clears it |
|---|---|---|
| Freshness | `Test-PolicySnapshotFreshness.ps1` | the approved refresh |
| Each final PR and bump PR `completed` into `defaultBranch` | `Get-PullRequest.ps1` | a human merge |
| Each child Task `Done` or descoped with a reason | `Get-WorkItemChildren.ps1`, `Get-WorkItem.ps1` | the Task owner; a `QA:` Task only by the person who runs it |
| QA recorded every AC line `PASS` | the PBI comment, `ledger.md` | QA again |
| Each host locks a version containing the merge | `git fetch`; `git show origin/<host defaultBranch>:package-lock.json`, compared with [Published version](#published-version) | `build-pbi <PBIId> --bump`, then its human merge |

A host whose default branch locks an older version is a blocker even when its bump PR is open: the PR is not merged yet.

## Merge direction question

Ask exactly one PR per question:

```text
Merge task PR !<id> "AB#<TaskId> <intent>"
  from <TASK_BRANCH> into <PBI_BRANCH> by squash?
  Code review: PASS (<reviewer>). Security: <PASS | not routed>.
  Target guard: OK (not the default or a release branch).
```

Proceed only on an explicit yes that refers to this PR.

## Target guard

```powershell
./Pxp.Unity.Agents.Tooling/ado/Get-PullRequest.ps1 -Id <id>
# Read "Target:" (refs/heads/<name>) and the GLB-023 gate verdict.
```

Refuse when the target is not exactly `refs/heads/<PBI_BRANCH>`, or equals the inventory `defaultBranch`, `main`, `master`, `development`, `prod`, or starts with `releases/`. Refuse when the verdict is BLOCKED.

## Task PR description

```markdown
AB#<TaskId> — <Task title>. Parent PBI AB#<PBIId>.

## Intent
<what this Task changes and why, 2–4 sentences>

## Evidence
<files, tests, commands run and results>

## Guidelines and ADRs
<rule ids / ADRs that apply>

## Reviewers
Lead: <leadReviewer>. Additional: <change-class reviewers or none>.

## Unresolved
<unknowns or none>

## Test plan
- [ ] Unit/integration tests added for <behaviour> pass
- [ ] Code review verdict PASS recorded
- [ ] <security review PASS recorded | security not routed>
```

## Final PR description

```markdown
AB#<PBIId> — <PBI title>. Tasks: AB#<TaskId>, AB#<TaskId>, …

## Intent
<plain prose summary of what the PBI builds>

## Tasks
| Task | Task PR | Squash commit | Review |
|---|---|---|---|
| AB#<TaskId> <title> | [PR !<id>](<url>) | <sha> | PASS / security PASS |
| Follow-up <n>: <source> | PR !<id> | <sha> | PASS |

## Changes from <source> (PR !<id>)
<only after a follow-up: one line per group of `fix` rows>

## QA against acceptance criteria
<VERIFIED at <sha>: n of m criteria PASS. Per-criterion results are in a thread on this PR.>
<after a follow-up with no QA re-run: "<sha> reviewed as no behaviour change">

## For the approver to confirm
<`approver` rows from conditions.md, numbered; or none>

## Gates
Change class: <n or none>. Human approver: <role>. Reviewers: <list>.
Policy freshness: <InSync @ sha | disclosure line>.

## Unresolved
<or none>

## Test plan
- [ ] All task PRs reviewed and squash-merged into <PBI_BRANCH>
- [ ] QA VERIFIED for every acceptance criterion
- [ ] <change-class human gate items>
```

In ADO markdown name PRs `PR !<id>`; in repository Markdown use the full link `[PR !<id>](<url>)` (`[ADO-013]`).

## PBI comment (HTML)

```html
<p><b>build-pbi</b>: <repo> — PBI branch <code><PBI_BRANCH></code>, final PR !<id> to <code><defaultBranch></code>.</p>
<table><tr><th>Task</th><th>Task PR</th><th>Squash</th><th>State</th></tr>
<tr><td>AB#<TaskId></td><td>PR !<id></td><td><sha></td><td>Done</td></tr></table>
<p>QA: <VERIFIED | NOT VERIFIED>, <n>/<m> criteria PASS.</p>
<p>PBI stays Committed until PR !<id> merges to <defaultBranch> ([ADO-010]). Close with <code>build-pbi <PBIId> --close</code>.</p>
<!-- only when a host installs the package: -->
<p>The UI is not in <host> until its version bump is deployed: <host> locks <package> <locked version>. Order: PR !<id> merges → <package> published → <code>build-pbi <PBIId> --bump</code> opens the bump PR → it merges → Dev deployed → the QA: Task → <code>--close</code>.</p>
```

After `--bump`, add a comment: `<p><b>build-pbi --bump</b>: <host> bump PR !<id> to <package> <version>, ready for review. The UI reaches Dev once it merges and Dev is deployed.</p>`.

Pass long comments through a file variable, never secrets on the command line.

## State snapshot

`PXP Scrum - Unity` (point-in-time, confirm with `Get-WorkItem.ps1`):

| Item | States used here |
|---|---|
| Task | `To Do` → `In Progress` → `Done` |
| PBI | `New`/`Approved` → `Committed` → `Done` (Done only via `--close`) |

## Stop conditions

| Condition | State left | Report |
|---|---|---|
| Freshness not InSync | unchanged | verdict + regenerate command |
| No Tasks / AC `TBC` | unchanged | suggest create-task |
| Class 1 or 4 | Task In Progress | class and evidence |
| 3 review or QA loops | Task In Progress, PBI Committed | must-fix list |
| User declines a merge | Task In Progress | PR link |
| `Complete-PullRequest` refuses | Task In Progress | gate blocker |
| Run folder missing on `--resume` | unchanged | ask whether to continue without carried conditions |
| Final PR completed or abandoned at `--followup` | unchanged | needs its own work item |
| A follow-up finding changes AC or Scope | unchanged | the finding and the criterion it touches |
| `--bump`: library final PR not completed | unchanged | the PR and its status |
| `--bump`: no published version contains the merge, or it cannot be read | unchanged | newest published version; run `--bump` again once published, or the user names the version |
| `--bump`: a lock file change outside the package and its needs, or a lock rewrite under the Dockerfile npm | bump branch, no PR | the entries; ask the user |
| `--close`: any check fails | unchanged | every failing check and what clears it, in one list |
