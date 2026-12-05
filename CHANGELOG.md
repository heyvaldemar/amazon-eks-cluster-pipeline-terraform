# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.4.10] - 2026-12-05

### Changed

- **`hashicorp/aws` 6.74.0 → 6.75.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.4.9] - 2026-12-03

### Security

- **`hashicorp/terraform:1.17` was rebuilt upstream**; the pin moved from `sha256:6e9c1e647c31…` to `sha256:6d6999dfef9c…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.4.8] - 2026-11-28

### Changed

- **`hashicorp/aws` 6.73.0 → 6.74.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.4.7] - 2026-11-13

### Changed

- **The EBS CSI driver chart is now `2.68.0`** (`helm_ebs_csi_driver_version`), from `2.67.2`: driver `v1.68.0` and new builds of its sidecars. On Kubernetes 1.30 and later (this template defaults to 1.37) the chart also installs a `ValidatingAdmissionPolicy`, `ebs-csi-node`, by default. It lets the node pods' service account do one thing to a Node: remove the `ebs.csi.aws.com/agent-not-ready` taint from the Node its own pod runs on. Any other edit it makes to a Node is refused. Rendered with `helm template` for Kubernetes 1.37 and 1.29, the policy and its binding are the only change next to the images, and below 1.30 the chart renders neither. Clusters already running get both on the next `terraform apply`. Checked with `terraform validate`, tflint and `terraform test`; it has not been applied to a cluster.

## [1.4.6] - 2026-11-13

### Changed

- **`hashicorp/aws` 6.72.0 → 6.73.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.17` was rebuilt upstream**; the pin moved from `sha256:a5d5a5a892c9…` to `sha256:6e9c1e647c31…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.4.5] - 2026-11-06

### Changed

- **`hashicorp/aws` 6.71.0 → 6.72.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.4.4] - 2026-10-30

### Changed

- **`hashicorp/aws` 6.70.0 → 6.71.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.17` was rebuilt upstream**; the pin moved from `sha256:4d1b496a256f…` to `sha256:a5d5a5a892c9…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.4.3] - 2026-10-28

### Security

- **The EBS CSI driver chart is now `2.67.2`** (`helm_ebs_csi_driver_version`), from `2.67.0`. Chart `2.67.1` ships driver `v1.67.1`, which fixes CVE-2026-111943. It came from the compromise of a trusted intermediate CA, whose keys could issue a forged certificate for an endpoint such as the AWS API. The chart's own notes ask every user to upgrade right away. `2.67.2` moves the driver to `v1.67.2` and rebuilds its sidecars. Clusters already running get it on the next `terraform apply`.

## [1.4.2] - 2026-10-23

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:bfffc1ded5fb…` to `sha256:c9c77f5b9820…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

### Changed

- **`hashicorp/tls` 4.4.1 → 4.4.2.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **`hashicorp/aws` 6.69.1 → 6.70.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **Terraform 1.16 → 1.17 in CI.** The same binary that formats, validates and lints this configuration; `terraform validate` ran against it before this landed.
- **The EBS CSI driver chart is now `2.67.0`** (`helm_ebs_csi_driver_version`), from `2.66.1`: driver `v1.67.0` and new builds of its sidecars. The driver now refuses a `StorageClass` whose `allowedTopologies` names neither an Availability Zone nor an AZ ID, which it used to accept. This template creates no `StorageClass`; if you added one with a topology, check it names a zone before you apply. The freshness check reported the lag on 2026-10-19, and fleet triage passed over it because it moves providers, not charts.

## [1.4.1] - 2026-10-16

### Changed

- **`hashicorp/aws` 6.68.0 → 6.69.1.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:c7926feace05…` to `sha256:bfffc1ded5fb…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

### Added

- **The README points at the platform that runs on a cluster afterwards**, [aws-eks-reference-platform](https://github.com/heyvaldemar/aws-eks-reference-platform): Argo CD, admission the API server enforces, tenants, backups proven by restores, tested daily on kind.

## [1.4.0] - 2026-10-12

### Changed

- **The default EKS version is now `"1.37"`.** EKS released 1.37 on 2026-10-01; it is in standard support until 2027-12-01. A cluster built from the previous default runs 1.36: set `eks_cluster_version = "1.36"` in your `.tfvars` before you plan, then move to `"1.37"` in its own apply. EKS upgrades one minor version at a time.
- **The EBS CSI driver chart is now `2.66.1`** (`helm_ebs_csi_driver_version`), from `2.18.0`. The old pin predated every Kubernetes version EKS still supports. This release is checked with `terraform validate`, tflint and `terraform test`; it has not been applied to a cluster. On an existing cluster, read the [driver's changelog](https://github.com/kubernetes-sigs/aws-ebs-csi-driver/blob/master/CHANGELOG.md) for the versions in between before you apply.
- **The AWS provider is now `~> 6.68.0`**, from `6.67.0`, with the lockfile hashes for Linux and macOS on both architectures. The freshness check reported the lag on 2026-10-12.

### Added

- **The weekly freshness check now reads `helm_release` pins.** A chart installed by Terraform had no check of its own; the job compares each one with its chart repository and fails when upstream has moved on.

## [1.3.0] - 2026-10-08

### Changed

- **The default EKS version is now `"1.36"`, one AWS still supports.**
  `eks_cluster_version` defaulted to `1.25`, which left EKS extended support on
  2025-05-01, so a new cluster from the defaults could no longer be created.
  `1.36` is in standard support until 2027-08-02. The variable is now a
  string: as a number, `1.30` would have reached AWS as `1.3`. If you set it
  in a `.tfvars` file, quote it.

  **If your cluster was built from the default and you never set
  `eks_cluster_version`,** this release changes the version your next plan
  asks for. EKS upgrades one minor version at a time and never downgrades.
  Before you apply, set `eks_cluster_version` in your `.tfvars` to the version
  the cluster runs today (`aws eks describe-cluster --name <name> --query
  cluster.version --output text`), quoted, and move up from there one minor
  version per apply.

  **Not verified on 1.36:** the EBS CSI driver Helm chart stays pinned at
  `2.18.0` (`helm_ebs_csi_driver_version`). Its compatibility with Kubernetes
  1.36 has not been tested. Check it before you rely on it, or set a current
  chart version.

### Fixed

- **`update.sh` stops on a `.tfvars` it cannot read, before the checkout.** Every value in it used to read as missing; now it names the file, its owner and mode, and changes nothing.

## [1.2.1] - 2026-10-02

### Changed

- **`hashicorp/aws` 6.66.0 → 6.67.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:985cdc6c1d9b…` to `sha256:c7926feace05…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.2.0] - 2026-09-26

### Added

- **A test of what the configuration promises, and proof that the test can fail.** `tests/posture.tftest.hcl` plans the configuration with its default variables against mocked providers and makes 16 assertions about what it would build; `tests/plant_violations.py` breaks them 13 ways on a copy and requires the test to notice each. Both run in CI on every push. The README's Testing section also lists, plainly, what the defaults do not promise.

## [1.1.5] - 2026-09-25

### Changed

- **`hashicorp/aws` 6.65.0 → 6.66.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:c9a9d991c113…` to `sha256:985cdc6c1d9b…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.1.4] - 2026-09-18

### Changed

- **`hashicorp/aws` 6.64.0 → 6.65.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:c3308fcbb530…` to `sha256:c9a9d991c113…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.1.3] - 2026-09-14

### Changed

- **`hashicorp/tls` 4.4.0 → 4.4.1.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **`hashicorp/random` 3.9.0 → 3.9.1.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **`hashicorp/aws` 6.63.0 → 6.64.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.1.2] - 2026-09-09

### Changed

- **Terraform 1.10 → 1.16 in CI.** The same binary that formats, validates and lints this configuration; `terraform validate` ran against it before this landed.

## [1.1.1] - 2026-09-09

### Changed

- **`hashicorp/tls` 4.3.0 → 4.4.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **`hashicorp/helm` 3.2.0 → 3.3.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **`hashicorp/aws` 6.62.0 → 6.63.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.1.0] - 2026-09-08

### Added

- **`update.sh`: move between release tags, then plan.** It updates to the latest release (a combination this repository's CI has formatted, initialised, validated and linted), refuses to cross a major version unattended, refuses to run over local changes, and names any variable that became required since your version before anything has moved. It never applies: it prints the plan and stops, because applying against live infrastructure is a decision.
- **A daily freshness check on every pin.** Each provider in `.terraform.lock.hcl` is compared against the registry, both pinned CI images against what their tags resolve to now, and the Terraform line against the latest release. A provider that moved is a provider whose new and removed arguments this configuration has not been validated against yet.

## [1.0.0] - 2026-09-02

First semver release. Brings this configuration to the fleet standard.

### Fixed

- **`terraform validate` failed on a fresh clone**: the helm provider block used the 2.x nested `kubernetes {}` syntax, which the pinned 3.x line rejects. Now the 3.x `kubernetes = {}` attribute.

### Changed

- `required_version` relaxed from an exact `1.9.2` pin (which rejected
  every other Terraform binary) to `>= 1.9.2, < 2.0.0`.
- AWS provider constraint moved to `~> 6.62.0`; personal domain
  defaults replaced with `example.com` placeholders.

### Added

- **`.terraform.lock.hcl`** locking every provider to exact builds and
  checksums for four platforms.
- **Terraform Verification workflow**: `fmt -check`, `init
  -lockfile=readonly`, `validate`, `tflint`, actionlint, on every push,
  pull request, and weekly.
- MIT `LICENSE`, `SECURITY.md`, and a README that says what gets
  created, what must be changed before the first apply, and what CI
  does and does not prove.

[Unreleased]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.10...HEAD
[1.4.10]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.9...v1.4.10
[1.4.9]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.8...v1.4.9
[1.4.8]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.7...v1.4.8
[1.4.7]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.6...v1.4.7
[1.4.6]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.5...v1.4.6
[1.4.5]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.4...v1.4.5
[1.4.4]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.3...v1.4.4
[1.4.3]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.1.5...v1.2.0
[1.1.5]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/amazon-eks-cluster-pipeline-terraform/releases/tag/v1.0.0
