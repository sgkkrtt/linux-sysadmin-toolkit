# Linux Sysadmin Toolkit

[![Validation](https://github.com/sgkkrtt/linux-sysadmin-toolkit/actions/workflows/validate.yml/badge.svg)](https://github.com/sgkkrtt/linux-sysadmin-toolkit/actions/workflows/validate.yml)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A lightweight, zero-dependency Python CLI built strictly on the standard library for read-only Linux system inventory, disk usage monitoring, and safe dry-run-by-default directory backups with structured JSON output.

No cloud account, no background agent, and no remote service—every command prints machine-readable JSON to `stdout` for easy scripting, monitoring, and reporting.

## Quick Start

**Requirements:** Linux or WSL2, Python 3.11+. Diagnostics and tests do not require `sudo`.

```bash
git clone https://github.com/sgkkrtt/linux-sysadmin-toolkit.git
cd linux-sysadmin-toolkit
python3 -m sysadmin_toolkit inventory
python3 -m sysadmin_toolkit disk --path / --threshold 85
make check
```

Installation is optional. To install the `linux-toolkit` console entry point in a virtual environment:

```bash
python3 -m venv .venv
.venv/bin/pip install .
.venv/bin/linux-toolkit inventory
```

## Example JSON Output

`python3 -m sysadmin_toolkit inventory`:

```json
{
  "hostname": "linux-host",
  "kernel": "6.8.0-45-generic",
  "architecture": "x86_64",
  "cpu_count": 4,
  "load_average": [
    0.18,
    0.12,
    0.09
  ],
  "memory_bytes": {
    "MemTotal": 16788353024,
    "MemAvailable": 12456837120
  }
}
```

`python3 -m sysadmin_toolkit disk --path / --threshold 85`:

```json
{
  "path": "/",
  "total_bytes": 105089261568,
  "free_bytes": 68421054464,
  "used_percent": 34.89,
  "alert": false,
  "threshold": 85
}
```

## Commands

| Command | Purpose | Writes to disk? |
| --- | --- | --- |
| `inventory` | Hostname, kernel, architecture, CPU count, load average, and memory | No |
| `disk` | Filesystem capacity check with threshold alerting (`--path`, `--threshold`) | No |
| `backup` | Safe local `.tar.gz` directory backup with SHA-256 checksum | Only with `--apply` |

## Safe Backups (`--apply`)

`backup` runs in **dry-run mode by default** and creates no files until `--apply` is explicitly passed:

```bash
mkdir -p "$HOME/backup-lab"
# 1. Dry run (no files written):
python3 -m sysadmin_toolkit backup --source ./docs --destination "$HOME/backup-lab"

# 2. After verifying paths, apply the backup:
python3 -m sysadmin_toolkit backup --source ./docs --destination "$HOME/backup-lab" --apply
```

Built-in safety guardrails:
- Each archive gets a unique UTC-timestamped filename (`0600` permissions) plus a matching `.sha256` checksum file (`0600`).
- Existing files are never overwritten; partial archives are automatically deleted on error.
- Symlinks, sockets, devices, and FIFOs are excluded.
- The destination directory must already exist and reside outside the source directory; backing up `/` is refused.

## Exit Codes

| Code | Meaning |
| --- | --- |
| `0` | Success (no alert triggered) |
| `1` | Disk usage threshold reached or exceeded (`alert: true`) |
| `2` | Usage, validation, or runtime error |

JSON output is always written to `stdout`; error messages are written to `stderr`.

## Repository Structure

- `sysadmin_toolkit/` — CLI entry point and core logic
- `tests/` — Unprivileged unit tests running in isolated temporary directories
- `examples/systemd/` — Hardened systemd service and hourly timer templates for disk checks
- `docs/` — Design rationale, operations/restore runbook, and demo walkthrough
- `.github/workflows/` — Automated CI validation (`make check`) on Python 3.11 and 3.12

## Documentation

- [Demo Walkthrough](docs/demo.md) — Step-by-step live demonstration script
- [Design & Trade-offs](docs/design.md) — Architecture, safety guardrails, and testing scope
- [Operations & Restore](docs/operations.md) — Verification, safe archive restoration, and systemd setup

## Intentional v1 Limitations

This initial release stays intentionally small and auditable:
- No encryption, automatic rotation/retention, incremental backups, or automated restore.
- Not a full-server backup solution—stop active services or use native dump tools (e.g., for databases) to guarantee application-consistent backups.
- Does not preserve ACLs, extended attributes, or SELinux contexts.
