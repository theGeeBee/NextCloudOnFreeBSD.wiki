# Comparison with Nextcloud AIO

**Similar goal, different approach.** Both projects simplify setting up Nextcloud
and its supporting services. NextcloudOnFreeBSD builds around FreeBSD jails, ZFS
and PF; official Nextcloud AIO builds around Docker and includes ongoing update
and backup management.

NextcloudOnFreeBSD is an independent project—not official Nextcloud AIO or a
FreeBSD port of it. Its default is **Nextcloud 35**.

| Area | NextcloudOnFreeBSD v1.1.0 | Official Nextcloud AIO |
| --- | --- | --- |
| **Platform** | FreeBSD 15+ (amd64), using an existing ZFS pool | Linux containers through Docker; also documented on Windows and macOS |
| **Setup interface** | Terminal wizard or JSON recipe | Start the mastercontainer, then use its web interface |
| **Nextcloud runtime** | Native FreeBSD jail with Apache, PHP-FPM, MariaDB and Redis | Coordinated Docker containers, including PostgreSQL and Redis |
| **Storage** | Creates per-instance ZFS datasets; mounts application data separately from jail roots | Docker volumes and configurable data-directory location |
| **Office integration** | Native ONLYOFFICE by default; optional Euro-Office or Collabora CODE in a dedicated Linux VM | Optional Nextcloud Office/Collabora or EuroOffice containers |
| **Push and Talk** | Client Push included; optional dedicated Talk HPB/TURN jail | Client Push included; optional Talk HPB/TURN and recording containers |
| **HTTPS** | Let’s Encrypt, supplied certificates or an external HTTPS proxy | Built-in automatic HTTPS or an external reverse proxy |
| **Networking** | Creates private bridges and manages its PF anchor; checks coexistence requirements | Creates a Docker network and publishes required ports |
| **Multiple instances** | Built into the installer, with separate storage and private networks | Documented using separate VMs or separate rootless Docker users, with distinct ports |
| **Updates** | Installer self-update and attended jail/VM package updates; administrator-managed Nextcloud core, host OS and Docker images | Integrated updates, with optional automation |
| **Backup and restore** | Operator-managed; no integrated backup/restore for new deployments. Retained datasets are not backups | Integrated BorgBackup, scheduling and restoration through the AIO interface |
| **Existing installations** | Creates new deployments; does not adopt or migrate existing installations | Provides documented migration procedures, including manual steps |

This comparison covers new deployments with **NextcloudOnFreeBSD v1.1.0**. It
is based on documentation reviewed on November 18, 2026—not a hands-on AIO
test, an exhaustive feature list or a claim of feature parity. AIO features
can change; consult its current documentation.

The passive dashboard shows recorded state. See
[current maintenance actions](Software-Versions#maintain-a-completed-installation)
for supported update, rollback and package commands.

## Official AIO sources

- [Overview, included services, updates and backups](https://github.com/nextcloud/all-in-one#readme)
- [HTTPS and reverse-proxy options](https://github.com/nextcloud/all-in-one/blob/main/reverse-proxy.md)
- [Multiple instances](https://github.com/nextcloud/all-in-one/blob/main/multiple-instances.md)
- [Migration procedures](https://github.com/nextcloud/all-in-one/blob/main/migration.md)

For this project's implementation, see [Architecture](Architecture). To get
started, see the [Installation guide](Installation-Guide).
