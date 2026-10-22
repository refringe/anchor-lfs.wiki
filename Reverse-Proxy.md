# Reverse Proxy

Running Anchor LFS behind a reverse proxy is recommended for production deployments to provide TLS termination, additional security, and integration with your existing infrastructure.

## Important: Base URL Configuration

> [!WARNING]
> **Always set `base_url` in production.** Without an explicit `base_url`, the server derives transfer URLs from `X-Forwarded-Proto` and `X-Forwarded-Host` request headers. Only peers in `trusted_proxies` can set those headers, but a misconfigured proxy, or a client on a trusted network, could still influence the generated URLs and redirect LFS transfers to a malicious server. Setting `base_url` explicitly eliminates this attack surface entirely.

For production use behind a reverse proxy, you have two options for ensuring correct URL generation:

### Option 1: Set `base_url` (Recommended)

Set `base_url` in your configuration to the external URL:

```toml
[options]
base_url = "https://lfs.example.com"
```

This is the simplest and most reliable approach. The server uses this URL directly for all generated action hrefs, regardless of request headers.

### Option 2: Forward Headers

If `base_url` is not set, the server derives URLs from request headers:

- **`X-Forwarded-Proto`**: Must be set to `https` (or `http`)
- **`X-Forwarded-Host`**: Must be set to the external hostname (and port, if non-standard)

Your reverse proxy must set these headers, and its address must be in `trusted_proxies` (see below). The `X-Forwarded-Host` header is also validated by the server to prevent header injection attacks.

## Trusted Proxies

The server honours `X-Forwarded-For`, `X-Forwarded-Host` and `X-Forwarded-Proto` only when the connection comes from an address in `trusted_proxies`, and removes them from every other request. By default this is loopback and the private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`), which covers a proxy on the same host, in the same Docker network, or on the LAN. A client connecting directly from a public address therefore cannot spoof the headers.

The client IP used for rate limiting and logging is the rightmost `X-Forwarded-For` address that is not itself in `trusted_proxies`. With the default ranges, clients on your private network look like proxies too, so all of them share the proxy's address and rate limit. To tell them apart, list only your proxy:

```toml
[options]
trusted_proxies = ["192.168.1.2"]
```

If a CDN or other public proxy sits in front of your own proxy, add its published ranges as well. If nothing proxies the server, set `trusted_proxies = []`.

A trusted proxy can also send `X-Request-ID`, and the server then uses that ID in its response header and log lines instead of generating one, so a request can be followed through both logs. The ID must be 1 to 128 letters, digits, dots, underscores or hyphens; anything else is replaced. With Nginx, add `proxy_set_header X-Request-ID $request_id;` to the `location` block and include `$request_id` in the Nginx log format. Like the forwarded headers, `X-Request-ID` is removed from requests that do not come from a trusted proxy.

## Timeout Considerations

Anchor LFS intentionally omits fixed read/write timeouts to support large file transfers. Configure your reverse proxy accordingly:

- **Disable or increase proxy timeouts** for the LFS endpoint paths to avoid killing legitimate large uploads/downloads
- **Keep timeouts for other services** as normal

## Nginx

### Basic Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name lfs.example.com;

    ssl_certificate     /etc/ssl/certs/lfs.example.com.pem;
    ssl_certificate_key /etc/ssl/private/lfs.example.com.key;

    # Disable request body size limit (LFS files can be very large)
    client_max_body_size 0;

    # Increase timeouts for large file transfers
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    proxy_connect_timeout 10s;

    # Disable request buffering (stream directly to backend)
    proxy_request_buffering off;

    location / {
        proxy_pass http://127.0.0.1:5420;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;

        # Pass through large responses without buffering
        proxy_buffering off;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name lfs.example.com;
    return 301 https://$host$request_uri;
}
```

### Nginx with Docker Compose

```yaml
services:
  anchor-lfs:
    image: ghcr.io/refringe/anchor-lfs:latest
    volumes:
      # On Linux hosts, create the data directory owned by the image's anchor user first:
      # mkdir -p data && sudo chown 100:101 data
      - ./data:/app/data
      - ./config.toml:/app/config.toml:ro
    restart: unless-stopped
    stop_grace_period: 45s

  nginx:
    image: nginx:alpine
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - /etc/ssl/certs:/etc/ssl/certs:ro
      - /etc/ssl/private:/etc/ssl/private:ro
    depends_on:
      - anchor-lfs
    restart: unless-stopped
```

Update the Nginx config to proxy to the Docker service name:

```nginx
proxy_pass http://anchor-lfs:5420;
```

## Caddy

### Basic Configuration

```
lfs.example.com {
    reverse_proxy localhost:5420
}
```

Caddy automatically handles TLS certificates via Let's Encrypt. No additional timeout configuration is needed as Caddy handles large transfers by default.

### Caddy with Docker Compose

```yaml
services:
  anchor-lfs:
    image: ghcr.io/refringe/anchor-lfs:latest
    volumes:
      # On Linux hosts, create the data directory owned by the image's anchor user first:
      # mkdir -p data && sudo chown 100:101 data
      - ./data:/app/data
      - ./config.toml:/app/config.toml:ro
    restart: unless-stopped
    stop_grace_period: 45s

  caddy:
    image: caddy:alpine
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - anchor-lfs
    restart: unless-stopped

volumes:
  caddy_data:
  caddy_config:
```

With this Caddyfile:

```
lfs.example.com {
    reverse_proxy anchor-lfs:5420
}
```

## Apache

### Basic Configuration

Enable the required modules:

```bash
sudo a2enmod proxy proxy_http ssl headers
```

```apache
<VirtualHost *:443>
    ServerName lfs.example.com

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/lfs.example.com.pem
    SSLCertificateKeyFile /etc/ssl/private/lfs.example.com.key

    # Disable request body size limit
    LimitRequestBody 0

    # Increase timeouts for large transfers
    ProxyTimeout 3600
    TimeOut 3600

    # Disable response buffering
    ProxyPass / http://127.0.0.1:5420/ nocanon
    ProxyPassReverse / http://127.0.0.1:5420/

    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Host "lfs.example.com"
</VirtualHost>

<VirtualHost *:80>
    ServerName lfs.example.com
    Redirect permanent / https://lfs.example.com/
</VirtualHost>
```

## Traefik

### Docker Compose with Traefik Labels

```yaml
services:
  anchor-lfs:
    image: ghcr.io/refringe/anchor-lfs:latest
    volumes:
      # On Linux hosts, create the data directory owned by the image's anchor user first:
      # mkdir -p data && sudo chown 100:101 data
      - ./data:/app/data
      - ./config.toml:/app/config.toml:ro
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.lfs.rule=Host(`lfs.example.com`)"
      - "traefik.http.routers.lfs.entrypoints=websecure"
      - "traefik.http.routers.lfs.tls.certresolver=letsencrypt"
      - "traefik.http.services.lfs.loadbalancer.server.port=5420"
    restart: unless-stopped
    stop_grace_period: 45s

  traefik:
    image: traefik:v3.0
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./traefik.yml:/etc/traefik/traefik.yml:ro
      - traefik_certs:/certs
    restart: unless-stopped

volumes:
  traefik_certs:
```

## Security Considerations

When running behind a reverse proxy:

1. **Restrict direct access**: Bind Anchor LFS to `127.0.0.1:5420` (or use Docker networking) so it's only accessible through the proxy
2. **Trust forwarded headers**: Set `trusted_proxies` to your proxy's address so no other peer can supply `X-Forwarded-*` headers, and have the proxy overwrite any client-supplied ones
3. **Use `base_url`**: Setting `base_url` is more reliable than depending on forwarded headers and eliminates header-based attack surface entirely

## Next Steps

- [[Configuration]]: Full configuration reference
- [[Docker]]: Docker deployment
- [[Security]]: Security considerations
