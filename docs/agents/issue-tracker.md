# GitHub Issues

Use GitHub Issues on xyztomi/nova. Check `gh repo view xyztomi/nova --json nameWithOwner` before publishing. Always pass `-R xyztomi/nova` to gh issue commands because the clone also has an upstream remote.

- Fetch context with `gh issue view NUMBER -R xyztomi/nova --json title,body,labels,comments,parent,blockedBy`.
- Publish a spec with `gh issue create -R xyztomi/nova --title TITLE --body-file FILE --label ready-for-agent`.
- Create each approved ticket with the same command and add `--parent NUMBER`. Use `--blocked-by NUMBER` for actual dependencies. If the CLI lacks these options, use GitHub's sub_issues and dependencies/blocked_by REST endpoints with database IDs.
- List work with `gh issue list -R xyztomi/nova --label ready-for-agent --json number,title,parent,blockedBy`. Start a child only when all blockers are closed.
- Use gh issue edit for labels. When authorized to close work, comment with the outcome before closing. Leave the parent open during ticket creation.

**PRs as a request surface: no.** Treat upstream PRs as references outside issue triage.
