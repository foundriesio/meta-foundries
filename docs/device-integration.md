# Integrate meta-foundries into your device image

Use this guide to add over-the-air updates to an image you already build with the Yocto Project.
You need a Blacksail-compatible build and an image that already boots with OSTree on your hardware.
When you finish, the device has the update tools installed and is ready for registration.

This guide covers `main`.
For Wrynose builds, use the [Wrynose branch](https://github.com/foundriesio/meta-foundries/tree/wrynose) and its configuration.

Choose one configuration:

| Configuration | Device components |
| --- | --- |
| OS-only | `aktualizr-lite`, `fio-device-register`, and `fioconfig` for operating system (OS) updates |
| OS + containers | The OS components, plus Docker, Docker Compose, `composectl`, and `aklite-apps` |

Follow every step unless it is marked **OS-only**, **OS + containers**, or **Offline support**.
Offline support is an additional option for either configuration.
The examples use `conf/local.conf` for initial integration.
For a maintained product, move the settings into your distro or product layer.

## Before you begin

Prepare the following:

- A Blacksail-compatible build that produces an image your device can boot.
- The layers listed in [Dependencies](dependencies.md) for your configuration.
- Working [meta-updater/OSTree integration](https://github.com/uptane/meta-updater/blob/master/README.adoc), including boot and recovery support.
  Your distro must already enable `sota` in `DISTRO_FEATURES` and generate OSTree images.
- A distro using systemd that reaches `boot-complete.target` after a successful boot.
- Instructions for building, flashing, opening a device shell, and recovering your hardware.
- A network connection, working name resolution if you use host names, and a clock that stays correct after reboot.

The instructions supplied with your board support package (BSP) and distro are called **your BSP documentation** below.
Use them to complete the prerequisites before adding meta-foundries.
Keep your working BSP, networking, and time-synchronization settings.

### Check the clock

Transport Layer Security (TLS) validates certificates against the device's clock.
An incorrect clock can make a valid certificate appear expired or not yet valid.
Update metadata also expires, so an incorrect clock can prevent update validation.

Check the date and time after networking becomes available and after a reboot or power cycle.
Follow your BSP documentation to configure time synchronization and any hardware clock.
A running time service does not mean the clock is correct yet.
Check the date itself using the [device checks](#check-networking-and-system-time) below.

### Plan storage space

The OSTree *sysroot* holds the OS repository and its *deployments*, each a bootable copy of the OS.
OSTree can keep previous deployments for rollback.
Persistent data may share the sysroot partition or use separate mounts, depending on your distro.

Allow space for each of these:

| Space consumer | What to allow for |
| --- | --- |
| Installed OS | The OSTree repository, deployed files, and filesystem metadata |
| Previous deployments | Content kept for rollback and any other deployments you keep |
| Incoming OS updates | Content downloaded and staged while the current deployment remains available |
| Persistent data | Device configuration, application data, logs, and caches |
| Container support | Downloaded application content, container image layers, writable layers, logs, and volumes |

Leave more free space than the first image needs.
Updates are stored alongside the running system.
OSTree shares unchanged file content, so the extra space depends on the changes and how many deployments you keep.

For containers, allow space for both downloaded application content and Docker data.
By default, `/var/sota/reset-apps` holds downloaded Compose application content, and `/var/sota/compose-apps` holds Compose projects.
Use the [container checks](#check-container-components) below to find Docker's storage directory.

Check free space on every filesystem used by these paths, including a separate boot partition if present.
Temporary storage may use another filesystem or a memory-backed mount.
For example, `aktualizr-lite.service` uses `/run/aktualizr` for temporary files.

Use your BSP documentation to size partitions and configure filesystem expansion.
Check free space again on the running device: a 32 GB card can still have a 2 GB partition.

## Step 1: Add the layers

Prepare the layers for your configuration using [Dependencies](dependencies.md).
If your build uses a manifest or another source-management tool, add meta-foundries through that tool and select its `main` branch.

For directly managed checkouts, run this command in your layer source directory on the build computer:

```sh
git clone --branch main https://github.com/foundriesio/meta-foundries.git
```

In the terminal where you run `bitbake`, add the layer.
Replace `/absolute/path/to/meta-foundries` with its actual location:

```sh
bitbake-layers add-layer /absolute/path/to/meta-foundries
bitbake-layers show-layers
```

The layer list should include meta-foundries and the dependencies for your selected configuration.

## Step 2: Configure the image

Choose one complete block below and add it to the active build directory's `conf/local.conf`.
Replace conflicting settings from any earlier configuration before continuing.

> [!WARNING]
> Keep the `OSTREE_OSNAME` chosen during your OSTree setup.
> Choose it before the initial flash: an OS update cannot rename an existing device's OSTree deployment directory.

A configuration *fragment* is a group of settings enabled by name through `OE_FRAGMENTS`.
Use the fragments in `conf/fragments/` for integration.
The files under `ci/` configure this repository's internal builds and can change without notice.

### Configure OS updates

**OS-only**

```bitbake
SOTA_CLIENT = "aktualizr-lite"
SOTA_CLIENT_PROV = ""

OE_FRAGMENTS += "meta-foundries/platform"
COMPOSE_APP_MANAGER = ""
FOUNDRIES_REQUIRED_VARS:remove = "COMPOSE_APP_MANAGER"
```

An empty `COMPOSE_APP_MANAGER` disables Compose support in `fio-device-register`.
The final line tells the layer that this empty value is intentional; without it, parsing stops with an error.
Other sanity checks remain enabled.

Remove any earlier selection of `meta-foundries/containers` or `packagegroup-foundries-containers` from your configuration.
If your build uses meta-virtualization for another purpose, keep that layer.

### Configure OS and container updates

**OS + containers**

```bitbake
SOTA_CLIENT = "aktualizr-lite"
SOTA_CLIENT_PROV = ""

OE_FRAGMENTS += "meta-foundries/platform meta-foundries/containers"
COMPOSE_APP_MANAGER = "composectl composectl-aklite-apps"
DISTRO_FEATURES:append = " virtualization"
```

The container fragment adds `packagegroup-foundries-containers`.
It installs the packages named by `COMPOSE_APP_MANAGER` and, with meta-virtualization enabled, Docker and Docker Compose.
The `composectl` recipe supplies the `aklite-apps` command through its `composectl-aklite-apps` package.
That command is a symlink to `composectl`.

The `sota` and `virtualization` distro features enable the layer's Docker configuration and patches.
Check the layer and runtime prerequisites in [Optional container support](dependencies.md#optional-container-support).

### Check what the platform fragment adds

The platform fragment adds these tools through `packagegroup-foundries-platform`:

| Component | Purpose |
| --- | --- |
| `aktualizr-lite` | Downloads and applies updates |
| `fio-device-register` | Registers the device with the Foundries Update Server |
| `fioconfig` | Receives device configuration after registration |

`SOTA_CLIENT` selects `aktualizr-lite` for the package group and supporting tools.
Leaving `SOTA_CLIENT_PROV` empty skips meta-updater's provisioning package.
The fragment removes the standard `aktualizr` packages from `IMAGE_INSTALL`.
If another package group still installs them, adjust that group in your distro or product layer.

The fragment adds `--generate-sizes` to record OSTree object sizes for download-size estimates.

Keep `meta-foundries/network` out of `OE_FRAGMENTS` to preserve your existing networking.
That fragment selects NetworkManager and changes the image's networking packages.
Remove it if an earlier configuration enabled it.

### Enable offline support

**Offline support**

To install the offline client with either configuration, add this line to the same `conf/local.conf`:

```bitbake
PACKAGECONFIG:append:pn-aktualizr-lite = " aklite-offline"
```

This enables the offline build option and adds `aktualizr-lite-offline` as a dependency of `aktualizr-lite`.
The additional package supplies the `aklite-offline` command.
Without this option, the recipe does not enable offline support by default.
This guide checks installation; preparing and applying an offline update is a separate workflow.

### Messages you may see

Use this table when parsing reports a configuration error or warning:

| Message | What to do |
| --- | --- |
| `'sota' is missing from DISTRO_FEATURES` | Complete your BSP's OSTree integration before continuing. |
| `SOTA_CLIENT is empty` | Set `SOTA_CLIENT = "aktualizr-lite"` using your selected block above. |
| `COMPOSE_APP_MANAGER is empty` | For OS-only, add the `FOUNDRIES_REQUIRED_VARS:remove` line. For containers, set the two packages shown above. |
| `FIO_DEVICE_API is not defined` or `FIO_OAUTH_API is not defined` | Continue with the installation checks. Before registration, select the endpoints using the Foundries Update Server documentation linked below. |
| `SOTA_PACKED_CREDENTIALS is not set` | Expected for this guide, which does not configure build-time publishing. No action is needed for the installation checks. |

Use the [Foundries Update Server documentation](https://github.com/foundriesio/update-server) for endpoint configuration, registration, and publishing updates.

### Check the resolved configuration

On the build computer, in the same initialized terminal, set `IMAGE_RECIPE` to your normal image recipe without the `.bb` suffix:

```sh
IMAGE_RECIPE="replace-with-your-image-recipe"
```

Run each command and compare its final value with the table.
Other features and packages selected by your distro can remain present.

| Run | OS-only | OS + containers |
| --- | --- | --- |
| `bitbake-getvar OE_FRAGMENTS` | Includes `meta-foundries/platform` | Also includes `meta-foundries/containers` |
| `bitbake-getvar FOUNDRIES_REQUIRED_VARS` | Includes `SOTA_CLIENT`; excludes `COMPOSE_APP_MANAGER` | Includes both variables |
| `bitbake-getvar -r "$IMAGE_RECIPE" DISTRO_FEATURES` | Includes `sota` and `systemd` | Also includes `virtualization` |
| `bitbake-getvar -r "$IMAGE_RECIPE" IMAGE_INSTALL` | Includes `packagegroup-foundries-platform` | Also includes `packagegroup-foundries-containers` |
| `bitbake-getvar -r "$IMAGE_RECIPE" SOTA_CLIENT` | `aktualizr-lite` | `aktualizr-lite` |
| `bitbake-getvar -r "$IMAGE_RECIPE" SOTA_CLIENT_PROV` | Empty | Empty |
| `bitbake-getvar -r "$IMAGE_RECIPE" COMPOSE_APP_MANAGER` | Empty | `composectl composectl-aklite-apps` |
| `bitbake-getvar -r "$IMAGE_RECIPE" EXTRA_OSTREE_COMMIT` | Includes `--generate-sizes` | Includes `--generate-sizes` |
| `bitbake-getvar -r fio-device-register PACKAGECONFIG` | Excludes `composeapp` | Includes `composeapp` |
| `bitbake-getvar -r aktualizr-lite PACKAGECONFIG` | Includes `aklite-offline` if you enabled offline support | Includes `aklite-offline` if you enabled offline support |

The client recipe defaults to `libfyaml`; your distro may select additional options.
If values differ, inspect the variable history printed by `bitbake-getvar` and adjust conflicting distro or recipe settings.

## Step 3: Build, flash, and boot

Build the selected image using your BSP documentation.
Identify the flashable artifact it specifies, then follow its instructions to flash, boot, and open a device shell.
The artifact name and format depend on your BSP and image recipe.

The build should produce the selected packages, the flashable image, and an OSTree repository.
On the build computer, find the repository location:

```sh
bitbake-getvar -r "$IMAGE_RECIPE" OSTREE_REPO
```

The final value identifies the repository directory.
meta-updater defaults to `${DEPLOY_DIR_IMAGE}/ostree_repo`; your distro can override it.
Save the layer revisions and the image's `.manifest` file to record what went into this image.

## Step 4: Check the device

Run these checks in a root shell on the device, obtained using your BSP documentation.

### Check the OS and common tools

| Run | Expected result |
| --- | --- |
| `cat /etc/os-release` | The image identity matches your build. |
| `ostree admin status` | A deployment marked with `*` identifies the running OS. |
| `command -v aktualizr-lite` | The installed executable's path. |
| `command -v fio-device-register` | The installed executable's path. |
| `command -v fioconfig` | The installed executable's path. |
| `aktualizr-lite --version` | Version information and a successful exit. |
| `fio-device-register --help` | Usage information. This command can return a nonzero exit status. |
| `fioconfig version` | Version information and a successful exit. |
| `systemctl show -p LoadState aktualizr-lite.service fioconfig.service` | `LoadState=loaded` for both units. |
| `systemctl status boot-complete.target --no-pager` | `boot-complete.target` is active after a successful boot. |
| `systemctl status aktualizr-lite.service fioconfig.service --no-pager` | Both units are present. Check any inactive status against the note below. |

`aktualizr-lite.service` depends on `boot-complete.target`.
If `boot-complete.target` is missing or incomplete, resolve it through your BSP's boot and health-check integration.

> [!NOTE]
> On a fresh, unregistered device, both services can be inactive because `/var/sota/sota.toml` is absent.
> Both units require that file, which registration creates later.
> A nonzero exit from `systemctl status` can be expected in this case.
> Check the reported condition to distinguish waiting for registration from a missing unit or a runtime failure.

### Check the offline client

**Offline support**

| Run | Expected result |
| --- | --- |
| `command -v aklite-offline` | The installed offline executable's path. |

If it is missing, check that `aklite-offline` appears in the resolved client `PACKAGECONFIG` on the build computer.
Check the image manifest for `aktualizr-lite-offline` and confirm you flashed that image.

### Check networking and system time

Use your distro's network tools to check the address, routes, and name resolution for your intended network.
Follow your BSP documentation to check connectivity.

| Run | Expected result |
| --- | --- |
| `date -u` | The full date and time match a trusted clock in Coordinated Universal Time (UTC). |
| `timedatectl status`, if installed | The clock and synchronization status agree with your configured time service. |

Use the time service's diagnostics to confirm synchronization has completed.
Repeat the clock check after a reboot or power cycle, especially without a battery-backed hardware clock.

### Check storage capacity

| Run | What to check |
| --- | --- |
| `df -h /ostree /var /boot /run` | Filesystem sizes match the intended partition layout, with room for updates and data growth. Identify shared and separate filesystems. |
| `du -sh /ostree/repo /ostree/deploy /var/sota /var/log` | Identify large directories and compare their use with your storage budget. |

Check separate application-data mounts as well.
Do not add the `du` sizes together: OSTree shares files between directories, so some content can be counted twice.
Allow space for incoming content, rollback deployments, logs, and expected data growth.

### Check container components

**OS + containers**

| Run | Expected result |
| --- | --- |
| `command -v composectl` | The installed executable's path. |
| `command -v aklite-apps` | The path supplied by `composectl-aklite-apps`. |
| `composectl version` | Version information and a successful exit. |
| `docker compose version` | Docker Compose version information and a successful exit. |
| `docker version` | Both client and server information, confirming the daemon is reachable. |
| `docker info --format '{{.DockerRootDir}}'` | The directory holding Docker data. Run `df -h` on that directory to check its filesystem. |
| `docker system df` | Docker's storage use for images, containers, volumes, and build cache. |

If Docker is unavailable, run `systemctl status docker.service` and `journalctl -b -u docker.service`.
Also allow space for application content under `/var/sota` and any separate data mounts.
An empty application store and no running containers are expected before deploying applications.

## Troubleshoot device integration

| Symptom | What to do |
| --- | --- |
| Layer compatibility or missing-recipe error | Run `bitbake-layers show-layers`. Compare the layers and branches with [Dependencies](dependencies.md) and your BSP's required revisions. |
| Empty `COMPOSE_APP_MANAGER` rejected | For OS-only, add the documented `FOUNDRIES_REQUIRED_VARS:remove` line. For containers, set the two application-manager packages. |
| A tool is missing | Run the relevant `bitbake-getvar` checks above. Check the image manifest and compare `cat /etc/os-release` with the image you built. |
| Standard `aktualizr` packages remain installed | Inspect the image's package dependencies for a group that still selects them; adjust that group in your distro or product layer. |
| OS-only registration includes Compose support | Run `bitbake-getvar -r fio-device-register PACKAGECONFIG` and check that `COMPOSE_APP_MANAGER` is empty. |
| An update or configuration service is inactive | Run `systemctl status aktualizr-lite.service fioconfig.service --no-pager`. Check for the registration-file condition and confirm `boot-complete.target` is active. |
| Certificate validity or metadata-expiration error | Run `date -u` and check synchronization first. If time is correct, follow the Foundries Update Server troubleshooting guidance. |
| Less storage than expected | Run `df -h` and compare the mounted filesystems with your intended partition sizes and BSP filesystem-expansion procedure. |
| Insufficient space for updates | Use the storage checks above to locate OS content, deployments, logs, temporary files, and application data on each filesystem. |
| Docker is missing or unreachable | Check the container fragment and meta-virtualization layer. Read `journalctl -b -u docker.service` and verify your BSP's required kernel support. |

For more service diagnostics, read the current boot's logs on the device:

```sh
journalctl -b -u aktualizr-lite.service -u fioconfig.service --no-pager
```

## Completion and next steps

Your device is ready for registration when:

- The intended image boots as an OSTree deployment and reaches `boot-complete.target`.
- The selected tools execute and their systemd units are present.
- Networking works, the clock is accurate, and storage has room for the planned workload and updates.
- If you selected offline support, `aklite-offline` is installed.
- For containers, the application tools execute and the Docker daemon is reachable.

Continue with the [Foundries Update Server documentation](https://github.com/foundriesio/update-server)
for server setup, device registration, and update workflows.
Successful updates and rollback still need to be tested after these installation checks.
