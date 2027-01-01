# GitHub CLI review submission

Use when authorized to publish a GitHub PR review through `gh` and native inline review tools are unavailable. Keep the repository and PR explicit, especially for fork heads.

1. Read the PR metadata and diff:
   ```sh
   gh api "repos/$repo/pulls/$number" --jq '{base: {ref: .base.ref, sha: .base.sha}, head: {ref: .head.ref, sha: .head.sha, repo: .head.repo.full_name}}'
   gh pr diff "$number" --repo "$repo"
   gh api --paginate "repos/$repo/pulls/$number/comments"
   gh api --paginate "repos/$repo/pulls/$number/reviews"
   ```
   Inspect the head revision and relevant file contents separately if the diff lacks context. Validate the paths and positions against the actual PR patch. Use file line numbers on the correct diff side, not a patch offset. When reading a unified hunk, start from its old/new line counters; context advances both, deletions advance the old counter, and additions advance the new counter. Anchor only to lines present in the hosted diff.
2. Prepare a local JSON request body. This is the shape of a single review with one inline comment, not a mandatory writing format. Replace every example value with verified data and authored feedback:
   ```json
   {
     "commit_id": "<reviewed head SHA>",
     "event": "REQUEST_CHANGES",
     "body": "<overall assessment and verification>",
     "comments": [
       {
         "path": "<changed file path>",
         "line": 42,
         "side": "RIGHT",
         "body": "<actionable finding at that line>"
       }
     ]
   }
   ```
   Use `RIGHT` for a line on the new side and `LEFT` for a deletion on the old side. For a valid multi-line range, supply `start_line` and `start_side` as well. Use `APPROVE` or `COMMENT` when appropriate; omit `comments` for a review without inline findings. Use the current API's supported coordinates and omit unused fields.
3. Recheck the remote head and authorization, then submit the prepared review once:
   ```sh
   gh api --method POST "repos/$repo/pulls/$number/reviews" --input review.json
   ```
   This publishes the review and notifies participants. Do not run it as a dry run. To explicitly save a pending review instead, omit `event` and submit it separately only when authorized.
4. Read back the returned review and its comments. Confirm the state, commit, paths, lines, and bodies:
   ```sh
   gh api "repos/$repo/pulls/$number/reviews/$review_id"
   gh api --paginate "repos/$repo/pulls/$number/reviews/$review_id/comments"
   ```
   On an ambiguous failure, check for an existing review before retrying. If an anchor is invalid, re-read the patch; if no valid anchor exists, cite a verified revision-pinned location in the review body instead.
