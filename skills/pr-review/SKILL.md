---
name: pr-review
description: Review pull requests and merge requests against their intent, repository rules, and actual behavior. Use when inspecting a PR or MR, submitting inline review comments and a verdict, evaluating existing feedback, or re-reviewing fixes. Do not use to author or merge changes.
---

# PR review

Make the review useful to the author. Investigate independently, attach actionable findings to the relevant changes, and explain the consequences in your own voice. A review with no findings is valid.

Use the `code-review` skill for deeper technical investigation if available. Apply this skill to the PR/MR context, placement of feedback, and publication. Follow the target repository's review rules and explicit user preferences; do not impose a fixed report format.

## Establish the review target

- Confirm the repository, change number, base branch, exact head SHA, comparison base, and requested scope. Read the PR/MR description, linked requirements and maintainer decisions, applicable repository instructions, existing reviews (including inline threads), and current CI results. Treat descriptions and other reviewers' claims as hypotheses, not proof.
- Inspect the full changed-file inventory and base-to-head diff, including deletions, renames, generated output, tests, and configuration. Read affected callers, callees, contracts, and relevant unchanged code at the correct revision. Recover missing or truncated patches from repository objects or an isolated checkout.
- Keep the user's checkout untouched. If executing untrusted branch code, isolate it from credentials, privileged services, production resources, and writable user data. Do not dispatch CI, alter production state, or modify the proposed change as part of review.
- Know which revision and requirements are under review before drawing conclusions. Disclose any missing context that could affect the verdict.

## Investigate before deciding

Choose checks according to the change and its risks rather than running a ceremonial checklist.

- Trace the actual behavior through affected paths and supported environments. Compare base and head when compatibility, regression, refactoring, or performance claims matter. Verify acceptance criteria independently, including promised interfaces, side effects, migrations, and integration paths.
- Inspect tests for assertions that would fail on the reported defect. Run meaningful checks or build minimal reproductions when safe and feasible. For UI, documentation, and generated data, inspect the rendered or consumed result as well as source. For third-party behavior, verify the applicable version and contract before asserting a limit or requirement.
- Challenge each candidate finding: identify a concrete trigger, the causal change, the expected behavior, and the observed or logically established consequence (label untested reasoning as such). Check whether another layer already prevents it. Distinguish a defect from an existing unrelated limitation, a preference, a missing verification step, or an open question.
- Report material violations of documented requirements even when no runtime crash occurs. Never invent findings to fill a quota, repeat another review without new value, or expand scope just because a different implementation is possible.
- Record what was inspected, run, and observed at the reviewed SHA. Do not claim a test, benchmark, renderer, or CI run passed unless its result was actually verified. State the limits of static reasoning and skipped or unavailable checks when they matter.

## Place feedback where it can be acted on

For each independent actionable finding, identify the smallest useful changed line or range before writing the comment.

- In a hosted review, prefer native inline review threads attached to the actual diff, not a list of file names in a general discussion comment. Use the exact changed path, line range, revision, and diff side. Anchor to the causal change, not an unrelated line where the symptom appears.
- If the cause spans files, anchor one thread at the main changed location and cite the exact paths and lines of the other relevant code. Group repeated instances when they have the same cause and fix; separate findings that can be resolved independently.
- For missing coverage or omitted behavior, anchor to the change that needs it or the relevant changed test. For genuinely cross-cutting concerns, PR descriptions, unavailable diff positions, or issues outside the diff caused by the PR, explain them in the review body with revision-pinned file/line references or permalinks when applicable. Never invent a line or attach a comment to an arbitrary diff hunk.
- In an offline review or when the available tools cannot post inline, provide precise `path:line` or `path:start-end` references in the report and disclose the placement limitation.

Each finding should tell the author what goes wrong, under which conditions, why it matters, and what outcome would fix it. Add a concise reproduction, evidence, code suggestion, or link to a governing requirement when useful. Offer a specific patch only when it is correct in context; leave implementation choices open unless a contract constrains them.

For example, a natural inline comment might read: "This still imports the package as a top-level module. Running the command with `python -m` from the repository root now fails, although it worked before. Could we preserve both invocation modes and add a regression test?" The actual file and line belong to the thread, not a guessed location in the prose.

## Communicate and decide

- Keep your established language, tone, and personalization while respecting the project's conventions. Be direct, courteous, and technically specific. A brief acknowledgment of good work is useful when it adds context; do not require a greeting, sign-off, numbered findings, priority labels, badges, scores, generated checklists, or a repeated summary for every review. Use structure, diagrams, or examples only when they make the explanation clearer.
- Make it clear which findings block the change and which are optional. Use severity labels if required or useful, calibrated to actual impact and project requirements. Do not block on personal preferences or unrelated cleanup.
- Choose **request changes** for confirmed material defects or unmet mandatory requirements; **approve** when sufficient evidence supports the change and no blockers remain; **comment** when feedback is advisory, a material question remains unresolved, or coverage is insufficient for a reliable verdict. Honor repository rules governing review states and approvals.
- Keep the review body proportional: state the overall assessment, important cross-cutting concerns, meaningful verification results and remaining limits. Refer to inline findings rather than reproducing them verbatim. A small clean change may need only a sentence or two.
- Separate code-review readiness from merge readiness. Report required CI failures, pending checks, external dependencies, or deployment gates accurately; approval is not permission to merge.

## Publish only when authorized

- Publish only when the request or standing authorization covers remote reviews. Otherwise prepare the findings without altering the remote. Use the authorized identity and native review submission for the target host. Never impersonate a maintainer or claim delegated authority that was not provided.
- Recheck the head SHA and comment locations immediately before submitting. If the head changed, inspect the incremental diff and revalidate affected findings before choosing a verdict.
- Submit related inline comments and the overall review together when the platform supports it. A general review body alone is insufficient when actionable findings have valid inline locations. Do not post separate timeline copies of the same comments.
- On GitHub, `gh pr review` submits an overall review, not line-anchored comments. With CLI access, use the native review API through `gh api` for inline findings (see [GitHub CLI review submission](references/github.md)). On GitLab, use line-positioned MR discussions and the available review submission/approval mechanism. Use platform-native equivalents or connectors on other hosts.
- If an inline anchor or formal review state is rejected, verify the revision, permissions, diff coordinates, and existing submissions before retrying. If placement remains impossible, use an exact revision-pinned reference in the review body and disclose the fallback. Do not bypass permission or policy restrictions.
- Verify that the submitted review, verdict, and intended inline threads actually exist on the correct PR/MR. Provide the review URL or verified outcome to the user. Never merge, push fixes, resolve another reviewer's threads, or expose sensitive security findings in public without separate authorization.

## Re-review

Read the latest head and previous threads, verify each previous blocker against the new code, and inspect the intervening changes for regressions. Distinguish fixed, still present, stale, and unsupported feedback. Reply in the existing thread when useful instead of recreating it. Acknowledge and correct your own mistaken or outdated findings explicitly. Update the overall verdict only after reassessing the remaining blockers and verification limits.
