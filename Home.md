# Anchor LFS Wiki

Anchor LFS is a lightweight, standalone [Git LFS](https://git-lfs.com/) server written in Go. It authenticates users against GitHub organisation and repository permissions, allowing you to self-host your Git LFS storage while leveraging existing GitHub access controls.

## Key Features

- Full [Git LFS Batch API](https://github.com/git-lfs/git-lfs/blob/main/docs/api/batch.md) compliance
- [File Locking API](https://github.com/git-lfs/git-lfs/blob/main/docs/api/locking.md) for coordinating concurrent edits
- GitHub-based authentication with permission checking (pull/push)
- Multiple repository endpoints from a single instance
- Local filesystem or S3-compatible object storage (AWS S3, Cloudflare R2, MinIO, etc.)
- HMAC-signed transfer URLs with configurable expiration
- SHA-256 integrity verification on upload
- Configurable per-endpoint visibility (public/private)
- Per-IP rate limiting on the batch and lock API
- Optional Prometheus metrics on a separate port
- Docker-first deployment

## Wiki Contents

- **[[Installation]]:** Building from source and installing the binary
- **[[Running the Server]]:** All the ways to start and run Anchor LFS
- **[[Docker]]:** Docker and Docker Compose deployment
- **[[Configuration]]:** Complete reference for all configuration options
- **[[Storage Backends]]:** Local filesystem and S3-compatible storage setup
- **[[Authentication]]:** GitHub authentication, GitHub Enterprise, and access control
- **[[Reverse Proxy]]:** Nginx, Caddy, and Apache reverse proxy configurations
- **[[Git LFS Client Setup]]:** Configuring Git clients to use your server
- **[[API Reference]]:** HTTP endpoints and the Git LFS protocol
- **[[File Locking]]:** Using the file locking API for concurrent edit coordination
- **[[Security]]:** HMAC signing, rate limiting, and security considerations
- **[[Operations]]:** Backups, upgrades, key rotation, moving to S3, and removing unused objects
- **[[Troubleshooting]]:** Common issues and how to resolve them

## Quick Links

- [Source Code](https://github.com/refringe/anchor-lfs)
- [License (AGPL-3.0)](https://github.com/refringe/anchor-lfs/blob/main/LICENSE)
- [Report an Issue](https://github.com/refringe/anchor-lfs/issues)
