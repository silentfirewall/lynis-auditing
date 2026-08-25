# lynis-auditing

An agent skill for auditing and hardening Unix/Linux servers with **Lynis** (the CISOfy security auditing tool).

Teaches an agent (on behalf of a sysadmin) how to:

- Choose a scan mode (`audit system`, `--pentest`, `--forensics`, `audit dockerfile`, remote)
- Scope an audit (`--tests-from-group`, `--tests-from-category`, `--tests`, `--profile`)
- Interpret warnings vs suggestions and the hardening index
- Find remediation guidance per finding
- Use profiles (`custom.prf`) and custom tests/plugins
- Automate audits via cron/systemd and gate on exit codes
- Avoid the common pitfalls (non-root auto-pentest mode, exit-0 ≠ clean, `--no-log` dropping findings, `--tests-from-group` single-arg behavior)

## Install

Clone (or copy) into your agent runtime's skills directory:

```bash
# opencode
git clone https://github.com/silentfirewall/lynis-auditing ~/.config/opencode/skills/lynis-auditing

# cross-runtime alias (opencode, Codex, Gemini CLI, Claude Code)
git clone https://github.com/silentfirewall/lynis-auditing ~/.agents/skills/lynis-auditing
```

## License

MIT (skill documentation). Lynis itself is GPLv3 (https://cisofy.com/lynis/).