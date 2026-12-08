# Dependencies

This document lists the layer dependencies for the `main` branch of meta-foundries.
The branch currently declares compatibility with Blacksail and uses the dependency `master` branches listed below.
Use it alongside your board support package (BSP) and vendor distro instructions.
Select compatible release branches throughout the build and record the revisions you use.

## Required layers

Both operating system (OS) updates and OS with container application updates require these layers:

| Repository | Layers | Branch |
| --- | --- | --- |
| [`openembedded-core`](https://git.openembedded.org/openembedded-core) | `meta` | `master` |
| [`meta-openembedded`](https://git.openembedded.org/meta-openembedded) | `meta-oe`, `meta-python`, `meta-filesystems`, and `meta-networking` | `master` |
| [meta-updater](https://github.com/uptane/meta-updater) | Repository root (collection `sota`) | `master` |

`meta-oe` provides the `libp11` recipe needed to build the registration tool.
meta-updater provides the `asn1c` compiler needed to build the update client.
The other listed layers supply dependencies used by this combination.

Use the [meta-updater project](https://github.com/uptane/meta-updater/tree/master)
for OSTree configuration, boot integration, and recovery support.
The device integration guide assumes that this platform integration already works.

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
Retain it if another part of your distro uses it.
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
In the initialized build environment, check the enabled layers before adding another copy:

```console
$ bitbake-layers show-layers
```

Follow your distro's instructions to add missing required layers and the optional layers your configuration needs.
For a build managed with a manifest or another source-management tool, select the dependency branches through that tool.

### Add meta-virtualization for container updates

Add the master branch of meta-virtualization through your distro's source-management tool.
For directly managed checkouts, run the clone command in your layer source directory:

```console
$ git clone --branch master https://git.yoctoproject.org/meta-virtualization
```

In the initialized build environment, add that checkout using its actual path:

```console
$ bitbake-layers add-layer /absolute/path/to/meta-virtualization
```

After preparing the dependencies, continue with the
[device integration guide](device-integration.md#add-the-meta-foundries-layer)
to add meta-foundries and select the image components.
