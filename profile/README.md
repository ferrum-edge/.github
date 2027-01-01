# Ferrum Edge

Ferrum Edge is an edge proxy written in Rust. One binary serves as a reverse proxy, API gateway,
AI gateway, and service mesh data plane. It supports HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC,
and raw TCP/UDP, and runs as a single node or as a control plane with data planes.

Website: [ferrumedge.com](https://ferrumedge.com) · [Install guides](https://ferrumedge.com/install)

### Projects & Ferrum Edge 1.x compatibility matrix

| Project | What it is | Current release | Status | Pinned compatibility |
| --- | --- | --- | --- | --- |
| [ferrum-edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway: proxy, API gateway, AI gateway, and mesh. | [`v1.7.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.7.0) | Published (binaries + multi-arch Docker Hub/GHCR images, `-ebpf`, `-ebpf-tools`) | Commit `4b510626` |
| [ferrum-contracts](https://github.com/ferrum-edge/ferrum-contracts) | Versioned cross-product wire contracts: schemas, vocabularies, and conformance fixtures. | [`contracts-edge-1.7.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.7.0) | Published (SSH-signed tag `f452b592` → `bdc4689f`) | Edge `v1.7.0`; every companion except Migration vendors it |
| [ferrum-foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for a Ferrum Edge gateway. | [`v1.7.0`](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.7.0) | Published (multi-arch Docker Hub/GHCR images, commit `0f57d2e9`, digest `sha256:331cf91b705cbb074ecb06a919648afa69eae714abc57286afa641e17461ba04`) | Edge `v1.7.0` + `contracts-edge-1.7.0` |
| [ferrum-nexus](https://github.com/ferrum-edge/ferrum-nexus) | Portal for discovering, publishing, securing, and enabling APIs served through Ferrum Edge. | [`v1.7.0`](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.7.0) | Published (tagged source build, commit `820015a5`) | Edge `v1.7.0` + `contracts-edge-1.7.0` |
| [ferrum-alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for Rust API services on Axum, built to run behind Ferrum Edge. | [`v1.7.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.7.0) | Published ([crates.io](https://crates.io/crates/ferrum-alloy/1.7.0) + Git tag, SBOM, commit `82ecc460`) | Edge `v1.7.0` (also supports `v1.6.0`) + `contracts-edge-1.7.0` |
| [ferrum-anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client. | [`anvil-v1.7.0`](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.7.0) (`1.7.0`) | Published (35 verified desktop/CLI/SBOM/updater assets + [crates.io](https://crates.io/crates/ferrum-anvil-cli/1.7.0), commit `d8137cf0`) | Edge `v1.7.0` + `contracts-edge-1.7.0` + Alloy `v1.0.0` |
| [ferrum-edge-git-forge-ops](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | GitOps workflow for managing Ferrum Edge configuration through pull requests. | [`v1.7.0`](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.7.0) | Published (multi-arch Docker Hub/GHCR images + [crates.io](https://crates.io/crates/gitforgeops/1.7.0), commit `93240bf4`, digest `sha256:cefa22add2cf10b8cb77ca8245c3ec8de2f648872ab1dd4ebe2cd6f216a56584`) | Edge `v1.7.0` + `contracts-edge-1.7.0` |
| [ferrum-migration](https://github.com/ferrum-edge/ferrum-migration) | Offline CLI that converts Kong, NGINX, Traefik, Envoy, Istio ingress, and (with documented limits) Tyk configuration into Ferrum Edge resources, settings, and a migration report; anything it cannot reproduce safely is refused or reported. | [`v1.7.1`](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.7.1) | Published ([PyPI](https://pypi.org/project/ferrum-migration/1.7.1/) & GitHub Releases, commit `a45a9852`) | Edge `v1.7.0` |

Every project above is published as 1.7.0, and ferrum-migration also has the patch release 1.7.1; the companions
are all of them except the gateway and the contracts. **If a route uses
`ai_semantic_firewall` or `ai_semantic_cache`, upgrade the gateway to [`v1.7.0`](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.7.0)**:
it fixes a security problem in these two plugins
([GHSA-7qw3-mh9h-85g8](https://github.com/ferrum-edge/ferrum-edge/security/advisories/GHSA-7qw3-mh9h-85g8)).

The companions are qualified on Ferrum Edge `v1.7.0` (2026-12-31, commit `4b510626b22ca87b3625f7d3db5a550a617899a8`, multi-arch Docker Hub/GHCR
image digest `sha256:e64576587891c0a674c8c998f2ad932443ecb86c7e76eb40bafa4fdc15c2da69`, with `v1.7.0-ebpf` and `v1.7.0-ebpf-tools` variants)
and, where applicable, the SSH-signed
[`contracts-edge-1.7.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.7.0)
contract release (tag `f452b5924887682f7b785e323c50ad77a67049a3` → commit
`bdc4689f733ce70b4fcd4c60344712774216f67e`). Alloy also supports Edge `v1.6.0`; `v1.5.0` is no longer supported. Check each project's
compatibility record and release notes before pairing it with a different gateway version.

Ferrum Edge 1.7.0 changes only AI plugins. They read more of a request and an answer, so your rules can match text that 1.6.0 let through,
and `ai_tool_governor` now also governs the custom tools of the OpenAI Responses API. There are no new `FERRUM_*` settings. Edge 1.7.0 uses a
1.6.0 or 1.5.0 database as it is; when you come from 1.4 or an earlier release, the migration of 1.5 applies, so back up the database first.
Control planes, data planes and mesh peers must run the same Ferrum Edge version, so upgrade them together; see
[Upgrading to 1.7.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.7.0/docs/upgrade_guide.md#upgrading-to-170). When you come from 1.5 or an earlier release, also check your
configuration first, because releases from 1.6 on refuse more settings: see
[Upgrading to 1.6.0](https://github.com/ferrum-edge/ferrum-edge/blob/v1.7.0/docs/upgrade_guide.md#upgrading-to-160).

Some companions need more than a new version when you go from 1.6 to 1.7:

- **Ferrum Nexus 1.7.0 stops sending an email after five attempts.** If no outcome is recorded for the last one, the email is `failed`, and an
  operator must re-queue it by hand. There is no database migration from 1.6.0.
- **Ferrum Migration 1.7.0 refuses or reports settings that 1.6.0 lost without a word.** Some inputs now end with exit code 4, for example an
  NGINX file that includes its sites from other files. If the converter cannot tell whether an NGINX route passes WebSocket upgrades, the route
  now answers them with 403, and only a warning in the report says so. A CI pipeline can stay on `ferrum-migration==1.6.0` until you have
  read the report. For Kong, use 1.7.1: older releases read some switches wrongly if the value is not a plain `true` or `false`, for
  example `credentials: "false"` in `cors`, `strip_path: 0` or a decK placeholder. 1.7.1 refuses the affected routes (exit code 4). Write
  such values as `true` or `false`, or let decK fill in its placeholders with `deck file render kong.yaml --populate-env-vars -o rendered.yaml`,
  and convert the corrected file again. The [changelog](https://github.com/ferrum-edge/ferrum-migration/blob/v1.7.1/CHANGELOG.md) lists the affected settings.
- **GitForgeOps template copies from 1.6.0 or older need two pull requests**: first the new dependency audit policy, then the rest. From 1.5.0 or
  older, the first one also takes the new supply-chain checker.
- **Ferrum Alloy 1.7.0 refuses a diagnostics request** if your authorizer needs more than 5 seconds for its answer.
- **Ferrum Bastion 1.7.0 needs a new lock** for every stack, also when the stack stays on its suite.

When you come from 1.5 or an earlier release, also read
[what the other products needed in 1.6](https://ferrumedge.com/releases#upgrade-products-160): Nexus 1.6.0 migrated its database.

The numbers 1.3 and 1.2.1 exist only for some projects: Foundry, Nexus, Anvil, GitForgeOps and Migration went from 1.2.0 to 1.4.0.
In a Ferrum Anvil gateway profile, choose the release that the gateway runs. For a gateway on `v1.3.0` choose 1.4.0, and for one on `v1.2.1` choose 1.2.0.

### Deployment and distribution

These repositories ship and install the Ferrum suite. They are not part of the release family above.

| Project | What it is | Status |
| --- | --- | --- |
| [ferrum-bastion](https://github.com/ferrum-edge/ferrum-bastion) | CLI that deploys the Ferrum product suite with Docker Compose, Helm, Ansible, or OpenTofu/Terraform from one `ferrum-stack.yaml`, pinned to a catalog of suite releases (current suite `2027.01.0` pins the 1.7.0 releases). A stack on suite `2026.12.3` can move to it without a database migration. | Published ([`v1.7.0`](https://github.com/ferrum-edge/ferrum-bastion/releases/tag/v1.7.0): programs for Linux and macOS, commit `d430df87`). Docker Compose, Kubernetes and Linux hosts are partly tested; AWS, Azure and Google Cloud are experimental and were never applied by the project |
| [homebrew-tap](https://github.com/ferrum-edge/homebrew-tap) | Homebrew tap for macOS and Linux: `ferrum-edge`, `ferrum-anvil-cli`, `ferrum-migration`, `ferrum-gitforgeops`, and `ferrum-anvil-desktop`. | Available (`brew install ferrum-edge/tap/<formula>`) |

### Get started

- **Gateway:** download a binary or pull `ferrumedge/ferrum-edge:v1.7.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge:v1.7.0`) from the
  [v1.7.0 release](https://github.com/ferrum-edge/ferrum-edge/releases/tag/v1.7.0) (checksums included), then follow the
  [ferrum-edge README](https://github.com/ferrum-edge/ferrum-edge/blob/v1.7.0/README.md).
- **Contracts:** inspect the pinned wire schemas, vocabularies, and conformance fixtures at
  [`contracts-edge-1.7.0`](https://github.com/ferrum-edge/ferrum-contracts/releases/tag/contracts-edge-1.7.0).
- **Foundry:** pull `ferrumedge/ferrum-foundry:v1.7.0` (or
  `ghcr.io/ferrum-edge/ferrum-foundry:v1.7.0`, multi-arch digest
  `sha256:331cf91b705cbb074ecb06a919648afa69eae714abc57286afa641e17461ba04`, commit
  `0f57d2e9a2f927803e4ee0bcd5598982f55fa8f1`) from the
  [v1.7.0 release](https://github.com/ferrum-edge/ferrum-foundry/releases/tag/v1.7.0)
  ([release workflow run](https://github.com/ferrum-edge/ferrum-foundry/actions/runs/53045654328)),
  and review the
  [v1.7.0 release notes](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.7.0/docs/release-notes/v1.7.0.md)
  and [getting-started guide](https://github.com/ferrum-edge/ferrum-foundry/blob/v1.7.0/docs/getting-started.md).
  The copies inside the `v1.7.0` tag were written before publication, and the starter in a `v1.7.0` checkout still
  defaults to the v1.6.0 image, so there run
  `FOUNDRY_IMAGE=ferrumedge/ferrum-foundry@sha256:331cf91b705cbb074ecb06a919648afa69eae714abc57286afa641e17461ba04 ./bootstrap-demo.sh`.
- **Nexus:** follow the
  [getting-started walkthrough](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.7.0/docs/getting-started.md)
  and review the [v1.7.0 release notes](https://github.com/ferrum-edge/ferrum-nexus/releases/tag/v1.7.0). Back up an existing installation
  first; when you come from 1.5.0 or older, it also needs the migrate command before the new server starts: see
  [Upgrading to Edge v1.7.0](https://github.com/ferrum-edge/ferrum-nexus/blob/v1.7.0/docs/operations.md#upgrading-to-edge-v170).
- **Alloy:** add `ferrum-alloy = "1.7"` from [crates.io](https://crates.io/crates/ferrum-alloy/1.7.0) (or depend on
  tag [`v1.7.0`](https://github.com/ferrum-edge/ferrum-alloy/releases/tag/v1.7.0)) and follow the
  [getting-started guide](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.7.0/docs/getting-started.md).
  Read the [upgrade notes](https://github.com/ferrum-edge/ferrum-alloy/blob/v1.7.0/docs/releases/v1.7.0.md#upgrade-notes) when you come from 1.6 or older.
- **Anvil:** download desktop or CLI packages (35 verified desktop/CLI/SBOM/updater assets, commit
  `d8137cf0b80e1b9a4a257de8ffb30185a74524ad`) from the
  [`anvil-v1.7.0` release](https://github.com/ferrum-edge/ferrum-anvil/releases/tag/anvil-v1.7.0), follow the
  [Anvil README](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.7.0/README.md), and review the
  [1.7.0 upgrade guide](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.7.0/docs/upgrade-guide.md#170). From 1.5.0 on, release files have
  signed [build provenance](https://github.com/ferrum-edge/ferrum-anvil/blob/anvil-v1.7.0/SECURITY.md#release-integrity).
- **GitForgeOps:** pull `ferrumedge/ferrum-edge-git-forge-ops:v1.7.0` (or
  `ghcr.io/ferrum-edge/ferrum-edge-git-forge-ops:v1.7.0`, multi-arch digest
  `sha256:cefa22add2cf10b8cb77ca8245c3ec8de2f648872ab1dd4ebe2cd6f216a56584`, commit
  `93240bf4239da0b1ea4fc7a404f34948dd6af1d1`) from the
  [v1.7.0 release](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/releases/tag/v1.7.0) and follow the
  [Quickstart](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.7.0/docs/quickstart.md). To update a copy of the template, see
  [template updates](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops/blob/v1.7.0/docs/template-updates.md#when-the-dependency-audit-refuses-the-update).
- **Migration:** run `pip install ferrum-migration==1.7.1` via
  [PyPI](https://pypi.org/project/ferrum-migration/1.7.1/) or download the wheel/sdist (with
  `SHA256SUMS`, commit `a45a98521b99d15ae6491b18dca1edb1a62f0ba3`) from the
  [v1.7.1 release](https://github.com/ferrum-edge/ferrum-migration/releases/tag/v1.7.1), then follow
  the [ferrum-migration README](https://github.com/ferrum-edge/ferrum-migration/blob/v1.7.1/README.md). Tyk Gateway is a source from
  1.5.0 on, with [documented limits](https://github.com/ferrum-edge/ferrum-migration/blob/v1.7.1/README.md#limitations-read-before-serving-any-traffic).
- **Homebrew:** run `brew install ferrum-edge/tap/ferrum-edge` (or `ferrum-anvil-cli`, `ferrum-migration`,
  `ferrum-gitforgeops`, `ferrum-anvil-desktop`); see the
  [homebrew-tap README](https://github.com/ferrum-edge/homebrew-tap/blob/main/README.md) for supported platforms
  and tap trust.
- **Bastion:** download, verify and install the [v1.7.0 release](https://github.com/ferrum-edge/ferrum-bastion/releases/tag/v1.7.0) as the
  [installation guide](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.7.0/docs/guides/installation.md) describes, and follow the
  [Bastion README](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.7.0/README.md); its
  [status document](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.7.0/docs/STATUS.md) lists what has been
  exercised. Bastion offers only the suite upgrades that the project has rehearsed (see the
  [upgrade guide](https://github.com/ferrum-edge/ferrum-bastion/blob/v1.7.0/docs/guides/upgrading.md)), and only the newest release gets fixes.

### License

These projects are copyright Ferrum Edge LLC and source-available under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Commercial use requires a separate license from Ferrum Edge LLC; see each repository's license files.

### Contributing

Report bugs and request features in the relevant repository's issues. To contribute code, read
[CONTRIBUTING.md](https://github.com/ferrum-edge/ferrum-edge/blob/main/CONTRIBUTING.md) in
ferrum-edge first.
