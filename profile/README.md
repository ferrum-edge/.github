# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install)

### Projects & Ferrum Edge v1.4 compatibility matrix

| Project | What it is | Current release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.4.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.4.0) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Commit `51db83be` |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.4.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.4.0) | Published (SSH-signed tag `PENDING-1.4.0-contracts-tag-object8` → `PENDING-1.4.0-contracts-commit8`) | Edge `v1.4.0` |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.4.0`](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.4.0) | Published (multi-arch Docker Hub/GHCR images, commit `PENDING-1.4.0-foundry-commit8`, digest `sha256:PENDING-1.4.0-foundry-image-digest`) | Edge `v1.4.0` + `contracts-edge-1.4.0` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.4.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.4.0) | Published (tagged source build, commit `PENDING-1.4.0-nexus-commit8`) | Edge `v1.4.0` + `contracts-edge-1.4.0` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.4.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.4.0) | Published ([crates.io](https://crates.io/crates/ferrum-alloy/1.4.0) + Git tag, SBOM, commit `PENDING-1.4.0-alloy-commit8`) | Edge `v1.4.0` (also supports `v1.3.0`) + `contracts-edge-1.4.0` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.4.0`](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.4.0) (`1.4.0`) | Published (35 verified desktop/CLI/SBOM/updater assets + [crates.io](https://crates.io/crates/ferrum-anvil-cli/1.4.0), commit `PENDING-1.4.0-anvil-commit8`) | Edge `v1.4.0` + `contracts-edge-1.4.0` + Alloy `v1.0.0` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.4.0`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.4.0) | Published (multi-arch Docker Hub/GHCR images + [crates.io](https://crates.io/crates/gitforgeops/1.4.0), commit `PENDING-1.4.0-gitforgeops-commit8`, digest `sha256:PENDING-1.4.0-gitforgeops-image-digest`) | Edge `v1.4.0` + `contracts-edge-1.4.0` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, and Istio ingress configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.4.0`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.4.0) | Published ([PyPI](https://pypi.org/project/ferrum-migration/1.4.0/) & GitHub Releases, commit `PENDING-1.4.0-migration-commit8`) | Edge `v1.4.0` |

All 8 projects are published as 1.4.0. The companions, which are every project above except the gateway
and the contracts, are qualified on Ferrum Edge
[`v1.4.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.4.0) (PENDING-1.4.0-edge-isodate, commit
`51db83be5d135b3d0351914a5555d52622a98865`, multi-arch Docker Hub/GHCR image digest
`sha256:PENDING-1.4.0-edge-image-digest`, with `v1.4.0-ebpf` and
`v1.4.0-ebpf-tools` variants) and, where applicable, the SSH-signed
[`contracts-edge-1.4.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.4.0)
contract release (tag `PENDING-1.4.0-contracts-tag-object` → commit
`PENDING-1.4.0-contracts-commit`). Alloy also supports Edge `v1.3.0`. Check each
project's compatibility record and release notes before pairing it with a different gateway version.

Ferrum Edge 1.4.0 is a minor release without migrations, new settings or changed defaults. It refuses some backups,
database values and backend responses that 1.3 accepted. Control and data planes must run the same Ferrum Edge
version, so upgrade them together; see
[Upgrading to 1.4.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.4.0/docs/upgrade_guide.md#upgrading-to-140), which also says what
to read when you come from 1.2 or an earlier release.

The numbers 1.3 and 1.2.1 exist only for some projects: Foundry, Nexus, Anvil, GitForgeOps and Migration go from 1.2.0 to 1.4.0.
In a Ferrum Anvil gateway profile, choose 1.4.0 for a gateway on Edge `v1.4.0` or `v1.3.0`, and 1.2.0 for one on `v1.2.1`.

### Deployment and distribution

These repositories ship and install the Ferrum suite. They are not part of the release family above.

| Project | What it is | Status |
| --- | --- | --- |
| [ferrum-bastion](https://github.com/ferrum-edge/ferrum-bastion) | CLI that deploys the Ferrum product suite with Docker Compose, Helm, Ansible, or OpenTofu/Terraform from one `ferrum-stack.yaml`, pinned to a catalog of suite releases (current suite `PENDING-1.4.0-bastion-suite` pins the 1.4.0 releases). | Published ([`v1.4.0`](https://github.com/ferrum-edge/ferrum-bastion/releases/tag/v1.4.0), the first release: programs for Linux and macOS, commit `PENDING-1.4.0-bastion-commit8`). Docker Compose, Kubernetes and Linux hosts are partly tested; AWS, Azure and Google Cloud are experimental and were never applied by the project |
| [homebrew-tap](https://github.com/ferrum-edge/homebrew-tap) | Homebrew tap for macOS and Linux: `ferrum-edge`, `ferrum-anvil-cli`, `ferrum-migration`, `ferrum-gitforgeops`, and `ferrum-anvil-desktop`. | Available (`brew install ferrum-edge/tap/<formula>`) |

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.4.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.4.0`) from the
  [v1.4.0 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.4.0) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.4.0/README.md).
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.4.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.4.0), which every
  companion except Migration vendors.
- **Foundry:** pull `ferrumedge/ferrum-foundry:v1.4.0` (or
  `ghcr.io/ferrum-edge/ferrum-foundry:v1.4.0`, multi-arch digest
  `sha256:PENDING-1.4.0-foundry-image-digest`, commit
  `PENDING-1.4.0-foundry-commit`) from the
  [v1.4.0 release](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.4.0)
  ([release workflow run](https://github.com/ferrum-edge/ferrum-foundry/actions/runs/PENDING-1.4.0-foundry-release-run)),
  and review the
  [v1.4.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.4.0/docs/release-notes/v1.4.0.md)
  and [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.4.0/docs/getting-started.md).
  The copies inside the `v1.4.0` tag were written before publication, and the starter in a `v1.4.0` checkout still
  defaults to the v1.2.0 image, so there run
  `FOUNDRY_IMAGE=ferrumedge/ferrum-foundry@sha256:PENDING-1.4.0-foundry-image-digest ./bootstrap-demo.sh`.
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.4.0/docs/getting-started.md)
  and review the [v1.4.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.4.0).
- **Alloy:** add `ferrum-alloy = "1.4"` from [crates.io](https://crates.io/crates/ferrum-alloy/1.4.0) (or depend on
  tag [`v1.4.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.4.0)) and follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.4.0/docs/getting-started.md).
  Read the [upgrade notes](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.4.0/docs/releases/v1.4.0.md#upgrade-notes) when you come from 1.3.
- **Anvil:** download desktop or CLI packages (35 verified desktop/CLI/SBOM/updater assets, commit
  `PENDING-1.4.0-anvil-commit`) from the
  [`anvil-v1.4.0` release](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.4.0), follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.4.0/README.md), and review the
  [1.4.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.4.0/docs/upgrade-guide.md#140).
- **GitForgeOps:** pull `ferrumedge/ferrum-edge-git-forge-ops:v1.4.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge-git-forge-ops:v1.4.0`, multi-arch digest
  `sha256:PENDING-1.4.0-gitforgeops-image-digest`, commit
  `PENDING-1.4.0-gitforgeops-commit`) from the
  [v1.4.0 release](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.4.0) and follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.4.0/docs/quickstart.md).
- **Migration:** run `pip install ferrum-migration` via
  [PyPI](https://pypi.org/project/ferrum-migration/1.4.0/) or download the wheel/sdist (with
  `SHA256SUMS`, commit `PENDING-1.4.0-migration-commit`) from the
  [v1.4.0 release](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.4.0), then follow
  the [ferrum-migration README](https://github.com/ferrum-edge/ferrum-migration/blob/v1.4.0/README.md).
- **Homebrew:** run `brew install ferrum-edge/tap/ferrum-edge` (or `ferrum-anvil-cli`, `ferrum-migration`,
  `ferrum-gitforgeops`, `ferrum-anvil-desktop`); see the
  [homebrew-tap README](https://github.com/ferrum-edge/homebrew-tap/blob/main/README.md) for supported platforms
  and tap trust.
- **Bastion:** download, verify and install the [v1.4.0 release](https://github.com/ferrum-edge/ferrum-bastion/releases/tag/v1.4.0) as the
  [installation guide](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.4.0/docs/guides/installation.md) describes, and follow the
  [Bastion README](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.4.0/README.md); its
  [status document](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.4.0/docs/STATUS.md) lists what has been
  exercised. There is no upgrade between suites yet, and only the newest release gets fixes.

### License

These projects are copyright Ferrum Edge LLC and source-available under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Commercial use requires a separate license from Ferrum Edge LLC; see each repository's license files.

### Contributing

Report bugs and request features in the relevant repository's issues. To contribute code, read
[CONTRIBUTING.md](https://github.com/ferrum-edge/ferrum-edge/blob/main/CONTRIBUTING.md) in
ferrum-edge first.
