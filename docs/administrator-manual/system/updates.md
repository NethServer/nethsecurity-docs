---
title: "Updates"
sidebar_position: 4
---

# Updates {#updates-section}

NethSecurity allows two types of updates, both available from the `Update` section under the `System` menu:

- normal updates for bugfixes and security patches
- system upgrades to switch to a different version

## Bug & security fixes {#bug-security-fixes}

These updates are intended for minor updates and bugfixes.

Typically they could be performed automatically, but at any time it is possible to check for new updates available by clicking on **Check for Fixes** button. These updates do not require a restart of NethSecurity, they are tied to a specific version and distributed using packages.

When using this method, the version of the image shown inside the dashboard does not change, but the system is updated with the latest fixes.

## System upgrades {#system_upgrades-section}

This types of upgrages involve the transition to a new version of the firmware that introduces new features, improvements and wider hardware support.

This type of update will reboot the device (which will therefore not be reachable for a few dozen seconds) and then completely rewrites the firmware, preserving all the configurations. However it is recommended to save a configuration backup before proceeding with the upgrade.

If a new version is available, the user interface will display an information banner and a dedicated button **Update System** that will allow you to perform the update.

Alternatively, `root` can manually upload a compatible image using the **Update with image file** button and proceed with the update. 
Administrative users can still update the system from the Nethesis official repositories using the **Update System** button.

**Update from command line**

You can also perform a `System update` from the command line. To do this, simply download the new image file, it is recommended to save it inside `/tmp` directory. Then run the following command: :

    sysupgrade -k -v nethsecurity-<version>-x86-64-generic-squashfs-combined.img.gz

The `sysupgrade` command flashes the new image file to the device.

### Restore extra packages {#restore_extra_packages-section}

Starting from version 8.7.2, extra packages are automatically reinstalled after system upgrade. Please note that the reinstall procedure requires access to Internet. If one or more packages cannot be installed because the network is not yet ready or a transient error occurs, the restore service stays enabled and retries automatically on the next boot until all packages are restored. Restored packages are reported inside the log. For example, a mixed restore may log:

    Restored package: etherwake
    Failed to restore package: qemu-ga
    Some packages failed to restore, will retry later

In case of error, proceed with the manual restore documented below. See the next section for earlier versions.

After the upgrade, you can run the following command to list all extra packages: :

    grep overlay /etc/backup/installed_packages.txt

This command returns all extra packages, allowing you to verify which ones are installed and present on the system.

#### Manually restore extra packages

This manual procedure is required only on versions before 8.7.2 or if the automatic reinstall procedure fails.

During the upgrade, the system is completely rewritten, and all extra packages installed by the user will be lost. However, the list of installed packages is saved in the configuration backup, allowing them to be restored after the upgrade.

After the upgrade, ensure that the system has internet access, then restore the previously installed packages using the following commands: :

    opkg update
    grep -E '\w+\s+overlay$' /etc/backup/installed_packages.txt | awk '{print $1}' | xargs opkg install

## Automatic package updates

:::note

No subscription required

Starting from NethSecurity 8.8, this feature is available even without a subscription.

:::

Automatic updates for packages can be enabled from the `Update` section under the `System` menu, by enabling the `Automatic updates` option. Updates are checked daily and, if available, they are automatically downloaded and installed.

## Automatic image updates {#automatic_image_updates-section}

NethSecurity can install new [system images](#system_upgrades-section) automatically, on the days and at the time you choose. Automatic image updates are disabled by default.

To configure them, go to the `Updates` section under the `System` menu and click **Edit schedule** in the `Automatic image updates` section. Enable automatic updates, select one or more days of the week and the start hour, then click **Save**. The change is applied immediately, and a notification confirms that it was saved.

On each selected day, the unit checks for a new image at a random moment within 30 minutes from the start hour: for example, with the start hour set to 03:00, the check starts between 03:00 and 03:30. Days and hour use the time zone of the unit, shown next to the time window. The random delay spreads the downloads of many units over time.

If a newer image is available, the unit installs it and reboots, keeping its configuration. The network is unavailable for a few minutes during the reboot: choose a time when this is acceptable. If the installed image is already the latest one, nothing happens until the next check.

The `Automatic image updates` section shows the current status, the selected days, the time window and the date of the next check.

:::note

- Automatic image updates are not available when [high availability](../high-availability/ha_overview_features_limitations.md) is configured: updating only one node would leave the cluster with two different versions. Update both nodes manually.
- The check is skipped if another system update is already running, for example one started from the user interface.
- If the update fails, the error is written in the system log, and the unit keeps running the installed image.
- You can still update the unit manually at any time, as described in [System upgrades](#system_upgrades-section).

:::

## Package manager commands

NethSecurity 8.8 uses `apk`. NethSecurity 8.7.2 and earlier use `opkg`. Use the following quick reference when translating older command examples:

| OPKG command          | APK equivalent      | Description             |
|-----------------------|---------------------|-------------------------|
| `opkg install <pkg>`  | `apk add <pkg>`     | Install a package       |
| `opkg remove <pkg>`   | `apk del <pkg>`     | Remove a package        |
| `opkg upgrade`        | `apk upgrade`       | Upgrade all packages    |
| `opkg files <pkg>`    | `apk info -L <pkg>` | List package contents   |
| `opkg list-installed` | `apk info`          | List installed packages |
| `opkg update`         | `apk update`        | Update package lists    |
| `opkg search <pkg>`   | `apk search <pkg>`  | Search for packages     |

The `opkg find` command used in a few older examples maps to `apk search` on NethSecurity 8.8.
