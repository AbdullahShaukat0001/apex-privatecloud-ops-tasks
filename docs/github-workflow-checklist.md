# GitHub Contribution and PR Review Checklist

A short, practical checklist for Team A. It covers how we name branches, what has to be true before something is merged into `testing`, and how we keep secrets out of the repository. It's meant to be quick to read, not a rulebook nobody opens.

Some details here (check names, number of reviewers) are suggestions. Please compare them with the real branch protection settings in the main repository before this gets merged in.

---

## 1. Naming branches

Use `type/short-description`, all lowercase, with hyphens between words. If there's an issue, put its number in: `type/42-short-description`.

| Type | When to use it | Example |
|------|----------------|---------|
| `feature/` | New functionality | `feature/42-add-restic-cron` |
| `fix/` | Bug fixes | `fix/postgres-healthcheck` |
| `docs/` | Documentation only | `docs/backup-restore-plan` |
| `chore/` | Tooling, config, dependency updates | `chore/update-compose-images` |
| `hotfix/` | Urgent production fixes (agree on the target branch with the team first) | `hotfix/nginx-cert-path` |

A few habits that keep things tidy:

- Start from the latest `testing`.
- One branch, one purpose. Small PRs get reviewed faster and break less.
- No names, spaces or capital letters in branch names.
- Delete the branch once it's merged.

---

## 2. Before you open a PR

Go through this yourself first. It saves your reviewer's time.

- [ ] My branch is up to date with `testing`.
- [ ] The PR targets `testing`, not `main`.
- [ ] The title says what the change is, for example `docs: add restic backup and restore plan`.
- [ ] The description explains what changed and why, and links the issue.
- [ ] My commit messages mean something. Not "fix", "wip" or "asdf".
- [ ] I read through my own diff line by line.
- [ ] There are no unrelated files or random formatting changes in it.
- [ ] I updated the docs if behaviour or configuration changed.
- [ ] I did the secret check in section 4.
- [ ] I tested config changes locally or in a non-production setup, and said how in the PR.

---

## 3. Before merging into `testing`

### What needs to be in place

- [ ] At least one approval from someone who isn't the author. For infrastructure or security changes, two is better.
- [ ] Every review comment is answered or resolved.
- [ ] CI is green. Depending on what exists in the repo, that usually means:
  - linting for YAML, shell, Markdown or Dockerfiles
  - `docker compose config` passing for any compose file that changed
  - the build or test job passing
  - the secret scan passing (gitleaks or GitHub secret scanning)
- [ ] No merge conflicts.
- [ ] Branch protection on `testing` is turned on: required reviews, required status checks, no force pushes, no direct pushes.
- [ ] We merge the way the team agreed. Squash merge is a good default because it keeps history readable.

### What reviewers should look for

- [ ] The change actually matches the description and the issue.
- [ ] No hardcoded hostnames, IP addresses, passwords, tokens or keys.
- [ ] No `.env` files, private keys, certificates, database dumps or backups in the diff.
- [ ] Config is sensible: no ports exposed by accident, no unexplained `latest` image tags, reasonable restart and resource settings.
- [ ] If the change is risky, it's clear how to roll it back.
- [ ] Comments and docs are correct and still make sense.

---

## 4. Keeping secrets out of Git

The thing to remember: once a secret is committed, it lives in the history. Deleting the file in the next commit does not remove it.

### Stop it before it happens

Make sure `.gitignore` includes at least this:

```gitignore
.env
.env.*
!.env.example
*.pem
*.key
*.p12
*.pfx
id_rsa*
*.sql
*.sql.gz
*.bak
secrets/
credentials*.json
```

Other habits:

- Commit a `.env.example` that only has placeholder values, like `DB_PASSWORD=changeme`. Real values go in a secrets manager or get injected when the service starts.
- Install a pre-commit scanner so mistakes get caught on your own machine. For example, with gitleaks:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: <pin-a-current-version>
    hooks:
      - id: gitleaks
```

```bash
pip install pre-commit
pre-commit install
```

- Turn on GitHub secret scanning and push protection for the repository (Settings, then Code security).

### Quick check before each commit

```bash
git status
git diff --staged
git ls-files | grep -Ei "\.env|\.pem|\.key|\.sql"
```

On Windows PowerShell, use this for the last one:

```powershell
git ls-files | Select-String -Pattern "\.env|\.pem|\.key|\.sql"
```

Try to avoid `git add .` when you're working near config or backup folders. Adding files by name is slower but safer.

### If a secret does get committed

1. Revoke or rotate it straight away. Treat it as compromised, even if you caught it in a minute.
2. Tell the repository owner.
3. Clean it out of the history (with `git filter-repo` or BFG) only after the secret has been rotated, and warn the team first because this rewrites history.
4. Check the logs of the affected service for any sign the leaked credential was used.
5. Write down what happened and what we added to prevent it from happening again.

---

## 5. Quick reference

The usual flow from start to PR:

```bash
git checkout testing && git pull
git checkout -b docs/short-description

# do the work

git add <specific-files>
git commit -m "docs: short, clear message"
git push -u origin docs/short-description

# then open a PR into testing
```

### PR description template

```markdown
## What
What changed?

## Why
Why was it needed? Closes #123

## How I tested it
Commands run, environment used, result.

## Checklist
- [ ] Targets `testing`
- [ ] No secrets or .env files committed
- [ ] Docs updated
- [ ] CI is green
```
