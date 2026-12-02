# Knotio Project Overview

> **Knotio** is a unified AI Gateway, renamed from PathWeave.
>
> Repository: `https://github.com/Knotio/knotio.git`
>
> Language: [简体中文](README.md) · [English](README.en.md)

---

## 1. Positioning

Knotio is a unified AI Gateway whose core is the "**Bridge**" and the "**Adaptive Algorithm**":

- **Bridge**: a unified bridging layer between multi-protocol entry points (OpenAI Chat
  Completions / Responses / Anthropic Messages / Gemini) and multiple upstream LLM providers.
- **Adaptive Algorithm**: the `auto` model is scheduled by the `priority / weighted /
  round-robin / quota-weighted` strategies, dynamically selecting the best upstream using
  health and quota feedback.
- **WASM Plugins**: the way the bridge is extended. One plugin can register multiple upstream
  providers and handle login, protocol parsing and data transformation.
- **Delivery**: a single application; release embeds the WEB UI, and all configuration is done
  through the WEB interface. Target platforms: Windows / Linux / macOS.

---

## 2. Core Capabilities

1. **Four-protocol bridging**: OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemini `generateContent`.
2. **Adaptive routing**: four scheduling strategies + health/quota feedback + cooldown degradation + model prefix rewriting.
3. **WASM plugins**: auto-scan/hot-registration, multi-upstream providers, macro-generated schema, unified storage/network/IO, Extism host.
4. **Zero-copy serialization**: rkyv for cross-boundary data and WEB UI frames, with an explicitly defined WS frame protocol.
5. **Self-update and plugin update**: ed25519 signature verification for the main binary; SHA256 integrity check for plugins (third-party plugins are unsigned).
6. **Cross-platform tray**: `ldtray` loads the platform library at runtime and degrades to headless without a GUI environment.
7. **Single app + WEB config**: release embeds static files; dev/debug reads from disk with hot reload.

---

## 3. Architecture Overview

```mermaid
flowchart TB
    subgraph ingress["Ingress protocol entry layer (no framework coupling)"]
        I1[chat_completions]
        I2[responses]
        I3[anthropic]
        I4[gemini]
    end
    subgraph service["Service core layer (abstracts common capabilities)"]
        S1[RoutingDecisionEngine]
        S2[Multi-factor Scorer]
        S3[QualityTracker / RoutingEvent]
        S4[Session affinity + conversation cache]
        S5[catalog / bootstrap / chat]
    end
    subgraph runtime["Runtime"]
        P1[Plugin Host Extism]
        P2[Upstream Proxy reqwest+rustls]
        P3[WASM plugin guest]
    end
    subgraph infra["Infrastructure (three stores, non-overlapping responsibilities)"]
        D1[(SQLite structured source of truth)]
        D2[(SurrealKV hot-state cache)]
        D3[(LanceDB vector memory)]
        D4[(Vault AES-GCM)]
    end

    ingress -->|Canonical model| service
    service --> P1
    service --> P2
    P1 <-->|rkyv across boundary| P3
    service --> D1
    service --> D2
    service -.async write.-> D3
    service --> D4
```

**Core invariant**: every protocol entry point first normalizes the request into
`CanonicalRequest`; scheduling and execution happen entirely on the Canonical abstraction and are
then mapped back into the protocol-specific events. **Adding a protocol or scheduling strategy
does not touch the core pipeline.**

---

## 4. Crate Structure

```
crates/
  common/
    abi           # ABI v1 contract (the only host/guest boundary, rkyv)
    core          # core config types and adaptive-algorithm types
    api           # the only source of the WEB UI interaction contract (frame protocol/error codes)
    api-wasm      # wasm-bindgen bridge for common/api (browser side)
    i18n          # internationalization (host side)
    plugin-sdk    # guest plugin SDK (Extism PDK)
    plugin-macros # procedural macros (ConfigSchema / plugin_manifest)
    resources     # built-in resources
  server/
    daemon        # main service (HTTP face / admin WS / protocols / router / updater / plugin_store)
    ingress       # protocol entry points (chat_completions / responses / anthropic / gemini)
    plugin-host   # Extism host (host_functions / browser / auto-scan)
    service       # core service (routing_decision / scoring / quality / routing_events / session / cache / catalog / bootstrap / chat)
    runtime       # provider runtime
    store         # storage layer (SQLite source of truth / SurrealKV hot state / LanceDB vector memory)
    tray          # cross-platform tray (ldtray)
    ffi-win-acl   # Windows owner-only ACL FFI (libloading)
  app/
    ui            # WEB config frontend (TypeScript SPA + build artifacts)
  plugins/
    trae          # reference plugin (can register multiple upstream providers)
  tools/
    sign          # self-update artifact signing (ed25519)
    xtask         # build/check orchestration (dependency-direction gate, release packaging)
```

Naming convention: `knotio-<layer>-<name>`, e.g. `knotio-server-daemon`, `knotio-common-api`.

Dependency direction (enforced by `cargo xtask check`):

- `common/abi` is the **only** host/guest contract; `common/api` is the **only** server ↔ WEB UI contract.
- `server/daemon` is the only crate allowed to depend on Salvo (including WS endpoints).
- `server/plugin-host` is the only crate allowed to depend on `extism` / `sysinfo` / host sources of truth.
- `common/api-wasm` is depended on only by `app/ui`.

---

## 5. Key Trait Abstractions

| Trait | Defined in | Impl |
|---|---|---|
| `ProtocolAdapter` | `server/ingress` | the four protocol adapters |
| `SelectionStrategy` | `server/service` | the four routing strategies |
| `PluginExecutor` | `server/plugin-host` | the Extism wrapper |
| `Store` / `SecretStore` / `ConfigStore` | `server/store` | SQLite / Vault / TOML |

```rust
/// Plugin executor: wraps Extism calls and hides the host/guest boundary.
pub trait PluginExecutor: Send + Sync {
    async fn describe(&self, id: &str) -> Result<PluginDescriptor>;
    async fn prepare(&self, id: &str, req: &CanonicalRequest) -> Result<PreparedHttp>;
    async fn decode_stream(&self, id: &str, chunk: &[u8]) -> Result<Vec<CanonicalEvent>>;
}
```

---

## 6. Quick Start

```bash
# Development mode (dev/debug, static files read from disk)
cargo run -p knotio-server-daemon

# Quality gate (run at stage three)
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings -W clippy::pedantic
cargo test --all-features
cargo doc --no-deps

# Release (embedded static files + static build + signing)
cargo xtask release
```

**MSRV**: Rust 1.94.0 (determined by LanceDB); `lzma-sys` must enable the `static` feature to
satisfy static linking.

---

## 7. Serialization Strategy

| Scenario | Format | Notes |
|---|---|---|
| ABI runtime data (Canonical / Provider / host functions) | rkyv | byte arrays across the Extism boundary |
| WEB UI data | WebSocket + rkyv | a single `/admin/ws` endpoint |
| Plugin manifest / schema / hints / profile | rkyv files | macro-generated or host-managed |
| Host configuration | TOML (`toml_edit` preserving comments) | human readable |
| i18n resources | TOML | independent for host and plugins |

---

## 8. Error Handling

- **Library crates**: define error enums with `thiserror`; error branches are explicitly enumerable.
- **Application crates (daemon / bin)**: propagate errors with `anyhow`.
- Every `unsafe` block must carry a `// SAFETY:` comment.

---

## 9. Documentation and Repository Rules

- **Formal release documentation** lives in `docs/` and is committed with the code.
- **Development docs and original design** live in `doc/` and are **not committed** (see
  `.gitignore`); they are for internal development and design.
- Repository rule files:
  - [`AGENTS.md`](AGENTS.md): rules for AI agents (including the three-stage development flow).
  - [`CONTRIBUTING.md`](CONTRIBUTING.md): contribution guide.
  - [`CONTRIBUTORS.md`](CONTRIBUTORS.md): contributor credits.