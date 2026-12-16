# Dependencies

Use these layers with the `main` branch of meta-foundries and a Blacksail-compatible build based on the Yocto Project.
Select the `master` branches listed below and save each layer's commit ID with your build records.
Follow your board support package (BSP) and distro documentation for platform-specific dependencies.
For the setup steps, start with the [device integration guide](device-integration.md).

## Required layers

Both operating system (OS) updates and OS with container application updates require these layers:

| Repository | Layers | Branch |
| --- | --- | --- |
| [`openembedded-core`](https://git.openembedded.org/openembedded-core) | `meta` | `master` |
| [`meta-openembedded`](https://git.openembedded.org/meta-openembedded) | `meta-oe`, `meta-python`, `meta-filesystems`, and `meta-networking` | `master` |
| [meta-updater](https://github.com/uptane/meta-updater) | Repository root (collection `sota`) | `master` |

`meta-oe` provides the `libp11` recipe needed to build `fio-device-register`.
meta-updater provides the `asn1c` compiler needed to build `aktualizr-lite`.
meta-updater also requires `meta-python` and `meta-filesystems`; `meta-filesystems` requires `meta-networking`.

Complete your BSP's OSTree, boot, and recovery setup before following the device integration guide.
See the [meta-updater documentation](https://github.com/uptane/meta-updater/blob/master/README.adoc) for its integration references.

## Optional container support

OS and container application updates also require the following layer:

| Repository | Layer | Branch |
| --- | --- | --- |
| [meta-virtualization](https://git.yoctoproject.org/meta-virtualization) | Repository root (collection `virtualization-layer`) | `master` |

This layer supplies Docker and Docker Compose.
The meta-foundries recipes under `dynamic-layers/virtualization-layer/` are parsed when
meta-virtualization is present in `BBLAYERS`.
Container support requires `virtualization` in `DISTRO_FEATURES`.
The Docker configuration and patches also require `sota` in `DISTRO_FEATURES`.

OS-only updates do not require meta-virtualization.
If your build already uses it for another purpose, keep it.
The BSP must provide the kernel and filesystem support required by the container runtime.

## Optional platform support

The `qemuarm64-secureboot` machine, provided by meta-arm, requires these additional layers:

| Repository | Layers | Branch |
| --- | --- | --- |
| [meta-arm](https://git.yoctoproject.org/meta-arm) | `meta-arm`, `meta-arm-bsp` | `master` |

This dependency applies when selecting that machine.
For your own hardware, follow the BSP's requirements for any additional platform layers.

## Prepare the dependency layers

Use your distro's normal source-management and build-environment setup.
On the build computer, in the terminal where you run `bitbake`, check which layers are already enabled:

```sh
bitbake-layers show-layers
```

Compare the output with the tables above, then follow your distro's instructions to add any missing layers.
If your build uses a manifest or another source-management tool, select the dependency branches through that tool.

### Add meta-virtualization for container updates

Add the `master` branch of meta-virtualization through your distro's source-management tool.
For directly managed checkouts, run this command in your layer source directory on the build computer:

```sh
git clone --branch master https://git.yoctoproject.org/meta-virtualization
```

In the terminal where you run `bitbake`, add that checkout using its actual path:

```sh
bitbake-layers add-layer /absolute/path/to/meta-virtualization
bitbake-layers show-layers
```

Confirm that meta-virtualization appears in the layer list.

After preparing the dependencies, continue with the
[device integration guide](device-integration.md#step-1-add-the-layers)
to add meta-foundries and select the image components.
