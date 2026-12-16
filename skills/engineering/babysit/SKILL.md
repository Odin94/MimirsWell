---
name: babysit
description: Use when the user says "babysit" to ask you to follow the current work or a pull request through CI, review, merge, and deployment. Skip mentions that only discuss the skill.
disable-model-invocation: false
---

# Babysit

When the work is ready and everything CI would run passes locally, open a PR and watch it. If the PR already exists, watch that one.

Act only on checks and comments newer than the latest push. After each push, refresh the cutoff and watch the new commit.

- Evaluate each PR comment. Fix the issue or explain in one line on the PR why a change is unnecessary. Resolve the thread.
- Fix failed automated CI steps. If a test is flaky, flag it to the user and recommend fixing or removing it. Favor removal when unsure.
- Keep the PR small. Prove each fix and keep a permanent test only if it provides long-term value.

Once all checks are green, review threads are resolved, and required approvals are in, merge the PR unless instructed otherwise.

If merging triggers a deployment, watch it through completion. Retry only failures that could clear without a change. Limit retries to three per deployment and report any failure that persists.

If the deployment needs a code fix, prepare it, validate it locally if possible, and ask the user how to proceed. If the user needs to act, briefly explain what went wrong and give clear, bulleted steps.
