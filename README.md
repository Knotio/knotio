# Knotio 项目总览

> **Knotio** 是一个统一 AI 网关（AI Gateway），由 PathWeave 更名而来。
>
> 仓库地址：`https://github.com/Knotio/knotio.git`
>
> 语言：[简体中文](README.md) · [English](README.en.md)

---

## 1. 项目定位

Knotio 是一个统一 AI 网关，核心是「**桥（Bridge）**」与「**自适应算法（Adaptive Algorithm）**」：

- **桥**：多协议入口（OpenAI Chat Completions / Responses / Anthropic Messages / Gemini）
  ↔ 多上游 LLM 提供商的统一桥接层。
- **自适应算法**：`auto` 模型按 `priority / weighted / round-robin / quota-weighted`
  策略自动调度，结合健康度与配额反馈动态选择最优上游。
- **WASM 插件**：桥的接入手段。一个插件可注册多个上游提供商，承载登录、协议解析、数据转换。
- **交付形态**：单应用，release 内嵌 WEB UI，配置完全基于 WEB 界面。目标平台 Windows / Linux / macOS。

---

## 2. 核心能力

1. **四协议桥接**：OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini `generateContent`。
2. **自适应路由**：四策略调度 + 健康度/配额反馈 + 冷却降级 + 模型前缀改写。
3. **WASM 插件**：自动扫描/热注册、多上游 Provider、宏生成 schema、统一存储/网络/IO、Extism 宿主。
4. **零拷贝序列化**：跨边界数据与 WEB UI 帧统一 rkyv，WS 帧协议显式定义。
5. **自更新与插件更新**：主程序 ed25519 签名校验；插件 SHA256 完整性校验（第三方免签名）。
6. **全平台托盘**：`ldtray` 运行时加载平台库，无 GUI 环境降级 headless。
7. **单应用 + WEB 配置**：release 内嵌静态文件，dev/debug 读盘热更新。

---

## 3. 架构概览

```mermaid
flowchart TB
    subgraph ingress["Ingress 协议入口层（无框架耦合）"]
        I1[chat_completions]
        I2[responses]
        I3[anthropic]
        I4[gemini]
    end
    subgraph service["Service 核心服务层（抽象公共能力）"]
        S1[RoutingDecisionEngine 路由决策器]
        S2[多因子评分 Scorer]
        S3[QualityTracker / RoutingEvent]
        S4[会话亲和 + 对话缓存]
        S5[catalog / bootstrap / chat]
    end
    subgraph runtime["运行时"]
        P1[Plugin Host Extism]
        P2[Upstream Proxy reqwest+rustls]
        P3[WASM 插件 guest]
    end
    subgraph infra["基础设施（三种存储，职责不重叠）"]
        D1[(SQLite 结构化事实源)]
        D2[(SurrealKV 热态缓存)]
        D3[(LanceDB 向量记忆)]
        D4[(Vault AES-GCM)]
    end

    ingress -->|Canonical 模型| service
    service --> P1
    service --> P2
    P1 <-->|rkyv 跨边界| P3
    service --> D1
    service --> D2
    service -.异步写入.-> D3
    service --> D4
```

**核心不变式**：所有协议入口先把请求归一化为 `CanonicalRequest`，调度与执行都在
Canonical 抽象上完成，再回映射为对应协议事件。**新增协议或调度策略不触碰核心流水线。**

---

## 4. Crate 结构

```
crates/
  common/
    abi           # ABI v1 契约（host/guest 唯一边界，rkyv）
    core          # 核心配置类型与自适应算法类型
    api           # WEB UI 交互契约唯一源（帧协议/错误码）
    api-wasm      # common/api 的 wasm-bindgen 桥接（浏览器端）
    i18n          # 国际化（宿主侧）
    plugin-sdk    # guest 插件 SDK（Extism PDK）
    plugin-macros # 过程宏（ConfigSchema / plugin_manifest）
    resources     # 内置资源
  server/
    daemon        # 主服务（HTTP 面 / admin WS / protocols / router / updater / plugin_store）
    ingress       # 协议入口（chat_completions / responses / anthropic / gemini）
    plugin-host   # Extism 宿主（host_functions / browser / 自动扫描）
    service       # 核心服务（routing_decision / scoring / quality / routing_events / session / cache / catalog / bootstrap / chat）
    runtime       # provider 运行时
    store         # 存储层（SQLite 事实源 / SurrealKV 热态 / LanceDB 向量记忆）
    tray          # 全平台托盘（ldtray）
    ffi-win-acl   # Windows 仅所有者 ACL FFI（libloading）
  app/
    ui            # WEB 配置系统前端（TypeScript SPA + 构建产物）
  plugins/
    trae          # 参考插件（可注册多个上游 provider）
  tools/
    sign          # 自更新产物签名（ed25519）
    xtask         # 构建/检查编排（依赖方向门禁、release 打包）
```

命名约定：`knotio-<层级>-<名称>`，如 `knotio-server-daemon`、`knotio-common-api`。

依赖方向（由 `cargo xtask check` 强制）：

- `common/abi` 是 host/guest **唯一**契约；`common/api` 是 server ↔ WEB UI **唯一**契约。
- `server/daemon` 是唯一允许依赖 Salvo 的 crate（含 WS 端点）。
- `server/plugin-host` 是唯一允许依赖 `extism` / `sysinfo` / 宿主事实源的 crate。
- `common/api-wasm` 仅被 `app/ui` 依赖。

---

## 5. 关键 Trait 抽象

| Trait | 定义位置 | 实现 |
|---|---|---|
| `ProtocolAdapter` | `server/ingress` | 四种协议适配器 |
| `SelectionStrategy` | `server/service` | 四种路由策略 |
| `PluginExecutor` | `server/plugin-host` | Extism 封装 |
| `Store` / `SecretStore` / `ConfigStore` | `server/store` | SQLite / Vault / TOML |

```rust
/// 插件执行器：封装 Extism 调用，屏蔽 host/guest 边界。
pub trait PluginExecutor: Send + Sync {
    async fn describe(&self, id: &str) -> Result<PluginDescriptor>;
    async fn prepare(&self, id: &str, req: &CanonicalRequest) -> Result<PreparedHttp>;
    async fn decode_stream(&self, id: &str, chunk: &[u8]) -> Result<Vec<CanonicalEvent>>;
}
```

---

## 6. 快速开始

```bash
# 开发模式（dev/debug，静态文件读盘）
cargo run -p knotio-server-daemon

# 质量门禁（阶段三执行）
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings -W clippy::pedantic
cargo test --all-features
cargo doc --no-deps

# 发布（release，内嵌静态文件 + 静态编译 + 签名）
cargo xtask release
```

**MSRV**：Rust 1.94.0（由 LanceDB 决定）；`lzma-sys` 必须启用 `static` feature 以满足静态编译。

---

## 7. 序列化策略

| 场景 | 格式 | 说明 |
|---|---|---|
| ABI 运行时数据（Canonical / Provider / host 函数） | rkyv | 跨 Extism 边界字节数组 |
| WEB UI 数据 | WebSocket + rkyv | 单一 `/admin/ws` 端点 |
| 插件 manifest / schema / hints / profile | rkyv 文件 | 宏生成或宿主托管 |
| 宿主配置 | TOML（`toml_edit` 保留注释） | 人类可读 |
| i18n 资源 | TOML | 宿主与插件各自独立 |

---

## 8. 错误处理

- **库 crate**：`thiserror` 定义错误枚举，错误分支显式可枚举。
- **应用 crate（daemon / bin）**：`anyhow` 传播错误。
- `unsafe` 块必须附 `// SAFETY:` 说明。

---

## 9. 文档与仓库规则

- **正式发布文档**位于 `docs/`，随代码一并提交。
- **开发文档与原始设计**位于 `doc/`，**不提交 git**（见 `.gitignore`），用于内部开发与设计沉淀。
- 仓库规则文件：
  - [`AGENTS.md`](AGENTS.md)：AI 代理工作规则（含三段式开发流程）。
  - [`CONTRIBUTING.md`](CONTRIBUTING.md)：贡献指南。
  - [`CONTRIBUTORS.md`](CONTRIBUTORS.md)：贡献者名录。