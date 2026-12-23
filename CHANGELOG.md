# Changelog

All notable changes to Nool are documented in this file.

## [Unreleased]

## [8.1.1] - 2026-12-23

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v8.1.1

### Added
- **See what would have been caught.** `nool backtest` reads any Git repository's history, finds the changes that were later corrected, and shows which of them your policies, an AI reviewer or a command would have stopped, what else they would have stopped, and the cost.
- **Nool's checks without adopting Nool.** `nool check --base origin/main` judges any branch or pull request by the policies on the branch it merges into, and by an AI reviewer if you name one. It exits 1 when the change is stopped and 2 when it could not be checked.
- **Policy checks on every pull request.** With the GitHub App, a pull request that wasn't made through Nool gets a `Nool policies` check, judged by the policies on your default branch.
- **Decisions that know when they've expired.** Record what a change assumes with `nool assume "<statement>"` and tie changes to it with `nool propose --relies-on <id>`. When it turns out false, `nool assume refute <id> --because "<reason>"` lists every landed change that relied on it.
- **Autonomy earned from outcomes.** `nool autonomy report` shows which changes rarely needed a fix later in your own history, and `nool autonomy check --base origin/main` says whether a pull request is one of them. It is advice: it does not replace a required approval.
- **Go back after an upgrade.** `nool upgrade` keeps the version it replaces, and `nool upgrade --restore` returns to it. This starts with the first upgrade you run from 8.1.1.
- **Read tickets without importing them.** `nool task ticket show` and `nool task ticket list` read Jira, GitHub and Linear (Team and Enterprise).
- **Share proof of one change.** `nool evidence export <change> --format dsse` writes a signed record that anyone can check with `nool verify-bundle`, without your repository. Leave out file paths or keys with `--omit`. To check one later, or with another version of Nool, add `--archived`.
- **Set the name you go by.** `nool admin team name --set "<name>"` stays on your machine until you add `--share`.
- **Reads that change nothing.** `nool debug blast-radius --no-catch-up` and `nool query context --no-fetch` answer from what is on your machine, and say when the answer is incomplete.
- `nool bug link <bug> --fix <change> --repo <repository>` closes a bug that was fixed in another repository, and `nool bug show --json` says where and how long it took.
- `nool status --json` reports your version, your licence and what happens when it ends. `--check-latest` also looks up the newest release, and is the only part that uses the network.
- `nool hooks mcp --agent codex` registers Nool's MCP server with Codex. Agents can read approval requests through it, but it has no way to decide one.
- `nool try new --nodes` and `nool announce intent --target-nodes` take several paths after one flag.
- `nool lease list` shows active leases, and `nool lease renew <id>` extends one you hold, in every edition.
- `nool land list` and `nool land show` look back at past landings.
- `nool findings --no-count` browses findings without affecting how they are ranked.

### Changed
- **Usage analytics are off until you say yes.** Nool asks once, at a terminal, and never in CI or when `DO_NOT_TRACK` is set. Events go to PostHog in the EU. If you never answered under the old default, nothing is sent. `nool telemetry forget` removes your install id and shows how to have its data deleted.
- **Rating Nool takes one number.** With analytics on, Nool asks at most every 14 days and only at a terminal. Press Enter to skip.
- **Approvals need a declared approver.** With no approvers declared, no key counts as one; before, any key did. **Upgrading:** declare your approvers, or set `[attestation] trust_any = true` to keep the old behaviour.
- **A policy is never skipped silently.** A landing is refused when your edition's policy limit would leave out any of the project's policies, or when two rules share an id. **Upgrading:** remove or merge rules until you are within the limit, or move to an edition that covers them.
- **A change is tied to a task only when you say so.** With several tasks in progress, name the one it belongs to. **Upgrading:** add `--task <id>` to `nool propose` where your tools relied on the old guess.
- **`-s` always means `--solidify`.** **Upgrading:** use `-v <severity>` instead of `-s` with `nool bug report`, and `--next <step>` instead of `-s` with `nool thread handoff`. The old form stops with an error.
- **`nool playbook cost` says unknown when it can't price a step**, instead of $0. **Upgrading:** `usd_per_run` and `usd_per_day` can be `null` in `--json`; check `cost_unknown` first.
- A refused landing names the rule that refused it, and a landing whose AI reviewer gave no verdict says so and why.
- A reviewer that runs on Codex uses the model you configured.
- **`nool code`:** a goal can't finish with undone plan steps or a failing check, and unrelated repository state no longer blocks it. `continue` resumes your last session, and a spent budget waits for you.

### Fixed
- `nool code` uses the model helpers installed with it. An older copy found first on your `PATH` could send requests without your API key.
- Several `nool` commands running at once can no longer leave your licence in a state where every command is refused.
- A landing is checked again when a change landed at the same time removed a file it depends on.
- `nool hooks uninstall` removes exactly what Nool added and keeps your own settings.
- A reused justification is marked as reused, and only reused for a related change.
- A removed acceptance criterion's id is never given to a new one.
- Approval links work for repository names with special characters.
- The background daemon no longer keeps its caller's terminal or pipe open.

### Security
- **Nobody can make themselves an issuer.** Under declared governance, a change is judged by the trusted keys that were in force before it, not by the edited `nool.toml`.
- **Every upgrade is checked before it is installed.** `nool upgrade` refuses a release that isn't signed by Nool, in every edition. `--skip-verify` now skips only the version check. This starts with the first upgrade you run from 8.1.1.
- **Dependencies with known vulnerabilities are upgraded**, including the engine that runs your policies. Policies you have already built keep working.
- **macOS:** commands an agent runs can no longer read your API keys from Nool's own processes.
- A pulled change can't use a far-future timestamp to win later merges.

## [8.1.0] - 2026-12-15

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v8.1.0

### Added
- **Policy registries.** Keep your organisation's required rules in one Git repository and require them in every project of a workspace. A change is refused when a required rule is missing, edited or out of date, and the refusal names the rule. Manage them with `nool policy registry add|list|sync|check|update`. `nool audit verify` shows which rule version judged each change, and `nool doctor` flags projects that have fallen behind.
- **End-to-end hub mode.** `NOOL_HUB_END_TO_END=1` runs a self-hosted hub that never sees your content: topics are encrypted on your team's machines, what an agent plans to change stays there, and routes that would read or run work are refused. To require this from the repository side, set `[bus.topics] encryption = "required"` in `nool.toml`.

### Changed
- **Upgrade one machine at a time.** 8.1.0 reads a new, tamper-resistant change ID format but keeps writing the one 8.0.x understands, so 8.0.6 and 8.1.0 push to and pull from each other.
- `nool task finish` on a task with no acceptance criteria tells you how to add them.
- `nool try` worktrees start with a warm build cache more often, and keep it after a landing.

### Security
- **Agents can't grant themselves authority.** In `nool code`, a `nool` command that would trust the session's own extensions, sign as you, change permissions or handle credentials is refused. Commands that land, push or upgrade always ask, and commands that run code ask, then run sandboxed.
- **Agents can't approve their own requests.** Sandboxed commands can no longer reach the session's control channel.
- **Agent configuration files need your approval.** Changes to `.claude/`, `.mcp.json`, `.codex/`, `.cursor/`, `.gemini/`, `.opencode/` and similar files ask a person in every mode, including full-auto.
- **More secrets are out of an agent's reach.** Sandboxed commands can't read keychains, GitHub, npm, PyPI or Cargo tokens, coding-agent logins, shell history, password stores or browser profiles.
- **A cloned repository can't redirect your credentials.** Hub tokens go only to hubs you trust, over HTTPS. **Upgrading:** for a self-hosted hub, run `nool login --hub <url>` once (in CI, set `NOOL_HUB_URL`); `hub_token_env` must name a `NOOL_` variable; move a `[billing] hub_url` from `nool.toml` to `~/.nool/config.toml`.
- **A cloned repository can only tighten a fleet's sandbox** until you run `nool fleet trust-sandbox`. **Upgrading:** run it once where fleets need network access or write outside their run folder.
- **Remote and branch names can't be used to inject Git options**, and auto-push remotes named in `nool.toml` need your trust.
- **Everything you pull is checked.** Changes from a remote, including those arriving through plain Git and history imports, pass the same checks as local ones, and `nool pull` refuses commits that write unexpected files into `.nool/`.
- **Approvals can't lower their own bar.** A request needs at least what your configuration requires, and a decision counts only for the request it answers.
- **`nool code acp` denies a permission prompt** unless the client picks one of the allow options it was offered.
- **File paths are checked the same way on every platform**, and a change can no longer write outside the checkout.
- **A malformed change can't crash `nool pull`** or exhaust its memory.
- **Secret scanning catches more key and token formats**, and a stray invalid byte no longer hides a file from it.
- **Self-hosted hubs:**
  - The hub refuses to start with a placeholder or short operator token. **Upgrading:** set `NOOL_HUB_BEARER` to at least 32 random characters (`openssl rand -hex 32`).
  - With NATS, each connection gets only its own repository's topics and its own reply inbox. **Upgrading:** set `NOOL_HUB_NATS_CALLOUT_REPO_IDS` first.
  - Licence sign-in codes are rate-limited and can't be guessed in parallel.
  - Replicated repositories whose Nool files are symlinks are refused, and the hub's own secrets no longer reach the commands it runs.

### Fixed
- `git merge` works with Nool's merge driver when `nool` is installed under a path with spaces or quotes.
- `nool push` recovers when another writer's history has moved on, instead of stopping.
- Task handoffs work in repositories that use the newer Git layout.
- `nool init` in a fresh clone no longer adds a change of its own to your next push.
- An idle `nool console` uses far less memory: under 80 MB instead of up to 600 MB on a large repository.
- An interrupted landing no longer leaves a record that `nool doctor` reports as tampering.

## [8.0.6] - 2026-12-04

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v8.0.6

### Added
- **Connectors: a ticket tracker your agents can read, and write to only with your approval.** A connector is a plugin with a `nool-connector.json` that maps a vendor's remote MCP server to five capabilities: `list`, `get`, `search`, `comment` and `transition`. `nool code connector list|check|pin|login|call` reviews, pins and signs in to one, and runs its reads. A pin in `~/.nool/connectors.lock`, signed with this machine's key, records the manifest, the server and every mapped tool's definition; any later change blocks the connector until it is pinned again. A read is used only when the vendor marks its tool read-only, unless you vouch for it with `pin --allow-unannotated`.
- **Connector writes are planned, then approved by digest.** `nool code connector plan <name> comment|transition --arg id=<item> ...` stores the exact call without sending it. `nool code connector apply <digest>` sends that plan once. A write needs the workspace allowlist (`[workspace.policy.connectors.<name>]` with `writes`) and your own rule in `~/.nool/code.toml`, where a deny wins. In a `nool code` session, an apply asks a person in every mode, `full-auto` included, and shows the plan it will send. A chained, wildcarded or ambiguous apply line is refused, and every attempt is recorded in `~/.nool/connectors/audit.jsonl`.
- **A Linear connector** ships in `connectors/linear/`. It maps to tools read from Linear's live server, and its writes can only add a comment to an issue or change an issue's status. `nool code connector login <name> --token-stdin` stores a personal API key, piped in, for vendors that accept one in place of the browser sign-in. It is kept in the OS credential store and sent only to that connector's server.
- **`nool task create --external-id <platform>:<scope>:<key>`** (with `--solidify`) returns the live task that already carries the item instead of creating a duplicate, so importing the same ticket twice makes one task. Tasks tagged `okr:key-result` are left out of task selection.
- **`nool code mcp tools <server> [--json]`** lists every tool a server offers, across all pages, with its own hints (`readOnlyHint` and the rest) and a hash of each definition. Tool calls get their own timeout, separate from the server's start-up timeout.
- **An operator profile for `nool code acp`** (`--profile operator`), for a chat assistant that should be no more powerful than the person using it. It is offered read tools and `propose_action` only: no shell, file edit, MCP, connector or fleet tool. Each proposal reaches the client as a `_nool/action_proposed` notification for a person to approve, and it never approves a permission request on the person's behalf.
- **Sealed topics are end-to-end encrypted (MLS, RFC 9420).** `nool topic`, `nool code` sessions and the MCP topic tools seal and open messages on the client, and the hub relays only ciphertext.
- `nool approval list|show --json` carry an emergency change's `emergency_reason`.

### Changed
- **Results from MCP tools, resources and prompts reach the model framed as untrusted content**, so a ticket or page cannot give an agent instructions.
- `[try] max_worktrees` defaults to 10 (was 6).
- The judge's diff names the `Cargo.lock` package each hunk belongs to.
- **`nool code`'s macOS desktop tools are off by default.** `app_list`, `app_open`, `mouse_action`, `keyboard_action`, `screen_capture` and `screen_read` are offered only with `[code] desktop_tools = true` in your own `~/.nool/code.toml`; a repository's `nool.toml` cannot turn them on.

### Security
- `nool code`'s desktop tools pass the model's arguments to AppleScript and Swift as data instead of writing them into the script's source, accept only known mouse actions, show the full arguments in the approval prompt, and keep screenshots in the session's spill directory.

### Fixed
- A long landing no longer loses its admission lease: propose and the seal renew it while they validate.

## [8.0.5] - 2026-12-02

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v8.0.5

### Added
- **Parallel and batched landing validation.** Disjoint landings from one checkout can validate in isolated lanes, while compatible queued candidates share an integrity run and bisect on failure. Package-level overlap keeps builds of the same crate serial; `[landing] parallel_lanes = false` disables lanes.
- **Adaptive landing timeouts and optional post-seal validation.** Integrity and ghost-run timeouts use recent-run percentiles with cold-rebuild headroom. Opt-in `[reification] fast_landing` seals after the integrity check and selected fast tests, then records full-run evidence after the seal; `[reification] mutation_probe_after_seal` similarly moves the mutation probe off the landing slot.
- **MCP over HTTP.** `nool mcp --http` serves the MCP protocol at `POST /mcp` and paginated DAG views at `GET /mcp/v1/dag`.
- **Console and workspace projection improvements.** The console derives one project at a time and releases its memory before moving on. Workspace status resolves knot content through recorded commits and bounds each project's doctor at 60 seconds.
- **OpenCode gets the active guard, not just a passive logger.** `nool hooks install --agent opencode` (and `nool init` in a repository where OpenCode is in use) now writes `.opencode/plugins/nool.js` — a V2 plugin module — or `~/.config/opencode/plugins/nool.js` with `--global`. It forwards OpenCode's hook points to `nool hooks dispatch <Event>`, the same command the Claude Code and Codex guards register, with the same payloads and answers: `SessionStart`'s banner (golden path, status, leases, recalled findings) as a system part of every model request, `UserPromptSubmit`'s recalled findings and unread agent messages the same way, `PreToolUse` denials (raw git history verbs, pre-tool policy, emergency messages) as a refused tool call, and `Stop`'s unlanded-work nudge as one queued prompt per turn. Fail-open, as every Nool hook is; `nool hooks uninstall --agent opencode` removes only the module Nool wrote. A plain `nool hooks install` (no `--agent`) now writes the OpenCode module too, alongside the Claude Code and Codex entries; it never replaces a `nool.js` Nool did not write. Checked against OpenCode v2.4.0.
- **A linked Jira issue can carry the task's state as an issue property.** With `[integrations] jira_issue_property = true`, every lifecycle state of a task linked to a Jira issue is also written to the issue as the `nool.task` property: the state, the task and sealing knot ids, the seal time and, on Finish and VerifyDone, the criteria counts and attributed spend. The Nool Jira app's issue panel reads it. Off by default, independent of `push_back_comments`, and best-effort: a failed write only warns.

### Changed
- **Cloud fleet pools need no outbound network to reach the model.** A cloud pool's children (`--pool daytona`, `modal`, `kubernetes`, `external`) now send their model calls back over the connection the coordinator already holds to each child's session server (`,model=inbound`, the new default when `NOOL_GATEWAY_URL` is unset). A Daytona account that lets sandboxes reach only listed hosts blocked the Cloudflare quick tunnel the default used to be, so its children failed before any model call. `,model=tunnel`, `,model=hub` and `,model=url:<url>` work as before; `cloudflared` is needed only for `model=tunnel`, and a `kubernetes` pool no longer has to name a route.
- **Hub-hosted remote-pool fleets.** Approved remote pools can be coordinated by the hub, with exact-spec browser confirmation and a Mill JSON CLI contract for fleet creation and management.
- **Judge pre-flight is bounded and non-duplicative.** The Claude judge makes one tool-less model turn, respects its deadline, and is not asked to deny a change because code it cannot see might not compile.
- **Findings age with their subjects.** A finding is marked as potentially outdated when the file or entity it names changes, not only when it disappears; `nool findings --stale` lists those findings.
- **Smaller integration-test builds.** Nool CLI's integration tests are linked into eight test binaries, reducing landing build and link time.

### Fixed
- A seal's stale-region check now includes the dependencies of dependents, matching parallel-landing admission. A change to one of those dependencies forces re-validation instead of reusing a verdict that did not include it.
- A timed-out judge is recorded as timed out rather than treated as Ask. Driver timeouts kill their descendants, and landing lock tests tolerate descriptor inheritance during concurrent test execution.
- Landing lanes seed files safely from a live checkout, respect isolation and build-configuration constraints, charge cold-build disk needs, and keep mutation-probe journals separate per process. A failed lane keeps its queue position and region.
- Task and approval sidecars work with format-2 repositories: approval requests carry candidate files, task references resolve for handoffs, and `nool log` lists task and bug sidecar knots.
- Git-based coordination discovers claims from other checkouts before granting a lease, and `discover conflicts` applies the configured branch policy. Scope values cannot smuggle extra paths through whitespace joining.
- `nool sync <url>` handles an empty remote and configures it; auto-push reports when an unreadable working `nool.toml` caused it to be skipped.
- Fleet tasks whose dependencies never ran remain blocked instead of being cancelled, so a rerun includes both. Fleet code applies each builder's per-run budget, and a restore within the same process cannot reuse an obsolete generation.
- Miscellaneous CLI fixes cover `try` staging, promotion and conflict markers, task cancellation reasons, `bug update --introduced-by`, plan replay validation, workspace goal handling, Helm and air-gapped deployment pins, and safe HTML escaping in history visualization.
- The `PreCompact` and `PostCompact` hooks failed Claude Code's validation on every compaction: they answered with a `hookSpecificOutput.hookEventName` Claude Code does not accept for those events. They now print the banner as plain text; Claude Code re-sends it through `SessionStart` (source `compact`), and `nool code` still takes it as context.
- The Stop hook asked a session to land a file its subagent was still writing. `SubagentStart`/`SubagentStop` (run `nool hooks install` again to register the latter) now mark the subagents running, and Stop checks uncommitted files only once they have finished.
- `nool debug blame <path>` (as the `nool code` prompts and tools tell agents to run it) was refused: blame took no path. With one it lists the knots that changed the file, newest first, with their intents.
- `nool task show` needed `--id`; it now takes the id as an argument too.
- `nool task cancel` takes several ids, and running it again for a task whose cancel is already staged reuses that candidate instead of queueing a duplicate.
- `nool task list --stale` lists the tasks left In Review (which hold their scope and stop a fleet from running work that touches it), with the command that closes each; a fleet child parked on a lease past `max_park_secs` points to it.
- `nool visualize` failed without a terminal; it now writes the HTML report instead.
- A `limit` criterion given a number (`limit:… :: 200`) was taken as a file named `200`. It is refused with what a limit is: the files the change may touch. The `--criterion` help says so, and a criterion refused for a manual check now quotes its text and says how to fix it, since Nool numbers criteria itself.
- Every fleet child on a sandbox pool (`local-process`, `daytona`, `modal`, `kubernetes`, `external`) failed at start with "task … cannot be bound: Task not found" in a format-2 repository: the clone a child starts from carried the branch but not the writers' chains its task rides. The clone now carries them.
- A fleet's `cloudflared` quick tunnel kept running after the coordinator exited with a failure, on a signal, or was killed. It now stops whenever the coordinator ends.

## [8.0.4] - 2026-11-30

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v8.0.4

### Added
- **Sequential release builds for multi-target cross-compilation.** When building release binaries for multiple targets (aarch64-apple-darwin, x86_64-apple-darwin, x86_64-unknown-linux-gnu, Windows), sequential builds are faster than parallel. Parallel builds cause CPU contention, memory pressure, I/O bottlenecks, and reduced sccache hit rates. A sequential approach takes ~15-20 minutes per target vs. 2+ hours for parallel builds.

### Fixed
- **Complete version bump in Cargo.toml files.** The 8.0.3 release updated version.txt but missed the individual Cargo.toml version bumps, causing a mismatch between the released binary version (8.0.3) and repository state (8.0.2 in Cargo.toml files).

## [8.0.2] - 2026-11-23

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v8.0.2

### Added
- **ARAM WASM policy ABI extensions.** Four new host capabilities, all purely additive — existing `.wasm` policy binaries are unaffected. Policies can now read line-add/delete counts and a deletion flag from the diff (previously only raw new-content bytes were available); read the intent title, `--why` rationale, thread and breaking-change flag (previously only an opaque hash); emit non-blocking advisory warnings without returning Deny; and correctly identify the Doctor stage as distinct from the pre-solidify seal.
- **Language plugin `wasm_plugin` and `override_ast`.** `[[languages]]` entries in `nool.toml` now accept `wasm_plugin = "path/to/plugin.wasm"` to reference a WASM plugin directly, without requiring it to live under `plugins/`. `override_ast = true` lets a WASM plugin supply AST and validation for a built-in language while the built-in adapter continues to compute NodeIDs, preserving NodeID stability. Nool now warns when a `[[languages]]` entry silently shadows a built-in adapter.

### Changed
- **Landing queue disk floor.** `min_free_gb` for the incremental landing queue is lowered from 8 to 4. The original estimate was based on cold builds; incremental builds on a warm cache use well under 2 GB of additional disk.

### Fixed
- `propose --hunks` applied hunks onto the file as it existed at propose time, silently reverting concurrent changes to the same file that landed in between. The seal now refuses if the base content has drifted and the agent must re-propose.
- A multi-language bundle chose a deleted file as the validation primary, running only the wrong language's driver and sealing the change as "Unchecked". Deleted files are no longer eligible as primary; the dominant language by file count wins when the primary is otherwise ambiguous.
- A bundle containing `Cargo.toml` alongside non-Rust files now always uses the project-level isolated worktree check, regardless of which language the primary heuristic chose.
- `nool try promote` re-validation could select tests from a crate that wasn't part of the original scope when main had landed new test files in that crate in between.
- Multi-document YAML files all received the same NodeID, causing unrelated streams to collide and document reordering to go undetected.
- Embedded C/C++ integrity checks ignored `compile_commands.json` and fell back to a plain `clang -fsyntax-only` invocation, omitting cross-compiler paths and include flags. The check now reads the changed file's entry from `compile_commands.json` and uses its actual compiler and flags.
- `nool validate <id>` reported a knot validated but left its deferred state unsettled; `nool task finish --landed-knot` then refused with "awaiting deferred validation".
- A plain `nool solidify` dropped a candidate awaiting approval, orphaning the approval already given and forcing a new approval request on the next propose.
- The Stop hook demanded a session re-propose files whose changes had already landed, incorrectly comparing the session's edits against another session's uncommitted work.
- Generated acceptance-criteria checks used `python` instead of `python3`, causing Python goals to fail on every machine that has only `python3` on `PATH`.
- After a plan step landed mid-session, `goal_complete`'s checkpoint step failed forever with "No Git worktree changes found". A checkpoint with nothing new since the last landed step now passes.
- Attestation knots were occasionally miscounted by `nool status` and listed by `nool log` as changes rather than annotations. Affected ledgers are repaired on first open.
- `nool admin plugin install` could not land the installed WASM binary in the same knot as its manifest because installed policy binaries were git-ignored.

### Docs
- Embedded C reification constraints documented: `compile_commands.json` lookup behaviour, cross-compiler pass-through, and known limitations for in-source CMake projects without a generated build directory.

## [7.30.0] - 2026-11-17

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.30.0

Verification you can audit: every full-mode seal signs its own verification verdict, the hub's PR check refuses a landing no independent verdict backs, and fleet plans see the work already in flight.

### Added
- **Signed verification verdicts.** A full-mode seal signs `compile` and `unit-tests` attestations by `integrity-driver` (a `--fast` seal signs a `syntax` precheck); `nool audit verify` takes each knot's verdict from them, and the commit's `Nool-Validation:` trailer must agree.
- **`[attestation] skip_verification`.** A knot whose paths all match, none of them code and none under a proof obligation, is sealed `skipped-doc` with a signed attestation instead of a `validated` that nothing checked.
- **Fleet plans around in-flight work.** `nool fleet plan --open` plans Open/Blocked tasks from every thread; Claimed/InProgress/InReview tasks and live leases are shown as in flight and never run, colliding tasks wave after them (deferred under `--run`), and scopeless tasks are listed as unplanned.

### Changed
- The hub PR check passes only when every commit is a verified landing: a signed `validated` verdict (or an allowed `skipped-doc`) agreeing with the stamp, and every proof obligation on its paths met by a key other than the author's. It fetches detached chains to check.
- The Stop hook holds a session while a task it claimed has a failing command acceptance criterion (at most 3 holds per task), then lets it stop and names the tasks it no longer holds.
- `nool push` falls back to a plain push for a ref group when the remote does not support `--atomic`.

### Fixed
- Reify trees and try worktree clones keep relative links (such as pnpm's `node_modules` symlinks) resolving.
- The Swift precheck accepts `??` after an `as?` cast.
- The hub's GitHub App token mint sends a User-Agent and reports non-JSON refusals with their HTTP status.

## [7.29.0] - 2026-11-15

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.29.0

A reliability release: safer rewind and setup, fewer needless re-checks when agents add files, contract checks that follow HTTP calls, and many commands that now report what they actually did.

### Added
- **Antigravity CLI harness.** Fleet and agent builders run on the Antigravity CLI (`agy`) login as harness `antigravity-cli`; `gemini-cli` is still accepted as an older name.
- **Contract drift follows HTTP calls.** A project's `fetch` and client-library calls are checked against its peer's routes.
- **Documentation-only changes skip the build.** A proposal that touches only documentation lands in full mode without running the integrity driver; `[reification] doc_extensions` adds formats.

### Changed
- Filing an approval request pushes nothing unless `[approval] push` names a remote.
- The agent-contract gate covers multi-file and binary proposals too.
- `[rules] forbidden_paths` entries match as globs (`secrets/**`, `*.pem`) at the seal and in the pre-tool check.
- The seal checks accepted entity-level `must_not_depend_on` assertions against the dependencies a change introduces, and names the `signature_present` rules it leaves to the push.
- `nool validate --all` runs the project's tests when it settles `--fast` landings.
- The git guard says only the user can lift it; a `NOOL_ALLOW_GIT=1` prefix inside the command does not.
- A proposal that adds a new file is re-validated at the seal only when something the file imports, or its Go or Java package, changed in between, instead of on every concurrent landing. In a 10 to 50 agent benchmark, new-file revalidation fell from 27–75% to 0–25%.

### Fixed
- `nool rewind` refuses to overwrite unlanded work in the files it restores, and `--intent` finds landed intents, release versions and exact tags.
- `nool init` edits an existing `nool.toml` in place, and its hint for recording `nool.toml` includes the required justification.
- `nool init --from-git` records the knots it mints on this writer's own chain and imports nothing in a clone of a Nool repository; a clone pulls the author's imported history in one pull.
- A `nool.toml` that does not parse, or whose `[branches]` patterns the branch commands reject, is refused at the seal; a bad playbook step spoils only that playbook.
- A lease on another git branch no longer refuses a propose or seal that announce admitted.
- A WASM policy that traps (out of fuel or memory) follows its `on_failure` setting instead of failing the propose.
- Contract drift and change notices resolve projects found by convention; the first API change sealed after `nool init` sends change notices.
- Test selection runs the full suite when the graph has files but no dependency edges, and failing tests are named from node's test runner and from jest outside a suite.
- `nool debug bisect` tests the bad end first and never takes Nool's own record knots as candidates; `debug rerun` names every recorded constraint; `debug replay` errors on an unknown ref.
- `nool diff` between two knots compares the files as of each knot; `nool why` shows the justification a change was accepted with, and `--depth N` walks N ancestor layers.
- `nool solidify --local` makes no git commit, and `nool promote` accepts the short id it prints.
- Merges, plans, remotes, handoffs, YAML rules, Codex session ids, and smaller fixes across `dag`, `findings`, `fleet`, `propose`, `pr summary`, `code doctor`, `branch check` and help text.

## [7.28.0] - 2026-11-13

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.28.0

### Added
- **Enforced task lifecycles.** A declared lifecycle gates QA and finish, so a task can't be done until it reaches the required state. `required_for_start` sets where a task leaves draft, and a required state stops counting once the task is sent back before it. Each state can name the soul that owns it. A `requires_approval` guard needs a person other than the mover to approve, with a comment. The lifecycle lint reports dead ends.
- **Code proposals belong to a task.** `[tasks] require_task = off | warn | block` controls whether a code proposal needs an in-progress task, and a lifecycle can declare which states allow code. `nool code` drives its task through the declared lifecycle and can't skip or reorder steps; its board shows who works each column, where code lands, and `advance`. The goal-complete attestation cites the lifecycle receipts and the floor in force.
- **Organisation floor** (tighten-only): it can mandate a task lifecycle and `require_task` (also an audit control), set a model and backend allowlist, and install hooks that a repository can't remove.
- **Daemon-owned landing queue.** Landings are admitted by declared driver weight and free disk, in FIFO order, and `nool land status` shows the queue and batch membership. Compatible queued candidates are batched into one integrity run that bisects on failure. The queue reserves the disk a language's runs actually used, and build slots are exclusive per adapter and checkout. Blast scope, hunks, conflicts, precheck and the pre-flight judge refuse before a candidate waits for a slot.
- **Verify anywhere, seal in order.** Adapters declare region, concurrency and environment prefixes. A verdict goes stale when a manifest or lockfile above it lands, a `[reification.dependencies]` source changes, or an unknown-region file changes; otherwise it is reused across unrelated landings. A candidate with files in several languages runs one driver per language. Try-worktree runs record verdicts that the seal accepts on promote, and one worktree per agent is the multi-agent default.
- **Stacked work.** A queued candidate downgrades its lease so it stops blocking its files. `nool try new <name> --onto <queued-candidate>` builds on it, and stacked branches are told if it is refused.
- **Test selection by cost budget** instead of the 40% cliff. A lockfile decides by its content whether the build config changed, and files with no footprint can declare test sets. The landing log splits check, dependency build and test time, and shows cold or warm caches.
- **More integrity drivers:** Bazel and Buck2 (the declared target graph bounds selection and blast radius), C#, Swift, PHP and Ruby, and worker flags for jest and vitest. Every adapter declares cache directories, lockfiles, weight, a parallel-test flag and a profile command. Anti-slop lint presets enable a language's checks in warn mode with one line.
- **Topic channels (`nool topic`)** over the hub: join, publish and resume, a client for agents without a daemon, delivery into running `nool code` sessions and MCP clients, requests with a reply deadline and escalation, presence, restricted member lists, limits and retention, NATS deployments, and sealed topics with MLS (RFC 9420) end-to-end encryption.
- **Agent inbox in Claude Code:** unread messages, handoffs and landing events arrive as a short digest with the next tool result. A blocked fleet builder parks on a bus waiter, frees its slot, and resumes with the wake event in context.
- **Workload identity.** The hub issues short-lived grants on a workload token (JWT-SVID, CI OIDC or a Kubernetes service account), with delegated child grants. CI jobs get per-job ephemeral signing identities, the daemon acts as a local Workload API, and fleet children and remote sandboxes get delegated keys. Hub roles use mTLS with SVIDs and the operator bearer token is break-glass only; the grant-issuer key lives in KMS. Organisation admins can register their own issuers, and an optional SPIRE adapter is available.
- **GitHub.** The hub publishes landing verdicts as check runs on pull requests and verifies PR-branch knots before merge. `nool github login | status | logout` signs in to the Nool GitHub App and installs a git credential helper.
- **Jira sync** for Team and Enterprise: epics map to threads, lifecycles are mirrored, cards are pushed back, and sync is incremental with outbound creation.
- A hub-module edge invariant warns when a proposal adds a dependency edge into a high fan-in entity.

### Changed
- Gates that a local edit must not relax read the landed configuration at the seal, not the working `nool.toml`, and contract change notices read the landed commit. Steering rules landed at HEAD stay in force for the change that removes them.
- Hooks and the skill lead with `nool propose --detach` + `nool land wait`, `nool lease wait` and `nool announce wait`; a PreToolUse hook denies sleep loops over a Nool landing log.
- `nool init` reports each graph-building phase with done/total counts.

### Fixed
- `nool land wait` no longer reports a false "staged candidate" while a detached landing is still running.
- A fully qualified Rust call into another workspace crate creates a dependency edge, so the seal no longer trusts a stale verdict.
- `nool try promote` no longer trusts a branch's recorded verdict after main changed its dependencies.
- A second landing on the same thread no longer times out while the first re-validates its seal.
- `nool propose --hunks` ranges match `git diff -U0`.

## [7.25.0] - 2026-11-07

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.25.0

### Added
- **One goal spine: Org → Dept → Team → Project → Epic → Task.** A thread is now an epic recorded in the DAG, so its creation, description, pin, tasks, owner and knots replicate on push and pull. Its status is derived from its tasks, its pin and an idle window, and `nool status`, `nool doctor`, the consoles and the MCP thread tools all read that one status. `nool thread show` / `thread list` show the epic card (status, tasks, done/total, cost, owner) and take `--json`.
- **LevelMetrics card.** One additive card per task, epic, project and workspace group: counts, times, spend and owner. `nool workspace status [<node>] [--depth n] [--json]` returns it for any node, the workspace and project consoles render it with drill-down, and the hub's `/v1/org/rollup` returns it per placement. Drill-down visibility follows repository access and roll-up visibility follows governance grants. Children you can't read are left out and the card is marked partial.
- **Owners in `workspace.toml`**, inherited down the tree and shown in `nool workspace status`. `nool workspace doctor` advises on groups that have no owner.
- **`nool workspace goal --decompose`** creates the goal's epic and its task in every leaf project, with `--owner`, `--acceptance` and `--dry-run`. Goals and `goal-status` read each project's epic card. `nool task create --assign-to` assigns in the same step.
- **Spend attributed per task.** `nool code` sessions and every fleet iteration record task-attributed run evidence, and reviewer-quorum costs carry the task, so task telemetry and roll-ups show real spend.
- **`nool fleet code --thread <epic>` / `nool fleet plan --thread <epic>`** run an epic's runnable tasks in dependency-ordered waves. The fleet assigns each task when its wave starts and withdraws the dependents of a failed task.
- **Why a knot was made.** `nool propose --why` and repeatable `--rejected` record the reason and the alternatives turned down, in the CLI and the MCP propose tool. They travel as `Nool-Why` / `Nool-Rejected` commit trailers, `nool why` shows them, and rejected alternatives become `dead_end` findings. `--why` also works on `nool admin team add`, `admin contract grant` and `team land`.
- **`[gating] require_why = off | warn | block`.** The default `warn` prints one line when a code proposal has no `--why`; `block` refuses it. Config-only changes are exempt. `nool code` sessions pass their goal as the why.
- **Failed attempts are remembered.** A proposal refused by a failing ghost-run test records a `dead_end` finding naming the failing tests, and discarding a try branch with unpromoted work records one with the branch intent. `nool context` recalls both.
- **Branch-range approvals.** `nool approve --range <base>..<tip>` files one approval request for a whole branch. The push gate and `nool audit verify` count its decision for every knot from the base to the tip and none outside it, judged per knot against that knot's author and paths. Membership fails closed.
- **GitHub PR approvals as evidence.** `nool pr merge --pr <n>` records one human-approval decision per reviewer whose latest review approves the head being merged, signed by the merge-queue key (`NOOL_MERGE_QUEUE_KEY`). `nool audit verify` lists them as `forge_approvals` and says whether each signer is a trusted checker.
- **Adversarial review.** `nool attest adversarial <knot> --soul <name>` reviews a change as untrusted data with the charter from the knot's base revision and records an attestation naming provider, model, family and charter digest. It refuses to review a knot written by a model of its own family.
- **Pinned reviewer charters.** `charter_sha256` under `[soul.<name>]` pins a reviewer's charter, and a soul whose charter no longer matches refuses to run. `nool doctor` reports `CHARTER_UNPINNED` as a warning and `CHARTER_PIN_MISMATCH` as blocking.
- **`nool msg send --priority info | warn | risk | emergency`.** `warn` (the default) behaves as before, `info` waits for the next prompt, `risk` repeats at every tool call and blocks Stop until acknowledged, and `emergency` denies one tool call with its text, then behaves like `risk`. `nool status` counts unread messages by priority, and `nool msg` works inside a try worktree.
- **Audit packs for NIST SSDF (SP 800-218) and SLSA v1.2 Source.** `nool audit verify --framework ssdf` and `--framework slsa-source` mark controls Nool can't evidence as inoperable with a reason. A compliance control mapping covers SOC 2, ISO 27001, PCI DSS, SOX ITGC, SSDF and SLSA Source.
- **Governance warn mode.** `[governance] enforce = warn | block` applies at the seal, on pull, in authority checks and in `nool audit verify`.
- **Release authority and path-scoped approvers.** Under declared governance a Release knot needs a releaser or admin grant, and `nool audit verify` names the grant behind every release. An approval counts only when the signer's grants for the role cover every changed path.
- **Observer role.** An `observer` grant gives roll-up visibility only, with no publication, approval, steering, lifecycle or admin authority.
- **Wait, don't fail, on task rails.** Under declared governance a rail violation, or `nool task edit --rails` on a started task, files a rails-amendment request and exits 3. Planners see it in `nool approval list`, and an approval lifts it only if filed after the rails were last set and given by someone other than the author and the assignee.
- Licence issuing takes a repeatable `--org-issuer-key`, and an Enterprise org licence without one is refused.

### Changed
- **Blast radius starts from the changed symbols** for a path or knot target, falling back to the file when they aren't known, and the seal graph infers which receiver's method a file uses. On the Go fixture, precision rose from 0.43 to 1.0 at unchanged recall.
- **Go methods are named by their receiver**: `PercentOff.Apply` and `FixedOff.Apply` are two symbols, and `blast-radius --symbol` accepts either spelling. NodeIDs are unchanged.
- **Standing dependency-rule violations are reported.** `nool verify --all` lists existing `must_not_depend_on` violations with the file and the import, and `nool doctor`'s drift evidence names the import.
- An approval request survives a seal that restamps the candidate's timestamp.
- **`nool work` is retired.** `work start` remains for one release as a deprecated alias that creates an intent thread and its tasks; help and guides recommend `nool thread create`. `fleet plan --from-thread`, `--task id=paths` and `--fleet-task` print a deprecation warning.
- The Claude Code hook runs pre-tool policy and judges git commits in the directory they run in. Governed `nool init` writes the hook to `.claude/settings.local.json`, refuses malformed settings JSON, and adds starter rules for secret files and test integrity.
- `content_contains` / `content_matches` are the documented DSL names (`diff_contains` / `diff_matches` remain as aliases), and a pre-push rule judges only knots that descend from the knot that landed the rule's current bytes.
- An editor-contract denial names the gate and the fix instead of a bare 403. `nool policy stats` counts scope-justification passes, so `doctor --strict` stops warning `GATE_FIRST_RUN_LOW`. The mutation probe swaps `min(` and `max(` calls, and `propose --compact` prints a few lines.

### Fixed
- `nool push` merges a detached chain the remote refuses as non-fast-forward, so the mirror pointer is no longer left behind.
- `nool admin plugin install` refuses a raw core-module policy before writing anything, and a failed install restores `policies/` and `nool.toml`.
- `nool try rebase` refuses to overwrite unproposed worktree edits.
- A mutation-probe mutant left behind by a killed propose is restored, and a char-boundary panic in mutant generation on non-ASCII code is fixed.
- Ghost-run logs keep the path separator when the scratch directory is rewritten.
- A Go/Java package clause no longer counts as a use of a same-named symbol.
- `nool criteria set --acceptance` replaces criteria translated from the legacy format, and `nool workspace doctor` no longer calls a declaration of a group folder stale.

### Upgrade note
- Knot model revisions 4–7 add epics, fleet batch assign/cancel, the observer role, range approvals and a self-review criteria action; approval links and the why/priority data are also new. Older binaries can't read knots that use them, so upgrade every replica first.

## [7.24.0] - 2026-11-02

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.24.0

### Added
- **Task rails.** `nool task create|edit --rails <paths>` names paths a task's work may not touch. A proposal binds to the author's InProgress tasks and to any named by `propose --task` or `NOOL_BOUND_TASK`; one that changes a rail is refused at the seal (`TASK_RAILS`) until a trusted `rail-amended` attestation on the task from another key. Policy files, rulesets and CI definitions are governed rails. In `nool code` an agent's write to a rail is refused before it runs, and a session reads the rails from its task when it binds, failing closed when it cannot. The DSL predicate `task_rails_untouched` carries the check to a task's completion; it is unverifiable, never a pass, where rails were not computed (push, ingest, doctor). `nool task start` advises when no criterion has a check, the criteria inbox lists unchecked tasks, and `[tasks] allow_manual_criteria` lets `nool code --exec --task` run a task whose criteria are all manual.
- **`tests_constrain_change` attestation.** After a passing full-mode ghost run, propose re-runs it on up to `[reification] max_mutants` (default 3) one-line mutants of the changed lines, within `mutation_budget_secs` (default 300). The seal records `pass` when every mutant was caught, `fail` naming each survivor's file, line and operator, or `error` when there was nothing to mutate or the budget ran out, never a pass. Mutations cover logic and boolean swaps, off-by-one on counts, branch swaps and zero returns, and are parse-checked for Rust, Go, Python, TypeScript and JavaScript. `[attestation.obligations]` can require it; `nool attest show` and `nool evidence knot` print a failure's detail.
- **Labelled self-approval.** With `[approval] self_approval = "labelled"` landed, `nool approve` and `nool steer` by a sole developer record a signed, labelled self-approval instead of being refused. It is shown as self-approved, recorded by `nool audit verify` as a `self_approved` fact, and reported by `nool doctor` as `SELF_APPROVAL_ENABLED`. Off by default.
- **`nool code uml <session> [--sequence] [--html <path>]`** exports the UML screen's Mermaid diagram, or a page, from a session's event log. Sessions now emit a progress signal per tool turn (new files, test delta, quiet turns), and the UML harness block shows "no progress for K turns".
- **Mirror advance after a GitHub merge button**: the `nool-mirror-advance` workflow lets a CI replica (a released `nool` with `NOOL_CI_KEY`) pull the merge and move `refs/nool/mirror/main`. It does nothing when the secret is absent.

### Changed
- **Org search finds what local search finds.** Hub org search matches any query term as a prefix and ranks by length-normalised relevance. On a labelled set of 25 queries, recall@5 rose from 0.37 to 0.88 and MRR from 0.60 to 0.91, above local search. With the hub down, `--scope org` exits with the hub's error, and `[hub] search_scope = "org"` falls back to local search with a warning.
- `nool code provider list` and `nool code doctor` warn when the running session server started with different provider credentials, naming the variable, never its value.

### Fixed
- **`nool admin plugin install` with a hyphenated plugin name.** The manifest is now written beside the module under the module's own name (plugin `a-b` builds `a_b.wasm`, so `a_b.toml`), where the policy gate and loader look for it. Under declared governance the gate used to refuse the policy it had just installed ("has no manifest"), and a `[tasks.lifecycle]` WASM guard could not find it. Reinstalling removes a manifest an older version named after the plugin, and uninstall removes either.
- `nool admin plugin install` no longer truncates a module to 0 bytes when it already sits at its destination.
- A steering approval still applies after other changes move the heads.
- A `reify.lock` left by a process that has exited is taken over at once instead of waited out.

### Upgrade note
- Knots carrying task rails and the new attestation and approval data need 7.24.0 or later to read.

## [7.23.0] - 2026-10-30

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.23.0

### Added
- **Enterprise guarantees for `nool code`**. One policy now reaches every worker, agent or human, at every step:
  - **`pre-tool` policy stage.** An agent's edit or shell command is checked before it runs against `[rules] forbidden_paths` and every Aram DSL rule that lists `stages = ["pre-tool"]`. A blocking rule denies the call, a warning rule lets it run with a notice, and both are recorded in the session's `pre_tool.jsonl`. A policy that cannot be read denies (fail closed). Rules without `stages` never run here; the seal still checks everything. The policy ABI gains the `pre-tool` stage.
  - **`[code.completion]`: the completion check as configuration.** `red_green`, `oracle` and `mutation` take `required` (a failure, including "no test written" or an inconclusive result, fails the check), `advisory` or `off`. `[[code.completion.steps]]` adds command steps after `tests`, `criteria` or `ready`, and review steps with a `lens` added to the reviewer's brief. Unset, nothing changes. The check report names the policy it ran under.
  - **Organisation floor: `[workspace.policy]`.** A `workspace.toml` above the repositories declares `forbidden_paths` and a `completion` floor. Every repository beneath works under it and can tighten it, never weaken it: the floor applies at the seal, at `pre-tool` and in every `nool code` session. A `nool.toml` that asks for less is refused at propose, and `nool doctor` reports `ORG_POLICY_WEAKENED` and `ORG_POLICY`. A malformed floor is reported and never drops the file's `[workspace.governance]` anchor.
  - **Review.** `[code] review = "always"` runs the independent goal review in interactive sessions too. `[code] review_rubric = "REVIEW.md"` gives the reviewer the repository's own rules, read from the main checkout (never the session's branch), with its digest recorded; an unreadable rubric fails the review. A reviewer can mark a defect the change did not introduce as `PREEXISTING:`; it is recorded and never blocks.
  - **Evidence.** A fleet's reviewer verdicts are attested as `fleet-review` on the knot each task landed. A failed attestation is reported in the fleet's result instead of being dropped. A diff cut for the reviewers names the files it hides. A task-lifecycle refusal at QA fails the completion check when the repository declares `[tasks.lifecycle]`.
- **Signed revocation ledger**. `nool revocation record|status|export` keeps append-only, hash-chained compromise and operational revocations. Offline bundle verification reports `revoked_at_admission` and `revoked_at_publication` and quarantines revoked publications.
- **Publication gate**. A pre-receive receiver verifies the evidence bundle for the exact incoming Git object: a signed publication receipt, its object id and policy digest. It refuses quarantined admissions, and a short-lived signed break-glass covers one exact ref update. The hub replica checks its mirror refs and prunes the mirror namespace before trusting it.
- **Content-addressed policy bundles**. An immutable digest store with signed ID-to-digest references. `[policy_bundle]` is resolved before evaluation and fails closed. Gate receipts record the policy-set digest, and `nool audit verify` checks it.
- **AGT/ACS interop**. `nool evidence knot <id> --format acs` exports schema-validated ACS v0.1.0 context entries. `[gating] acs_manifest` runs a forbid-only Cedar seal policy whose manifest hash and verdict go into the gate receipt; a `permit` clause is refused rather than run.
- Aram also hosts Rego and Cedar policies.
- Evidence-gated ingest with an opt-in serving closure.
- Offline DSSE/in-toto/SLSA evidence-bundle verification.
- Desktop application control for `nool code` agents.
- Hub org search, rollups and partitioned pulls; GitHub App and Secrets Manager remote credentials.
- **Land on a branch instead of main**. `nool try promote --onto <git-branch>` seals as today and puts the commit on a side branch, leaving the checkout alone; `nool status` lists knots awaiting merge. `nool push <remote> --branch <name>` pushes that branch and its mirror pointer together. In `nool code`, `[code] land_target = "branch"` and `[code.pr]` (base, branch prefix, `open = gh|url|none`, draft) land each session on its own branch and open the PR, with an evidence bundle written even when the branch cannot be pushed; `nool why` names it.
- **Per-gate metrics**. Propose and solidify record every gate's verdict against a landing attempt. `nool policy stats [--since] [--gate] [--json]` shows how often each gate blocks and how many changes pass it on the first run; `nool doctor` warns `GATE_FIRST_RUN_LOW`, and `nool insights` and the hub org rollup carry the per-gate counters.
- **Destination-scoped authority**. `[publication] destination`, `allowed_destinations` and `required_policy_set`; a destination grant signs a list of destinations, and gate receipts bind the destination in their signed payload. Older receipts never satisfy a destination-required check.
- **`nool code` customization for enterprises.** A repository ships its TUI in `nool.toml` `[code.tui]` (theme, keys, sidebar, header, footer, tabs), with the user's `~/.nool/code.toml` layered on top; command and URL tabs load only from a trusted repository. `nool code doctor` gains a Customization section.
- **`nool code` UML screen** (`[5 UML]`, Alt+5, `/uml`): the harness as connected blocks or the session as a sequence diagram, exported as Mermaid; the side panel shows the budget runway.
- `nool code`: language-server diagnostics (errors only) follow every write, edit and patch; later review rounds see only the diff since the last reviewed commit; each DENY is confirmed by a read-only checker; checks already red on the base count as pre-existing only when they fail the same way; sessions carry a landing packet; the plan offers a fleet when the declared paths are independent; time to first token, cache share and prompt-cache prefix breaks are reported.
- `nool propose` judges the change before the ghost run, so a blocking DENY returns in seconds instead of after the build.
- Progress counters for long commands: `nool init`/import history, `nool bridge reindex` and `nool push`'s gate check show done/total on stderr (silent under `--quiet` and `--json`).
- `nool workspace status --hub [--org] [--path]`; `workspace goals --json`, `workspace doctor --json`, `debug replay --json` and `debug step --json` emit JSON.
- `nool status`, `nool insights` and the ROI dashboard count semantic merges Nool resolved (knots with more than one parent) instead of an estimated dev-hours figure.

### Changed
- `nool doctor` reports a build check killed at its timeout as `BUILD_INTEGRITY_NOT_CHECKED` (a warning), not "does not build".
- `discover bootstrap` and entity resolution no longer propose equivalences the graph already refutes, and never cluster removed rows or bodiless symbols. `admin reindex-graph` retires rows no file on disk owns any more.
- Try-branch candidate notices (`TRY_BRANCH_CANDIDATES`, `TRY_BRANCH_CANDIDATE_STALE`) are informational.
- `[replay] declared_lost_roots` lets a repository declare ancestors no replica holds any more.
- **Configuration changes land alone.** A knot that changes `nool.toml` or `workspace.toml` changes nothing else and carries a typed `--justification`, or propose and solidify refuse it with `CONFIG_CHANGE`; a policy pin may land with the policy files it names. `nool code` may now edit `nool.toml`, `.noolignore`, `workspace.toml` and `.gitignore`, still refused when the edit would turn off reification or AST analysis.
- Gates fail in one direction: a policy that could not run is recorded Unverifiable, never a pass; a council member whose run errored never counts as an approval; `nool doctor --strict` fails with `POLICY_UNVERIFIED` when a knot landed while a policy could not run.
- `task batch-transition` accepts 8+ character short knot ids for `finish` and `verify_done.landed_knot`.
- Ingest and reindex mark commits a remote already holds as pushed, so push no longer re-gates replicated history.
- The pre-push `sensitive_path` steering point is removed.

### Fixed
- **GitHub's merge buttons on a Nool side branch**. A squash or rebase merge of a `nool try promote --onto` branch left every landing "Awaiting merge" forever, a fresh replica needed two pulls to receive the squashed branch's earlier knots, and the merge-commit button produced a commit classified foreign that `nool bridge adopt` then refused ("nothing to adopt"). `nool pull` now derives which landings the new main commits merged from the knot each commit carries, its `Nool-Knot-ID` trailers and the landing branch's ancestry, records the main commit on each `knot_landing` row (`merged_commit_oid`), re-points the carried knot's mirror commit, fetches every branch's mirror pointer before ingest, and no longer classifies a commit that introduces no content outside `.nool/` beyond its parents' trees as foreign. A carrier commit whose changes go beyond its knot's landing commit is reported by path.
- Seal and propose latency no longer grows with the number of knots in the ledger.
- Findings replicate to clones on push.
- `pluck` blocks Done tasks pinned to inactive knots.
- Replay no longer skips post-commit solidify records.
- Replay re-validates the lifecycle phase mapping and guards, and WASM lifecycle guards get real facts.
- `requires_role` resolves from the signer's identity.
- Legacy dictionary-compressed knot carriers decode during recovery and pull.
- A fleet only lands a branch that touches its task's scope, and fleet width is bounded by free disk.
- Hook output collection honours its timeout.
- Tab scrolling counts terminal cells.
- The commit template renders the intent as data.
- Task states no longer go back to InProgress after a stale candidate is sealed. A candidate queued hours earlier kept its old HLC when sealed onto newer heads, and the task projection then replayed a task's Finish before its Start. Replay now orders task knots parent-first by lowest HLC, and a sealed candidate is stamped no older than its parents.
- A commit subject keeps an intent's leading Rust path: `nool_storage::f: …` was read as a conventional-commit type and left the subject as `:f: …`.
- Concurrent events on one bug are no longer a replay conflict.
- `nool doctor --json` (and every command that runs a build check) keeps its stdout to its own output: the build-check timeout line goes to stderr, so JSON readers no longer fail on it.

### Upgrade note
- Knots carrying the `pre-tool` lifecycle stage and the new revocation and receipt data need 7.23.0 or later to read.
- `[workspace.policy]` was a retired, ignored section; it is read again as the organisation floor. Its old `claim_ttl_ms` and `gates` keys are still ignored and reported.

## [7.17.0] - 2026-10-07

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.17.0

Review-driven work on `nool code` (docs/reports/2026-10-05-nool-code-best-harness-review.md): an honest completion check, safer defaults, stable request prefixes, durable sessions and a loop that learns from its own failures.

### Added
- **Releasable gate.** A goal verifies only when `nool doctor --strict` reports RELEASABLE on its worktree (single agents, fleet children and the fleet's integrated check). `[code] require_releasable` (default true) turns it off with a visible note; a doctor that cannot run fails the step. A failed releasable result is never answered from the unchanged-diff cache.
- **Graded verdict.** A passing check is `verified` (a pre-existing test, a playbook check or an evidenced task criterion passed), `self_checked` (only checks the session wrote) or `unverified`. The level is in the check evidence and the attestation. `[code] min_verdict = "verified"` refuses weaker results. Three reviews with no verdict pause the session.
- **Chat mode.** In an interactive session a plain question gets an answer with no goal rounds; the first write opens the scope in every mode (approvals unchanged).
- **Guidance engine.** Hints and block-once refusals that name the right Nool command after repeated lookups, repeated failures or repeated errors. `[code] guidance = off | nudge | block` (default block); every hint and block is a `Guidance` event.
- **Before/after diagrams on approvals.** The plan and promote approvals show the changed files, the flow of actions and data around the changed entities, and what the change brings, in ASCII and Mermaid. Confirmation follows the mode; full-auto and headless record it in `check.json`.
- **Durable sessions.** A transcript is written per session. `nool code --resume <id>`, `--continue`, `--fork <id> [--at n]` and `/rewind [n]` (conversation plus files changed by edits or shell, from per-turn snapshots); `--list` shows ended sessions.
- **Permission rules.** Allow, ask and deny rules in `~/.nool/code.toml [permissions]` and `nool.toml [code.permissions]`, an Alt+p "always" answer, and `nool code permissions list|add|remove`. Hard limits first, then deny over ask over allow; a repository cannot allow what the user denies, and its allow rules need trust.
- **Script tools.** `~/.nool/tools/<name>/tool.toml` (and trusted repos' `.nool/tools`) add jailed tools as `script__<name>`; `nool code doctor` lists them.
- **Hook parity.** `SessionEnd` and `PreCompact` fire; a PreToolUse hook may return `updatedInput` (the rewritten call is gated again).
- **Governance loop.** `nool code policy scan|suggestions|show|accept|reject|snooze` turns recurring completion-check failures into suggested Aram policies or playbook checks; nothing is enabled until you accept it.
- **Native Anthropic wire.** The `anthropic` provider streams the Messages API with explicit cache breakpoints, signed thinking blocks replayed across tool turns (`reasoning_effort` low, medium or high) and image parts in the message type. Verified against stub servers only.
- **False-done eval.** `benchmarks/nool-code/false_done/false_done.py` recounts sessions that ended verified against the Terminal-Bench grader.
- **Model catalog.** OpenRouter limits are fetched best-effort (3 s, cached a day; `NOOL_NO_MODEL_CATALOG` disables) and `/cost` marks unpriced models as estimated and shows the cache hit ratio.
- **Claude 5 prices** from Anthropic's pricing page.
- **`web_fetch`.** Fetch a documentation page as text. It refuses loopback, private and metadata addresses (checked on the address actually connected to, and again on every redirect), prefixes the result with an untrusted-content banner, and asks in suggest and auto-edit modes.
- **Background shell.** `shell` takes `background: true` and `timeout_secs`; `shell_output` and `shell_kill` read and stop the job. At most four jobs, under the same jail, killed at session end or interrupt.
- **Tolerant `edit`.** A unique match ignoring line endings, trailing whitespace or indentation is applied; an ambiguous one is refused with the line numbers; a miss returns the nearest region. `apply_patch` keeps CRLF files intact, `read` caps an over-long line, and a non-UTF-8 file gets a clear message.
- **`explore`.** A bounded read-only helper (8 steps, $0.10) answers a broad question and returns only a summary; its cost shows as `explore` in `/cost`.
- **Browser tools** (opt-in, `[code] browser = true`). A thin in-process Chrome DevTools client: open, accessibility snapshot with element refs, click, type, console, network, screenshot and eval. Navigation is limited to loopback and local files unless approved; `browser_path` and `browser_no_sandbox` are read only from `~/.nool/code.toml`.
- **Image and PDF understanding through a tool cache.** Nothing is embedded: `image_read`, `pdf_read` and `image_view` run external tools (ocrs installed with `cargo install --locked`, or tesseract, poppler and mupdf found on PATH) from `~/.nool/toolcache/`, installed only when needed, never downloaded twice, and removable (`nool code tools list|install|remove|prune`, `toolbox`). Only curated registry entries can be installed by the agent. `image_view` attaches the image itself on the native Anthropic wire.
- **Deferred tool schemas, `cache_ttl`, `/effort`.** Above `[code] mcp_defer_tokens` (default 10,000) MCP and script tools are reached through `tool_search` and `tool_call`; `[code] cache_ttl = "1h"` for Anthropic; `/effort` changes the reasoning effort from the next request.
- **`[code] utility_model`** for the hidden one-shot calls (requirements extraction, and the compaction summary when set).
- **Headless ergonomics.** `nool code --exec` takes the goal from stdin, `--output-format text|json|stream-json` (stream-json starts with a `stream_header` line carrying `schema_version`), and `docs/nool-code-protocol.md` documents the session API.


### Changed
- **A `Stop` hook you configured can block before landing** (at most twice); Nool's own bridge hook never runs in `nool code`.
- **Output cap** is the model's maximum up to 64,000 tokens, unless you set `max_tokens` for the model (then it is honoured as set). A reply cut at the output limit gets a notice.
- **The wrap-up keeps the full tool list** and refuses other tools; compaction reuses the session's prefix, so both stay cacheable.
- **Cancel (Esc) reaches** the completion check, tests, doctor, propose, promote, rebase and lease waits; the doom-loop stop ignores read-only polling and changing output.
- **Tab-queued messages are delivered; `ask_user` degrades to decide-and-continue; approval letters need Alt.**
- **Model client** has explicit timeouts, honours Retry-After, and a cut tool call shows the model an error instead of running with no arguments.
- **Shell jail** denies reads of credential locations; session approvals of destructive commands are exact; the allow-list network mode fails closed.
- **The system prompt is about 26 percent shorter** (same rules, less repetition); Ctrl+C interrupts a running agent, and the first-run menu lists every provider.
- **Hook transcript logs** rotate at 16 MB; telemetry older than 90 days is pruned daily (`nool prune --telemetry`).

## [7.16.0] - 2026-10-04

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.16.0

Fleets that run on cloud sandboxes as well as your machine, steerable while they run; Git Flow branches with naming conventions, branch-aware leases and a merge queue for GitHub; and a goal review for headless `nool code` that judges a fixed checklist.

### Added
- **Fleet children on cloud sandboxes, this machine, or both.** `nool code --fleet --pool local:4 --pool daytona:8 --pool modal:4` spreads a fleet across pools in placement order; the fleet is as wide as its pools together (without `--pool`, this machine only, as before). Each sandboxed child gets its own machine with the target branch cloned into it, and its work comes back as a git bundle that merges through `nool pull`'s path, knots included. The sandbox is deleted when the child lands, is discarded or fails. Providers: `daytona` (`DAYTONA_API_KEY`), `modal` (the `modal` Python package, `modal setup` done) and `local-process` (for testing the remote path on one machine); cloud pools need `NOOL_SANDBOX_BUILD`, a Linux release archive.
- **Sandboxed children never hold your model provider key.** The fleet runs a model gateway on your machine: each child gets its own token and a budget cap (HTTP 402 past it), and the token is revoked when the child settles. Children reach the gateway through an outbound-only Cloudflare quick tunnel (`cloudflared`), the hub's relay (`model=hub`), or a URL of your own (`model=url:<url>`, or `NOOL_GATEWAY_URL`). A sandbox that cannot reach the gateway fails at start and says why.
- **See and steer a running fleet.** `nool fleet ps` lists running fleets, and `nool fleet status [<fleet>]` shows a fleet's pools, routes and tasks, with each task's pool, sandbox and spend; it reads an ended fleet from its log. `nool fleet ctl` changes a running fleet: `task cancel|retry|route`, `route <task-or-glob>=<pool>`, `pool add|drain|resize`. Inside `nool code`, `/fleet status|task …|route …|pool …` does the same, and the fleet strip shows each pool's load and which pool each child runs in.
- **Route tasks to pools.** `--route <task-or-glob>=<pool>` pins tasks to a pool, `--pool kind[:N],name=<name>,model=tunnel|hub|url:<url>` names pools and picks how their children reach the model, and everything else takes the first pool with a free slot. A pool added mid-run widens the fleet at once; a drained pool finishes its children and takes no more.
- **Branch naming conventions.** A `[branches]` section in `nool.toml` sets the pattern and base branch for feature, bug, hotfix and release branches (placeholders `{slug}`, `{ticket}`, `{version}`, `{date}`, `{user}`). `nool branch new <kind> "<description>"` creates a branch by the convention from its base, `nool branch check` validates a name and `nool branch conventions` prints them. Agents get the conventions in their session context.
- **A fleet lands on the branch you name.** `nool code --fleet --into <branch> [--base <branch>]` (and `nool fleet plan --run … --into`, `nool fleet start … --into`) switches to the target branch first, creating it from `--base`, the convention's base or the default branch, and every task lands there.
- **`nool pr merge` and a merge queue for GitHub (Team).** GitHub's merge button cannot merge Nool's `.nool/knot.bin` when both branches moved. `nool pr merge <branch> --into <target> [--push]` merges through `nool pull`'s path, and `.github/workflows/nool-merge-queue.yml` runs it when an approved PR is labelled `nool-merge` (same-repository branches only; it never runs the PR's code).
- **`nool hooks mcp --agent <claude|cursor|gemini|windsurf|opencode>`** registers Nool's MCP server with another coding agent, in its project config or, with `--global`, its user config (which also installs the `nool-commands` skill). `--remove` takes out only Nool's entry.
- **`[code] review_model`** runs the headless goal review on a different model than the agent's, so the agent does not grade its own work.

### Changed
- **Leases know their branch.** Overlap with a lease held on another branch no longer blocks: the announce is granted with a warning that the files will meet in a merge. Overlap on the same branch, or with a lease of unknown branch, conflicts as before. Older peers still verify and honour every claim, and the hub applies the same rule.
- **Headless `nool code` fixes the goal's requirements once.** At the start of an `--exec` session or a fleet child, the goal's requirements are listed once (R1, R2, …); the agent sees the list before it plans, and every goal review judges exactly that list, so the target no longer moves between rounds.
- **The goal review sees what checks printed and every changed file.** A passing check carries the end of its output into the evidence, and a diff past the reviewer's limit comes with the full list of changed files and their line counts.
- **Fewer wasted review rounds.** A completion check on unchanged work returns the previous result without rerunning, and after 5 review denials the session pauses with the reviewer's objections instead of spending more of the budget.
- **Mechanical mistakes are repaired, not denied.** An absolute path inside the worktree is read as the relative path it names, a `read` on a directory lists it, and in a headless full-auto session a first `write` or `edit` opens the scope on that file (another agent's lease still refuses it).
- **The fleet starts the task that does not interfere.** Among the tasks that may start, one whose blast radius reaches a running task's files yields to one that does not.

### Fixed
- **Parallel fleet children no longer block on each other's tests** (bug 9d470e7c). Each child's completion check leaves out the Python tests other fleet tasks own; the fleet's integrated check still runs everything on the combined result.
- **A fresh clone initialises when its knots have parents on another branch.** `nool init` aborted with a SQLite FOREIGN KEY error; init and `nool pull` now read every branch the checkout carries, and a knot whose parent is still missing waits instead of failing the ingest.
- **`nool hooks install` no longer wipes a settings file it cannot parse.** A `settings.json` with a comment or a trailing comma is refused and left unchanged; saves keep the previous file as `settings.json.nool-bak`.

## [7.15.0] - 2026-10-03

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.15.0

A fleet that keeps every slot busy, releases built on GitHub Actions, offline conflicts finished through Nool, an independent goal review for headless `nool code`, and fixes from distributed-team testing (clones, shared hooks, leases, deletions, stale index locks).

### Changed
- **`nool code --fleet` keeps every slot busy.** The fleet driver is now a ready queue instead of a ticket in plan order: any task whose dependencies have landed and whose scope no earlier unsettled task overlaps starts as soon as a slot frees, the task with the longest chain of work waiting on it first; a verified child lands as soon as its own dependencies have, so tasks land in completion order (recorded in the `TaskLanded` events and the report) and a dependent no longer waits for an unrelated slow task. Overlapping scopes still never run together, and the integrated check still runs last. Starts in one burst are spaced by `[fleet].launch_stagger_ms`.
- **`[code].max_concurrent_sessions` defaults to `"auto"`.** A fleet's width is sized to this machine (cores, free memory, `[fleet]` rate limits), as `nool fleet plan --width auto` does, instead of a fixed 3; the plan card names what bound it. Session admission under `auto` allows up to 16 sessions. A number still pins both.

- **The `nool code` TUI reads well on light terminals too.** `[tui] theme` defaults to `auto`: the background is taken from `COLORFGBG`, else asked of the terminal (OSC 11, bounded by a DA1 reply so a terminal that ignores it costs nothing), and a light background gets the light theme. The light theme now maps text and backgrounds apart, so status chips keep black on a bright colour, dim text gets darker instead of lighter, and white/grey splash text stays visible; every text colour is at least 4.5:1 against its background. Dark terminals get light blue in place of ANSI blue, and 256- and 16-colour terminals get colours they can show. `theme = "dark" | "light" | "mono"` still pins it.

- **Releases build on GitHub Actions with dist.** Every target builds on its own runner, all three editions each, against the shared build cache, instead of one target at a time on the release machine (about 66 minutes and 20 GB). `scripts/release.sh` pushes the engine, dispatches the workflow as a dry run (it publishes nothing), downloads the archives and repackages them under the legacy names and layout (`nool-<version>-<edition>-<target>`, with `EDITION`, the docs and `sdk/`) before signing locally and publishing as before, so installers and the hub see no change and no signing key or publishing credential is in GitHub. The editions are generated packages (`crates/editions/*`, `scripts/gen_edition_packages.py`, checked in CI and regenerated by the version bump); the release profile is unchanged from `--release`.

- **An offline conflict can be finished through Nool.** When `nool pull` stops on conflicting edits it names the files and the exact `nool propose --path … --solidify` that completes the merge; that land makes a real two-parent merge commit from git's merged result (it used to commit from one side only, drop the conflicted file and leave two heads), and refuses while a conflicted file is missing from the proposal or still holds conflict markers. `pull` also reads the incoming knots before merging, so the `knot.bin` merge driver no longer fails on a missing parent, and moves the branch's mirror pointer to git's merge commit so a clean merge is ingested on both sides.
- **`nool doctor` on a branch with no commits yet** reports that, instead of grading the untracked scaffold of a fresh `nool init` a release risk.
- **Headless `nool code` needs an independent review before it verifies.** With `--exec` and in fleet children, once the checkpoint, tests and checks pass, one more call to the session's own model compares every requirement the goal states with the evidence (commands run and their output, the plan, the diff) and must answer APPROVE; a DENY fails the completion check with the requirements nothing demonstrated, and the goal stays active. On Terminal-Bench the agent had verified against checks it chose itself (a build, its own script) while stated requirements (a 5x throughput target, page integrity) were never exercised.
- **`nool init` in an empty directory creates the git worktree**, so the first file written there can be proposed; before, `nool code` checkpoints reported "nothing to checkpoint" forever.
- **Claims made under an agent label reach other machines** with `[coordination] backend = "git"`: they were signed by the machine key but named the label as owner, so peers discarded them and a teammate could claim a leased file.

### Added
- **Try worktrees start with a warm build.** `nool try new --worktree` clones the main checkout's `target/` and `.nool/target/` into the worktree copy-on-write (APFS clones, Linux reflinks; nothing on filesystems without them), so a fleet child or isolated `nool code` session no longer compiles the whole dependency graph at a new path: a `nool-cli` test build in a fresh worktree took 111 s against 15–20 minutes cold. A target cargo is building at that moment is left alone.
- **A shared build cache.** `infra/build_cache.tf` adds an S3 bucket (30-day expiry) for sccache's second level, a policy for people and an OIDC role for GitHub Actions; `scripts/setup-build-cache.sh` points a machine's sccache at local disk, then the bucket; `.github/actions/build-cache` does the same in CI once `NOOL_BUILD_CACHE_ROLE_ARN` is set.
- **Subagents go through the fleet.** A `nool code` session has a `start_fleet` tool: asked for subagents, parallel agents or fan-out, the agent hands the goal (and optionally a plan) to the fleet engine and gets back what landed, in completion order, what did not and why, the integrated check and the cost, which counts against the session's budget. It asks for approval outside `full-auto`, needs the session to hold no branch, and is not offered to a fleet's own children. `/fleet <goal>` in the TUI does the same.

### Fixed
- **A teammate's `nool init` no longer breaks or stacks the Claude Code hook.** The hook command in `.claude/settings.json` is anchored to `$CLAUDE_PROJECT_DIR` instead of the first developer's absolute path, and a later init replaces Nool's entry rather than adding another (bug c82e48ec).
- **`nool init` in a clone loads the branch's knots instead of minting a duplicate history** (bug d6f9aef9). Knots that arrive from git keep their author's intent and project their features and entities, so `lift` no longer re-mints them.
- **`nool announce wait` and `announce status` no longer hold the coordination write lock**, so an agent waiting on a lease stops blocking every other agent's announce and propose (bug cb26eec7).
- **`propose --abort` and `candidate clear` release the lease the propose filed for itself**; leases announced on a thread stay (bug c9dc1d91).
- **`declare_scope` takes each path's on-disk spelling**, so `calc.py` declared for `Calc.py` no longer leaves every checkpoint with nothing in scope (bug 09cbd3a4).
- **`propose --path <deleted file>` records the deletion**, and the empty-diff policy admits deletions (bug 09ff058d).
- **A Go ghost run tests only the selected packages** instead of `./...` (bug ab2c1842).
- **The `nool upgrade` tests run on a copy of a Community binary** and can no longer overwrite the binary under validation (bug 3a9083e5).
- **A stale `.git/index.lock` no longer makes a land commit twice** (bug 83cffc54). The seal refuses while the lock exists, before anything is committed, and Nool's working-tree status runs `git --no-optional-locks status`: a status-line render killed mid-refresh had been leaving an empty, unowned lock behind.

## [7.14.0] - 2026-10-01

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.14.0

Replicated findings and council verdicts (ADR 0005), task editing and task commands that seal what they created, Aram policies on multi-file changes, `nool code` that will not verify unexercised goals headless, and a release that keeps the skill and its copies in step.

### Fixed
- **Headless `nool code` no longer verifies a goal nothing exercised.** With `--exec` (new `require_checks` session setting), a goal with no affected tests and no passing declared or playbook check fails the completion check with an instruction to declare a check command that exercises the result, instead of passing as "unchecked" — the Terminal-Bench false done, where the session said verified and the hidden tests failed. A failing declared check is no longer waved through as possibly misspelled in this mode. Interactive sessions are unchanged.
- **`nool code` refusals and tool help point at what works.** The git refusal names the route to another revision's content (`git log -- <path>`, `git show <rev>:<path>`, write it with the edit tools) and now covers `restore`; `nool_debug` lists its exact accepted forms (`log --limit N`, `query resolve-intent`, …; there is no `log --oneline` or `query search`) and answers a usage error with the `--help` to run.
- **Full-mode validation of Rust changes runs only tests it can run** (bug `70789096`). The ghost run never builds the `nool` binary, so integration tests that spawn it ran a stale binary of unknown edition; a full run now names every target of the crate except those, as selected runs already did, and the scope says what was left out. Team/Enterprise integration tests are feature-gated, so a Community `cargo test -p nool-cli` passes.
- **The release keeps every copy of the skill identical to the source.** `scripts/release.sh` stamps `Commands.md` at the bump, and the distribution and site steps copy the engine's skill to the seven downstream locations instead of stamping old copies whose content had drifted. The authored skill absorbed the newer downstream content and documents `task edit`, staging, `knowledge publish` and `[knowledge] replicate`.
- **`--solidify` seals the task or bug this command created** (not the oldest queued candidate). `task create/pick/start/qa/assign/finish/verify-done/block/cancel/remove/edit/flow move/criteria`, `bug report/link/investigate/wont-fix/duplicate`, `work start` and `checkpoint` sealed the queue head: with other candidates queued, a create exited 0 but stayed pending and printed the id of an unrelated knot, so links built from it pointed at no task. `task sync --solidify` now seals every imported task, not one.
- **A task change left staged says so.** Without `--solidify`, transitions printed `<X> proposal generated. Run 'solidify'.` and exited 0 while the task stayed in its old state; they now print "staged, not applied" and the exact `nool solidify --candidate <id>` that applies that change.
- **Fleet children run on the provider their model names** (bug `a070780d`). `nool code --fleet --model bedrock:…` and `nool fleet code` planned on Bedrock but sent the children the bare model id with no backend, so they ran on the default backend (OpenRouter) — a different vendor than the one named. Children now get the resolved provider, like the planner and reviewers.
- **One session-start block, one golden path.** `nool hooks install` retires the hand-authored `nool_guard.py` and the old `claude_hook.sh` logger it superseded, whose session-start block recommended `--fast --solidify` next to this one's full-governance default; a project install warns when the global settings still register the legacy guard. The block now also carries the announce → discover-conflicts steps and the query/debug/learn pointers.
- **The installed skill tracks the binary.** The skill is embedded in the binary; `nool hooks install --global` installs it as `nool-commands` (Claude Code and `~/.agents`), replaces a dangling symlink, and moves a stale legacy `nool` skill aside as a backup. Session start warns when an installed Nool skill describes an older version.
- **TypeScript projects without a global `tsc` can complete a goal** (bug `b3e8fb98`). The integrity driver ran a bare `tsc` from PATH, so a Bun project, or any project whose compiler lives in `node_modules`, failed every full-mode propose and `nool code` reported the goal blocked. The checker now comes from the project: its own `node_modules/.bin/tsc`, then `tsc` on PATH, then `bun x tsc` for a Bun project that declares `typescript`. With none of them the check is reported unchecked, not failed — the syntax check has already run.
- **The shell jail no longer grants a root that contains the session.** A repository cloned under the macOS per-user temp dir (which the jail keeps writable for toolchains) was writable in full from `nool code`'s shell and completion checks, its `.git` and `.nool` included. Such a root is now left out; extra writable roots are also matched by their real path, as the jail requires.
- **`nool upgrade` tests no longer replace the binary under test** on Team and Enterprise builds, where upgrade fetches the edition from the hub. The shipped skill states the installed version again, and `scripts/release.sh` stamps it on every version bump. Two stale tests updated: `status` is readable inside a try worktree by design, and a fixture without a `Cargo.toml` proposes with `--fast`.

### Added
- **`nool task edit --id <task> [--name] [--desc] [--priority]`** changes a task in place: same id, history, links and state. A rename used to mean cancelling and recreating the task and rewiring its links. New append-only `TaskAction::UpdateDetails` (discriminant 18).
- **Findings and council verdicts replicate** (ADR 0005). `nool learn` — and with it the `nool code` tools `nool_learn`/`nool_findings` and the session wrap-up — now records a signed `Finding` knot (a new `KnotPayload` variant, appended at discriminant 28) instead of a row only this machine had. The ledger projects it into `knowledge_records`, so `nool findings` reads it as before, and supersession is a new knot, so it replicates too. A finding is an annotation like an attestation: it never becomes a DAG head and `nool log` counts it apart. The judgment gate's verdict is now also signed onto the sealed knot as an `Attestation` (`checker = council:<binding>`, quorum → Pass/Fail/Error, `evidence_hash` over the full council evidence). New `[knowledge] replicate = "all" | "verdicts" | "none"`, default `"verdicts"`: verdicts ride the detached chain to every replica; findings go on a new private chain `refs/nool/private/<writer>` (recoverable from this repository, never pushed) until a team opts in to `"all"`. Findings pass the Aram declarative rules, so a finding that quotes a key is refused; WASM policies are skipped for them, since a policy built against an older ABI cannot decode the new payload. `nool knowledge publish [--kind] [--dry-run]` mints the findings recorded before this release as knots, once.

## [7.13.3] - 2026-09-30

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.13.3

A security fix for Aram policies on multi-file changes.

### Fixed
- **Aram DSL rules hold for multi-file changes** (bug `12d38e13`). A proposal that touches more than one file is a Synthesis, and the text predicates (`diff_matches`, `diff_contains`, `identifier_exists`, `text_contains`) read only a single-file diff, so a blocking `forbids` rule never fired once a second file joined the change: the shipped `no_secret_keys.yaml` denied an AWS key on its own but let the same key land next to any other file, and `nool code` sessions, which land multi-file checkpoints, were not covered at all. `forbids` now holds for every file of the change, each under the rule's own `when`, so neither an unrelated file nor a test file in the bundle hides a leak, and a test fixture is still exempt on its own path. `requires` and `check` still judge the change as a whole.

## [7.13.2] - 2026-09-29

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.13.2

Fixes from running fleets on AWS Bedrock and headless on Linux.

### Fixed
- **Fleets follow `--backend`.** The fleet planner and the reviewers ran on OpenRouter whatever `--backend` said, so `--backend bedrock` had no effect on planning. They now resolve `--model`/`--backend` the way a session does (a `provider:model` reviewer picks its own provider) and fail with the provider's setup message instead of quietly running on another backend.
- **`--fleet-task` takes a description:** `id=path[,path…][@dep,…]: what this child should do`. Without one, a child still gets the fleet goal restricted to its paths; before, every child got only that.
- **Headless agents can stop when blocked.** `goal_blocked` was accepted only after three consecutive idle rounds, and an agent working through a failing completion check never goes idle, so it looped until its limits. It is now also accepted after the same blocker is reported three times with work between the reports.
- **Linux without bubblewrap.** Every shell command failed with `spawn failed`. The session now checks the jail once: when `bwrap` is missing or cannot create namespaces, it says so at the start (with the install command, or `[sandbox] mode = "off"`) and refuses shell commands with that reason. Nothing runs unjailed unless you turn the jail off.
- **Bedrock Qwen prices.** Qwen models on Bedrock were priced at the generic fallback rate, about 4× too high for Qwen3 Coder Next ($0.50 / $1.20 per million tokens). Bedrock's Qwen models now use their Bedrock prices, and a model with no known price says so at session start and shows how to set `[telemetry.pricing_overrides]`.

## [7.13.1] - 2026-09-29

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.13.1

`nool code` sessions that ride out provider hiccups, size their context to the
model, stay off other agents' files, follow repository playbooks and say up
front which approvals a change will need; plus more model providers and a
doom-loop stop. (7.12.0 and 7.13.0 were never published.)

### Added
- **More providers.** Anthropic, OpenAI, Google Gemini, Azure OpenAI and xAI, alongside OpenRouter, Mistral, AWS Bedrock, Cloudflare Workers AI and Ollama (`nool code provider add <id>`). `anthropic/claude-sonnet-5` still names an OpenRouter model; `anthropic:claude-sonnet-5` reaches the direct API.
- **Retries.** Rate limits, overloads, 5xx and timeouts are re-sent with backoff up to `[code] retry_attempts` (default 3); a context-length error compacts once and re-sends; anything else pauses with the reason.
- **Context sized to the model.** The primed context gets 1% of the window (1500 to 6000 tokens), or `[code] prime_budget_tokens`.
- **No writes over other agents' leases.** A write outside the declared scope to a file another agent holds is refused with the holder's name.
- **Playbooks.** `[code.playbooks.<name>]` with `steps` and `checks`; `nool code --playbook <name>` or `/playbook <name>`. The checks must pass before the goal lands.
- **Steering up front.** `[steer]` checkpoints appear in the session state, and the completion check names the approval landing will need.
- **Doom-loop stop.** The same edit, write or shell call three steps running pauses the session.

## [7.11.0] - 2026-09-24

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.11.0

A new `nool code` TUI: readable output, live status, a command palette, and a
view of the whole fleet. The governance screens (plan contracts, lease
conflicts, goal review) stay as they were, and the start-up splash is
unchanged and on by default.

### Added
- **Reading what happened.** Every overlay (`/diff`, `/help`, `/status`, `/mcp`, …) is now a scrollable, searchable pager (`/` to search, `n`/`N` to jump, `q`/Esc to close). Any tool's full output is one key away with Alt+↑/↓ and Enter. Assistant replies render as markdown, and diffs everywhere show old/new line numbers with word-level changes side by side from 120 columns.
- **Knowing what it is doing.** The status line shows the current phase, elapsed time, and stalls. `/savings` and the goal review show what Nool saved (context tokens avoided, output kept out of context, prompt-cache reads, tests skipped), each labelled as measured or estimated.
- **Getting around.** Ctrl+K opens a command palette over every command, skill and key. `/model` with no argument opens a picker with your recent models first. `/copy reply|code|diff|tool` copies over OSC 52 and the system clipboard.
- **Fleets.** A fleet strip in the chat TUI (Alt+N) shows one row per child with its phase, current tool and cost, and flags when a child edits inside another child's declared scope.

### Changed
- **Starting anywhere.** `nool code` runs from any subfolder of a Nool repository and keeps that subfolder as the session's focus.
- **Repository trust no longer blocks.** The `[y/N]` prompt before the TUI is replaced by a card inside it; the session starts with the repository's hooks off, and trust now records a fingerprint of the trusted commands and asks again when they change.
- **Redraws are adaptive.** No fixed tick: the TUI draws when something changes, and animations pause while the terminal is unfocused or you are typing.

## [7.10.0] - 2026-09-24

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.10.0

`nool code` grows into a full coding agent: an Agent Client Protocol server
for editors, voice mode, more model providers with a saved default model, and
notifications when a session's work is done.

### Added
- **`nool code acp`: an Agent Client Protocol (ACP v1) agent** over stdio (JSON-RPC 2.0, one message per line). Editors that speak ACP, such as Zed, run Nool as an agent with no other setup: `"agent_servers": {"Nool": {"command": "nool", "args": ["code", "acp"]}}`. Session steps stream as ACP updates (message and thought chunks, tool calls, the plan, mode and usage), and permission requests go to the editor for approval.
- **`nool code voice`: voice mode.** Speech-to-text and text-to-speech through local OpenAI-compatible endpoints (whisper.cpp for STT; Kokoro-82M or Speaches for TTS), with a zero-download fallback to the OS speech engine (`say` on macOS, `piper`/`espeak-ng` on Linux, `System.Speech` on Windows). Code blocks, diffs and formatting are stripped before anything is spoken. Verbs: `doctor`, `setup`, `speak`, `transcribe`, `config`; `/voice` in an interactive session.
- **More model providers.** Cloudflare Workers AI, AWS Bedrock and Mistral join OpenRouter and Ollama (`--backend openrouter|ollama|cloudflare|mistral|bedrock`, or `--model provider:model`). `nool code provider add|list|test|remove` stores keys in `~/.nool/credentials.toml` (mode 0600; an environment variable always wins) and checks them with one free request.
- **A saved default model.** `nool code model list|set|show` keeps the model the next runs use, globally or per repository (`set --repo`); `/model` switches it inside a session.
- **Notifications.** `nool code notify list|test|enable|disable|add|remove` sends a notice when a session's work is done, to sound, desktop, webhook (optionally HMAC-signed), Slack, Discord, Teams or a shell command. Configured in `~/.nool/code.toml` `[notify]`, or `/notify` in a session.
- **`nool code doctor`, `trust`, `mcp`, `plugin`.** See every MCP server, instruction file, skill, hook and plugin a session imports and why anything was skipped; trust a repository before its project-level MCP servers, hooks and plugins load; add catalog or custom MCP servers and sign in to OAuth ones (tokens go to the OS credential store); install Claude Code-format plugins.
- ASCII animations for session events in the interactive view.

### Changed
- **Licences are now signed by the Nool hub**, which also serves the installers. `curl -fsSL https://hub.nool.dev/install.sh | sh` installs the Community edition alongside the existing `https://www.nool.dev/nool-install.sh`.

### `nool code`: sandbox, tools and UX
- **Real toolchains work inside the sandbox.** A session's `shell` jail now writes the per-user temp and cache dirs your tools need (Xcode DerivedData, Swift and clang module caches, `~/.dart-tool`) and a shared, persistent build cache, `~/.nool/code-cache`, that Go, npm, pip, Gradle, Maven and `XDG_CACHE_HOME` point into. Checked against Rust, Go, Node, Bun, Python, uv, Swift, Xcode, C/C++, Java, Kotlin, Gradle, Maven, Ruby, Zig, Dart, Elixir and OpenTofu. Unix sockets work under the worktree and the private `$TMPDIR` (local test servers, a private ssh-agent), never host sockets such as Docker's. The completion check's test runs use the same jail.
- **Choose your sandbox level** with `[sandbox]` in `~/.nool/code.toml` (user-level only; a repository cannot widen its own jail): `write_paths = [...]` adds writable roots, `network = "off"` turns loopback off too, and `mode = "off"` runs commands unjailed. Loopback is on by default, so integration tests and build daemons (mix, gradle's daemon, sccache, `pytest-rerunfailures`) just work; the outside network stays off and Nool's console ports (4001, 4002) stay unreachable. `network = "localhost"` is still accepted as the default spelled out.
- **Refusals explain themselves.** A refused command ends with a `[sandbox]` note naming the writable roots and the setting that widens them, and the TUI shows the same warning. Denials start with `denied:` and say what to do instead; the agent looks for an allowed alternative, otherwise asks for exactly what it needs and keeps working on the rest.
- **`Stop` hooks no longer reopen a verified goal.** Once the completion check passes, a `Stop` hook still runs, but its block is reported as a notice and the engine lands the goal itself.
- **The agent can run `nool` commands.** A plain `nool …` line in `shell` runs as the session's agent: reads always, other commands (`task create`, `learn`, `bug report`, …) by mode, and commands that land or undo work (`solidify`, `try promote`, `checkpoint`, `push`, …) always ask. Previously every state-changing nool command was refused.
- **Nool-first orientation.** The agent reaches for Nool's context, grounding, blast-radius and findings tools before `grep`. `grep` skips hidden tool and editor directories; `list` counts hidden entries and shows them only with `hidden: true`.
- **Cleaner output.** Tool lines name the command and its result (`✗ shell xcodegen generate — exit 70`, `⊘` for refusals), and a successful command shows its last meaningful line instead of `exit 0`. `--exec` without an API key fails fast with the fix, and a rejected key says so. Budget, kept-branch and headless-verified outcomes name the next command.
- **TUI.** Slash commands and their arguments autocomplete with Tab (`/mode`, `/model`, `/attach` session ids, `/voice`, custom commands and skills). `/changes` (Ctrl+G) opens a change explorer: every file the session edited with A/M/D, +/− counts, its checkpoint, and the file's diff.

### Fixed
- `nool admin account activate`, `sync` and `trial` now work in any directory, not only inside a Nool repository, so a licence can reach a new machine before its first repo.
- `nool upgrade` keeps the edition you're running: a Team or Enterprise binary no longer downgrades to Community.
- Paying customers are no longer pointed at a trial. When your licence covers a higher edition than the installed binary, `activate`, `sync` and edition-only commands tell you to run `nool upgrade --edition <plan>`; a refused lease with a key present suggests `nool admin account sync`.
- A licence is no longer erased when a refresh is refused for a billing hiccup, such as a card being retried. Only an explicit revocation removes it; otherwise it simply runs to its normal expiry.
- Subscription changes that failed to apply are now retried instead of being skipped as duplicates.
- The installers now replace any older `nool` found elsewhere on your PATH (for example `/usr/local/bin` or `~/.cargo/bin`), so a stale copy can't shadow the new one. `scripts/install.sh --no-update-others` opts out.

## [7.9.2] - 2026-09-22

### Fixed
- `propose --as-agent <label>` was refused by the label's own lease on single-file proposals.
- A multi-file proposal is now checked against other agents' leases exactly as a single-file one is.

## [7.9.1] - 2026-09-22

### Fixed
- `nool code` checkpoints no longer name files `propose` refuses (a worktree's own `.nool/` state, collapsed untracked directories) in repositories whose ignore rules were never landed, and never write Python bytecode into the worktree.
- A test run that collected nothing now reads "ran no tests: unchecked" instead of failing the completion check or minting a passing `unit-tests` attestation. Skipped checks (config files, unknown types, TypeScript without a tsconfig, Go outside a module) say "Unchecked: no tests ran".

## [7.9.0] - 2026-09-22

### Added
- **`nool code`: a headless coding harness** (Community). `nool code --exec "<goal>"` runs a goal on a model through Nool's session engine in a `nool try` worktree under its own lease, and lands it only when Nool's completion check passes: a full-mode checkpoint, the affected tests run in a write/network jail, the task's acceptance criteria (`--task`), and try-impact readiness. It then promotes, records a signed `goal-complete` attestation and finishes the task. Exit codes: 0 verified, 2 blocked, 3 lease conflict, 1 paused or failed. `nool code --serve` runs the per-repo session API; `--list` lists sessions. Sessions can never write `.nool/` or `.git`, and raw git history verbs and state-changing `nool` verbs are refused.
- `nool debug blast-radius --json`, `nool try new --json` and `nool try promote --json`.
- **Lease holders are named.** A declared agent label is recorded with its leases: `nool announce status` shows `agent-a (1a2b3c4d)` and `nool discover conflicts` names the holder (`agent_label` in JSON).

### Changed
- `nool try promote` exits 3 on a merge conflict (`MERGE_CONFLICT`); `try discard` of a missing branch exits 1.
- Test selection is honest: package-scoped `cargo test -p`, an explicit run-all mode for unknown footprints, and zero collected Python tests never count as a pass.

### Fixed
- `propose` prechecked only the primary file of a multi-file proposal; every file is now prechecked, and `nool query validate` exits 2 on a syntax error.
- `nool init` no longer leaves a repository-wide lease behind when its import cannot seal (e.g. no git `user.name`/`user.email`).
- `propose --all` kept negated ignore rules.

## [7.8.1] - 2026-09-16

### Fixed
- `nool push` with steering enabled recomputed the steering rollup once per unpushed knot and could run for over an hour on a large backlog; it now computes it once per push.

## [7.8.0] - 2026-09-16

### Added
- **Incremental admission control.** The propose-time gate derives the blast envelope from the affected symbols instead of loading the whole graph, reports the contracts a change threatens (asserted facts, invariants, attestation obligations, steer-sensitive paths) in `propose --json`, and resolves a deterministic evidence plan for the change. Relational invariants are scoped to the proposal's region.
- **Per-stage timing:** `propose --json` emits `proposal_stages` with millisecond timings for each gate stage on propose and solidify.
- **A resumable `nool init`.** Each onboarding phase records its own completion, so a killed `init` resumes where it stopped, and every phase reports progress even when output is piped.

### Changed
- `[analysis] field_signal` (default off) takes whole-graph spectral analysis off the propose path; it remains in `debug blast-radius` and `insights`.

## [7.7.0] - 2026-09-15

### Added
- **Value receipts on human terminals.** `solidify`, `propose`, `try`, `work`, `task`, `checkpoint`, `blast-radius`, `doctor`, `merge`, `explain`, `insights`, `status`, `workspace` and `announce` show what landed, what it protected and what to do next. Agents, pipes and CI keep the compact form; `solidify`'s compact headline is now `outcome=ok knot_id=<id> title="…"`.
- Ghost runs build only the test targets that hold the selected tests and have their own timeout (`NOOL_GHOST_RUN_TIMEOUT_SECS`, 600 s floor); a timeout is reported as such, not as a failing change.

### Changed
- The seal trusts a Full validation `propose` already recorded instead of re-running it, cutting a one-file full-mode knot from minutes of redundant testing.

## [7.6.0] - 2026-09-14

### Added
- **Module-altitude architecture review** and **enforced module invariants:** accepted module assertions become `module_depends_on` / `module_must_not_depend_on` rules that gate proposals at the seal.
- A structural coupling metric (cross-module dependency ratio) for steering and dynamic quorum.
- Traceable `insights` health-grade deductions.

### Changed
- The seal graph, discovery and bootstrap skip generated, minified and vendored assets.
- Blast radius's semantic field is computed from the entity graph.

### Fixed
- Uncommitted architecture decisions on unbound subjects no longer collide on one identity.

## [7.5.0] - 2026-09-14

Binaries: https://github.com/nool-inc/nool-cli/releases/tag/v7.5.0

The dependency graph becomes current and symbol-granular. Supersedes 7.4.0,
whose archives were built but never released; its minisign pinning ships here.

### Added
- **A symbol-granular entity graph, maintained at the seal.** One sealed file is one unit of work: its content is re-parsed and the facts it contributes are reconciled against the graph. A file `Owns` each definition it holds, `Uses` the specific definitions it names in the files it imports, and an interface or base-class method `Calls` the same-named method of every implementing type. `nool query context <path>` reaches the symbols an agent actually asks about.
- **`nool debug blast-radius --symbol <name>`** lists the consumers of that one symbol rather than every importer of the file that declares it; `--symbol path#Name` anchors on one declaring file. A file the graph holds no symbol-level facts for falls back to file-level dependents and says so.
- **Symbol facts for every built-in code language.** Go same-package references, Swift same-module types, Elixir `alias` and Erlang `-import` / `mod:fun()` now produce edges, with exact-case probes on case-insensitive filesystems. Config and markup formats keep their file entity and import edges and contribute no symbols.

### Changed
- **Blast radius reports the dependents closure, not everything that landed later.** In a linear timeline the raw causal set was simply all subsequent history. Descendants are now narrowed to the knots touching the target or one of its dependents; the rest are counted and named as such.
- **A full graph rebuild is the per-file seal pass run over the tree.** `nool admin reindex-graph`, `nool init` and standalone `nool solidify` derive the same facts the seal does and retire what deleted files left behind, so an incrementally maintained graph and a rebuilt one agree.

### Fixed
- **The seal did not fence a sibling label's lease.** A proposal admitted under `--as-agent me` sealed straight through a lease announced as `--agent-id other` on the same file. A declared label now owns only itself, plus the environment's label when one is set.
- **Edges an edit removed survived until the next full rebuild.** A dropped import, a deleted definition and a retargeted `impl` now leave the graph with the knot that removed them, their history interval closed so an as-of query still sees them where they were true.
- **`nool query context` presented an echoed heading as a result.** An unresolvable target now says so and exits non-zero unless `--skeleton` or `--include-runtime` can answer from the file or the knot itself.
- **`nool query materialize` printed a bare header for any multi-file knot.** Every file of a Synthesis knot is now printed, and a knot carrying no file content says so.

### Distribution
- Community archives are published on `nool-inc/nool-cli` from 7.3.0 on; www.nool.dev/artifacts routes by version. Every release carries `SHA256SUMS` and `SHA256SUMS.minisig` (public key `RWT0vGBCEIz27HfLSal/dVFhklQJmgDGIIA9mq9O7MhtUdSiawHtyn9J`).

## [7.3.0] - 2026-09-10

Binaries: https://github.com/theswiftway/nool-cli/releases/tag/v7.3.0

The Community / Team / Enterprise split. This is the first release whose
archives carry the edition in the name: `nool-7.3.0-community-<target>`.

### Added
- **Three editions from one source.** Community (free forever, 1,000 knots a rolling month, one seat, one device), Team (fleets, council, steer, playbooks, announce/leases, personas, eval, PR summaries, exploration, GitHub/Jira import, MCP handoff) and Enterprise (Team plus workspace roll-ups, audit, commit templates, governance packs, contracts, plugin install, `console --serve`, air-gapped `nool.lic`). The paid surface is compiled out of Community, not switched off at runtime.
- **`nool version` and `nool status` name the edition** you are running.
- **Exit code 4 with an upgrade hint** instead of a usage error. `nool fleet` on Community prints ``fleet` is in Nool Team → nool admin account trial · nool.dev/pricing`; `--json` gives `{"outcome":"unavailable","reason_code":"EDITION_REQUIRED",…}`. Retrying unchanged never helps — treat 4 like 2 and 3.
- **`nool admin account trial [--email]`** takes an OTP-verified 30-day Team lease; **`nool admin team invite <email>`** and **`nool admin team list`** manage seats against the limit you bought (the hub returns 409 at N+1); **`nool upgrade --edition team|enterprise`** swaps in the licensed binary for your platform.

### Changed
- **A lapsed or revoked lease degrades to Community rather than refusing to run.** Your history stays readable and your working tree stays yours; previously a revoked licence was a hard stop indistinguishable from a corrupt install. Read paths — `status`, `log`, `query`, `context`, replay, blame — are never gated in any edition, and `task`/`thread`/`admin` lost their blunt trial checks because tasks are a Community floor.
- **A licence is bound to the machine that activated it.** Exceeding your device limit now fails activation with a clear message instead of warning and continuing.

### Fixed
- **`nool task list` no longer lists tasks replay cannot reach.** It read SQLite metadata directly while `task show`/`pick`/`cancel` resolve through the replay engine, so a repository carrying deferred history could show hundreds of tasks — some as InReview or Claimed — that then reported "Task not found".
- **`nool doctor` separates already-deferred history from newly-rejected knots**, so a familiar warning count no longer reads as a fresh regression.
- **`nool status` no longer advises merging a head replay will refuse.** A second head that is itself a `doctor:consolidate-heads` knot drew the generic "merge before release" line; merging it again only produces another rejected knot.

## [7.2.0] - 2026-09-06

Binaries: https://github.com/theswiftway/nool-cli/releases/tag/v7.2.0

### Added
- **`nool fleet capacity`**: report the wave-concurrency ceiling for this machine and budget without planning anything — each probe's width (CPU, memory, budget), which one binds, and the `[fleet]` settings that produced it.
- **`--width auto`** on `nool fleet plan`, now the default. Derived from usable cores (minus `[fleet] reserved_cpus`), available memory over `memory_per_agent_mb`, and the remaining `budget_usd_per_day` over the builder's `per_run_usd`. Precedence is `--width` > `[fleet] width` > `auto`. The `Ceiling:` line and the `--json` `width_decision` name the binding constraint.
- **Provider rate limits as a capacity dimension**: `[fleet] provider_requests_per_minute` and `provider_tokens_per_minute`, divided by what one agent draws. Undeclared limits do not bind.
- **`[fleet] launch_stagger_ms`** (default 250) rate-limits the ramp so a wave's startup allocations do not land in the same instant.

### Changed
- **Admission control**: capacity is re-measured before every wave rather than once at the start, since memory moves while a fleet runs. A pinned `--width` shapes the plan but does not raise admission.
- **The executor declares what a unit of concurrency costs.** Vendor-CLI backends are subprocesses with their own Node/V8 heap and declare ~512 MiB; the in-process `host` backend declares negligible, removing memory from the ceiling entirely.
- `fleet plan --width` was previously a hardcoded 8 — the same number on a four-core laptop as on a 64-core builder.
- **Documentation synced to the 7.2.0 command surface**: `Skills.md` and `skills/nool-commands/{SKILL.md,Commands.md}` are now the authored reference shipped with the CLI (previously a separate, stale 5.9.1 write-up); `README.md`, `CLAUDE.md` and `docs/index.html` state 7.2.0. `Commands.md` is added here for parity with the published docs.

### Fixed
- `nool query context` traverses structural and semantic edges, not `DependsOn` alone. A file reaches the symbols it defines by `Owns`, so a file-level query returned the file and nothing else while the symbol-level query answered correctly.
- Entity edges are stored one row per fact: repeated discovery passes no longer inflate the graph with duplicates, and a reindex no longer drops entities it should have kept.
- Lease supersession is applied correctly.
- `nool admin plugin init` scaffolds against the SDK vendored in the release archive, searching upward for `sdk/`, instead of emitting a `crates.io` dependency that cannot resolve (Nool's crates are `publish = false`).

## [3.2.0] - 2026-05-24

### Changed
- **Documentation Sync**:
  - Updated `README.md`, `Skills.md`, `CLAUDE.md`, and `skills/nool-commands/SKILL.md` to match the installed `Nool CLI v3.2.0` command surface.
  - Corrected stale examples for `nool announce intent`, `nool thread create --name`, `nool thread status --name --status`, `nool task pick --id`, `nool task finish --id`, and `nool debug bisect --bad`.
  - Removed outdated references to proposal and discovery flags that no longer match the generated help output.

## [2.3.5] - 2026-05-22

### Added
- **Manual Plugin & Policy Management**:
  - Added `nool admin plugin install <path> [--policy]` to allow manual installation of WASM plugins and policies.
  - Added `nool admin plugin uninstall <name> [--policy]` to allow manual uninstallation.
  - Added `nool admin plugin list` to view all active governance and language plugins.
- **Multi-Stage Lifecycle Hooks**:
  - Implemented `PrePropose`, `PostPropose`, `PreSolidify`, and `PrePush` stages in the Aram governance substrate.
  - Aram policies now receive the current `LifecycleStage` via the updated WIT interface.
  - Added **Installation Hints**: Automated hints for missing hook-required policies.
- **Agent Persona Hardening**:
  - `nool propose` now supports non-blocking **Agent Auto-Justification** when blast-radius warnings are triggered.
  - Added `--justification` flag for manual causal reasoning during proposals.
  - Improved persona prioritization from `nool.toml`.

## [2.2.4] - 2026-05-21

### Added
- **Source-Derived Thread Summaries**:
  - `nool thread show <name> --full` now includes touched paths, directory footprint, AST-aware public API hints, and dependency signals.
  - Added **Internal Dependency Map** to visualize relationships between files touched within a thread.
  - Added **Transitive Dependency Closure** (via `ImpactAnalyzer`) to identify contextually related files outside the current thread.
  - Upgraded `ImpactAnalyzer` with language-specific resolution heuristics (Rust crates, group imports, naming conventions).
- **Git Index Escape Hatch**:
  - Added `nool untrack <path>...` as the Nool-native replacement for `git rm --cached`.
- **Binary Size Optimization**:
  - Implemented aggressive size reduction strategy: Fat LTO, single codegen units, size-optimized levels ('z'), and abort-on-panic behavior.
  - Pruned heavy dependency features in `tokio`, `wasmtime`, `lancedb`, and `async-stripe`.
  - Binary size reduced from 166MB to ~115MB.
- **Multi-Platform Release Support**:
  - Enhanced release scripts with cross-platform `sed` compatibility and support for multiple Rust targets.
  - Automated packaging for macOS, Linux, and Windows with SHA256 checksum generation.

### Changed
- **Proposal Ergonomics**:
  - Added `nool propose --all` to stage modified, deleted, staged, and untracked Git worktree paths without repeating `--path`.

## [1.31.0] - 2026-05-11

### Added
- **Auto-Sync Background Daemon**:
  - `nool bridge watch` now spawns a detached background process for continuous replication.
- **Ephemeral Branching (nool try)**:
  - Verified and stabilized `nool try` for safe, isolated experimentation.
