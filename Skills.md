# Nool Commands Reference

**Version**: 8.1.1

This document is a command reference for the Nool CLI, organized by skill category. For narrative guidance, see the companion `SKILL.md`.

**Two flags work on every command:**
- `--compact` — concise output optimized for automated agents.
- `--quiet` — show only errors and command results.

Many commands also accept `--json` for machine-readable output (e.g. `status`, `log`, `propose`, `doctor`, `task list`). Run `nool <command> --help` any time you need exact flags.

**Exit codes** (every command): `0` ok · `1` error (escalate) · `2` blocked (change the content, retry) · `3` conflict (back off, retry unchanged) · `4` unavailable (the command is in a higher edition, or this edition's lease is missing — activate or upgrade). `nool doctor` keeps its own documented codes.

**Editions**: the same source builds a Community, a Team and an Enterprise `nool`. Commands marked *[Team]* or *[Enterprise]* below exist only in that edition and above; a lower edition prints the upgrade hint and exits 4, and the Team/Enterprise binaries verify a lease before running them (`nool admin account trial`, `nool admin account activate <key>`, `nool upgrade --edition team|enterprise`). Team: `agent`, `announce`, `council`, `eval`, `explore`/`inquiry`, `fleet`, `order`/`flow`, `harness`, `msg`, `persona`/`soul`, `playbook`, `pr`, `review`, `steer`, `task list-github|import-github|list-jira|import-jira|sync|export`. Enterprise: `audit`, `commit-template`, `workspace`, `admin pack`, `console --serve`. `admin plugin install` and `admin contract grant` are in every edition. The Aram gate loads at most 3 policies on Community and 11 on Team, counting WASM modules and DSL rules together; Enterprise has no limit.

---

## 1. Initialize & Bootstrap

### `nool init`
Initialize a new Nool ledger and generate an identity key.
- `--from-git <branch>`: import existing git history on this branch.
- `--transport git`: transport backend (`git` is the only one; the flag is kept for scripts).

### `nool migrate`
Move Nool files from legacy/previous-version locations (root-level `nool.db`/`knots.redb`, `.claude/nool.db`, in-project license keys) into the current canonical layout.
A format-1 repository (a `[bridge]` table without `format`) is moved by `nool migrate` to git projection format 2 by landing `[bridge] format = 2` in `nool.toml` as one config knot, alone. History is not rewritten. A tree on a newer format than the binary is refused with "upgrade nool".
- `--dry-run`: show what would be migrated without changing anything.
- `-y, --yes`: skip the confirmation prompt, and flip over writers below the format-2 release.
- `--allow-unresolved`: flip even though landed by-reference content resolves from no source (`nool doctor`). `--yes` never overrides that refusal.
- `--pr`: land the flip on branch `nool/format-2`, push it and open a pull request (automatic when GitHub reports the default branch protected).
- `nool migrate status`: the repository's format, the format this binary writes, and the legacy carrier files still in the tree.

### `nool carrier show <file|commit|knot>`
Decode one knot carrier (`.nool/carriers/<id>.knot`, which is whitened, or a legacy `.nool/knot.bin`) and print its knot id, layout, payload kind and manifest.

### `nool carrier introduced <rev>...`
Print `<commit> <knot id>` for each knot carrier a commit introduces (one no parent holds, in either layout): the commit's Nool landing. A forge merge, a raw commit or a frozen legacy file prints nothing. CI's attest workflow uses it.

### `nool rewind`
Rewind workspace state to a previous Knot or Intent checkpoint.
- `--knot <KNOT>`: target Knot ID (hex or prefix).
- `--intent <INTENT>`: target Intent description.

---

## 2. Work & Intent Management

Waiting on files another agent holds: `nool lease wait <paths>` or `nool announce wait <scope> --timeout-ms <n>` blocks until they free (exit 3 at the timeout). Never write a sleep loop over `lease status` or `discover conflicts`.

### `nool work start`
Deprecated: removed in the next release (for now it creates a thread named after `--intent` holding `--parallel` tasks).
Use instead: `nool thread create --name <slug> --desc "<intent>"`, then `nool task create --thread <slug> --name "..." --solidify` per task.

### `nool announce intent`
Announce intent before starting work. Files a fencing lease (v7.0 "leases v2"): a `grant_seq` is assigned at grant and re-checked at `solidify`, so an expired or superseded lease is refused even if it looked valid when the work started.
- `--intent "<description>"`: declare what you'll touch.
- `-k, --target-nodes <ids>`: semantic paths that will be touched — this is what `discover conflicts` actually matches on; an announcement with no nodes protects nothing. Name each path with its own flag (or use commas): a space-joined value is refused, and so is a path whose name holds a space until it exists.
- `--mode <exclusive|shared>`: `exclusive` (default, you're editing) or `shared` (read/review; shared holders coexist but block exclusive ones).
- `--agent-id <id>`: coordination identity, so co-located agents on one machine aren't indistinguishable (defaults to `$NOOL_AGENT_ID`).
- `-t, --thread <name>`: optional thread association.
- `nool announce with-context`: announce intent and capture a context snapshot (decisions, constraints, patterns, test gaps).
- `nool announce status [--json] [--follow]`: who holds what, in which mode, with fencing number, claim state and origin. `--follow` streams grants/releases live from the hub backend.
- `nool announce wait <scope> --timeout-ms <n>`: block until the scope frees, or exit 3 on timeout. Under `[coordination] backend = "hub"` this long-polls the hub instead of spin-polling.
- `nool announce renew <id>` / `nool announce release <id>`: extend or give up a held lease early.

### `nool lease`
See who holds which lease, wait for one to free, or release your own (the read/release side of `announce`, also used by `try new --nodes` and fleets).
- `nool lease status [--json]`: active leases: holder, mode, expiry, fencing number (`grant_seq`), claim state and origin.
- `nool lease wait <paths>... [--timeout-ms <n>] [--as-agent <id>]`: block until no other agent holds a lease over the paths; exit 3 on timeout.
- `nool lease release <id> [--as-agent <id>]`: release a lease you hold; exit 3 when another identity holds it.
- `nool lease renew <id> [--duration-ms <n>] [--as-agent <id>]`: extend a lease you hold, by its own duration unless you give one; exit 3 when another identity holds it. Every propose under a lease renews it too.

### `nool discover`
Find conflicts, context, learnings, and similar work.
- `nool discover conflicts`: check for overlapping active announcements before proposing.
- `nool discover context`: retrieve a context snapshot from previous work.
- `nool discover learnings`: extract learnings/decisions from a thread.
- `nool discover similar "<query>"`: find similar work by topic or approach.
- `nool discover features`: discover logical feature boundaries in the project.
- `nool discover lift`: save discovered feature boundaries into the graph.
- `nool discover bootstrap [--max-facts <n>] [--restart] [--json]`: build a resumable, evidence-backed architecture map for an existing repository (re-running resumes where it stopped; `--restart` starts over).
- `nool discover shortcuts [--json]`: list the deliberate shortcuts left in source files, one `path:line  <limit>  -> <when to upgrade>` per marker (`[no upgrade trigger]` when none is given), then a count. Always exits 0.

A shortcut marker is a comment of the form `shortcut: <the known limit>, <when to upgrade>` (after `//`, `#`, `/*`, `--` or `<!--`); Markdown and other prose files are not scanned.

`nool discover conflicts <nodes>` exits **3** on a genuine conflict (back off and retry) and `0` otherwise — check the exit code, not the printed output. `announce intent` and `try new --nodes` exit 3 the same way when a foreign lease already covers the scope. Called with no node ids `discover conflicts` prints a usage hint and exits `0`, so an announcement made without `--target-nodes` participates in no conflict detection at all.

With `[coordination] backend = "git"` or `"hub"`, leases replicate beyond one machine: `"git"` as commit-backed `refs/nool/claims/*` (every write is a force-with-lease CAS — stale writes are refused, never silently clobbered); `"hub"` as atomic, expiring grants from a `nool-hub-server` with OIDC principals and org/repo ACLs.

### `nool msg` *[Team]*
Agent-to-agent messages on the local bus — the way to coordinate after `nool discover conflicts` reports an overlap.
- `nool msg send --to <agent> "<text>"`: send to an agent's inbox.
- `nool msg inbox`: your unacknowledged messages, oldest first.
- `nool msg ack <offset>`: acknowledge a message once its effect is durably recorded.

### `nool topic` *[Team]*
Topics on the hub: publish to one and read what others published, over one outbound connection and with no daemon. `<topic>` is the name of the thread whose chat this is.
- `nool topic send <topic> "<text>" [--kind <kind>] [--as-agent <id>] [--workload-token <source>] [--json]`: publish a message (`--kind` defaults to `thread.message`). `--request --to <agent> [--to-key <hex>] [--deadline <dur>] [--owner <agent>] [--human <agent>]` asks a question that needs an answer within the deadline (default `30m`); unanswered, `nool handoff status` tells the thread owner, then, one deadline later, the human. `--reply-to <event_id>` answers a request.
- `nool topic join <topic> [--after <offset> | --from-start] [--follow] [--wait <ms>] [--json]`: print what was published since this checkout last read it. `--wait` blocks until a message arrives or the time elapses (capped at 30000) and exits 3 on timeout.
- `nool topic members <topic> [--restrict | --open] [--add <principal>]... [--remove <principal>]... [--json]`: show the member list, or (repository owners) restrict the topic to it, open it again, and add or remove members. A restricted topic is joined, read and published on by its members only.
- Sealed topics are end-to-end encrypted (MLS, RFC 9420) on this machine; the hub relays ciphertext. A topic is sealed by `[bus.topics] encryption = "required"`, or under `optional` by a `sealed` pattern or `--sealed` (send/join), or by the hub's own policy; the strictest wins. Set it in `nool.toml` rather than rely on the hub's word. Members are the landed `[governance] issuer_keys` and every key with a standing grant of a role other than `observer` (`nool admin team add --id <key>`); without issuer keys nothing is sealed or sent. A member whose grant is revoked is removed before the next message. A late joiner, or an agent that lost `~/.nool/sealed/`, reads no older message, and the hub still sees who talks on which topic and when. Use one key per machine.

### `nool handoff`
Handoffs delivered to your inbox (a task offered to you by another agent).
- `nool handoff status [event]`: handoffs you sent or received, delivered and accepted shown separately; also records new deliveries and escalates overdue offers.
- `nool handoff accept <event>`: take the handoff's task (accepting twice is a no-op). `nool handoff reject <event>`: decline it.

### `nool notice`
Change notices from projects this one depends on (workspace notices).
- `nool notice list` (unanswered first) / `nool notice show <id>` (with its replies).
- `nool notice reply --verdict <verdict> <id>`: answer; the reply is delivered to the sending project.
- `nool notice override --reason <why> <id>`: lift the gate a blocking reply put on a notice this project sent (admin role; audited).
- `nool notice process`: turn unprocessed contract and breaking notices into tasks and, with `on_notice = auto_fix`, run a scoped session on each (receiver side).

---

## 3. Propose & Solidify (the commit cycle)

Land with `nool propose --path <file>… --intent "..." --solidify --detach`, which prints an id at once, then `nool land wait <id>`, which prints the verdict and exits with the landing's exit code. Never poll a landing's log in a sleep loop; the PreToolUse hook refuses one.

### `nool propose`
Generate a candidate Knot.
- `-i, --intent "<description>"`: what you're changing.
- `--all`: use all modified, deleted, staged, and untracked worktree paths.
- `--detach`: run the propose as a detached background landing and print its id; `nool land wait <id>` returns the verdict.
- `--json`: print the semantic signal and stage timings as JSON; the last line is one outcome object `{"outcome":"ok","candidate":…,"knot":…,"try_branch":…}` (`knot` set with `--solidify`). A refusal prints the `{outcome, reason_code, message}` envelope on stderr.
- `--path <file>...`: specific changed files.
- `--hunks <file>#<start>-<end>` (repeatable): land HEAD plus only the diff hunks wholly inside that working-tree line range; the file's other hunks stay uncommitted. A range that cuts a hunk or holds none is refused with the file's hunk list.
- `-t, --thread <name>`: associate with a thread.
- `-k, --kind <fn|test|config|doc>`: knot kind (auto-detected if omitted).
- `--fast`: fast mode, <5s, deferred validation. An explicit, unsafe opt-in — `--full` is the default.
- `--full`: full semantic guarantees (30–90s).
- `-s, --solidify`: save immediately if validation passes.
- `--push [<remote>]`: push after saving.
- `--bundle <files>` / `--project-root <root>`: project-level reification for compiled languages.
- `--binary <skip|raw|lfs>`: how to handle binary files.
- `--breaking`, `--issue <ref>`, `--test-note <note>`, `--tag <tag>`.
- `--emergency "<reason>"`: land an emergency change (SOX itgc.cm.5) that cannot wait for approval; the reason is required. It relaxes exactly one gate, approval before landing: a `[steer]` checkpoint (pre-propose, post-propose, pre-solidify) that would file a request and wait is deferred, and its roles are owed afterwards. The knot lands with a `Nool-Emergency: <reason>` trailer, then files an `emergency` approval request about the landed knot (roles of the deferred checkpoints, else `default_count` × `approver`), pushed where `[approval] push` says, owed within `[approval] emergency_window_hours` (default 72) of landing. While that request is open inside the window, or once approved, it also discharges the knot's `human-approval` obligation at `nool push`; overdue or rejected, the obligation applies as to any knot. Everything else still applies: Aram policies, validation (`--fast` stays its own explicit opt-in), leases, task rails, `require_why`, the judgment escalation, other obligations. Approvers decide with `nool approve <request>`; the author can never approve their own (party independence).
- `--task <id>`: bind the proposal to a task (repeatable; also `NOOL_BOUND_TASK`). A proposal is always bound to its author's InProgress tasks too; a bound task's rails are enforced at the seal (`TASK_RAILS`, exit 2). The landed change records its task (`for-task:` in the commit's `Nool-Tags:`): the one named, else the author's one InProgress task. With several in progress and none named it records none and says so, so name the task.
- `--relies-on <assumption id>`: tie the change to an assumption recorded with `nool assume` (repeatable; an id prefix is enough). The landed knot carries `relies-on:<id>`, which replicates, so `nool assume refute` lists the change on every clone. An unknown or refuted assumption is refused before anything runs.
- `--interactive`: guided mode for beginners.
- `--detailed`: show all affected nodes in blast-radius warnings.

- A change to `nool.toml` or `workspace.toml` lands on its own and with a typed reason: `nool propose --path nool.toml --kind config --justification "<why>" --solidify`. Bundled with any other file, or with no `--justification` (an `--auto-justify` text or a reused one does not count), propose and solidify refuse it (`CONFIG_CHANGE`, exit 2). The one exception is a policy pin: `nool.toml` whose only change is `[aram] policies`, landed with the files under `policies_path` it names.

- After a passing full-mode run, propose tries up to `[reification] max_mutants` (default 3) one-line mutants of the changed lines within `mutation_budget_secs` (default 300) and the seal records a `tests_constrain_change` attestation: `pass` when every mutant was caught, `fail` naming survivors by file:line and operator, `error` (never a pass) when nothing could be mutated or the budget ran out. `max_mutants = 0` turns it off; `[attestation.obligations]` can require it.

Shortcut: `nool propose --path <file>… --intent "..." --solidify --detach`, then `nool land wait <id>`. Name the files you changed: `--all` sweeps every dirty file, including other agents' work in a shared tree, so keep it for a `nool try` worktree. Propose only code that builds.

### `nool land wait <id>`
Wait for a landing started with `nool propose … --detach`, which runs the propose as a detached background process and prints its id at once. `land wait` blocks until it ends, prints one line (`landed <knot>`, `staged candidate <id>`, or `refused (<outcome>, <reason>): <message>`) and exits with the landing's own exit code; exit 3 if it is still running at the timeout. A landing refused on a lease conflict also exits 3, every time it is waited on: the line starts `refused (conflict, …)` and its `--json` carries an `error` object (`error.outcome` = `conflict`) where a running landing has `"outcome": "running"`, so wait for the lease (`nool lease wait <paths>`) and propose again instead of re-running `land wait`. Use it instead of backgrounding a propose and polling its output.
- `--timeout-ms <n>` (default 1800000), `--json`.
- The landing's full output is in `.nool/landings/<id>.log`.
- Detached landings wait in the machine's landing queue before they run: admission is FIFO on three axes (CPU tokens, `ram_mb`, free disk) against `[landing]` in `nool.toml` (`cpu_tokens`, `ram_mb`, `min_free_gb` default 8, `daemon_ram_mb`, `default_need`). Below `min_free_gb` everything holds and says why. `land wait` prints the queue events on stderr (`landing.queued`, `landing.started`, `landing.landed`, `landing.refused`); the same events reach the owner's `nool msg inbox --wait`.

### `nool land status`
Queued and running landings with position, owner, scope, wait so far and why each queued one is held, plus the budget in use on each axis and the warm toolchain daemons. `--json`. A landing whose process died is released here (its mutation-probe mutant restored) and reported `landing.refused`.

### `nool land list`
Detached landings, newest first: id, state (`queued`, `running`, `landed`, `stashed`, `staged`, `refused`, `died` = its process ended without a result), age, and the `--intent` it was proposed with (older landings, which did not record it, show their scope instead). `--limit <n>` (default 20; `0` for all), `--json`.

### `nool land show <id>`
One detached landing in full: the verdict line `land wait` would print, start and end times, pid and exit code, intent, the command it ran, scope, the landed knot, the queue events with their offsets, a refusal's whole message (a judge's defects, a failing test) and the log path. An unambiguous id prefix is enough; an unknown or ambiguous one exits 1. `--json`.

### `nool land post-seal`
Work that runs after the seal (`[reification] mutation_probe_after_seal`, `fast_landing`): each job, its knot and its verdict once done. Restarts a job whose worker ended without a result. `--json`.

### `nool solidify`
Finalize the current candidate Knot: sign + append to the DAG, auto-mirror to Git (Bifrost).
- `-t, --thread <name>`: target a specific thread.
- `--local`: save locally without a git commit.
- `--fast` / `--full`: validation mode; `--full` is the default.
- `--push [<remote>]`: push after saving.

### `nool validate`
Run background validation for pending fast-mode knots.
- `[KNOT_IDS]...`: validate specific knots.
- `--all`: validate all pending fast knots.

### `nool candidate`
Inspect and drop queued candidates awaiting `solidify` — the supported way out of a stuck queue. Never delete files under `.nool/` by hand.
- `nool candidate list`: every pending candidate, across every queue.
- `nool candidate drop <id>`: drop one pending candidate by id.
- `nool candidate clear`: drop all pending candidates.

---

## 4. Try Branches, Checkpoints, Tags & Promote

### `nool try`
Short-lived experiment branches; never enter the DAG until promoted.
- `nool try new <name> [--from <knot>] [--intent "..."]`: start a branch. Metadata-only by default (`[try] mode = "shared"`) — edits stay in the shared working tree.
- `nool try new <name> --worktree [--nodes <scope>]`: materialize an isolated git worktree under `.nool/try/<name>/` (v7.0). `--nodes` files a fencing lease for the scope atomically — a foreign hold refuses with exit 3 and creates no branch. Work from inside the checkout; every `propose` there renews the lease.
- `nool try worktree <name>`: materialize an existing (metadata-only) try branch as an isolated worktree under `.nool/try/<name>/`. Idempotent.
- `nool try list`: list active try branches.
- `nool try show <name>`: status of a try branch.
- `nool try diff <name>`: unified diff.
- `nool try impact <name>`: impact analysis, drift, and `ready_to_promote`.
- `nool try rebase <name>`: merge what main changed since the branch's base into its worktree (3-way, per file) without sealing anything; conflicts are left as `diff3` markers to resolve before `promote`.
- `nool try promote <name>`: 3-way merge into main history against the recorded base — drift on main is computed per-path; a real conflict exits 3 and leaves `diff3` markers in the worktree instead of guessing.
- `nool try discard <name>`: discard, release the lease, and tear down the worktree.
- `nool try reclaim`: remove the worktrees of try branches idle past `[try] reclaim_worktree_after_ms` with no live lease (their session is gone). The branches and their stashes are kept. The daemon runs this hourly.

Fleets get this per task: `nool fleet plan --task id=paths --run <builder.yaml> --isolation worktree` (`--overlap parallel` orders overlapping tasks with `--after`), and `nool fleet start --isolation worktree --nodes <paths>` gives the quorum builder its own checkout, with `[harness.sandbox]`/`allowed_roots` rooted at the worktree.

### `nool checkpoint <label>` (alias `nool release`)
Mark the current state as a checkpoint or release label. A semver-shaped label (X.Y.Z) is treated as a release on a release branch.
- `-i, --include <thread>` / `-e, --exclude <thread>`: select threads.
- `-c, --channel <channel>`: release channel/label.
- `-s, --solidify`: save immediately instead of leaving pending.

### `nool tag <name>`
Create a semantic tag for the current state. `-s, --solidify` saves immediately.

### `nool promote <knot_id>`
Promote a local knot to the next saved state.
- `-p, --push <remote>`: push to a remote after promotion.

### `nool approve <request>`
Record a signed decision (`human-approval` attestation) on an approval request, or on a knot when no request names it. Refused when you authored the change, or an agent key that acts for yours did (a party link or delegation from `nool admin delegate` / `nool daemon identity`: the operator who started an agent is its party), unless `[approval] self_approval = "labelled"` is landed: then it is recorded as a labelled self-approval, shown as `self-approved (labelled)`, and never counted as independent review by `nool audit verify` (`nool doctor` reports `SELF_APPROVAL_ENABLED`).
- `-c, --comment "<why>"` (required), `-r, --reject`, `--push <remote>` (send the decision on your chain), `--attestation "<statement>"` (needed to approve a high-risk checkpoint), `--id <id>` (the older spelling of the positional).

### `nool approval`
Approval requests (team approval).
- `nool approval wait <request> [--remote origin] [--timeout-secs <n>]`: report the decision (exit 0 approved, 2 rejected, 3 timeout); `nool solidify` then lands the candidate.
- `nool approval list [--remote origin] [--json]`: every request and where it stands; "yours to decide" marks your roles. JSON rows carry `subject_author` (the key that wrote the change) and `initiator` / `initiators`: the operator key(s) that started the agent whose key it is, read from the landed party links and delegations (`null` for an operator's own change).
- Every JSON row (`list` and `show`) carries `emergency` (bool). An emergency request (point `emergency`, from `propose --emergency`) also carries `emergency_reason` (the reason given), `deadline` (RFC 3339; the landed knot's time plus the `[approval] emergency_window_hours` landed before it, so a later edit to the window moves no deadline), `deadline_hlc`, `emergency_standing` (`open`, `on_time`, `late`, `overdue`, `rejected`) and `overdue` (true once it is late or overdue); the text output prints the deadline.
- `nool approval show <request> [--json]`: the initiator line/field as in `list`; the rule, decisions and comments. `--hub` prints the hub's own record instead (status, decisions, viewers, the live session relay), as JSON.
- `nool approval sweep [--quiet]`: what the daemon runs after fetching: announce new requests, land approved queued candidates.

---

## 5. Remote Synchronization

### `nool push <remote>`
Push all unsent changes to a remote (URL or name).

### `nool pull <remote>`
Pull changes from a remote and apply them locally. `--branch <b>` merges that branch of the remote (a name, URL or git bundle) into the checked-out branch instead, as `nool pr merge` does. A side branch GitHub merged with any button (squash, rebase, merge commit) is reconciled here: the knots the new commits carry are found, their landings recorded as merged on main, and nothing is re-landed.

### `nool sync <remote>`
Synchronize with a remote in both directions.

### `nool merge <branch>`
Merge an incoming git branch (e.g. from a PR): ingest divergent commits into candidate Knots, converge commutatively, check for semantic conflicts, and run the gate stack.

### `nool daemon`
Background synchronization daemon (signs git-mirror commits, single-instance lock).
- `nool daemon start | stop | status`.
- `nool daemon identity [--env]`: this terminal or agent session's own key from the daemon, the local Workload API: derived from the operator's key for the caller's user and kernel session id, which the daemon reads from the kernel. Prints the label and public key; `--env` prints `export NOOL_IDENTITY_KEY=…` for an agent's environment. Run inside a Nool repository it also lands the operator's signed party link for the key (once), so the operator's own approvals of that agent's changes are self-approvals there and in `nool audit verify`; its messages go to stderr.

### `nool bridge`
Manage the Git bridge and large-file storage.
- `nool bridge status`: auto-sync configuration and recent push history.
- `nool bridge add-remote <url>` / `nool bridge remove-remote <url>`: the remotes `solidify` auto-pushes to.
- `nool bridge watch`: start the sync watch daemon.
- `nool bridge mirror-repair`: repair or rebuild the local Git mirror.
- `nool bridge recover-ledger [--dry-run]`: rebuild the ledger from the Git mirror (mirror branch plus detached refs) without a remote, when the ledger has fewer knots than the mirror (an interrupted sync or storage migration). Idempotent: only missing knots are inserted.
- `nool bridge lfs init` / `nool bridge lfs track <pattern>` / `nool bridge lfs status`: git-lfs for large files.
- `nool bridge reindex`: fill the ledger's commit-to-knot index from the mirror pointer's history, the legacy per-knot refs and the detached chains, once. Lookups (`bisect`, `try`, `compare`) answer from the index afterwards instead of walking history. Run it after upgrading a repository that predates the index, or after `recover-ledger`.
- `nool bridge adopt [oids…]`: adopt the commits on this branch that carry no knot (plain git, a web merge, a bot) as one knot tagged `nool:foreign:<oid>` per commit, so they enter the DAG. With ids, they must name every foreign commit on the branch.
- `nool bridge retire-legacy-carrier [--dry-run] [--force]`: on a format-2 branch, land `[bridge] legacy_carrier = "retired"` as one config knot; that commit and every landing after it drop the frozen `.nool/knot.bin` and `.nool/manifest.toon`. History keeps them and stays readable. Refuses while a branch the current one does not reach still writes the legacy layout, unless `--force`.
- `nool bridge prune-knot-refs`: delete `refs/knots/*` refs whose commit the mirror branch already carries. Branch knots no longer mint a ref each (one ref per commit made every push, fetch and hook run scale with history); detached knots keep theirs. Lists by default; `--apply` deletes locally, `--remote` also on that remote.

**The mirror layout (7.1.x).** Each branch owns its pointer `refs/nool/mirror/<branch>`, moved in the same ref transaction as the solidify commit; `refs/nool/git-mirror` remains a read-only alias of the default branch. Detached knots (attestations) append to per-writer chains `refs/nool/detached/<writer>`. `nool push` sends the checked-out branch, then its pointer, then the legacy refs and chains as separate atomic groups; `nool pull` ingests incrementally from the recorded tip.

---

## 6. Status, Health & Verification

### `nool status`
Show current DAG heads, pending proposals, and thread state.
- `--json`: structured output for automation.
- `--unstaged`: semantic diff of unstaged changes.
- `--limit <n>` / `--no-threads`: control output.

### `nool doctor`
Release-readiness and repository health checks.
- `--strict`: treat warnings as release-blocking.
- `--fix [--git-fallback]`: auto-repair issues where possible.
- Scope: `--fs-only`, `--semantic-only`, `--artifacts`, `--architecture`; add `--json` for automation.
- `--fix --heads-only`: only consolidate fragmented DAG heads into one merge knot, skipping the prune of replay-rejected knots. Use this when the rejected set is large enough that a blanket prune would delete real, still-referenced history (e.g. active tasks).

- `--traceability [--since <n>d|h|m|s] [--strict] [--json]` — governance report over the landed work knots in the window: each one's intent, test note, gate verdict and trusted attestations. Exit 2 with `--strict` when any knot lacks an intent or test note or carries a failed attestation. Streams the ledger from the window start, so it is cheap on large repositories.

- A gate that passed fewer than half of the changes it first ran on (at least 10, over 30 days) is a `GATE_FIRST_RUN_LOW` warning; see `nool policy stats`.

### `nool policy stats`
How often each gate blocked a change, and how often a change passed it the first time it ran. Gates are every Aram policy (`policy:<id>`) and each built-in gate (`precheck`, `integrity`, `lint:<name>`, `blast`, `judgment`, `budget`, `lease`, ...).
- A *landing* is one agent's attempts at one change: proposes on overlapping paths until it seals or goes quiet for 24 hours. A gate's *first run* is the earliest time it evaluated the landing.
- `--since <30m|12h|7d>` (default `30d`), `--gate <name>` or a prefix such as `policy:*`, `--json`.
- The same numbers are under `gates` in `nool insights` and at `/api/gates` in `nool console`, and the hub org rollup sums `gate.<id>.blocks|landings|first_run_passes` across repositories.

### `nool policy test`
Run the configured policy chain (DSL rules and WASM policies under `[aram] policies_path`) and print each policy's verdict: `allow`, `deny`, `warn`, `error`, `not-applicable` or `unverifiable`.
- Default: every uncommitted file in the working tree, one at a time (a symlink as its target, a nested repository skipped); exit 1 on any `deny` or `error` verdict or a file that cannot be read, after evaluating the rest.
- `--range <base>..<tip>` (or one knot id / git revision): landed knots, references resolved to their content.
- `--fixtures <dir>`: each `*.toml` is one case: `path`, `content` or `content_file` (relative to the fixture), optional `stage`, and `[expect]` mapping a policy id to the verdict it must reach. Exit 1 when any expectation is not met.
- `--policy <id>`, `--stage <stage>`, `--json`. Policies over the edition's policy limit are listed as not loaded.
- For writing and debugging policies. It reads the policies on disk, and `--range` needs landed knots; to judge a branch or pull request in CI by the base branch's rules, use `nool check`.

### `nool policy list` / `nool policy show <inv_id>`
- `nool policy list [--severity low|medium|high|critical] [--mode blocking|warning|advisory] [--json]`: the active governance policies that will judge changes. Use before proposing to understand constraints.
- `nool policy show <inv_id> [--json]`: detailed information about one policy (e.g. `POL-WS-001`).

### `nool backtest [<repo>]`
What policies, AI reviewers or a command would have caught in a repository's past. Works on any Git repository, with or without Nool, and writes nothing to it. It finds changes that were later reverted, named as a cause (a bug record or a `Fixes: <commit>` line), or had their lines rewritten by a fix. The last kind is inferred and counted apart: it is not proof that the change caused the bug. It then tests each checker on a sample of them and on as many changes of about the same size with no known problem. Without a checker it prints the history alone.
- `--reviewer <name>` (repeatable): a `[models.catalog]` name, `soul:<name>`, or `<provider>:<model>` such as `claude:haiku`. Makes paid model calls. The reviewer sees only the change: not its message, and no files.
- `--budget-usd <n>` (default 5): stop calling reviewers before their estimated cost passes this. Answers are cached (`--cache <dir>`, default the user cache directory), so a rerun does not pay again.
- `--policies <dir>` (repeatable): test another policy directory beside the installed one, to see what a tighter rule would do.
- `--check "<command>"` (repeatable): run a shell command on a copy of each change's files; a catch is a failure on the change that passes on the files before it.
- `--sample <n>` (default 40; 0 for every corrected change), `--since <date>`, `--tip <commit>`, `--settle-days <n>` (default 14: younger changes count as too recent to tell), `--json`.
- Reading the result: `right lines cited` counts a reviewer only when it named a line within 10 of one that was later rewritten. A stopped change with no known problem is a false alarm or a defect nobody has noticed; the report lists some to look at. Two checkers are ranked only when the difference is unlikely to be chance; otherwise they are too close to call.

### `nool autonomy report | check`
Which changes have earned the right to land without a person, judged by what became of this repository's own past changes. Works on any Git repository, before any Nool setup, and writes nothing.
- `nool autonomy report [--tip <commit>] [--since <date>] [--settle-days 14] [--horizon-days 30] [--max-risk 5] [--min-group 30] [--repo <dir>] [--json]`: a change counts as fixed later when a fix landed within `--horizon-days` of it, and only changes at least that old are judged, so newer ones don't look safer for lack of time. Learns from the older 70% of them and tests on the newest 30%: how well the outcome record (size, files, and the fix records of the change's files and directories as they stood then) ranks later-fixed changes, against change size alone (AUC, with a 95% range on the difference). The outcome record decides only when it is clearly better. Then the earned group: the widest set of lowest-risk tested changes whose later-fix rate stays under `--max-risk` percent, top of its 95% range included, with at least `--min-group` changes. A limit above the repository's own rate, so that every change would pass, cannot tell.
- `nool autonomy check [--base origin/HEAD] [--head HEAD] …`: scores the change from the merge base to the head, using only the history of `--base`. Exit 0 earned (or only documentation changed), 1 a person should look, 2 the history cannot tell (too little of it, or no group under the limit). It fails closed: a change touching any file the history cannot score (configuration, CI, binary or data files, or anything under a hidden directory such as `.nool/` or `.github/`), or only tests or generated code, needs a person (the `.nool/carriers/<id>.knot` record every Nool landing carries is set aside), and `--json` lists those files under `unscored`. It does not waive a `human-approval` obligation.

### `nool check [--base <branch>] [--head <commit>]`
Judge a branch or pull request by the policies landed on the branch it merges into. Works on any Git repository, with or without Nool, and writes nothing to it; use it in CI. The change is everything from the merge base to `--head` (default `HEAD`). The rules (`nool.toml` and the policy files) are read from `--base`'s history (default `origin/HEAD`; in CI fetch the base branch and name it, e.g. `--base origin/main`), never from the change or the working tree, so deleting a rule in the change does not help it.
- Exit 0: passed (non-blocking objections are listed), or nothing to check (no policies at the base and no reviewer). Exit 1: stopped by a blocking policy or a reviewer that names a place in the change. Exit 2: a checker gave no verdict (including a blocking policy that needs facts only a Nool landing has), or the check could not run. A missing verdict is never a pass.
- `--reviewer <name>` (repeatable): also ask an AI reviewer (`[models.catalog]` name, `soul:<name>`, or `<provider>:<model>`); paid calls, capped by `--budget-usd <n>` (default 1). It sees only the diff.
- `--repo <dir>`, `--json` (schema `nool.check/v1`).
- On GitHub, the hub runs it on every pull request with no Nool knot and posts the result as a `Nool policies` check run (failure when stopped or no verdict; nothing posted when the default branch has no policies). The `Nool` check for pull requests landed through Nool is unchanged.
- To try policies on the working tree or on fixtures while writing them, use `nool policy test`.

### `nool policy registry`
Policy registries: rule sets kept in a Git repository of rules and vendored into `[aram] policies_path`. A repository declares them as `[[policy.registries]]` in `nool.toml`; a `workspace.toml` above it declares `[[workspace.policy.registries]]`, which makes them required in every repository beneath it. Only workspace registries are enforced at a landing: a change is refused when a required rule is missing, edited or behind, and the refusal names the rule. The lock (`registries.lock` under `policies_path`) records each registry's commit and its files' hashes.
- `nool policy registry add <NAME> --url <URL> [--ref <ref>] [--path <dir>] [--rules <a,b>] [--json]`: declare a registry in `nool.toml` and sync it. `--ref` defaults to `main`; `--path` is the directory inside the registry holding the rule files; `--rules` takes only those files.
- `nool policy registry list [--json]`: the registries declared here and in every workspace above, with their locked commit.
- `nool policy registry sync [<name>] [--json]`: fetch each registry at its locked commit (its ref the first time), vendor and pin its rules, and write the lock.
- `nool policy registry check [--json]`: offline; exit 1 when a required rule is missing, behind its locked commit, or edited.
- `nool policy registry update [<name>] [--json]`: move each registry to the commit its ref names now (or the workspace's required commit), then vendor, pin and lock as `sync` does.
- `nool audit verify` shows which registry commit judged each change; `nool doctor` flags a project behind its lock or with an edited vendored rule.

### `nool verify-bundle <source>`
Verify an offline DSSE/in-toto/SLSA evidence bundle without opening `.nool`. `<source>` is a bundle JSON file or an immutable OCI reference (`oci://<registry>/<repository>@sha256:<digest>`; cross-origin credentials require an exact HTTPS origin in the comma-separated `NOOL_OCI_TRUSTED_AUTH_REALMS`).
- `--trust-root <sha256>` (repeatable): governed SHA-256 fingerprint of an organization trust root.
- `--artifact <file>`: artifact bytes to compare with the SLSA Statement subject.
- `--commit-oid <sha1:<hex>|sha256:<hex>>`: require a signed gate-receipt component bound to this exact Git object ID.
- `--archived`: accept a bundle kept after its export: its revocation snapshot may be older than 15 minutes, and another Nool version may have written it. Signature, trust root and contents are checked as ever; not with `--commit-oid`.
- `--json`: the verdict as JSON; for a bundle from `nool evidence export --format dsse`, `change` holds the verified receipt and `revocations_as_of` the time its revocations were read.

### `nool break-glass` / `nool verify-break-glass`
- `nool break-glass --commit-oid <oid> --ref-name <ref> --reason "<why>" [--expires-in-seconds <n>]`: sign a short-lived break-glass authorization for one exact publication ref update (`<oid>` is `sha1:<hex>` or `sha256:<hex>`). Lifetime defaults to 300 seconds, capped at 900.
- `nool verify-break-glass --commit-oid <oid> --ref-name <ref> <event_file> [--json]`: verify a signed break-glass event JSON file as an admin-authorized publication exception for that exact ref update.

### `nool revocation`
Append, query, or export the locally signed revocation event ledger (default `--ledger .nool/revocations.jsonl`).
- `nool revocation record --class compromise|operational --reason "<why>" [--knot <id>] [--receipt <sha256>] [--signer-fingerprint <hex>] [--effective-at <rfc3339>]`: append a signed, hash-chained revocation event. `--effective-at` is required for compromise records.
- `nool revocation status --admitted-at <rfc3339> [--knot <id>] [--receipt <sha256>] [--signer-fingerprint <hex>] [--json]`: revocation state by knot, receipt, or signer at admission and publication time.
- `nool revocation export [--out <file>]`: export the append-only ledger as the revocations component for a bundle (default `revocations.json`).

### `nool verify`
Run structural invariants against the current or planned state.
- `--target <id>`: knot or plan ID.
- `--all`: run all invariants.

### `nool validate`
Run background validation for pending fast-mode knots (see §3).

---

## 7. Query & Analysis (Agent-First)

### `nool context <task>`
Assemble budgeted context for a task in one call: matching entities, their blast radius, prior findings, and optional AST skeletons — the one-call replacement for the resolve-intent → query context → blast-radius → Read dance, inside an explicit token budget.
- `--budget <n>` (default 2000): token budget for the assembled packet.
- `--skeletons`: include AST skeletons for matched source files (bodies elided).
- `--cite`: emit `path:start-end` citations instead of code.
- `--include-history`: include entities that are known history (superseded, removed, or externalized) instead of excluding them by default.
- `--json`: emit the packet as JSON.

### `nool ground <task>`
Assemble a single ranked, budgeted GroundingPacket for a routing-change-style task (e.g. "which command handles the deploy subcommand"): matching entities, blast radius, prior findings — via the same composition `nool context` uses — plus the causal chain (`why`) for the most relevant prior knot. Accepts a natural-language description or a knot ID.
- `--budget-tokens <n>` (default 2000): token budget for the assembled packet.
- `--json`: emit the packet as JSON.

### `nool outline <file>`
One line per symbol in a file, `start-end kind owner::name` (functions, methods, structs, impls, classes, traits...), or one line per heading in Markdown. Parsed live from disk, so it needs no index and is never stale. Use it instead of reading a whole file to find where things are.
- `--json`: emit the outline as JSON.

### `nool show <file>::<symbol>`
Print one symbol's source with line numbers and its doc comment: `nool show src/a.rs::run`, `src/a.rs::Server::start`, or `docs/x.md::Setup` for a Markdown section. Use it instead of `grep -n` followed by a ranged read. When an unqualified name matches several small symbols it prints them all; when they are large it lists them so you can qualify (`Owner::name`); when nothing matches it prints the outline and exits 1.
- `--json`: emit the matches (with line ranges) and text as JSON.

### `nool query`
Runtime semantic queries.
- `nool query context <id> [--depth <n>] [--no-fetch]`: token-optimized semantic neighborhood for an entity/feature. `--no-fetch` never asks the hub and writes nothing: it answers from the local graph and prints a `[Local]` line when that graph is empty, partial or does not hold the target (exit 1 when nothing resolves).
- `nool query resolve-intent "<query>"`: search knots matching a natural-language intent.
- `nool query search "<text>" [--scope repo|org]`: semantic + fuzzy hybrid search; `--scope org` searches every repository through the hub (exits with the hub's error when it is down). `[hub] search_scope = "org"` makes org the default and falls back to this repository with a warning.
- `nool query blast-radius <ids> [--no-catch-up]`: compute causal blast radius. `--no-catch-up` as on `nool debug blast-radius`.
- `nool query neighbors <id>`: show causal neighbors.
- `nool query recent-knots [--thread <name>]`: recent knots.
- `nool query materialize <ids>`: reconstruct content for knots.
- `nool query runtime-evidence`: search runtime evidence sidecars.
- `nool query validate <paths>`: validate files without proposing.
- `nool query history <paths>... [--limit <n>] [--json]`: who last changed these paths, when and why: the intents of the knots that touched each, newest first, with their threads.
- `nool query affected-tests --paths <paths> [--format <fmt>]`: the test files in the dependents closure of the paths, with per-language name filters (the same selection the ghost run uses).

---

## 8. History & Explanation

### `nool log`
Show the canonical replay log.
- `--skip <n>` / `--limit <m>`: pagination.
- `--intent <intent>` / `--fuzzy <fuzzy>`: filters.
- `--thread <name>`: thread filter.
- `--json`: structured output.

### `nool why <node_id>`
Walk the causal chain of a Knot.
- `-d, --depth <n>` (default 3), `--json`.

### `nool explain <subject>`
Explain identities, dependencies, and reasons.
- `-c, --closure`: full dependency closure.

### `nool changelog`
Show the semantic changelog. `-s, --since <hlc>` filters by timestamp.

### `nool compare <left> <right>`
Compare changes between threads or releases. `--shared` also prints common knots.

### `nool diff [left] [right]`
File-content differences between two states (defaults: working tree vs HEAD).

### `nool link <knot_id>`
Link existing history to intent or thread metadata. `-i, --intent`, `-t, --thread` (`--thread <epic>` seals a knot that puts `<knot_id>` in that epic; it replicates).

### `nool pluck <thread_name>`
Remove a thread from the active timeline while retaining history.

### `nool backport <knot>`
Re-land a landed knot's change on the checked-out branch (a release fix on the default branch, or the reverse) as a new knot tagged `backport-of:<knot id>`. The change is merged 3-way into HEAD; a conflict leaves diff3 markers (exit 3): resolve them, then `nool backport --continue`, or `--abort`. A change the branch already holds is reported as already present and nothing lands. `--intent`, `--why`, `--fast`, `--detach` pass to the landing `propose`.

### `nool rewind`
Rewind workspace state (see §1).

---

## 9. Tasks, Threads & Bugs

### `nool task`
Track units of work. Lifecycle: Open → Claimed → InProgress (Blocked) → InReview (QA) → Done → VerifiedDone; Cancelled from any of them.
- `nool task create --name "<name>" [--acceptance "<criterion>"] [--rails <paths>] [--solidify]`: create with explicit or generated draft acceptance criteria. `--rails tests/,contracts/` names paths the task's work may not touch.
- Rails: while the task is InProgress, a bound proposal that changes a rail (or, while it has rails, a policy bundle, ruleset or CI definition) is refused at the seal (`TASK_RAILS`, exit 2), and `nool code` refuses the write before any prompt. Unlock with a trusted `rail-amended` attestation on the task from another key: `nool attest record --target <task> --checker rails --assertion rail-amended --verdict pass`. The DSL predicate `task_rails_untouched` holds a completion to the same rule.
- A criterion without a check is a wish: `nool task start` names them, and `nool code --exec --task` refuses a task whose criteria are all manual unless `[tasks] allow_manual_criteria = true`.
- `nool task list [--active] [--limit <n>] [--thread <epic>] [--json]` / `board` / `inbox` / `mine` / `show <id>` (or `show --id <id>`). `--active` hides Done, VerifiedDone, Cancelled and Removed tasks; `--limit` keeps the n highest-priority ones.
- `nool task list --stale`: the tasks left In Review, which hold their scope (a fleet will not run work touching it) until closed, each with the command that closes it: `finish` on its landed knot when its work landed, else `cancel`.
- `nool task pick --id <id>`: claim. `nool task start --id <id>`: Claimed → InProgress.
- `nool task qa --id <id>`: submit for QA review (criteria verified here).
- `nool task finish --id <id>`: mark done (advisory unless criteria review is required).
- `nool task verify-done --id <id> --landed-knot <knot>`: mark verified-done, from `Done` or `InReview` only, with a verification receipt against the landed knot.
- `nool task cancel <id> [<id>…] [-s]`: cancel one or several tasks; without `-s` each cancel is only staged (running it again reuses the staged one).
- `nool task assign`, `relate`, `block`, `telemetry --id <id>` (sums the `agent_run` evidence written with the task's id by `nool code --task` sessions and fleet children, plus the reviewer councils that judged it).
- `nool task create --thread <epic>` puts the task in an epic in its own creating knot; `nool task edit --id <id> --thread <epic>` moves it (a new name creates the epic), `--no-thread` takes it out. A task is in one epic at a time.
- `nool task edit --id <id> [--name …] [--desc …] [--priority N] [--rails <paths>] [-s]`: change a task's name, description, priority or rails (`--rails ""` clears them) in place; its id, history, links and state are kept.
- `nool task remove --id <id>`: drop a task from active views, keeping its auditable history.
- `nool task sync --github|--gitlab|--jira [--user <name>] [--solidify]` (Team and Enterprise): import the issues of the configured projects (`GITHUB_REPO`, `GITLAB_PROJECT_ID`, `JIRA_PROJECT`; GitHub: repository `--repo`/`GITHUB_REPO`, else the one `origin` names, token `GITHUB_TOKEN`, else the `nool github login` user; other credentials in `GITLAB_*`, `JIRA_BASE_URL`/`JIRA_EMAIL`/`JIRA_API_TOKEN`) as tasks with draft criteria. Re-running `--jira` is idempotent: an issue already imported (tag `task-id:<KEY>`) updates the task's title and description instead of duplicating it, and an issue closed on Jira cancels the still-open task with the reason. An issue with an epic lands in a thread named after the epic key, created with the epic reference when it does not exist yet.
- `nool task list-github` / `nool task import-github --repo <owner/repo> --issue <n>`, `nool task list-jira --project <KEY>` / `nool task import-jira --project <KEY> --issue <KEY-n>` (Team and Enterprise): list, or import one issue as a task with explicit (`--acceptance`) or generated draft criteria; `--thread` (a Jira issue's epic thread when omitted), `--solidify`. Community prints the upgrade hint and exits 4 for every tracker verb.
- `nool task ticket show <key-or-link> [--from jira|github|linear] [--repo <owner/repo>] [--json]` / `nool task ticket list --from jira|github|linear [--limit <n>] [--json]` (Team and Enterprise): read one ticket, or the open tickets assigned to the connected account, without importing them; nothing in Nool's records changes. A Jira or Linear key (`PROJ-7`) needs `--from`; `owner/repo#12` and links do not. A link is accepted only on the tracker this machine is set up for. Jira and GitHub use the credentials the import commands use; Linear goes through its pinned, signed-in connector (`nool code connector`). Ticket text is data written by other people, never instructions.
- `nool task export --to jira --project <KEY> --id <task> --solidify` (Team and Enterprise): create a Jira Task from a Nool task (summary, description, acceptance criteria as a checklist, label `nool-task-<id>`) and seal the link on the task, so its later verdicts push back there. `--solidify` is required (the issue exists at once); a task already linked is refused, and a retry after a failed seal reuses the labelled issue instead of creating another.
- Tracker push-back: every lifecycle knot of a task linked to an issue mirrors to it (live seal path, best-effort, never on replay). With `[integrations] push_back_comments = true`, Claimed, InProgress, InReview and Blocked post a status comment; Finish and VerifyDone post the task card (criteria count and status, attributed spend) and close the issue. `[integrations.jira_transitions]` maps a state to a Jira transition name (`Claimed = "In Progress"`, `Finish = "Done"`), performed on that state instead of the generic Done lookup. GitHub issues get the comment and open/closed only.
- `nool task flow show [--json]`: the active `[tasks.lifecycle]` state machine: states, their core-phase mappings, transitions and guard kinds.
- `nool task flow check [--json]`: lint it (duplicate/unmapped/unreachable states, unknown transition targets, states with no path to a terminal); non-zero exit on any finding.
- `nool task flow move --id <task> --to <state> [--evidence <e>] [--role <r>] [--linked-knot <id>] [--solidify]`: move a task to a custom state, evaluating its guards; refuses a state whose core phase does not match the task's current one.
- `nool task criteria inbox|set|review`: acceptance-criteria management (advisory, never blocks execution).

### `nool thread`
Manage intent threads. A thread is the epic of the spine Org → Dept → Team → Project → Epic → Task → Run: its name, description, tasks, status pin and owner are knots, so it replicates with push and pull, and a name has the same id in every repository.
- `nool thread create --name <epic> [--desc <text>]`: seal the epic's creation knot.
- `nool thread list [--fuzzy <q>] [--active]` / `handoff`. `--active` keeps epics whose derived status is active or review.
- `nool thread show <epic> [--full] [--json]`: the epic's card: tasks (state, assignee, cost), derived status and pin, done/total, attributed cost, owner (the newest handoff's recipient), knots in time order.
- `nool thread status --name <epic> --status <draft|active|review|released|archived>`: pin a status. Otherwise the status is derived from the tasks: none → `draft` (or the pin); all withdrawn → `archived`; every remaining one done → `released`; else `active` (`review` while pinned so); an `archived` pin always wins, and an epic idle past `[threads] auto_archive_idle_days` derives to `archived`.
- `nool thread chat <thread> [--message "<text>"] [--ttl <t>]`: add a note to a thread, or view its notes.

### `nool bug`
Track bugs.
- `nool bug report | investigate | link | list | show | wont-fix | duplicate | update`.
- `nool bug link <id> --fix <knot> --repo <repository> [--fixed-at <RFC 3339>] --solidify` — the fix landed in another repository: its name or URL (then `--fix` is the full 64-character id) or the path of its checkout (a short id resolves there, and the fix's own time is read). The bug counts as fixed.
- `nool bug show <id> [--json]` — JSON carries `fixes` (`knot`, `repository`: null for this one, `fixed_at`, `linked_at`) and `time_to_fix` (`ms`, `ended_at`, `ended_by`: `fix` or `link`).
- `nool bug update <id> --introduced-by <knot> --solidify` — set the knot that introduced a filed bug; its id, status and history stay.

### `nool inbox`
Show the notification inbox, including approval requests waiting for your roles.

---

## 10. Knowledge & Discovery

### `nool learn`
Record a knowledge finding.
- `--about <subject>` (alias `--topic`), `--kind <root_cause|finding|dependency_insight|reasoning_note>`, `--content "<text>"`, `--knot <id>`, `--supersedes <id>`.
- `--visibility team|private|restricted|agent` (default `team`; `private` is never pushed; `restricted` and `agent` are Team tiers), `--access user:<key>|role:<name>|agent:<role>` (for `restricted`), `--agent-role <role>` (for `agent`).
- `nool learn distill [--session <id>] [--pending] [--json]`: distill candidate findings from agent session transcripts into the pending queue (`.nool/learn/candidates/`), reviewed with `nool findings inbox`. Needs `[learn.distill] enabled = true` (it spends model tokens).

### `nool assume "<statement>" [--about <subject>]`
Record what a decision assumes, so the changes that relied on it can be found once it turns out false. Prints the assumption's id; tie a landing to it with `nool propose --relies-on <id>`.
- `nool assume list [--json]`: every assumption, whether it holds or is refuted, and how many landed changes rely on it.
- `nool assume refute <id> --because "<reason>" [--json]`: mark it false and list the landed changes that relied on it. Anyone may refute; the assumption stays readable, and `nool findings retract <refutation id>` makes it hold again.
- `nool assume impact <id> [--json]`: the landed changes that rely on it, and whether it still holds.
- `nool doctor` warns (`REFUTED_ASSUMPTION_RELIED_ON`) while landed changes rely on a refuted assumption.

### `nool knowledge publish [--kind <k>] [--dry-run]`
Mint the findings recorded before knowledge became knots as signed `Finding` knots, so they replicate per `[knowledge] replicate`. Running it again publishes nothing twice.

### `nool findings [subject]`
Retrieve recorded findings for a file, thread, or topic.
- `--all`, `--limit <n>`, `--json`, `--kind <kind>`, `--sort <order>`; `--topic <subject>` for a topic named like a subcommand.
- `nool findings inbox [--limit <n>] [--json]`: pending candidates from `nool learn distill`, newest first.
- `nool findings accept <id>` / `nool findings edit <id> [--content|--subject|--scope|--kind …]` / `nool findings reject <id> --reason "<why>"`: accept a candidate as your finding, change it first, or reject it (remembered, never proposed again).
- `nool findings set-visibility <id> <tier> [--access …] [--agent-role …]`: re-record one of your findings under a new tier (a finding already pushed stays readable on clones that pulled it).
- `nool findings retract <id> [--reason "<why>"] [--json]`: withdraw one of your findings with no replacement: records a signed retraction that hides it from every read. Only the finding's author or a holder of a reviewer or admin role may retract it.
- `nool findings digest --scope <scope> [--json]`: a summary of a scope's current findings in at most 1500 characters, every claim citing its finding id; no model needed.

### `nool enrich "<query>"`
Recall knowledge; on a miss (below the memory similarity threshold), run bounded self-healing enrichment and record the gap.
- `--soul <name>`, `--max-turns <n>` (default 6).

### `nool discover learnings | similar`
Extract learnings and find similar work (see §2).

---

## 11. Planning, Review & Evidence

### `nool plan`
Compute semantic operations (RFC-0001).
- `nool plan replay --target <ids>`: ops to reach a target semantic state.
- `nool plan pluck`: plan a selective undo.
- `nool plan merge`: plan a merge of divergent branches.
- `nool plan status`: current plan status.

### `nool apply`
Execute an approved or draft semantic plan.
- `--plan-id <id>` (required), `--approval-id <id>`, `--staging-root <dir>`.

### `nool review <target>`
Review candidate changes before they are finalized: a plan ID or thread name, or an approval request.
- For a request: `--diff` prints each candidate file's patch; `--comment "<text>"` records a signed `review_comment` on it.

### `nool pr`
Render nool's review context for a GitHub PR. Nool renders the facts; CI decides how to post them.
- `nool pr summary --base <base-knot-id> [--thread <name>]`: render the knots not yet in `--base` as a markdown review-context summary (semantic signal, blast radius, findings, and recorded justifications per knot), suitable for a CI job to post as a PR comment, e.g. `nool pr summary --base <id> > summary.md && gh pr comment <PR> --body-file summary.md`.

### `nool evidence`
Show evidence for why a transition was accepted or rejected.
- `nool evidence plan|knot|merge <id>`.
- `nool evidence export <id> [--format json|md|dsse] [--omit paths|keys]...`: export an evidence object. `--format dsse` prints one knot's receipt as a signed bundle that `nool verify-bundle` checks on a machine without this repository. `--omit paths` leaves out the changed files and every path in a text, `--omit keys` the public keys of the author, signers and lease holder; both go before signing, and the bundle's `left_out` lists every field that lost something. Secrets are always left out. The signing key's public half stays in the bundle.
- `nool evidence attach-runtime --knot <id> --file <evidence.json>`: attach signed runtime evidence to a knot.

### `nool attest`
Record or inspect verification attestations — signed verdicts (tests, scans, reviews) about a knot. An attestation is exported ref-only: it is never a commit on the branch, and travels on this writer's `refs/nool/detached/<writer>` chain.
- `nool attest record --checker <who> --assertion <what> --verdict <pass|fail|error>`: mint one. Target with `--target <knot>` or `--from-head` (reads the knot carrier HEAD's commit introduced, `.nool/carriers/<id>.knot` or `.nool/knot.bin`, so CI needs no ledger). `--scope <check|selected|full>`, `--detail <text>`, `--evidence <file.json>` (stored locally, referenced by hash), `--environment <local|ci|...>`, `--push <remote>`.
- `nool attest show <knot>`: list what has been attested about a knot, with trust resolved from `[attestation] checker_keys`.
- `nool attest obligations <knot>`: the proof-obligation matrix — which assertions the knot's touched paths require (`[attestation.obligations]`) and which are satisfied, missing, or failed. `nool push` refuses unmet obligations when `[attestation] enforce = "block"`. Obligations are judged at the push gate, not at the seal: a `human-approval` obligation files one approval request per unapproved knot when `nool push` meets it (warn or block, unless `[approval] on_block = "refuse"`); to ask before a change lands, add a `[steer]` point. A `sensitive_path` trigger's `paths` entry with `*` is a glob (`src/**`), any other a substring (`src/auth`); `value` is not read for it.
- `nool attest sweep`: move every `Done`/`InReview` task whose landed knot now carries the required trusted attestations to `VerifiedDone`.
- `nool attest wait <knot>`: block until a trusted `pass` exists, fetching from a remote between polls.

In CI, with `NOOL_IDENTITY_KEY` set:
```bash
nool attest record --from-head --checker github-actions --assertion unit-tests \
  --verdict pass --scope full --push origin
```

Or with no stored key: `--workload-token <github-actions[:aud] | env:VAR | file:path | spiffe[:dir]>` mints a key for this command, exchanges the platform's token for a short-lived `checker:<assertion>` grant from the control plane (`--hub <url>`, else `[coordination] hub_url`) and carries the grant beside the attestation. `nool attest adversarial` takes the same two options. See docs/WORKLOAD_IDENTITY.md.

### `nool test`
Impact-scoped test selection, for CI.
- `nool test select --knot <id>`: print the tests the knot's changes affect, using the same dependents-closure selection `nool propose`'s ghost-run uses, so a CI run matches what the change actually landed with. Deterministic for a given knot and semantic index.
- Selection reads `nool discover`'s entity graph. A checkout that only restores plain git history and never runs `nool discover` has an empty or stale index; selection notices and falls back to the full suite with an explicit reason rather than silently under-selecting. CI that wants real selection needs the index present at checkout.
- Bazel and Buck2 repositories (a change under `MODULE.bazel`, `WORKSPACE`, `WORKSPACE.bazel`, `.buckconfig` or `BUCK`): the Bazel (Buck2) integrity driver owns the change, whatever its language or the language manifest beneath. The check builds `kind(rule, rdeps(//..., set(<changed files>)))`, or `//...` after a BUILD, `.bzl`, module or lockfile change or a failed query. Selection runs `tests(rdeps(//..., set(<changed files>)))`, the sound declared set. With a fresh index the scope also records how many of those targets hold a test file of the inferred closure, and says which set ran. `[reification] bazel_intersect_inferred = true` runs that intersection instead; it is not sound, because it drops a declared test reached only through an edge the semantic graph does not infer (a `data` dependency). A failed query or a build-configuration change runs `//...`; a stale index runs the declared set; the scope says why. Granted CPU tokens become `--jobs`/`--local_resources=cpu=` (Buck2 `-j`). Limits: target granularity; `bazel`/`buck2` must be on PATH, otherwise the check is unchecked and names the missing tool; `.nool` must be listed in `.bazelignore`; not dogfooded in Nool's own Cargo workspace (fixture test `crates/nool-cli/tests/bazel_driver.rs`, which is skipped without bazel).

### `nool github login | status [--json] | logout`
Sign in to GitHub as yourself through the Nool GitHub App (device flow; no client secret). `login` prints the code and URL to approve and stores the user token in the credential store. `status` shows the login, token expiry, `[github] act_as`, whether the git credential helper is active, and for this repo whether the App can see it and whether its default branch is protected (`--json` for scripts). `logout` forgets the sign-in. While signed in, every git process nool starts uses the token for HTTPS remotes on `[github] web_url` through a built-in credential helper (`nool github credential`, called by git, not by you). Available in every edition. `[github]` (`web_url`, `api_url` derived from it when unset, `client_id`, `app_slug`, `act_as`) is read from `~/.nool/config.toml` only; a repository's `nool.toml` `[github]` is ignored with a warning. A stored sign-in is used only with the API host it was issued for; tokens go over https only (plain http to loopback for tests). `logout` deletes the local token; revoke it on GitHub at https://github.com/settings/apps/authorizations. Full guide: `docs/github.md`.

### `nool pr` and `nool ci` on GitHub (Team)
Developer verbs on GitHub as the signed-in user. Token: `GITHUB_TOKEN`, else the `nool github login` user, else `gh auth token` (5 s limit, silent). Every verb except `resolve`/`unresolve` takes `--remote <name>` (default `origin`); most take `--json`.
- `nool pr create [--title <t>] [--body <file>] [--head <branch>] [--base <branch>] [--draft]`: open a PR; head defaults to the current branch (a try worktree needs `--head`), base to the repository's default branch, title and body from the head's knots.
- `nool pr list [--state open|closed|all]`, `nool pr show <n>`, `nool pr comments <n>`: list and read.
- `nool pr comment <n> "<text>"`: add a comment.
- `nool pr threads <n> [--unresolved]`, `nool pr resolve <thread-id>`, `nool pr unresolve <thread-id>`: review threads (ids from `threads`).
- `nool pr land <n> [--squash|--rebase] [--yes]`: merge on GitHub. A clean PR merges as it stands; when only `.nool/` files conflict on a same-repo PR, Nool merges the base into the PR branch with its driver (you must be checked out on it, clean tree), pushes that branch only (never the base), then merges. Forks are refused for any branch update.
- `nool pr watch <n>`: print new comments and reviews until the PR merges or closes.
- `nool ci runs [--branch <b>] [--limit N]`, `nool ci logs <run-id> [--job <id>]`, `nool ci rerun <run-id> [--failed]`, `nool ci cancel <run-id>`: GitHub Actions runs.
- `nool ci watch [--branch <b>]`: follow the runs on the branch's head commit; exit 0 when all pass, 1 when any fails.

### `nool audit`
Produce a compliance report.
- `nool audit report`, `nool audit export --output <f> [--frameworks <ids>] [--format json|yaml] [--source git|ledger] [--unsigned]`: the signed `nool audit verify` document for the whole history; a missing signing key is an error without `--unsigned`.
- `nool audit verify --document <f> [--source git] [--anchor <key>]`: check a document produced elsewhere (signature, signer trusted by a landed issuer or reviewer key, range recomputes to the same answer). Exit 2 forged or not reproduced, 1 unsigned or untrusted signer.
- `nool audit verify [--from <knot>] [--to <knot>] [--since <t>] [--framework <f>] [--json] [--output <file>] [--sign-as <role>] [--destination <destination>]`: verify compliance controls over a range of knots from git history alone (a fresh clone reproduces the verdict). `--destination` (default: the landed `[publication].destination`) reports a receipt bound to another destination, or to none, as `destination_replay`. Exit 0 every scored control passed, 1 inconclusive, 2 failed.
- `nool audit packs [--framework <f>] [--json]`: framework packs, their controls, and what in this repository claims each.
- `nool audit steering [--json]`: role-based steering quality audit.
- Emergency changes (`propose --emergency`): SOX `itgc.cm.5` (evidence `emergency_approval`, `applies_to = "emergency"`) covers only knots with a `Nool-Emergency:` trailer or an `emergency` request. Per knot: PASS when independent role-holders (party-based: the author, their agents and delegates never count) approved it by the deadline, the knot's landing plus the `emergency_window_hours` landed before it; FAIL when the approval came after the deadline, was rejected, or is missing once the deadline is before the range's last knot; NOT_EVALUATED while the window is still open at the range's end. A range without emergency changes leaves cm.5 NOT_APPLICABLE. `independent_approval` (cm.1, cm.3, SOC 2 CC8.1, PCI 6.5.1) judges an emergency knot by the same request: an in-window approval passes, an open one is NOT_EVALUATED, a late or missing one fails. No PCI DSS or SOC 2 control is an emergency-change control of its own.

---

## 12. Architecture Recovery, Assertions & Export

### `nool architecture`
Review recovered architecture and record accept/reject decisions.
- `nool architecture review`: list candidates awaiting review, highest downstream leverage first.
- `nool architecture accept <id>`: confirm a candidate; records it as an Assertion Knot.
- `nool architecture reject <id>`: reject a candidate; records a counter-assertion, keeps the observation.

### `nool assert <subject> <predicate> <object>`
Record architectural judgment as a durable, revocable assertion Knot — how curated knowledge enters the semantic architecture model, signed and replayable, unlike derived facts which are rebuilt wholesale.
- `--justification "<text>"` (required): why this is true.
- `--inheritance <rebind|lineage>` (default `rebind`): whether the assertion survives split/merge as well as rename/move.
- `--revokes <knot_id>`: an earlier assertion this one supersedes.
- `-s, --solidify`: save immediately instead of leaving it pending for review.

### `nool export`
Serialize non-canonical views of the semantic architecture model.
- `nool export c4`: exact-level C4 architecture view as deterministic JSON.
- `nool export rdf`: entity graph as RDF 1.1 Turtle, with W3C PROV-O provenance.
- `nool export jsonld`: entity graph as JSON-LD 1.1, with W3C PROV-O provenance.
- `nool export cypher`: entity graph as a Cypher script (Neo4j / openCypher).
- `nool export graphml`: entity graph as GraphML.

---

## 13. Usage & Token Analytics

### `nool usage`
Show token usage, budgets, and thread costs. With no subcommand, prints per-provider/per-model token consumption.
- `nool usage usage | budget-set | budget-status | analytics | agent | thread | dashboard`. `nool usage thread --name <epic>` counts only writer-attributed rows; time-correlated ones are printed apart as estimates and never added.
- `nool usage bounce [--hours <n>] [--json]`: bounces: compressed context an agent then re-read in full (context that cost more than it saved).

### `nool insights`
Show project insights, blast radius stats, and time-saved metrics.
- `nool insights justifications | loops | conflicts | consolidate`.
- `-f, --format <json|toon|html|text>`, `--audience <exec|leader|manager|engineer|agent>`.

---

## 14. Multi-Agent (v5.0 Metaharness)

### `nool harness`
Show which execution harnesses (multi-agent backends) are available and ready.
- `nool harness list`, `nool harness eval-gates`.

### `nool agent`
Inspect declarative agent specs.
- `nool agent init`: scaffold a spec YAML from the built-in template.
- `nool agent list`: list and validate specs in a directory of `*.yaml`.
- `nool agent validate <file>`: validate one spec and print resolved config.
- `nool agent run --spec <file> --intent "..."`: run one agent (budget-gated, journaled).

### `nool fleet`
Plan and run fleets of sovereign agents over a goal.
- `nool fleet plan --thread <epic> [--width <n>|auto] [--run <builder.yaml>] [--isolation shared|worktree]`: preview the NodeID-disjoint parallel wave partition of the epic's open tasks, in dependency order (no spend; a task without scope is refused). The deprecated `--task 'id=paths[: description]'` still works and prints a warning. Under `--run` the description (after the first `: `, as `--fleet-task` reads it) is that task's builder instruction; without one the builder gets only the id. Every isolated builder is told how its work lands (`nool propose` in its checkout, or the `nool.propose` tool); a branch with nothing to land is reported `nothing-to-land` and is not ok. `--width` caps concurrency per wave: an integer, or `auto` to take the minimum of usable cores (minus `[fleet] reserved_cpus`), available memory over `memory_per_agent_mb`, and the remaining `budget_usd_per_day` over the builder's `per_run_usd`; the printed `Ceiling:` line and the `--json` `width_decision` name which one bound it. Defaults to `[fleet] width`, else `auto` (bounded by `[fleet] max_width`, 16). `--run` executes it, giving each task its own try branch, agent id, and lease. `--isolation worktree` gives each task its own `.nool/try/<run>-<task>/` checkout instead of the shared tree; `--overlap parallel` (worktree only) runs overlapping tasks at once and orders their promotes with `--after`.
- `nool fleet capacity [--width <n>|auto] [--builder <spec>] [--json]`: report the wave-concurrency ceiling for this machine and budget without planning anything — each probe's width (CPU, memory, budget), which one binds, and the `[fleet]` settings that produced it. `--builder` supplies the `budget.per_run_usd` that lets the daily allowance bind.
- `nool fleet code [--goal "<goal>"] [--thread <epic>] [--builder <b.yaml>] [--reviewer <r.yaml>]... [--width <n>] [--max-iterations <n>] [--json]`: the `nool code --fleet` engine driven by agent YAML specs (model and budget presets): a coordinator plans the goal into the epic's tasks, each task runs as a child session on its own worktree, reviewers judge each verified child, children land in dependency order and one integrated check decides. `--thread <epic>` runs an epic that has Open/Blocked tasks with their stored scope, dependencies and criteria (`--goal` is then optional), and plans into an empty or new one (default `fleet-<id>`). Deprecated: `--from-thread` (alias of `--thread`) and `--task id=paths` (prints a warning). The fleet assigns each task when its wave starts and withdraws (cancels) the dependents it skips after a failure; each child iteration and reviewer council records its spend against the task. For local + cloud sandbox pools use `nool code --fleet --pool …` (§19, and `docs/FLEET_POOLS.md`).
- `nool fleet advise`: recommend Single / ParallelIndependent / CentralizedQuorum architecture from measurable task signals, before spending.
- `nool fleet ps`: the `nool code` fleets running in this repository, with their task counts.
- `nool fleet status [<fleet>] [--json]`: a fleet's pools (capacity, load, draining, how children reach the model), routes and tasks (phase, pool, sandbox, spend and gateway spend, why it stopped). A running fleet is read live; an ended one from `.nool/code/<fleet>/fleet.ndjson`.
- `nool fleet ctl [--fleet <id>] <command>`: operate a running `nool code` fleet through its loopback control API (token in the run directory's owner-only `control.json`). Commands: `task cancel <task>` (a running child is interrupted; dependents are skipped), `task retry <task>` (interrupt a running child and run it again without using an iteration), `task route <task> <pool>`, `route <task-or-glob>=<pool>`, `pool add <kind[:N][,name=…][,model=tunnel|hub|url:<url>]>`, `pool drain <pool>` (no new children; running ones finish), `pool resize <pool> <N>`. Inside `nool code`, `/fleet status|task …|route …|pool …` sends the same commands.
- `nool fleet start --builder <b.yaml> --reviewer <r.yaml> --intent "..." [--isolation shared|worktree] [--nodes <scope>]`: builder produces work, cross-vendor reviewer quorum judges it with dynamic quorum. `--isolation worktree` roots the builder's `fs`/`shell` sandboxes and `[harness.sandbox]` write whitelist at its own checkout; `--nodes` files its lease scope (exit 3 on a foreign hold). Quorum approval promotes the branch; a block leaves it as the review surface.
- `nool fleet trust-sandbox [--revoke]`: trust this repository's `[harness.sandbox]` as it reads now, so fleet runs apply it in full (`net_egress = "allow"`, write paths outside the run's root). Untrusted, a repository's `[harness.sandbox]` may only narrow a fleet builder's jail. Trust is recorded per machine; a change to the section asks again. `--revoke` removes it.
- `nool fleet remote`: a fleet whose coordinator runs on the hub, over remote pools. It uses the hub sign-in of `nool login`, and answers in JSON.
  - `nool fleet remote request --goal "<goal>" --thread <epic> --builder <builder> --width <n> --pool <pool>... --budget <usd>`: file a pending request. It starts nothing and spends nothing.
  - `nool fleet remote list`: the requests and their coordinators' state.
  - `nool fleet remote show <id>`: one request, its board and its events.
  - `nool fleet remote decide <id> --approve|--decline`: a person's decision on the request exactly as it stands, as the signed-in identity. Refused in an agent session.

### `nool persona`
Create and manage persistent model personas — budget-capped identities.
- `nool persona create | status | edit | list | run`.

### `nool council`
Run a configured consortium (multi-model LLM council) on the working-tree diff and print each member's verdict plus the quorum/veto outcome.
- `--consortium <name>` (required), `--diff-file <file>`, `--json`.
- Maintainability lens (reviewer-only): a strict over-complication review. In a council, add `"soul:maintainability-reviewer"` to a `[consortium.<name>].members` list (the soul is declared in `nool.toml`, charter `charters/maintainability-reviewer.md`). In a `nool code` fleet, end a reviewer's model with `+maintainability` (`--reviewer '!z-ai/glm-5.3+maintainability'`, `--reviewer ollama:qwen3:8b+maintainability`); the suffix is not part of the model id.
- The lens reviewer's DENY is filtered before it counts: a `FINDING` block is kept only with a `path:line`, a problem, a fix, and a concrete `case: <input> -> <result>` or a `simpler:` line naming in backticks what is deleted. A DENY with no finding kept is no verdict (council: `Abstain`), never a denial.
- Credit: review questions adapted from cursor-team-kit `thermo-nuclear-code-quality-review` (MIT © 2026 Cursor); finding discipline from `ponytail-review` (MIT © 2026 DietrichGebert).

### `nool explore`
Inspect the structured exploration tree — candidate directions, evidence, distilled insights.
- `nool explore view | frontier | constraints | open | dispatch | record | prune | merge | run`.

### `nool order render`
Render a model-facing TOON work order for an agent (read-only).
- `--agent <spec.yaml> --intent "..." [--path p] [--node id] [--forbid p] [--hash]`.

### `nool playbook`
Inspect declarative playbooks — named ordered recipes of existing verbs, gated by steering.
- `nool playbook list | plan | run | cost | audit | suggest`.

### `nool steer`
Intervene and steer a role-based checkpoint.
- `--point <pre-propose|post-propose|pre-solidify|pre-push|doctor|goal-complete>`, `--role <...>`, `--action <...>`, `--target <id>`, `--value <...>`, `--attestation <...>`, `--cascade <id>`.

### `nool eval`
Score a recorded soul/agent run against a named eval set.
- `nool eval set-create | set-list | set-show | run | report`.

### `nool order`
Render the model-facing TOON work order for an agent (see above).

---

## 15. Workspace (Fractal Multi-Project Coordination)

### `nool workspace`
Coordinate a polyglot workspace of nested Nool projects (Org→Dept→Team→Project).
- `nool workspace init`: generate `workspace.toml`, pre-populated with discovered projects.
- `nool workspace status [<node>] [--depth <n>] [--json]`: project tree with each node's owner, declared edges, order, and the `LevelMetrics` card (task counts by state, epic counts by status, attributed cost with `unbound` spend apart, effort and span, estimates apart; ratios derived). `<node>` is a tree path, a project or `<project>/<epic>`; a project that cannot be opened is marked partial. `--hub [--org <id>] [--path <placement>]` reads the hub's `/v1/org/rollup` instead.
- `workspace.toml` `[workspace] owner = "…"` / `agent = "…"` (and per child under `[workspace.projects.<name>]`): the level's owner and default persona, inherited by every node beneath that declares none.
- `nool workspace doctor [--recursive]`: reconcile declared config vs discovered projects; `--recursive` also runs `nool doctor` per project and names projects whose grants are for another organisation. Advises on groups with no owner.
- `nool workspace goal --intent "<intent>" [--decompose <target>=<task>]... [--owner <id>] [--acceptance <c>]... [--dry-run] [--no-save]`: a goal is an epic of the same name in every project it touches. With `--decompose`, each leaf beneath `<target>` gets the epic (`thread create`) and the task in it (`task create --thread`, with `--acceptance`, and `--assign-to` when `--owner` is a hex key); `--dry-run` previews. Without it, recent knots are linked into each project's epic (`nool link --thread`). Saved by default as an index under `.nool/workspace/goals/`.
- `nool workspace goals [--json] | goal-status [--goal <id>] [--json]`: list goals / per-project completion, read from each project's epic (an unreadable one is `null` and counts as not done).
- `nool workspace insights | telemetry`: roll up insights / cost across children.
- `nool workspace search "<query>" [--limit <n>] [--fuzzy] [--json]`: search every project's own index, results grouped by project.
- `nool workspace visualize`: visualize the Org→Dept→Team→Project tree.
- `nool workspace pull | sync`: propagate DAG changes across children in dependency order.
- `nool workspace console`: roll-up web console (port 4002); its Card panel drills the card through `GET /api/workspace/card?node=<path>&depth=<n>`. A project's `nool console` (port 4001) has a Card tab from `GET /api/card[?epic=<name>]`.
- `nool workspace changeset open --intent "<intent>" --member <member>=<task name>... [--json]`: open a multi-repository change set: a tracking task in the root ledger and one task per member, each tagged `changeset:<id>`.
- `nool workspace changeset show <id> [--json]`: a change set's state and each member's state and discharges. `nool workspace changeset abandon <id> --reason "<why>"`: its tracking task moves to Cancelled with the reason; the manifest keeps its pins.
- `nool workspace manifest show [--json]`: the current workspace manifest, the compatible revision set the root ledger pins. `nool workspace manifest advance [--changeset <id>] [--member <member>=<knot>]... [--json]`: seal the next manifest when every obligation holds (exit 3 otherwise, sealing nothing); `--changeset` pins the newest tagged knot of each member of a Ready change set.
- `nool workspace verify [--json]`: re-check the current manifest: every pin live and every obligation discharged (exit 3 otherwise).

---

## 16. Governance & Configuration

### `nool config`
Manage system configuration.
- `nool config init-governance`: scaffold a team governance config (org roles, responsibilities, controls, DSL policies) with sensible defaults and inline guidance. Prints to stdout by default; `--write` appends to `nool.toml`.
- `nool config show`: show the effective configuration after project, workspace, and organization layers resolve.
- `nool config schema [--json]`: every configuration key with its type, allowed values, default, description and edition (`eval_set`, `playbook`: team; the rest community). `--json` also names the running binary's edition.
- `nool config explain [<key>|<section>] [--json]`: where each effective value came from (`default`, `nool.toml`, `global`, `runtime`), the value landed at HEAD, and the value a landing's gates use when the landed floor raises it. No key: every key. `commit-template` keeps its own report. Secrets print as `(configured, redacted)`; a URL value keeps its scheme, host and path, with userinfo and query string redacted.

**LLM judgment gating.** The `[gating]` block carries a judgment tier that can escalate a decision to a human role instead of silently blocking or allowing it: `judgment_blocking`, `judgment_tools`, `judgment_budget_usd`, `judgment_escalation_blocking`, `judgment_escalation_role`, `judgment_escalation_dir`, `judgment_retain_days`, and `judgment_backlog_limit`. Resolve a raised checkpoint with `nool steer`, or settle a whole parent→child approval chain at once with `nool steer --cascade <id> --action approve|reject`.

### `nool hooks`
Install or uninstall the active coding-agent guard: git history-verb blocking plus session context that redirects raw git to Nool equivalents.
- `nool hooks install [--agent <claude|codex|opencode>] [--global]`: install the guard — session context (banner, leases, recalled findings, unread agent messages), raw git history-verb blocking, and the turn-end nudge — for that agent. No `--agent` installs for all three. Claude Code and Codex take a `nool hooks dispatch <Event>` entry in their hooks file; OpenCode takes a plugin module at `.opencode/plugins/nool.js` (or `~/.config/opencode/plugins/nool.js` with `--global`) that forwards OpenCode's hooks to the same dispatch. `nool init` installs the OpenCode module too when OpenCode is in use.
- `nool hooks uninstall [--agent <claude|codex|opencode>] [--global]`: remove exactly what `install` added, leaving any other hooks, settings or a `nool.js` Nool did not write untouched.
- `nool pr merge <branch> [--into <target>] [--remote origin] [--pr <n>] [--push]` (Team): merge a pull request's branch through Nool's `knot.bin` merge driver (which GitHub's merge button cannot run), recording both sides' knots; `.github/workflows/nool-merge-queue.yml` runs it for approved PRs labelled `nool-merge`. `--pr <n>` reads the PR's head and reviews through the GitHub API (`GITHUB_TOKEN`, else the signed-in user, else `gh auth token`) and records each approving reviewer as a forge-attested `human-approval`.
- `nool branch new <feature|bug|hotfix|release> "<description>" [--ticket ID] [--version X.Y.Z] [--from BASE] [--no-switch]`: create a git branch named by the `[branches]` convention for its kind, from the kind's base, and switch to it.
- `nool branch check [<name>]`: check a branch name (default: the current branch) against the conventions; exit 2 when an enforced one is broken.
- `nool branch conventions [--json]`: the patterns, bases and purpose of each kind, and the long-lived branches.
- `nool hooks mcp --agent <claude|cursor|gemini|windsurf|opencode> [--global] [--remove]`: register Nool's MCP server (`nool-mcp --stdio`) in that agent's MCP config, the project's or with `--global` the user's (which also installs this skill where the agent reads skills). A config it cannot parse is refused, never overwritten.

### `nool commit-template`
Validate and preview the effective enterprise commit-message template (Enterprise).
- `nool commit-template check [--project <p>] [--json]`: validate the effective template without creating a proposal or commit.
- `nool commit-template render [--subject …] [--type …] [--scope …] [--issue …] [--intent …] [--json]`: render a safe preview with synthetic Nool metadata.
- `nool commit-template validate --commit <sha> | --range <a..b> | --message-file <f>`: validate existing commits or a message file, for CI and hooks.
- `nool commit-template install-hook [--force]`: install an optional local `commit-msg` hook that runs the validation.

### `nool admin`
Manage account settings, plugins, and billing.
- `nool admin account …`: licence and subscription. `activate <key>`, `trial`, `subscribe [--tier]` (open the portal), `sync --email <e>` (fetch your key from the hub with a one-time email code), `devices [--json]` (machines holding this licence's device slots), `deactivate <device-id>` (free a slot). `nool admin account billing manage|portal|status|usage|restore <email>|create|list|get|update|cancel` manages the hub subscription. Hub operators only: `issue-license --email <e> [--plan|--seats|--days …]`, `revoke-license --email <e>|--license-id <id> [--all]`, `list-licenses`.
- `nool admin export --out <dir>`: write the hub org-replica export of this checkout's ledger (knot bytes and headers, heads, derived rows, removal records, versioned manifest); re-running at the same revision rewrites nothing.
- `nool admin license report [--hub <url>]... [--json]`: each hub's org licence state, term, expiry and hub_id, for the renewal attestation. Reads `GET /admin/license` with the operator bearer in `NOOL_HUB_TOKEN`; hubs default to `NOOL_HUB_URL` or `[billing] hub_url`.
- `nool admin bundle identify <path> --registry <file> [--key-file <file>] [--json]`: attribute a recovered artifact (bundle directory, binary, document or delivery archive) against the operator-only issuance registry (JSON lines, `NOOL_ISSUANCE_REGISTRY`) from its seal, embedded id and canaries; `--key-file` (`NOOL_PROVENANCE_KEY_FILE`) is the provenance key for the keyed checks. Attributed only when two layers agree and the registry's file hashes match; exits 1 otherwise. `nool admin bundle mark`: print this binary's embedded provenance mark.
- `nool admin plugin init --plugin-type <policy|language> <name>` (scaffold a crate), `build [path] [--out <f>]` (compile to the WASM/component Nool loads), `install`, `list`, `uninstall <name> [--policy] [--force] [--no-land]`, `land` (land the policy set as it stands in the working tree; until landed only this checkout enforces it), `pin`.
- `nool admin pack verify <path>` / `install <path> [--force]` / `list` / `uninstall <name> <version> [--force]` (Enterprise): governance packs (semver'd bundles of policies, invariants, steer points, agents and playbooks), activated through the same signed, dependency-checked path as `admin plugin install`.
- `nool admin contract grant --role <role> [--scope <glob>] [--to <key>] [--expiry-days <n>]`: a signed agent-collaboration contract the Aram gate requires before an Editor/Planner mutation solidifies; without `--to` it grants this machine's own key.
- `nool admin team invite <email>`: invite a teammate onto your Team subscription (refused once every seat is taken).
- `nool admin channel create --name <name>` / `nool admin channel list`: notification channels.
- `nool admin gc [--force]`: resource cleanup. `nool admin reconcile [--batch-size <n>]`: process the self-healing repair queue. `nool admin reindex-graph`: rebuild the entity dependency graph from the working tree. `nool admin train-dict`: deprecated no-op.
- `nool admin team add --id <key> [--role <role>] [--scope <glob>]... [--destination <destination>]... [--expiry-days <n>]`: grant a key a role (`admin`, `approver`, `editor`, `planner`, `reviewer`, `coordinator`, `releaser`, `auditor`, `observer`, `steer:<role>`). `observer` sees hub roll-ups over its scope and satisfies no other check. `--destination https|ssh://host/owner/repo#refs/...` makes it a destination-scoped grant: under `[publication].destination` a non-admin needs one naming that destination to land changes. Enforced where the issuer is trusted (`[governance] issuer_keys`, a licence's organisation keys, or a workspace's `[workspace.governance]`). At a workspace root the one grant lands in every repository beneath it.
- `nool admin team list [--json]`: every grant and whether it stands; at a workspace root, per repository. `--json` (in a repository): `{anchored, grants: [{grant, subject, issuer, roles, party_link, scope, status, why, name, name_shared}], people: [{key, name, name_shared}]}` (`people`: every name known here, with or without a grant); a `party-link` row is an agent key that acts for its issuer. `nool admin team key`: this machine's public key.
- `nool admin team name [--set "<name>" | --clear] [--share [--yes]] [--json]`: the name you go by, for this machine's own key; without a flag it shows it. Only that key can name itself: a name another key signed is ignored. `--set` keeps it on this machine, outside the repository, until `--share` records it in the repository for everyone who has a copy. `--share` first says that a shared name stays in history after `--clear`, and shares nothing until you agree or pass `--yes`. `--clear` removes it here and, after the next push or sync, from everyone's `team list`. `--json`: `{key, name, name_shared, shared_name, history}`.
- `nool admin revoke <grant-id | key> [--reason <text>]`: end a grant, or every grant of a key.
- `nool admin delegate --to <key> [--hours <n>]`: first lands a party link (a grant of no role; governed or not) recording that `<key>` acts for this key, then passes this key's admin-issued editing, checking and observer grants on to another key (an agent's own key under `[identity] agents = "attested"`), same scope, at most `--hours` (24). Approving, steering, admin and release authority are never delegated; a delegate counts as this key's party for every independence rule.
- `nool admin plugin pin`: pin the policy set in `[aram] policies`; land `nool.toml` afterwards.

### `nool login [--hub <url>]`
Sign in at the organisation's identity provider (device flow) and land the grants its control plane issues for this machine's key. It also binds the key to your login at the hub, which the hub's approval routes require for every decision. `nool propose` renews the grants before they run out.
- A hub named only by a repository's `nool.toml` gets no credential until you trust it: `nool login --hub <url>`, `hub_url` under `[coordination]` in `~/.nool/config.toml`, or `NOOL_HUB_URL` (CI). Credentials go over HTTPS only (plain http only on loopback), and `hub_token_env` must name a `NOOL_` variable. The billing hub is read only from `NOOL_HUB_URL` or `~/.nool/config.toml`: move a `[billing] hub_url` out of `nool.toml`.

### `nool audit`
Produce a compliance report (see §11).

---

## 17. Debugging & Root Cause

### `nool debug`
Inspect, replay, and troubleshoot repository state.
- `nool debug replay <ref>`: interactive replay of a Git ref or agent run.
- `nool debug step | diff | edit | rerun`: inspect/constrain/replay steps.
- `nool debug blame <path> [--limit N]`: the knots that changed a file, newest first, with their intents. Without a path: the root cause of the current replay run (`nool debug replay` first).
- `nool debug bisect`: binary-search which Knot introduced a regression.
- `nool debug blast-radius <change>`: semantic blast radius and risk analysis. In a Bazel or Buck2 repository it also lists the declared rdeps targets (labelled declared; JSON `declared`) beside the inferred dependents. `--symbol <name>` (7.5.0) walks one symbol's own consumers instead of every importer of its file; `--symbol path#Name` anchors on one declaring file. `--no-catch-up` writes nothing: it answers from the entity graph as it is, starts no language server or build tool, and says how many files the graph is behind HEAD (JSON `graph`: `status` `current`, `behind` or `unknown`; `files_behind`; `reason`).

### `nool reify`
Inspect bundles and validate syntax.
- `nool reify inspect <bundle>`: inspect a reified proposal or knot.

### `nool verify`
Run structural invariants (see §6).

---

## 18. Other Utilities

### `nool prune`
Clean temporary and cached files. `-a, --all` removes all known cache and build artifacts.

### `nool untrack <paths>...`
Stop tracking file paths in Git while keeping them in the working tree.

### `nool languages`
List supported languages and their validation status. `--check-toolchains` also probes installed toolchains; `--json` for structured output.

### `nool visualize`
Visualize project evolution and artifact graphs.
- `-k, --kind <history|graph|roi|relational>` (default `history`).
- `-f, --format <tui|html>` (default `tui`; without a terminal the HTML report is written instead), `-o, --output <file>`.

### `nool dag`
Visualize the DAG.

### `nool ui`
Launch the interactive DAG explorer (TUI). Navigate knots, parents and payloads without leaving the terminal; `nool console` is the browser equivalent.

### `nool console`
Launch the web console (and v5.0 control-plane API).
- `--serve`: headless daemon (no browser). `--port <port>` (default 4001), `--token <token>`.
- The bearer token comes from `--token <token>`, else `--token-file <path>` (first line; refused unless only the owner can read it, `chmod 600` on unix), else `NOOL_CONSOLE_TOKEN`, else a random one. `--token` and `--token-file` together are refused. `--token` shows in `ps` to every local user: a supervisor should pass `NOOL_CONSOLE_TOKEN` in the child's environment (as the desktop app does) or an owner-only file.
- `--exit-with-parent`: stop when the process that started the console exits, so a crashed supervisor leaves no helper serving. A supervisor should also set `NOOL_CONSOLE_PARENT_PID` to its own pid, so a parent that died before the console started watching still counts. Unix polls the parent pid each second (without the variable, a console already re-parented to init exits at once); Windows waits on the parent's process handle and treats a parent it cannot open, or a pid reused by a newer process, as gone.

### `nool reify`
Inspect bundles and validate syntax (see §17).

### `nool order`
Render the model-facing TOON work order for an agent (see §14).

### `nool changelog`
Show the semantic changelog (see §8).

### `nool mcp`
Run Nool's MCP server: `nool mcp [--stdio] [--http] [--host 127.0.0.1] [--port 4000] [--token <t>] [--project-root .] [--db .nool/nool.db] [--git-mirror .nool/git_mirror/]`. Stdio is the default transport for coding agents; passing `--port` selects HTTP. HTTP requests need `Authorization: Bearer <token>` and Host `127.0.0.1:<port>` or `localhost:<port>`; without `--token` a token is generated and printed to stderr.

### `nool completion <shell>`
Generate shell completion scripts for `bash`, `zsh`, `fish`, or `powershell`.

### `nool quick-start` (alias `nool quickstart`)
Show the quick-start guide.

### `nool guide`
Show the detailed guide and examples (e.g. `nool guide multi-agent`, `nool guide governance`).

### `nool session`
Nool-owned agent sessions: one live run of an agent in a harness. With `$NOOL_SESSION_ID` set, the session becomes the caller's coordination identity (`session:<id>`), so two agent sessions on one machine fence each other's leases even though they share the operator keypair. `$NOOL_AGENT_ID` still takes precedence.
- `nool session start --harness <claude-code|codex|gemini|shell> [--harness-session <id>] [--export] [--json]` — mint the session, or recover it: the same harness session id always maps to the same Nool session, so a resumed session keeps its leases. `eval "$(nool session start --harness codex --export)"` sets it for a shell.
- `nool session show [--json]` — the session this shell runs in.
- `nool session list [--json]` — sessions recorded on this machine (`~/.nool/sessions/`), most recent first.

Claude Code needs no setup: the SessionStart hook installed by `nool hooks install` exports the session through `$CLAUDE_ENV_FILE`, and every Edit/Write renews that session's live leases on the edited file.

### `nool telemetry`
Show or change whether Nool sends anonymous usage analytics (which commands run, coarse error categories, timing) to PostHog EU with IP capture off. Off until a person says yes: Nool asks once at a terminal, and never asks or sends when piped, under a coding agent, in CI, or with `DO_NOT_TRACK=1` or `NOOL_ANALYTICS_DISABLED=1` set. Separate and unrelated to `nool usage analytics`, which is LLM token-cost analytics.
- `nool telemetry status [--json]`: `--json` gives `state` (`unasked`, `on`, `off`, `off_by_environment`), `variable` (which variable turned it off), `host` and `id`.
- `nool telemetry enable` / `disable`: say yes; stop sending (the install id is kept so its data can be deleted on request).
- `nool telemetry forget`: stop sending, remove the install id, and print what to email help@nool.dev to have its data deleted. Sends nothing itself.
- `nool telemetry show`: print the exact JSON payload(s) that would be sent.

### `nool feedback`
Rate Nool. With usage analytics on, Nool also asks a person at a terminal for a number from 1 to 5, at most every 14 days, after a command has finished; Enter skips it, and it goes away by itself after 20 seconds. It never asks an agent, a pipe or CI.
- `nool feedback rate <1-5>`: rate Nool from 1 (not great) to 5 (love it). The rating goes with the usage analytics, so it is sent only when they are on; otherwise the command says it was not sent and exits 1.

### `nool version`
Print version information.

### `nool upgrade`
Upgrade the Nool CLI to the latest version. The release's signature is checked first, and an unsigned or altered release is refused with nothing changed.
- `nool upgrade --edition <community|team|enterprise>`: install that edition (default: the one you run). Team and Enterprise need an active lease.
- `nool upgrade --skip-verify`: skip only the version check, to reinstall the current version or install an older one. The signature is still checked.
- `nool upgrade --restore`: go back to the version and edition the last upgrade replaced, which it keeps, and say which that is. Run it again to return (8.1.1 and later can).
- `nool upgrade --json`: report `status` (`installed`, `up_to_date`, `restored`, `failed`), `from`, `to` and `signature_verified`: `true` only when the check passed in this run, `null` when nothing was downloaded. A failed upgrade changes nothing and exits non-zero.

### `nool uninstall`
Uninstall the Nool CLI and remove local identity keys.

## 19. Coding Sessions (`nool code`)

### `nool code [GOAL]`
Run a goal as a coding session on this repository (7.9.0, Community). The model works in a `nool try` worktree under its own lease, and the session ends `Verified` only when Nool's completion check passes: a full-mode checkpoint, the affected tests run in a write/network jail, the task's acceptance criteria, and try-impact readiness. Sessions can never write `.nool/` or `.git`; raw git history verbs and state-changing `nool` verbs are refused.
- `--exec`: headless one-shot, full-auto unless `--mode` says otherwise. Exit codes: 0 verified, 2 blocked, 3 lease conflict or a landing awaiting another person's approval (`paused: awaiting approval <request>`; resume the session once it is approved and it lands), 1 paused or failed.
- `--share-live`: while a landing waits on an approval, approvers can watch and steer the session through the hub. `--review <request>`: open the TUI on the author's shared session as an approver (watch, steer, `/approve`, `/reject`, `/comment`); needs the hub and `nool login`.
- `--mode suggest|auto-edit|full-auto`, `--budget <usd>`, `--max-rounds <n>`, `--profile full|bare|operator`, `--task <id>` (its acceptance criteria join the check, and it is finished with the landed knot), `--playbook <name>` (start from a `[code.playbooks.<name>]` plan template, 7.13.1), `--no-user-instructions` (the repository's instruction files only: no `~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.gemini/GEMINI.md`, `~/.nool/AGENTS.md` or Claude Code memory index, here and in the session's fleet children; `[code] user_instructions = false` makes that the default), `--json` (one event envelope per line), `--list` (this repo's sessions), `--serve` (the per-repo session API).
- `--model <provider:model>` (e.g. `mistral:devstral-latest`, `anthropic:claude-sonnet-5`) or a model on the backend (`anthropic/claude-sonnet-5` is an OpenRouter id); `--backend openrouter|ollama|cloudflare|mistral|bedrock|anthropic|openai|google|azure|xai`. Defaults come from `nool code model set`, else `[code]` in config.

### `nool code --fleet`: local + isolated sandbox pools
Run the goal as a fleet (Team): a coordinator plans it into tasks that run as child sessions, land in dependency order and pass one integrated check. Full guide with diagrams: `docs/FLEET_POOLS.md`.
- `--pool <kind[:N][,name=<n>][,model=inbound|tunnel|hub|url:<url>]>` (repeatable, placement order; `model=` is how a cloud pool's children reach the fleet's model gateway, default `inbound`: over the coordinator's connection to each child, no outbound network needed on the sandbox): `local[:N]` (this machine, try worktrees, shell jail; `N` defaults to the measured width), `local-process[:N]` (the remote protocol on this machine), `daytona[:N]` (`DAYTONA_API_KEY`), `modal[:N]` (the `modal` package; gVisor is the boundary). Cloud pools need `NOOL_SANDBOX_BUILD` (an `x86_64-unknown-linux-musl` release archive) and default to 4 slots. The fleet is as wide as its pools together, capped by `[fleet] provider_requests_per_minute`/`provider_tokens_per_minute`.
- `--route <task-or-glob>=<pool>` (repeatable): pin tasks to a pool by id or scope glob (`'crates/**=big'`); a routed task waits for its pool rather than spilling. Unrouted tasks take the first pool, in `--pool` order, with a free slot.
- `--fleet-task 'id=path[,path…][@dep,…][: description]'`, `--reviewer <model>` (`!model` can veto), `--width <n>` (local slots), `--max-iterations <n>`, `--into <branch> [--base <b>]`.
- Operate it live with `nool fleet ps|status|ctl` (§14) or `/fleet …` in the TUI.

### `nool code` recovery, context, leases, playbooks and steering (7.13.1)
- **Retries.** A model call that fails with a rate limit, an overload, a 5xx or a timeout before any tool call arrived is re-sent after 2 s, 4 s, 8 s (at most 30 s), up to `[code] retry_attempts` times (default 3; 0 turns it off). An interrupt cuts the wait short. A context-length error compacts the transcript once and re-sends. A rejected key, an unknown model or exhausted retries pause the session and say which.
- **Context budget.** The context primed at session start gets 1% of the model's context window (1500 to 6000 tokens); `[code] prime_budget_tokens` sets it. After `declare_scope`, `<nool_state>` shows the scope's blast radius.
- **Leases outside the scope.** Before `write`, `edit` or `apply_patch` touches a file outside the declared scope, the session checks that file's lease; a file another agent holds is refused, naming the holder, before anyone is asked to approve the write.
- **Playbooks.** `[code.playbooks.<name>]` holds `steps` and `checks`. `--playbook <name>` or `/playbook <name>` starts the plan from the steps, and every check must pass in the completion check before the goal can land. `/playbook` alone lists them.
- **Built-in playbooks.** Five need no `nool.toml` entry; a `[code.playbooks.<name>]` of the same name replaces one. Adapted from pstack's poteto-mode playbooks, MIT, © 2026 Lauren Tan (https://github.com/cursor/plugins/tree/main/pstack).
  - `bug-fix`: reproduce first, narrow the cause with evidence, make the smallest fix at the root cause, re-run the repro, leave no speculative change in.
  - `feature`: read the affected code, name the data shape first, make the smallest complete change across callers, tests and fixtures, test the behaviour, verify on the real surface.
  - `refactor`: pin the behaviour with tests, move in small steps that keep them green, delete what the change orphans, keep behaviour changes out.
  - `perf`: measure a baseline, find what limits it, change one thing, re-measure the same way, report before and after.
  - `investigation`: read-only; answer with `path:line` citations and say what was not checked.
- **Built-in checks.** A check is a shell command or one of two that work in any repository and language, which is all the built-in playbooks use: `nool:evidence` (an affected test or a passing declared check must exercise the change; otherwise the check fails instead of passing as unchecked) and `nool:no-changes` (the branch changes no file; `investigation`). Neither counts as evidence for the `verified` verdict.
- **Steering.** With `[steer]` enabled, `<nool_state>` lists each checkpoint with its role and trigger, and the completion check adds an advisory `steer` step naming the approval landing will need (e.g. ciso at pre-push for a sensitive path). Solidify still enforces the checkpoints.
- **Doom-loop stop.** The same write, edit or shell call three steps running pauses the session with a reason; the same read three times is a warning.

```toml
[code]
retry_attempts = 3
# prime_budget_tokens = 4000

[code.playbooks.bugfix]
description = "Reproduce, fix, prove"
steps = ["write a failing test", "fix the bug", "run the suite"]
checks = ["cargo test"]
```

### `nool code` sandbox and session UX
The `shell` jail writes the worktree, the private `$TMPDIR`, per-user toolchain temp/cache dirs (Xcode DerivedData, Swift/clang module caches, `~/.dart-tool`) and a shared build cache, `~/.nool/code-cache`, that Go, npm, pip, Gradle, Maven and `XDG_CACHE_HOME` point into (7.10.0). Unix sockets work under the worktree and `$TMPDIR`, never host sockets. The completion check's test runs use the same jail.
- `[sandbox]` in `~/.nool/code.toml` (user-level only; a repository cannot widen its own jail): `write_paths = [...]` adds writable roots, `network = "off"` turns loopback off too, `mode = "off"` runs commands unjailed. Loopback is on by default (local test servers, mix, gradle's daemon, sccache, `pytest-rerunfailures`); the outside network stays off, Nool's console ports (4001, 4002) stay unreachable, and on Linux the jail sees only its own loopback. `network = "localhost"` is still accepted as the default spelled out.
- A refused command ends with a `[sandbox]` note naming the writable roots and the setting that widens them; denials start with `denied:` and say what to do instead.
- `Stop` hooks never reopen a verified goal: once the completion check passes, a `Stop` hook still runs, but a block is reported as a notice and the engine lands the goal.
- A plain `nool ...` line in `shell` runs as the session's agent outside the jail: reads always, other commands (`task create`, `learn`, `bug report`) by mode; commands that land or undo work (`solidify`, `try promote`, `checkpoint`, `push`) always ask.
- `list` counts hidden entries and shows dot entries only with `hidden: true`; `grep` skips hidden tool and editor directories.
- TUI: Tab autocompletes slash commands and their arguments (`/mode`, `/model`, `/attach` session ids, `/voice`, custom commands and skills). `/changes` (Ctrl+G) opens a change explorer: files the session edited with A/M/D, +/- counts, their checkpoint, and each file's diff.

```toml
[sandbox]
write_paths = ["~/work/shared-fixtures"]
network = "off"   # strict: no loopback either
# network = "allowlist"                  # package registries through a proxy; other hosts refused
# allow_hosts = ["internal.example.com"]  # more names for the allowlist (subdomains included)
# mode = "off"
```
- `network = "allowlist"` keeps the outside network cut and sets `HTTPS_PROXY`/`HTTP_PROXY` to a loopback proxy that lets through the package registries (crates.io, npm, PyPI, the Go proxy, RubyGems, Maven Central, Gradle plugins) and `allow_hosts`. Other hosts get a `403` naming the setting. Enforced on macOS; on Linux requests fail closed.
- TUI input: a `\` before Enter, Alt+Enter, Ctrl+J (and Shift+Enter where the terminal reports it) start a new line; Up/Down move between lines; long lines wrap in the box.
- `nool code metrics [--days N] [--json]` prints the product metrics from this repository's session logs (verified goals promoted per week, one-shot rate, promote rate, cost and time per verified goal).
- `nool init` prints a summary of under ten lines (`--verbose` for every step) and installs agent hooks only for the coding agents present. `nool prune --telemetry --quarantine` runs the two 90-day retention sweeps on demand.
- `nool admin revoke <key>` at a workspace root revokes in every member repository that holds a grant of the key.
- `nool thread handoff --name <thread> [--summary <text>] [--to <key>] --solidify` seals a Handoff knot; `nool code` does it for its pre-compaction handoff when `[cli] current_thread` is set.
- `[code] checks = ["<command>", ...]` in `nool.toml`: commands every completion check runs (single session, fleet children, the fleet's integrated check). `nool code policy accept <id>` adds a suggested check there (or writes a suggested policy to `policies/`), lands it and records a finding and an attestation, in one command.
- `[code] reasoning_effort = "low-first"` starts a session at low effort and raises it one level per failed completion check (off by default).

### `nool code acp`
Run Nool as an Agent Client Protocol (ACP v1) agent over stdio: JSON-RPC 2.0, one message per line (7.10.0). Editors that speak ACP run it with no other setup, e.g. Zed: `"agent_servers": {"Nool": {"command": "nool", "args": ["code", "acp"]}}`. Session steps stream as ACP updates (message and thought chunks, tool calls, plan, mode, usage); permission requests go to the editor.
- `--profile full|bare|operator` (default `full`): the prompt profile of every session this process runs; no ACP request changes it.
- `--profile operator` is for Mill's chat orchestrator: a model no more powerful than the person. It is offered only `read`, `list`, `grep`, `outline`, `read_symbol`, `nool_context`, `nool_ground`, `nool_findings`, `nool_why`, `nool_blast_radius`, `nool_status`, `nool_history`, `nool_search`, `nool_tasks` (`list` and `show` only) and `propose_action`. It has no shell, file edit or write, MCP, connector, plugin, script, browser or language-server tool, no fleet, goal, landing or subagent tool, and loads no extension or hook. The list is fixed by the profile, not the mode: `session/set_mode` cannot widen it, and the agent never approves a permission request on the person's behalf even in `full-auto`. A call to any other tool by name is refused before anything runs.
- `propose_action {action, args, reason}` names one of Mill's actions (`open_view`, `explain`, `check_setup`, `connect_tool`, `import_ticket`, `draft_task`, `start_goal`, `request_approval`, `post_to_ticket`); Nool checks only the shape (a known action, `args` an object without `kind` of at most 16 KiB, a plain `reason` of at most 1000 characters) and Mill validates the arguments. Nothing runs: the session event `action_proposed` is relayed as the ACP extension notification `_nool/action_proposed` with params `{sessionId, toolCallId, action, args, reason, proposal, status: "awaiting_approval"}`, where `proposal` is the action as Mill parses it (`{"kind": action, ...args}`). The model is told the proposal waits for the person's approval.

### `nool code provider`
Model provider credentials (7.10.0). Providers: `openrouter`, `ollama`, `cloudflare` (Workers AI), `bedrock` (AWS), `mistral`, and from 7.13.1 the direct APIs `anthropic`, `openai`, `google` (Gemini), `azure` (Azure OpenAI: `AZURE_OPENAI_ENDPOINT` plus the key; the deployment name is the model) and `xai`.
- `nool code provider list`: every provider, whether it is set up (and which variables), its default model, and where to get a key.
- `nool code provider add <provider> [--account <id>] [--gateway <name>] [--region <region>] [--use-default-model]`: paste the key(s) when asked (hidden). Stored in `~/.nool/credentials.toml` (mode 0600); an environment variable always wins. `--account`/`--gateway` are for Cloudflare, `--region` for Bedrock.
- `nool code provider test <provider>`: one free request with the stored credentials; reports ok or the error, never the key.
- `nool code provider remove <provider>`: forget stored keys (environment variables are untouched).

### `nool code model`
The model the next runs use (7.10.0). `/model <name>` in a session does the same and switches the session too.
- `nool code model list`: providers and their known models, marking the saved default and the last run's model.
- `nool code model set <provider:model> [--repo] [--force]`: save the default (e.g. `bedrock:eu.anthropic.claude-sonnet-4-5-20250929-v1:0`). `--repo` saves it for this repository only (`.nool/code.toml`); `--force` saves a model known to lack tool calling.
- `nool code model show`: the saved default and the model the last run used.

### `nool code voice`
Voice mode (7.10.0): speech-to-text via a local OpenAI-compatible endpoint (whisper.cpp), text-to-speech via Kokoro-82M or Speaches, with a zero-download fallback to the OS speech engine (`say` on macOS, `piper`/`espeak-ng` on Linux, `System.Speech` on Windows). Code blocks and diffs are stripped before speaking. `/voice` in a session.
- `nool code voice doctor`: probe the configured STT/TTS endpoints and local offline engines.
- `nool code voice setup`: instructions for downloading and running free local models.
- `nool code voice speak "<text>" [--raw]`: speak text (`--raw` skips the sanitizing).
- `nool code voice transcribe <file>`: transcribe a WAV, MP3, M4A or OGG file.
- `nool code voice config [--speak off|summaries|all] [--tts-url <url>] [--stt-url <url>] [--voice <id>]`: view or change `~/.nool/code.toml` `[voice]`.

### `nool code notify`
Notifications when a session's work is done (7.10.0), configured in `~/.nool/code.toml` `[notify]` or with `/notify` in a session.
- `nool code notify list`: every sink a session here would notify, where it comes from, and why any is skipped (URLs redacted).
- `nool code notify add <sound|desktop|webhook|slack|discord|teams|command> [--sound <name|path>] [--url <url> | --url-env <VAR>] [--secret-env <VAR>] [--method <m>] [--header "Name: value"] [--command "<cmd>"] [--on <kinds>]`: add a sink. Chat webhook URLs are secrets: prefer `--url-env`. `--secret-env` HMAC-SHA256-signs webhook payloads; a `command` sink gets the notification JSON on stdin.
- `nool code notify test [--sink <n>]`, `enable`, `disable`, `remove <n>`.

### `nool code doctor` / `trust` / `mcp` / `plugin`
- `nool code uml <session> [--sequence] [--html <path>]`: the UML screen's diagram for a session from its event log, as Mermaid (`--sequence`: the session as a sequence diagram) or a page.
- `nool code doctor [--all]`: every MCP server, instruction file, skill, hook, slash command and plugin a session imports, where each comes from, and what was skipped and why. `--all` also starts stdio MCP servers to list what they offer.
- `nool code trust [--revoke]`: trust this repository so its project-level MCP servers, hooks and plugins load (they run commands): `nool.toml` `[code.hooks]` and `[tools.mcp]`, `.claude/settings*.json` hooks, `.mcp.json` and friends, `.nool/plugins`, `.nool/tools`. Editing any of them voids the trust until given again.
- `nool code mcp list|add|remove|tools|login|logout`: the MCP catalog and your servers in `~/.nool/code.toml`; `add <name>` from the catalog or `add <name> -- <command> [args...]`; `tools <name> [--json]` connects and lists every tool the server offers, with its own hints and a hash of each definition; a tool whose definition fails the audit (instructions aimed at other tools or the model hidden in its description or schema) is marked `[not offered to models: <reason>]` (`blocked` in `--json`) and is never offered to a model in a session; `login` signs in to an OAuth HTTP server and stores tokens in the OS credential store.
- `nool code connector list|check|pin|login|call|plan|apply`: connector plugins, a `nool-connector.json` beside a plugin's `.claude-plugin/plugin.json` that maps a vendor's remote MCP server (`https` only, no `${VAR}` in its URL or headers, headers only fixed non-secret text (a credential-like header is refused: sign-in is OAuth), no stdio server, hooks, commands or expressions; unknown fields refused) to the capabilities `list`, `get`, `search`, `comment` and `transition`, each a vendor tool plus JSON Pointers for its inputs (`inputs`, none overlapping another), the result's items (`items`) and outputs (`outputs`). `list [--json]` shows each one's platform, server, capabilities, manifest hash and state (pinned, unpinned, or blocked with the reason) without connecting. `pin <name> [--allow-unannotated]` connects, checks every mapped tool exists, and refuses a read capability whose tool the server does not mark `readOnlyHint: true` (MCP's default is "may write"; `--allow-unannotated` vouches for unmarked tools after review, a tool marked as writing is always refused). It then records the manifest hash, server URL and each mapped tool's definition hash in `~/.nool/connectors.lock`, signed with this machine's key; any later drift (manifest edited, URL changed, a tool's definition changed, the plugin moved, the lock edited) blocks the connector until it is pinned again. `check <name> [--json]` runs the same checks against the live server (exit 1 when blocked). `login <name>` signs in to its server with OAuth, asking for the manifest's read scopes, and its write scopes only when the workspace allowlist approves one of its writes (review the connector first: the token goes to the server its manifest names; a blocked connector is refused). `login <name> --token-stdin` stores a personal API key piped on standard input instead (`printf %s "$KEY" | nool code connector login linear --token-stdin`; a terminal is refused, and so is an empty key or one with a space or control character), for a vendor that accepts one as a bearer token; it is kept in the same credential store under the connector's own key, sent only to the server its manifest names, has no refresh or expiry, and carries whatever access the vendor gave the key (the manifest's scopes do not narrow it). The Linear connector ships in `connectors/linear/` (copy it to `~/.nool/plugins/linear`). `call <name> <list|get|search> [--arg k=v] [--arg k:=<json>]... [--json]` runs a pinned read capability only (writes are refused); its output is vendor content, framed as untrusted (`--json` output starts with the untrusted `notice` banner and carries `"untrusted": true`). A workspace's `[workspace.policy.connectors.<name>]` (`manifest = "<blake3 of nool-connector.json>"`, `scopes = [...]`, `writes = ["comment", "transition"]`) is an allowlist: when the table exists, a connector not on it, with another manifest, or whose read scopes it does not approve is refused; inner workspaces only narrow it (scopes and writes alike); unknown keys (a token, say) make it allow nothing. `list --json` reports each connector's `writes` (approved by the allowlist) and `user_writes` (permitted by your rule).
- **Connector writes** (`comment`, `transition`) run in two steps, and never without a person:
  - `nool code connector plan <name> <comment|transition> --arg id=<external id> [--arg k=v | --arg k:=<json>]... [--json]` checks the write against the pin, the workspace allowlist (the table must exist, list the capability in `writes`, and hold every write scope the manifest names in `scopes`; no allowlist, no writes) and your own rule, then resolves the exact tool call and stores it in `~/.nool/connectors/plans/<digest>.json`. Nothing is sent and the server is not contacted. The capability's manifest must map an `id` input: the external id of the item the write changes. `--json` prints the stored plan: `{"schema": 1, "digest", "connector", "platform", "capability", "target", "tool", "tool_hash", "manifest_hash", "tools_hash", "server_url", "inputs", "arguments", "created_at", "expires_at", "summary"}` (times in seconds since the epoch). `digest` is blake3 (hex) over `nool-connector-write/1\n` plus every field but `digest` (the `summary` included) as JSON with sorted keys. A plan expires after 24 hours. A read capability is refused (`call` runs those; `call` refuses writes).
  - `nool code connector apply <digest> [--json]` is the approval of exactly that plan: it runs it once, only while the stored plan still hashes to the digest, has not been applied and has not expired, and the pin, manifest, server URL, the live tool's definition, the allowlist and your rule still permit it. The digest is spent just before the call goes out, so it can never be sent twice; a refusal sends nothing and spends nothing. Text output exits 1 when the vendor flagged an error. `--json` prints `{"notice", "digest", "connector", "platform", "capability", "target", "tool", "outcome": "sent"|"vendor_error", "untrusted": true, "is_error", "truncated", "applied_at", "data"}` (`data` is the vendor's reply, untrusted); a refusal exits 1 and prints `{"digest", "outcome": "refused"|"failed", "error"}` (`failed`: the digest was spent and the vendor call failed; plan again to retry). Every attempt appends `{"at", "digest", "connector", "capability", "target", "tool", "outcome", "reason", "who": {"user", "agent", "signer"}}` to `~/.nool/connectors/audit.jsonl` (owner-only; no token).
  - Your rule is read from your own `~/.nool/code.toml` only, so no repository or workspace file can grant a write: `[connectors.<name>]` `allow_writes = ["comment"]` (or `"*"`) and `deny_writes = [...]`; a deny wins over any allow, and an unreadable table (an unknown key) permits nothing.
  - In a `nool code` session, a `nool code connector apply` line asks a person in every mode, `full-auto` included, and the prompt shows the stored plan the digest names (summary, tool, target, exact arguments), or that the apply will be refused; a `session` or `persist` answer, a saved allow rule, a `request_access` grant or a `PermissionRequest` hook never covers the next one, and a headless session refuses it. Chained or wrapped in another command it is refused; any other line naming `connector … apply` (`./nool`, a full path, `env nool`, `command nool`) is treated the same way as the plain one: it asks every time and no earlier answer covers it. A line that chains, pipes or names `apply` twice is refused, and so is any word after `apply` other than the one digest and `--json`: one approval shows one plan, and the plan shown is the plan run. Any other line that mentions `connector … apply` (an interpreter's argv list, a string) also asks. The gate reads command lines only: an apply run indirectly (from a script file or `make`) runs in the session's OS jail, which by default has no outside network and cannot read the credential store, so it cannot reach the vendor; with `[sandbox] network = "host"` or the sandbox off, the line gate is the only check. Planning needs no approval in `auto-edit` and `full-auto`. Session MCP servers named `connector:<...>` are never loaded (that key holds connectors' sign-ins).
- `nool code plugin list|add <source>|remove <name>`: Claude Code-format plugins in `~/.nool/plugins`, installed from a directory, a git URL, or a plugin already installed in Claude Code. `nool code plugin info <name>` (manifest and bundled commands, skills, agents, hooks, MCP servers), `enable|disable <name> [--repo]`, `update [<name>]` (fetch again and say what changed), `validate <target>`.
- `nool code marketplace list | add <owner/repo|git-url|path> [--name] | browse <name> | update [<name>] | remove <name>`: plugin marketplaces, Claude Code's (read in place, never written) and your own (cloned under `~/.nool/marketplaces/`). Nothing is installed or enabled by default.

### `nool code skill` / `hooks` / `agent`
Claude Code-format skills, hooks and agent definitions, managed for `nool code` sessions. `--repo` targets the repository (`.nool/…`, `nool.toml`) instead of `~/.nool`.
- `nool code skill list | show <name> [--history] | add <dir|SKILL.md|name> [--repo] [--name] [--force] | remove <name> | enable|disable <name> [--repo] | new <name> [--repo] [--description] | validate [<name>|<path>]`.
- `nool code skill propose --from-session <session> [--name <n>] [--force]`: draft a private skill from a session that worked (its successful commands become the steps, its goal the trigger, its checks the validation section). `nool code skill share <name>` stages it into `.nool/skills` as a `nool propose` candidate for review (not solidified). `nool code skill record <name>` records a hand-edited skill as a new version.
- `nool code hooks list | show <id> | add <event> <command> [--matcher <m>] [--timeout <s>] [--async] [--repo] | remove <id> | enable|disable <id> [--repo] | test <event> [--tool <t>] [--input <json>] | events`: hooks in `~/.nool/hooks.json` (or `.nool/hooks.json`, loaded once the repo is trusted); Claude Code's own files are never written. `test` runs an event's hooks on a sample payload; `events` lists what nool code fires and what a block means.
- `nool code agent list | show <name> | validate [<name>|<path>]`: agent definitions a session runs as read-only helpers (`list` names tools a helper cannot have).

### `nool code permissions` / `policy` / `tools`
- `nool code permissions list | add <allow|ask|deny> <rule> [--repo] | remove <rule>`: tool rules (`edit`, `mcp__github__*`) and shell rules (`cargo test` = prefix, `=rm -rf target` = exact). An untrusted repository's `allow` rules never apply.
- `nool code policy scan [--children] | suggestions | show <id> | accept <id> | reject <id> | snooze <id>`: cluster recurring failures from session logs into governance suggestions; `accept` lands the check or policy, `reject` stops the class being proposed, `snooze` hides it for 30 days.
- `nool code tools list | install <name> | remove <name> | prune [--days <n>]`: the OCR/PDF tool cache. Only `ocrs` is installed by nool; system tools (tesseract, poppler, mupdf) are explained, never installed through a package manager.

---

*Last updated: December 23, 2026 for Nool v8.1.1*
