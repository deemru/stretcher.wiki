# Stretcher Installation and Basic Configuration

## Installation

Download and install the latest Stretcher release for Linux (AMD64):

```bash
curl -L -o stretcher.deb https://github.com/deemru/stretcher/releases/latest/download/stretcher_linux_amd64.deb \
    && dpkg -i stretcher.deb \
    && unlink stretcher.deb \
    && service stretcher status
```

- Downloads the latest `.deb` package.
- Installs it using `dpkg`.
- Deletes the downloaded package.
- Checks the status of the `stretcher` service.

---

## Service Configuration

Edit the systemd service file for Stretcher and apply changes:

```bash
nano /etc/systemd/system/stretcher.service \
    && systemctl daemon-reload \
    && systemctl restart stretcher.service \
    && journalctl -u stretcher -f -n 100
```

- Opens the service file for editing.
- Reloads systemd to apply changes.
- Restarts the Stretcher service.
- Streams the last 100 log entries and follows the log output.
