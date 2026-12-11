# cert-manager

*Remote server*

**Why I picked it.** Certificates that renew themselves. Anything that needs a person to log in every few months to renew it will eventually lapse, and certificate lifetimes keep getting shorter.

**What it is.** It asks Let's Encrypt for each school's HTTPS certificate, proves the address is mine, stores the certificate where Traefik uses it, and renews it well before it expires.

**How we use it.**

```
app domain:  cert-manager ──► temporary TXT record at Cloudflare ──► Let's Encrypt looks it up
             one wildcard certificate (*.<domain>) ──► Traefik serves HTTPS on 443 for every school
other names: cert-manager ──► Let's Encrypt asks for a file over port 80 (HTTP-01)
```

Two issuers: `letsencrypt-staging` for testing (not trusted by browsers, but no rate limits) and `letsencrypt-prod` for real schools. Each knows two ways to prove an address is mine, and picks by name:

- **The app domain and every name under it: DNS-01.** cert-manager adds a temporary record through Cloudflare's API. It's the only way Let's Encrypt issues a wildcard, so one certificate covers every school and a new school needs no certificate step.
- **Any other name** (a school given its own address): **HTTP-01**, a file fetched over port 80.

**Where it lives.** `k8s/cluster/cert-manager/` (pinned to v1.21.2, the version on the Dell) and `k8s/cluster/letsencrypt-issuers.yaml`. Applied by `eactl apply-cluster`. The Cloudflare key is a secret typed by hand on the server.

**Worth knowing.**

- ⚠️ **HTTP-01 doesn't work right now.** Since spec 15c (2026-12-11), port 80 only redirects to HTTPS, so Let's Encrypt's file request never gets an answer. No school has its own address today. Before one does, port 80 has to let `/.well-known/acme-challenge/` through, or those names move to DNS-01 too (a hosting row).
- **Port 80 is still forwarded**, but only so a typed `http://` lands on HTTPS. The wildcard certificate doesn't need it.
- ⚠️ **It needs the hairpin fix.** Before an HTTP-01 request, cert-manager checks the address itself, from inside the cluster. A request to my own public address goes out to the home router, which won't send it back in. `k8s/cluster/coredns-hairpin.yaml` makes the cluster answer my public names with Traefik, so the check never leaves the cluster.
- **Missing Cloudflare key, quiet failure.** The issuers still show Ready; only the DNS-01 order fails, with "secret not found."
- **Sensors trust Let's Encrypt's root, never the certificate itself**, or every sensor would go dark at the first renewal ({doc}`../core/remote/sensors`).

**More:** {doc}`../core/remote/hosting` · {doc}`traefik`
