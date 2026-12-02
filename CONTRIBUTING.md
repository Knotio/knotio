# 参与贡献

感谢你的帮助。所有变更（人类与 AI 代理）共同遵守的规则见 [AGENTS.md](AGENTS.md)。
简而言之：

- **一个 PR 一个变更**，分支命名 `feature/`、`bugfix/`、`docs/`、`test/`、`refactor/`、`chore/` + 简短描述。
  PR 采用 squash 合并，标题即提交信息。
- **代码归属**：各 crate 的职责、依赖方向与命名约定见 [README.md](README.md) 与 [AGENTS.md](AGENTS.md)。
- **不崩溃、只用 safe Rust**：`unsafe` 必须附 `// SAFETY:` 说明；外部动态库经 `libloading` 封装，禁止 `#[link]`。
- **不提交** `.opencode/`、`.trae/`、`.workbuddy/`、`tmp/`、`doc/`、`target/`（见 `.gitignore`）；
  开发文档与原始设计放 `doc/`（不提交），正式发布文档放 `docs/`（随代码提交）。

请求审查前，请对改动的 crate 运行：

```sh
cargo build
cargo fmt --all
cargo clippy --all-targets --all-features
cargo test -p <改动的 crate>
```

发布（打 tag）前需全量通过的门禁见 [AGENTS.md](AGENTS.md) 阶段三：

```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings -W clippy::pedantic
cargo test --all-features
cargo doc --no-deps
```

贡献者名录见 [CONTRIBUTORS.md](CONTRIBUTORS.md)。