# Installation guide

The default is **Nextcloud 35**. Select your applications and review the plan before installing.

> **Stable v1.2.0:** get the installer from the
> [release page](https://github.com/theGeeBee/NextcloudOnFreeBSD/releases/tag/v1.2.0).

Prefer a file? Use a [JSON recipe](Unattended-CLI-install).

## Before you start

- **Requires FreeBSD 15 or later (amd64).**
- Use a healthy ZFS pool; run as root outside a jail.
- Complete [host preparation](Coexistence), including PF and bridge settings.
- Prepare a public HTTPS hostname and an assigned host IPv4 address. Static and
  DHCP both work; reserve the address if using DHCP.
- Allow enough storage and memory; **16 GiB RAM or more** is recommended for defaults.
- Working hardware virtualization for bhyve (or nested virtualization) is required
  only if you select Euro-Office, Collabora CODE or AppAPI/HaRP.
- Keep console recovery access and a second independent SSH connection available.
- Use the original retained installer for existing installations; no migration is provided.

The v1.1.0 runtime was qualified on FreeBSD 15.1-RELEASE. Earlier default-profile
tests on 15.2-STABLE and 16-CURRENT are historical, not qualification of v1.2.0.
v1.2.0 native checks on 15.1-RELEASE covered representative deployments, not every
stack or feature combination.

New deployments accept FreeBSD 15+ RELEASE, STABLE and CURRENT versions.
Use a maintained RELEASE for production.

A clean or dedicated FreeBSD host is not required. Install alongside existing
jails on a suitably configured host; see [host preparation](Coexistence) for
networking, PF and resource-conflict requirements. The installer creates new
deployments; it does not adopt or upgrade existing Nextcloud installations.

The public WAN address may be static or dynamic. There is one hostname-based flow,
without a WAN-IP prompt. You manage DNS, router/proxy forwarding and future address
changes. The FreeBSD host's ingress IPv4 can be static or DHCP-assigned; the
installer's private jail and VM addresses stay static.

## Using DHCP on the FreeBSD host

A DHCP reservation is recommended, not required. Set it up before installation:

1. On FreeBSD, run `ifconfig <uplink>` (for example, `ifconfig igb0`). Note
   the current `inet` address and the interface's `ether` (MAC) address. If
   your DHCP server identifies the lease by client ID, use that ID instead.
2. In your router or DHCP server, reserve an available IPv4 address for that
   lease identity. Prefer reserving the host's current address if possible.
   If the reservation changes the address, renew the lease from a local
   console or with out-of-band access so you don't lose your only SSH session.
3. Confirm `ifconfig <uplink>` shows the reserved address. Use that address
   as the installer ingress IPv4 (`ingress_address` in a JSON recipe) and as
   the destination for router forwards or an external reverse proxy's backend.
   Test the public HTTPS URL from a client after installation.

The reservation stabilizes the host's **LAN** address; it does not stabilize a
dynamic public WAN address. Keep public DNS or DDNS pointed at your public
endpoint. If the host lease address changes later, public access and service
connectivity can break: the installer does not automatically update saved ingress
settings, PF rules, forwarding, or DNS. Restoring the reserved address is the
simplest recovery when possible; then check HTTPS and run
`sh install.sh verify INSTANCE`.

## Port forwarding

Behind a router, forward to the FreeBSD host's **assigned LAN/ingress IPv4**, not
private jail or VM addresses. With a public host address, permit the corresponding
traffic in upstream firewalls. The installer does not configure those devices.
These are defaults: use the ports in your reviewed plan for every instance.

### Direct HTTPS

| Service | Protocol | Public → host port |
| --- | --- | --- |
| Nextcloud and office web access | TCP | 443 → 443 |
| ACME issuance and renewal | TCP | 80 → 80 |
| Optional HTTP redirect with supplied certificates | TCP | 80 → 80 |

With custom ports, map `public_https_port` to `https_port`. ACME always requires
**public TCP 80**, mapped to `http_port`; keep it open for renewal. Supplied
certificates do not require public HTTP. Web access needs no UDP 443 forward.

### Talk, when selected

At the endpoint named by the Talk media hostname, forward the following to the
FreeBSD host. Keep the same port numbers on both sides and include each full range.

| Service | Protocol | Public → host ports |
| --- | --- | --- |
| TURN listener | TCP and UDP | 3478 → 3478 |
| Talk media | UDP | 20000–20999 → 20000–20999 |
| TURN relay | UDP | 30000–30999 → 30000–30999 |

These are needed even with an external HTTPS proxy: that proxy does not carry
TURN or media/relay UDP. HTTPS alone is insufficient for Talk calls.

### External HTTPS proxy

Public HTTPS reaches **your proxy**, which forwards to the host's HTTP backend
over a trusted private LAN or VPN. `examples/external-proxy.json` uses TCP **8080**.
Restrict it to narrow `proxy_networks`; never expose this backend to the Internet.
Configure HTTPS, forwarded headers and WebSocket support on the proxy.

Supply `proxy_callback_address`: a private/VPN IPv4 by which managed services reach
the HTTPS frontend. It need not appear in public DNS. Set `proxy_networks` separately
to the trusted source CIDRs seen by the HTTP backend. Talk media still reaches the host.

If AppAPI/HaRP is selected, forward `/exapps/` through the same HTTPS frontend
with WebSocket support. Do not publish HaRP, FRP or Docker ports.

### Optional management SSH

Prefer LAN/VPN access. Outside access, if needed, must be restricted to management
sources at the router/firewall and in the selected management CIDR.

| Destination | Protocol | Default public → host port |
| --- | --- | --- |
| Existing host SSH | TCP | 22 → 22, or your existing management port |
| Optional Nextcloud jail SSH | TCP | 2201 → 2201 |
| Optional native ONLYOFFICE jail SSH | TCP | 2202 → 2202 |

Jail SSH forwards internally to port 22. There is no SSH forwarding for Talk or
either VM. Use the **host's management path** for KEEP checks.

Do not expose office backends (8081 or CODE's 9980), databases, Redis, Client Push
or Talk control services. Browser office access, Push and signaling use HTTPS.

## Start the installer

From the reviewed installer directory, run as root:

```sh
sh install.sh install
```

Missing pkg/Python prerequisites need your consent. Bastille installation follows
deployment approval. Keep the installer directory for Resume and removal.

Use arrows, Tab, Space and Enter. Continue saves a section, not permission to
install. At Review, choose **Edit a section** to correct settings. For native dialogs
use at least 80 columns × 24 rows, or run `sh install.sh --plain install`.

## The eight setup sections

### 1. Applications

| Choice | Services per instance |
| --- | --- |
| ONLYOFFICE — default | Separate Nextcloud and native ONLYOFFICE jails |
| Euro-Office | Nextcloud jail plus a dedicated Alpine/bhyve/Docker office VM |
| Collabora CODE | Nextcloud jail plus a dedicated Alpine/bhyve/Docker office VM |
| Nextcloud only | Nextcloud jail; no office server or connector |

![Office server selection](images/installation-guide/release-wizard-office.png)

Office servers are not shared across instances; installed backends cannot be
switched. **Client Push is always included.** The default app selection includes
Calendar, Contacts, Deck, Antivirus, Mail, Notes, Talk and Tasks.

**Enable NextcloudOnFreeBSD branding** defaults to **Enabled**. Choose
**Disabled** to keep Nextcloud's original branding on the new instance.
Review shows the selection; use **Edit a section → Applications** to change it.
The [recipe guide](Unattended-CLI-install) explains the existing JSON option.

Talk adds a separate native HPB/TURN jail. Antivirus needs extra memory and logs
detections without blocking or deleting files. Choose Nextcloud Mail (default)
or SnappyMail and configure accounts afterward; neither installs a mail server
or notification SMTP.

**Enable AppAPI/HaRP** is off by default and is available for fresh installs with
any office choice, including no office. It adds a separate Alpine/bhyve/Docker VM.
AppAPI setup is automatic when selected.
It does not install ExApps or run AppAPI Test Deploy.

**External files** is off by default. Enable it to connect existing SFTP or
HTTP/HTTPS storage, then set up connections in Nextcloud after installation.
See [external storage and custom firewall rules](External-Storage) for setup
and allowed ports.

ONLYOFFICE defaults to comprehensive fonts and nine optional plugins. Microsoft
webfonts require licence consent with either font profile. Custom fonts need
suitable rights; some plugins need separate accounts or API keys.

### 2. Identity and software

Enter the public hostname and administrator details. Instance names are
1–8 lowercase letters/digits, starting with a letter. Jail hostnames can be set
separately.

In **Identity and software**, choose **Country / default phone region**, then the
first letter of your country's name and the country itself. For example,
**S → South Africa (ZA)** lets Nextcloud accept profile phone numbers without
the international prefix. **Not set** leaves this optional setting empty and
Nextcloud's default-phone-region notice will remain.

Choose **Timezone**, then a region and location—for example,
**Africa → Johannesburg** (`Africa/Johannesburg`). Other choices include
`Europe/London`, `America/New_York`, `Asia/Kolkata` and `UTC`. Country and timezone
are independent. Defaults are **Not set** for country and **UTC** for timezone.

Both lists are included in the installer; selection needs no download. The
timezone also sets Nextcloud's fallback when a user's timezone is unknown.

![Country and timezone menu](images/installation-guide/release-regional-menu.png)

![Choose South Africa](images/installation-guide/release-country-choice.png)

![Choose a timezone region](images/installation-guide/release-timezone-region.png)

![Choose Johannesburg](images/installation-guide/release-timezone-location.png)

FreeBSD-ports **latest** is the default; **quarterly** is an explicit alternative.
Signed `pkg install` may update pkg itself and required installed dependencies.
Nextcloud defaults to the newest stable release in major 35; PHP 8.5 and
MariaDB 12.3 are editable defaults. Apache and MariaDB remain the default stack.

Under **Advanced software settings**, choose Apache or Nginx and MariaDB or
PostgreSQL independently, and set Nextcloud, PHP and database versions on one
form. These choices are for new installations only:

- **Nextcloud:** a numeric family such as `36` or `36.0` selects the newest stable
  release within that family; `36.0.1` requests that exact stable release.
- **PHP:** `8.6` selects `php86` and matching modules.
- **MariaDB:** `11.4` selects `mariadb114-server` and `mariadb114-client`.
- **PostgreSQL:** choose a major, such as `17` for `postgresql17-server` and
  `postgresql17-client`. PostgreSQL defaults to 18 when selected.

These examples show the input format. Untested choices show a warning before
APPLY, but you can still try them. Installation may fail if the software is
unavailable or incompatible; the installer does not substitute other versions.

See [software versions](Software-Versions) for selection details and how to read
the tested-version review.

### 3. Storage

Choose an existing ZFS pool and leave room for growth and snapshots. **No installer
quotas** is the default; optional quotas limit individual storage areas. For office
VMs, virtual disk size and any quota on the containing dataset are separate
limits; either can stop writes when full.

### 4. Networking

Review the host interface, assigned ingress IPv4, DNS resolver, management CIDR,
private service networks and bridges. These are not public-WAN-IP settings. Avoid
conflicts with running **and stopped** resources. Keep your SSH source within the
management network; service traffic is routed through host PF.

### 5. HTTPS and Talk

- **ACME — first-instance default:** hostname, listener ports and account email;
  accept the Let's Encrypt terms.
- **Supplied certificates:** absolute paths to the chain, protected key and optional
  CA bundle. Keep these files for Resume.
- **External proxy:** public HTTPS identity, explicit private callback IPv4 and
  narrow trusted proxy networks, with private HTTP transport and WebSockets.

For Talk, choose `talk_media_hostname`, normally the web hostname. Use a different
name when the HTTPS proxy is not the media endpoint. Installation resolves it once
for numeric Janus/coturn settings; TURN advertises the hostname. Later WAN/DNS
changes are your responsibility. No automatic refresh is installed.

### 6. Optional administration

Jail SSH is off by default. Enabling it requires a public key, username and reviewed
ports; access is key-only and management-restricted. `doas` root administration
requires separate approval. This does not enable SSH access to Talk or the VMs.

### 7. Resource budgets

Review host and service memory, plus CPU and disk allocations for each selected
VM. Euro-Office or Collabora CODE combined with AppAPI/HaRP uses two separate VMs.
The default 16 GiB recommendation is not a sizing estimate for that combination
or for ExApps. Leave headroom for ZFS and existing workloads.

### 8. Review

Check hostname, software, storage, networking, HTTPS, Talk forwarding and budgets.
Open **View complete plan**, or **Edit a section**. Accept configuration saves the
choices; host checks, credentials and final installation approval still follow.

## Approve installation

After host checks, enter an administrator password or leave it blank to generate
one. The installer creates the private credentials file automatically.

Read the software summary and package-update disclosure. Choose **APPLY**; Cancel
is focused by default. Plain mode requires exact typed `APPLY`.

![Installation approval](images/installation-guide/release-wizard-apply.png)

To configure without installing, use `sh install.sh configure`. It still checks the
host and saves private settings/credentials; continue with its displayed Resume command.

## Confirm network access

When prompted, open a **new independent SSH connection**, confirm management access
and type exact `KEEP` in the waiting installer before the deadline. An existing
connection is not enough. Repeat for each request. If access fails, do not confirm:
let rollback finish and follow its recovery instructions.

![Timed network confirmation](images/installation-guide/release-network-keep.png)

## After installation

Open the displayed HTTPS address. Read credentials privately from
`/var/db/cloud-installer/instances/INSTANCE/secrets.json`.
Replace `INSTANCE` with your instance name:

```sh
sh install.sh status INSTANCE
sh install.sh verify INSTANCE
sh install.sh add-user INSTANCE
```

Status shows recorded settings and progress. Verify checks the running
deployment; it does not install, resume, upgrade
or repair. `add-user` creates a non-administrator. For the dashboard and attended
updates, see [maintenance actions](Software-Versions#maintain-a-completed-installation).
Check login, file transfer, office edit/save and selected Talk calls on your network.
Configure mail accounts and notification email separately, and test your backups.

![Nextcloud dashboard with project branding](images/showcase/dashboard.png)

*Your Nextcloud dashboard; users can choose their own appearance.*

![Files view](images/showcase/files.png)

*Browse and manage files in Nextcloud.*

![Document open in native ONLYOFFICE](images/showcase/onlyoffice.png)

*An ONLYOFFICE document reopened after saving, with Liberation Serif selected.*

## If installation stops

Read the recovery message before retrying. From the **original installer**:

```sh
sh install.sh status INSTANCE
sh install.sh resume INSTANCE
```

Keep saved settings, credentials and referenced files unchanged. Follow any
`recover-network` instructions first; do not edit saved state to force a retry.
Resume continues unfinished setup. It reuses the prepared Talk address;
Verify does not refresh services or firewall rules after a WAN change.

For eligible completed instances, see
[maintenance commands](Software-Versions#maintain-a-completed-installation)
for attended jail or office VM package updates.
Manage Nextcloud core, the host OS and jail bases, and Docker images separately.
Keep tested backups; fresh installations do not include installer-managed backup or
restore. For removal, see [Uninstall an instance](Uninstall).
