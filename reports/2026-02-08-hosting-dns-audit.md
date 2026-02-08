# Hosting & DNS Deep Audit (2026-02-08)

## Scope & Safety
- Goal: verify hosting architecture and DNS after moving `abrak.org` off Cloudflare, ensuring `pc.haida.co` and `crm.haida.co` stay online.
- No changes were made during this audit. Only read‑only checks.
- Secrets were not collected. Any sensitive values are intentionally omitted.

## Host Overview
- OS: Ubuntu 24.04.1 LTS
- Host role: reverse proxy + DNS authoritative + virtualization (KVM/libvirt) + Docker

## Critical Paths Verified
- Traefik config: ` /opt/infra/services/traefik/traefik.yml`
- Traefik routes: ` /opt/infra/services/traefik/dynamic.yml`
- CoreDNS public: ` /opt/infra/services/coredns-public/Corefile`
- DNS zones (authoritative):
  - ` /opt/infra/dns/zones/db.external.abrak.org`
  - ` /opt/infra/dns/zones/db.external.haida.co`
- Libvirt images: ` /var/lib/libvirt/images`

## DNS Architecture
### Authoritative DNS (this server)
- CoreDNS public is bound to `213.176.31.122:53` (UDP/TCP).
- Zones served locally:
  - `abrak.org` from `db.external.abrak.org`
  - `haida.co` from `db.external.haida.co`

### abrak.org zone (authoritative)
- NS: `ns1..ns4.abrak.org`
- A records (public):
  - `abrak.org` → `213.176.31.122`
  - `hub.abrak.org` → `213.176.31.122`
  - `n8n.abrak.org` → `213.176.31.122`
  - `is.abrak.org` → `213.176.31.122`
- Glue for `ns1..ns4.abrak.org` points to `213.176.31.122`.

### haida.co zone (authoritative)
- NS: `ns1..ns4.abrak.org`
- A records (public):
  - `pc.haida.co` → `213.176.31.122`
  - `crm.haida.co` → `213.176.31.122`
  - `chat.haida.co` → `213.176.31.122`
  - `cdn-pc.haida.co` → `213.176.31.122`

### DNSSEC
- `haida.co`: no DS (DNSSEC disabled) ✅
- `abrak.org`: DS removal propagation still inconsistent across resolvers at time of audit.

## Public DNS Propagation Status (2026‑02‑08T08:20:33Z)
- `1.1.1.1`: NS correct, DS empty, A records OK.
- `8.8.8.8`: A records OK, DS empty; `is.abrak.org` lagging.
- `9.9.9.9`: NS correct but DS **still present** (old Cloudflare DS).

**Impact:** until all resolvers drop the DS record, some clients may fail DNS validation for `abrak.org` subdomains. This does **not** affect `pc.haida.co` and `crm.haida.co` (they are in `haida.co`).

## Reverse Proxy & Routing (Traefik)
Source: ` /opt/infra/services/traefik/dynamic.yml`

- `pc.haida.co` → `http://10.10.0.31:8080` (VM: `vm-tankhah`)
- `crm.haida.co` → `http://127.0.0.1:8070` (Docker) + websocket `8072`
- `chat.haida.co` → `http://10.10.0.35:3000`
- `hub.abrak.org` → `http://10.10.0.32:8080`
- `abrak.org` → `http://10.10.0.37:8081`

### TLS
- File‑based certs present for:
  - `pc.haida.co` (expires 2026‑04‑30)
  - `crm.haida.co` (expires 2026‑05‑03)
  - `chat.haida.co` (expires 2026‑05‑08)
- `hub.abrak.org` and `abrak.org` use Traefik `certResolver: cf` (Cloudflare DNS challenge).
  - **Risk:** if Cloudflare is fully removed, automatic renewal may fail unless cert strategy is updated.

## VM Inventory (libvirt)
- `vm-reggit`
- `vm-core`
- `vm-db`
- `vm-tankhah`
- `vm-filament`
- `vm-odoo`
- `vm-n8n`
- `vm-chat`
- `vm-web`
- `vm-pbx`

VM images: ` /var/lib/libvirt/images/vm-*.qcow2`

## Containers (Docker)
- `verify-crm-odoo-1` (ports `8070`, `8072`)
- `verify-crm-db-1` (Postgres on `127.0.0.1:5432`)
- `jolly_pike` (exited)

## Services & Ports (selected)
- `80/443`: Traefik
- `53`: CoreDNS public
- `8070/8072`: CRM Odoo
- `8085`: ACME http helper
- `5000`: Docker Registry
- `3000`: Gitea
- `9000`: step‑ca
- `9090`: Prometheus
- `9100`: node_exporter

## HTTP Reachability (local test)
- `pc.haida.co` → 302 (redirect to `/admin`)
- `crm.haida.co` → 200
- `chat.haida.co` → 200
- `hub.abrak.org` → 308 (redirect to `/admin`)
- `abrak.org` / `n8n.abrak.org` / `is.abrak.org` depend on DNS propagation (see above).

## Risks / Observations
1. **DNS propagation is not fully converged** for `abrak.org` (DS record still visible in some resolvers).
2. **Single‑IP DNS**: all NS and authoritative DNS are on one IP (no redundancy). If this server is unreachable, DNS fails.
3. **Cloudflare‑based cert renewal** for `abrak.org`/`hub.abrak.org` may stop after full de‑Cloudflare.

## Next Safe Checks (no changes)
- Re‑check:
  - `dig +short DS abrak.org @9.9.9.9`
  - `dig +short NS abrak.org @8.8.8.8`
- Confirm `is.abrak.org` resolves everywhere.
- If Cloudflare is fully removed, update Traefik TLS strategy (HTTP‑01 or manual certs).
