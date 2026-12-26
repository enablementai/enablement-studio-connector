# Agent guide: enablement-studio-connector

The public connector (MCP plugin, skills and docs) for Enablement Studio. The Worker it calls lives in https://github.com/ryanclawjr/enablement-studio (`connector/`). This repo has no GitHub Actions workflows and no local gate script yet.

## CI minutes (GitHub Actions budget): required reading for every coding agent
GitHub Actions minutes are a shared monthly budget (3,000 on ryanclawjr). Every push to an open, non-draft PR spends them. These rules apply in every ryanclawjr repo, from any agent or tool.

1. Open every PR as a draft: gh pr create --draft. CI skips drafts.
2. Iterate locally with the quick gate and the tests for your change. Run the full check once, on the finished commit, then mark the PR ready once with gh pr ready.
3. Batch fixes into one push. Never push just to see whether CI passes. Squash WIP, fixup and squash commits first.
4. Never run gh workflow run or gh run rerun, and never use git push --no-verify or git commit --no-verify. If CI looks flaky, say so to Ryan.
5. After merge, do not re-run CI on main. If main needs a check, read the PR's result instead.
6. When you edit .github/workflows: keep a top-level concurrency group, a timeout-minutes on every job, a branch filter on push when pull_request is also on, a pull_request.draft check, and job-level if: gating (never workflow-level paths:, because a skipped required check stays Pending). If this repo has scripts/check_workflows.py, run it before you commit. No macOS, Windows or larger runners without a "# ci-cost-ok: runner -- reason" comment that Ryan has approved.
7. These rules are enforced, not advisory: agent hooks block the commands above, the pre-push hook runs the gate, and, in a repo where it is installed, the required check workflow-lint fails a PR that breaks rule 6.

This repo has no workflows, no scripts/ci-local-gate.sh, and no agent or git hooks today, and neither scripts/check_workflows.py nor the workflow-lint check exists here, so rule 7 describes repos that have them; rules 1, 3, 4 and 5 apply here now, and rules 2 and 6 apply the day a gate script or workflow is added.

## One full check

Quick gate: No automated test suite. Lint, types and the tests for the files you changed. Use it while you work and before each push.
Full check: No automated test suite. Every test in the repo, browser and integration tests included, in one parallel run. It takes under ten minutes, fails when a test fails or is skipped, and ends by naming the commit it passed on.
Run the full check once, on the finished commit with current main merged in, just before you mark the PR ready. Give its last line to whoever releases. That pass stands until your code changes, so nobody repeats it. When only main has moved, and in none of your files, merge it in and run the quick gate. One exception: if either change touches shared or generated output (built pages, saved test files, size limits), regenerate or re-check it, and run the full check again if any of it changed.
A release needs one more full pass, on the exact commit that goes live. The deploy script runs it, or reads a required GitHub check for it, and stops on any failure. A pasted log or an agent's word doesn't count.
Release two or three finished PRs together when they touch different files. After the deploy, check the live site and note the version to roll back to.
When the full check takes more than ten minutes, make the slowest tests faster and keep every test. When a test is flaky, fix its cause.

This repo is the public connector plugin: skills, docs and `mcp.json`, with no automated test suite, no GitHub Actions workflows and no deploy script. `TESTING.md` is a manual walkthrough for reviewers in Cursor, not an automated check.

## Local AI (optional helper on this Mac)

`local-ai` sends bounded text tasks to the local Gemma model in LM Studio. It is a helper, not a coder.

Use it for: commit or PR summaries, changelog and doc drafts, test/build/CI log triage, extracting fields into JSON, classifying or labeling items, and summarizing long files you only need the gist of.

Do not use it for: writing or editing production code, architecture or design decisions, security-sensitive review, anything that needs tools, or inputs over ~24k tokens. Keep secrets and private data out of it.

How: PR summary: `local-ai summarize --kind pr --range <base>...HEAD` (check the real base first, e.g. `git merge-base` or the PR's base branch; don't assume a clean checkout means an empty PR). Uncommitted work: `--diff` or `--diff staged`. Also `local-ai triage --file <log>`, `local-ai extract --file <f> --schema <name>`. Run `local-ai health` to see if it is up.
Treat the output as a draft: check it, and run the repo's normal check before committing anything based on it.
If the helper exits nonzero, or the input is sensitive or private, do the task yourself and move on. Never block on local AI.
After using or discarding a result: `local-ai verdict <id> accepted|edited|rejected`.
