---
id: RFC-SEC-11
title: Cloudflare Tunnel Loopback Metrics Hardening & Replica Ownership Audit
status: Accepted
date: 2026-12-12
time_cst: "21:48"
category: Networking / Zero-Trust Ingress
standards:
  - NIST SP 800-207 (Zero Trust Architecture)
  - RFC 5737 (Documentation Address Blocks)
---

# RFC-SEC-11: Cloudflare Tunnel Loopback Metrics Hardening & Replica Ownership Audit

## 1. Executive Summary
An ingress health audit confirmed **1** active `cloudflared` replica maintaining **4** concurrent outbound **QUIC** streams (**UDP 7844**) with **0** inbound WAN ports exposed. Socket inspection of the rootless Podman Quadlet (`Network=host`) revealed that containerized `cloudflared` auto-bound its unauthenticated metrics and diagnostics HTTP listener (**TCP 20241**) to all interfaces (`*:20241`), exposing `/metrics`, `/ready`, and `/diag/tunnel` to the local subnet.

We remediated the exposure by explicitly pinning `--metrics 127.0.0.1:20241`, enrolled Ed25519 SSH key authentication onto the isolated **VLAN 50** application VM (`198.51.100.101/24`), and verified connector ownership across both hosts.

---

## 2. Sanitized Topology & Tunnel Flow (RFC 5737)

```mermaid
flowchart LR
    subgraph MGMT["Management Subnet (192.0.2.0/24)"]
        WS["workstation-wsl2<br/>192.0.2.100/24<br/>Active Replica (1)<br/>Metrics: 127.0.0.1:20241"]
        FW["edge-fw (pfSense)<br/>192.0.2.1/24<br/>0 Inbound WAN Ports"]
    end

    subgraph APP["Isolated App VLAN 50 (198.51.100.0/24)"]
        VM["prod-app-vm (RHEL 10)<br/>198.51.100.101/24<br/>cloudflared: inactive<br/>SSH: TCP 22 (Ed25519)"]
    end

    subgraph EDGE["Cloudflare Anycast Edge (203.0.113.0/24)"]
        CF["4x Outbound QUIC Flows<br/>UDP 7844 (2+ PoPs)"]
    end

    WS -- "4x Outbound UDP 7844 (QUIC)" --> FW
    FW -- "Stateful NAT Egress" --> CF
    WS -. "SSH Audit (TCP 22 / Ed25519)" .-> FW
    FW -. "Inter-VLAN Permit" .-> VM
```

---

## 3. Audit Findings & Remediation Matrix

| Finding | Pre-Change State | Risk / Root Cause | Remediation / Outcome |
| :--- | :--- | :--- | :--- |
| **Wildcard Metrics Exposure** | `tcp LISTEN *:20241` (`cloudflared`) | Containerized `cloudflared` defaults `--metrics` to `0.0.0.0:20241`; combined with `Network=host`, the endpoint leaks onto the host NIC (`192.0.2.100/24`). | Added `Exec=tunnel --metrics 127.0.0.1:20241 run` to the Quadlet unit and reloaded systemd. Verified `127.0.0.1:20241` bind only. |
| **Replica Ownership & SPOF** | **1** active replica (`<CONNECTOR_UUID>`) | `workstation-wsl2` owns the sole active replica (**4** QUIC connections); `prod-app-vm` (`198.51.100.101/24`) reports `inactive`. | Documented single-host SPOF risk (workstation sleep drops dynamic tunnel ingress). Follow-up: deploy HA replica or migrate primary connector to `prod-app-vm` (**VLAN 50**). |
| **SSH Timeout & Key Enrollment** | `Connection closed by 198.51.100.101 port 22` | Session exceeded `sshd` `LoginGraceTime` (**120s**) at password prompt because the workstation Ed25519 pubkey was missing from `authorized_keys`. | Installed Ed25519 key via `ssh-copy-id` (preserving RHEL 10 SELinux `ssh_home_t` context) and verified non-interactive `BatchMode=yes` auth. |
| **Volatile WSL2 `journald`** | `journalctl --user` returned empty | Without persistent `/var/log/journal`, `systemd-journald` does not create split per-UID user journals. | Standardized rootless Quadlet log triage on `podman logs --tail 50 <container>`. |

---

## 4. Hardened Quadlet Reference (`~/.config/containers/systemd/edge-cloudflared.container`)

```ini
[Unit]
Description=Cloudflare Zero-Trust Tunnel Ingress (app.example.net)
After=edge-app.service
Requires=edge-app.service

[Container]
ContainerName=edge-cloudflared
Image=docker.io/cloudflare/cloudflared:latest
Network=host
DropCapability=ALL
NoNewPrivileges=true
ReadOnly=true

# Ephemeral scratch space for connector metrics and socket locks
Tmpfs=/tmp:rw,noexec,nosuid,nodev,size=16m

EnvironmentFile=%h/.config/containers/systemd/edge-cloudflared.env
Exec=tunnel --metrics 127.0.0.1:20241 run

[Service]
Restart=always
TimeoutStartSec=60

[Install]
WantedBy=default.target
```

---

## 5. Verification Log (`2026-12-12 21:48 CST`)

1. **Loopback Socket Isolation:**
   * Command: `ss -tulnp | grep -E '20241|cloudflared'`
   * Result: `tcp LISTEN 0 4096 127.0.0.1:20241 0.0.0.0:*` (wildcard `*:20241` eliminated).
2. **Tunnel Readiness & HA Stream Count:**
   * Command: `curl -s http://127.0.0.1:20241/metrics | grep '^cloudflared_tunnel_ha_connections'`
   * Result: `cloudflared_tunnel_ha_connections 4` (`readyConnections: 4`, `request_errors: 0`, primary protocol `quic` on **UDP 7844**).
3. **Production VM Replica & Key Auth Audit:**
   * Command: `ssh -o BatchMode=yes -o ConnectTimeout=5 <ops-user>@198.51.100.101 "systemctl --user is-active edge-cloudflared.service || echo inactive"`
   * Result: Authenticated without password prompt; returned `inactive` (confirming **0** duplicate connectors on **VLAN 50**).

---

## 6. Operational Lessons Learned
1. **Container Auto-Bind vs. `Network=host`:** Always pass `--metrics 127.0.0.1:20241` explicitly when running containerized `cloudflared` in host network mode to prevent LAN exposure of diagnostic endpoints.
2. **Unconnected `quic-go` UDP Sockets:** `cloudflared` uses unconnected UDP sockets (`*:ephemeral -> *:*`) for **QUIC** (**UDP 7844**), so `ss -tunap | grep :7844` returns empty; inspect `/metrics` on loopback or firewall state tables (`pfctl -ss | grep 7844`) instead.
3. **SSH `pgrep -f` Self-Match:** Over `ssh host "pgrep -af cloudflared"`, the remote `bash -c` wrapper string contains `cloudflared` and matches itself; use bracket regex (`pgrep -af '[c]loudflared'`) to eliminate false positives.

---

## 7. Rollback Plan
```bash
# Restore pre-hardening Quadlet unit on workstation-wsl2
mv ~/.config/containers/systemd/edge-cloudflared.container.bak \
   ~/.config/containers/systemd/edge-cloudflared.container
systemctl --user daemon-reload
systemctl --user restart edge-cloudflared.service

# Revert SSH key enrollment on prod-app-vm (if required)
ssh <ops-user>@198.51.100.101 "mv ~/.ssh/authorized_keys.bak ~/.ssh/authorized_keys"
```
