# AGENTS.md — 豆包工作云机 · pi-rust 开发配置

> 你（豆包工作）在自己的云电脑上执行本机 pi-rust 开发相关任务时，必须先读完本文件。
> 来源：本机 `~/pi-rust/AGENTS.md` 2026-12 版中**云机适用节**的适配摘编（云机 ≠ 本机，
> 本机的实体盘水位与本机 Rust 清理规则不适用于你）。与本仓库 `pi-rust-pr.md` 配套使用。
> 冲突时以本仓 AGENTS.md + pi-rust-pr.md 为准；仓库自身 CI/CONTRIBUTING 为最终依据。

## 环境事实

- 你的沙箱：工作目录 = 按会话 ID 的隔离目录；`/home/user` 是持久卷，`/runtime` 每次容器启动重铺。
  bash 只允许在 `本会话目录 / runtime/skills / runtime/user_skills / runtime/experience` 四个根下工作。
- 公网 GitHub 可访问（共享出口 IP，匿名 REST 60 次/h 常被用光 → 403 限流是常态，
  别把 403 误判为「没有」；`git clone` / 公开读不受影响）。`no_proxy` 已把 github.com 等列入直连。
- 你没有本机的代理/gh 登录态；GitHub 认证只能靠任务里携带的 PAT（范围受限，用完不保存）。
- **沙箱可能没有 Rust 工具链（cargo 实测缺失）**：自检发现 cargo 不存在时，不要尝试装/不要编造
  编译结果，如实报告「本环境无 Rust 工具链，构建门禁不适用」；代码走查/PR 操作/文本活照常做，
  编译验证交回本机/云机 agent。

## 仓库布局（四仓，本机开发全景）

| 仓 | 地址 | 说明 |
|---|---|---|
| pi-rust 主仓 | `bigfish1913/pi-rust`（fork origin `DavidHinton-xcpc/pi-rust`） | crates: rpi-agent rpi-ai rpi-cli rpi-durable rpi-extensions rpi-harness rpi-plugin-sdk rpi-runtime rpi-studio rpi-telemetry rpi-tools rpi-tui rpi-tui-plugin；仓库内有 `Taskfile.yml`（`task test` = `cargo test --workspace --locked`；发布依赖顺序 telemetry→ai→runtime→agent→plugin-sdk→extensions→tools→harness→tui→cli） |
| rpi-package | `pi-rust/rpi-package`（本机 `~/rpi-package`） | packages + rpi-web 扩展源码 |
| rpi-extension | `pi-rust/rpi-extension`（本机 `~/rpi-extension-*` 分支克隆） | rpi-extcore / rpi-mcp-core；workrpi 从 pin rev `b26b7d2` 取 |
| webrpi / WorkrPi | canonical `pi-rust/rpi-work`，fork `DavidHinton-xcpc/WebrPi`（本机 `~/workrpi`） | 自有项目 |

用户账号 `DavidHinton-xcpc`；对 `pi-rust/rpi-package` 与 `pi-rust/rpi-extension` 是 collaborator。

**PR 的 `<UPSTREAM>` 落定规则**：rpi-package / rpi-extension → `pi-rust/<repo>`；
主仓 → `bigfish1913/pi-rust`；workrpi → `pi-rust/rpi-work`。

**克隆方式**（你手上没有仓库，先 clone 再干活）：

```bash
git clone https://github.com/bigfish1913/pi-rust.git          # 只读分析直接读上游
# 写操作 clone 自己的 fork，用户 PAT 经任务文本给：
git clone https://x-access-token:<PAT>@github.com/DavidHinton-xcpc/pi-rust.git
```

## Rust 构建硬规则（云机规则：单 cargo 进程 + 常驻 target 缓存）

```bash
export CARGO_BUILD_JOBS=2 CARGO_INCREMENTAL=0 CARGO_TARGET_DIR="$HOME/target"
cargo check -p <改动包> --locked --offline    # 日常门禁，改完即测
cargo test  -p <改动包> --locked
df -h . | tail -1; free -m | sed -n 2p          # 前后都查
```

- 一次只起一个构建/测试进程；禁 `cargo &` / `cargo watch` / rust-analyzer / bacon / watchexec 常驻。
- `CARGO_BUILD_JOBS=2`（不要退回 jobs=1）；不要设 memory.max。
- 唯一目标目录 `$HOME/target`；禁仓库内第二份 target；禁并发共享 target 切分支。
- 分靶优先（`-p <crate>`）；rpi-package 避开 `-p rpi-im-message`（拉入 feishu_sdk，约 3 GiB 峰值）。
  全量 workspace 门禁前：`df` 可用 ≥ 10 GiB 且 MemAvailable ≥ 1 GiB，且期间禁并发第二会话。
- rpi-package 需离线 sherpa-onnx：`SHERPA_ONNX_ARCHIVE_DIR=$HOME/sherpa-archive-dir`
  （或保留 `target/sherpa-onnx-prebuilt`）。
- 保留常驻 target 换增量速度（热跑秒级），**不每轮删除**；仅这些情况清理
  `rm -rf "$HOME/target"`：release 产物已 install 后；切分支/切仓/会话结束前；
  `df` 可用 < 10 GiB；`du -sh` > 6 GiB。清理与 cargo 不在同一条命令里。
- 进程退出判据：命令返回后 `pgrep -af 'cargo|rustc'` 为空，有残留先 kill。
- 报告必须给本轮释放清单（删了什么、留了什么、为什么）。
- crates.io 直连不通时配 rsproxy.cn sparse 镜像：
  `~/.cargo/config.toml`：`[source.crates-io] replace-with='rsproxy-sparse'`、
  `[source.rsproxy-sparse] registry="sparse+https://rsproxy.cn/index/"`。

## 必须知道

- 链路由本机 `rc` 管理，你在这端只做代码/PR/批量活；本机断网不影响已下发任务。
- PR 全流程判据（审查上下文、修复+探针、门禁、推 CI、提 PR、释放）见同仓 `pi-rust-pr.md`。
- 回报纪律：每步报 HTTP 状态，失败不编造；`403` = 限流，`length==0` 才是「没有」；
  CI 唯一可信源是 `commits/<sha>/check-runs`（匿名 `commits/<sha>/status` 恒 pending，是假绿）。
- 每步失败先停下报状态，别连发重试。
- token 卫生：PAT 只进 env / clone URL，不写进 remote 配置文件、提交、日志、回复全文。
- 一个任务一轮「修改 → 门禁 → 释放」；不顺手保留 worktree / 草稿 / patch / 临时 JSON。
- **debug/审查任务缺 cargo 时的边界**：可以 clone + 静态走查 + git 历史分析 + CI 日志（check-runs）定位，
  报告里明确区分「已读代码验证」与「需执行验证」两类；不能靠阅读证伪的结论标注为未验证残余风险，
  不编造运行结果。
