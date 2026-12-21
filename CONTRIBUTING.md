# Contributing

Start by describing the issue and a reproducible example without posting sensitive paths or personal data. Any new command must include `--help` text, documentation, and unit tests covering its error cases.

Run `make check` before submitting a change. Tests must remain unprivileged and must not modify system services or host files. Keep dependencies minimal (standard library preferred) and avoid implicit destructive actions.
