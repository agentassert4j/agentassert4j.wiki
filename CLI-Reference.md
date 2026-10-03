# CLI reference

| Command | What it does |
|---------|--------------|
| `baseline` | Seed each invocation's approved shape set from recordings (latest execution per invocation, seed record disclosed; idempotent); `--force` rebuilds after a judgment-semantics upgrade |
| `baseline export` | Export the acceptance pack (`--task` to narrow; `--include-samples` appends force-masked samples) |
| `status` | Invocation list and baseline status; `--diff` shows pending candidate diffs; `--invocation` narrows |
| `replay` | Whole-project template-drift detection and task alignment (zero LLM calls by default); `--task`/`--invocation` narrowing; `--re-drive` controlled review; `--member-check` stability probe |
| `accept` / `reject` | Adjudicate the candidate shape (add to the approved set / discard). bare = every pending candidate; `--invocation <target>` narrows |
| `rollback` | Restore the invocation's whole approved set from an archived version snapshot (`--invocation` and `--version` both required) |
| `record show` | Echo one stored interaction's raw wire payloads (troubleshooting/forensics) |
| `verify` | Delivery acceptance: pack × locally recorded chains (read-only); `--dry-run` previews the pairing, `--report` writes the markdown evidence |
| `rules` | List built-in behavior checks and rules-file syntax |
| `graph show` | Read-only value-flow provenance graph (HIGH edges carry the matched value and record pair) |
| `audit` | List governance writes from the event timeline (verb/actor/time/code ref, including reject and rollback) |
| `mcp` | Run as a stdio MCP server (17 tools mirroring CLI verbs, for non-Java AI hosts) |
| `doctor` | Read-only health check in deterministic sections: identity, coverage, rules; advisory only (exit 0 in normal operation) |
| `completion` | Emit a shell completion script (bash style) |

Every command also has a short alias (`s`, `b`, `a`, `g`, `v`, `d`, `c`, `rp`, `rj`, `rb`, `ru`, `au`,
`m` — full names always kept, visible in `--help`); the `completion` script registers them in your shell.

**Exit-code contract**:

| Exit code | Meaning | CI action |
|----------|---------|-----------|
| `0` | No deviation | Pass |
| `1` | Behavioral deviation (including missing/added steps) | Human adjudication: accept / reject |
| `2` | Usage or infrastructure failure / incomplete evidence (budget exhausted, coverage gap, `--ci` with unbaselined invocations, judgment-semantics mismatch) | Fix the environment; not a regression |

The machine channel (`--json`, one schema-tagged document per line, the `error/1` failure envelope)
and every command's full semantics live in the [Operations Handbook](Operations-Handbook).
