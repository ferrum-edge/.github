# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install)

### Projects & Ferrum Edge v1.0 compatibility matrix

| Project | What it is | v1.0 release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.0.1`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.0.1) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Baseline (`a2974b9f`) |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.0.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.0.1) | Published (SSH-signed tag `a834ad82` → `fe3d0661`) | Edge `v1.0.1` |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.0.0`](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.0.0) | Published (multi-arch Docker Hub/GHCR images, commit `d7a29487`, digest `sha256:71f805ea4a8f4dcefaafc22ec34fedcd76ffbb629cb10447a366a07e3d5df09b`) | Edge `v1.0.1` + `contracts-edge-1.0.1` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.0.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.0.0) | Published (tagged source build) | Edge `v1.0.1` + `contracts-edge-1.0.1` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.0.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.0.0) | Published (source distributed via Git) | Edge `v1.0.1` + `contracts-edge-1.0.1` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.0.0`](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.0.0) (`1.0.0`) | Published (35 verified desktop/CLI/SBOM/updater assets, commit `f0ecc088`) | Edge `v1.0.1` + `contracts-edge-1.0.1` + Alloy `v1.0.0` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.0.1`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.0.1) | Published (multi-arch Docker Hub/GHCR images, commit `a8e5757b`, digest `sha256:3342387dbd1357fc6cd0d033814b403b5622be1053c523c536e8401abc6d5dd6`) | Edge `v1.0.1` + `contracts-edge-1.0.1` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, and Istio ingress configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.0.1`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.0.1) | Published ([PyPI](https://pypi.org/project/ferrum-migration/1.0.1/) & GitHub Releases, commit `77d5f430`) | Edge `v1.0.1` |

All 8 projects in the **Ferrum Edge v1.0** family are published, anchored on Ferrum Edge
[`v1.0.1`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.0.1) (commit
`a2974b9f1594de32fec3722612f899946486a8ab`, multi-arch Docker Hub/GHCR image digest
`sha256:c86003cf66cf4906e9c9753f6570525c9b5a477b32eeebdf313a1821e9bce631`, with `v1.0.1-ebpf` and
`v1.0.1-ebpf-tools` variants) and, where applicable, the SSH-signed
[`contracts-edge-1.0.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.0.1)
contract baseline (tag `a834ad82cc4c5e987eba122f542e9d3aee90d1b8` → commit
`fe3d0661d5262fb920fe44c481b73f1bd1c5df7d`). Check each project's compatibility record and release
notes before pairing it with a different gateway version.

### Deployment and distribution

These repositories ship and install the v1.0 family. They are not part of the release family above.

| Project | What it is | Status |
| --- | --- | --- |
| [ferrum-bastion](https://github.com/ferrum-edge/ferrum-bastion) | CLI that deploys the Ferrum product suite with Docker Compose, Helm, Ansible, or OpenTofu/Terraform from one `ferrum-stack.yaml`, pinned to a catalog of suite releases (current suite `2026.12.0`). | Pre-release (CLI `0.1.0`, no published release; build from source) |
| [homebrew-tap](https://github.com/ferrum-edge/homebrew-tap) | Homebrew tap for macOS and Linux: `ferrum-edge`, `ferrum-anvil-cli`, `ferrum-migration`, `ferrum-gitforgeops`, and `ferrum-anvil-desktop`. | Available (`brew install ferrum-edge/tap/<formula>`) |

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.0.1` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.0.1`) from the
  [v1.0.1 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.0.1) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.0.1/README.md).
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.0.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.0.1).
- **Foundry:** pull `ferrumedge/ferrum-foundry:v1.0.0` (or
  `ghcr.io/ferrum-edge/ferrum-foundry:v1.0.0`, multi-arch digest
  `sha256:71f805ea4a8f4dcefaafc22ec34fedcd76ffbb629cb10447a366a07e3d5df09b`, commit
  `d7a294879693e0dcb3aa35fd7f8a8bd745ec0ddc`) from the
  [v1.0.0 release](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.0.0) (with its published
  pairing record and [release workflow run](https://github.com/ferrum-edge/ferrum-foundry/actions/runs/47458265401)),
  and review the
  [v1.0.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.0.0/docs/release-notes/v1.0.0.md)
  and [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.0.0/docs/getting-started.md).
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.0.0/docs/getting-started.md)
  and review the [v1.0.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.0.0).
- **Alloy:** follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.0.0/docs/getting-started.md) and depend on
  tag [`v1.0.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.0.0).
- **Anvil:** download desktop or CLI packages (35 verified desktop/CLI/SBOM/updater assets, commit
  `f0ecc08888ac1efd0eca2a928284bdb44a5c42d8`) from the
  [`anvil-v1.0.0` release](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.0.0), follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.0.0/README.md), and review the
  [1.0.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.0.0/docs/upgrade-guide.md#100).
- **GitForgeOps:** pull `ferrumedge/ferrum-edge-git-forge-ops:v1.0.1` (or
  `ghcr.io/ferrum-edge/ferrum-edge-git-forge-ops:v1.0.1`, multi-arch digest
  `sha256:3342387dbd1357fc6cd0d033814b403b5622be1053c523c536e8401abc6d5dd6`, commit
  `a8e5757b1092228a3aa8e8e170c020801f76e476`) from the
  [v1.0.1 release](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.0.1) and follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.0.1/docs/quickstart.md).
- **Migration:** run `pip install ferrum-migration` via
  [PyPI](https://pypi.org/project/ferrum-migration/1.0.1/) or download the wheel/sdist (with
  `SHA256SUMS`, commit `77d5f430e4c46913db709c200ed7e820552c95e2`) from the
  [v1.0.1 release](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.0.1), then follow
  the [ferrum-migration README](https://github.com/ferrum-edge/ferrum-migration/blob/v1.0.1/README.md).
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
