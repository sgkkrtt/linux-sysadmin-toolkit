# Design & Technical Trade-offs

## A Small, Auditable Codebase

Using Python's standard library makes it straightforward to emit structured JSON, test failure paths, and create archives without shelling out to external commands. The tool invokes no external binaries and never modifies user accounts, firewalls, or system services.

Its three subcommands cover everyday administrative checks: host inventory, disk capacity monitoring, and local directory backups. New features should address a concrete operational need and ship with error-path tests before expanding the command surface.

## Safety Guardrails

Backups require an explicit `--apply` flag; dry-run mode creates no files. Each archive is created via a unique temporary file with `0600` permissions to prevent overwrites and restrict local access. Symlinks and special files (sockets, devices, FIFOs) are skipped. No deletion or retention policy is built in.

The source directory must be stable and under your control: this is not a filesystem snapshot, and path checks cannot prevent every concurrent race condition. Do not run the tool as `root` against directories writable by untrusted users. Archives do not preserve ACLs, extended attributes, or SELinux contexts. SHA-256 detects file corruption or tampering after creation, but does not prove origin authenticity.

## Validation

The test suite covers dry-run mode, archive contents, SHA-256 checksums, file permissions, forbidden paths, symlink/FIFO exclusion, cleanup on failure, and CLI exit codes. Disk threshold boundaries are tested with mocked usage figures so no disk ever needs to be filled during testing.

CI runs the same validation suite (`make check`) on Python 3.11 and 3.12. Passing CI does not guarantee compatibility across every Linux distribution. The provided systemd unit templates should be adapted and verified on the target host before enabling them.
