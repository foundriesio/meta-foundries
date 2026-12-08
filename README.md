# meta-foundries

A collection of recipes that make up the Foundries.io update solution.

## Getting in Contact

* [Report an Issue on GitHub](../../issues) — for bugs, build failures, and
  feature requests.
* To report a security vulnerability, follow the process in
  [SECURITY.md](SECURITY.md).

## Maintainer(s)

- Daiane Angolini <daiane.angolini@oss.qualcomm.com>
- Mike Scott <mike.scott@oss.qualcomm.com>

## License

- *meta-foundries* is licensed under the [MIT](COPYING.MIT) license.

## Dependencies

See [Dependencies](docs/dependencies.md) for required layers, compatible branches,
and optional dependencies for container support and platform selection.

## Adding the meta-foundries layer to your build

Follow the [device integration guide](docs/device-integration.md) to add the layer,
select configuration fragments, and verify the booted image.
It covers OS updates alone and OS with container application updates.
The guide preserves your distro's existing networking configuration.

## Contributing

Please submit any patches against the `meta-foundries` layer by using the
GitHub pull-request feature. Fork the repo, create a branch, do the work,
rebase from upstream, and create the pull request.

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute, including the
checks to run before submitting a pull request.

## Documentation

Detailed usage, build, and testing instructions live in the [`docs/`](docs/)
directory. [`docs/COMPONENTS.md`](docs/COMPONENTS.md) lists what the layer
ships and where each component comes from.
