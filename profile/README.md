# Ark Cloud OS (`ark-cloud-repo`)

Next-generation multi-tenant private cloud OS combining OpenStack-grade enterprise networking (Kube-OVN VPC/Subnet/Floating IP) with Proxmox simplicity — running on **Talos Linux**, **Zero-DB Invisible Bare GitOps (`state.git`)**, **KubeVirt**, **Go Control Plane**, and **Rust Warm Migrator**.

## Releases & Live Installer ISO (`v0.2.0`)

- **Proxmox-Style Live TUI Installer ISO:** [ark-os-image Releases (`v0.2.0`)](https://github.com/ark-cloud-repo/ark-os-image/releases/tag/v0.2.0) (`ark-v0.2.0-installer-amd64.iso`, ~182 MiB)
- **Public Container & Helm Registry (GHCR):** `ghcr.io/ark-cloud-repo/*`

## Zero-`talosctl` Quickstart (Production TLS + Blank Cluster)

1. **Boot `ark-v0.2.0-installer-amd64.iso`** on bare-metal or KVM/Proxmox VMs.
2. **Complete the Live TUI Wizard** directly on console: choose `create` (`all-in-one` or `master-only`), storage profile (`lite` `local-path` CSI or `ha` Longhorn), network (`dhcp` or `static`), target disk (`>= 20GB`), and Admin Password.
3. **Open the HTTPS Web Console** at **`https://<NODE_IP>:30443`** and log in with your Admin Password. Clusters start completely blank (`--seed-demo=false`) with ECDSA P-256 TLS, HS256 JWT auth, and PBKDF2-SHA256 credentials.
4. **Scale 1-by-1:** Click **`[+ Add Node]`** in Web Console (`Worker Only`, `Master Only`, or `All-in-One`) and boot additional servers with **`join`** + the SHA-256 CA-pinned join token.

## Multi-Repository Architecture

| Repository | Description | Primary Stack |
| :--- | :--- | :--- |
| [`ark-planning`](https://github.com/ark-cloud-repo/ark-planning) | Master Blueprint v2, Zero-Green Electric Violet `DESIGN.md`, PRD, TLA+ formal specs (`everystate`) | Markdown, TLA+ |
| [`ark-proto`](https://github.com/ark-cloud-repo/ark-proto) | Central Buf/Protobuf & ConnectRPC contracts incl. `NodeJoinRole` & `CreateJoinToken` | Protobuf, Buf, TS/Go |
| [`ark-control-plane`](https://github.com/ark-cloud-repo/ark-control-plane) | Go Control Plane (`GOMEMLIMIT=48MiB`), TLS/JWT/PBKDF2, TLS-pinned node join, bare `state.git` Smart HTTP server, watchdog & console proxy | Go 1.26, `client-go`, `go-git` |
| [`ark-web-console`](https://github.com/ark-cloud-repo/ark-web-console) | Oxide/Linear Zero-Green Web UI, HTTPS Nginx TLS (`:8443` / `NodePort 30443`), Login Modal, `[+ Add Node]` wizard, On-Demand Console | React 19, TypeScript, Tailwind |
| [`ark-os-image`](https://github.com/ark-cloud-repo/ark-os-image) | Proxmox-style Live TUI Installer ISO, hardware-agnostic MachineConfigs, Sylva DAG (`Stage 0-3`), ultra-lite `local-path` default | Talos, FluxCD, Kustomize, Go |
| [`ark-migrator`](https://github.com/ark-cloud-repo/ark-migrator) | High-throughput warm migration engine for VMware VDDK/CBT, OpenStack, and Proxmox NBD | Rust, Tokio, `virt-v2v` |
| [`ark-plugins`](https://github.com/ark-cloud-repo/ark-plugins) | Official plugins (`ext-dns-dhcp`, `faas-kata`, `ai-jev-mcp`), Helm charts, JSON Schema validator | Helm, Go, Kata MicroVM |