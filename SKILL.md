---
name: lynis-auditing
description: Use when auditing or hardening Unix/Linux servers with Lynis (the CISOfy security auditing tool) — running a local, remote, or dockerfile security scan; choosing scan mode (system, pentest, forensics) or scope (--tests-from-group, --tests-from-category, --tests, --profile); interpreting warnings, suggestions, or the hardening index; remediating findings; writing custom.prf profiles or custom tests/plugins; or automating audits via cron/systemd with exit-code gating.
---

# Lynis Auditing

## Overview

Lynis is an open-source (GPLv3), POSIX-shell security auditing and hardening tool that inspects a Unix system and reports weaknesses (warnings) and hardening opportunities (suggestions), each with a remediation solution. It needs no installation (run from the source dir or install a package), runs unprivileged but reports more as root, and writes everything to a log plus a machine-readable report. Core loop: **audit → interpret → remediate → re-audit** and track the hardening index over time.

## When to Use

- Initial security audit of a fresh or inherited server
- Hardening pass ("what should I lock down on this box?")
- Baseline before/after config changes or upgrades (compare `hardening_index` in reports)
- Compliance-style spot checks (auditd, file permissions, sshd, firewall, EOL software)
- Non-privileged recon for pentests (`--pentest`)
- Reviewing a Dockerfile (`audit dockerfile`)
- Automating recurring audits (cron / systemd timer)

Do NOT use for: live incident response, network service discovery, or per-package CVE databases (Lynis flags *vulnerable packages found* but is not a scanner replacement).

## Quick Reference

| Task | Command |
|---|---|
| Full local audit (as root) | `sudo lynis audit system` |
| Full local audit, non-interactive | `sudo lynis audit system --cronjob --no-colors` |
| Non-privileged pentest | `lynis audit system --pentest` |
| Scoped: only SSH + filesystem tests | `lynis audit system --tests-from-group "ssh filesystems"` |
| Only specific tests | `lynis audit system --tests "SSH-7408 FILE-6310"` |
| Custom profile | `lynis audit system --profile /etc/lynis/custom.prf` |
| Dockerfile review | `lynis audit dockerfile <file>` |
| Remote system | `lynis audit system remote <host>` |
| Show valid scope values | `lynis show categories`, `lynis show groups`, `lynis show profiles`, `lynis show options` |
| Explain a test | `lynis show details <TEST-ID>` |
| Version / update check | `lynis update info` |

Modes: `--pentest` (non-privileged, shows points of interest), `--forensics` (mounted/offline system), `--cronjob` (forces audit system, no colors/breaks), `--wait`/`--quick` (interactive vs. default non-interactive).

### Exit codes (scripting)

| Code | Meaning |
|---|---|
| 0 | Scan completed normally |
| 1 | Fatal error |
| 64 | Unknown/incomplete parameter |
| 65 | Incorrect data |
| 66 | Can't open file/directory |
| 78 | Warnings found **and** `error-on-warnings=yes` |

**Exit 0 does NOT mean "no findings".** It means the scan ran. To gate on findings: set `error-on-warnings=yes` in a custom profile (Lynis then exits 78 on any warning), or grep the report file (`grep -E '^warning|^suggestion'` in the `.dat`).

## Core workflow

1. **Pick mode + scope.** Default `audit system`. Non-privileged runs auto-switch to pentest mode and skip root-only tests (listed at the end of output) — use `sudo` for full coverage. Narrow scope with `--tests-from-group "..."` (space-separated, quoted — the flag takes ONE argument; passing it twice silently overrides the first) or `--profile`.

2. **Run it.**
   ```bash
   sudo lynis audit system --cronjob --no-colors
   ```
   Default outputs: root → `/var/log/lynis.log` + `/var/log/lynis-report.dat`; non-root → `$HOME/lynis.log` + `$HOME/lynis-report.dat`. Override with `--log-file`/`--report-file`. **`--no-log` disables the warnings/suggestions blocks in the report** (message: "No suggestions or warnings will be displayed in report (due to missing log file)") — avoid it if you want findings.

3. **Interpret.**
   - **Warnings** (`!`, red) = weaknesses/risks → fix first.
   - **Suggestions** (`*`, yellow) = hardening improvements.
   - Each finding lists `Details` and `Solution`; deep-dive with `lynis show details <TEST-ID>` or the per-test control page `https://cisofy.com/lynis/controls/<TEST-ID>/`.
   - **Hardening index** (0–100, color bar): <50 red, 50–79 yellow, 80–89 green, ≥90 green. It's a simplified first-impression/comparison metric — **a 100 does not mean secure**.
   - The `.dat` report is `key=value` (e.g. `hardening_index=65`, `test_group=`, `os=`) — good for baselines and diffs.

4. **Remediate, then re-audit.** Fix warnings first, then high-value suggestions. Re-run and compare `hardening_index` to prove progress. Use `sudo` so the re-audit covers root-only tests.

## Profiles & plugins (brief)

- Never edit `default.prf`. Copy changed settings into `custom.prf` in the same directory (or `/etc/lynis/custom.prf`). Find the dir with `lynis show profiles`.
- Profiles are injection-checked; use `--profile <file>` to apply one.
- Useful settings: `machine-role=server|workstation|personal`, `show-report-solution=yes`, `error-on-warnings=yes`, `ntpd-role=`, `pause-between-tests=0`.
- Custom tests live in `include/tests_custom` (template: `include/tests_custom.template`); plugins are `plugin_<name>_phase1|2` files enabled via `plugin=<name>` in a profile. Both use `Register`/`Display`/`ReportWarning`/`ReportSuggestion` from `include/functions`.

## Automation

```cron
0 2 * * 1  cd /usr/local/lynis && sudo ./lynis audit system --cronjob --quiet --no-plugins
```

- `--cronjob` is the cron-safe mode (no colors, no prompts). `--quiet` silences screen output.
- Overwrite risk: the default report is overwritten each run — pass `--report-file /var/log/lynis-report-$(date +\%F).dat` to keep history, then diff `hardening_index`.
- A systemd service+timer example ships in the source under `extras/systemd/`.
- For alerting, set `error-on-warnings=yes` in a profile and check for exit 78.

## Common mistakes

| Mistake | Fix |
|---|---|
| Forgetting sudo → fewer tests, auto-pentest mode | Run as root for full audit |
| Treating exit 0 as "clean" | Exit 0 = scan ran; gate on `error-on-warnings=yes`/exit 78 or grep the report |
| Passing `--tests-from-group` twice | One quoted, space-separated list: `"ssh filesystems"` |
| `--no-log` then missing findings | `--no-log` suppresses warnings/suggestions in the report |
| Editing `default.prf` | Copy settings into `custom.prf` |
| Reading 100 as "fully hardened" | Index is a comparison metric; read the findings |
| Audits hanging on `grpck` | Run `grpck` manually first — it can prompt for input |
| Not checking EOL software | `lynis show eol` / `db/software-eol.db` for EOL OS/software |

## Deep reference

- Official docs: https://cisofy.com/documentation/lynis/ — man page: `lynis show man`
- Control/remediation pages: `https://cisofy.com/lynis/controls/<TEST-ID>/`
- The Lynis source (if available locally) is the authoritative reference: `include/functions` (Register/Display/AddHP APIs), `db/tests.db` (all test IDs/groups), `include/tests_*` (per-category implementations), `extras/systemd` (timer files).