# Move dataproofs-dotnet to the OpaqAI organization

Status: **transferred 2026-12-26 on the owner's go-ahead; PR #110 open.** Left: the PR's CI, review and merge, and the
owner's nuget.org steps (section 2) before the 3.0.0 tag.

## Intent

The owner asked on 2026-12-26 to change the GitHub ownership of this repository from `moisesja` to `OpaqAI` before
3.0.0 is released. `net-cid` (2026-12-10) and `crypto-dotnet` (2026-12-14) moved the same way, and this plan follows
their recorded steps and lessons.

Package IDs, namespaces, public API, license, authors and copyright do not change.

## Why before 3.0.0

- A published package keeps its repository URL for good. 3.0.0 should carry the new one, including the two
  documentation URLs that the experimental-feature diagnostics compile into `DataProofsDotnet.Rdfc`.
- Publishing depends on the owner. After the move, the GitHub sign-in token names `OpaqAI`, so the nuget.org policy for
  `moisesja/dataproofs-dotnet` is not expected to match, and the publish job would stop at the NuGet login.
- Signed out, an old issue link returns 404 after a move (checked on `moisesja/crypto-dotnet/issues/2`). The repository
  root, pull request, release, file and security-advisory links redirect. The CHANGELOG's issue links need rewriting.

## Facts checked (2026-12-26)

- The owner is an active admin of `OpaqAI`, and `OpaqAI/dataproofs-dotnet` does not exist.
- No open pull requests, webhooks, deploy keys, Actions secrets or Actions variables. 3 open issues.
- `OpaqAI` allows all actions, and its default workflow token is read-only, as here.
- `nuget-release`: reviewer `moisesja`, admin bypass off. Ruleset 25966034: 12 required checks, bypass for the
  repository admin role.
- Private vulnerability reporting, secret scanning and push protection are on. The two earlier moves turned the last
  two off.
- `OpaqAI` has a second admin, who becomes an admin of this repository. That account can then change the release
  environment and the ruleset, bypass the ruleset, and read private vulnerability reports and advisories.
- All six packages are owned on nuget.org by `moisesja` only. `NetCid` and `NetCrypto` are owned by `moisesja` and
  `OpaqAI`.
- `chore/release-3.0.0` has three commits that exist only in the local clone. It is not pushed and is two commits
  behind `main`.

## Decisions

- D1. GitHub transfer, keeping the name `dataproofs-dotnet`. Same as the two earlier moves.
- D2. nuget.org follows the earlier moves by default: `OpaqAI` becomes a co-owner, `moisesja` stays an owner, and
  `OpaqAI` owns the publishing policy. `publish.yml` keeps `user: moisesja` and `--owner moisesja`, which are nuget.org
  names, not GitHub ones.
- D3. The URL changes go in their own pull request, before the 3.0.0 preparation pull request.
- D4. Links to repositories that have not moved (`credentials-dotnet`, `zcap-dotnet`, `didcomm-dotnet`, `net-did`) stay
  as they are. Old plans under `tasks/` are historical records and stay as they are.

## Steps

### 1. Transfer (needs the owner's go-ahead)
- [x] Snapshot the repository settings.
- [x] Wait for the running CI job on `main` to finish.
- [x] Transfer to `OpaqAI`.
- [x] Take the snapshot again and compare. Restore anything the move switched off, to its value before the move.
- [x] Confirm that `nuget-release` still has its reviewer with admin bypass off, and that the ruleset still has its 12
      checks and its bypass.
- [x] Point the local `origin` at the new address. The worktrees share it.
- Never create a `moisesja/dataproofs-dotnet` repository or fork again. That deletes the redirects.

### 2. nuget.org (only the owner can sign in)
- [ ] Add `OpaqAI` as a co-owner of the six `DataProofsDotnet.*` packages, and accept the request.
- [ ] Create a Trusted Publishing policy owned by `OpaqAI`: repository owner `OpaqAI`, repository `dataproofs-dotnet`,
      workflow `publish.yml`, environment `nuget-release`, new versions of existing packages only, pattern
      `DataProofsDotnet.*`.
- [ ] Delete the old policy for `moisesja/dataproofs-dotnet`.

### 3. Pull request in the new home
- [x] `Directory.Build.props`, `HolderBindingExperiment.cs`, `NOTICE`, `README.md`, `CONTRIBUTING.md`, `SECURITY.md`,
      `CHANGELOG.md`, `dataproofs-prd.md`: this repository's URLs.
- [x] `RELEASING.md`: URLs, the policy description, and who can change or bypass the release controls after the move.
- [x] `publish.yml`: comments only.
- [x] The three skills under `.claude/skills` that call `gh api repos/moisesja/dataproofs-dotnet`.
- [x] A CHANGELOG note about the move, and the README sponsorship line the two earlier repositories carry.
- [x] Verify: build, tests and gates; the packed nuspecs and SourceLink show the new address; no reference to the old
      address remains outside `tasks/` except the "moved from" note. Then the adversarial pass and the claim audit.

### 4. Back to 3.0.0
- [x] Bring `chore/release-3.0.0` up to date with `main`, rewrite the links it adds, and push it to the new home. It
      now contains PR #110's commits, so it goes in after that PR. Merge again if review changes #110.
- [ ] Before the tag: the owner confirms the nuget.org steps are done.

### Later, not in this change
- Update the links in the repositories that point here (`credentials-dotnet`, `crypto-dotnet`, `didcomm-dotnet`,
  `net-did`, `net-wallet-sdk`, `opaqai-wallet-platform`, `personal-data-store`, `zcap-dotnet`).

## Rollback

An `OpaqAI` admin can transfer the repository back. Adding a nuget.org co-owner can be undone. If the new policy is
wrong, the publish job stops at the NuGet login and publishes nothing.

## Review

- **Settings after the move**, compared with the snapshot: the move dropped the only bypass actor of ruleset 25966034
  (the repository admin role). Restored the same day. Secret scanning and push protection stayed on this time. The
  environment, private vulnerability reporting, Actions settings, workflows, tags and branches are unchanged. The
  repository now has two admins.
- **Pull request #110:** commits 73ad2bf (addresses) and 457373c (review fixes, no code or build files).
- **Verification at 73ad2bf** (macOS, Release): 0 warnings; 7,101 tests passed, 0 failed, 0 skipped; `ac-6`, `ac-7` and
  `ac-9` pass; 16 samples exit 0; six packed packages name the new address in the nuspec and SourceLink. `ac-1` interop,
  `ac-10` and `ac-12` were left to CI.
- **Independent check of the wording:** no P1, three P2, four P3. I checked each one, and all were fixed in 457373c
  except the old "all five packages" counts:
  - the approval gate depends on the policy's `environment` field, which nuget.org makes optional;
  - members of an organization that owns a package on nuget.org can publish it without this workflow;
  - `ac-11` checks five of the six packages (not `Legacy`) and only for `moisesja`;
  - a dated PRD correction had its quoted command rewritten (restored), and three sentences were imprecise.
- **3.0.0 branch:** 13 address-only conflicts, resolved by keeping its text and applying the new address. A script
  compared the result with the migration's own changes and found no others. It builds with 0 warnings.
- **Follow-up, not in this change:** add `DataProofsDotnet.Legacy` to the `ac-11` gate, and correct the "all five
  packages" text.
