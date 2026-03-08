# Running the Server

Anchor LFS can be run directly as a binary, via Docker, or as a system service. This page covers all methods.

## Quick Start

1. Copy the example configuration:
   ```bash
   cp config.toml.example config.toml
   ```
2. Edit `config.toml` with your endpoints (see [[Configuration]])
3. Run the server:
   ```bash
   make run
   # or
   ./bin/anchor-lfs
   ```

The server listens on `:5420` by default.

## Running the Binary Directly

After [[building|Installation]], run the binary from the project directory:

```bash
./bin/anchor-lfs
```

The server looks for `config.toml` in the current working directory by default. Override the config path with an environment variable:

```bash
ANCHOR_LFS_CONFIG=/etc/anchor-lfs/config.toml ./bin/anchor-lfs
```

## Graceful Shutdown

The server handles `SIGINT` (Ctrl+C) and `SIGTERM` gracefully. On receiving either signal it:

1. Stops accepting new connections
2. Waits up to **30 seconds** for in-flight requests to complete
3. Closes authenticator background goroutines (cache sweepers)
4. Zeros signing key material in memory
5. Exits

## Running as a Systemd Service

Create a service file at `/etc/systemd/system/anchor-lfs.service`:

```ini
[Unit]
Description=Anchor LFS Server
After=network.target

[Service]
Type=simple
User=anchor-lfs
Group=anchor-lfs
WorkingDirectory=/opt/anchor-lfs
ExecStart=/opt/anchor-lfs/anchor-lfs
Restart=on-failure
RestartSec=5

# Configuration
Environment=ANCHOR_LFS_CONFIG=/etc/anchor-lfs/config.toml

# Hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/anchor-lfs
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Then enable and start the service:

```bash
# Create a dedicated user
sudo useradd --system --no-create-home --shell /usr/sbin/nologin anchor-lfs

# Create directories
sudo mkdir -p /opt/anchor-lfs /etc/anchor-lfs /var/lib/anchor-lfs
sudo cp bin/anchor-lfs /opt/anchor-lfs/
sudo cp config.toml /etc/anchor-lfs/
sudo chown -R anchor-lfs:anchor-lfs /var/lib/anchor-lfs

# Update config to use the data directory
# Set data_directory = "/var/lib/anchor-lfs" in /etc/anchor-lfs/config.toml

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable anchor-lfs
sudo systemctl start anchor-lfs

# Check status
sudo systemctl status anchor-lfs
sudo journalctl -u anchor-lfs -f
```

## Running with Docker

See the [[Docker]] page for Docker and Docker Compose deployment.

## Health Check

Verify the server is running:

```bash
curl http://localhost:5420/health
# {"status":"ok","version":"v1.0.0"}
```

## Logging

By default, Anchor LFS logs JSON-formatted messages to stderr. To enable human-readable console output with debug-level verbosity, set `additional_logging = true` in the `[options]` block of your configuration file, or view the [[Configuration]] page for details.

## Next Steps

- [[Configuration]]: Full configuration reference
- [[Reverse Proxy]]: Put Anchor LFS behind Nginx, Caddy, or Apache
- [[Docker]]: Container deployment
