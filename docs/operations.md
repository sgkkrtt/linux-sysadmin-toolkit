# Operations & Restore Guide

## Before Running a Backup

Choose a stable source directory and a private destination directory. Verify available disk space and permissions first. For databases or stateful services, export data with the application's native dump tool beforehand. Run a dry run first, review both resolved paths, and then pass `--apply`.

Store a copy off-host: an archive on the same disk does not protect against hardware failure. Archives are unencrypted, so avoid storing secrets in shared locations.

## Verify and Restore

For an archive created by this tool from a trusted source:

```bash
cd "$HOME/backup-lab"
sha256sum -c backup-REPLACE.tar.gz.sha256
tar -tzf backup-REPLACE.tar.gz
mkdir -m 700 restore-review
tar -xzf backup-REPLACE.tar.gz --no-same-owner --no-same-permissions -C restore-review
```

Replace `backup-REPLACE.tar.gz` with your actual archive filename. Inspect the extracted files inside `restore-review` before copying them back into place. Never extract an untrusted archive with `sudo`. Compare a representative file against the original and open it with its usual application. Practice restores regularly.

## Scheduled Disk Checks (systemd)

The example systemd units assume a dedicated `toolkit` user (created by the administrator) and a repository checkout in `/opt/linux-sysadmin-toolkit`. They are reference templates, not an automated installer.

Adjust `User`, `WorkingDirectory`, the Python path, and `--threshold` for your host. Validate both unit files with `systemd-analyze verify`, then copy them into `/etc/systemd/system/`. After reviewing them, reload systemd and enable the timer:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now toolkit-disk.timer
```

Inspect logs and schedule status with `journalctl -u toolkit-disk.service` and `systemctl list-timers`. Exceeding the disk threshold causes the service to exit with status `1` (failed); no email or external alert is sent automatically. To remove the scheduled check:

```bash
sudo systemctl disable --now toolkit-disk.timer
```

Then delete both unit files from `/etc/systemd/system/` and run `sudo systemctl daemon-reload`.
