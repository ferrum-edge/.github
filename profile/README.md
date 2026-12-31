# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install)

### Projects & Ferrum Edge 1.x compatibility matrix

| Project | What it is | Current release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.7.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.7.0) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Commit `4b510626` |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.7.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.7.0) | Published (SSH-signed tag `f452b592` → `bdc4689f`) | Edge `v1.7.0`; every companion except Migration vendors [`contracts-edge-1.6.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.6.0) |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.6.0`](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.6.0) | Published (multi-arch Docker Hub/GHCR images, commit `d1d9a651`, digest `sha256:956b4758726fec5ba00a5ea947b5ce7343683bfffe2f877b17cdbbb113522d24`) | Edge `v1.6.0` + `contracts-edge-1.6.0` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.6.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.6.0) | Published (tagged source build, commit `b055ae5a`) | Edge `v1.6.0` + `contracts-edge-1.6.0` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.6.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.6.0) | Published ([crates.io](https://crates.io/crates/ferrum-alloy/1.6.0) + Git tag, SBOM, commit `e3ee933d`) | Edge `v1.6.0` (also supports `v1.5.0`) + `contracts-edge-1.6.0` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.6.0`](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.6.0) (`1.6.0`) | Published (35 verified desktop/CLI/SBOM/updater assets + [crates.io](https://crates.io/crates/ferrum-anvil-cli/1.6.0), commit `d3ee7411`) | Edge `v1.6.0` + `contracts-edge-1.6.0` + Alloy `v1.0.0` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.6.0`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.6.0) | Published (multi-arch Docker Hub/GHCR images + [crates.io](https://crates.io/crates/gitforgeops/1.6.0), commit `a102deed`, digest `sha256:c51a91d27a6a1198c2300fd178c6e88ec80871d0661cee61de28492699e24f83`) | Edge `v1.6.0` + `contracts-edge-1.6.0` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, Istio ingress, and (with documented limits) Tyk configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.6.0`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.6.0) | Published ([PyPI](https://pypi.org/project/ferrum-migration/1.6.0/) & GitHub Releases, commit `c8e05502`) | Edge `v1.6.0` |

The gateway and the contracts are published as 1.7.0, and the companions as 1.6.0. **If a route uses `ai_semantic_firewall` or `ai_semantic_cache`, upgrade
the gateway to [`v1.7.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.7.0)**: it fixes a security problem in these two plugins
([GHSA-7qw3-mh9h-85g8](https://github.com/ferrum-edge/ferrum-edge/security/advisories/GHSA-7qw3-mh9h-85g8)). `v1.7.0` was published on
2026-12-31 (commit `4b510626b22ca87b3625f7d3db5a550a617899a8`, multi-arch Docker Hub/GHCR image digest
`sha256:e64576587891c0a674c8c998f2ad932443ecb86c7e76eb40bafa4fdc15c2da69`, with `v1.7.0-ebpf` and `v1.7.0-ebpf-tools` variants).

The companions, which are every project above except the gateway and the contracts, are qualified on Ferrum Edge
[`v1.6.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.6.0) (2026-12-30, commit
`2c97e5870c91b6bef1e553496b6722a6fdb5f832`, image digest
`sha256:ee8f41fba300e079d6955a0a88442904db18722513c74c68d3636b6e3099e076`) and, where applicable, the SSH-signed
[`contracts-edge-1.6.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.6.0)
contract release (tag `93ada44d275bd689083e06132b649b6a29be878a` → commit
`844e283df52724a5ca98255224d44b702e5bc9ac`). The checks of every companion also pass on Edge `v1.7.0`, so none of them needs an update for it.
Alloy also supports Edge `v1.5.0`. Check each project's compatibility record and release notes before pairing it with a different gateway version.

Ferrum Edge 1.7.0 changes only AI plugins. They read more of a request and an answer, so your rules can match text that 1.6.0 let through,
and `ai_tool_governor` now also governs the custom tools of the OpenAI Responses API. There are no new `FERRUM_*` settings. Edge 1.7.0 uses a
1.6.0 or 1.5.0 database as it is; when you come from 1.4 or an earlier release, the migration of 1.5 applies, so back up the database first.
Control planes, data planes and mesh peers must run the same Ferrum Edge version, so upgrade them together; see
[Upgrading to 1.7.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.7.0/docs/upgrade_guide.md#upgrading-to-170). When you come from 1.5 or an earlier release, also check your
configuration first, because releases from 1.6 on refuse more settings: see
[Upgrading to 1.6.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.7.0/docs/upgrade_guide.md#upgrading-to-160).

Three other projects need more than a new version when you go from 1.5 to 1.6:

- **Ferrum Nexus 1.6.0 migrates its database.** The new server does not start on an existing database until its migrate command has run,
  and 1.5.0 refuses the migrated database. Back up Nexus and Edge together first: without that backup there is no way back.
- **Ferrum Migration 1.6.0 ends with exit code 4 for many inputs that 1.5.0 converted with exit code 0.** The report now has an error where
  Ferrum Edge does not enforce a setting of the source. A CI pipeline can stay on `ferrum-migration==1.5.0` until you have reviewed them.
- **GitForgeOps template copies from 1.5.0 or older need two pull requests** to get to 1.6.0: first the new checker, then the rest.

The numbers 1.3 and 1.2.1 exist only for some projects: Foundry, Nexus, Anvil, GitForgeOps and Migration went from 1.2.0 to 1.4.0.
In a Ferrum Anvil gateway profile, choose 1.6.0 for a gateway on Edge `v1.7.0` or `v1.6.0`, 1.5.0 for one on `v1.5.0`, 1.4.0 for one on `v1.4.0` or
`v1.3.0`, and 1.2.0 for one on `v1.2.1`.

### Deployment and distribution

These repositories ship and install the Ferrum suite. They are not part of the release family above.

| Project | What it is | Status |
| --- | --- | --- |
| [ferrum-bastion](https://github.com/ferrum-edge/ferrum-bastion) | CLI that deploys the Ferrum product suite with Docker Compose, Helm, Ansible, or OpenTofu/Terraform from one `ferrum-stack.yaml`, pinned to a catalog of suite releases (current suite `2026.12.3` pins the 1.6.0 releases, so its gateway still has the security problem that Edge 1.7.0 fixes). | Published ([`v1.6.0`](https://github.com/ferrum-edge/ferrum-bastion/releases/tag/v1.6.0): programs for Linux and macOS, commit `3f3d37fa`). Docker Compose, Kubernetes and Linux hosts are partly tested; AWS, Azure and Google Cloud are experimental and were never applied by the project |
| [homebrew-tap](https://github.com/ferrum-edge/homebrew-tap) | Homebrew tap for macOS and Linux: `ferrum-edge`, `ferrum-anvil-cli`, `ferrum-migration`, `ferrum-gitforgeops`, and `ferrum-anvil-desktop`. | Available (`brew install ferrum-edge/tap/<formula>`) |

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.7.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.7.0`) from the
  [v1.7.0 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.7.0) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.7.0/README.md).
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.6.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.6.0), which every
  companion except Migration vendors, or at [`contracts-edge-1.7.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.7.0) for the newest gateway.
- **Foundry:** pull `ferrumedge/ferrum-foundry:v1.6.0` (or
  `ghcr.io/ferrum-edge/ferrum-foundry:v1.6.0`, multi-arch digest
  `sha256:956b4758726fec5ba00a5ea947b5ce7343683bfffe2f877b17cdbbb113522d24`, commit
  `d1d9a6510c91c2632b914c48e2778eee5e2da8c2`) from the
  [v1.6.0 release](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.6.0)
  ([release workflow run](https://github.com/ferrum-edge/ferrum-foundry/actions/runs/52725718244)),
  and review the
  [v1.6.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.6.0/docs/release-notes/v1.6.0.md)
  and [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.6.0/docs/getting-started.md).
  The copies inside the `v1.6.0` tag were written before publication, and the starter in a `v1.6.0` checkout still
  defaults to the v1.5.0 image, so there run
  `FOUNDRY_IMAGE=ferrumedge/ferrum-foundry@sha256:956b4758726fec5ba00a5ea947b5ce7343683bfffe2f877b17cdbbb113522d24 ./bootstrap-demo.sh`.
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.6.0/docs/getting-started.md)
  and review the [v1.6.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.6.0). An existing installation
  needs a backup and the migrate command before the new server starts: see
  [Upgrading to Edge v1.6.0](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.6.0/docs/operations.md#upgrading-to-edge-v160).
- **Alloy:** add `ferrum-alloy = "1.6"` from [crates.io](https://crates.io/crates/ferrum-alloy/1.6.0) (or depend on
  tag [`v1.6.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.6.0)) and follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.6.0/docs/getting-started.md).
  Read the [upgrade notes](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.6.0/docs/releases/v1.6.0.md#upgrade-notes) when you come from 1.5.
- **Anvil:** download desktop or CLI packages (35 verified desktop/CLI/SBOM/updater assets, commit
  `d3ee7411fde8430e065e4659f7830ed160a46dc4`) from the
  [`anvil-v1.6.0` release](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.6.0), follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.6.0/README.md), and review the
  [1.6.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.6.0/docs/upgrade-guide.md#160). From 1.5.0 on, release files have
  signed [build provenance](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.6.0/SECURITY.md#release-integrity).
- **GitForgeOps:** pull `ferrumedge/ferrum-edge-git-forge-ops:v1.6.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge-git-forge-ops:v1.6.0`, multi-arch digest
  `sha256:c51a91d27a6a1198c2300fd178c6e88ec80871d0661cee61de28492699e24f83`, commit
  `a102deedb8070a875ca370fce08aa7913da7e2fe`) from the
  [v1.6.0 release](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.6.0) and follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.6.0/docs/quickstart.md). To update a copy of the template, see
  [template updates](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.6.0/docs/template-updates.md#when-the-supply-chain-check-refuses-the-update).
- **Migration:** run `pip install ferrum-migration` via
  [PyPI](https://pypi.org/project/ferrum-migration/1.6.0/) or download the wheel/sdist (with
  `SHA256SUMS`, commit `c8e055029f2039feb5ded97f72843b392574e732`) from the
  [v1.6.0 release](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.6.0), then follow
  the [ferrum-migration README](https://github.com/ferrum-edge/ferrum-migration/blob/v1.6.0/README.md). Tyk Gateway is a source from
  1.5.0 on, with [documented limits](https://github.com/ferrum-edge/ferrum-migration/blob/v1.6.0/README.md#limitations-read-before-serving-any-traffic).
- **Homebrew:** run `brew install ferrum-edge/tap/ferrum-edge` (or `ferrum-anvil-cli`, `ferrum-migration`,
  `ferrum-gitforgeops`, `ferrum-anvil-desktop`); see the
  [homebrew-tap README](https://github.com/ferrum-edge/homebrew-tap/blob/main/README.md) for supported platforms
  and tap trust.
- **Bastion:** download, verify and install the [v1.6.0 release](https://github.com/ferrum-edge/ferrum-bastion/releases/tag/v1.6.0) as the
  [installation guide](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.6.0/docs/guides/installation.md) describes, and follow the
  [Bastion README](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.6.0/README.md); its
  [status document](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.6.0/docs/STATUS.md) lists what has been
  exercised. Bastion offers only the suite upgrades that the project has rehearsed (see the
  [upgrade guide](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.6.0/docs/guides/upgrading.md)), and only the newest release gets fixes.

### License

These projects are copyright Ferrum Edge LLC and source-available under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Commercial use requires a separate license from Ferrum Edge LLC; see each repository's license files.

### Contributing

Report bugs and request features in the relevant repository's issues. To contribute code, read
[CONTRIBUTING.md](https://github.com/ferrum-edge/ferrum-edge/blob/main/CONTRIBUTING.md) in
ferrum-edge first.
