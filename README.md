# doubao-work-config — 豆包工作云机的 pi-rust 开发配置

本机（rpi Web）通过 `~/doubao-work/drive.py` 向豆包工作派发一次性任务时，
任务文本以固定开头引用本仓：

```
任务开始前：git clone https://github.com/DavidHinton-xcpc/doubao-work-config.git 到
会话目录内（bash 允许的根之一），完整读 AGENTS.md 与 pi-rust-pr.md，
遵守其中全部规则后再做任务。克隆后无需提交回本仓。
```

## 文件说明

| 文件 | 内容 |
|---|---|
| `AGENTS.md` | 云机适用版项目指令：四仓布局、Rust 构建硬规则（单 cargo + 常驻 target）、克隆方式、任务纪律 |
| `pi-rust-pr.md` | PR 全流程 skill 主干（§0–§9）：环境自检、审查上下文、修复+探针、门禁、推 CI、提 PR、释放边界 |

## 维护

- 更新时机：本机 `~/pi-rust/AGENTS.md` 或 skill `pi-rust-pr` 本体变更时，同步改这里的文件并 push。
- 本机 pi-rust 的 `AGENTS.md` 从 `.git/info/exclude` 本地排除、不上主仓；本配置仓是其云机可读镜像。
- 含 PAT 的克隆命令由驱动端临时拼接，不外泄。
