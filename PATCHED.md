# Patched branch

This worktree holds the `patched` branch: `upstream/main` plus selected open
upstream PRs and local fixes. pi loads the extension directly from this
directory instead of the upstream package.

- Worktree: `~/Development/mrclrchtr/pi-claude-code-patched`
- Branch: `patched` (pushed to `origin/patched`)
- Base: always `upstream/main` (`earendil-works/pi-claude-code`)

```mermaid
flowchart TD
  A["upstream/main"] -->|"rebase"| B["patched"]
  C["upstream PR via pull/N/head"] -->|"cherry-pick -x"| B
  D["local commits"] --> B
  B -->|"push --force-with-lease"| E["origin/patched"]
  B -->|"local path"| F["pi loads the extension"]
```

## Applied changes

| Source | Commit subject | Status |
| --- | --- | --- |
| upstream PR #73 | fix: disable Claude Code's silent turn reminder in workers | open upstream |
| upstream PR #39 | fix: answer orphaned tool calls before replay | open upstream |
| upstream PR #41 | fix: cap request-wide cache breakpoints at four | open upstream |
| upstream PR #47 | fix: keep Pi's own image scale note when rebuilding user messages | open upstream |
| upstream PR #55 | fix: drop blank user text that Claude Code removes from its request | open upstream |
| upstream PR #69 | fix: default the output budget to the model's maxTokens | open upstream |
| upstream PR #26 | fix(relay): give each upstream address at least 5 s to connect | open upstream |
| upstream PR #58 | fix: send failed tool results as text so they line up with Claude Code's copy | open upstream |
| upstream PR #68 | fix: accept the images the CLI removes to fit its media limits (2 commits) | open upstream |
| upstream PR #32 | fix: accept a string-content first user message in rewriteInitialRequest | open upstream |
| upstream PR #57 | fix(replay): omit historical output config on fallback (2 commits) | open upstream |
| upstream PR #56 | fix: report a server error event in a 200 stream as retryable | open upstream |
| upstream PR #51 | fix: tag replayed assistant turns with their model (2 commits) | open upstream |
| losandes fork `4a64057` | fix: give models newer than Pi's catalog their predecessor's limits | fork-only, no upstream PR |
| upstream PR #66 | fix: add the per-message effort beta for forwarded system config | open upstream |
| upstream PR #74 | fix: disable Claude Code attachments so @tokens add no system notice | open upstream |
| upstream PR #75 | fix: start Claude Code in the session cwd instead of process.cwd() | open upstream |
| timmyjl12 fork `4d213d0` (Node 26 part) | test: run the suite on Node 26 with jiti | fork-only, no upstream PR |
| timmyjl12 fork `0ad5ed6` | fix: stop Claude Code children from overwriting Pi's terminal title | fork-only, no upstream PR |
| timmyjl12 fork `063b3a3` (supportsThinkingOff part, narrowed) | fix: use Claude Code's supportsThinkingOff for models Pi does not list | fork-only, no upstream PR |
| timmyjl12 fork `8d26edd` | fix: omit the thinking field for models that support neither mode | fork-only, no upstream PR |
| timmyjl12 fork `99acddd` | fix: run cache-warming replays on a one-shot process so the session's Claude process is kept | fork-only, no upstream PR |
| timmyjl12 fork `520ee62` (tool-call part) | fix: reject a tool call that is still open at message_stop | fork-only, no upstream PR |
| local | fix: keep discovered routes for models Pi restores from its store | no upstream PR yet |
| local | fix: close the session's warm Claude process on /reload | no upstream PR yet |
| local | fix: register restored models' Claude Code rows when Pi refreshes the provider | no upstream PR yet |
| local | fix: report Claude Code's one-hour prompt cache so Pi stops warming it every five minutes | no upstream PR yet |
| local | feat: show Claude plan usage in Pi's footer | no upstream PR yet |
| local | feat: show every plan window with bars, and in SuPi's session line | local only (SuPi-specific) |
| local | fix: send no cache breakpoints when Pi asks for cacheRetention none | no upstream PR yet |
| local | fix: give Claude Code Pi's context window so it stops refusing prompts locally | no upstream PR yet |
| local | fix: drop Claude Code's date reminder from the middle of the history | branch `fix/date-reminder`, linked from upstream issue #34 |
| local | feat: dump relay requests to PI_CLAUDE_CODE_DEBUG_DIR for cache-miss diagnosis | no upstream PR yet |
| local | fix: show the model Pi's tool names instead of Claude Code's MCP names | no upstream PR yet |
| BIGGASSS fork PR #4 `96fd974` | fix: skip (no content) assistant turns that Claude Code drops from requests (#30) | fork-only, upstream issue #30 |
| BIGGASSS fork PR #4 `b44707c` | fix: separate consecutive user messages merged into one native message (#63) | fork-only, upstream issue #63 |
| BIGGASSS fork PR #4 `e970c4a` | fix: remove the stdin error listener after each backpressured frame write (#62) | fork-only, upstream issue #62 |
| upstream PR #67 (via BIGGASSS fork) | fix: parse array/object tool arguments the model sent as JSON strings | open upstream |
| upstream PR #44 (via BIGGASSS fork) | fix: canonicalize tool name casing and let consumer errors in the relay surface as themselves | open upstream |
| BIGGASSS fork `424f358` | fix: stop Claude Code workers with SIGTERM before SIGKILL (#50) | fork-only, upstream issue #50 |

Update this table when you add or drop a change.

## Reviewed, not applied

Open upstream PRs that were checked and deliberately left out. Skip them in
the next review unless their head commit changed (`git fetch upstream
pull/<N>/head` and compare with the commit listed here).

| Upstream PR | Head | Reviewed | Reason |
| --- | --- | --- | --- |
| #76 cap replay requests at four cache breakpoints | `2397392` | 2026-12-10 | Covered by #41 (`capCacheBreakpoints`): the PR's 576-shape test stays at ≤ 4 markers on `patched`. Only marker placement differs (keeps one on the last user message), which is valid. |
| #78 accept a string first user message | `30c7009` | 2026-12-10 | Covered by #32. |
| #80 keep-alive upstream connections and pre-warmed tool workers | `4be5d95` | 2026-12-10 | ~360 lines of worker lifecycle code with race risks; conflicts with the one-shot warming replay, `/reload` close, and #26 in `turn-relay.ts`. No latency measurement. Reconsider only with numbers, ideally split. |
| #81 name the reset time when a plan limit rejects a turn | `ae41ebc` | 2026-12-10 | Only changes the error text; Pi's auto-retry ignores it and still backs off on "429". The footer already shows the reset. Better: a local fix that words a rejected plan limit as non-retryable (e.g. matching Pi's "quota exceeded" pattern). |
| #82 stop workers with SIGTERM | `11af8a7` | 2026-12-10 | Covered by BIGGASSS `424f358` (SIGTERM, 2 s grace, non-blocking `close()`). |
| #83 alias tool names Claude Code cannot accept | `1b4dd4d` | 2026-12-10 | Only needed for Pi tool names over 50 characters (currently none). Conflicts with the tool-name prefix fix and #44; the model would see hashed aliases. |
| #85 send error tool results with images as text | `54e307b` | 2026-12-10 | Covered by #58. |

Before adding an upstream PR, review its diff for security (dependencies,
network targets, process spawning, file and env access, hidden Unicode) and
cherry-pick the reviewed head commit, not a moving branch.

## Add an upstream PR

```bash
git fetch upstream pull/<N>/head:pr-<N>
git cherry-pick -x upstream/main..pr-<N>
```

`-x` records the source commit in the message. Resolve conflicts, then run
`git cherry-pick --continue`.

## Add a local change

Commit directly on `patched`. Keep each fix in its own commit so it can be
dropped or turned into an upstream PR later.

## Update to the latest upstream

```bash
git fetch upstream
git rebase upstream/main
```

Commits already merged upstream drop out automatically. If a PR was merged
in a modified form, the rebase may conflict; skip the commit with
`git rebase --skip` and remove it from the table.

## Verify and publish

```bash
npm ci
npm run check
mise exec node@24 -- npm test
git push --force-with-lease origin patched
```

The test script needs Node 24: Node 26 removed `--experimental-transform-types`,
and strip-only mode rejects the TypeScript parameter properties used in `src/`.

## Activate in pi

pi loads this directory directly, so restart pi (or run `/reload`) after any
change. No reinstall is needed.

Initial setup and rollback:

```bash
# use the worktree
pi remove https://github.com/earendil-works/pi-claude-code
pi install ~/Development/mrclrchtr/pi-claude-code-patched

# back to upstream
pi remove ~/Development/mrclrchtr/pi-claude-code-patched
pi install https://github.com/earendil-works/pi-claude-code
```

## Notes

- Do not check out `patched` in the main checkout while this worktree uses it.
- Run git commands for this branch inside this worktree.
