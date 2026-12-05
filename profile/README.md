# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install) · [Release overview](https://ferrumedge.com/releases)

### Projects & Ferrum Edge v1.0 compatibility matrix

| Project | What it is | v1.0 release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.0.1`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.0.1) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Baseline (`a2974b9f`) |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.0.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.0.1) | Published (SSH-signed tag `a834ad82` → `fe3d0661`) | Edge `v1.0.1` |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.0.0`](https://github.com/ferrum-edge/ferrum-foundry/tree/v1.0.0) | Tagged on `main` (19/19 pre-publication gates passed; [release](https://github.com/ferrum-edge/ferrum-foundry/releases) awaiting owner approval) | Edge `v1.0.1` + `contracts-edge-1.0.1` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.0.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.0.0) | Published (tagged source build) | Edge `v1.0.1` + `contracts-edge-1.0.1` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.0.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.0.0) | Published (Git tag only; not on crates.io) | Edge `v1.0.1` + `contracts-edge-1.0.1` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.0.0`](https://github.com/ferrum-edge/ferrum-anvil/tree/anvil-v1.0.0) (`1.0.0`) | Tagged on `main` (preflight passed; [release](https://github.com/ferrum-edge/ferrum-anvil/releases) awaiting owner approval) | Edge `v1.0.1` + `contracts-edge-1.0.1` + Alloy `v1.0.0` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.0.0` on `main`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/commit/5956cdcd235567c496a42dc13f349989e7ff5152) | Landed on `main` (ready for [#266](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/issues/266) human lifecycle acceptance and `v1.0.0` tag publication) | Edge `v1.0.1` + `contracts-edge-1.0.1` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, and Istio ingress configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.0.0`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.0.0) | Published | Edge `v1.0.1` |

Every project in the **Ferrum Edge v1.0** family pins published Ferrum Edge
[`v1.0.1`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.0.1) (commit
`a2974b9f1594de32fec3722612f899946486a8ab`, multi-arch Docker Hub/GHCR image digest
`sha256:c86003cf66cf4906e9c9753f6570525c9b5a477b32eeebdf313a1821e9bce631`, with `v1.0.1-ebpf` and
`v1.0.1-ebpf-tools` variants) and, where applicable, the SSH-signed
[`contracts-edge-1.0.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.0.1)
contract baseline (tag `a834ad82cc4c5e987eba122f542e9d3aee90d1b8` → commit
`fe3d0661d5262fb920fe44c481b73f1bd1c5df7d`). Check each project's compatibility record and release
notes before pairing it with a different gateway version.

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.0.1` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.0.1`) from the
  [v1.0.1 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.0.1) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.0.1/README.md).
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.0.1`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.0.1).
- **Foundry:** read the
  [v1.0.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.0.0/docs/release-notes/v1.0.0.md),
  [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.0.0/docs/getting-started.md), and
  [compatibility record](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.0.0/docs/compatibility.json) before deploying,
  and check the [Releases page](https://github.com/ferrum-edge/ferrum-foundry/releases) once `v1.0.0` publication is approved.
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.0.0/docs/getting-started.md)
  and review the [v1.0.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.0.0).
- **Alloy:** follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.0.0/docs/getting-started.md) and depend on
  tag [`v1.0.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.0.0).
- **Anvil:** follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.0.0/README.md), review the
  [1.0.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.0.0/docs/upgrade-guide.md#100), and check the
  [Releases page](https://github.com/ferrum-edge/ferrum-anvil/releases) once `anvil-v1.0.0` publication is approved.
- **GitForgeOps:** follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/main/docs/quickstart.md) and track `v1.0.0`
  acceptance in [ferrum-edge-git-forge-ops#266](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/issues/266).
- **Migration:** install from the
  [v1.0.0 release](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.0.0) and follow the
  [ferrum-migration README](https://github.com/ferrum-edge/ferrum-migration/blob/v1.0.0/README.md).

### License

These projects are copyright Ferrum Edge LLC and source-available under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Commercial use requires a separate license from Ferrum Edge LLC; see each repository's license files.

### Contributing

Report bugs and request features in the relevant repository's issues. To contribute code, read
[CONTRIBUTING.md](https://github.com/ferrum-edge/ferrum-edge/blob/main/CONTRIBUTING.md) in
ferrum-edge first.
