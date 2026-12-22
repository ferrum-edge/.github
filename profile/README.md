# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install)

### Projects & Ferrum Edge v1.2 compatibility matrix

| Project | What it is | v1.2 release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.2.1`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.2.1) (the companions were released against [`v1.2.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.2.0); their checks also pass on `v1.2.1`) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Newest release (`@@EDGE121_SHA8@@`); baseline `v1.2.0` (`@@EDGE_SHA8@@`) |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.2.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.0) (for Edge `v1.2.1`: [`contracts-edge-1.2.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.1)) | Published (SSH-signed tag `@@CONTRACTS_TAG_OBJECT8@@` → `@@CONTRACTS_SHA8@@`) | Edge `v1.2.0` |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.2.0) | Published (multi-arch Docker Hub/GHCR images, commit `@@FOUNDRY_SHA8@@`, digest `sha256:@@FOUNDRY_IMAGE@@`) | Edge `v1.2.0` + `contracts-edge-1.2.0` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.2.0) | Published (tagged source build, commit `@@NEXUS_SHA8@@`) | Edge `v1.2.0` + `contracts-edge-1.2.0` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.2.0) | Published ([crates.io](https://crates.io/crates/ferrum-alloy/1.2.0) + Git tag, SBOM, commit `@@ALLOY_SHA8@@`) | Edge `v1.2.0` (also supports `v1.1.1`) + `contracts-edge-1.2.0` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.2.0`](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.2.0) (`1.2.0`) | Published (@@ANVIL_ASSET_COUNT@@ verified desktop/CLI/SBOM/updater assets + [crates.io](https://crates.io/crates/ferrum-anvil-cli/1.2.0), commit `@@ANVIL_SHA8@@`) | Edge `v1.2.0` + `contracts-edge-1.2.0` + Alloy `@@ANVIL_ALLOY_TAG@@` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.2.0) | Published (multi-arch Docker Hub/GHCR images + [crates.io](https://crates.io/crates/gitforgeops/1.2.0), commit `@@FORGE_SHA8@@`, digest `sha256:@@FORGE_IMAGE@@`) | Edge `v1.2.0` + `contracts-edge-1.2.0` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, and Istio ingress configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.2.0) | Published ([PyPI](https://pypi.org/project/ferrum-migration/1.2.0/) & GitHub Releases, commit `@@MIGRATION_SHA8@@`) | Edge `v1.2.0` |

All 8 projects in the **Ferrum Edge v1.2** family are published, anchored on Ferrum Edge
[`v1.2.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.2.0) (commit
`@@EDGE_SHA@@`, multi-arch Docker Hub/GHCR image digest
`sha256:@@EDGE_IMAGE_DEFAULT@@`, with `v1.2.0-ebpf` and
`v1.2.0-ebpf-tools` variants) and, where applicable, the SSH-signed
[`contracts-edge-1.2.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.0)
contract baseline (tag `@@CONTRACTS_TAG_OBJECT@@` → commit
`@@CONTRACTS_SHA@@`). Check each project's compatibility record and release
notes before pairing it with a different gateway version.

Ferrum Edge [`v1.2.1`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.2.1) (@@EDGE121_DATE_ISO@@, commit
`@@EDGE121_SHA@@`, image digest
`sha256:@@EDGE121_IMAGE_DEFAULT@@`) is the current gateway
release: a patch with fixes only and no migrations. Its contracts release is
[`contracts-edge-1.2.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.1)
(tag `@@CONTRACTS121_TAG_OBJECT@@` → commit
`@@CONTRACTS121_SHA@@`).

The companions (every project above except the gateway and the contracts) were released against Edge v1.2.0. On
@@CHECK121_DATE@@ their checks also passed on the exact source commit of Edge v1.2.1, so you can run them with
v1.2.1; no companion update is needed. In a Ferrum Anvil gateway profile, choose 1.2.0: Anvil has no separate catalog
for 1.2.1.

Control and data planes must run the same Ferrum Edge version, so upgrade them together, also from
1.2.0 to 1.2.1; see [Upgrading to 1.2.1](https://github.com/ferrum-edge/ferrum-edge/blob/v1.2.1/docs/upgrade_guide.md#upgrading-to-121).
Coming from 1.1 or 1.0, read
[Upgrading to 1.2.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.2.1/docs/upgrade_guide.md#upgrading-to-120)
first: 1.2 refuses some configurations that 1.1 accepted.

### Deployment and distribution

These repositories ship and install the Ferrum suite. They are not part of the release family above.

| Project | What it is | Status |
| --- | --- | --- |
| [ferrum-bastion](https://github.com/ferrum-edge/ferrum-bastion) | CLI that deploys the Ferrum product suite with Docker Compose, Helm, Ansible, or OpenTofu/Terraform from one `ferrum-stack.yaml`, pinned to a catalog of suite releases (current suite `2026.12.0` pins the v1.0 family). | Pre-release (CLI `0.1.0`, no published release; build from source) |
| [homebrew-tap](https://github.com/ferrum-edge/homebrew-tap) | Homebrew tap for macOS and Linux: `ferrum-edge`, `ferrum-anvil-cli`, `ferrum-migration`, `ferrum-gitforgeops`, and `ferrum-anvil-desktop`. | Available (`brew install ferrum-edge/tap/<formula>`) |

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.2.1` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.2.1`) from the
  [v1.2.1 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.2.1) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.2.1/README.md).
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.2.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.0), which five of the other projects
  vendor. [`contracts-edge-1.2.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.1)
  holds the contracts for Edge `v1.2.1`.
- **Foundry:** pull `ferrumedge/ferrum-foundry:v1.2.0` (or
  `ghcr.io/ferrum-edge/ferrum-foundry:v1.2.0`, multi-arch digest
  `sha256:@@FOUNDRY_IMAGE@@`, commit
  `@@FOUNDRY_SHA@@`) from the
  [v1.2.0 release](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.2.0) (with its
  [finalized compatibility record](https://github.com/ferrum-edge/ferrum-foundry/blob/@@FOUNDRY_RECORD_SHA@@/docs/release-notes/v1.2.0.compatibility.json) and
  [release workflow run](https://github.com/ferrum-edge/ferrum-foundry/actions/runs/@@FOUNDRY_RELEASE_RUN@@)),
  and review the
  [v1.2.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/@@FOUNDRY_RECORD_SHA@@/docs/release-notes/v1.2.0.md)
  and [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/@@FOUNDRY_RECORD_SHA@@/docs/getting-started.md).
  These links are pinned to Foundry commit `@@FOUNDRY_RECORD_SHA8@@`, which recorded the publication; the copies inside the
  `v1.2.0` tag were written before publication, and the starter in a `v1.2.0` checkout still defaults to the
  v1.1.0 image, so there run
  `FOUNDRY_IMAGE=ferrumedge/ferrum-foundry@sha256:@@FOUNDRY_IMAGE@@ ./bootstrap-demo.sh`.
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.2.0/docs/getting-started.md)
  and review the [v1.2.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.2.0).
- **Alloy:** add `ferrum-alloy = "1.2"` from [crates.io](https://crates.io/crates/ferrum-alloy/1.2.0) (or depend on
  tag [`v1.2.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.2.0)) and follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.2.0/docs/getting-started.md).
- **Anvil:** download desktop or CLI packages (@@ANVIL_ASSET_COUNT@@ verified desktop/CLI/SBOM/updater assets, commit
  `@@ANVIL_SHA@@`) from the
  [`anvil-v1.2.0` release](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.2.0), follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.2.0/README.md), and review the
  [1.2.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.2.0/docs/upgrade-guide.md#120).
- **GitForgeOps:** pull `ferrumedge/ferrum-edge-git-forge-ops:v1.2.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge-git-forge-ops:v1.2.0`, multi-arch digest
  `sha256:@@FORGE_IMAGE@@`, commit
  `@@FORGE_SHA@@`) from the
  [v1.2.0 release](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.2.0) and follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.2.0/docs/quickstart.md).
- **Migration:** run `pip install ferrum-migration` via
  [PyPI](https://pypi.org/project/ferrum-migration/1.2.0/) or download the wheel/sdist (with
  `SHA256SUMS`, commit `@@MIGRATION_SHA@@`) from the
  [v1.2.0 release](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.2.0), then follow
  the [ferrum-migration README](https://github.com/ferrum-edge/ferrum-migration/blob/v1.2.0/README.md).
- **Homebrew:** run `brew install ferrum-edge/tap/ferrum-edge` (or `ferrum-anvil-cli`, `ferrum-migration`,
  `ferrum-gitforgeops`, `ferrum-anvil-desktop`); see the
  [homebrew-tap README](https://github.com/ferrum-edge/homebrew-tap/blob/main/README.md) for supported platforms
  and tap trust.
- **Bastion:** build the CLI from source and follow the
  [Bastion README](https://github.com/ferrum-edge/ferrum-bastion/blob/main/README.md); its
  [status document](https://github.com/ferrum-edge/ferrum-bastion/blob/main/docs/STATUS.md) lists what has been
  exercised.

### License

These projects are copyright Ferrum Edge LLC and source-available under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Commercial use requires a separate license from Ferrum Edge LLC; see each repository's license files.

### Contributing

Report bugs and request features in the relevant repository's issues. To contribute code, read
[CONTRIBUTING.md](https://github.com/ferrum-edge/ferrum-edge/blob/main/CONTRIBUTING.md) in
ferrum-edge first.
