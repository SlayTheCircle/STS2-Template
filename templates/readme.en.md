# __MOD_ID__ · __MOD_SUMMARY_EN__

[简体中文](README.md)

A __MOD_SUMMARY_EN__ mod for Slay the Spire 2. See [STATUS.md](STATUS.md) for implemented state and limits.

Support follows only the latest version of each official game branch (stable and beta); older versions receive no LTS or ongoing compatibility maintenance. See the [versioning policy](docs/dev/versioning.md).

## Development status

The character project starts with a buildable skeleton. See [STATUS.md](STATUS.md) for implemented features and validation. Build a local candidate during development and add the Workshop item and installation instructions here at first release. Published versions will appear in [GitHub Releases](https://github.com/__REPO__/releases).

## Development

Requirements: Bash, Python 3.11+, and the .NET SDK selected by `global.json`. Full asset builds also require the Godot 4.5.1 standard editor and local artwork. Obtain game reference assemblies from your own matching game installation. RitsuLib must include `compat/`, `shared/`, and `RitsuLib.References.props`.

Inside the organization workspace run `python3 ../.github/maintenance/workspace.py attach .` from this checkout. Add the character’s `ART_SOURCE_DIR` to the resulting private configuration. For a standalone checkout, initialize it once with `test -f .local-dev.env || cp .local-dev.env.example .local-dev.env` and configure local references and tools as described in [onboarding](docs/dev/onboarding.md).

```bash
./scripts/check.sh --source-only
./scripts/build.sh --dll-only
```

See the [contributor guide](CONTRIBUTING.md) and [build pipeline](docs/dev/pipeline.md). Read the private entry `local_dev/README.md` first when a local workspace exists.

## Documentation

- [Documentation index](docs/README.md) · [Developer docs](docs/dev/README.md) · [Design docs](docs/design/README.md) · [Technical history](docs/history/README.md) · [Changelog](CHANGELOG.md) · [Roadmap](docs/roadmap.md)
- Community: [Code of conduct](CODE_OF_CONDUCT.md), [Security policy](SECURITY.md), [Support](SUPPORT.md), [Credits](CREDITS.md).

## License and artwork

Original software is licensed under [MIT](LICENSE). See the [licensing scope](LICENSING.md) and [third-party notices](THIRD_PARTY_NOTICES.md). Art masters are supplied by this mod's contributors in their own local directory or private repository; asset permissions must be recorded separately. The public source repository stays media-free; Git LFS is not used.

Derived from [STS2-Template](https://github.com/SlayTheCircle/STS2-Template).
