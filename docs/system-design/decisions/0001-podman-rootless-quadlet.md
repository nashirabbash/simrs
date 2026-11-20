# ADR-0001 — Rootless Podman and systemd/Quadlet

Status: accepted by the project author, 18 November 2026; institutional acceptance and deployment evidence remain pending.

The available physical host runs Fedora Server and already has Podman. Use rootless Podman with systemd/Quadlet for three application containers: TanStack Start, Elysia and PostgreSQL. This supersedes the earlier Docker constraint. The reverse proxy, malware scanner and backup scheduler are host services, not additional application containers.

Installing Docker Compose would preserve the earlier runtime baseline but add a runtime not needed on the available host. Quadlet integrates container lifecycle with host service management.[^1]

## Consequences

- Verify startup after reboot without an interactive operator login, readiness/dependencies, persistent volumes, UID/GID mapping, SELinux and private DB networking on the actual host.
- Quadlet configuration defines deployment. OCI image compatibility does not make Docker Compose configuration automatically applicable without testing.
- A single host remains one failure domain. Runtime selection does not establish capacity, availability or successful backup/restore.
- Baseline Fedora/Podman/systemd versions, CPU/RAM, certificates, backup target and resource budgets before demonstration acceptance.

When changing runtime or topology, revalidate the [deployment and acceptance gates](../architecture.md#7-deployment-view). Preserve one HTTPS origin and Elysia as the sole backend.

[^1]: Podman. “podman-systemd.unit — systemd units using Podman Quadlet.” https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html
