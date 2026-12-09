# privacy-check

The shared privacy gate for every `epinethrone` repository: a blocking check that scans
text **and** images for personal data before it can be published to GitHub.

It checks every tracked file, every commit in a pull request (from the blobs, so
add-then-remove does not slip through), commit messages and author emails. Images are
read for embedded text and OCR-scanned; an image the job cannot scan **fails** the check
rather than being skipped. Findings are printed as path + line + category only — never
the matched value.

The list of personal terms it looks for (the *denylist*) never lives in any repository —
publishing it would publish the data. It reaches the check two ways:

- **In CI:** the `PRIVACY_DENYLIST` repository secret (one entry per line).
- **Locally:** `dev/privacy-denylist.local.txt` next to the script (gitignored, mode 600).

Generic shapes (IBAN with a mod-97 reality check, email and Dutch mobile formats,
private IPs, home paths, secrets) are built into `dev/privacy_check.py` itself.

## Turn it on in a repository

Add one small file, `.github/workflows/privacy.yml`:

```yaml
name: privacy

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  privacy:
    uses: epinethrone/privacy-check/.github/workflows/privacy.yml@main
    permissions:
      contents: read
    secrets: inherit
```

Then add the `PRIVACY_DENYLIST` secret to that repository (Settings → Secrets and
variables → Actions → New repository secret). Without the secret the job fails with a
message saying so — a repository is only covered once the secret is set.

The check itself lives only here, in `dev/privacy_check.py`, so every repository runs
the same version and fixes land everywhere at once. This workflow also runs on this
repository itself.

## Installing this repo's own workflow

GitHub refuses to let apps and tokens without the `workflow` scope create or update
files under `.github/workflows/` — including this repository's own reusable workflow.
The workflow therefore also lives in this repo at `install/privacy.yml`. To activate it
here (and in any repository where a tool hits the same wall): open `install/privacy.yml`,
copy its contents, create `.github/workflows/privacy.yml` in the web editor, paste, and
commit. Nothing else changes — the two files are identical.

## New repository checklist

1. Create the repository from the `repo-template` template (it carries the caller
   workflow under `install/`, ready to copy to `.github/workflows/privacy.yml`).
2. Add the `PRIVACY_DENYLIST` secret.
3. Push something or open a pull request — the `privacy` check should run and pass.

## Run it locally (before a push)

```sh
git clone https://github.com/epinethrone/privacy-check.git
cp /path/to/privacy-denylist.local.txt privacy-check/dev/
cd your-repo
python3 ~/privacy-check/dev/privacy_check.py              # scan the working tree
python3 ~/privacy-check/dev/privacy_check.py origin/main  # also scan new commits
```

On the Pi, a global git template installs a pre-push hook that runs this automatically
for every new clone. `git push --no-verify` bypasses the hook — meant for a repository
that holds personal data by design, not as a shortcut around a real finding.

## Honest limits

GitHub gives a personal account no way to force a workflow onto every repository:
each repository needs its own one-file caller (or to be created from the template),
and the secret is per-repository too. "On by default" here means: one shared check,
a template for new repositories, and the local hook — not a platform switch.
