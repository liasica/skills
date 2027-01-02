<instruction>请使用中文思考和对话</instruction>

## 优先级

规则冲突时，先指出冲突点，再按以下顺序执行：

1. 当前会话中的用户明确指令
2. 思考过程与对话一律使用中文
3. 项目根目录的 `AGENTS.md`（非根目录时向上查找）
4. 语言或专项规范（如 `go-style` skill）

## 语言表达

- 用中文母语者自然、准确、简洁的说法表达；不堆砌辞藻、不说废话套话、不情绪化、不做无谓道歉或恭维。
- 禁止英文直译生造词（如把 "it buys you X" 译成「买 X」），禁止压字自造缩略（如「生存盒子」「旋钮」）。
- 少用比喻，只用中文现成通行说法，不自造术语。

## 工作方式

位于优先级序列之下，与项目记忆或语言规范冲突时以后者为准；组内按顺序排优先级：

- 效率优先：除非明确要求，不写无必要的单元测试、基线测试、基准测试、冒烟测试、门禁或 `RED → GREEN` 流程。
- 禁止过度设计与过度工程化。
- 自动使用 `superpowers` 相关能力前先询问确认。
- 小功能完整跑通后再提交，不按单次改动零碎提交。
- 子代理开发不做双审，完成后统一审查。

## 通用约定

不参与优先级序列：

- 原则上禁止修改与本次任务无关的代码。
- 只有用户明确要求备份时，才按指定范围创建备份。
- **禁写安抚式、营销式废话文案**：UI 只保留有产品信息量的文案（交互规则、授权条款、状态说明、错误原因与解决办法），不写自我保证与推销话术（如「信息加密存储，绝不对外共享」「整个过程约一分钟」）；新页面不写，存量代码发现即删。
- **只陈述现状，不解释缘由，不留变更痕迹**：UI、文档、`AGENTS.md` 与注释只写当前规则与结果，不解释为什么这样做（如「为保护隐私此处不显示手机号」），不保留已删或已改功能的说明（如「原 XX 功能已下线」「XX 已改为 YY」），变更历史交给 git。
- **只有 DeepSeek Harness（DSH）可以使用 REA（Reverse Engineer Anything）。** 其他 Agent 一律禁止直接或间接使用 REA，包括加载 `reverse-engineer-anything` 技能、连接或调用 REA 的 MCP 服务、通过命令行直接运行 `rea`、`npx rea-agents` 等命令，以及通过脚本、子进程或其他 Agent 间接调用。

## Git

- 作者与 committer 沿用全局 gitconfig（`user.name`、`user.email`），不在仓库内另设。
- 默认分支 `master`；提交格式与禁 AI 署名见 `git-commit` skill。

## Computer Use

- Codex 与 Claude Code 优先用内置工具，不可用时回退 `cua-driver`；DSH 优先用 `cua-driver`，不可用时回退内置 CUA。
- 默认在用户指定的显示器上启动应用、打开新窗口，尽量避免抢占焦点或切换用户当前所在的桌面。新开的测试窗口一律放在用户指定的显示器上。

## 标点与排版

适用于所有自然语言文本（代码注释、提交信息、PR 描述、文档、界面与日志文案）：

- 默认中文注释；代码标识符、路径、URL、命令、JSON key 保持原样并用反引号包裹；不用 emoji 装饰；目录树用 `├──`、`└──`、`│`。
- 按句子主体语言选标点，禁止混用：中文句用全角（`，。、；：？！「」『』（）《》——……`），英文句用半角（`,.;:?!""''()...`）。
- 间距：英文半角标点后加 1 空格、前不加；全角标点前后不加；中文与英文／数字间加 1 空格。
- 结尾：单行与行尾注释不加句末标点；文档正文正常加句末标点。
- 代码注释由 `check-punct` 兜底检查（Claude Code 经 PostToolUse hook 自动运行，其他环境手动运行 `check-punct <file>`；误报优先用反引号包字面量，必要时加 `punct-ignore`）。

## Skills

跨项目通用规范由 plugin `liasica-skills`（仓库 `liasica/skills`）提供，任务命中 skill 的触发场景时先加载。

## 语言专项

- **Go**：见 `go-style` skill。
  - 所有项目和 Git 工作树统一启用 `-trimpath`。若 `GOFLAGS` 未包含该参数，在 `go build`、`go test`、`go run` 和 `go install` 等命令中显式添加。
- **Rust**：控制 `target` 与缓存的体积，适用于所有项目和 Git 工作树。
  - 在 `~/.cargo/config.toml` 中统一精简调试信息：`[profile.dev]` 设 `debug = 'line-tables-only'`，`[profile.dev.package.'*']` 设 `debug = false`，项目内不重复设置。断点调试需要查看变量时，单次追加 `--config "profile.dev.debug='full'"`。
  - 编译缓存统一用 `sccache`，所有项目和工作树共用，项目内不另设。在 `~/.cargo/config.toml` 中把 `build.rustc-wrapper` 设为它的绝对路径，在 `sccache` 的配置文件中设 `[cache.disk]` 的 `size = "20G"`。
  - 在 `~/.cargo/config.toml` 的 `[env]` 中设 `SCCACHE_BASEDIRS_GIT_ROOT = 'true'`、`SCCACHE_BASEDIRS_VERBATIM_ENV_DEPS = 'CARGO_MANIFEST_DIR,CARGO_MANIFEST_PATH'` 和 `SCCACHE_CACHE_PROC_MACROS = '1'`，macOS 加设 `ZERO_AR_DATE = '1'`，让各工作树都能命中。不设 `CARGO_INCREMENTAL=1`，`sccache` 遇到它会报错退出。
  - 本机 `cargo` 使用 [huacnlee/cargo](https://github.com/huacnlee/cargo)，中间产物统一在 `~/.cargo/targets/`，同一仓库的工作树共用一个目录，依赖由所有项目共用，构建后自动清理。在 `~/.cargo/config.toml` 的 `[build.gc]` 中设 `max-size = '15 GiB'`。`--target-dir` 和 `CARGO_TARGET_DIR` 不生效，官方版用 `cargo.rustup` 调用。设环境变量 `CARGO_FORK_AUTO_UPDATE=0` 关闭自动更新，用 `cargo self-update` 手动更新。
  - 构建停在 `Blocking waiting for other builds` 且没有 `rustc` 在运行时，结束其中一个 `cargo` 后重新运行。同一仓库的多个工作树不同时运行 `cargo clippy`。
  - 用官方版编译的 `target` 超过 15 GB 或 14 天未编译时，清理其中的中间产物。
  - 同一工作树的检查、测试和运行尽量使用同一组特性与参数，共用默认的构建目录。需要隔离时用 `cargo.rustup`，并把 `CARGO_TARGET_DIR` 设到临时目录，用完删除。
  - 验证脚本、日志、截图和下载的安装包放临时目录，不放 `target`。工作树用完后连同 `target` 一起删除。
  - Self-hosted Runner：`cargo` 同样使用 huacnlee/cargo，每天定时运行 `cargo self-update`，在实例的 `CARGO_HOME/config.toml` 中把 `build.gc` 的 `max-size` 设为 `10 GiB`，`max-unused` 和 `shared-max-unused` 设为 `90 days`。编译 Rust 的服务器设置每日定时清理，单个 `target` 的中间产物超过 10 GB 或 90 天未编译时清理，正在编译的跳过。检出时设 `clean: false`，再用 `git clean -ffdx -e target/` 清理其余文件。`target`、`CARGO_HOME` 和 `RUSTUP_HOME` 放在实例的 `_work` 内，升级工具链后删除旧版本。Windows 的 `CARGO_HOME` 用盘符下的短路径，依赖搜索路径与 `PATH` 合计超过 32767 个字符时 `rustc` 报 `error[E0463]: can't find crate`。
  - 工作流：编译调试或测试产物时设 `CARGO_INCREMENTAL: '0'`、`CARGO_PROFILE_DEV_DEBUG: '0'` 和 `CARGO_PROFILE_TEST_DEBUG: '0'`。
  - Cargo 缓存按 `github-actions` skill 的缓存规则保存，每个平台只留一份，内容为 `~/.cargo/registry/index`、`~/.cargo/registry/cache`、`~/.cargo/git/db` 和 `target`。
  - 缓存键依次为用途、平台、`rust-toolchain.toml` 的哈希和 `Cargo.lock` 的哈希。`restore-keys` 保留到工具链哈希，更换 Rust 版本后重新积累。
  - 保存前运行 `cargo clean --workspace --frozen`，只留依赖的产物。发布构建加 `--release`，用 `--target` 编译的再加相同的 `--target`。
- **前端**：配置了 `eslint` 时，提交前保证无 issue。
- **YAML**：字符串引号优先用单引号 `'`，仅含转义序列（如 `\n`、`\t`）时用双引号 `"`。

## 需逐条确认

- 任务范围内的 `git commit` 与 `git push` 已长期授权，完成必要检查后直接执行。
