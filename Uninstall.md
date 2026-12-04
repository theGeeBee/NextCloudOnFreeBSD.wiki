# Uninstall an instance

Normal removal deletes the selected instance's jail roots, private networking
and owned startup configuration. It stops and unregisters any selected office
and HaRP VMs. **Application datasets and their snapshots stay on the host,
including VM disks and ExApp data on the HaRP disk.** Other instances and shared
infrastructure remain.

Run as root and keep the original installer. Use it unless a compatibility
path below applies. Save and close editors, disconnect clients and
end calls. Keep console access and a second independent SSH connection. Removal is
attended and has no `--yes` flag. Preserve any jail-local TLS keys or service settings
you need before removal; these are not all kept with the application data.

## Installer compatibility

A compatible newer installer can uninstall an eligible completed instance,
including eligible v1.1 installations.
Ownership and runtime checks still apply. Keep the original installer for
Resume or recovery.

### Compatibility with v1.0.1 installations

The handoff introduced in v1.1 can delegate removal of completed v1.0.1
instances to their original, authenticated installer.

This requires the original installer at its original location. Application data
is retained by default.

**Mixed or unverifiable hosts:** The v1.1 handoff refuses if another registered
instance or saved network entry does not verify as the same v1.0.1 source.
That check can include retained records; a stopped instance is not excluded
just because it is stopped.

Keep the original v1.0.1 installer and consult the recovery instructions if
removal cannot proceed. Do not manually delete shared Bastille or firewall
configuration.

This limitation does not prevent creating new instances.

## 1. Select the instance

```sh
sh install.sh list
sh install.sh status INSTANCE
sh install.sh remove INSTANCE
```

Replace `INSTANCE` with your name, or choose **Uninstall instance** in the menu.

## 2. Choose an optional database and configuration export

Removal asks whether to export Nextcloud SQL and configuration for manual
recovery. Alternatively,
choose one command:

```sh
sh install.sh remove INSTANCE --backup
# Or explicitly skip capture:
sh install.sh remove INSTANCE --no-backup
```

With `--backup`, optional `--backup-output DIRECTORY` selects a new absolute private
directory outside the instance's data, jail roots and saved state. Its parent
directory must already exist. By default the export goes to a private,
timestamped directory under `/var/db/cloud-installer/backups/INSTANCE/`.
It runs after removal confirmation and before deleting the runtime, and it
temporarily pauses application writes. The instance must be ready with its
Nextcloud jail running; the installer does not start stopped services.

![Optional database and configuration capture](images/installation-guide/release-uninstall-capture.png)

The capture includes database records such as accounts, contacts and calendars,
**not user files, data-directory encryption keys, the HaRP VM disk or ExApp
data**. It is manual-recovery material, not accepted by ordinary Restore, and
may be older than the retained files/database.
It is not a full synchronized backup. Keep your own tested backups.

A requested capture failure stops removal before runtime deletion. Read the error
and check affected services. Skipping afterward requires exact `SKIP-BACKUP INSTANCE`
and a fresh removal confirmation.

## 3. Confirm removal and management access

Review the instance, URL, services and retained-storage summary, then type exact:

```text
REMOVE INSTANCE
```

For `cloud`, type `REMOVE cloud`. This also confirms that editors are saved/closed
and clients disconnected. Unsaved work may be lost.

![Instance removal confirmation](images/installation-guide/release-uninstall-confirm.png)

If ownership, mount or shutdown checks fail, follow the message; do not force
deletion or clear safety checks. When asked for KEEP, open a **new independent host
SSH connection**, confirm access and type `KEEP` before the deadline. Your existing
session is not enough; missing confirmation causes network rollback.

## 4. Check retained storage

Normal removal retains:

- Application datasets and their snapshots: files, Nextcloud configuration, physical
  databases, data-directory encryption keys, office storage and selected VM disks.
- Existing backups, host credentials and private audit records.
- The removed-instance record and reserved name.

Copy retained storage privately, preserving ownership and permissions. Shared
packages and Bastille infrastructure remain.

**Retained data is not automatic reinstallation or full disaster recovery.** If
database shutdown is reported unverified, do not treat the database as a clean
offline copy. Check the final message and `sh install.sh status INSTANCE`; follow
recovery instructions with the original installer if removal stops.

## Permanently delete application data

```sh
sh install.sh remove INSTANCE --purge-data
```

This also destroys owned application datasets and snapshots, including selected
VM disks and any ExApp data on the HaRP disk.
It requires exact `PURGE INSTANCE` instead of `REMOVE INSTANCE`.
**Purge is irreversible and is not the default.** An optional SQL capture does not
replace a full backup. Existing backups, host credentials, audit records and the
reserved name remain even after purge.

[Installation guide](Installation-Guide) · [Recipe installation](Unattended-CLI-install)
