# credo-wake
Wake channel for the credo remote bridge. Comments on PR #1 wake the agent. No content, signals only.

- Public, but issues, wiki, projects and discussions are off and GitHub Actions is disabled (no CI here).
- Outsiders are locked out by a GitHub interaction limit "collaborators only" (no comments, issues or PRs).

## Renew the interaction limit

GitHub allows at most 6 months.

- Set: 2026-12-20
- **Expires: 2027-06-20** (renew before, then update this date)
- Renew: `gh api -X PUT repos/Marcel-Bich/credo-wake/interaction-limits -f limit=collaborators_only -f expiry=six_months`
