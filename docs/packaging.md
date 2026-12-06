# Packaging design

## Background

Ubuntu and Fedora were the initial target distributions for `gre-controller`. The [initial design](https://github.com/chaya2z/gre-controller/commit/1326239ad0458a9409babd2c181fef4dfe6a5cff) therefore specified DEB and RPM packages alongside standalone binary archives for x86-64 and ARM64, distributed via GitHub Releases without requiring an APT or DNF repository.

Intended package contents and service lifecycle behavior are documented in [Distribution and upgrades](design.md#distribution-and-upgrades). The `systemd` unit and initial configuration were introduced in [#9](https://github.com/chaya2z/gre-controller/pull/9), followed by package generation with nFPM in [#10](https://github.com/chaya2z/gre-controller/pull/10).

The implementation also introduced several choices that were not requirements of the initial design:

* Dynamic `glibc` linking to use the host's Name Service Switch (NSS) configuration for name resolution
* Native builds on runners using the oldest supported Ubuntu release to preserve `glibc` compatibility
* Explicit minimum `glibc` version constraints derived from symbols used by the binary

## Choice of packaging tool

[nFPM](https://nfpm.goreleaser.com/docs/) is used as a standalone package generator. DEB and RPM share a declarative configuration in `packaging/nfpm.yaml`, reducing duplication in file layout, permissions, metadata, and maintainer script definitions. Format-specific requirements are handled through overrides.

Cargo compiles the binary. [The build script](../scripts/build-packages.sh) reads the version from `Cargo.toml`, determines the target architecture and minimum `glibc` version, creates the binary archive, and invokes nFPM for each package format. GitHub Actions orchestrates builds, tests, and draft release creation.

A prebuilt nFPM binary is installed without requiring a Go toolchain. [The install script](../scripts/install-nfpm.sh) pins the nFPM version, verifies the signature on the release checksums with Cosign, and validates the downloaded archive against those checksums.

## Evaluation of alternatives

This evaluation is a retrospective review conducted in December 2026, based on published documentation and reference implementations. It is not a record of alternatives considered during the initial implementation. No hands-on comparison of the tools was performed.

| Tool | DEB / RPM support | Scope |
| --- | --- | --- |
| nFPM | Both | Standalone package generation |
| `cargo-deb` | DEB only | Cargo-integrated packaging |
| `cargo-generate-rpm` | RPM only | Cargo-integrated packaging |
| [FPM](https://fpm.readthedocs.io/) | Both | Package generation and conversion |
| [GoReleaser](https://goreleaser.com/customization/builds/builders/rust/) | Both (via nFPM) | Build and release orchestration |
| `dist` (`cargo-dist`) | Neither natively | Build and release orchestration |
| Native Debian tools / `rpmbuild` | Format-specific | Distribution-specific packaging |

`cargo-deb` and `cargo-generate-rpm` integrate with Cargo metadata and can package prebuilt artifacts, with useful capabilities such as automatic dependency detection and `systemd` maintainer script generation in `cargo-deb`. However, maintaining two separate tools and format-specific configurations would introduce more duplication than the current shared `nfpm.yaml` setup.

FPM is a viable language-independent alternative that also supports package conversion, but requiring a Ruby runtime and format-specific tooling adds dependencies that this project does not need.

GoReleaser integrates nFPM and supports Rust builds, but its broader release automation overlaps with the existing GitHub Actions workflow—which builds natively on separate x86-64 and ARM64 Ubuntu runners, tests packages, generates checksums, and creates draft releases. Migrating would require re-evaluating the build configuration and `glibc` compatibility strategy, and merging artifacts built across separate jobs via Split & Merge requires GoReleaser Pro. Current requirements do not justify replacing the workflow.

`dist` handles build orchestration, release publishing, and installers, but still requires a separate generator for DEB and RPM packages.

Native Debian packaging tools and `rpmbuild` offer finer control over distribution-specific conventions and may be preferable for official distribution packaging or requirements beyond nFPM's capabilities. For upstream binary distribution, however, maintaining separate native packaging implementations adds unnecessary overhead.

## Trade-offs

nFPM does not read Cargo metadata automatically. The build script passes the package version, while other metadata, such as the package description, must be maintained separately. This creates a risk of metadata drift between `Cargo.toml` and `nfpm.yaml`.

Runtime dependencies and maintainer scripts are maintained explicitly by the project, and sharing a package definition does not eliminate differences in package manager behavior. Prerelease version mapping must also be handled: nFPM maps Cargo's `0.1.0-rc.1` to `0.1.0~rc.1` for DEB and RPM packages. [#11](https://github.com/chaya2z/gre-controller/pull/11) adapted the package tests and release workflow to this behavior.

Existing package tests are documented under [Packages](testing.md#packages). They verify configuration preservation during same-version reinstalls rather than upgrades across versions, and RPM tests run in a Fedora container without `systemd`, meaning they do not exercise the RPM service lifecycle. These remain gaps in the project's package test coverage.

Release orchestration remains the responsibility of the CI workflow.

## Reference implementations

External adoption provides implementation examples and supporting context, not proof of long-term operational reliability or a primary selection criterion. The following configurations and changes were reviewed:

| Project | Packaging approach | Relevance |
| --- | --- | --- |
| [Tailscale](https://github.com/tailscale/tailscale/blob/main/release/dist/unixpkgs/pkgs.go) | nFPM library | Network daemon and native Linux packages |
| [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-releases/blob/main/distributions/otelcol/.goreleaser.yaml) | GoReleaser / nFPM | `systemd`, DEB/RPM packages, and configuration management |
| [Grafana k6](https://github.com/grafana/k6/blob/master/packaging/nfpm.yaml) | Standalone nFPM (DEB only in the referenced configuration) | Package generation decoupled from compilation |
| [Databend](https://github.com/databendlabs/databend/tree/main/scripts/distribution) | nFPM configurations | Rust application packaging |
| [DNSY](https://github.com/repsyio/dnsy/pull/153) | dist + standalone nFPM | Rust DNS server using dist for release orchestration and nFPM for DEB/RPM packages with `systemd` |
| [Krill](https://github.com/NLnetLabs/krill/blob/main/Cargo.toml) | `cargo-deb` / `cargo-generate-rpm` | Alternative approach for packaging a Rust network daemon |

These examples illustrate different packaging approaches. Continuous use in release workflows and long-term operational outcomes were not independently verified for every project.

## Current decision and reconsideration

**Decision:** Retain nFPM. It satisfies current distribution requirements with a shared package definition while preserving the existing build and release workflow. This choice is driven by project requirements and maintenance cost rather than implementation language or tool popularity.

Revisit this decision if:

* Required packaging features cannot be expressed in nFPM
* Maintaining dependencies and maintainer scripts becomes disproportionately costly
* Official distribution packaging becomes a goal
* Additional distribution channels justify adopting a dedicated release orchestrator
* nFPM no longer meets maintenance or supply-chain security standards

Adding a package format alone does not establish support for another distribution; runtime compatibility, service management, dependencies, and installation behavior must also be validated.
