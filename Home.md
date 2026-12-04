![NextcloudOnFreeBSD](images/logoheader.png)

# NextcloudOnFreeBSD

**An integrated Nextcloud installer for FreeBSD.**

NextcloudOnFreeBSD sets up **Nextcloud 35** by default and its supporting services
through one guided installer. Think of it as an AIO-style setup experience built
around FreeBSD: ZFS storage, isolated jails, HTTPS, and optional office and Talk services.

This is an independent project—not official Nextcloud AIO or a FreeBSD port of it.
It focuses on installation and integration; ongoing updates and backups remain
under your control.

Coming from Linux or already running Nextcloud? Start with
[Why FreeBSD?](https://thegeebee.github.io/NextcloudOnFreeBSD/why-freebsd.html?utm_source=github-wiki&utm_campaign=freebsd-intro)
for a short introduction, then read the [installation guide](Installation-Guide).
The installer sets up Nextcloud on a prepared FreeBSD host; it does not install
FreeBSD itself.

**Stable v1.2.0:** [release and downloads](https://github.com/theGeeBee/NextcloudOnFreeBSD/releases/tag/v1.2.0).
[v1.1.1](https://github.com/theGeeBee/NextcloudOnFreeBSD/releases/tag/v1.1.1)
fixed office VM setup on Alpine 3.25.

## Explore the features

| Capability | What the installer sets up | Where to look |
| --- | --- | --- |
| Guided or recipe-based setup | A terminal wizard or JSON settings file, with review before installation. Both are attended. | [Installation guide](Installation-Guide) · [JSON recipes](Unattended-CLI-install) |
| Isolated FreeBSD services | Nextcloud in a native jail, with separate ZFS datasets and private networking per instance. | [Architecture](Architecture) · [Host preparation](Coexistence) |
| Four office choices | Native ONLYOFFICE in a separate jail (default), Euro-Office or Collabora CODE in a dedicated Alpine VM, or Nextcloud only. You cannot switch an installed backend. | [Applications](Installation-Guide#1-applications) |
| Apps and external storage | Client Push is included. Optional Talk adds a dedicated HPB/TURN jail; select other apps or connect existing SFTP or HTTP/HTTPS storage. | [Talk and HTTPS ports](Installation-Guide#port-forwarding) · [External storage](External-Storage) |
| Web server, database and versions | Apache and MariaDB remain the defaults. On a fresh install, choose Nginx or PostgreSQL independently and select Nextcloud, PHP and database versions. | [Software versions](Software-Versions) |
| AppAPI/HaRP | Off by default. Available on a fresh install in a dedicated Alpine VM, with or without office. | [Applications](Installation-Guide#1-applications) |
| HTTPS and branding | Use Let's Encrypt, supplied certificates or an external HTTPS proxy. Opt out of project branding in the wizard or a recipe. | [Installation guide](Installation-Guide) |

See the [v1.1.0 comparison with official Nextcloud AIO](Nextcloud-AIO-comparison).

Requires FreeBSD 15 or later (amd64).
You also need ZFS and root access outside a jail.

The v1.1.0 runtime was qualified on FreeBSD 15.1-RELEASE. Earlier default-profile
tests also covered 15.2-STABLE and 16-CURRENT.

A clean or dedicated FreeBSD host is not required. Existing jails and
independently managed VMs can share a prepared host; see
[host preparation](Coexistence). The installer creates new deployments; it does
not adopt or upgrade existing Nextcloud installations.

## Ongoing administration

Use **Status** for recorded state and **Verify** for live checks. Keep your
original installer for Resume, recovery and removal. When the installer asks you
to confirm network access, use a new independent SSH connection.

The dashboard shows recorded state without checking for updates. Administrators
can update or roll back the installer and run attended package updates in eligible
owned FreeBSD jails or Alpine office VMs. A compatible newer installer can verify
or uninstall an eligible completed instance.
See [maintenance actions](Software-Versions#maintain-a-completed-installation).

Manage Nextcloud core, the host OS and jail bases, and Docker images separately.
[Uninstall](Uninstall) retains application data by default. Neither retained data
nor the optional database and configuration export replaces a full backup.
