# Tama contributions, ready for you to open

Two PRs that came out of actually running Tama on Monad testnet. Nothing is pushed or opened. Read them, then open whichever you want under your own account.

Target repo: `Bacon-labs/tama` (public, MIT in `Cargo.toml`, but no `LICENSE` file).

| # | What | Files | Patch |
|---|------|-------|-------|
| PR1 | Fix the ARM-Linux installer (solc 404 kills the install) plus an idempotent re-run | `installer/install.sh`, `site/public/install.sh` | `pr1-aarch64-installer.patch` |
| PR2 | New docs guide for verifying tama's Yul contracts on a block explorer | `site/src/pages/guides/verify.mdx` (new) plus nav/index | `pr2-verification-docs.patch` |
| opt | Issue asking them to add a LICENSE | n/a | `ISSUE-add-license.md` |

Full text in `pr1-aarch64-installer.md` and `pr2-verification-docs.md`. Standalone preview of the new doc in `docs-verifying-tama-contracts.md`.

Both patches apply clean against a fresh `main`. PR1 passes `sh -n`, `bash -n`, and `shellcheck`, and the fix is confirmed live on this box. The PR2 recipe was run end to end on Monad testnet.

One thing worth knowing about PR1: my first draft pulled solc from a third-party mirror because I assumed there was no ARM build. That was wrong, and a review pass caught it. The binary is on Solidity's official host the whole time, just under `linux-arm64` while the installer asked for `linux-aarch64`. The shipped patch is the one-line path fix on the official host, which is both correct and smaller.

## Opening one (you run these)

```sh
gh repo fork Bacon-labs/tama --clone && cd tama

# PR1
git checkout -b fix/aarch64-solc-installer
git apply /path/to/contrib/pr1-aarch64-installer.patch
git add -A && git commit -m "Fix linux-aarch64 solc download path on ARM Linux"
git push -u origin fix/aarch64-solc-installer
gh pr create --repo Bacon-labs/tama \
  --title "Fix linux-aarch64 solc download path that aborts the installer on ARM Linux" \
  --body-file /path/to/contrib/pr1-aarch64-installer.md

# PR2 (fresh branch off main)
git checkout main && git checkout -b docs/verify-contracts-on-explorer
git apply /path/to/contrib/pr2-verification-docs.patch
git add -A && git commit -m "Add guide for verifying contracts on a block explorer"
git push -u origin docs/verify-contracts-on-explorer
gh pr create --repo Bacon-labs/tama \
  --title "Add guide for verifying contracts on a block explorer" \
  --body-file /path/to/contrib/pr2-verification-docs.md
```

When you pass `--body-file`, paste just the "PR body" section of each `.md` and drop the surrounding review notes. Tell me if you'd rather I split out clean body-only files so you can pass them straight in.

Note on commit subjects: the repo uses plain capitalized imperative ("Fix release workflow module paths"), though `docs:`-prefixed ones have been merged too. I went with the plain form.
