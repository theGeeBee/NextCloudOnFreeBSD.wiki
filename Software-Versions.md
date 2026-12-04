# Software versions

> [Stable v1.1.1 release](https://github.com/theGeeBee/NextcloudOnFreeBSD/releases/tag/v1.1.1).

## Choose versions

For a new installation, open **Identity and software → Advanced software settings**.
Choose the package repository branch (`latest` or `quarterly`), then edit
Nextcloud, PHP and MariaDB together on one form.
Defaults remain **Nextcloud major 35, PHP 8.5 and MariaDB 12.3**.

| Field | Input example | What it requests |
| --- | --- | --- |
| Nextcloud | `36` | Newest stable release in the 36.x series |
| Nextcloud | `36.0` | Newest stable 36.0.x release |
| Nextcloud | `36.0.1` | That exact stable release, even if a newer patch exists |
| PHP | `8.6` | `php86` and matching PHP modules |
| MariaDB | `11.4` | `mariadb114-server` and `mariadb114-client` |

These examples show valid input; they do not guarantee availability or compatibility.
PHP and MariaDB fields select package flavours. Native `pkg` chooses their current
package versions and dependencies from the selected branch. Apache24 is fixed.
These choices do not migrate an existing installation.

Any valid numeric selection can be requested. The installer attempts it using
the existing installation procedure, native `pkg` and Nextcloud `occ`. Download,
package, Nextcloud and integration failures are reported; the installer does not
fall back to other versions or silently substitute them.

If the primary Nextcloud signing-key download fails,
the installer requests the same pinned key from Ubuntu's keyserver over HTTPS.
The chosen release still needs a valid signature from that key before it can
be installed.

## Read the software review

The review compares the **resolved Nextcloud release** and selected PHP/MariaDB
flavours with `resources/tested-versions.json`.

| Record status | What you see |
| --- | --- |
| One or more selections are not recorded | **WARNING** naming them |
| All are recorded individually, but the combination is not | **INFO**: exact combination not recorded |
| The exact combination is recorded | **INFO**: recorded as a tested combination |

These messages do not block installation. Individually recorded versions do not
mean their combination was tested.

Warnings appear before APPLY, including with `--yes`. No extra override is needed.
`--yes` approves APPLY; timed KEEP is still required.

## Edit the tested-version register

Edit **`resources/tested-versions.json`** to record confirmed versions and optional
tested combinations. No Python changes are needed. Its current contents are:

```json
{
  "schema_version": 1,
  "tested_versions": {
    "nextcloud": ["35.0.3"],
    "php": ["8.5"],
    "database": ["12.3"]
  },
  "tested_combinations": [
    {
      "nextcloud": "35.0.3",
      "php": "8.5",
      "database": "12.3"
    }
  ]
}
```

- After confirming another version works, append its string to the appropriate
  `tested_versions` array. Nextcloud entries are exact three-part stable releases;
  PHP and MariaDB entries are `major.minor` package flavours.
- Add a complete `tested_combinations` entry only for a combination you have tested.
  This section can be empty or omitted; every possible combination need not be listed.
- A combination also counts as an individual record for each member, so those
  values need not be repeated in the individual arrays.

The file changes only review messages. Defaults are set in `resources/versions.json`.
**Edit the copy intended for new installations.** Keep existing instances' retained
installers and saved configurations unchanged for Resume and Verify.

## Maintain a completed installation (v1.1)

Open `sh install.sh` for the
terminal dashboard. It shows the running installer version, instance state and
recorded Nextcloud selection, office backend and jail release. **Ready** does
not mean live health; use `sh install.sh verify INSTANCE` for live checks.
Opening the dashboard does not refresh package repositories or contact the office
VM. It labels package availability **Not checked**; run a package action to see its
current proposal.

| Action | Command | What it changes |
| --- | --- | --- |
| Update the installer | `sh install.sh self-update` | Offers the verified official stable installer and asks before activating it. Earlier payloads are retained. After first activation, use `sh /var/db/cloud-installer/install.sh` to run the active installer. |
| Roll back the installer | `sh /var/db/cloud-installer/install.sh self-update --rollback` | Switches back to the previous retained installer, when one is available. It does not roll back applications or packages. |
| Update jail ports packages | `sh install.sh update-jails INSTANCE` | Refreshes `FreeBSD-ports` in the owned running jails. Review and approve each actual native `pkg` transaction, including removals. Base-system and Nextcloud core upgrades are not started. |
| Update office VM packages | `sh install.sh update-vm INSTANCE` | For the running owned Euro-Office or Collabora VM, refreshes the same stable Alpine branch, shows an informative `apk` simulation, and asks before updating installed packages, including Docker Engine when selected. Docker images are not updated. |

In v1.1.1, `update-vm` uses the running guest’s configured repositories for its
current stable Alpine branch without requiring a fixed repository hostname.
Native APK signature checks and the approval prompt remain in place.

Self-update changes only the installer. The first activation does not create
a previous selection for rollback. Keep the original installer and its boot
helpers for Resume and recovery.

The package actions require a supported, completed v1.1 instance and running
owned targets. Jail updates run one jail at a time; a later refusal or failure
does not undo earlier changes. Native package scripts may affect services;
save and close editors, review each proposal, and arrange manual restarts as
needed. Manage Nextcloud core and apps, the FreeBSD host and jail bases, Alpine
release changes, and Docker images separately. Verify does not adopt manually
replaced office images. Keep tested backups.

After **Update jail ports packages**, services may still be running old
binaries. Warn users before restarting anything; active requests, calls and
unsaved edits can be interrupted. Restart only what the transaction affected:

- PHP or PHP extensions: `service php_fpm restart` in the Nextcloud jail.
- Apache: restart `apache24` for binary or loaded module changes; for
  configuration-only changes, use a graceful reload after `configtest`.
- MariaDB or Redis: quiesce Nextcloud requests and jobs as needed, then restart
  the affected dependency (`mysql-server` or `redis`) and check it is ready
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

Compatible newer installers can use the saved management receipt to **Verify**
or [uninstall](Uninstall) an eligible completed v1.1 instance. Resume, recovery
and boot still require the appropriate original installer and helpers; the
receipt does not grant upgrade, migration or recovery permission.

**v1.0.1:** Keep the authenticated original installer at its original absolute
path. The v1.1 removal handoff does not apply on mixed installer-version hosts
with other active instances. The package actions above do not adopt v1.0.1
instances. See [Uninstall an instance](Uninstall) for the exact limits.

## Use the same choices in a recipe

Set the family fields in your own recipe, for example:

```json
{"version_families": {"nextcloud": "36.0", "php": "8.6", "database": "11.4"}}
```

For an exact release, use `"nextcloud_exact": "36.0.1"` and omit the Nextcloud
family. Remove an old `nextcloud_min` if it conflicts with your choice. The wizard
clears that minimum when you change Nextcloud; contradictory recipe settings are
rejected.

For complete recipes and installation steps, see the
[recipe guide](Unattended-CLI-install) or [installation guide](Installation-Guide).
