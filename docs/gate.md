# Writing the gate

*[Русская версия](gate.ru.md)*

The gate is the one thing in this pipeline whose verdict never passes through a model: green
or red is an exit code. That makes it the piece most worth getting right, and these rules were
each bought by an install that did without one.

`gate_fast`, `gate_batch`, and `gate_full` are each **one command**. A project whose gate is really five
checks wraps them in a script and names that — `bash scripts/gate_fast.sh`, or a `make check`
that already does it. Five rules, every one of them bought by an install that did without it:

Set `gate_fast_timeout_ms` and `gate_full_timeout_ms` in `.caw/CAW.md` when the project has a
defensible limit. They are positive whole milliseconds; an empty value leaves that gate without
an engine timeout. A timeout is recorded separately from red and exit-75 refusal: CAW kills the
gate, keeps task recovery state, and does not wake an executor or recommend a bisect.

`gate_fast` runs for every task. Optional `gate_batch` runs once after the queue, so broad unit
suites can move there instead of repeating after every ticket. `gate_full` remains the final
integration gate. Fast pipeline mode ends after focused task gates and reviews; standard and
strict modes run the configured batch and full gates.

With `gate_unavailable_review: true`, a refused or timed-out task gate can receive one advisory
review pass. This is a diagnosis path: it records findings against the preserved dirty tree and
receipt, then stops without certification or commit.

Generated specs carry a stable `task_key` independent of their numbered queue position. The
engine exports it as `CAW_TASK_KEY`; gate routing should use that value. `CAW_SPEC` remains
available for compatibility and for reading the current spec.

A spec may declare `## Required gate checks` with bullets beginning in a backticked check id. A
zero exit is then insufficient: `CAW_GATE_EVIDENCE_OUT` must contain every declared id with state
`passed`. CAW refuses the receipt before reviewer judgment if the manifest or a required passed
check is missing.

A project policy API v2 risk class may require a full-gate baseline. In that mode `gate_full`
runs once on the starting commit before any executor and once after the queue. `--no-full` and an
empty `gate_full` are refused. Red, refusal, timeout, or a project gate-policy stop at the baseline
ends the run before delivery changes; a green baseline is retained in the run record and private
queue state. A stopped task may resume with `round` or `review` only from that ancestry and with
the same full-gate command; the resumed task is followed by the final full gate.

Project policy API v2 may classify a confirmed red fast gate as allowlisted flaky and request a
provider-free retry. The engine, not the policy, caps these at two per delivery. A persistent red
then returns to the normal executor retry or review-stop decision.

Required full-gate baseline caching is fail-safe and project opt-in. CAW combines its own exact
repository, queue, engine, profile, policy, risk, command, and timeout digests with a v2 gate-policy
digest for external inputs. Without the project digest, or on any mismatch, the gate runs again.

1. **Exit 0 green, 75 refused-to-start, any other non-zero red.** 75 (`EX_TEMPFAIL`) means
   the gate never looked: a machine too loaded for the suite it shards, a simulator that is
   not there, a service that is down. `caw.mjs` then says the run was *not tested* rather
   than that it failed. (One install used exit 1 for both, and a reader
   bisected a range where nothing had executed.)

2. **If your gate enumerates files at all, enumerate with
   `git ls-files --cached --others --exclude-standard`** — the set
   `git add -A` would stage. The gate runs *before* anything is staged, so a check reading
   git's index is blind to exactly what the executor just produced, and a new file is its
   characteristic output. (A credential in an untracked file passed a `git ls-files` secret
   sweep and a plain recursive grep found it in the same second.) Note the consequence: this
   enumeration returns nothing outside a git worktree, so a gate built on it exits **0** in a
   scratch copy with no `.git` — measured, and it makes every mutation there look green. If
   your gate enumerates through git, exit 75 when `git rev-parse --git-dir` fails.

3. **Compare sets, not totals**, if your gate shards or selects tests by name: classes on
   disk against classes assigned, assigned against classes that reported a result. (One
   project had a class passed to the runner and silently never executed while another ran
   that should have been skipped — the two offset exactly and the total matched the baseline
   perfectly.)

4. **Survive being run twice at once.** This script runs the gate, and a human runs it too —
   while a build is in flight, which is ordinary. A gate holding a database, a simulator or a
   fixed port must take a lock or refuse; refusing is `75`, not red. (Measured on one install:
   two full-gate runs raced over the same Postgres volume, the loser failed with foreign-key
   violations and unrelated errors, and an executor spent its round believing it had broken
   something.)

5. **Read `CAW_SPEC`** if the gate looks at `.caw-tasks/` at all. It holds the one spec being
   gated, e.g. `003_slug.md`. It is exported around the gate, and around the two agent calls
   that are about one task — the executor and the reviewer; the architect, enumerator and
   plan-reviewer never see it.
   Unset — a hand run, or the full gate — means the whole directory is the right subject.
   (Without it a gate reds a plan's early tasks over a debt only its last task settles.)
   It is also unset for the evidence-contract preflight `build` runs once before any executor,
   whose `CAW_GATE_CONTRACT` carries `"kind": "contract-preflight"`. That run only asks whether the
   gate writes a manifest: a red or refused run without one leaves the question open and the
   build going, and only a green run without one refuses the queue.

## Structured evidence

Every gate receives `CAW_GATE_EVIDENCE_OUT` and `CAW_GATE_ARTIFACTS_DIR`. A project with an
API-v3 acceptance policy writes the version-1 manifest documented in
[project policies](project-policies.md). A green fast gate must report a passed check for every
acceptance case with the required evidence kind.

### The contract the manifest is judged against

A manifest is validated against a contract, and the gate is handed that contract rather than
left to re-derive it. **More evidence than was asked for is refused exactly like none**: a check
is allowed to carry no links only when its id was declared required, so a gate emitting one check
per test tier is rejected with `not linked to a criterion or acceptance case`. Measured on one
install, over a green suite, that reads as a defect in the pipeline.

Two variables carry it, and both are always set, including empty — so a gate can tell an engine
that offers the contract from one that does not:

| variable | holds |
|---|---|
| `CAW_GATE_REQUIRED_CHECKS` | the required check ids, one per line, for a shell to loop over |
| `CAW_GATE_CONTRACT` | a path to version-1 JSON: `required_check_ids`, `criteria`, `acceptance_cases` |
| `CAW_GATE_MUTATION_PATHS` | on a `weak-mutation` run or a mutated `executor-probe`, the files the mutation changed, one per line; empty on every other run |

The JSON is what a gate needs to link rather than declare. A check naming a criterion must use
the engine's own stable census id, and one naming an acceptance case must match that row's exact
`evidence_kind` and `selector` — none of which a project can guess. Emit the required ids from
`CAW_GATE_REQUIRED_CHECKS` directly; do not parse `## Required gate checks` out of `CAW_SPEC`,
which duplicates engine-owned identity in project code and drifts silently when it changes.

The JSON also names the run's `kind`: `fast`, `batch`, `full`, `contract-preflight`, on a
disposable review copy `weak-baseline` or `weak-mutation`, and `executor-probe` for a run the
executor asked for through `$CAW_GATE_PROBE`. A probe given a mutation carries its path in
`CAW_GATE_MUTATION_PATHS` too, so a gate that narrows replays by path can narrow the executor's own
experiment the same way and show it what the replay will see. The probe prints the head and tail
of the gate's output and the path of a file holding all of it. A replay run exists only to learn whether
one mutation turns the gate red, so a gate may make it cheaper: stop at the first failure, and run
only the tests that reach `CAW_GATE_MUTATION_PATHS`. Narrowing is the project's call and its risk.
A suite cut too far lets a mutation survive that the full suite would catch, and the reviewer's
weak finding then blocks the task on a test gap that does not exist. Within one invocation the
engine asks a weak gate once per exact delivery digest and patch: a green baseline and a caught
or surviving mutation are reused, a red, timed-out or refused run is asked again.

Before running a batch, CAW checkpoints the admitted executor edits in the task's round state.
If the process stops mid-batch, the next invocation can replay every candidate. When the batch
finishes, CAW keeps the surviving edits and their patch digests for review.
`round` replays the edits before the next executor call. After a green fast gate,
both `round` and `review` check the edit on the current delivery even if the executor omitted it.
Only a measured result can support a review. An edit that no longer applies is reported as
unavailable. The two mutation retries are shared across invocations and gate confirmations.
An advisory review during a gate outage carries both the edits and the retry count forward.

CAW retains up to 24 proposals (eight per delivery across the initial attempt and two retries).
Proposals larger than 64 KiB are stored beside the 8 MiB round history in task-specific files
of at most 4 MiB each. CAW checks their SHA-256 digests on read. A missing or corrupt file stops
resumption. A matching digest still requires the engine to measure the edit.

```bash
while IFS= read -r id; do [ -n "$id" ] && printf '%s\n' "$id"; done \
  <<< "$CAW_GATE_REQUIRED_CHECKS"
```

That loop shows where the ids come from, not what makes one passed. A gate that writes every
declared id as `passed` whenever its suite is green has turned the architect's required checks
into a restatement of the exit code. Bind each id to the tests that prove it instead. One install
marks tests with the id they prove (a pytest marker, `@pytest.mark.gate_check("<id>")`) and lets
a plugin write the manifest: an id is `passed` only if at least one test carrying it ran and every
one of them passed. An id that no test carries makes the gate **red**, not refused, so the
executor is sent back to write the test rather than the build stopping on infrastructure. Any
test runner with tags or name patterns can take the same shape.

Gate scratch belongs in `CAW_GATE_ARTIFACTS_DIR`. The engine creates that directory for every run
and removes it afterwards, and it reads back only the files the manifest lists as artifacts, so
anything else written there is ignored. A gate that cleans up after itself with
`trap 'rm …' EXIT` needs no cleanup at all there. That also matters because some agent hosts
refuse to run a shell script containing `rm`. On a hand run the variable is unset; a gate should
then write nothing it would have to remove.

CAW owns the resulting receipt. It records the command result, bounded output and artifact
digests against the exact delivery digest. Manifest files are limited to 1 MiB, 128 checks and 32
artifacts. Each artifact is at most 16 MiB and all artifacts together at most 64 MiB. Paths must
be relative regular files without symlink components. Archive directory-style result bundles
before listing them, for example as `.xcresult.zip`.

The reviewer and every `weak` replay run this gate again inside an isolated write boundary. A green
delivery gate does not prove that the same command is runnable there. The live acceptance repository
used a Node gate successfully, but a direct macOS experiment against one iOS/Swift install's Xcode/Swift gate had
four of five checks fail inside the profile because native tools wrote to the per-user temp directory
and package state outside the surface; the controls passed outside it. That is a known limitation of the review boundary, not
a project failure and not evidence that the delivery gate is red. Until the boundary gains a
project-level preflight, treat toolchains needing external writable caches/temp roots as an explicit
review-capability limitation rather than silently crediting an in-surface rerun.

## Writing `index_cmd` (optional)

The enumerator rebuilds its population from scratch on every call, and on two installs the
same request came back at 60–97 and 51–118 cases: it SAMPLES what a script can settle. It is
also the most expensive role on one of them — 53% of planning spend, $6.44 a call. `index_cmd`
hands it the part that is settled, so the model's budget goes to the part no script reaches.

One command, like a gate, printing to stdout. What belongs in it is whatever your project can
list **in full**: every member of an enum, every caller of a function, every migration, every
route, every numbered section of a specification against the files that cite it. What does not
belong is anything you cannot close — a summary, an architectural overview, advice.

New profiles set `index_format: json-v1`. The command must print one strict object:

```json
{
  "api_version": 1,
  "sets": [
    {
      "id": "public-routes",
      "label": "Public HTTP routes",
      "source": "scripts/project-index.mjs",
      "members": ["GET /health", "POST /orders"]
    }
  ]
}
```

Set ids and members must be unique inside their scope. Unknown fields, malformed output,
duplicate ids or members, non-zero exit, oversized output, and a rendered index above the prompt
cap stop planning before a provider call. CAW never truncates a structured closed set.

Profiles installed before this contract and lacking `index_format` keep `text-v0`: their stdout
is passed as before, and command failure stays non-fatal. Set `index_format: json-v1` only after
the command emits the object above.

**A set may only be drawn from what the project says it MUST do, never from what it records
having done.** An archive of finished tasks carries section numbers exactly like a
specification does, and no pattern tells them apart — one clone read 252 numbered references
in one project's closed-task reports as a numbered source of truth and advised that project to
start annotating code against it. A section nobody cites means "possibly uncovered" in a
specification and means nothing at all in a report about work that shipped a year ago. If the
two live in one tree, the boundary is the directory, and drawing it costs no edits: on that
project all 252 stopped being noise the moment the index was scoped to the normative half.

**And when a document does not fit the instrument, move the instrument.** The first proposal
there was to renumber the documents so the script could read them — which for a report of a
closed task is falsification, not tidying. Instruments are cheap and revisable; the record of
what happened is neither. This is more general than indexing, and it is the rule the gate obeys
too: a check that cannot see something is narrowed or replaced, never answered by editing what
it looks at.

**Verify every set against a count taken on a different axis, before you trust it.** Not a
second pattern of the same shape: a verification written quickly regresses to the simpler
pattern, so its error has a direction, and two clones doing this on one day both under-reported.
One returned 174 headings against its own extractor's 204, missing every `## 2. Title` — a dot
with no digit after it. Another read 0 numbered headings off a tree carrying 55 and 0 code
references off one carrying 87, the latter because that project cites sections in words rather
than a sign. **A zero is what a wrong pattern produces**, so treat one as a reason to count
again, never as a result. Measured earlier the same way: the obvious pattern for "every route"
on one project returned 22 where the real number was 90, and its own commit messages said 82.
A script that quietly under-reports is worse than no script, because the enumerator is about to
be told the set is closed.

In legacy `text-v0`, failure remains non-fatal. No command, an empty print, or a non-zero exit
makes the run enumerate as it always has. Output above the cap is truncated, the run says how much
was dropped, and the enumerator is told it may not treat any set in there as closed. In both
formats a visible index member can still be cited with the exact digest, line range and excerpt;
the model never turns that address into a global completeness claim.
