# knowledge-common (@andyfooblah/knowledge-common) — Project Journal

Append-only project journal (per the global policy in `~/.claude/CLAUDE.md`).

- Every entry starts with a UTC timestamp and a tag, newest at the bottom:
  `- 2026-10-17T04:42Z [decision] …`
- Tags: `[step]` `[decision]` `[friction]` `[learning]` `[surprise]` `[incident]` `[idea]` `[milestone]`.
- **Append-only.** Never edit or delete a past entry; to correct one, append a new entry naming the earlier one's timestamp.

> Established 2026-10-17 per the new journal policy. The "Reconstructed backfill"
> section was recreated from git history and session records; its timestamps are
> the relevant commit times (UTC) and are approximate for anything predating
> establishment.

A pure TypeScript npm library (no React, no Firebase init) providing Gemini
`FunctionDeclaration`s + implementations for shared knowledge tools (Maps,
Weather, Wikipedia RAG, Jokes, Date/Time). Every Gemini call goes through the
consumer-supplied `gemini` broker — the library never holds an API key.

---

## Reconstructed backfill (from git history + session records)

- 2026-05-09T22:48Z [milestone] Wikipedia filter robustness (1.0.1) — tolerate trailing junk after the JSON array.
- 2026-07-02T05:25Z [milestone] Wikipedia RAG: embedding-based ranking replaces the LLM relevance filter (1.1.0) — a latency win for the live tool-call path.
- 2026-07-09T18:59Z [milestone] Pre-publication cleanup (1.2.0, #7): LICENSE, doc accuracy, dep hygiene, hardening.
- 2026-07-10T17:08Z [milestone] Published to npmjs.org; `@google/genai` peer widened to `v1 || v2` (1.2.1, #8). Consumers (LegacyBot) now install it as a real versioned npm package rather than a `file:` symlink.
- 2026-08-30T02:53Z [decision] Public API-surface hygiene now that it ships on npm: removed `getKnowledgeConfig` from the public exports (1.3.0, #4) and made `sanitizeForPrompt` escape quotes JSON-safely (#5).
- 2026-09-01T21:22Z [friction] Tried to publish 1.3.0 by pushing a `v1.3.0` tag. The tag-triggered CI passed tests + build but the `npm publish` step failed with `ENEEDAUTH` — the repo's `NPM_TOKEN` secret was missing/expired, and local npm was not logged in. Could not self-resolve (publishing needs the owner's npm credential). Left the publish blocked.
- 2026-09-11T05:07Z [decision] 1.3.1 (`3c68efa`) resolved that friction and more: replaced the shut-down `gemini-3.1-flash-lite-preview` date/time model, made the model IDs configurable, and switched publishing to **OIDC trusted publishing on the GitHub `release: published` event** (and skip when the version is already on npm). OIDC removes the long-lived `NPM_TOKEN` from CI entirely — the earlier auth blocker no longer applies. npm is now at 1.3.1.

---

## Live journal

- 2026-10-17T04:42Z [milestone] Journal established per the new global policy; backfilled above from git history + session records.
- 2026-10-17T04:42Z [idea] nl2time integration (assessed, not yet implemented): reimplement `computeTimeDifference` / `computeTimeOffset` on top of the deterministic `nl2time` npm library (`parse`/`resolve`/`describe`, offline, browser-safe, MIT), keeping the existing LLM `normalizeDate` as a fallback for genuinely vague phrases ("when I was young"), and preserving the tool names / signatures / human-readable output strings so LegacyBot needs only a version bump. This removes 1–2 Gemini round-trips per date question and makes the arithmetic DST/leap-year correct. Note the shut-down-model fix that an earlier plan folded into this pass is already done (1.3.1). Authorized by the owner but superseded in priority by the journal task; pick back up from here.
- 2026-11-08T17:31Z [step] Turned on Dependabot alerts and security updates, and added a standard `.github/dependabot.yml`: weekly grouped minor/patch updates with a 5-day cooldown (14 days for majors); security updates open immediately. Part of the cross-repo dependency security program (AndyFooBlah/andy-private-docs#57).
- 2026-11-08T18:56Z [step] Dependency program phase 2 (AndyFooBlah/andy-private-docs#57): CI now runs on all PRs and on `workflow_dispatch`, also builds the library (`build:lib`), and ends with the shared deps-merge / deps-fix jobs (tier standard, no deploy). Added the deps-toolchain action and deps-fixer workflow. `GEMINI_API_KEY` stays unset in CI, so the live model check keeps skipping.
- 2026-11-08T20:17Z [incident] The shared `deps / merge` job failed outright when DEPENDABOT_ALERTS_TOKEN was rejected (401), blocking green Dependabot merges. Fix: the alert lookup now runs only in high-tier repos, and a rejected token means "routine". A failed merge now asks Dependabot to rebase, and repos without a deploy workflow re-run CI on the base branch after a merge. Part of AndyFooBlah/andy-private-docs#57.
- 2026-11-08T20:42Z [friction] deps-fixer's Claude step refused to run: the CI job that hands a red PR to the fixer dispatches it as github-actions[bot], and claude-code-action rejects bot actors unless they are listed in allowed_bots. Added allowed_bots: github-actions. Part of AndyFooBlah/andy-private-docs#57.
- 2026-11-08T22:41Z [friction] First real deps-fixer run (VoiceCommon#45): Claude's fix passed CI, but the PR had fallen behind main and could not merge. deps-fixer now merges the base branch into the PR before Claude starts, so the fix is tested against current main and the PR picks up main's newer workflows. Claude resolves any conflicts. Part of AndyFooBlah/andy-private-docs#57.
- 2026-11-08T22:58Z [friction] deps-fixer's daily sweep picked up green PRs that were waiting for owner review, because an old failed deps/merge check (the earlier bad-token 401) still showed in their checks. The sweep now skips PRs labelled needs-owner-review or deps-gave-up, and ignores failed deps/* jobs. Part of AndyFooBlah/andy-private-docs#57.
- 2026-11-09T14:23Z [step] deps-fixer: @eslint/js 10 requires eslint ^10 peer so npm ci failed with ERESOLVE; bumped eslint to ^10.0.0 and updated lockfile (PR #34).
- 2026-11-09T23:10Z [step] deps-fixer: added npm overrides upgrading @grpc/grpc-js to ^1.14.7 (via firebase) and minimatch to ^11.0.5 (eslint/typescript-eslint); type-check, tests, build:lib and eslint pass.
- 2026-11-16T01:08Z [step] deps-fixer.yml synced from the program template (andy-private-docs#57, audit Q-47). It fixes two faults that had failed the daily sweep in four other enrolled repos since 2026-11-09 and were latent here. (1) In a private repo the pick job's PR query (`gh pr list --json statusCheckRollup`) needs `checks: read` and `statuses: read` once an open PR has run CI; the pick job now has its own read-only token with those scopes. (2) A PR whose merge with main conflicts in package.json broke the toolchain setup before the attempt was counted, so it failed every day; the toolchain is now set up before the merge, and a fixer failure on one PR is labelled `deps-fixer-error`, counted as an attempt and no longer fails the run. The pick log now lists every open PR with its verdict and the alert counts.
- 2026-11-27T20:36Z [step] protobufjs 7.6.2 -> 7.6.6 in the lockfile for GHSA-f38q-mgvj-vph7 and GHSA-j3f2-48v5-ccww (moderate; fixed in 7.6.3 and 7.6.5), flagged by the twice-daily repo watch. Dev-only (via @google/genai and @grpc/proto-loader) and not in the published package, so no release. npm also re-synced the lockfile's root peer range for @google/genai to package.json's `^1.0.0 || ^2.0.0`: Dependabot #43 had written `^3.0.0` there without changing package.json.
- 2026-11-29T19:30Z [step] Dependency program (andy-private-docs#57): deps / merge no longer comments "@dependabot rebase" when a green PR conflicts with main. Dependabot refuses commands from github-actions[bot], and deps-fixer skipped green PRs, so such PRs sat forever (CarBot #80 and ten others). deps / merge now dispatches deps-fixer for a conflicting PR, and deps-fixer's sweep also picks green PRs that conflict: it merges main in, resolves the conflicts and re-runs CI (conflict runs capped at 3, separately from the 2 CI-fix attempts). Applied to each enrolled repo directly; the program template in andy-private-docs still needs the same change.
- 2026-11-29T19:36Z [step] Merged main into Dependabot PR #34 (@eslint/js 9.39.4 -> 10.0.1) to clear its conflict: kept main's package.json (eslint ^10.13.0 is already there) and lockfile, re-applied the @eslint/js bump with npm; type-check, tests (132), build:lib and eslint pass. It had sat green since 2026-11-09 because deps / merge asked Dependabot to rebase and Dependabot refuses that bot.
- 2026-12-02T11:59Z [step] deps-fixer: cross-spawn 7.0.6 -> 7.1.2 in the lockfile (GHSA-ghv9-86vm-4v8m, critical; transitive dev-only, within existing ^7.0.6 range). Type-check, tests (132) and build:lib pass.
- 2026-12-30T07:08Z [decision] Owner, 2026-12-29 (audit Q-89): "We should remove Gemini 2.x and 3.x everywhere except where we explicitly want to test a less capable model." 1.4.0 moves `DEFAULT_MODELS.dateTime` from `gemini-3.5-flash-lite` to `gemini-helium` and sends `thinkingLevel: LOW` on both date/time calls (#55). Live check on the Gemini API (the API the consumer brokers call): helium answered the same JSON at MINIMAL/LOW/default; default HIGH spent ~1,100 thought tokens and 4.8 s, LOW ~280 and 2 s. Kept `gemini-embedding-001` (not a Flash/Pro model; swapping it changes the Wikipedia cache vector space) and the retired-id test.
- 2026-12-30T07:11Z [surprise] 1.3.2 (`8635906`) was never published: since 1.3.1 publish.yml runs only on a GitHub Release, but CLAUDE.md still said "push a v* tag", so the 1.3.2 bump sat unreleased and npm stayed at 1.3.1. 1.4.0 (`ffcae73`) shipped via `gh release create v1.4.0` (publish run 52700469848, provenance signed); registry `latest` = 1.4.0 and it includes the 1.3.2 peer-range fix. CLAUDE.md publishing section corrected.
