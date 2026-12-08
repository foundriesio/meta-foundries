# Integrate meta-foundries into your device image

Add meta-foundries to an existing Wrynose build based on the Yocto Project.
This guide finishes with a booted device and checks of its installed update components.

Choose one configuration:

| Configuration | Device components |
| --- | --- |
| Operating system (OS) updates only | `aktualizr-lite`, `fio-device-register`, and `fioconfig` |
| OS and container application updates | The OS components, plus Docker, Docker Compose, `composectl`, and `aklite-apps` |

Follow the sections marked **Both configurations**, then the sections for your selected configuration.
The examples use `conf/local.conf` for the initial integration.
For a maintained product, move the settings into your distro or product layer.

> **Draft status:** The examples were reviewed against the Wrynose sources listed in
> [Source baseline](#source-baseline). Builds and device walkthroughs of both configurations remain pending.

## Before you begin

**Both configurations**

Prepare the following:

- A working Wrynose build and an image that boots on your hardware.
- Working OSTree integration through the
  [meta-updater project](https://github.com/uptane/meta-updater/tree/wrynose).
  Use that project's information for OSTree configuration, boot integration, and recovery support.
- A distro using systemd, including the platform's boot-completion configuration.
- Your hardware or vendor distro instructions for building, flashing, opening a shell, and recovering the device.
- Working networking, name resolution where needed, and a reliable way to set and maintain the device's system time.

Keep the existing board support package (BSP), distro, networking, and time-synchronization configuration.
The guide assumes those integrations are already working.
Use Wrynose-compatible dependencies throughout the build.

### Check system time before troubleshooting connections

Transport Layer Security (TLS) validates certificates against the device's clock.
An incorrect clock can make a valid certificate appear expired or not yet valid.
Update metadata also has expiration times, so a clock error can disrupt update validation.

Check the clock after networking becomes available and after a reboot or power cycle.
Follow the vendor's instructions to configure time synchronization and any hardware clock.
An enabled time service alone does not establish that synchronization has completed.

### Plan space on the OSTree sysroot partition

The main partition holds the OSTree sysroot and its deployments.
Persistent data may share that partition or use separate mounts, depending on your distro.
Allow room for updates and data growth beyond the space needed to boot the first image.

| Space consumer | What to allow for |
| --- | --- |
| Installed OS | The OSTree repository, deployed files, and filesystem metadata |
| Retained deployments | Content retained for rollback and any other deployments you keep |
| Incoming OS updates | New content downloaded and staged while the current deployment remains available |
| Persistent data | Device configuration, application data, logs, and caches |
| Container support | Downloaded application content, container image layers, writable layers, logs, and volumes |

OSTree shares unchanged file content between deployments.
Additional space depends on how much content changes between releases and how many deployments remain retained.
A small initial image therefore does not establish the space needed for later updates.

For container-enabled images, account for both the application's downloaded content and the container runtime's storage.
The default Compose application store is `/var/sota/reset-apps`.
Compose projects are stored in `/var/sota/compose-apps`.
Inspect Docker's configured storage directory on the device using the commands later in this guide.

Check free space separately on every filesystem used by these paths, including a separate boot partition if present.
Temporary storage can also use a separate filesystem or memory-backed mount.
For example, the packaged update service sets its temporary directory to `/run/aktualizr`.

Use your BSP or vendor distro guide to size partitions and configure any filesystem expansion.
Confirm the available capacity on the booted device; unused space on the storage medium may lie outside its allocated partitions.

## Add the layers

**Both configurations**

Use your distro's normal source-management and build-environment setup.
Check the enabled layers before adding another copy:

```console
$ bitbake-layers show-layers
```

The build needs these layers in addition to its BSP and distro layers:

| Repository | Layers | Required for |
| --- | --- | --- |
| `openembedded-core` | `meta` | Both configurations |
| `meta-openembedded` | `meta-oe`, `meta-python`, `meta-filesystems`, and `meta-networking` | Both configurations and their dependencies |
| meta-updater | Repository root | Both configurations |
| meta-foundries | Repository root | Both configurations |
| meta-virtualization | Repository root | OS and container application updates |

Follow your distro's instructions to add any missing dependencies.
For a build managed with a manifest or another source-management tool, add meta-foundries through that tool and select its `wrynose` branch.

For a build where you manage layer checkouts directly, clone meta-foundries into your layer source directory:

```console
$ git clone --branch wrynose https://github.com/foundriesio/meta-foundries.git
```

In the initialized build environment, add the checkout to the build.
Replace `/absolute/path/to/meta-foundries` with its actual location:

```console
$ bitbake-layers add-layer /absolute/path/to/meta-foundries
```

### Add the container dependency

**OS and container application updates only**

Add the Wrynose branch of meta-virtualization through your distro's source-management tool.
For directly managed checkouts, run the clone command in your layer source directory:

```console
$ git clone --branch wrynose https://git.yoctoproject.org/meta-virtualization
```

In the initialized build environment, add that checkout using its actual path:

```console
$ bitbake-layers add-layer /absolute/path/to/meta-virtualization
```

The layer makes the Docker package group and related meta-foundries integration available.
The image configuration below selects the packages to install.

## Configure the device image

**Both configurations**

Add the following to the active build directory's `conf/local.conf`:

```bitbake
SOTA_CLIENT = "aktualizr-lite"
SOTA_CLIENT_PROV = ""

IMAGE_INSTALL:append = " packagegroup-foundries-platform"
IMAGE_INSTALL:remove = "aktualizr aktualizr-info aktualizr-shared-prov"

EXTRA_OSTREE_COMMIT += "--generate-sizes"
```

`packagegroup-foundries-platform` installs these components:

| Component | Purpose |
| --- | --- |
| `aktualizr-lite` | Downloads and applies updates |
| `fio-device-register` | Registers the device with an update service when you proceed to that workflow |
| `fioconfig` | Receives device configuration after registration |

`SOTA_CLIENT` selects the update client used by the package group and supporting tools.
`SOTA_CLIENT_PROV` disables the meta-updater provisioning package selected through that variable.
The removal list excludes the standard aktualizr packages from the image's direct installation list.
If your distro installs them through another package group, adjust that group in your distro or product layer.

`--generate-sizes` records object sizes in OSTree commits so the update client can estimate download sizes.
Your existing meta-updater integration must already enable `sota` in `DISTRO_FEATURES` and generate OSTree images.

Retain your distro's existing networking packages.
The configurations here do not select `packagegroup-foundries-network` or change the network manager.

### Select OS updates only

**OS updates only**

Add this setting alongside the common configuration:

```bitbake
COMPOSE_APP_MANAGER = ""
```

This disables Compose application support in `fio-device-register`.
Leave `packagegroup-foundries-containers` out of your image configuration.
If an earlier configuration selected that group, remove that selection.
meta-virtualization is optional for this path; retain it if another part of your distro needs it.

### Select OS and container application updates

**OS and container application updates only**

Add these settings alongside the common configuration:

```bitbake
COMPOSE_APP_MANAGER = "composectl composectl-aklite-apps"
DISTRO_FEATURES:append = " virtualization"
IMAGE_INSTALL:append = " packagegroup-foundries-containers"
```

Use this `COMPOSE_APP_MANAGER` value in place of the empty OS-only value.
It selects `composectl`, its `aklite-apps` entry point, and Compose support in the registration tool.
With meta-virtualization enabled, the package group also installs Docker and Docker Compose.
The `sota` and `virtualization` distro features enable the layer's Docker configuration and patches.

The BSP must provide the kernel and filesystem support required by the container runtime.
Resolve runtime prerequisites through your BSP, distro, and meta-virtualization information.

### Check the resolved configuration

**Both configurations — build host**

Set `IMAGE_RECIPE` to the image recipe you normally build, without the `.bb` suffix:

```console
$ IMAGE_RECIPE="replace-with-your-image-recipe"
$ bitbake-getvar -r "$IMAGE_RECIPE" DISTRO_FEATURES
$ bitbake-getvar -r "$IMAGE_RECIPE" IMAGE_INSTALL
$ bitbake-getvar -r "$IMAGE_RECIPE" SOTA_CLIENT
$ bitbake-getvar -r "$IMAGE_RECIPE" SOTA_CLIENT_PROV
$ bitbake-getvar -r "$IMAGE_RECIPE" COMPOSE_APP_MANAGER
$ bitbake-getvar -r "$IMAGE_RECIPE" EXTRA_OSTREE_COMMIT
$ bitbake-getvar -r fio-device-register PACKAGECONFIG
```

Check the final values against this table:

| Setting | OS updates only | OS and container application updates |
| --- | --- | --- |
| `DISTRO_FEATURES` | Includes `sota` and `systemd` | Also includes `virtualization` |
| `IMAGE_INSTALL` | Includes `packagegroup-foundries-platform` | Also includes `packagegroup-foundries-containers` |
| `SOTA_CLIENT` | `aktualizr-lite` | `aktualizr-lite` |
| `SOTA_CLIENT_PROV` | Empty | Empty |
| `COMPOSE_APP_MANAGER` | Empty | `composectl composectl-aklite-apps` |
| `EXTRA_OSTREE_COMMIT` | Includes `--generate-sizes` | Includes `--generate-sizes` |
| Registration tool `PACKAGECONFIG` | Excludes `composeapp` | Includes `composeapp` |

Other feature and package selections from your distro can remain present.
If values differ, inspect the variable history printed by `bitbake-getvar` and any distro or recipe overrides.

Retain the `OSTREE_OSNAME` selected during your meta-updater integration.
Choose that name before the initial flash; an OS update does not rename an existing device's OSTree deployment directory.

## Build, flash, and boot

**Both configurations**

Follow your vendor distro instructions to build your image with the selected configuration.
Use its hardware instructions to flash the image, boot the device, and open a shell.
Use the image format and flashing procedure specified for your hardware.

The build should produce the selected device packages, your platform's flashable image, and an OSTree repository.
Find the configured repository location from the initialized build environment:

```console
$ bitbake-getvar -r "$IMAGE_RECIPE" OSTREE_REPO
```

meta-updater defaults this to `${DEPLOY_DIR_IMAGE}/ostree_repo`; your distro can override it.
Retain the resolved layer revisions and image manifest so you can reproduce the image and identify its installed packages.

## Verify the booted device

Run the following commands in a root shell on the device.
Use your vendor's instructions to obtain that shell.

### Verify the OS deployment and common tools

**Both configurations**

```console
device:~# cat /etc/os-release
device:~# ostree admin status
device:~# command -v aktualizr-lite
device:~# command -v fio-device-register
device:~# command -v fioconfig
device:~# aktualizr-lite --version
device:~# fio-device-register --help
device:~# fioconfig version
```

Confirm that the image identity matches your build.
`ostree admin status` must identify the booted deployment with `*`.
Each `command -v` must print the installed tool's path, and the version commands must complete successfully.
The registration tool must display its usage information; its help command can return a nonzero exit status.

Check the service definitions and the boot-completion target:

```console
device:~# systemctl show -p LoadState aktualizr-lite.service fioconfig.service
device:~# systemctl status boot-complete.target --no-pager
device:~# systemctl status aktualizr-lite.service fioconfig.service --no-pager
```

Both service definitions must report `LoadState=loaded`.
The update service depends on `boot-complete.target`; confirm that the platform reaches this target after a successful boot.
Resolve a missing or incomplete boot-completion target through your distro's boot and health-check integration.

On a fresh, unregistered device, `aktualizr-lite` and `fioconfig` can be inactive because `/var/sota/sota.toml` is absent.
Both service definitions require that file before starting.
`systemctl status` can return a nonzero exit status for these inactive services.
Read the condition and status output to distinguish waiting for registration from a missing unit or runtime failure.
Registration creates the configuration later; leave that step to the server documentation.

### Verify networking and system time

**Both configurations**

Use your distro's network tools to confirm an address, the required routes, and name resolution for your intended network.
Confirm connectivity using the vendor's documented checks.
These checks use the network manager already supplied by your distro.

```console
device:~# date -u
```

Compare the full date and time with a trusted clock using Coordinated Universal Time (UTC).
If available in your image, `timedatectl status` provides additional clock and synchronization information.
Use your distro's time-service diagnostics to confirm synchronization has completed.
Repeat the check after a reboot or power cycle, especially when the device lacks a battery-backed hardware clock.

### Verify storage capacity

**Both configurations**

```console
device:~# df -h /ostree /var /boot /run
device:~# du -sh /ostree/repo /ostree/deploy /var/sota /var/log
```

Use `df` to check filesystem capacity and free space.
Identify which paths share a filesystem and which have separate allocations.
Compare the results with the partition layout you intended to deploy.

Use `du` to locate large consumers.
OSTree hard links and shared content mean these directory sizes are not independent totals that you can add together.
Check separate application data mounts as well.
Preserve space for incoming content, rollback deployments, and expected data growth.

### Verify the container components

**OS and container application updates only**

```console
device:~# command -v composectl
device:~# command -v aklite-apps
device:~# composectl version
device:~# docker compose version
device:~# docker version
device:~# docker info --format '{{.DockerRootDir}}'
device:~# docker system df
```

Confirm that both application-management commands are installed and the version commands succeed.
`docker version` must report both client and server information, showing that the daemon is reachable.
If the daemon is unavailable, inspect `systemctl status docker.service` and `journalctl -b -u docker.service`.

Use the directory reported by `DockerRootDir` to identify the filesystem holding Docker data.
Run `df -h` on that directory to check its free space.
`docker system df` reports container-runtime storage use; also account for downloaded application content under `/var/sota` and any separate data mounts.

An empty application store or a Docker daemon with no running containers is expected before applications are deployed.

## Troubleshoot device integration

| Symptom | Check |
| --- | --- |
| Layer compatibility or missing-recipe error | Wrynose branch selections, required layers, and the BSP's dependency revisions |
| Update tool missing from the image | Resolved `IMAGE_INSTALL`, `SOTA_CLIENT`, image manifest, and the identity of the flashed image |
| Standard aktualizr packages still installed | Distro package groups or dependencies selecting them in addition to `IMAGE_INSTALL` |
| OS-only registration tool includes Compose support | Empty `COMPOSE_APP_MANAGER` and the resolved registration tool `PACKAGECONFIG` |
| Update or configuration service inactive | Unit load state, registration-file condition, and the boot-completion target |
| Certificate validity or metadata-expiration error during later use | Device UTC time and synchronization first; if correct, continue with the server's troubleshooting guidance |
| Less storage available than expected | Actual partition sizes, mounted filesystems, and the vendor's filesystem-expansion procedure |
| Insufficient space during later updates | OSTree content, retained deployments, persistent data, logs, temporary storage, and container data on each affected filesystem |
| Docker missing or unreachable | meta-virtualization, selected package group, `virtualization` feature, service logs, and BSP kernel support |

For service diagnostics, inspect the current boot's logs:

```console
device:~# journalctl -b -u aktualizr-lite.service -u fioconfig.service --no-pager
```

## Completion and next steps

The device integration is ready for the next workflow when:

- The intended image boots as an OSTree deployment and reaches the platform's boot-completion target.
- The selected meta-foundries tools execute, and their service definitions are present.
- Networking works, the clock is accurate, and storage has room for the planned workload and updates.
- For container-enabled images, the application tools execute and the Docker daemon is reachable.

These checks establish installation and local readiness.
Registration, update delivery, and recovery behavior require subsequent validation.
Continue with the [Foundries Update Server documentation](https://github.com/foundriesio/update-server)
for server setup, device registration, and update workflows.

## Source baseline

The draft's configuration examples were reviewed against:

- [meta-foundries Wrynose at `aa50f60`](https://github.com/foundriesio/meta-foundries/tree/aa50f6030a63194a73679189d32c220890a73233):
  layer dependencies, package groups, component recipes, service definitions, and documented configuration variables.
- [meta-updater Wrynose at `748e8c1`](https://github.com/uptane/meta-updater/tree/748e8c13a524d3f67d09a31d2897910b1146a2c5):
  client selection, provisioning selection, distro features, and OSTree repository defaults.

The branch names select the release series; these references identify the sources reviewed for this draft.
Before publication, record build and device results for both configurations with their resolved dependency revisions.
