# PR2 - Add guide for verifying contracts on a block explorer

> Draft for review. Nothing pushed. Patch: `contrib/pr2-verification-docs.patch`. Standalone preview of the new page: `contrib/docs-verifying-tama-contracts.md`.

```
title:  Add guide for verifying contracts on a block explorer
branch: docs/verify-contracts-on-explorer
commit: Add guide for verifying contracts on a block explorer
```

## PR body

I deployed a tama contract to Monad testnet and went to verify it on the explorer. tama contracts compile through Yul, and that turns out to matter a lot: monadscan (Etherscan) can't verify Yul at all, while Sourcify can. It took digging to find what actually works, so this adds a guide.

It also untangles two things people both call "verify" and then talk past each other about. One is the Lean proof, which is what actually makes a tama contract trustworthy. The other is the explorer badge, which only tells you the published source matches the deployed bytecode. The docs didn't separate the two, so the guide opens with the difference.

What the page covers:

- the proof versus the badge, and why the proof is the stronger thing to point an auditor at
- how a third party reproduces the proof without trusting you, by rebuilding with `tama build` + `tama audit` and diffing against `artifacts/bytecode/<Name>.runtime.bin` byte for byte
- where each Monad verifier stands: monadscan (Etherscan) has no Yul code format, Sourcify added Yul support in early 2026, monadvision runs an older Sourcify build that still rejects it
- a working Sourcify v2 recipe for the Yul standard-JSON, with the full `compilerVersion` and `<file>:<object>` `contractIdentifier`
- a warning that an Etherscan submit hands back a GUID before it compiles, so a submit response is not a verification

### What I actually ran

I verified ERC20Lite at `0x33bA3Ac847E0E30108Cb8eAD018b7ec1fB2d3678` (chain `10143`) on the public `sourcify.dev` server: `match` with `language: Yul`. I also confirmed monadscan rejects the same Yul input (`checkverifystatus` returns "Unable to locate ContractName") and that monadvision's Sourcify host returns `unsupported_language` on its current build. So the badge is live on Sourcify today and will show on monadvision once that host upgrades.

### Where it goes

New page at `site/src/pages/guides/verify.mdx`, route `/guides/verify`, with the same front-matter and voice as the sibling guides. I wired it into the guides nav (`site/src/lib/nav.ts`) and the guides index grid (`site/src/pages/guides/index.astro`). `README.md` doesn't need a change and there's no SUMMARY or mkdocs to update.

`Cargo.toml` says MIT and the site footer says MIT, so I'm offering this under MIT too.
