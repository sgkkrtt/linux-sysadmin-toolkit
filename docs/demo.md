# Quick Demo Walkthrough

1. Run `python3 -m sysadmin_toolkit inventory`. Explain the difference between CPU count and load average, then inspect available memory (`MemAvailable`).
2. Run `python3 -m sysadmin_toolkit disk --threshold 85`. Check free space and verify the exit code with `echo $?`.
3. Create a temporary directory with a sample text file (no personal data). Run a dry-run backup to a separate destination directory and confirm that nothing was written.
4. Re-run with `--apply`, verify the `.sha256` checksum, and restore the archive into an empty directory following the [operations guide](operations.md).
5. Run `make check`. Highlight the unit test that rejects a destination nested inside the source directory.

For a live presentation, keep your own test outputs and walk through one intentional limitation. Automated unit tests verify local behavior, not full production deployment readiness.
