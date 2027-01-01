# Ferrum Edge

An edge proxy written in Rust. One binary is your reverse proxy, API gateway, AI gateway, and service mesh
data plane, for HTTP/1.1, HTTP/2, HTTP/3, WebSocket, gRPC, and raw TCP/UDP.

```sh
brew install ferrum-edge/tap/ferrum-edge
```

[Website](https://ferrumedge.com) · [Install](https://ferrumedge.com/install) · [Releases, compatibility and upgrades](https://ferrumedge.com/releases)

> **Security:** if you use `ai_semantic_firewall` or `ai_semantic_cache`, upgrade the gateway to v1.7.0 or later
> ([GHSA-7qw3-mh9h-85g8](https://github.com/ferrum-edge/ferrum-edge/security/advisories/GHSA-7qw3-mh9h-85g8)).

### Projects

| Project | What it does |
| --- | --- |
| [Edge](https://github.com/ferrum-edge/ferrum-edge) | The gateway |
| [Foundry](https://github.com/ferrum-edge/ferrum-foundry) | Admin panel for the gateway |
| [Nexus](https://github.com/ferrum-edge/ferrum-nexus) | Developer portal for publishing and discovering APIs |
| [Alloy](https://github.com/ferrum-edge/ferrum-alloy) | Toolkit for building Rust API services on Axum (Apache 2.0 after 1.7.0) |
| [Anvil](https://github.com/ferrum-edge/ferrum-anvil) | Desktop and command-line API testing client (Apache 2.0 after 1.7.0) |
| [GitForgeOps](https://github.com/ferrum-edge/ferrum-edge-git-forge-ops) | Manage gateway configuration through pull requests |
| [Migration](https://github.com/ferrum-edge/ferrum-migration) | Convert Kong, NGINX, Traefik, Envoy, Istio ingress, or Tyk configuration |
| [Bastion](https://github.com/ferrum-edge/ferrum-bastion) | Deploy the suite with Compose, Helm, Ansible, or OpenTofu/Terraform (cloud targets are experimental) |
| [Contracts](https://github.com/ferrum-edge/ferrum-contracts) | Shared schemas and conformance fixtures |
| [Homebrew tap](https://github.com/ferrum-edge/homebrew-tap) | Formulas for macOS and Linux |

### License

- **Alloy and Anvil** are open source under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), free for
  commercial use. This applies to `main` and every release after 1.7.0; 1.7.0 and earlier stay under the PolyForm terms
  below.
- **Every other project** is source-available under the
  [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Commercial use requires a
  separate license from Ferrum Edge LLC.

### Contributing

Open issues in the relevant repository. Before contributing code, read
[CONTRIBUTING.md](https://github.com/ferrum-edge/ferrum-edge/blob/main/CONTRIBUTING.md).
