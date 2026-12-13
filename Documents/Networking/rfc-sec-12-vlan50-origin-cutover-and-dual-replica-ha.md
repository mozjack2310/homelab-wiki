---
id: RFC-SEC-12
title: VLAN 50 Production Origin Cutover, Scoped Tunnel Egress & Dual-Replica Cloudflare HA
status: Accepted & Verified
date: 2026-12-13
time_cst: "00:48"
category: Networking / Zero-Trust Ingress & Compute
related:
  - Documents/Networking/rfc-sec-11-cloudflared-loopback-hardening-and-replica-audit.md
standards:
  - NIST SP 800-207 (Zero Trust Architecture)
  - NSA Network Infrastructure Security Guide
  - IETF RFC 5737 (Documentation Address Blocks)
---

# RFC-SEC-12: VLAN 50 Production Origin Cutover, Scoped Tunnel Egress & Dual-Replica Cloudflare HA

## 1. Executive Summary
Following `RFC-SEC-11`, the stateful telemetry origin (`edge-redis` + `edge-broker`) was migrated off the administrative workstation (`workstation-wsl2`) onto the isolated always-on **RHEL 10** application VM (`prod-app-vm`, `198.51.100.101/24` on **VLAN 50**), eliminating workstation-sleep outages while preserving single-writer data integrity.

To establish zero-downtime tunnel resilience without exposing **TCP 8000** off loopback or triggering cloud write split-brain, **2** rootless `cloudflared` HA replicas (`127.0.0.1:20241` and `127.0.0.1:20242`) were deployed alongside the origin—establishing **8** concurrent outbound **QUIC** streams (**UDP 7844**) through a tightly scoped **VLAN 50** firewall egress pinhole with **0** open inbound WAN ports and **0** SELinux AVC denials under `SELinux=Enforcing`.

---

## 2. Sanitized Architecture & Packet Flow (RFC 5737)

```mermaid
flowchart LR
    subgraph MGMT["Management VLAN 10/55 (192.0.2.0/24)"]
        WS["workstation-wsl2<br/>192.0.2.100/24<br/>Origin Decommissioned<br/>Units Parked (systemd-disabled/)"]
        PVE["pve-node01<br/>192.0.2.4/24<br/>Thin Pool: 64.03% Data"]
        FW["fw-edge01 (pfSense)<br/>192.0.2.1 / 198.51.100.1<br/>0 Inbound WAN Ports"]
    end

    subgraph APP["Isolated Production VLAN 50 (198.51.100.0/24)"]
        subgraph VM["prod-app-vm (198.51.100.101/24 | RHEL 10 | SELinux=Enforcing)"]
            RED["edge-redis<br/>127.0.0.1:6379 (AOF + ACL)"]
            APPB["edge-broker<br/>127.0.0.1:8000 | UDP 20777<br/>:ro,Z Isolated Runtime"]
            CF1["edge-cloudflared (Replica 1)<br/>Metrics: 127.0.0.1:20241"]
            CF2["edge-cloudflared-ha (Replica 2)<br/>Metrics: 127.0.0.1:20242"]
            CF1 --> APPB
            CF2 --> APPB
            APPB --> RED
        end
    end

    subgraph EXT["Cloudflare Anycast Edge (203.0.113.0/24)"]
        EDGE["Active Replicas: 2 (Healthy)<br/>8x Outbound UDP 7844 (QUIC)<br/>HTTPS TLS 1.3 / HSTS Preload"]
    end

    CF1 -- "4x Outbound UDP 7844 (QUIC)" --> FW
    CF2 -- "4x Outbound UDP 7844 (QUIC)" --> FW
    APPB -. "Outbound TCP 443 (mTLS Cloud Sync)" .-> FW
    FW -- "Scoped VLAN 50 Egress Alias" --> EDGE
    WS -. "SSH Audit (TCP 22 / Ed25519)" .-> FW
    FW -. "Permit MGMT -> VLAN 50" .-> VM
```

---

## 3. Architectural Decision: Why Single Origin + Dual Local Replicas

| Candidate Pattern | Origin Bind (**TCP 8000**) | Cloud Write Split-Brain Risk | Loopback Isolation | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Dual Active Origins** (`workstation-wsl2` + `prod-app-vm`) | `127.0.0.1:8000` (both) | **High** — duplicate upstream polls, NoSQL writes, and object-storage Parquet PUTs | Pass | **Rejected** |
| **Single Origin + Cross-VLAN Connector** (`prod-app-vm` + `workstation-wsl2`) | `198.51.100.101:8000` (LAN-exposed) | **Zero** | **Weakened** — exposes app port off loopback | **Rejected** |
| **Single Origin on VLAN 50 + Dual Local Replicas** *(Implemented)* | `127.0.0.1:8000` (strict loopback) | **Zero** — single authoritative writer | **Full** (`127.0.0.1` + `SELinux=Enforcing :ro,Z`) | **Accepted** |

---

## 4. Security & Infrastructure Changes Applied

### 4.1 Perimeter & Host Firewall Hardening
* **pfSense (`SERVER_VLAN50`):** Created IP alias `Cloudflare_Tunnel_Edges` (`203.0.113.0/24` representing Cloudflare's dedicated tunnel edge ranges) and added a scoped pass rule above the **VLAN 50** egress deny rule:
  * **Source:** `198.51.100.101/32` | **Destination:** `Cloudflare_Tunnel_Edges` | **Proto/Port:** **TCP/UDP 7844**.
* **RHEL 10 Host `firewalld` (`ens18`):** Backed up `/etc/firewalld/zones` and removed legacy services (`http`, `https`, `ipp`, `mdns`), legacy ports (**TCP 631**, **3000**, **5000**, **8000**, **8080**), `public` masquerade, and obsolete `172.17.0.0/16` & `172.18.0.0/16` bridge rules. Active `public` zone reduced strictly to `ssh` (**TCP 22**), `cockpit` (**TCP 9090**), and `dhcpv6-client`.

### 4.2 SELinux (`Enforcing`) & Rootless Quadlet Isolation
* **Stale Context Remediation:** Reset leftover shared `container_file_t:s0` labels on unused host directories using `restorecon -RFv` (passing `-F` to override RHEL 10's `customizable_types` skip behavior).
* **Isolated Runtime Tree (`0700`):** Staged read-only X.509 mTLS certificates (`0400`/`0444`), cloud profile config (`0600`), and the signing helper binary (`0755`) under `~/edge-runtime/{certs,aws,bin}` so Podman mounts them with private MCS isolation (**`:ro,Z`**) without relabeling host `~/.aws` or `/usr/local/bin/`.
* **Dual HA Quadlet Configuration (`Linger=yes`):** Deployed **4** rootless Quadlets (`Network=host`, `DropCapability=ALL`, `NoNewPrivileges=true`, `ReadOnly=true`, `noexec,nosuid,nodev` tmpfs):
  * `edge-redis.container` (`127.0.0.1:6379`, Redis 7 AOF + ACL)
  * `edge-broker.container` (`127.0.0.1:8000`, **UDP 20777**, `:ro,Z` isolated mounts)
  * `edge-cloudflared.container` (`Exec=tunnel --metrics 127.0.0.1:20241 run`)
  * `edge-cloudflared-ha.container` (`Exec=tunnel --metrics 127.0.0.1:20242 run`)

### 4.3 Workstation Decommissioning (Zero Split-Brain Guard)
* Stopped all workstation containers prior to booting `prod-app-vm` to guarantee single-writer handoff.
* Moved retired workstation `.container` units into a **sibling** directory (`~/.config/containers/systemd-disabled/`) rather than a subdirectory of `~/.config/containers/systemd/` to prevent Podman Quadlet's recursive directory generator from reactivating them on reboot.
* Disabled and stopped the workstation drift-audit timer (`0` active timers; `0` running edge containers on `workstation-wsl2`).

---

## 5. Verification Log (`2026-12-13 00:00–00:48 CST`)

| Verification Gate | Command / Probe | Verified Result | Status |
| :--- | :--- | :--- | :--- |
| **VLAN 50 Egress** | `exec 3<>/dev/tcp/<tunnel-edge>/7844` | `[OK] VLAN 50 TCP 7844 egress open` | **PASS** |
| **Host Firewall (`ens18`)** | `firewall-cmd --zone=public --list-all` | `services: cockpit dhcpv6-client ssh`; `ports:` empty; `masquerade: no` | **PASS** |
| **Quadlet Supervision** | `systemctl --user is-active edge-*` | **4/4** units `active` (`Linger=yes`) | **PASS** |
| **Loopback Isolation** | `ss -tulnp \| grep -E ':(6379\|8000\|20241\|20242)'` | Strictly bound to `127.0.0.1` (**0** wildcard binds) | **PASS** |
| **Dual HA Replicas** | `curl -s http://127.0.0.1:2024{1,2}/metrics` | `ha_connections: 4` + `4` (**8** **UDP 7844** **QUIC** streams); `request_errors: 0` | **PASS** |
| **SELinux & Cloud Sync** | `ausearch -m avc -ts recent` + `podman logs edge-broker` | **0** AVC denials; Parquet compaction completed in **1297.0 ms** (`status=HEALTHY`) | **PASS** |
| **External Ingress** | `curl -sSI https://app.example.net` | `HTTP/2 200` (Cloudflare edge + HSTS preload) | **PASS** |
| **Storage & Snapshots** | `df -h /` + `lvs pve/data` | Cutover snapshot pruned; guest `/` at **66%** (**17 GB** free); thin pool at **64.03%** Data / **3.98%** Meta | **PASS** |

---

## 6. Operational Backlog (Next Daytime Maintenance Window)
1. **Cold Archive & Thin-Pool Hygiene:** Take a fresh offline `vzdump` of `prod-app-vm` to external cold media, then prune the **2** aging multi-week hypervisor snapshots (`pre-edge-traction-tune` and `pre-phase4-baseline`) to stabilize `pve/data` below **60%**.
2. **Legacy Container Reclamation:** Audit and prune the **6** exited legacy Compose containers (`podman ps -a --size --filter status=exited`) to reclaim overlay storage on `/`.
3. **Drift Monitoring Migration:** Port the retired workstation drift-audit systemd timer onto `prod-app-vm` (**VLAN 50**).

---

## 7. Rollback Plan
```bash
# 1. Stop production stack on prod-app-vm (VLAN 50)
ssh <ops-user>@198.51.100.101 \
  "systemctl --user stop edge-cloudflared-ha edge-cloudflared edge-broker edge-redis"

# 2. Restore parked workstation Quadlets from sibling directory and start fallback stack
mv ~/.config/containers/systemd-disabled/edge-*.container ~/.config/containers/systemd/
systemctl --user daemon-reload
systemctl --user start edge-redis edge-broker edge-cloudflared

# 3. Revert prod-app-vm firewalld zones if required
ssh -t <ops-user>@198.51.100.101 \
  "sudo cp -a /tmp/firewalld-zones.bak/* /etc/firewalld/zones/ && sudo firewall-cmd --reload"
```
