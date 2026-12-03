# Ark Cloud OS (`ark-cloud-repo`)

Next-generation multi-tenant private cloud OS combining OpenStack-grade enterprise networking (Kube-OVN VPC/Subnet/Floating IP) with Proxmox simplicity — running on **Talos Linux**, **Zero-DB Invisible Bare GitOps (`state.git`)**, **KubeVirt**, **Go Control Plane**, and **Rust Warm Migrator**.

## v0.1.0 Releases & Downloads

- **Bootable Talos OS ISO / Bare-Metal RAW / Proxmox QCOW2:** [ark-os-image Releases (`v0.1.0`)](https://github.com/ark-cloud-repo/ark-os-image/releases/tag/v0.1.0)
- **Container Registry (GHCR):** `ghcr.io/ark-cloud-repo/*`

## Multi-Repository Architecture

| Repository | Description | Primary Stack |
| :--- | :--- | :--- |
| [`ark-planning`](https://github.com/ark-cloud-repo/ark-planning) | Master Blueprint v2, Zero-Green Electric Violet `DESIGN.md`, PRD, TLA+ formal specs (`everystate`) | Markdown, TLA+ |
| [`ark-proto`](https://github.com/ark-cloud-repo/ark-proto) | Central Buf/Protobuf & ConnectRPC contracts + `plugin-manifest.schema.json` | Protobuf, Buf, TS/Go |
| [`ark-control-plane`](https://github.com/ark-cloud-repo/ark-control-plane) | Go Kubernetes Control Plane, bare `state.git` Smart HTTP server, 3-stage validator, watchdog & console proxy | Go 1.26, `client-go`, `go-git` |
| [`ark-web-console`](https://github.com/ark-cloud-repo/ark-web-console) | Oxide/Linear Zero-Green high-density console UI, ConnectRPC streaming, On-Demand Console | React 19, TypeScript, Tailwind |
| [`ark-os-image`](https://github.com/ark-cloud-repo/ark-os-image) | Custom Talos Linux v1.9.5 schematic, Sylva strict bootstrap DAG (`Stage 0-3`), initial `state-template` | Talos, FluxCD, Kustomize |
| [`ark-migrator`](https://github.com/ark-cloud-repo/ark-migrator) | High-throughput warm migration engine for VMware VDDK/CBT, OpenStack, and Proxmox NBD | Rust, Tokio, `virt-v2v` |
| [`ark-plugins`](https://github.com/ark-cloud-repo/ark-plugins) | Official plugins (`ext-dns-dhcp`, `faas-kata`, `ai-jev-mcp`), Helm charts, JSON Schema validator | Helm, Go, Kata MicroVM |