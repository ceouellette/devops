# Expired Let's Encrypt Certs
When the LE certs don't renew, we get a *Warning: Security Risk* error when trying to access the sites in the browser after they expire.

It seems to be coming from some failure to reach the acme servers for solving the DNS challenge. Possibly an issue with how DNS is configured in Adguard. The most recent workaround as of 2026-12-13 is as follows

## Caddy
```yaml
- name: Deploy Caddy
  community.docker.docker_container:
    name: caddy
    image: caddy-cloudflare:latest
    network_mode: host
    dns_servers: # This bit here needs to get added to the configuration so Caddy can reach the Cloudflare DNS servers
      - 1.1.1.1
      - 1.0.0.1
    ...
```

## Traefik (on VPS for Pangolin)
```yaml
# /etc/traefik/traefik_config.yaml

certificatesResolvers:
  letsencrypt:
    acme:
      dnsChallenge:
        provider: cloudflare
        resolvers: # Add the resolvers section so Traefik can reach the Cloudflare DNS servers
          - "1.1.1.1:53"
          - "1.0.0.1:53"
      email: ...
```