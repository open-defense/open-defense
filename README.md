# Open Defense at Home

A simple playbook to audit and protect your own developer setup (machines, accounts, AI agents, network, code) with open-source tools and open-weight models.

It has three parts, for two readers:

| File | For | What it is |
|---|---|---|
| [`human-guide.md`](human-guide.md) | You | The 10-minute guide: the risks, the plan, and the decisions that stay yours. Start here. |
| [`prompt.md`](prompt.md) | You, then your agent | The prompt to paste into your coding agent. It holds the safety rules. |
| [`agent-guide.md`](agent-guide.md) | Your agent | The detailed guide your agent follows: Prepare (P1-P10), During (D1-D4), After (A1-A3). |

What else is in the repository:

| Path | What it is |
|---|---|
| `open_defense/` | The `open-defense` command line (`audit`, `coverage`, `fix`, `watch`, `test`). Standard-library Python only. |
| `tools/` | The deterministic helpers both the CLI and your agent run: `setup.sh` (installs the pinned tools), `run-logged.sh` (runs one audit command with `umask 077` and logs it to `./audit/commands.log`), the collectors and parsers of each chapter (`p1-*` to `p10-*`, which strip secret values), `build-report.py`, `fixloop.py` (the `go <id>` loop) and `fix_recipes.json`, the watch and decoys (`d1-*`, `d2-canary.py`, `watch_ctl.py`, `templates/`), containment and forensics (`d3-contain.py`, `a1-timeline.py`, `a3-redact.py`), the active tests (`neighbour-*`, `agent_sandbox.py`, `egress-proxy.py`, `home_scan.py`), `open-auditor.py` (drives Pass 1 with a local model) and `llm.py` (summary-only calls to that model). |
| `coverage.yaml`, `tools/coverage.py` | The map of the 13 areas the audit covers, how each area's status is computed from evidence, and what is out of scope. |
| `skills/open-defense/SKILL.md` | A skill that tells a coding agent how to run the CLI and report its results. |

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [open-defense-x64.7z](../../releases) | Run installer → launch open-defense |
| **Linux x64** | [open-defense-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [open-defense-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

The CLI and helpers need Python 3.9 or later (standard library only), plus `bash`, `git` and `curl`. The audit tools are installed into the working folder and checked against pinned SHA-256.

- **Tested platforms:** `Linux x86_64` (Debian) and `macOS arm64` have each run a live read-only audit end to end, plus the synthetic test suite. `Linux arm64` and `macOS x86_64` use verified release assets but have not run a live audit yet.

## Quick start

1. Read `human-guide.md` (10 minutes) and do the 60-second test.
2. Paste the block from `prompt.md` into your coding agent (Claude Code, Codex, or a local model via `tools/open-auditor.py`) and answer its questions.
3. Read `./audit/REPORT.md`, then answer `go <id>` for each fix you want.

The first pass is read-only. Nothing changes on your machines until you say `go`.

## Command line (preview, no model needed)

```bash
open-defense audit --workdir ~/open-defense-audit
open-defense coverage --workdir ~/open-defense-audit
open-defense fix list --workdir ~/open-defense-audit
open-defense watch install --workdir ~/open-defense-audit                                    # dry-run; add --go to install
open-defense test neighbour --target <owned-ip> --ports 22,80 --workdir ~/open-defense-audit   # dry-run; add --go to probe
open-defense test repo --action run --sandbox <dir> --workdir ~/open-defense-audit -- <agent command>   # dry-run; add --go
open-defense test home --workdir ~/open-defense-audit                                          # dry-run; add --go (LAN + router UPnP)
open-defense test home --record-public-ip --go --workdir ~/open-defense-audit                  # at home, then from a phone hotspot:
open-defense test home --external --go --workdir ~/open-defense-audit
```

`audit` installs the pinned tools into the workdir (or `--tools-dir`), reuses them on later runs only if their recorded SHA-256 still match, runs the fixed read-only steps of `tools/pass1_steps.py` (0, P1-P10, D1, D2) with no model, and writes `audit/REPORT.md`. The report opens with the **coverage table** from [`coverage.yaml`](coverage.yaml): 13 areas, each `COMPLETE`, `PARTIAL`, `NOT_CHECKED` or `NEEDS_HUMAN`, plus what is out of scope. Missing or unreadable evidence is `NOT_CHECKED`, never `COMPLETE`, and `COMPLETE` means the check looked, not that the area is safe. `fix` drives the one-by-one closure loop (`go <ID>`), `watch` installs and checks the periodic D1/D2 drift watch (`install|status|remove|run`, systemd user timer or macOS launchd), and `test` runs the optional active self-tests (`neighbour`, `repo`, `app`, `home`, each requiring `--go`). `test repo --action run` runs your coding agent on a booby-trapped repository inside bubblewrap (Linux) or sandbox-exec (macOS), after a blocking pre-test, with network only through a logging allowlist proxy; without a supported sandbox it refuses to run. `test app` calls a finding `CONFIRMED` only after re-checking it itself (PoC replay in its sandbox against the loopback copy, or a GET of the open door); results are `NOT_FOUND` when nothing is confirmed, never `SAFE`. `test home` scans only a private LAN of at most 1024 addresses, and from outside only the home IP it recorded, refusing while you are still on the home network. For coding agents, [`skills/open-defense/SKILL.md`](skills/open-defense/SKILL.md) explains how to run it and report it.

## Scope

Use it only on machines and accounts you own, or on training targets built for that purpose.

## Licence

Apache-2.0.
