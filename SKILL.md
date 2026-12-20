---
name: codex
description: 派发子任务给 codex CLI:tmux 窗格跑可视 TUI(agent-team 布局),Stop hook(或 legacy notify)完成唤醒主会话并自动催写漏交的终报,不在 tmux 或两种回调都不可用时自动降级 exec 黑盒。任何 codex 派发、resume/fork 追问、并行批发、中途 queue 转向,动手前先加载本 skill 拿调用细则;用户 /codex <任务> = 把该任务包成简报交 codex 执行。
argument-hint: <要交给 codex 的任务描述>
---

# codex 派发细则

脚本:本 skill 目录内 `scripts/codex-tmux`,随目录分发、零安装。**下文所有 `codex-tmux` 均指 `bash <本 skill 目录绝对路径>/scripts/codex-tmux`**(加载本 skill 时目录已知,调用时自行展开为绝对路径;使用者若已将其 symlink 进 PATH,直呼亦可,非必需)。

依赖:bash≥4.4、tmux≥3.2、codex CLI、GNU coreutils;jq/node/python3 任一用于提取终报(全缺时终报只留原始 JSON 指针,流程不受影响)。

## 版本兼容性

- 已针对 Codex CLI **0.152.0** 与 **0.153.4** 测试。交付通道按探测选:**Stop 生命周期 hook 优先**(`hooks` 自 0.152 起为 stable 特性,脚本用内联 `-c hooks.Stop=[…]` + `--dangerously-bypass-hook-trust` 注入,payload 带 session_id/transcript_path/last_assistant_message),legacy `notify` 兜底(0.153.4 仍触发,但官方已标 legacy),两者都探测不到才降 `exec`。`CODEX_TMUX_DELIVERY=hook|notify` 可强制。
- **早停自动催写**:Stop hook 发现终报未落盘时回 `{"decision":"block"}`,codex 把催写文本当新一轮 prompt 继续(默认最多 2 次,`CODEX_TMUX_STOP_NUDGES`);codex 若真需要用户答复,按催写文本把问题写进 `<终报>.question.md` 即停止催写,窗格 state 停在 needs-input。实测:只回一句就停的任务被催 1 次后补齐终报并交付。
- 中途转向优先使用 0.152+ 原生 `codex queue`,不再依赖 brittle 的 `tmux send-keys`;大转向用 `--fork`(新线程继承上下文,不碰原窗格)。
- **目录信任框**:0.153.4 实测内联 `-c projects."…".trust_level` 仍不被采纳,未入册目录照样弹框(看门狗会代按,但多等几秒)。脚本默认 `CODEX_TMUX_PERSIST_TRUST=1` 启动前写入 `~/.codex/config.toml`。

## 标准调用(新任务)

简报落盘后,Bash `run_in_background`(退出自动唤醒主会话,不阻塞):

```
codex-tmux -t <任务名> -o <终报路径> -C <工作目录> --brief <简报文件> -- -c 'model_reasoning_effort="max"'
```

- 路径全绝对;不传 `-m`。bypass 沙箱、工作目录预信任(不弹信任提示)、(降级时)`--skip-git-repo-check` 均已内置,不重复传。
- 效果:tmux 分窗格跑真 codex TUI(首个右切 40%,cc 主窗格保留 60%;后续取 cx 区中位窗格奇偶交替分割,>2 窗格时 main-vertical 继续保持 cc 60% / cx 40%;每窗格独立边框色,标题钉死 `cx:<任务名>`、完成变 ✅,codex 改不掉),进度可视、可直接在窗格里插手对话;每个 turn 结束触发 Stop hook(或 notify),终报已落盘则写 `-o` 终报尾注(session-id、cwd、meta)并退出唤醒,窗格保留可续聊。
- 即使 Claude Code 运行环境被剥掉了 `TMUX` 环境变量,脚本也会通过 `tty` / 进程树反向定位当前 Claude 所在的 tmux pane,并在它旁边 split,避免窗格错放到其它 session 里看不见。
- 不在 tmux 时自动降级为 `codex exec` 黑盒等价形态(`-o` 语义不变)。
- hook 与 notify 都探测不到时,TUI 模式自动降级为 `exec` 模式,终报契约不变,只是无可见窗格。
- 可透传给 codex 的有用旗标(放 `--` 之后):`-i <图>` 附图;`--search` 开网页搜索;`--add-dir <目录>` 在 `CODEX_TMUX_BYPASS=auto` 沙箱姿态下追加可写目录;exec 模式下 `--output-schema <schema.json>` 让最终消息符合 JSON Schema。

## effort 纪律

- **每次调用(含 resume)必须显式传 `-c 'model_reasoning_effort="..."'`**,不依赖 config 默认——config 声称值与实际可长期背离(2026-07-12 实证事故:config 实为 medium 而文档称 max,历史任务全低档跑)。
- 默认 `"max"`;**简单机械任务(模板化改写、批量重命名、格式整理、照清单执行)显式降 `"medium"`/`"high"`**——不是思考越多越好,高 effort 更慢;判断类(设计、审查、debug、性能、并发)一律 max。
- 产出存疑时核实实际档位:`grep -m1 '"reasoning_effort"' ~/.codex/sessions/<日期>/rollout-*<session-id>*.jsonl`。模型走 `~/.codex/config.toml` 里的 `model`(脚本不传 `-m`;要临时换型号,把 `-m <slug>` 放 `--` 之后透传)。实际跑的型号看 rollout 里的 `"model"` 字段。

## 沙箱

- 本机默认 bypass(脚本内置 `--dangerously-bypass-approvals-and-sandbox`):本容器 bwrap 起不来,`-s workspace-write` 会让 codex 空手拒工(实证);环境本身已隔离。
- 中间档:`CODEX_TMUX_BYPASS=auto` 使用 Codex 0.152+ 的 `--approve-for-me`,保留 `workspace-write` sandbox 但自动审批,适合希望有沙箱又不愿手动点的环境。
- 他人环境不需要 bypass 时:`CODEX_TMUX_BYPASS=0` 改走 codex 默认审批/沙箱——窗格本来就是交互的,审批弹窗直接在窗格里人工处理。

## 简报与并行

- 简报自包含:合同/判据/上下文文件/产物路径全进 prompt,产物落盘 + 终报。
- **分层终报契约(每份简报照抄进交付要求)**:终报双文件——`<名>.report.md` 摘要 **≤50 行**(必含:判决/交付物清单/各门禁一行退出码/**任何军规触碰、偏离、未达标、自作判断**——偏离只许写在摘要正文,不许用"见附录"替代)+ `<名>.evidence.md` 附录(全部原始证据:门禁日志、grep 输出、数字详表)。唤醒后**只读摘要**,附录按需 grep/定点 Read,永不全文读;lastmsg 转储仅报告缺失时兜底。
- codex 执行命令慢:拆独立自包含子任务,一条消息批发 N 个后台任务,先完者先处理;批内不写同一文件、不抢同一 GPU/核区,真串行才链式。每任务独立 `-t`/`-o`;窗格没空间时自动转独立 window(`cx:<任务名>`)。

## resume 与 fork(小追问 resume;大转向 fork)

```
codex-tmux --resume <session-id|last> -t <任务名> -o <新终报> --brief <追问文件> -- -c 'model_reasoning_effort="max"'
codex-tmux --fork   <session-id|last> -t <任务名> -o <新终报> --brief <新简报>   -- -c 'model_reasoning_effort="max"'
```

- `--fork` = `codex fork`:复制原会话上下文开新线程,原窗格不必关(不共享 writer),原线程完整保留可再 fork;适合"沿用已读上下文换任务/换方向"。`--resume` 在原线程续写,适合小追问。两者 cwd 处理相同。

- **不传 `-C`** 即沿用原会话 cwd:脚本会从 rollout 反查会话最后记录的 cwd 并显式传给 codex(不能真靠"继承"——codex 拿进程当前目录与会话记录比对,不一致会弹交互式目录选择器,无人值守窗格永久卡住,2026-07-18 实证;反查失败会打警告并退回旧行为,此时用 `tmux send-keys` 选 "Use session directory" 解卡)。session-id 直接抄上一份终报尾部 `[codex-tmux] session-id` 行(兜底:按 workdir grep `~/.codex/sessions/<日期>/rollout-*.jsonl`,文件名尾段 36 位即 id)。
- `-c` effort 不随 session 持久,每次要传。
- **resume 前必须先关原窗格**:完成后保留的窗格仍持有该 session 的活跃 writer,直接 resume 会秒死 `thread … already has an active writer (code -32600)`;先 `codex-tmux kill <原pane|任务名>` 再 resume(关窗不损 resume,状态在磁盘 rollout)。小追问优先走 `queue`,不用重开会话;`--fork` 无此限制。

## 中途转向(向在飞窗格发消息)

在飞任务要插手(补指令、纠偏、改范围)时不重开会话,优先用 Codex 0.152+ 原生 queue:

```
codex-tmux queue <任务名> --message "<消息文本>"
# 或按 pane_id
codex-tmux queue %19 --message "<消息文本>"
```

脚本会从登记簿查找对应 session-id 并执行 `codex queue --thread <id> --message "..."`,消息在下一个工具边界注入,无需跟 TUI 重绘赛跑。

### legacy fallback: tmux 直打键盘

只有 `codex queue` 不可用(旧版 CLI)或窗格里的会话已离线时才手动打键盘。**三段式,Enter 必须单独一步**:

```
tmux set-buffer -b steer '<消息文本>'
tmux paste-buffer -d -b steer -t <pane_id>
tmux send-keys -t <pane_id> Enter          # 单独发;与 paste 同链连发会被吞
tmux capture-pane -p -t <pane_id> | tail -8   # 验证到达,不许盲发即走
```

- **Enter 吞没坑(2026-07-22 实证)**:bracketed-paste 结束序列未处理完时,紧跟的 Enter 被当作粘贴内容处理——消息滞留输入框,任务永远收不到。paste 与 Enter 必须分开;发完必 capture 验证。
- **paste 整段丢失坑(2026-07-22 实证)**:重度重绘中(长任务高频输出)的窗格,`paste-buffer` 可能整段无痕丢失(输入框与 scrollback 均无)。稳妥路径:`tmux send-keys -t <pane> -l '<消息>'` 直打 → capture 验证文本已入框 → 单独 Enter。
- 验证判据(两代 UI 二选一):旧版回显 `↳ <消息>` 或 "Messages to be submitted after next tool call";新版 TUI **静默排队**(2026-07-22 实证)——Enter 后输入框清空、无任何回显、任务不中断即=已入队,下个工具边界注入。标准流程=发前验"文本在框"、发后验"框已清空且任务未断";两者过即送达,勿因无回显反复重发(消息写成幂等通告体)。仍见 `› <你的文本>` 挂框则补一记 `send-keys Enter`。**挂框可延迟出现**:已入队的消息在轮次结束早于下个工具边界时会被吐回输入框,发送当下验证通过不等于永久送达,下次路过该窗格必复查一眼框内残文;幂等通告体保证补发无害。`codex queue` 路径没有这个问题。
- mid-turn 消息在下一次工具调用结束后注入;要立即打断先 `send-keys Escape`(慎用,中断当前动作)。
- 大转向仍按 resume 节重开会话,长 prompt 纠偏不可靠。

## 窗格管理(镜像 agent-team 登记/清理逻辑)

- `codex-tmux list`:列出登记窗格——pane_id、任务名、状态(运行中/完成/死亡)、位置、终报路径;每次先按现存 pane 对账清死条目。
- `codex-tmux kill <任务名|%pane_id|done|all>`:定向/批量关闭并注销(`done`=只关已完成,`all`=全关;重名时会列出候选并要求改用 `%pane_id`)。用户说"关掉某个/所有 codex 窗格"时用它,不要手拼 `tmux kill-pane`。
- **完成窗格停留的处理**:窗格默认完成后**保留**(为可续聊),这是默认态、不是 bug。三种清法——①读完终报随手 `codex-tmux kill done` 批量清已完成;②单次派发加 `--close` 完成即关;③嫌每次麻烦就 `export CODEX_TMUX_CLOSE_DONE=1` 全局默认完成即关。关窗不影响 resume(靠 session-id 从磁盘反查)。
- 登记簿:`${XDG_CACHE_HOME:-~/.cache}/codex-tmux/registry.tsv`(pane_id/任务名/终报/工作目录/启动时间/边框色)。

## 弹窗根治(无人值守窗格不被交互提示卡死)

codex TUI 的交互弹窗会让无人值守窗格永久卡住,进度停滞。分两道处理:

- **脚本已内建(默认开,无需加参数)**:bypass 姿态带 `--dangerously-bypass-approvals-and-sandbox`(+探测支持时 `--dangerously-bypass-hook-trust`)关审批/hook 类弹窗;**目录信任对话框需单独处理——0.140 与 0.153.4 两次实证:信任检查只读 config.toml,内联 `-c projects."…".trust_level` 不被采纳**,cwd 不在册即弹 "Do you trust the contents of this directory?"。脚本默认(`CODEX_TMUX_PERSIST_TRUST=1`)启动前把 workdir 信任条目幂等写入 `~/.codex/config.toml`(mkdir 锁防并发重复表头;内联 `-c` 保留作前向兼容);设 0 则只靠下面的看门狗代按。**启动进入看门狗**:spawn 后每轮核验"任务已真正进入执行"(TUI 活动样式或本次启动后记录该 workdir 的 rollout 落盘),未进入且屏上是已知阻塞样式(目录信任/`Press enter to continue`/resume 目录选择器)则自动 Enter(≤5 次,现场追记 `<终报>.entry.log`);`CODEX_TMUX_ENTRY_TIMEOUT`(默认 120s)内仍未进入 ⇒ state=failed、exit 2 大声失败——"窗格停在弹窗上但状态永远 running"的静默卡死已根治。`CODEX_TMUX_BYPASS=0` 走 codex 原生审批时弹窗正常出现且看门狗不代答——窗格本来就是交互的,人工作答或 `--timeout` 兜底。
- **建议写进 `~/.codex/config.toml`**(用户机器级设置,非本 skill 分发内容;各人 config 含自有 provider/base_url,勿提交进任何仓库):

  ```toml
  check_for_update_on_startup = false      # 关启动版本更新提示

  [notice]
  hide_rate_limit_model_nudge = true       # 关限流时的换模型建议
  hide_full_access_warning = true          # 关 bypass 沙箱的全权限警告
  ```

- **核选项**:某任务完全不需可视/插手时,`CODEX_TMUX_MODE=exec` 走 `codex exec` 非交互模式,架构上不可能提问(代价=黑盒,无窗格、不能中途对话)。

## 失败样态与排障

- 窗格死亡未完成 → exit 2:现场保留在死窗格 + `<终报>.pane.log`;notify 原始 JSON 在 `<终报>.notify.json`。
- 启动期未进入(阻塞弹窗自动确认 5 次仍未进入,或未知卡屏)→ exit 2:state=`entry-timeout`,现场 `<终报>.pane.log` + 被按掉的屏幕在 `<终报>.entry.log`。
- `--timeout <秒>` 到点 → exit 124:codex 本体继续跑,稍后自查 `<终报>.done` / `.notify.json`。
- 辅件全在终报同目录:`.brief` `.launch.sh` `.hook.sh` `.hook.log` `.notify.sh` `.notify.json` `.nudge`(催写次数)`.question.md`(codex 留给用户的问题)`.done` `.pane.log` `.stamp`。
- 环境自检:`codex doctor` 与 `codex features list`(hooks 应为 stable true)。

## 旋钮

- 环境变量:`CODEX_TMUX_MODE=pane|window|exec`、`CODEX_TMUX_LAYOUT=main-vertical|none`、`CODEX_TMUX_PANE_WIDTH`(首切 cx 宽,默认 `40%`)、`CODEX_TMUX_MAIN_WIDTH`(cc 主窗格宽,默认 `60%`)、`CODEX_TMUX_BYPASS=1|auto|0`(默认 1)、`CODEX_TMUX_CLOSE_DONE=1`(全局默认完成即关窗格,免每次加 `--close`;续聊靠 session-id 反查不依赖窗格存活,关窗无损 resume)、`CODEX_TMUX_ENTRY_TIMEOUT`(启动进入看门狗窗口秒数,默认 `120`)、`CODEX_TMUX_PERSIST_TRUST=1|0`(默认 1,启动前把目录信任写入 `~/.codex/config.toml`;0 只用内联 `-c`,0.153.4 会弹框)、`CODEX_TMUX_DELIVERY=auto|hook|notify`(交付通道,默认 auto)、`CODEX_TMUX_STOP_NUDGES`(终报缺失时 Stop hook 催写上限,默认 2,0 关)、`CODEX_HOME`(session 反查,默认 `~/.codex`)。
- 单次:`-w`=独立 window;`--close`=完成即关窗格;`--timeout <秒>`;`--fork <id>`。
- 会话名:codex 只能在 TUI 里 `/rename <名>`,没有启动旗标;取了名后 `codex queue --thread <名>`、`codex resume <名>` 可直接用名。脚本仍按 session-id 反查,不依赖此项。

## 用户 /codex <任务> 直呼时

把 <任务> 扩写为自包含简报(判据、上下文、产物路径齐全)落盘,按标准调用派发;机械任务降档 effort。派发后照常推进自己的主线工作,唤醒后读终报向用户汇报。
