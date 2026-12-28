# Agent & Contributor Guidelines

## Identity & Metadata Anti-Leak

Invariant: every reachable commit object (author + committer) carries exactly:

- `user.name`: `PseudoMotivated`
- `user.email`: `122965701+PseudoMotivated@users.noreply.github.com`

No personal email, legal name, host identifier, local path, or credential may enter commit headers, commit messages, or tracked blobs.

`gh` is transport/API only; Git writes commit metadata from local config. Server-side rejection requires enabling **Keep my email addresses private** and **Block command line pushes that expose my email** in GitHub account settings.

Pre-push gate (both commands must return empty stdout):

```bash
git log --format="%an <%ae> | %cn <%ce>" origin/main..HEAD \
  | grep -vE '^PseudoMotivated <122965701\+PseudoMotivated@users\.noreply\.github\.com> \| PseudoMotivated <122965701\+PseudoMotivated@users\.noreply\.github\.com>$' || true
git diff --cached -U0 | grep -E '^\+[^+]' \
  | grep -Eo '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' \
  | grep -vE 'noreply\.github\.com$|example\.(com|org|net)$' || true
```

On violation, amend/rewrite before pushing; do not patch forward with a second commit.
