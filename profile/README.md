# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install)

### Projects & Ferrum Edge v1.5 compatibility matrix

| Project | What it is | Current release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.5.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.5.0) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Commit `bb0ac8d7` |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.5.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.5.0) | Published (SSH-signed tag `ae1ac3b3` → `80d0953b`) | Edge `v1.5.0` |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.5.0`](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.5.0) | Published (multi-arch Docker Hub/GHCR images, commit `e50f3bc3`, digest `sha256:8cb67683cf25e9f00e2332bcc50cc6b47b63c70b24bc674cbd95527a178e4167`) | Edge `v1.5.0` + `contracts-edge-1.5.0` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.5.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.5.0) | Published (tagged source build, commit `8dc73e84`) | Edge `v1.5.0` + `contracts-edge-1.5.0` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.5.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.5.0) | Published ([crates.io](https://crates.io/crates/ferrum-alloy/1.5.0) + Git tag, SBOM, commit `d5ece941`) | Edge `v1.5.0` (also supports `v1.4.0`) + `contracts-edge-1.5.0` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.5.0`](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.5.0) (`1.5.0`) | Published (35 verified desktop/CLI/SBOM/updater assets + [crates.io](https://crates.io/crates/ferrum-anvil-cli/1.5.0), commit `e68dc79f`) | Edge `v1.5.0` + `contracts-edge-1.5.0` + Alloy `v1.0.0` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.5.0`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.5.0) | Published (multi-arch Docker Hub/GHCR images + [crates.io](https://crates.io/crates/gitforgeops/1.5.0), commit `ba2233bb`, digest `sha256:213546cc1280539a9132c2318e1f20e1a390cb0ad3743fed12f4cf9d371e9428`) | Edge `v1.5.0` + `contracts-edge-1.5.0` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, Istio ingress, and (with documented limits) Tyk configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.5.0`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.5.0) | Published ([PyPI](https://pypi.org/project/ferrum-migration/1.5.0/) & GitHub Releases, commit `8f8cd206`) | Edge `v1.5.0` |

All 8 projects are published as 1.5.0. The companions, which are every project above except the gateway
and the contracts, are qualified on Ferrum Edge
[`v1.5.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.5.0) (2026-12-29, commit
`bb0ac8d7ef7b4730503da236ac2ec4ede0a83366`, multi-arch Docker Hub/GHCR image digest
`sha256:12751507a8188894a3362439aa1eb3333bc90abddc6d4d5337608fe0fe34aa12`, with `v1.5.0-ebpf` and
`v1.5.0-ebpf-tools` variants) and, where applicable, the SSH-signed
[`contracts-edge-1.5.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.5.0)
contract release (tag `ae1ac3b3fc966cf6ee340bbf110e5a8ca898f1da` → commit
`80d0953bc4bc35a27a6a1c84fd8b2db7ae4cdce1`). Alloy also supports Edge `v1.4.0`. Check each
project's compatibility record and release notes before pairing it with a different gateway version.

Ferrum Edge 1.5.0 is a minor release without new settings or changed defaults, and it refuses no configuration or backup that
1.4.0 accepted. It has the first database migration of the 1.x line: 1.4.0 refuses to start on a migrated database, so back up the
database before you upgrade; going back means restoring that backup. Ferrum Nexus 1.5.0 also has its first schema migrations, so back up
both databases. Control planes, data planes and mesh peers must run the same Ferrum Edge version, so upgrade them together; see
[Upgrading to 1.5.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.5.0/docs/upgrade_guide.md#upgrading-to-150), which also says what
to read when you come from 1.3 or an earlier release.

The numbers 1.3 and 1.2.1 exist only for some projects: Foundry, Nexus, Anvil, GitForgeOps and Migration went from 1.2.0 to 1.4.0.
In a Ferrum Anvil gateway profile, choose 1.5.0 for a gateway on Edge `v1.5.0`, 1.4.0 for one on `v1.4.0` or `v1.3.0`, and 1.2.0 for one on `v1.2.1`.

### Deployment and distribution

These repositories ship and install the Ferrum suite. They are not part of the release family above.

| Project | What it is | Status |
| --- | --- | --- |
| [ferrum-bastion](https://github.com/ferrum-edge/ferrum-bastion) | CLI that deploys the Ferrum product suite with Docker Compose, Helm, Ansible, or OpenTofu/Terraform from one `ferrum-stack.yaml`, pinned to a catalog of suite releases (current suite `2026.12.2` pins the 1.5.0 releases). | Published ([`v1.5.0`](https://github.com/ferrum-edge/ferrum-bastion/releases/tag/v1.5.0): programs for Linux and macOS, commit `0aeafd67`). Docker Compose, Kubernetes and Linux hosts are partly tested; AWS, Azure and Google Cloud are experimental and were never applied by the project |
| [homebrew-tap](https://github.com/ferrum-edge/homebrew-tap) | Homebrew tap for macOS and Linux: `ferrum-edge`, `ferrum-anvil-cli`, `ferrum-migration`, `ferrum-gitforgeops`, and `ferrum-anvil-desktop`. | Available (`brew install ferrum-edge/tap/<formula>`) |

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.5.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.5.0`) from the
  [v1.5.0 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.5.0) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.5.0/README.md).
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.5.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.5.0), which every
  companion except Migration vendors.
- **Foundry:** pull `ferrumedge/ferrum-foundry:v1.5.0` (or
  `ghcr.io/ferrum-edge/ferrum-foundry:v1.5.0`, multi-arch digest
  `sha256:8cb67683cf25e9f00e2332bcc50cc6b47b63c70b24bc674cbd95527a178e4167`, commit
  `e50f3bc3a26ff9d82930c53483e20cc7bd8fce62`) from the
  [v1.5.0 release](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.5.0)
  ([release workflow run](https://github.com/ferrum-edge/ferrum-foundry/actions/runs/52498493611)),
  and review the
  [v1.5.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.5.0/docs/release-notes/v1.5.0.md)
  and [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.5.0/docs/getting-started.md).
  The copies inside the `v1.5.0` tag were written before publication, and the starter in a `v1.5.0` checkout still
  defaults to the v1.4.0 image, so there run
  `FOUNDRY_IMAGE=ferrumedge/ferrum-foundry@sha256:8cb67683cf25e9f00e2332bcc50cc6b47b63c70b24bc674cbd95527a178e4167 ./bootstrap-demo.sh`.
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.5.0/docs/getting-started.md)
  and review the [v1.5.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.5.0). An existing installation
  needs its migrate command before the new server starts: see
  [Upgrading to Edge v1.5.0](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.5.0/docs/operations.md#upgrading-to-edge-v150).
- **Alloy:** add `ferrum-alloy = "1.5"` from [crates.io](https://crates.io/crates/ferrum-alloy/1.5.0) (or depend on
  tag [`v1.5.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.5.0)) and follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.5.0/docs/getting-started.md).
  Read the [upgrade notes](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.5.0/docs/releases/v1.5.0.md#upgrade-notes) when you come from 1.4.
- **Anvil:** download desktop or CLI packages (35 verified desktop/CLI/SBOM/updater assets, commit
  `e68dc79f97733ae5906ac2ee8cab1eab8e0eeaa1`) from the
  [`anvil-v1.5.0` release](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.5.0), follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.5.0/README.md), and review the
  [1.5.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.5.0/docs/upgrade-guide.md#150). From 1.5.0 on, release files have
  signed [build provenance](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.5.0/SECURITY.md#release-integrity).
- **GitForgeOps:** pull `ferrumedge/ferrum-edge-git-forge-ops:v1.5.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge-git-forge-ops:v1.5.0`, multi-arch digest
  `sha256:213546cc1280539a9132c2318e1f20e1a390cb0ad3743fed12f4cf9d371e9428`, commit
  `ba2233bb1cd99e78f045eb97510354894c8c8257`) from the
  [v1.5.0 release](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.5.0) and follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.5.0/docs/quickstart.md).
- **Migration:** run `pip install ferrum-migration` via
  [PyPI](https://pypi.org/project/ferrum-migration/1.5.0/) or download the wheel/sdist (with
  `SHA256SUMS`, commit `8f8cd20631742f27e1c3cccc36e0fcd380d073f6`) from the
  [v1.5.0 release](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.5.0), then follow
  the [ferrum-migration README](https://github.com/ferrum-edge/ferrum-migration/blob/v1.5.0/README.md). Tyk Gateway is a source from
  1.5.0 on, with [documented limits](https://github.com/ferrum-edge/ferrum-migration/blob/v1.5.0/README.md#limitations-read-before-serving-any-traffic).
- **Homebrew:** run `brew install ferrum-edge/tap/ferrum-edge` (or `ferrum-anvil-cli`, `ferrum-migration`,
  `ferrum-gitforgeops`, `ferrum-anvil-desktop`); see the
  [homebrew-tap README](https://github.com/ferrum-edge/homebrew-tap/blob/main/README.md) for supported platforms
  and tap trust.
- **Bastion:** download, verify and install the [v1.5.0 release](https://github.com/ferrum-edge/ferrum-bastion/releases/tag/v1.5.0) as the
  [installation guide](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.5.0/docs/guides/installation.md) describes, and follow the
  [Bastion README](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.5.0/README.md); its
  [status document](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.5.0/docs/STATUS.md) lists what has been
  exercised. Bastion offers only the suite upgrades that the project has rehearsed (see the
  [upgrade guide](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.5.0/docs/guides/upgrading.md)), and only the newest release gets fixes.

### License

These projects are copyright Ferrum Edge LLC and source-available under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Commercial use requires a separate license from Ferrum Edge LLC; see each repository's license files.

### Contributing

Report bugs and request features in the relevant repository's issues. To contribute code, read
[CONTRIBUTING.md](https://github.com/ferrum-edge/ferrum-edge/blob/main/CONTRIBUTING.md) in
ferrum-edge first.
