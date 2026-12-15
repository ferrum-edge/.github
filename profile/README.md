# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install)

### Projects & Ferrum Edge v1.1 compatibility matrix

| Project | What it is | v1.1 release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.1.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.1.0) (latest patch: [`v1.1.1`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.1.1)) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Baseline (`2835498f`) |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.1.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.1.0) (latest patch: [`contracts-edge-1.1.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.1.1)) | Published (SSH-signed tag `37ca1518` → `d773575a`) | Edge `v1.1.0` |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.1.0`](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.1.0) | Published (multi-arch Docker Hub/GHCR images, commit `922bb6ee`, digest `sha256:8a3fba340b5cb0b3df29e3e584c0b0de34fb6242e9e9922c98c18f65e9c8cff4`) | Edge `v1.1.0` + `contracts-edge-1.1.0` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.1.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.1.0) | Published (tagged source build, commit `e8af138d`) | Edge `v1.1.0` + `contracts-edge-1.1.0` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.1.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.1.0) | Published ([crates.io](https://crates.io/crates/ferrum-alloy/1.1.0) + Git tag, SBOM, commit `ed228498`) | Edge `v1.1.0` (also supports `v1.0.1`) + `contracts-edge-1.1.0` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.1.0`](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.1.0) (`1.1.0`) | Published (35 verified desktop/CLI/SBOM/updater assets + [crates.io](https://crates.io/crates/ferrum-anvil-cli/1.1.0), commit `d1b05166`) | Edge `v1.1.0` + `contracts-edge-1.1.0` + Alloy `v1.0.0` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.1.0`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.1.0) | Published (multi-arch Docker Hub/GHCR images + [crates.io](https://crates.io/crates/gitforgeops/1.1.0), commit `ca9ed735`, digest `sha256:e6a7f066e1d03d0bdac8551d3888e9987d610193aae47826e1de1371e378cd07`) | Edge `v1.1.0` + `contracts-edge-1.1.0` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, and Istio ingress configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.1.0`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.1.0) | Published ([PyPI](https://pypi.org/project/ferrum-migration/1.1.0/) & GitHub Releases, commit `2719c661`) | Edge `v1.1.0` |

All 8 projects in the **Ferrum Edge v1.1** family are published, anchored on Ferrum Edge
[`v1.1.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.1.0) (commit
`2835498fa6b0f270ea3e1110553fed55e2fc3c0c`, multi-arch Docker Hub/GHCR image digest
`sha256:e1ca062a74e6f5839d5970ee25f6ad1107f93377f4ecc8e49bbc13c6beaf2e09`, with `v1.1.0-ebpf` and
`v1.1.0-ebpf-tools` variants) and, where applicable, the SSH-signed
[`contracts-edge-1.1.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.1.0)
contract baseline (tag `37ca1518e7c19a93bae4d25915c9cfcbf2f4c4a8` → commit
`d773575ae688a5c66f5a0b36949c52700d8a871c`). Check each project's compatibility record and release
notes before pairing it with a different gateway version.

Ferrum Edge [`v1.1.1`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.1.1) (2026-12-12, commit
`ff9cd8e0fc4a1456505d378d922773e9b3fbdb13`, image digest
`sha256:0eff61885c189f43cd884c93fa086575cc61104a21cb17a5d77ee3f20de4d05c`) is a security and bug-fix
patch on the 1.1 line. It pairs with
[`contracts-edge-1.1.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.1.1)
(published 2026-12-14, SSH-signed tag `711900cdedf00c5b8b5616d733854bf36f64ddc4` → commit
`10dd907b8051372b69cac1e699ba6bada4ac8688`). No other project above is qualified against Edge
`v1.1.1` or `contracts-edge-1.1.1` yet, so the pins in the table are unchanged. Control and data
planes must run the same patch version; see [Upgrading to 1.1.1](https://github.com/ferrum-edge/ferrum-edge/blob/v1.1.1/docs/upgrade_guide.md#upgrading-to-111).

### Deployment and distribution

These repositories ship and install the Ferrum suite. They are not part of the release family above.

| Project | What it is | Status |
| --- | --- | --- |
| [ferrum-bastion](https://github.com/ferrum-edge/ferrum-bastion) | CLI that deploys the Ferrum product suite with Docker Compose, Helm, Ansible, or OpenTofu/Terraform from one `ferrum-stack.yaml`, pinned to a catalog of suite releases (current suite `2026.12.0` pins the v1.0 family). | Pre-release (CLI `0.1.0`, no published release; build from source) |
| [homebrew-tap](https://github.com/ferrum-edge/homebrew-tap) | Homebrew tap for macOS and Linux: `ferrum-edge`, `ferrum-anvil-cli`, `ferrum-migration`, `ferrum-gitforgeops`, and `ferrum-anvil-desktop`. | Available (`brew install ferrum-edge/tap/<formula>`) |

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.1.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.1.0`) from the
  [v1.1.0 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.1.0) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.1.0/README.md). The
  [v1.1.1 patch](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.1.1) is available as `ferrumedge/ferrum-edge:v1.1.1`.
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.1.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.1.0). The
  [`contracts-edge-1.1.1` patch](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.1.1)
  holds the contracts for Edge `v1.1.1`.
- **Foundry:** pull `ferrumedge/ferrum-foundry:v1.1.0` (or
  `ghcr.io/ferrum-edge/ferrum-foundry:v1.1.0`, multi-arch digest
  `sha256:8a3fba340b5cb0b3df29e3e584c0b0de34fb6242e9e9922c98c18f65e9c8cff4`, commit
  `922bb6eeac644baa74fbd5b39444b4d548746e9c`) from the
  [v1.1.0 release](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.1.0) (with its
  [finalized compatibility record](https://github.com/ferrum-edge/ferrum-foundry/blob/07eb245740632e446ff5cfbe9c85fe27f169bba0/docs/release-notes/v1.1.0.compatibility.json) and
  [release workflow run](https://github.com/ferrum-edge/ferrum-foundry/actions/runs/47794173548)),
  and review the
  [v1.1.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/07eb245740632e446ff5cfbe9c85fe27f169bba0/docs/release-notes/v1.1.0.md)
  and [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/07eb245740632e446ff5cfbe9c85fe27f169bba0/docs/getting-started.md).
  These links are pinned to Foundry commit `07eb2457`, which recorded the publication; the copies inside the
  `v1.1.0` tag were written before publication, and the starter in a `v1.1.0` checkout still defaults to the
  v1.0.0 image, so there run
  `FOUNDRY_IMAGE=ferrumedge/ferrum-foundry@sha256:8a3fba340b5cb0b3df29e3e584c0b0de34fb6242e9e9922c98c18f65e9c8cff4 ./bootstrap-demo.sh`.
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.1.0/docs/getting-started.md)
  and review the [v1.1.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.1.0).
- **Alloy:** add `ferrum-alloy = "1.1"` from [crates.io](https://crates.io/crates/ferrum-alloy/1.1.0) (or depend on
  tag [`v1.1.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.1.0)) and follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.1.0/docs/getting-started.md).
- **Anvil:** download desktop or CLI packages (35 verified desktop/CLI/SBOM/updater assets, commit
  `d1b05166e9e4e2d7eaebfd8fad7d088537a050b9`) from the
  [`anvil-v1.1.0` release](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.1.0), follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.1.0/README.md), and review the
  [1.1.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.1.0/docs/upgrade-guide.md#110).
- **GitForgeOps:** pull `ferrumedge/ferrum-edge-git-forge-ops:v1.1.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge-git-forge-ops:v1.1.0`, multi-arch digest
  `sha256:e6a7f066e1d03d0bdac8551d3888e9987d610193aae47826e1de1371e378cd07`, commit
  `ca9ed735b8c15b1101657cdd08bff8fff7613f47`) from the
  [v1.1.0 release](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.1.0) and follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.1.0/docs/quickstart.md).
- **Migration:** run `pip install ferrum-migration` via
  [PyPI](https://pypi.org/project/ferrum-migration/1.1.0/) or download the wheel/sdist (with
  `SHA256SUMS`, commit `2719c661300809506428215f41c8e20566d67d86`) from the
  [v1.1.0 release](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.1.0), then follow
  the [ferrum-migration README](https://github.com/ferrum-edge/ferrum-migration/blob/v1.1.0/README.md).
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
