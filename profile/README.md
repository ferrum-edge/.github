# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install)

### Projects & Ferrum Edge v1.3 compatibility matrix

| Project | What it is | Current release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.3.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.3.0) (Alloy `v1.3.0` was released against it; the other companions were released against [`v1.2.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.2.0), and their checks also pass on `v1.2.1` and `v1.3.0`) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Newest release (`31b54427`); baseline `v1.2.0` (`409d89d6`) |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.2.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.0) (for Edge `v1.3.0`: [`contracts-edge-1.3.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.3.0)) | Published (SSH-signed tag `96e98bc5` → `119cafd9`) | Edge `v1.2.0` |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.2.0) | Published (multi-arch Docker Hub/GHCR images, commit `29e011c0`, digest `sha256:0190c2abb2ddc52be26a9989f03ab41dd13f0165790b423808ba17664fc73214`) | Edge `v1.2.0` + `contracts-edge-1.2.0` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.2.0) | Published (tagged source build, commit `45effff3`) | Edge `v1.2.0` + `contracts-edge-1.2.0` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.3.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.3.0) | Published ([crates.io](https://crates.io/crates/ferrum-alloy/1.3.0) + Git tag, SBOM, commit `58fc3cf2`) | Edge `v1.3.0` (also supports `v1.2.1`) + `contracts-edge-1.3.0` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.2.0`](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.2.0) (`1.2.0`) | Published (35 verified desktop/CLI/SBOM/updater assets + [crates.io](https://crates.io/crates/ferrum-anvil-cli/1.2.0), commit `b311d797`) | Edge `v1.2.0` + `contracts-edge-1.2.0` + Alloy `v1.0.0` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.2.0) | Published (multi-arch Docker Hub/GHCR images + [crates.io](https://crates.io/crates/gitforgeops/1.2.0), commit `0ff7aad3`, digest `sha256:5bfda57f79623f1082bae2de8c0997c584a86df11b377ee882b0c00dd31321d4`) | Edge `v1.2.0` + `contracts-edge-1.2.0` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, and Istio ingress configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.2.0`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.2.0) | Published ([PyPI](https://pypi.org/project/ferrum-migration/1.2.0/) & GitHub Releases, commit `f57bc904`) | Edge `v1.2.0` |

All 8 projects are published. Except for Alloy `v1.3.0`, the companions were released against Ferrum Edge
[`v1.2.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.2.0) (commit
`409d89d65fa3df52f014e669d43735337dbd9865`, multi-arch Docker Hub/GHCR image digest
`sha256:c9bc8fad24a31737db1e265c99f166a2ea313beea39e2bccb1d15ce374af7add`, with `v1.2.0-ebpf` and
`v1.2.0-ebpf-tools` variants) and, where applicable, the SSH-signed
[`contracts-edge-1.2.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.0)
contract baseline (tag `96e98bc5935049d0175bcb95838042c555bc9994` → commit
`119cafd9bb306fb0bad461cd97b5189134538935`). Check each project's compatibility record and release
notes before pairing it with a different gateway version.

Ferrum Edge [`v1.3.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.3.0) (2026-12-24, commit
`31b54427a73511f4702121b35bbc8f4b194f2718`, image digest
`sha256:488185ef6d923238c1d6ee6403c7ae7775017138a6ca11d1b5fb8d2cdfee47cb`) is the current gateway
release: a minor release that adds no migrations and refuses no setting that 1.2.1 accepts. Its contracts release is
[`contracts-edge-1.3.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.3.0)
(tag `f82b8ba1b1c327681c0698e83913bcee80da48f8` → commit
`33e9ca2d530faca2a30895f0fa1908b16701b23b`).

The companions are every project above except the gateway and the contracts. Alloy v1.3.0 was released against Edge
v1.3.0 and also supports v1.2.1; v1.2.0 is outside its support window. The others were released against Edge v1.2.0.
Their checks also passed on the exact source commits of Edge v1.2.1 (December 22, 2026) and v1.3.0 (December 24, 2026), so you can run them with v1.2.1 and v1.3.0; none of them needs an update.
In a Ferrum Anvil gateway profile, choose 1.2.0: Anvil has no separate catalog for 1.2.1 or 1.3.0. GitForgeOps validates with
the Edge v1.2.0 binary, which refuses the options that are new in 1.3.0.

Control and data planes must run the same Ferrum Edge version, so upgrade them together, also from
1.2 to 1.3; see [Upgrading to 1.3.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.3.0/docs/upgrade_guide.md#upgrading-to-130).
Coming from 1.1 or 1.0, read
[Upgrading to 1.2.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.3.0/docs/upgrade_guide.md#upgrading-to-120)
first: since 1.2.0 the gateway refuses some configurations that 1.1 accepted.

### Deployment and distribution

These repositories ship and install the Ferrum suite. They are not part of the release family above.

| Project | What it is | Status |
| --- | --- | --- |
| [ferrum-bastion](https://github.com/ferrum-edge/ferrum-bastion) | CLI that deploys the Ferrum product suite with Docker Compose, Helm, Ansible, or OpenTofu/Terraform from one `ferrum-stack.yaml`, pinned to a catalog of suite releases (current suite `2026.12.0` pins the v1.0 family). | Pre-release (CLI `0.1.0`, no published release; build from source) |
| [homebrew-tap](https://github.com/ferrum-edge/homebrew-tap) | Homebrew tap for macOS and Linux: `ferrum-edge`, `ferrum-anvil-cli`, `ferrum-migration`, `ferrum-gitforgeops`, and `ferrum-anvil-desktop`. | Available (`brew install ferrum-edge/tap/<formula>`) |

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.3.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.3.0`) from the
  [v1.3.0 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.3.0) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.3.0/README.md).
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.2.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.2.0), which Foundry, Nexus,
  Anvil and GitForgeOps vendor. [`contracts-edge-1.3.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.3.0)
  holds the contracts for Edge `v1.3.0`; Alloy vendors it.
- **Foundry:** pull `ferrumedge/ferrum-foundry:v1.2.0` (or
  `ghcr.io/ferrum-edge/ferrum-foundry:v1.2.0`, multi-arch digest
  `sha256:0190c2abb2ddc52be26a9989f03ab41dd13f0165790b423808ba17664fc73214`, commit
  `29e011c0698d126ddd16027d1761dc3df9415445`) from the
  [v1.2.0 release](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.2.0) (with its
  [finalized compatibility record](https://github.com/ferrum-edge/ferrum-foundry/blob/17a8535da4dfcad30f52625d4c4cf42113194756/docs/release-notes/v1.2.0.compatibility.json) and
  [release workflow run](https://github.com/ferrum-edge/ferrum-foundry/actions/runs/51162575719)),
  and review the
  [v1.2.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/17a8535da4dfcad30f52625d4c4cf42113194756/docs/release-notes/v1.2.0.md)
  and [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/17a8535da4dfcad30f52625d4c4cf42113194756/docs/getting-started.md).
  These links are pinned to Foundry commit `17a8535d`, which recorded the publication; the copies inside the
  `v1.2.0` tag were written before publication, and the starter in a `v1.2.0` checkout still defaults to the
  v1.1.0 image, so there run
  `FOUNDRY_IMAGE=ferrumedge/ferrum-foundry@sha256:0190c2abb2ddc52be26a9989f03ab41dd13f0165790b423808ba17664fc73214 ./bootstrap-demo.sh`.
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.2.0/docs/getting-started.md)
  and review the [v1.2.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.2.0).
- **Alloy:** add `ferrum-alloy = "1.3"` from [crates.io](https://crates.io/crates/ferrum-alloy/1.3.0) (or depend on
  tag [`v1.3.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.3.0)) and follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.3.0/docs/getting-started.md).
  Read the [upgrade notes](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.3.0/docs/releases/v1.3.0.md#upgrade-notes) when you come from 1.2.
- **Anvil:** download desktop or CLI packages (35 verified desktop/CLI/SBOM/updater assets, commit
  `b311d7976684f351799447f6552bf588c08de5e4`) from the
  [`anvil-v1.2.0` release](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.2.0), follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.2.0/README.md), and review the
  [1.2.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.2.0/docs/upgrade-guide.md#120).
- **GitForgeOps:** pull `ferrumedge/ferrum-edge-git-forge-ops:v1.2.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge-git-forge-ops:v1.2.0`, multi-arch digest
  `sha256:5bfda57f79623f1082bae2de8c0997c584a86df11b377ee882b0c00dd31321d4`, commit
  `0ff7aad349c973384d09efdc192208bc331076d9`) from the
  [v1.2.0 release](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.2.0) and follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.2.0/docs/quickstart.md).
- **Migration:** run `pip install ferrum-migration` via
  [PyPI](https://pypi.org/project/ferrum-migration/1.2.0/) or download the wheel/sdist (with
  `SHA256SUMS`, commit `f57bc904e91849d95868115fb7c2859df0e34e2b`) from the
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
