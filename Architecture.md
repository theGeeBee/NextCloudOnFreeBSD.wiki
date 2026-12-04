# Architecture

The default is **Nextcloud 35**.

Each instance has its own Nextcloud jail, application datasets and private network.
Office, Talk and AppAPI/HaRP services are added only when selected. The FreeBSD
host manages ZFS, routing, PF and startup; application services run in jails or VMs.

## What runs where

Using `cloud` as the example instance name:

| Component | Location | Services |
| --- | --- | --- |
| Nextcloud — always | `cloudnc` jail | Apache or Nginx, PHP-FPM, Nextcloud, MariaDB or PostgreSQL, Redis and Client Push |
| ONLYOFFICE — default office choice | `cloudoo` jail | Native Document Server and its nginx frontend |
| Euro-Office — alternative | `cloudoffice` VM | Alpine Linux with Euro-Office in Docker |
| Collabora CODE — alternative | `cloudoffice` VM | Alpine Linux with CODE in Docker |
| Talk — optional with any office choice | `cloudtk` jail | Signaling, NATS, Janus and coturn |
| AppAPI/HaRP — off by default | `cloudhp` VM | Alpine Linux with HaRP in Docker; AppAPI in the Nextcloud jail |

Apache and MariaDB are the defaults. The web server and database are independent
choices for fresh installs; installed stacks do not migrate. Choose **one office
backend or none**. With no office, no office jail, VM or datasets are created.
Talk and AppAPI/HaRP remain available independently.

Jails are **thick VNET jails** managed by Bastille: each has its own FreeBSD
userland and network stack, but shares the host kernel. When selected, the office
VM and HaRP VM are separate guests under **bhyve**, managed through vm-bhyve.
Docker runs inside the guests, not on the FreeBSD host.

## ZFS layout

The installer uses an **existing ZFS pool**. After plan approval, it creates
owned datasets for the selected services; it does not repartition your disks.

```text
POOL/cloud-installer/
├── bastille/                 Shared Bastille storage
│   ├── releases/             FreeBSD releases
│   └── jails/JAIL/root       Each jail's operating-system root
├── vm/                       Shared VM-manager storage, when needed
└── instances/NAME/           One instance's application datasets
```

The matching host paths start at **`/srv/cloud-installer`**. For example,
`POOL/cloud-installer/instances/cloud/nc-data` is mounted at
`/srv/cloud-installer/instances/cloud/nc-data`.

Under each `instances/NAME`:

| Dataset | Purpose | Created for |
| --- | --- | --- |
| `nc-app` | Nextcloud code, apps and configuration | Every instance |
| `nc-data` | Nextcloud user files | Every instance |
| `nc-database` | MariaDB or PostgreSQL database files | Every instance |
| `nc-logs`, `nc-db-logs` | Jail and database logs | Every instance |
| `nc-tmp` | Nextcloud temporary files | Every instance |
| `office-runtime`, `office-data`, `office-logs` | Document Server runtime data, working data and logs | Native ONLYOFFICE |
| `office-vm` | Office VM disk and configuration | Euro-Office or CODE |
| `talk-runtime`, `talk-logs` | Talk service state and logs | Selected Talk |
| `harp-vm` | HaRP VM disk and configuration | Selected AppAPI/HaRP |

These are separate sibling datasets, not directories inside the jail root.
For jails, Bastille mounts them read/write using **nullfs** before application
setup—for example, `nc-data` becomes `/var/nc-data` and `nc-database` becomes
`/var/db/mysql` for MariaDB or `/var/db/postgres/data` for PostgreSQL.

Datasets use LZ4 compression and disable access-time updates. The database dataset
uses a 16 KiB record size. **No installer quota is imposed by default**; optional
caps limit usage but do not reserve free space.

<a name="office-vm-storage"></a>

## VM storage

Each selected VM has its own guest disk:

```text
/srv/cloud-installer/instances/NAME/office-vm/NAMEoffice/disk0.img
/srv/cloud-installer/instances/NAME/harp-vm/NAMEhp/disk0.img
```

Each is a **raw disk file on ZFS**, not a zvol. The downloaded Alpine QCOW2 image
is converted into the running raw disk. The guest OS, Docker and persistent
workload storage live on that disk. Saved office documents remain in Nextcloud;
ExApp data in the HaRP VM stays on its disk.

## Networking

- Nextcloud and each selected office, Talk and HaRP runtime use separate private
  bridges and `/30` IPv4 segments. The physical uplink is **not** bridged in.
- The host routes and filters traffic through PF, allowing the required frontend,
  callback and outbound connections while isolating other instances.
- Web traffic reaches Apache or Nginx in the Nextcloud jail, which handles
  selected office, Talk and `/exapps/` proxy routes. Talk media/TURN uses its
  separately configured ports.
- HTTPS terminates in the Nextcloud jail or at your external reverse proxy.

Existing jails can coexist when the host meets the [host preparation requirements](Coexistence).

## State and removal

Keep the original installer for Resume, recovery and removal.

Normal removal deletes jail roots and withdraws VM registration and networking.
It **retains application datasets and their snapshots, including selected VM
disks**. Jail-root settings are separate, so retained data is not a complete
system backup or an automatic reinstallation. See [Uninstall](Uninstall) for
retention and explicit data purge.
