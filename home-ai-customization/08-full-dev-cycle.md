# Software Development Workflow: Hermes, Ollama, OpenCode, and GitHub

## Architecture

- **Hermes `product-owner` profile:** Primary entrypoint and planner, using OpenRouter model `nvidia/nemotron-3-ultra-550b-a55b:free` as configured in [07 — Hermes Agent Integration](07-hermes.md#configure-openrouter-with-a-local-ollama-fallback). You contact it through its dedicated Discord bot. It plans the full work, presents the plan for approval, and creates Kanban tasks assigned directly to the worker profiles.
- **Hermes Kanban:** Dispatches ready tasks directly to the assigned profiles; no orchestrator profile sits between the product owner and workers.
- **Ollama:** Runs the `implementer`, `researcher`, and `reviewer` profiles on the Home AI build.
- **OpenCode:** Coding tool used by agents on the dedicated Hermes VM.
- **GitHub:** Hosts repositories, pull requests, reviews, and merges.

The intended workflow is:

```text
You DM the product-owner bot with a goal
        ↓
Product-owner plans the full workflow and asks you to approve it
        ↓
Product-owner creates assigned research (when needed), implementation, and review tasks
        ↓
Kanban dispatches each ready task directly to researcher, implementer, or reviewer
        ↓
Researcher (if assigned) records findings
        ↓
Kanban unblocks implementation when its research dependency is complete
        ↓
Implementer uses Ollama/OpenCode and opens a PR
        ↓
Reviewer uses Ollama/OpenCode to independently review the PR
        ↓
If approved and no human gate applies, reviewer merges; Kanban advances to the next ready task
```

You can still use Claude interactively through the Claude application as an optional planning alternative. Do not assume Claude Free provides a continuously callable API; the Claude application and Anthropic API are separate products. When using the documented autonomous workflow, message the Hermes `product-owner` profile so its Discord session, Nemotron model, memory, and Kanban tools are used.

## 1. Prepare the Hermes host

The host created by this guide is the OpenCode LXC (CT 204), not a separate VM. SSH in with the `homelab-admin` account configured in [Mobile Agentic Access](05-mobile-agentic-access.md), then switch to `opencode` for agent work. The `opencode` account is not an administrator and should not receive `NOPASSWD:ALL`.

```bash
ssh homelab-admin@<opencode-lxc-ip>
sudo -iu opencode

hermes --version
opencode --version
git --version
gh --version
```

Verify GitHub SSH access and GitHub CLI authentication as the same user Hermes will use:

```bash
ssh -T git@github.com
gh auth status
```

SSH access allows Git operations over SSH. It does not necessarily authenticate GitHub CLI API operations, so confirm `gh auth status` succeeds before automating PR creation and merging.

## 2. Verify Ollama connectivity

Set the remote Ollama server address:

```bash
export OLLAMA_HOST=http://<ollama-vm-ip>:11434
```

Check that the server responds and that the model is installed:

```bash
curl "$OLLAMA_HOST/api/tags"
```

Test a generation request:

```bash
curl "$OLLAMA_HOST/api/generate" \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "qwen3-coder:30b-a3b",
    "prompt": "Reply with exactly: ollama-ok",
    "stream": false
  }'
```

If the request fails, check that Ollama is listening beyond `127.0.0.1`, that TCP port `11434` is allowed through the VM firewall, and that VM-to-VM network traffic is permitted.

Start with the coding model recommended in your homelab customization guide. If memory use or latency is too high, consider using a smaller model for review and routine tasks.

## 3. Configure Hermes profiles

Back up Hermes configuration before changing it:

```bash
tar czf ~/.hermes-backup-$(date +%Y%m%d-%H%M%S).tar.gz ~/.hermes
```

List the agents Hermes already knows about and inspect the product-owner profile:

```bash
hermes profile list
hermes profile show product-owner
```

Hermes calls these separate agents *profiles*. Each profile has its own configuration, memory, sessions, skills, personality, and messaging credentials. The profiles in this repository are templates; they are not automatically installed into `~/.hermes/profiles/`.

If any worker profile is missing from `hermes profile list`, run only the matching creation command below for that missing profile. Create it credential-free before configuring its Ollama model. Do not copy the product-owner's Discord token into a worker profile:

```bash
hermes profile create implementer --no-credentials --description "Implements one assigned story using Ollama and OpenCode."
hermes profile create researcher --no-credentials --description "Investigates assigned questions and reports evidence; does not implement code."
hermes profile create reviewer --no-credentials --description "Independently reviews an assigned implementation PR using Ollama."
```

For each live profile, merge the matching repository template into its profile `SOUL.md`: [implementer](hermes-profiles/implementer/SOUL.md), [researcher](hermes-profiles/researcher/SOUL.md), and [reviewer](hermes-profiles/reviewer/SOUL.md). The templates are reference instructions, not automatically synchronized files. Keep the product-owner template in [hermes-profiles/product-owner/SOUL.md](hermes-profiles/product-owner/SOUL.md) as the live product-owner role definition.

Use separate profiles for separate responsibilities. Kanban dispatches directly to the assignee; the optional `orchestrator` template is not part of this workflow and should not be assigned these tasks.

- `product-owner`: turns goals into scoped, testable stories and can create linked board tasks.
- `researcher`: investigates explicitly scoped uncertainties and reports evidence; it does not implement code.
- `implementer`: implements one assigned story using the Ollama model and OpenCode.
- `reviewer`: independently reviews the linked PR using the Ollama model.

The product-owner profile template is [hermes-profiles/product-owner/SOUL.md](hermes-profiles/product-owner/SOUL.md). Review and merge those instructions into the live profile's `SOUL.md` if they are not already present; do not assume editing the repository template updates Hermes automatically. Keep the product-owner's role boundary explicit: use Superpowers for discovery, brainstorming, and story planning, but do not implement application code unless you explicitly request it.

Set the `product-owner` model explicitly to the same OpenRouter/Nemotron model ID used by the default profile; profiles do not inherit later model changes. Set `implementer`, `researcher`, and `reviewer` explicitly to the reachable Ollama endpoint and their intended local model. Follow [Configure the product-owner and worker profiles](07-hermes.md#configure-the-product-owner-and-worker-profiles) for model and Superpowers setup. The dedicated Discord bot is the normal way to message the product owner; a message to the default bot still goes to the default profile.

Use the CLI when setting up or diagnosing a profile, or when Discord is unavailable:

```bash
hermes -p product-owner gateway setup
hermes -p product-owner plugins list
hermes -p product-owner chat
```

Named profiles also get a shell command alias, so `product-owner chat` is a shortcut for the same profile-specific CLI chat. Use `hermes -p product-owner ...` when you want to make the target unambiguous. Avoid `hermes profile use product-owner` for routine access: that changes the sticky default for later unqualified CLI commands, and it does not route messages received by the default Discord bot.

Check your installed Hermes version's help before using less familiar commands:

```bash
hermes --help
hermes kanban --help
```

## 4. Define agent responsibilities

### Product owner

The product owner should:

- Start from the user's outcome and clarify important missing decisions.
- Use Superpowers brainstorming and planning workflows to plan the full sequence of research, implementation, and review work.
- Present the plan, assumptions, risks, and task sequence to the user and wait for approval before creating tasks that Kanban could dispatch.
- After approval, create one focused task per work item, assign it directly to `researcher`, `implementer`, or `reviewer`, and link dependencies so only ready work dispatches.
- Create a research task when external facts, repository investigation, or unresolved technical choices are prerequisites. Make implementation depend on that research when its result changes the implementation plan.
- Keep implementation stories testable and hand coding to `implementer`; do not implement code itself.
- Create a separate `reviewer` task for each implementation PR. Do not have the implementer review its own work.
- Record blockers and request user input when a decision cannot safely be delegated.

There is no orchestrator profile in this dispatch path. Hermes Kanban routes each ready task to its assigned profile.

### Researcher

The researcher should:

- Answer only the question and deliverables in the assigned research task.
- Inspect relevant repository code/docs and current primary sources; provide evidence and distinguish facts from assumptions.
- Record findings, recommendations, sources, and unresolved questions on the Kanban task.
- Avoid implementation changes. If findings materially change the approved scope, mark the research task blocked and return them to `product-owner`; do not release dependent implementation until the product owner updates the plan and the user approves the change.

### Implementer

The implementer should:

- Work on exactly one assigned story.
- Read repository instructions before changing code.
- Create a task-specific branch.
- Make only the changes needed for the story.
- Add or update tests.
- Run the relevant checks.
- Push the branch and open a PR.
- Record the PR URL and test results on the task.

### Reviewer

The reviewer should:

- Review only the PR linked to its task.
- Check the diff against the story and acceptance criteria.
- Run tests independently.
- Check for security, compatibility, and regression risks.
- Request changes when needed.
- Approve and merge only the referenced PR.
- Record the result on the board.

All three worker profiles use their own configured Ollama-backed model. Kanban dispatches a task to the profile named by its assignee; the dispatch service does not choose the model or substitute a different profile.

## 5. Add repository instructions

Add an `AGENTS.md` file to each repository. For example:

```markdown
# Agent Development Instructions

## Workflow

Every implementation task must:

1. Use a task-specific branch.
2. Make the smallest change that satisfies the story.
3. Add or update automated tests.
4. Run formatting, linting, type checks, and relevant tests.
5. Open a pull request.
6. Include verification results in the pull request description.

## Prohibited actions

- Do not push directly to `main`.
- Do not merge your own pull request.
- Do not rewrite unrelated code.
- Do not modify secrets or production configuration.
- Do not delete tests to make them pass.
- Do not change dependency versions unless the story requires it.

## Pull request requirements

The PR description must include:

- Summary
- Story ID
- Acceptance criteria
- Files changed
- Tests run
- Known limitations
- Migration or deployment notes
```

Configure GitHub branch protection on `main`:

- Require pull requests.
- Require CI checks.
- Block force pushes.
- Prevent direct pushes where possible.
- Require human approval for high-risk repositories or changes.

## 6. Have product-owner plan the work

Send the goal and relevant project context to the `product-owner` Discord bot. Ask it to inspect the repository or current project context where possible, then produce a complete plan before creating Kanban tasks. For example:

```text
Plan this goal end to end. Use the repository instructions and relevant code/docs as evidence.

First, identify assumptions and questions that block a safe plan. Then propose the work as small, independently verifiable tasks. Assign research work to researcher only when investigation is needed, implementation to implementer, and independent PR review to reviewer. State the task dependencies and the deliverables each profile must report.

Do not write application code. Do not create or dispatch Kanban tasks until I approve the plan.
```

The product owner should provide a story/task for each independently verifiable outcome. Use a consistent format:

```markdown
## Story: Add password reset request endpoint

### Goal

Allow a user to request a password reset email.

### Acceptance criteria

- `POST /auth/password-reset/request` accepts a valid email address.
- The endpoint returns the same response for existing and unknown addresses.
- A reset token is stored hashed, with a 30-minute expiry.
- A reset email job is queued for known users.
- Rate limiting is applied per IP and email address.
- Unit and integration tests cover success, unknown email, expired token, and rate limiting.

### Scope

- Authentication API
- Reset-token persistence
- Email-job enqueueing
- Tests

### Out of scope

- Frontend reset form
- Email template redesign
- Password reset completion endpoint

### Dependencies

- Existing email queue
- Existing user model

### Suggested branch

`story/password-reset-request`
```

Review the plan in Discord. Resolve material questions and approve the sequence before telling the product owner to create the tasks. If you prefer to use Claude for planning, review and approve Claude's stories yourself, then give the approved plan to product-owner to create and assign the Kanban tasks.

## 7. Create the approved Kanban task graph

Initialize the Kanban board:

```bash
hermes kanban init
```

Check the commands available in your installed version:

```bash
hermes kanban --help
hermes kanban create --help
hermes kanban link --help
```

Only create dispatchable work after you approve the product owner's plan. Kanban assigns work directly to the profiles named on each task; do not assign these tasks to `orchestrator`.

For each approved story, create:

1. A research task assigned to `researcher` only when investigation is required before implementation. If implementation depends on the findings, link the implementation task to the research task.
2. An implementation task assigned to `implementer`.
3. A separate review task assigned to `reviewer`, linked to the implementation task so it stays blocked until the PR work is complete.

Create tasks with the assignee syntax shown by the installed Hermes help. For a story that needs no research:

```bash
hermes kanban create \
  "Implement story: password reset request endpoint" \
  --assignee implementer
```

Create a separate review task:

```bash
hermes kanban create \
  "Review and, if permitted, merge PR for password reset request endpoint" \
  --assignee reviewer
```

If the story needs research first, create that task too:

```bash
hermes kanban create \
  "Research password reset requirements and existing auth flow" \
  --assignee researcher
```

Give the researcher a bounded question and require an evidence-based handoff:

```bash
hermes kanban comment <research-task-id> "$(cat <<'EOF'
Question: What existing authentication/reset-token behavior and repository conventions apply to this story?
Scope: Inspect the relevant repository code and current primary documentation only.
Report: Findings, source/file references, recommendation, assumptions, and unresolved questions.
Boundary: Do not change application code. If evidence changes the approved scope, mark this task blocked and return the proposed change to product-owner.
EOF
)"
```

Use the actual task IDs returned by the create commands to link dependencies. The established CLI form takes the dependent task first and its prerequisite second:

```bash
# Review waits for implementation
hermes kanban link <review-task-id> <implementation-task-id>

# Include only when implementation depends on research
hermes kanban link <implementation-task-id> <research-task-id>
```

Add the complete approved story, repository details, and acceptance criteria to the implementation task. On the review task, include the independent verification checklist and authorize merge only if review passes and no human-approval boundary applies. The reviewer can obtain the PR URL from the linked implementation task after the implementer records it.

```bash
hermes kanban comment <implementation-task-id> "$(cat <<'EOF'
Repository: <owner>/<repository>
Base branch: main
Workspace: ~/workspace/<repository>

Acceptance criteria:
- POST /auth/password-reset/request accepts a valid email.
- Existing and unknown addresses receive equivalent responses.
- Reset tokens are stored hashed and expire after 30 minutes.
- A reset email job is queued for known users.
- Rate limiting is applied.
- Tests cover success, unknown user, expiry, and rate limiting.

Required output:
- Task-specific branch
- GitHub PR
- Tests and checks executed
- Changed files
- Known residual risks

The task is not complete until a GitHub PR exists and its URL is recorded here.
EOF
)"
```

Add the linked implementation task ID and review checklist to the reviewer task. Do not invent IDs or create links until Hermes returns the actual IDs. If task creation or linking fails partway through, report which tasks exist and do not dispatch an incomplete graph.

## 8. Let Kanban dispatch directly to profiles

Start with a dry run and confirm each ready task is routed to its assigned profile (`researcher`, `implementer`, or `reviewer`):

```bash
hermes kanban dispatch --dry-run
```

Inspect the tasks:

```bash
hermes kanban list
hermes kanban show <task-id>
```

Dispatch ready tasks:

```bash
hermes kanban dispatch
```

Monitor it:

```bash
hermes kanban list
hermes kanban show <task-id>
hermes kanban tail <task-id>
```

When research is a prerequisite, Kanban dispatches that task to `researcher` first; the implementation task becomes eligible only after its dependency is satisfied. After implementation completes, the linked review becomes eligible and dispatches to `reviewer`.

Initially keep implementation concurrency low to reduce GPU contention and simplify debugging. Independent research tasks may be dispatched in parallel if resources allow; dependency links, not a separate orchestrator profile, control ordering.

## 9. Implementer workflow

The implementation agent should inspect the repository, create a branch, make the change, run checks, and open a PR:

```bash
cd ~/workspace/<repository>

git fetch origin
git checkout main
git pull --ff-only origin main

git checkout -b story/password-reset-request
git status --short
```

Before editing, read project instructions such as `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, and `README.md`.

Run the repository's actual checks. Example commands:

```bash
make test
make lint
make typecheck
```

Commit and push:

```bash
git add <specific-files>
git commit -m "feat(auth): add password reset request endpoint"
git push -u origin story/password-reset-request
```

Open the PR:

```bash
gh pr create \
  --base main \
  --head story/password-reset-request \
  --title "feat(auth): add password reset request endpoint" \
  --body-file /tmp/pr-body.md
```

The PR description should include:

```markdown
## Summary

Implements password reset request handling.

## Story

Hermes task: <implementation-task-id>

## Acceptance criteria

- [x] Valid email accepted
- [x] Existing and unknown users receive equivalent responses
- [x] Tokens stored hashed
- [x] Tokens expire after 30 minutes
- [x] Email job queued
- [x] Rate limiting applied

## Verification

- `make test`
- `make lint`
- `make typecheck`

## Residual risk

- Email provider integration was tested with the local queue only.
```

Record the PR URL and checks on the implementation task:

```bash
hermes kanban comment <implementation-task-id> \
  "PR opened: https://github.com/<owner>/<repository>/pull/<number>
   Tests: make test, make lint, make typecheck
   Branch: story/password-reset-request"
```

## 10. Review and merge workflow

The reviewer should inspect the PR independently:

```bash
gh pr view <number> --repo <owner>/<repository>
gh pr diff <number> --repo <owner>/<repository>
gh pr checks <number> --repo <owner>/<repository>
```

If local inspection is useful:

```bash
cd ~/workspace/<repository>
gh pr checkout <number>
```

### If changes are needed

Request changes, describe the problem, and leave the PR open:

```bash
gh pr review <number> \
  --repo <owner>/<repository> \
  --request-changes \
  --body "The endpoint leaks whether an email exists. Return an equivalent response for both cases and add the required regression test."
```

Add a Kanban comment describing the issue. Create or requeue a fix task, and review the new commit before approving.

### If approved

Approve the exact PR:

```bash
gh pr review <number> \
  --repo <owner>/<repository> \
  --approve \
  --body "Acceptance criteria verified; tests pass."
```

Then merge it:

```bash
gh pr merge <number> \
  --repo <owner>/<repository> \
  --squash \
  --delete-branch
```

Record the approval, merge, and checks on the review task. Do not mark it complete if checks are failing or pending, changes have been requested, or the PR contains unrelated changes.

## 11. Add failure handling

### Implementation failure

- Record the error and attempted commands on the task.
- Mark it blocked or retryable.
- Retry only a limited number of times.
- If the agent remains stuck, return the blocker to `product-owner` for replanning or ask the user to split or revise the story.

### Research failure

- Record which evidence or access is missing and what was checked.
- Keep dependent implementation tasks blocked until the research question is answered or the product owner revises the plan.
- Do not let the researcher silently make product decisions or modify application code.

### Review failure

- Keep the PR open.
- Request changes.
- Create or link a fix task.
- Do not approve or merge until the new changes have been reviewed.

### Stale worker

Before restarting a stale task, check whether the agent already pushed a branch or opened a PR:

```bash
hermes kanban show <task-id>
gh pr list --repo <owner>/<repository> --search "<task-id>"
git branch -r
```

## 12. Set a human-approval boundary

Consider requiring human approval for changes involving:

- Authentication or authorization
- Database migrations
- Payment code
- Secrets and credentials
- Deployment or infrastructure
- Destructive data operations
- Production configuration
- Changes to CI or branch protection

The reviewer instructions can include:

```text
Never merge automatically if the PR changes:
- migrations/
- auth/
- permissions/
- deployment/
- infrastructure/
- secrets
- payment/
- production configuration

Instead, request human review and leave the PR open.
```

## 13. Automate dispatching after the workflow is tested

First test dispatching interactively:

```bash
while true; do
  hermes kanban dispatch
  sleep 60
done
```

After confirming it works reliably, run it under a supervisor such as systemd. Find the Hermes executable path:

```bash
command -v hermes
```

Example systemd unit:

```ini
[Unit]
Description=Hermes Kanban dispatcher
After=network-online.target

[Service]
Type=simple
User=opencode
WorkingDirectory=/home/opencode
ExecStart=/bin/sh -c 'while true; do /home/opencode/.local/bin/hermes kanban dispatch; sleep 60; done'
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Adjust the executable path to match your VM, then enable the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now hermes-dispatcher
sudo journalctl -u hermes-dispatcher -f
```

Keep the dispatcher separate from the interactive Hermes gateway so that restarting one does not interrupt the other.

## 14. Run a harmless end-to-end test first

Choose a low-risk task, such as a small documentation update. Include a bounded source-check so the test exercises the `researcher` path without broadening the change.

1. DM the product-owner Discord bot with the low-risk goal.
2. Confirm its plan identifies scope, the research question, task assignments, dependencies, and acceptance criteria.
3. Approve the plan; confirm the product owner creates a researcher task, a dependent implementation task, and a dependent review task, each assigned directly to the intended profile.
4. Run `hermes kanban dispatch --dry-run` and check that each ready task maps to its assigned profile.
5. Dispatch and confirm the researcher reports evidence, the implementer runs with the Ollama model and opens a PR, and the reviewer runs with the Ollama model and independently checks it.
6. Confirm review/merge follows the configured human-approval boundary and Kanban records the evidence and results.

Do not begin with an authentication feature, database migration, or large refactor. Validate the control loop first.

## Recommended operating cycle

```text
You:
  send a product goal to product-owner in Discord
      ↓
product-owner (OpenRouter / Nemotron):
  investigate context, plan all work, identify questions/dependencies
  present plan and wait for approval
      ↓
product-owner:
  create approved research (if needed), implementation, and review tasks
  assign directly to researcher, implementer, and reviewer
      ↓
Kanban:
  dispatch each ready task directly to its assigned profile
      ↓
Ollama worker profiles:
  researcher reports evidence → implementer codes/tests/opens PR
  → reviewer independently checks and approves or requests changes
      ↓
If approved and no human gate applies:
  reviewer merges the exact PR
      ↓
Kanban:
  record results and dispatch the next ready task
```