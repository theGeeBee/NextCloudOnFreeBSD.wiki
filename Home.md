![NextcloudOnFreeBSD](images/logoheader.png)

# NextcloudOnFreeBSD

**An integrated Nextcloud installer for FreeBSD.**

NextcloudOnFreeBSD sets up **Nextcloud 35** by default and its supporting services
through one guided installer. Think of it as an AIO-style setup experience built
around FreeBSD: ZFS storage, isolated jails, HTTPS, and optional office and Talk services.

Nextcloud runs natively in a FreeBSD jail. Choose native ONLYOFFICE, or Euro-Office
or Collabora CODE in a dedicated Linux VM—or install Nextcloud without an office
server. The installer handles their configuration and connections.

This is an independent project—not official Nextcloud AIO or a FreeBSD port of it.
It focuses on installation and integration; ongoing updates and backups remain
under your control.

**Stable v1.0.1:** [release and downloads](https://github.com/theGeeBee/NextcloudOnFreeBSD/releases/tag/v1.0.1).

- [Installation guide](Installation-Guide) — follow the wizard from settings to your first login.
- [Host preparation](Coexistence) — prepare networking and PF before installing.
- [Architecture](Architecture) — understand the datasets, jails, office VMs and private networks.
- [Comparison with Nextcloud AIO](Nextcloud-AIO-comparison) — compare setup, architecture and ongoing management.
- [Port forwarding](Installation-Guide#port-forwarding) — prepare your router for HTTPS, Talk and optional administrator access.
- [Install with a JSON recipe](Unattended-CLI-install) — prepare your settings in a file before you start.
- [Software versions](Software-Versions) — choose Nextcloud, PHP and MariaDB versions.
- [External storage and firewall rules](External-Storage) — connect existing storage or allow additional outbound traffic.
- [Uninstall an instance](Uninstall) — remove the services while keeping your application data.
- [Repository](https://github.com/theGeeBee/NextcloudOnFreeBSD)

Requires FreeBSD 15 or later (amd64).
You also need ZFS and root access outside a jail.

*Tested on FreeBSD 15.1-RELEASE, 15.2-STABLE and 16-CURRENT.*

Client Push is included. Selecting Talk adds a dedicated HPB/TURN jail alongside
any office choice. You can install multiple instances on one managed host;
each has its own storage and private network. Switching office backends after
installation isn't supported yet.

A clean or dedicated FreeBSD host is not required. Existing jails can share the
host when networking, PF and resource-conflict requirements are met; see
[host preparation](Coexistence). The installer creates new deployments; it does
not adopt or upgrade existing Nextcloud installations.

Optional **External files** connects Nextcloud to existing SFTP or HTTP/HTTPS
storage, with any office or Talk choice. Set up connections in Nextcloud after
installation.

Use **Advanced software settings** to change the defaults: Nextcloud 35, PHP 8.5
and MariaDB 12.3. Untested choices produce a warning, not a block; the selected
software must still be available and able to run together.

## Ongoing administration

Keep your original installer for Resume, recovery and removal. Installation and
removal need your attendance and a fresh SSH connection to confirm network access.

The installer's backup/restore commands and upgrade assistant are unavailable for
new installations. Manage updates and maintain your own backups. Removal's
optional database/configuration capture is not a full backup; see [Uninstall](Uninstall).
