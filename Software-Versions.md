# Software versions

> [Stable v1.2.0 release](https://github.com/theGeeBee/NextcloudOnFreeBSD/releases/tag/v1.2.0).

## Choose versions

For a new installation, open **Identity and software → Advanced software settings**.
Choose Apache or Nginx and MariaDB or PostgreSQL independently, alongside the
Nextcloud, PHP and database versions and the package branch (`latest` by default,
or `quarterly`). Defaults remain **Nextcloud major 35, PHP 8.5, Apache and MariaDB
12.3**. If you choose PostgreSQL, its default major is **18**.

Before choosing your stack, see the Nextcloud admin manual’s [Nginx configuration guide](https://docs.nextcloud.com/server/35/admin_manual/installation/nginx.html) and [database-choice guidance](https://docs.nextcloud.com/server/35/admin_manual/installation/installation_wizard.html#database-choice).

| Field | Input example | What it requests |
| --- | --- | --- |
| Nextcloud | `36` | Newest stable release in the 36.x series |
| Nextcloud | `36.0` | Newest stable 36.0.x release |
| Nextcloud | `36.0.1` | That exact stable release, even if a newer patch exists |
| PHP | `8.6` | `php86` and matching PHP modules |
| MariaDB major.minor | `11.4` | `mariadb114-server` and `mariadb114-client` |
| PostgreSQL major | `17` | `postgresql17-server` and `postgresql17-client` |

These examples show valid input; they do not guarantee availability or compatibility.
PHP and database fields select package flavours and the matching PHP database
driver. Native `pkg` chooses package versions and dependencies from the selected
branch. The web server uses `apache24` or `nginx` without a version pin. These
choices do not migrate an existing installation.

The installer reports unavailable or incompatible software rather than silently
substituting another version.

## Read the software review

The review shows which choices are listed as tested.

| Record status | What you see |
| --- | --- |
| One or more selections are not recorded | **WARNING** naming them |
| All are recorded individually, but the combination is not | **INFO**: exact combination not recorded |
| The exact combination is recorded | **INFO**: recorded as a tested combination |

These messages do not block installation. Individually recorded versions do not
mean their combination was tested. A recorded combination does not establish
qualification for every FreeBSD release, office backend or optional service.

Warnings appear before APPLY, including with `--yes`. No extra override is needed.
`--yes` approves APPLY; timed KEEP is still required.

<a name="maintain-a-completed-installation-v11"></a>

## Maintain a completed installation

Open `sh install.sh` for the
terminal dashboard. It shows the running installer version, instance state and
recorded Nextcloud selection, office backend and jail release. Instance details
show the recorded web server and database. **Ready** does not mean live health;
use `sh install.sh verify INSTANCE` for live checks. Verify does not repair or
update services. Opening the dashboard does not check for package updates; run
a package action to review the available changes.

| Action | Command | What it changes |
| --- | --- | --- |
| Update the installer | `sh install.sh self-update` | Offers the verified official stable installer and asks before activating it. Earlier payloads are retained. After first activation, use `sh /var/db/cloud-installer/install.sh` to run the active installer. |
| Roll back the installer | `sh /var/db/cloud-installer/install.sh self-update --rollback` | Switches back to the previous retained installer, when one is available. It does not roll back applications or packages. |
| Update jail ports packages | `sh install.sh update-jails INSTANCE` | Refreshes `FreeBSD-ports` in the owned running jails. Review and approve each actual native `pkg` transaction, including removals. Base-system and Nextcloud core upgrades are not started. |
| Update office VM packages | `sh install.sh update-vm INSTANCE` | Shows proposed package updates in the running Euro-Office or Collabora VM and asks before applying them. It does not switch Alpine branches or update the HaRP VM or Docker images. |

Self-update changes only the installer. The first activation does not create
a previous selection for rollback. Keep the original installer and its boot
helpers for Resume and recovery.

The package actions require an eligible completed instance and running targets.
Jail updates run one jail at a time; a later refusal or failure does not undo
earlier changes. Native package
scripts may affect services; save and close editors, review each proposal and
arrange manual restarts as needed. Manage Nextcloud core and apps, the FreeBSD
host and jail bases, Alpine release changes, and Docker images separately.
Verify does not adopt manually replaced office images. Keep tested backups.

After **Update jail ports packages**, services may still be running old
binaries. Warn users before restarting anything; active requests, calls and
unsaved edits can be interrupted. Restart only what the transaction affected:

- PHP or PHP extensions: `service php_fpm restart` in the Nextcloud jail.
- Nextcloud web server: use `apache24` or `nginx`, as installed. Check configuration
  syntax before reloading configuration; restart if binaries or modules changed.
- Database or Redis: quiesce Nextcloud requests and jobs as needed, then restart
  the affected service (`mysql-server`, `postgresql` or `redis`) and check it is ready
  before resuming traffic.
- Native ONLYOFFICE: restart affected Supervisor programs or `supervisord`
  itself if updated; restart `nginx` if affected, after the document service
  is ready. For Talk, bring affected dependencies back before signaling. If all
  Talk services are stopped, start `nats`, `janus`, `turnserver`, then `ncs_signaling`.

If several services are affected, bring dependencies back before PHP-FPM and
the web frontend. Finish with `sh install.sh verify INSTANCE` and check
Nextcloud over HTTPS.

Self-update uses the official immutable stable GitHub release. It does not use
drafts or prereleases, downgrade the installer automatically, or adopt an older
installation.

Compatible newer installers can **Verify** or [uninstall](Uninstall) an eligible
completed instance. Keep the original installer for Resume and recovery. Verify
and removal do not migrate or upgrade the instance.

**v1.0.1:** Keep the authenticated original installer at its original absolute
path. The v1.1 removal handoff does not apply on mixed installer-version hosts
with other active instances. The package actions above do not adopt v1.0.1
instances. See [Uninstall an instance](Uninstall) for the exact limits.

## Use the same choices in a recipe

In a fresh recipe, omit `web_server` and `database` to keep Apache and MariaDB.
Set `"web_server": "nginx"` or `"database": "postgresql"` independently. For
example, merge these settings into a fresh recipe, keeping any other desired
`version_families` entries:

```json
{"web_server": "nginx", "database": "postgresql", "version_families": {"database": "18"}}
```

For an exact release, use `"nextcloud_exact": "36.0.1"` and omit the Nextcloud
family. Remove an old `nextcloud_min` if it conflicts with your choice. The wizard
clears that minimum when you change Nextcloud; contradictory recipe settings are
rejected.

For complete recipes and installation steps, see the
[recipe guide](Unattended-CLI-install) or [installation guide](Installation-Guide).
