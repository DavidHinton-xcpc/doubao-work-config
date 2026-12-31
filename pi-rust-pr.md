---
name: pi-rust-pr
description: "GitHub PR loop: review fixes, probes, gates, CI, layout discipline, replies."
version: 2.3.4
license: MIT
tags: [github, pull-request, review, rust]
---

# PR 全流程（豆包工作云机版）

> 本仓不含 `references/` 与 `scripts/`：`references/` 是本机 skill 的扩展文档（pi-rust 时期资料不作执行依据，
> 以目标仓库 CI / CONTRIBUTING 与同仓 AGENTS.md 为准）；`scripts/` 需要 pwsh，Linux 主机不适用。
> 命令里的 `<UPSTREAM>` / `<BASE>` / `<HEAD>` 按 AGENTS.md「落定规则」取。

> 只保留**必须遵循的判据与必跑命令**。论证、实测数据、排障命令在原 references/：
> 精简前完整正文归档于 `full-guide-v2.1.0.md`（顶层章节号一致；其 §0 内联数值在 v2.3.1 已废除，v2.3.2 修正 REST 限流判定；v2.3.3 标注脚本依赖；v2.3.4 增加 §0.4 云机下发一次性确认即停）。
> **本文没写的细节去读文件，不要凭记忆补。**
>
> 本 skill 不绑定具体仓库。命令里的 `<UPSTREAM>` = PR 目标仓全名
> （`gh repo view --json nameWithOwner -q .nameWithOwner`；无 `gh` 时 `git remote -v` 里指向上游那个，或 `git config --get remote.upstream.url` 解析），
> `<BASE>` = 目标分支（默认 `main`，以 `defaultBranchRef` 为准），
> `<HEAD>` = 分支说明（同仓直推 `--head <branch>`；fork `--head <fork-owner>:<branch>`）。
> 开工先落定这些值再写命令，**不照抄任何具体 owner/repo 字面量**。
>
> `references/` 分两类：**通用流程**（`target-worktree-lifecycle.md` /
> `concurrent-session-forensics.md` / `subagent-worktree-constraints.md` /
> `semantic-axis-matrix.md`）随流程按需读；**pi-rust 时期资料**（环境基线、维护者画像、
> 自审失效证据、领域速查、shell 卫生、`full-guide-v2.1.0.md` 归档）是历史证据，
> **换仓库不作执行依据**——以当前仓库的 `CONTRIBUTING` / CI 配置与项目级
> `APPEND_SYSTEM.md` 为准。
>
> 常规单 PR 的默认路径：§0（0.1 核环境+探能力 → 0.2 目录审查 → 0.3 按需）→ §1 → §2 → §3 → §5 → §6 → §6.1；
> §4（逐条维护者预审）、§7（事故与缺陷复查）、§8（并行多 PR）为**条件触发**，命中才展开。
> **§0.1 里的「先探能力再抄命令」是硬性前置**：环境没有 `gh` 就走 §0.3 的 REST 等价路径，不要跳过探测直接照抄 `gh` 命令。

## When to Use

按审查意见改代码、复查「缺陷已消失」是否属实（§7.4）、提/更新 PR、回复审查、每轮目录审查与释放（§0.2 / §6.1）。适用于任意 GitHub 仓库的 PR 回合。

## 0. 开工前

**0.1 核环境**：路径 / remote / 配置目录以**当前仓库**为准，换机器重跑自检。`df -h` 必查（磁盘满把 `cc` 链接失败伪装成编译错误，先删 `target/debug/incremental`）。出现「参数格式不正确 / 系统找不到指定的文件 / command not found / CLIXML」先怀疑命令解析 → `windows-shell-hygiene.md`（pi-rust 时期 Windows 实测，仅供参考）。资源受限环境（云机 / 小盘）按项目级 `APPEND_SYSTEM.md` 的构建约束执行，**不采用本文件内联的任何 `CARGO_BUILD_JOBS` / target 保留策略数值**——那是各机器实测结论，随时会变。

**先探工具能力（硬性前置）**：本文件所有 `gh ...` 命令都要求 `gh` 已安装**且**已认证。落第一步先跑：

```bash
command -v gh && gh auth status     # 两步都过才用 gh 系列命令
```

任一失败 → 整份 skill 的 `gh` 命令全部作废，按 §0.3 的 REST 等价路径走，**不要**改成「先装 gh 再说」。匿名 REST 另有独立判据（见 §0.3）。

**0.2 目录审查（硬性）**：本轮只保留**一个工作目录 + 一个 `.pr<N>-reply-draft.md`**；上轮遗留的 worktree / 草稿 / patch / 脚手架 / 独立 target 判明归属后清掉，不因 PR 仍 OPEN 保留。

```bash
git worktree list; git stash list; git status --short --branch
ls -d .pr*-reply-draft.md *-forensics.md /tmp/pr*-*.json 2>/dev/null
du -sh target */target 2>/dev/null; df -h . | tail -1
```

清理顺序：已发 GitHub 的草稿/临时文件 → `git worktree remove --force <wt>`（**不是 `rm -rf`**；须干净或独占提交已推远端）→ 只动能认出归属的孤儿 branch / stash。**主仓构建缓存怎么清看项目级 `APPEND_SYSTEM.md`，本文件不规定**（旧版写的「主仓 target 仅 L0」是某个仓库某一时期的做法，不当通用规则）。策略权威见 `target-worktree-lifecycle.md`。新建 worktree 后 `git -C <wt> rev-parse HEAD` 必须等于 `gh pr view <N> --repo <UPSTREAM> --json headRefOid` 的 oid（无 `gh`：`curl -s https://api.github.com/repos/<UPSTREAM>/pulls/<N> | jq -r .head.sha`）。

**0.3 无 `gh` 时的 REST 等价路径**：以下命令只读、匿名额度为 60 次/小时。跑任何 REST 之前先查余量（**用 GET，不要用 `-I`/HEAD**：实测经代理环境下 HEAD 会被转成 404，HEAD 判据不可用）：

```bash
curl -s https://api.github.com/rate_limit | jq -c .resources.core
# {"limit":60,"remaining":0,"reset":1794730767,"used":60}
```

`remaining: 0` 时 REST **全部返回 403**（正文 `API rate limit exceeded for <ip>`），直到 `reset`（epoch 秒）为止。此时：不要继续重试、不要把 403 误判为「PR 没有评论 / CI 未跑」、不要改走 `git` 去猜状态。要么等 reset，要么把本轮 REST 需求交给有 token 的一端。**判空与限流必须可区分**：`length==0` 才是「没有」；`403` + `message` 字段是「查不了」。

以下为等价的 REST 命令（额度充足时）：

```bash
UP=<UPSTREAM>; N=<N>
S=$(curl -s "https://api.github.com/repos/$UP/pulls/$N" | jq -r '.head.sha // empty')
[[ -n "$S" ]] || { echo "取不到 head sha（限流或 PR 不存在）"; exit 1; }
# §1 取审查上下文
curl -s "https://api.github.com/repos/$UP/pulls/$N" | jq -c '{sha:.head.sha,head:.head.label,base:.base.ref,state,mergeable,mergeable_state,draft,updated_at}'
curl -s "https://api.github.com/repos/$UP/pulls/$N/reviews?per_page=100" | jq -c '[.[]|{author:.user.login,state,submitted_at,body}]'
curl -s "https://api.github.com/repos/$UP/issues/$N/comments?per_page=100" | jq -c '[.[]|{author:.user.login,created_at,body}]'
curl -s "https://api.github.com/repos/$UP/pulls/$N/comments?per_page=100" | jq -c 'length'
# §5/§7.1 收 CI 状态（唯一可信源，见下）
curl -s "https://api.github.com/repos/$UP/commits/$S/check-runs?per_page=100" | jq -c '{total:.total_count,runs:[.check_runs[]|{name,status,conclusion}]}'
```

- **CI 状态只看 `check-runs`**。匿名 `commits/<sha>/status` 对任何 sha 都返回 `{"state":"pending","total_count":0}`（含不存在的 sha），拿它判绿会**假绿**。`check-runs` 对真有 CI 的 sha 才返回条目，`total_count=0` 就是确实没有 check 跑过。
- **别在管道里把 sha 取空**：`$S` 取不到时（限流、PR 不存在）后面拼成 `commits//check-runs` 仍返回 JSON，容易当成「无 check」。先校验 `[[ -n "$S" ]]`。
- 写操作匿名一律 **401**（`POST .../dispatches`、`POST .../issues/:n/comments` 实测）。发评论 / dispatch CI 必须走认证；无认证时把正文落到 `.pr<N>-reply-draft.md` 交人工发，**不要**反复重试或伪造成功。
- `git push` 走 SSH deploy key，与 REST 无关；`upstream` 只读 https 匿名可 fetch。匿名 REST 耗尽不影响 `git` 协议。

**0.4 云机任务下发：一次性确认后本机即停（硬性）**

把 PR 环节交给云机（`rpi --webserver` / `cloud-task.sh`）时，本机**不做周期性轮询**。下发后只做**一次**「接受 + 正常运行」确认，四项判据：

1. 云机 rpc 子进程存活：`ps -o pid,etime,stat,cmd -C rpi | grep -- --session-id <SID>`；
2. 会话已被接受且有活动：`snapshot` 的 `messages` 有增长，或 `journalctl --user -n 20 --no-pager | grep wb2api` 最近有 `stream 200`；
3. 本轮工作目录已建立：`git -C <repo> worktree list` 出现预期 worktree / 分支；
4. 凭据就位（若用 token）：云机 tmpfs 文件 `stat -c %a` 为 `600`。

确认完立即：

- **停止本机等待**：不要启动 `rpi-cloud-client.sh wait` / `cloud-task.sh` 的 wait 循环；若已启动，`kill -TERM` 本机 `wait` / `cloud-task.sh` 进程即可。**不要** `abort` 云机会话、不要重发 prompt、不要删云机 worktree。
- **结果不靠本机轮询取**：终态由云机自产（PR / 评论 / 报告）；需要时按用户指令做**单次** `snapshot`，不恢复轮询。
- 下游步骤若硬依赖本轮报告（例如串行两个 PR），如实写明「待本轮完成后按需单次查询再下发」，不擅自代跑、也不以「监视」为名轮询。

推荐下发路径（绕开脚本内建 wait）：

```bash
SID=$(bash rpi-cloud-client.sh create)
bash rpi-cloud-client.sh prompt "$SID" "$MSG"
bash rpi-cloud-client.sh snapshot "$SID" | jq -c '{settlement:.latestSettlement, messages:(.messages|length)}'
```

`cloud-task.sh` 默认 `--timeout` 会 wait 到 `agent_settled`；按本规则下发时不要依赖它作守候进程，或确认后 kill 本机 wait 子进程。

**凭据卫生**（与本次事故同源风险）：token 只落云机 tmpfs（`/run/user/<uid>/gh_token`，mode 600），经 stdin 管道写入；**绝不**进 prompt、命令行参数、日志、git 提交、任何 `.jsonl` 会话文件或落盘草稿。任务书只写路径不写值，下发前校验 token 字面不在任务文本里。

## 1. 取全量审查上下文

```bash
gh pr view <N> --repo <UPSTREAM> --comments
gh api repos/<UPSTREAM>/pulls/<N>/reviews --jq '.[]|{author:.user.login,state,submitted_at,body}'
gh pr view <N> --repo <UPSTREAM> --json headRefOid,state,mergeable,mergeStateStatus
gh pr checks <N> --repo <UPSTREAM>
```

正式意见走**普通 issue comment**（只有 `--comments` / `issues/<N>/comments` 拿得到）；checks 全绿 + reviews 为空 ≠ 无待办；维护者不一定发 `CHANGES_REQUESTED`，CI 自动跑（以 `check-runs` 为准，**不看 legacy `status`**，理由见 §0.3）。收到一条就扫全部 open PR（可能批量复查）。本地 bundle 是快照，下结论前重取 live 状态并比对时间戳。

## 2. 修复 + 回归探针

- 命名 `review_pr<N>_<what>` / `carry_review_pr<N>_<what>`；**他给的复现探针原样收编**，不改判定逻辑。调用点已搬走时回复里说明并补同语义 pipeline 探针。
- **先在修复前 head 跑出断言失败，再在修复后跑出通过**。fail-on-old 必须是断言失败，不是编译失败（基线上 `E0425/E0599` 是探针自身缺陷）。base worktree 只落探针补丁（先 `git checkout HEAD -- .` 再 apply）；带上修复 diff = 假反向验证。
- 多个测试名过滤放 `--` 之后：`cargo test -p <crate> --lib -- probe1 probe2`（Rust 仓库形态）。
- **形状谓词 > 时间阈值**：凡「因为 A 保证了 B 所以不会 C」的推理一律改写成探针；判据按变体独立成立，不靠累积历史。
- **他给一格，补齐整条轴**：动手前列本次新增/改动的语义轴，每轴配一条判别不变量 + 一个探针名（模板 `semantic-axis-matrix.md`）。轮数由轴数决定，与 diff 大小无关。
- 常量优先复用仓库既有值，回复里论证边界两侧的不对称代价；设计取舍引代码事实，不猜。
- 上游有意的行为不动，body 显式声明 out-of-scope。平台相关断言在**断言层归一**，不改实现既有约定；把他报的 Windows 字面量原样写成一条 Linux 可跑探针。
- 领域速查按需读 `session-api-semantics.md` / `transcript-layout.md` / `input-timing-contracts.md`（pi-rust 时期，换仓库时找对应领域文档）。

## 3. 门禁（以目标仓库 CI / CONTRIBUTING 为准）

```bash
# 形态示例（Rust 仓库常见）——具体命令以目标仓库 CI 配置为准，不要照抄
export PATH="$HOME/.cargo/bin:$PATH"          # 每个新 bash 都要
cargo fmt --all -- --check
RUSTFLAGS="-D warnings" cargo check --workspace --all-targets --locked
RUSTFLAGS="-D warnings" RUSTDOCFLAGS="-D warnings" cargo test --workspace --locked
```

- **门禁 = CI 同款**：先读目标仓库的 `CONTRIBUTING` / `.github/workflows/*`，照它的命令与矩阵跑；上面三条只是 Rust 仓库的常见形态，MSRV、被排除的 crate、平台矩阵、doctest 陷阱一律以该仓库为准。**被排除的 crate 要对回 CI**：本文件示例里的 `--exclude <crate>` 是历史机器上的权宜，CI 若没排除，你的门禁就比 CI 弱，必须在 body 里写明差集。
- **资源受限环境不原样连跑全量**。并发度、`CARGO_TARGET_DIR`、清理时机**一律以项目级 `APPEND_SYSTEM.md` 为准**，本文件不复述数值：这些是各机器实测出来的，硬编码到通用 skill 里必然过期（本项目就发生过 `jobs=1 + 跑完即删` 与 `jobs=2 + 常驻 target` 两版并存、差 100 倍迭代速度的事故）。本文件只给判据：**一次只起一个 cargo 进程**、**唯一 target 目录**、**全量门禁可交 CI，本地给分靶数字**。
- 分靶时 `--exclude` 只能与 `--workspace` 同用（`cargo test -p X --exclude Y` 报 `--exclude can only be used together with --workspace`）。单包就是单包，别叠 `--exclude`。
- 以 `test result:` 行判定（cdylib fixture 故意 panic 是噪音）。单文件格式化用 `rustfmt --edition <edition> <file>`。`cargo clean -p` 前先排两因：并行会话切了分支/stash（共享 target 里是另一分支的 rlib）、`rustup show` 的 override 变了。
- 平台相关断言若 CI 只在单平台执行则不可见，主动指出并给替代证据（可交叉编译的叶子 crate：`cargo check -p <crate> --target <target> --all-targets --locked`）。其余门禁坑（`/tmp` 满伪装 `file too short`/SIGBUS）见 `windows-shell-hygiene.md`（pi-rust 时期，仅供参考）。

## 4. 维护者预审（推送前最后一道闸，逐条 review 场景才展开）

- **自审必须由可证伪的探针支撑，不能由论证支撑**：每条「无缺陷」断言后紧跟一个在改动邻域会失败的探针。覆盖轴 ≠ 覆盖格子。
- 逐句证伪 PR body：补不出探针的声明删掉或降级为「未验证的残余风险」；自写 2–3 个「打自己」探针；按改动 crate 补 `cargo check -p <crate> --all-features --tests --locked`（非 Rust 仓库按对应 lint / typecheck）。
- 依赖方向单向、厂商逻辑不进核心、跨插件边界用稳定 ABI——**按目标仓库的分层约定**核对，不照抄别仓的 crate 图。
- 撞车检查 `gh pr list --repo <UPSTREAM>` + 最新 `<BASE>`；一个 PR 只留一个主题；行为/状态/时序类改动零容忍（探针 + 边界矩阵），纯渲染/布局类可零新增测试但 body 要说明视觉等价；fork 分支保持 "Allow edits by maintainers" 开启。
- 子代理只用于「并行铺格子」，不替代判断：主会话出轴表 → 子代理各写一格期望+探针草案 → 主会话收敛（`subagent-worktree-constraints.md`，pi-rust 时期约束）。
- 自审失效的历史证据见 `self-review-failure-modes.md`（pi-rust 时期），语义轴模板见 `semantic-axis-matrix.md`。

## 5. 推分支与 CI（提 PR 之前）

```bash
git push <remote> <branch>
gh pr checks <N> --repo <UPSTREAM>    # 或 gh run view / gh api .../check-runs 轮询收绿码
```

- **fork 场景**：fork 的 push / pull_request 常不自动触发 CI，推完可能要手动 `gh workflow run <workflow> --repo <FORK> --ref <branch>`（`<workflow>` 取该仓实际 CI 文件名 / ID）；`workflow run` 报 422（Actions 整体禁用）时**不要卡住**：直接开 PR，用上游 `check-runs`（§0.3）收绿码并写明替代证据。
- **同仓直推（非 fork）**：CI 通常随 PR 自动触发，只轮询收绿码，不必 dispatch。
- 跑自定义 job 先取该仓当前 CI 文件再打补丁；**CI 改动不夹带进 PR 分支**。改 head 后旧 CI run 不算数。

## 6. 提 PR 与逐条回复

```bash
gh pr create --repo <UPSTREAM> --base <BASE> --head <HEAD>
gh pr comment <N> --repo <UPSTREAM> --body-file .pr<N>-reply-draft.md
gh pr view <N> --repo <UPSTREAM> --json comments      # 发后 read back
```

回复结构：① `Re-reviewed head <sha> against base <sha>` ② 上轮探针现状 ③ 逐条意见 → 修复方式 + 取舍论证（编号 P1/P2、`Code:` 行号链接）④ 探针采纳情况（原样收编 + fail-on-old/pass-on-new）⑤ 门禁命令与结果数字 + CI 链接 ⑥ **显式声明探针的证明边界**。结论前置；每个声称落到 SHA / `file:line` / 测试名；数字给测量条件。他给两条出路时首段点名选了哪条、另一条为何不选。发前 `grep -n '<\|<!--'` 查占位符（`<session>.lock` 等合法字面逐行判断）。

**6.1 本轮结束：立即释放（不等 MERGED）**——回复发出并 read back 成功即本轮结束，此刻起本轮文件全是过期占用；下轮 review 按 §0.2 重新按最小集创建。**旧规则「等 MERGED 再删 target」已废止。**（无 `gh` 环境下的 read back：`curl` 拉 `issues/<N>/comments` 核对正文已出现；写评论需认证，见 §0.3。）

```bash
# 硬判据：远端 tree.sha == 本地 HEAD^{tree}（逐 blob 核对命令见 full-guide-v2.1.0.md §7.3），
#         且 git -C <wt> status --porcelain -uall 干净或独占提交已推远端分支
rm -f .pr<N>-reply-draft.md /tmp/pr<N>-*.json /tmp/main-tip.diff
git worktree remove --force <wt>            # 连 <wt>/target 一起
git checkout <BASE> && git merge --ff-only <upstream-base-ref>
git worktree list; git status --short; df -h . | tail -1
```

收尾判据：worktree 只剩主仓、status 干净、df 回到安全水位、无 `.pr<N>-*` / 临时 patch / 独立 target。**构建缓存的去留按项目级 `APPEND_SYSTEM.md`**，并在报告里写「按规则保留 / 已触发清理条件」二选一。报告须含**本轮释放清单**（删了什么、留了什么、为什么）。分级阶梯见 `target-worktree-lifecycle.md`。

## 7. 收尾与常见事故（事故 / 复查场景才读）

**7.1 收尾核查**：`headRefOid` == 推送/CI 的 SHA；评论真实出现；CI `conclusion=success` 且 `headSha` 匹配。报告给出 commit SHA、探针清单、门禁数字、CI 链接、未回复项、释放清单。并行计划的「互不干扰」结论必须用文件集交集证明（`comm -12` 两个 `git diff --name-only`），取证见 `concurrent-session-forensics.md`。

**7.2 分支与 rebase**：**冲突绝不整文件重写**（会静默丢掉未冲突区段）：按 marker 行号切片、程序化写回，校验 marker 数=0、两侧特征符号都在、总行数 ≈ 两侧之和，再 `git add`；异常立即 `git rebase --abort`。两边都在文件尾追加时**两块都保留**（完整做法 `full-guide-v2.1.0.md §7.2`）。每轮推送前 rebase 到最新 `<BASE>` 并重跑全部探针；推送后再查 `git rev-list --count HEAD..<upstream>/<BASE>`，落后就 rebase + 重跑门禁 + force push，**并补发短评论说明新 head**。孤儿根提交致 `merge-base` 失败：`git diff <基线>..HEAD -- <PR文件> > /tmp/pr.patch` → `git checkout -B <branch> <upstream>/<BASE> && git apply --3way /tmp/pr.patch`。

**7.3 推送/网络应急**：git 协议挂起**不要死等**——REST 活着（`gh api` 或 `curl https://api.github.com`）就取最新 `<BASE>` tip → compare 文件集 → 无交集则在新 tip tree 上建 commit（父提交填该 SHA），等价于零冲突 rebase。**建 tree 后必须逐 blob 核对**远端 tree 与本地 `git ls-tree -r`（`diff` 必须为空），缺失 blob 先 `POST /git/blobs` 再补树，**不要**用「远端已有同名 blob」当跳过条件；改 head 后旧 CI run 不算数。`--force-with-lease` 报 `(stale info)` 改用显式租约 `git push --force-with-lease=<branch>:<已知远端SHA> <remote> <branch>`。完整命令见 `full-guide-v2.1.0.md §7.3`。

**7.4 缺陷存否复查**（报告「已修/已消失」时）：用户实测消失 ≠ 已修，逐项拿代码证据：① `git diff <fix-base>..<upstream>/<BASE> -- <file>` 为空 = 零改动；② 从代码读真实写入路径，别信交接文档；③ 先读触发条件再复现；④ **读测试断言原文**——测试通过可能只是把缺陷行为锁成预期。报告给出 `file:line`、各调用点实参、测试名+断言、未复现的最可能原因。

## 8. 并行多 PR（并行场景才读）

每个计划**自己的 worktree + 自己的构建目录**；主 worktree 与 stash 栈全局共享，不是隔离边界。

**8.1 开工第一手是读现场**：`git worktree list; git stash list; git status --short --branch` + open PR 列表（`gh pr list --repo <UPSTREAM> --state open`，无 `gh` 用 `curl -s "https://api.github.com/repos/<UPSTREAM>/pulls?state=open&per_page=100" | jq -c '[.[]|{number,head:.head.label,title}]'`）。问：当前 HEAD 在谁的主题上？未提交文件是谁写的？**主 worktree 停在别人分支 / 有别人未提交改动 → 立即开新 worktree，不要 `checkout -b`**。上轮笔记先读（含被推翻的结论）再决定沿用还是重做。

**8.2 隔离**：`git worktree add <disk-path>/<topic> -b fix/<topic> <upstream>/<BASE>`（放磁盘不放 /tmp）+ `export CARGO_TARGET_DIR=<disk-path>/<topic>/target`。**禁止用 stash 传 WIP**（栈全局共享，`pop` 弹栈顶）：WIP 一律 `git commit -m "wip: ..."` 落自己 topic 分支，收尾再 rebase/squash；被并发方 stash 走时按 `On <branch>: <msg>` 前缀认归属（`git fsck --lost-found` 可捞回）。不碰别人分支名、不清理不属于本会话的全局状态（`stash drop/clear`、`worktree prune`、`branch -D`）、不属于自己的文件留在原地。本地笔记不进提交：`.git/info/exclude` 加 `.pr-*.md` **和** `*.pr*.md`。

**8.3 生命周期**：见 §0.2（开工）与 §6.1（结束）——每轮 read back 后即释放，不等 mergeable / MERGED；分支 ref 保留作回溯锚点。

**8.4 已发布版本里发现原 PR 修不到位 → 新开 PR**：原 PR 已 merge/squash、closed PR 推新提交不会重开 review；复现基线直接用 `<upstream>/<BASE>`。

## 9. 提交规范

git 身份必须与目标仓库的既有提交 / CLA 约定一致（提交前核对 `git config user.name/user.email`，错了 `commit --amend` 重推）。Conventional Commits、祈使语气、≤72 字符；分支从 `<BASE>` 切、一分支一主题。`commit --amend` 只带**已暂存**改动：先 `git add` 再 amend，然后 `git show --stat HEAD` 核对文件数。

## 参考文件（按需读，不默认加载）

| 主题 | 文件 |
|---|---|
| 精简前完整正文（章节号一致，归档） | `full-guide-v2.1.0.md`（不作执行依据；其中 §0–§3 的内联数值已被 v2.3.1 废除） |
| 环境基线 / shell 卫生（pi-rust 时期，换仓库不适用） | `environment-baseline.md` · `windows-shell-hygiene.md` |
| 维护者画像 / 自审失效（pi-rust 时期历史证据） | `maintainer-review-profile.md` · `self-review-failure-modes.md` |
| 生命周期 / 并行取证 / 子代理 / 语义轴（通用流程） | `target-worktree-lifecycle.md` · `concurrent-session-forensics.md` · `subagent-worktree-constraints.md` · `semantic-axis-matrix.md` |
| 领域速查（pi-rust 时期） | `session-api-semantics.md` · `input-timing-contracts.md` · `transcript-layout.md` |

脚本（**先确认运行环境能用**）：
- `scripts/target-gc.ps1` — L0 回收，默认 dry-run。**需要 `pwsh`/`powershell`**；Linux 主机通常没有，`command -v pwsh` 为空就不要在流程里引用它，直接按 `target-worktree-lifecycle.md` 的手工判据做。
- `scripts/session-digest.py` — 会话 JSONL → 时间线。需要 `python3`。
