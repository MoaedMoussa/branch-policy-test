# branch-policy-test

## Main branch protections

Starting today, the `main` branch has two required protections:

- Pull requests require at least **one approval** before merge.
- All commits to `main` must be **signed** (GPG or SSH signing).

These protections support trunk-based development by catching issues before
they land on `main` and by strengthening the audit trail for authored changes.

### Team guidance

- Budget review time into PR turnaround expectations.
- Ensure commit signing is configured locally for every contributor.
- Keep PRs small and focused so reviews can be completed quickly.

If anyone hits friction setting up signing, reach out for troubleshooting help.