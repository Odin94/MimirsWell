---
name: review
description: Independently review completed changes with a fresh subagent, validate findings, fix issues, address PR comments, and merge when CI is green. Use only when explicitly invoked.
disable-model-invocation: true
---

# Review

Invoking this skill authorizes the main agent to merge the reviewed changes through the repository's normal workflow once required checks and approvals pass. Honor any explicit hold, review-only request, or restriction on the target branch. In AuraFlow, the usual target is `staging`. A production promotion requires its own instruction.

## Review and validate locally

When implementation is done, have a fresh Sol 6.1 High (or later equivalent) subagent independently review the changes against the original prompt, agreed goals, and any later requirements.

Give it access to the diff, relevant code, tests, and repository instructions. Start it without inherited implementation discussion, and do not provide the main agent's implementation rationale or prior conclusions. Ask for actionable findings with concrete evidence and file locations.

In the main thread, validate each finding against the requirements and code. Implement justified fixes, and explain any rejected findings with evidence. Run the checks appropriate to the changes and have the reviewer inspect fixes where needed.

## Open the PR and merge

Open the PR once independent review, fixes, and local checks are complete. If a PR already exists, update it. Validate PR comments, implement justified fixes, and rerun the relevant checks on any new commit. If CI fails, fix the cause and rerun the checks.

Read the current PR head, required checks, review discussions, and approvals. When the PR is ready, merge it or submit it to the required merge queue without asking for confirmation again. Confirm the PR actually merged, including after any queue checks. If a conflict or queue failure occurs, address it and recheck readiness.

In T3, when checks, reviews, or the queue are pending and no watch is active, call `watch_pull_request` with the full PR URL from creation or lookup in `url` and `until: "merged"`. If you only have a number, resolve it in the target repository first. A number alone cannot identify the PR.

If registration reports that the checks already pass, recheck readiness and take the available merge action immediately. On a wake, reread the PR and continue this workflow. Keep the watch active while the merge is pending.

For repositories that normally use direct pushes, validate locally and push to the authorized branch. For local-only work or work outside a repository, finish with local validation.

## Confirm the outcome

After the merge or push, follow any deployment it triggered. If the deployment fails and the fix is straightforward, apply the fix and follow the new deployment.

Close out after confirming the merge or push and any resulting deployment. For local-only work, report the validation. If work cannot proceed, report the specific blocker or explicit hold and any unresolved findings. A PR awaiting CI or sitting in the merge queue is an in-progress update.
