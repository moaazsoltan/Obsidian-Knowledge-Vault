---
tags: 
aliases: 8e14a774-6f98-46b4-8431-9ab615e0a76e
created: 2025-07-07 17:19:26
modified: 2025-07-07 17:19:26
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`

## Directories
```bash
sudo mkdir -p /mnt/data/docker/apps/caddy/{data,config}
sudo touch /mnt/data/docker/apps/caddy/Caddyfile    
```
## Permissions
```bash
/mnt/data/docker/apps/caddy/data      ← TLS certs & keys
/mnt/data/docker/apps/caddy/config    ← Caddy internal state
/mnt/data/docker/apps/caddy/Caddyfile ← Your reverse proxy rules
```

```bash
sudo chown -R root:root /mnt/data/docker/apps/caddy
sudo chmod -R 700 /mnt/data/docker/apps/caddy/data
sudo chmod -R 700 /mnt/data/docker/apps/caddy/config
sudo chmod 644 /mnt/data/docker/apps/caddy/Caddyfile
```

## Docker Compose
```yaml
services:
  caddy:
    image: caddy:latest
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    networks:
      - homelab  # This connects to your existing plex container
    volumes:
      - /mnt/data/docker/apps/caddy/Caddyfile:/etc/caddy/Caddyfile
      - /mnt/data/docker/apps/caddy/data:/data
      - /mnt/data/docker/apps/caddy/config:/config

networks:
  homelab:
    external: true

```

## Caddyfile
### Simple if not in network "host" mode

```
plex.adamologist.xyz {     
	reverse_proxy plex:32400 
}
```
### White listening snippet
```bash
plex.adamologist.xyz {
    @allowlist {
        remote_ip 203.0.113.0/24 100.64.0.0/10
    }

    reverse_proxy @allowlist plex:32400
    respond "Access Denied" 403
}
```
