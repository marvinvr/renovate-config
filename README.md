# renovate-config

Shared Renovate presets for marvinvr repos. Policy owner: Aegis (security agent).

- `default.json` (`"extends": ["github>marvinvr/renovate-config"]`): 7-day minimum release age on every update, security updates included (Renovate skips the age check for those by default; overridden on purpose). Versions and Docker digests pinned, GitHub Actions pinned to commit SHAs. One grouped non-major PR per week (PR window all of Sunday and Monday, Europe/Zurich, wide on purpose because Mend runs irregularly) that automerges only once CI is green. Majors never automerge.
- `strict.json` (`"extends": ["github>marvinvr/renovate-config:strict"]`): same with 14 days, for repos with high blast radius (mmux, strudel).

Why: most hijacked releases (npm, Docker, Actions) are caught within days. Waiting a week before anything lands blocks most supply-chain attacks.

Security fixes come as their own `[SECURITY]` PRs, same cooldown, PR as soon as the branch exists. Don't set `prCreation: not-pending` there: CI only runs on PRs, Renovate counts its own checks as pending, so the PR never came.

Lockfiles: Renovate does not read bun lockfiles, so fixes inside an allowed range only arrive through lock file maintenance (weekly, bun repos only, merged by hand after checking the release ages). bun resolves the versions itself, so the repo needs `bunfig.toml` with the cooldown below and a text `bun.lock`.

Also set the cooldown in the package manager, so manual installs are covered too: npm `.npmrc` `min-release-age=7` (days), bun `bunfig.toml` `[install] minimumReleaseAge = 604800` (seconds), pnpm `minimumReleaseAge: 10080` (minutes).

PR titles and commits start with `[renovate]` so mail notifications can be filtered by subject (iCloud rule: Subject contains "[renovate]").
