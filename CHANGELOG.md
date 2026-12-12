# Changelog

All notable changes to this project are documented here. The format follows Keep a Changelog and the project uses semantic versioning.

## [Unreleased]

No unreleased changes yet.

## [0.31.15] - 2026-12-12 — 接手面死路径按「现场」解析

- **fix(lint)**: `sp_takeover_lint` 的相对路径不再只按 ssot 根解析：线页状态行里的「现场」目录（文件则取 dirname）一并作为基准。此前把线页引用**自己项目仓**的 `tools/*.py` 全报成死路径（25 页里 23 处误报占 18 处）
- **feat(lint)**: `SKIP_MARK` 补 `已删`/`清理`/`删除`——描述「按用户令删除」的历史行不需要再核路径
- 效果：真实死路径 23 → 0（含 6 处线页指针修正），`--strict` 也干净

## [0.31.14] - 2026-12-12 — 「0 条不等于通过」统一落地 + 注入包优先

- **feat(cli)**: 新增 `reject_empty(label)`，空输入/空结果统一按仪器失败 `rc=2` 报，不再静默当成功
- **fix(convert)**: `sp_convert` 转 `--src dsh` 时把 `sp_dsh.main()` 的返回码透传；`0 个待转换` / `0 个成功转换` 均返回 2（此前落到 0，覆盖审计会把「没读到」说成「没有新会话」）
- **fix(opencode)**: 会话列表为空时返回 2（v2 库迁移后老表为空，正是这条静默假绿的源头）
- **fix(handoff)**: handoff 缺失或内容为空返回 2，不再只打印一行后落 0
- **fix(semantic)**: 向量包注入（daemon 内存包 / 测试夹具 `_PACK_OVERRIDE`）存在时不再按磁盘 pack 重建/覆盖

## [0.31.13] - 2026-11-28 — cold acquire 夹具确定性化

- **fix(test)**: cold acquire 用例改用依赖注入假解释器，首次 probe 必失败、lease 出现后转 ready；真实 socket 热路径由独立用例覆盖，消除 CI 嵌套子进程网络差异

## [0.31.12] - 2026-11-28 — acquire CI 诊断

> 注意：v0.31.12 tag/main CI 仍因 Bash 子进程 cold connect 超时失败，请使用 v0.31.13；tag 未移动。

- **diag(eg2)**: acquire 增加 `SSOT_EG2_ACQUIRE_DEBUG=1`，失败时输出 Python socket probe 的完整 stderr；默认行为不变

## [0.31.11] - 2026-11-28 — acquire 探针 stdin 解耦

> 注意：v0.31.11 tag/main CI 仍因 cold acquire 失败，请使用 v0.31.12 获取诊断；tag 未移动。

- **fix(lifecycle)**: semantic/eg2 acquire 的就绪探针从 heredoc 改为 `python -c`，与 CI 已验证的 socket probe 完全一致，消除 stdin/heredoc 环境差异

## [0.31.10] - 2026-11-28 — CI acquire 解释器隔离

> 注意：v0.31.10 tag/main CI 仍因 acquire heredoc 探针失败，请使用 v0.31.11；tag 未移动。

- **fix(test)**: cold acquire 用例显式钉 `SSOT_PYTHON=sys.executable`，并在同一环境先跑 socket probe；区分 CI 探针失败与 acquire 脚本失败

## [0.31.9] - 2026-11-27 — acquire 固定计数超时

> 注意：v0.31.9 tag CI 仍因 cold acquire 失败，请使用 v0.31.10；tag 未移动。

- **fix(lifecycle)**: semantic/eg2 acquire 改用固定 0.25s/0.5s 计数循环，不再依赖可能继承自环境的 `SECONDS`；补 `SECONDS=1000` 回归

## [0.31.8] - 2026-11-27 — 生命周期脚本解释器路由

> 注意：v0.31.8 tag/main CI 仍因 acquire 的 `SECONDS` 循环受环境污染失败，请使用 v0.31.9；tag 未移动。

- **fix(lifecycle)**: semantic/eg2 acquire 与 reaper 统一按 `SSOT_PYTHON → PATH python3 → /usr/bin/python3` 解析解释器，不再硬编码 Homebrew 路径；补 PATH 解析回归

## [0.31.7] - 2026-11-27 — eg2 acquire 就绪探针加固

> 注意：v0.31.7 tag/main CI 仍因脚本回退到 CI 不匹配的 Python 失败，请使用 v0.31.8；tag 未移动。

- **fix(eg2)**: acquire 的就绪检查从 `curl /health` 改为 Python TCP socket，与 semantic 一致；去掉 CI curl/代理环境差异，保留 1s 超时与 60s 默认 acquire 窗口

## [0.31.6] - 2026-11-27 — CI cold acquire 确定性握手

> 注意：v0.31.6 tag/main CI 仍因 acquire 的 curl 探针失败，请使用 v0.31.7；tag 未移动。

- **fix(test)**: cold acquire 用例改为先启动 acquire、等 lease 出现，再启动假服务；移除 sleep/守护线程竞态，CI 可复现

## [0.31.5] - 2026-11-27 — CI 夹具 spawn/ready 解耦

> 注意：v0.31.5 tag/main CI 仍因 cold acquire 夹具失败，请使用 v0.31.6；tag 未移动。

- **fix(test)**: eg2 cold acquire 用例不再在守护线程里阻塞等 ready；线程只 spawn 并立即发事件，主线程等 spawn 后再跑 acquire，最后独立断言 ready，消除被吞线程异常与隐藏时序

## [0.31.4] - 2026-11-27 — CI acquire 超时夹具修复

> 注意：v0.31.4 tag/main CI 仍因 cold acquire 夹具失败，请使用 v0.31.5；tag 未移动。

- **fix(test)**: eg2 cold acquire 用例的超时从 3s 放宽到 10s、子进程总超时 20s，避免 CI 慢启动时假服务尚未就绪；产品默认 60s 不变

## [0.31.3] - 2026-11-27 — CI 测试夹具修复

> 注意：v0.31.3 tag/main CI 仍因 cold acquire 夹具 3s 超时失败，请使用 v0.31.4；tag 未移动。

- **fix(test)**: eg2 生命周期假服务改用 `python -S` 跳过 site 启动，就绪窗口 2s→5s，子进程早退时带出 stderr；修复 GitHub macOS Python 3.12 runner 上的启动竞态

## [0.31.2] - 2026-11-27 — 语义生命周期与信任硬化

> 注意：v0.31.2 tag CI 因上述测试夹具失败，请使用 v0.31.3。

- **feat(semantic)**: `sp_semantic` 首次查询自动唤醒 daemon，空闲 30 分钟回收；新增 `sp_semantic_daemon/acquire/reaper/observe/summary` 与 macOS `install-semantic.sh`，活跃连接不误杀，保留 oneshot 降级
- **fix(semantic)**: acquire timeout 统一规范化为整数，避免 `20.0` 触发 Bash 整数比较错误导致首次冷查询降级；补小数环境值回归
- **feat(eg2)**: 嵌入服务 `:8399` 支持租约懒启动 + 30 分钟空闲回收；`ssotlib.index.embed` 自动 acquire 并在断线后重试一次；hooks/opencode/pi 不再直接 spawn llama-server，新增 acquire/reaper 与生命周期测试；reaper 只清理超龄残留租约（避免冷启动竞态），服务在跑但租约消失时显式回收
- **obs(ssot_check)**: 新增 `[semantic-idle]`，显示 24h/7d 唤醒、回收、跳过活跃、失败与当前 idle 状态；手工停服（`SSOT_SEMANTIC_REAP_MANUAL=1` 或 `manual-reaps.json`）不计入 idle 统计
- **fix(semantic)**: daemon 按 active DB + 同版本 pack 指纹原子换代；SIGTERM 先停止接单再 drain；reaper kill 前终检租约/连接；观测改滚动 24h，fallback 分母包含全部尝试
- **fix(secrets)**: 长 `sk-` token 不再截断残留；完整 PEM block 全替换；上下文关键词增加词边界，避免 `tokenizer` 误升 medium
- **fix(coldstart)**: 修复 macOS bash 3.2 下 `$VAR` 紧跟全角标点的 unbound variable，新增最小实例与静态回归
- **test**: 新增 daemon 生命周期与 idle 观测回归；kit manifest 登记新工具/安装器/测试

## [0.31.1] - 2026-11-24 — 维护流程分级（docs-only 不再跑全量）

- **docs**: 新增 `docs/MAINTENANCE.md`：A 文档 / B 工具 / C 发版 / D 实例内容四级，明确每级必跑/不必跑的闸、批量顺序、CI 异步与停止规则
- **docs(CONTRIBUTING)**: 「Run the full local gate」改为按变更级别选闸；docs-only 只跑 release-check/public-audit/shell_strict，发布前 preflight 一次
- **README**: 文档索引补 MAINTENANCE

## [0.31.0] - 2026-11-24 — 冷启动操作手册与自检脚本

- **docs**: 新增 `docs/COLDSTART.md`：四条断链（指令/工具、双索引、解释器、预算）+ 60 秒自检 + 升级后顺序 + 故障表；README / QUICKSTART / UPGRADE / SEMANTIC 已互链
- **feat(scripts)**: 新增 `scripts/coldstart-check.sh`（只读、五查）：解释器 numpy / boot-START 引用非 legacy / S2 active 索引 / MEMORY 预算 / 线页过期与状态词；`--strict` 把警告判失败
- **fix(instance/START.md)**: 模板里的 `tools/kb_search.py` 改为 `tools/sp_semantic.py`；旧实例内容层不会被 update 覆盖，需要手工或迁移脚本更新
- **docs(QUICKSTART)**: 删除“手工 `cp tools/*.py`”步骤（会漏 `ssotlib/index/` 子包），改为由 `setup.sh` 递归同步；故障表补 numpy/子包两条
- **skills**: `ssot-ops` 增加「0 开工自检」与解释器/legacy 红线；`ssot-toolbox` 增加冷启动自检入口与两条坑

## [0.30.11] - 2026-11-23 — ssot_check 报告变量遮蔽修复

- **fix(ssot_check)**: `[install-drift]` 里 `stale` 列表覆盖了主流程的「过期线页」`stale`，`--report` 生成时 `", ".join()` 收到 tuple → `TypeError`（steward 每轮 report 都失败）。变量改名 `stale_items`；新增带过期线页的 `--report` 回归
- **test**: `test_ssot_check_main` 23 个用例

## [0.30.10] - 2026-11-23 — 修复工具补完 + secrets 单测

- **feat(sp_s0repair)**: 新增 `--redo-fallback`（对已退化的 `sk-REDACTED` 再用语料找一次精确原串）与 `--restore-originals`（按 manifest 前哈希从 harness 原件恢复 S0）
- **perf(secrets)**: `classify` 改为 O(n) 字面量查找（267MB 转录 56s → 3.7s），`sp_s0scrub` 加 ripgrep 文件级预筛（5.8GB/2 万文件 → 273 候选，9s）
- **test**: 新增 `test_secrets.py`（high/medium/low、词边界、白名单、向后兼容）

## [0.30.9] - 2026-11-23 — 第五批反馈：同步 P0 + 扫描分级 + 检索/采集缺口

- **fix(P0/安装)**: `setup.sh`/`update.sh` 改用 `cp -R` 递归同步 `tools/ssotlib/`（含 v0.30 的 `index/` 子包）。此前只拷 `*.py`，全新安装与升级都会缺子包 → `sp_semantic` ImportError
- **feat(install-drift)**: `ssot_check` 新增 `[install-drift]`：对比 kit 的 `ssotlib` 树，缺文件阻断；steward.sh 内容差异只警告（本地定制合法）
- **test(preflight)**: 新增「删掉子包 → update → 必须恢复 + 可 import」的升级冒烟
- **fix(P1/文档)**: `UPGRADE.md` 改为与实际一致的同步清单表；明确 `steward.sh` 由 install-steward.sh 管理、`session-gate.sh` 不由本仓提供
- **feat(P2/扫描)**: 新增 `ssotlib/secrets.py` 分级（high/medium/low）：
  - `sk-` 加词边界，`task-<hex>` / `ask-at-poorest` / `hard-disk-*` 不再误报
  - 短 `sk-<hex>` 仅在 `api_key|token|secret|authorization` 上下文升 medium；无上下文为 low
  - `sp_s0scan --unique` 按 sha256 聚合（脱敏前缀/次数/文件数/harness/置信度）
  - `sp_s0scrub --level high|medium|all`（默认 high）、`--allowlist`（sha256）、`--rotate-list`
  - `sp_index` 隐私闸改用分级 high，修掉 10 个正常 S1 源被误挡
  - 实例 steward 镜像后自动 `sp_s0scrub --scope s0 --level medium`（rsync 会带回密钥）
  - 新增 `sp_s0repair`：修复 2026-11-22 旧 scrub 的「词尾」误伤（精确找回 + `sk-REDACTED` 退化）
- **feat(P3/检索)**: `sp_recall` 默认分词 AND（顺序不限），`--phrase` 整串、`--regex` 正则；输出标注模式
- **feat(P4/采集)**: `sp_drafts --backfill`：反扫 S1，列出有内容但无草稿的会话（只读）
- **test**: kit 测试 24 个（新增 secrets/scan/repair/recall/drafts/install-drift）

## [0.30.8] - 2026-11-22 — 新增 sp_s0scrub（证据层就地脱敏）

- **feat(sp_s0scrub)**: `sp_s0scan` 只能报命中，不能消除。新工具按 `ssotlib.ingest.SECRET_RX` 就地替换为 `[REDACTED-SECRET]`：默认 dry-run、`--apply` 才落盘；范围默认**整个 evidence/**（S0 + S1 raw.jsonl 副本 + transcript）；保留 mtime（避免增量全量重转）；JSONL 逐行校验后才写；每次写清单（只有路径/计数/前后 sha256）
- **fix**: 实测「只清 S0」会漏 43% —— S1 `raw.jsonl` 逐字副本另有 855 处 / 59 文件（A574）
- **test**: 新增 `test_sp_s0scrub.py`（dry-run/幂等/JSONL 跳过/mtime/清单/scope）

## [0.30.7] - 2026-11-22 — 覆盖率冲 90% 带出的五个修复

- **fix(sp_convert / sp_dsh)**: 增量判变把带小数的源 mtime 与只到秒的 `converted_at` 直接比，同一秒内写完再转的会话每次都判变（增量空转）。取整到秒再比
- **fix(ssot_check)**: `citation_stats` 在缺 `knowledge/assertions.md` 的新实例上直接 `FileNotFoundError`；改为返回 (0,0)。另修 `pending` 变量被 `pending-index` 字典覆盖——`--strict` 会 `dict > int` 崩，`--report` 的 inbox 数字会打成字典
- **fix(sp_mail)**: `--flush` 被放在 `if a.send` 里面，帮助里却写「重发队列」（用户不加 `--send` 就静默不执行）。移到 `--send` 判断之前
- **fix(sp_exit)**: `--retire/--verify` 指向不存在的清单会直接 traceback；改为打印「清单读不到」并返回 2
- **test**: 本机覆盖率 86.5% → **90.1%**（103 个测试文件）

## [0.30.6] - 2026-11-22 — sp_candidates 审阅表对缺字段证据的健壮性

- **fix(sp_candidates)**: `run()` 写 review.md 时直接取 `e['session']/e['line']/e['role']/e['quote']`。账本里若有早期/外部写入的证据缺 `quote`，整次抽取会在写审阅表时 `KeyError`（候选已入账、审阅表却没生成）。改为 `.get()` 带默认值
- **test**: 本机覆盖率 84.0% → **86.5%**（98 个测试文件；新增 candidates 主循环 / LLM 簇 / daemon 协议 / skilltrim 四组）

## [0.30.5] - 2026-11-22 — sp_triage 返回值形状修复（测试带出）

- **fix(sp_triage)**: `extract` 的两条「0 候选」分支把 `write_table()` 的 `(dst, rows)` 直接赋给了 `dst`，返回值变成嵌套二元组。调用方按 `(dst, items, state)` 解包会拿到元组当路径。改为 `dst, _rows = write_table(...)`
- **test**: 本机新增 8 个测试文件（notify / llm_eval / ocgo_ak / subagent / winjob / triage / llm 引擎 / semantic hybrid），覆盖率 77.7% → 84.0%（本机私有，不进 kit 子集）

## [0.30.4] - 2026-11-22 — 入口冒烟测试的 CI 隔离修复

- **test(sp_convert)**: 测试里只隔离了 `pending.SSOT/MARK`，没有隔离模块常量 `LOCK`（import 时算死）→ CI（`HOME` 下无 `~/ssot`）报 `FileNotFoundError: .../pending-index.json.lock`。补 `LOCK` 的保存/恢复，并用空 `HOME` 预演通过
- **chore**: 两处 convert 测试统一隔离 pending 状态，避免污染真实 `pending-index.json`

## [0.30.3] - 2026-11-22 — 恢复 sp_llm 旧 API 与预算/CLI（半截重构修复）

- **fix(sp_llm)**: 新引擎（run/run_json）替换了旧 `run_llm`，但 7 个下游工具（detect/select/investigate/eval/distill/distill_batch/extract）仍 import 旧名 → 全部 ImportError。补回 `run_llm(prompt, schema_path, tag=, model=)` 兼容层（走 run_json + schema.required 校验 + ZB_LLM_MOCK）、`--ping/--selftest` CLI、`_budget/_log`（ZB_LLM_BUDGET 生效）
- **test**: `sp_llm_test.sh` 的预算/自测两段恢复通过；`test_p2_smoke.py` 7 个 LLM 工具恢复可启动

## [0.30.2] - 2026-11-22 — P0 工具测试带出的三个 bug

- **fix(sp_assert_ingest)**: `alloc()` 在分类之前引用未定义的 `keep` → 一跑就 `NameError`（断言导入从未真正工作）；`existing()` 兼容文件以 `## A001` 开头（首块不会漏）
- **fix(sp_mail)**: `MCP()` 构造移到 try 内——MCP 服务没起时邮件进待发队列，不再直接丢
- **feat(steward_freshness)**: 支持 `SSOT_ROOT` 覆盖，便于用临时根做回归
- **test**: `test_sp_purify.py` 随包（提纯器护栏：只追加、remap 显式、备份、单调）

## [0.30.1] - 2026-11-22 — 测试跳过协议（77）+ 语义测试不再假绿

- **test(runner)**: `run_all.sh` 支持退出码 **77 = SKIP**（显性跳过），0=PASS、其它=FAIL；两套 runner 同协议
- **test(semantic)**: `test_sp_semantic_sid.py` / `test_sp_semantic_status.py` 缺 numpy 时改用 77，不再用 `sys.exit(0)` 冒充通过（A562）
- **feat(manifest)**: `tests_shipped` 纳入这两个测试（17/17 同步）

## [0.30.0] - 2026-11-22 — 测试体系：入口冒烟 / 静态闸 / 口径回归 / 每晚跑

- **fix(session_io)**: S1 的 `kind=tool_result` / `kind=meta` 不再算人类消息（此前 CC 会话 15 条被数成 630 条，转生 C5 覆盖率失真）；`SYSTEM_MARKERS` 补本机注入面（paseo-system / ssot-context / SSOT 提醒 / 时间戳 / skill 正文）
- **test**: 新增 `test_session_counts.py`、`test_sp_convert_entry.py`、`test_sp_compile.py`、`test_sp_search.py`、`test_sp_dsh.py`、`test_sp_rebirth_check.py`、`test_steward_visibility.py`、`undefined_names_test.py`
- **test(semantic)**: 缺 numpy 时用 `unittest.SkipTest` 而不是 `sys.exit(0)`——exit 0 在 runner 里等于 PASS（A562）
- **feat(ssot_check)**: 新增 `[tests]` 行：最近一次全套回归的 pass/fail 与覆盖率基线，失败计入「需处理」
- **feat(kit_check)**: `kit_manifest.tests_shipped` 驱动测试同步，`--sync` 一并复制共享测试；核验输出「文件 N/N · 测试 N/N 一致」

## [0.29.1] - 2026-11-22 — 修复 sp_convert 入口 + 入口冒烟闸

- **fix(sp_convert)**: 恢复被分层重构误删的模块级常量块（`VAULT` / `SRCS` / `CUR_SRC` / `S0` / `S1` / `CONVERTER`）与 `contract_schema()` / `lstr()`。此前库测试全绿，但 `main()` 一跑就 `NameError`，steward 的三条转换（qoder/cc/pi）静默失败 29.5 小时（A561）
- **fix(sp_subagent)**: 补 `from ssotlib import cli`——`cli.warn_once` 在坏 JSON 行路径上是未定义名字（同类潜伏雷，由新静态闸抓到）
- **test**: 新增 `tools/tests/undefined_names_test.py`（标准库 `symtable` 扫全部工具与 `ssotlib` 的未定义名字）与 `tools/tests/test_sp_convert_entry.py`（临时目录 + 最小 cc 会话真跑 `main()`，断言 S1 五件套）
- **feat(ssot_check)**: 新增 `[steward]` 行——读 `alerts/steward.log` 最近一轮，有 traceback 即计入「需处理」；守值失败不再只躺在日志里

## [0.29.0] - 2026-11-20 — 异常处理第四批：探测语义

- **feat(cli)**: 新增 `cli.probe_warn`——探测失败分级：未安装/未运行（`FileNotFoundError` / `ConnectionRefusedError`）静默，超时/权限/协议错才告警一次
- **refactor(probe)**: `fingerprint.llama_version`（版本探测）、`sp_embed_bench.health`（健康探针）、`sp_index.git_commit`（仓库状态）改用分级告警；不再把所有失败都当「没在跑」
- **test(cli)**: `probe_warn` 四档（未安装/未运行/超时/权限）有回归

## [0.28.0] - 2026-11-20 — 异常处理第三批：损坏状态可见

- **feat(store)**: 新增 `read_json_strict(path, default, label)`——**文件不存在**→静默默认（正常情形）；**存在但解析失败**→默认 + `warn_once`
- **refactor(state)**: 断言编号分配状态、断言 sidecar、bootstrap/迁移状态、索引策略、`active.json` 指针、实例契约改用严格读；损坏时仍能回退，但不再无声
- **test**: 新增 `test_corrupt_state_warns.py`（损坏告警一次 / 缺失静默 / 合法不告警）

## [0.27.0] - 2026-11-20 — 异常处理第二批：坏行计数

- **feat(parse)**: `sp_candidates`（候选账本）、`sp_triage`（账本两处读取）、`sp_retire_candidates`（检索日志）、`sp_subagent`（子 agent 转录）、`sp_recall`（S1 扫描）、`sp_export`（meta 读取）遇到坏 JSON 时计数并用 `warn_once` 报到 stderr——不再静默跳过
- **行为不变**: 坏行仍被跳过（不中断整批）；干净数据不产生任何新输出（`--json` 的 stdout 不受影响）
- **test**: 新增 `test_bad_lines_warn.py`（坏行计数、`warn_once` 去重、干净输入零输出）

## [0.26.0] - 2026-11-20 — 异常处理第一批：状态写入与遥测

- **feat(cli)**: 新增 `cli.warn_once(key, msg)`——同一 key 每进程只警告一次（可见但不刷屏）
- **fix(state)**: `sp_index.write_build` / `sp_exit.touch_build` 的写失败不再静默：抛 `cli.InstrumentError`（退出码 2）。BUILD 清单写不进去却继续，等于索引状态说谎
- **fix(telemetry)**: `sp_semantic` / `sp_search` / `sp_classify` / `sp_exit` / `sp_dispatch` / `sp_assert_meta` / `sp_mail` 的日志与通知失败改为 `warn_once` 打到 stderr——主流程仍不受影响
- **test(cli)**: `warn_once` 去重行为有回归

## [0.25.0] - 2026-11-20 — argparse 收口

- **refactor(cli)**: 56 个工具（含未发布的私有工具）的 `argparse.ArgumentParser(epilog=..., formatter_class=RawDescriptionHelpFormatter)` 改为 `ssotlib.cli.base_parser(epilog=..., root=False)`；工具自己的参数一个不动
- **fix(test)**: `bootstrap_capture_optional_test.sh` 用 importlib 加载 `sp_bootstrap` 时补 `sys.path`（新依赖 `ssotlib`）
- **验证**: 迁移前后逐工具对拍 `--help`，56/56 输出与退出码逐字节一致

## [0.24.1] - 2026-11-20 — bash 3.2 兼容修复

- **fix(shell)**: `$VAR` 紧跟中文/全角标点时改用 `${VAR}`。macOS 自带 bash 3.2 会把全角字符算进变量名，配合 `set -u` 直接 `unbound variable`；CI 用的正是 `/bin/bash`，本机 Homebrew bash 5 不复现
- 顺手修掉同类隐患：`scripts/install-pi-extension.sh`、`scripts/install-service.sh`、`tools/serve_embed.sh`、`scripts/session-gate.sh`、`tools/tests/shell_strict_test.sh`

## [0.24.0] - 2026-11-20 — shell 失败模式收口

- **fix(shell)**: `scripts/session-gate.sh` 与 `tools/steward.sh` 加 `set -euo pipefail`；steward 里可能返回非零的 AND-list 改成 `if`（否则 `set -e` 会在「文件不存在」时误杀值守）
- **docs(shell)**: 三个 hooks 明确标注 fail-open 例外——不设 `set -e`，避免 `[ -f x ] && exit 0` 在文件缺失时终止 hook、反而阻塞用户会话
- **test(shell)**: 新增 `shell_strict_test.sh`：非测试脚本必须 `set -e`；fail-open 例外必须带说明注释，例外数固定为 3（新增要改测试并写理由）

## [0.23.0] - 2026-11-20 — 采集线收口：ingest 共享件

- **refactor(lib)**: 新增 `tools/ssotlib/ingest.py`——密钥脱敏（`SECRET_RX`/`scrub`）、内容归一（`norm_content`）、时区（`local`）、丢弃类型（`DROP_TYPES`）
- **refactor(tools)**: `sp_archive` / `sp_recall` / `sp_s0scan` / `sp_subagent` 不再反向 import `sp_convert`；`sp_convert` 改为引用共享件
- **fix(test)**: ingest 回归里的示例密钥/路径改为拼接构造，避免被 public-audit 当成真实凭据/本机路径
- 至此采集/索引/断言三条线的 `tools → ssotlib` 方向全部成立（仅剩实验性 LLM 簇内部互 import）

## [0.22.1] - 2026-11-20 — 测试去宿主依赖

- **fix(test)**: `test_ssotlib_sources.py` 不再断言「本机必须有 harness 数据」（CI 上 `discover()` 返回空）；改为形状断言 + 用临时目录喂 `ROOTS` 的确定性用例
- 0.22.0 的代码本身无问题，仅该测试在干净机器上会失败

## [0.22.0] - 2026-11-20 — 采集线去环：sources / session_io / 嵌入调用

- **refactor(lib)**: 新增 `ssotlib/sources.py`（会话源发现，原 `sp_sources`）与 `ssotlib/session_io.py`（会话读取唯一入口：CC/Codex/S1 三形状 + 系统注入过滤）
- **refactor(tools)**: `sp_archive` / `sp_recall` 改用 `ssotlib.sources`；`sp_line_split` / `sp_rebirth_check` / `sp_rejects` 改用 `ssotlib.session_io`；`sp_sources.py` / `sp_session_io.py` 降为薄壳
- **refactor(llm)**: `sp_assert_ingest` / `sp_llm_distill_batch` / `sp_llm_eval` / `sp_llm_gate` / `sp_pick_chunks` 的 6 处 `importlib` 加载 `sp_semantic` 改为 `ssotlib.index.embed`（不再为一个 `embed` 拉起 965 行检索器）
- **行为不变**: `sp_sources --json` 与迁移前逐字节一致；会话三形状/系统注入统计有回归

## [0.21.0] - 2026-11-20 — 索引线去环：policy / fingerprint / pending / chunking

- **refactor(lib)**: 新增 `ssotlib/policy.py`（索引生命周期策略）、`ssotlib/fingerprint.py`（嵌入环境指纹）、`ssotlib/pending.py`（采集→索引交接核心）、`ssotlib/index/chunking.py`（切块）
- **refactor(tools)**: `sp_index` / `sp_coverage` / `sp_classify` / `sp_exit` / `sp_retire_candidates` / `sp_embed_bench` / `sp_convert` / `sp_assert_audit` 改用共享件；`sp_policy.py` / `sp_fingerprint.py` 降为兼容薄壳，`sp_pending.py` 只剩 CLI
- **fix(arch)**: 去掉 `sp_assert_audit → sp_index` 的重依赖（只为一个 `chunk_file` 导入 1185 行索引器）
- **行为不变**: `sp_index --plan --json`、`sp_pending --decide --json`、`sp_coverage --json`、策略摘要/硬件指纹与迁移前逐字节一致

## [0.20.0] - 2026-11-20 — 分层重构 0.20：断言与候选共享件

- **refactor(asserts)**: 新增 `tools/ssotlib/asserts.py`——断言解析（A 编号/状态/标签/取代）、`ids()`/`numbers()`、体检计数 `lint()`、预留编号；`sp_assert_lib.py` 降为兼容薄壳
- **refactor(candidates)**: 新增 `tools/ssotlib/candidates.py`——归一化/指纹/2-gram/jaccard/重叠系数/极性（先否后肯）/句子切分
- **refactor(tools)**: `ssot_check` 断言体检、`sp_assert_alloc`、`sp_compile`、`sp_assert_audit`、`sp_assert_meta`、`sp_index`、`sp_candidates` 改用共享件，删掉 4 处本地 `^## A` 解析；`sp_candidate_dedup` 不再 importlib 加载 `sp_semantic`（改用 `ssotlib.index.embed`）
- **test**: 新增 `test_ssotlib_asserts.py` / `test_ssotlib_candidates.py`（含单一真相守卫）；`test_sp_embed_autotune.py` 的 5% 并发策略改为纯函数用例，端到端不再依赖计时噪声（修既有 flake）

## [0.19.2] - 2026-11-20 — 测试可移植性修复

- **fix(test)**: `test_ssotlib_index.py` 在无 numpy 的环境不再报错——向量包**写**路径（纯标准库）始终测，读/增量/压实与 `sp_semantic` 导入按 numpy 可用性跳过。CI 的 Python 3.12 没有 numpy，0.19.1 因此 3 个用例 error
- **fix(test)**: kit 的 `run_all.sh` 失败时输出末尾 20 行（原 5 行会把 traceback 截掉，排障得重跑）

## [0.19.1] - 2026-11-20 — 分层重构 0.19.x：索引层共享件

- **refactor(index)**: 新增 `tools/ssotlib/index/`——`layout.py`（版本目录 / active 指针 / 根 BUILD 清单）、`embed.py`（doc/query 前缀成对 + 批量/单条嵌入）、`pack.py`（向量包构建 / 增量 / 压实；numpy 惰性导入，安装面仍是纯标准库）
- **refactor(tools)**: `sp_index` 不再 `from sp_semantic import build_pack`（工具互 import 少一处）；`sp_semantic` 的版本解析、嵌入、向量包改引用共享件，保留 `_PACK_OVERRIDE` 注入点与既有函数名
- **test(index)**: 新增 `test_ssotlib_index.py`——legacy 兜底、active 原子切换、根清单字段合并、向量包 noop/append/rebuild 三条路径、嵌入服务调用、sp_index/sp_semantic 单一真相
- **行为不变**: 8 条查询输出、`sp_index --plan --json`、golden 基线全等；DB / 向量包 / BUILD 的 size+mtime+首尾校验和全部未变（本次只搬移代码）

## [0.19.0] - 2026-11-20 — 分层重构 P0：ssotlib 共享层

- **refactor(lib)**: 新增 `tools/ssotlib/`（纯标准库）——`entries.py` 条目/标记/conf 唯一实现、`store.py` JSON/JSONL 原子读写与坏行计数、`cli.py` 退出码三态与 dry-run 旗标
- **refactor(tools)**: `ssot_check.py` / `sp_purify.py` 改引用 `ssotlib`，删掉各自的 `ENTRY_RE` / `is_entry` / `marker_count` / `normalize_conf` 副本；`sp_pending.py` 落盘改 `store.write_json_atomic`
- **feat(cli)**: `sp_purify.py` 新增显式 `--dry-run`（即使带 `--apply` 也不写盘）；单调校验失败按仪器失败返回 2
- **test(lib)**: 新增 `test_ssotlib_entries.py` / `test_ssotlib_store.py` / `test_ssotlib_cli.py`；含「单一真相」守卫（同一 `ENTRY_RE` 对象）
- **fix(install)**: `setup.sh` / `update.sh` 同步 `tools/ssotlib/`；补齐 `sp_purify.py` 的 manifest 登记（0.18.0 漏登）

## [0.18.0] - 2026-11-20 — 提纯护栏与技能入仓

- **feat(purify)**: 新增 `tools/sp_purify.py`——默认 dry-run；只处理未标记条目；`--remap` 才重算；`--apply` 前自动备份 `inbox/`；写完做标记数单调校验
- **fix(check)**: `ssot_check` 的「未提纯」只认条目行（`- [type]` / `- YYYY-MM-DD [type]`），结构化笔记不再被误计；新增 `[inbox-guard]` 标记数 vs HEAD 回退告警
- **feat(skills)**: 公开版 `skills/ssot-ops`（路由）与 `skills/ssot-toolbox`（工具手册），路径相对仓库根、已脱敏
- **docs(proposals)**: 新增 `docs/proposals/2026-11-20-purify-guard.md` 与 `2026-11-20-skills-ssot-ops-toolbox.md`
- **test**: 新增 `tools/tests/test_sp_purify.py`（只追加/备份/非条目不动/单调）

## [0.17.1] - 2026-11-19 — 修复 sp_semantic NameError

- **fix(semantic)**: 补回 `sid_from_path()`。v0.17.0 只带了调用没带定义，`sp_semantic.py` 一运行就 `NameError`——语义检索、相关推荐、节点内检索（语义部分）全线降级。口径＝路径里 `S1-sessions|S1-subagents` 目录名日期后的 8 位 hex；子 agent 取**目录名**，不是 `agent-<hash>` 文件名
- **test(semantic)**: 新增 `tools/tests/test_sp_semantic_sid.py`，用 2026-11-19T01:47 真实 search-log 的 `22ed5f66` / `0c97ee41` 样本回归，并校验真实库全量路径（会话块全解析、非会话块零误判）

## [0.17.0] - 2026-11-19 — pending-index 交接与公开面修复

- **feat(pending)**: `sp_convert` 写 `S2-index/pending-index.json`（sessions/est_blocks/generation）；`sp_index --plan --json` 输出精确 pending；steward 按阈值/窗口 `run|defer|skip`；`ssot_check [pending-index]` 可见
- **fix(public-audit)**: 公开面审计改为 git `--cached --others --exclude-standard`（尊重 `.gitignore`），fallback 跳过 `.omq`；新增 `.omq` 回归

## [0.16.1] - 2026-11-19 — P4 检索命中数据收集

- **feat(p4)**: `sp_semantic` search-log 增 `topk_paths/topk_sids`（cap 20）与 `--no-log` 敏感查询开关；新增只读 `sp_retire_candidates.py --days 180`（零命中候选，不自动删）

## [0.16.0] - 2026-11-19 — S0 敏感层、环境指纹与断言状态

- **feat(archive)**: `sp_archive --scrub` 支持 S0 归档 copy-on-write 脱敏（源文件字节不变、二进制/超大跳过、manifest 记 sensitivity/scrubbed/redactions/source_sha）；`--rescrub` 强制重写
- **feat(archive)**: 新增 `sp_s0scan.py`（S0 密钥形态巡检，只报计数/路径）；steward 每周扫描，`ssot_check [archive]` 展示
- **docs**: S0 敏感层、Time Machine/同步排除、scrub 的不可逆与磁盘成本说明
- **feat(fingerprint)**: 新增 `sp_fingerprint.py`（hardware/model/llama/backend 单一实现）；`sp_embed_bench` 输出 env；`BUILD.json` 记 model_fp/llama_version/backend；`sp_index --status` 只把 `model_fp` 当硬键（硬件/后端/llama 变化只标 soft，不触发重建）
- **feat(assert-audit)**: 新增只读 `sp_assert_audit.py`（状态/重复/断号/断链/环/引用/切块成本），为 P2 assertion 级切块与 supersede 做数据体检
- **feat(assert-meta)**: 新增 `sp_assert_lib/sp_assert_meta/sp_supersede`；机器状态放 `knowledge/assertions.meta.json` sidecar（不改 Markdown 正本）
- **feat(index)**: assertions 改为“一条 `## A` 一块”（长块二次切分）；`chunks` 增 `assertion_id/status/superseded_by`，旧库自动 ALTER；`sp_index_merge` 兼容旧分片
- **feat(semantic)**: `sp_semantic` 结果带 assertion_id/status/superseded_by；active/unknown 优先、superseded 排后并标注，`--active-only` 可隐藏

## [0.15.0] - 2026-11-18 — 索引生命周期、退出验收与 golden 回归

- **feat(lifecycle)**: 新增 `sp_classify.py`（session_class 规则/backfill/手工覆盖）与 `profile/index-policy.json`；`sp_index --plan/--all-classes/--class/--apply-policy` 按类过滤，`BUILD.json` 记 policy/skipped
- **feat(exit)**: 新增 `sp_exit.py`（stable sid manifest / `retired.jsonl` tombstone / verify / 审计 `logs/index-ops.jsonl`）；退出只删索引块，S0/S1 保留，`sp_index` 永久跳过
- **feat(golden)**: 新增 `sp_golden.py`（`--init/--suggest` 由本机 agent 产出查询；`--capture/--check` 记基线/回归），`golden-queries.jsonl` 只随实例、不随公开仓
- **fix(coverage)**: policy 跳过的会话单列 `skipped`，不再算覆盖缺口；`ssot_check [coverage]` 同步
- **fix(convert)**: `sp_convert/sp_dsh/sp_opencode` 重转时保留 `session_class`，不丢分类
- **fix(public-surface)**: `public-audit.sh` 拒绝 golden 基线、retired 表、机器 profile 与实例目录进入 kit 根；新增 `instance/.gitignore` 模板（evidence/S2-index/models/profile 私有项）
- **test**: 新增分类/策略/退出/golden/公开面 forbidden 回归；kit 随包测试仍全绿

## [0.14.0] - 2026-11-18 — 会话层采集闭环与体检读数修复

- **fix(sp_coverage)**: 版本化索引后优先读 `active.json → versions/<v>/index.db`，不再恒报「已索引 0」；legacy 单库仍可回退
- **fix(ssot_check)**: `[build]` 跟随 active 版本 BUILD，不再显示迁移前的块数与时间；完成态汇总覆盖缺口/死路径/索引落后；死路径摘要带线页名与行号
- **feat(sp_sources)**: 新增会话源发现层（Qoder 双根 + App 主库、CC、DSH、Pi、Codex、OpenCode），覆盖审计不再拿归档当分母
- **feat(sp_archive)**: 新增 opt-in S0 归档：默认 dry-run、同卷 hardlink、跨卷 copy、`--settle` 跳写中文件、manifest 留痕
- **feat(sp_recall)**: 新增不依赖索引的关键词兜底检索；S1 默认、`--raw` 查 S0（输出前脱敏）、`--live` 查 harness 真源
- **feat(sp_drafts)**: 新增草稿清单与 registry 候选行生成（只读，不自动转正）
- **fix(recall)**: 补齐「历史对话/对话记录/查历史/之前用过」等真实问法，hook 与 Pi 插件内嵌 fallback 同步
- **fix(serve_embed)**: setup/update 现在会把 `serve_embed.sh` 安装到实例；脚本优先读 `profile/embed-profile.json`，环境变量可覆盖，增加 `EMBED_CONFIG_DRY` 与上下文/批大小硬约束
- **feat(embed)**: 新增只读基准 `sp_embed_bench.py`（batch×workers，不写索引、不重启服务）与保守版 `sp_embed_autotune.py`（探测/基准/写 profile/回滚；不自动重启）
- **feat(sp_index)**: 从 profile 读 `client.batch`（`SP_INDEX_BATCH` 可覆盖），`--status` 显示 config，`BUILD.json` 记录 config 与吞吐
- **perf(embed)**: `workers` 默认 1；同机 8 路并发实测为负收益（139→124 块/秒），并发仅作 opt-in 网格
- **fix(sp_compile)**: `--claude` 改用正本内容哈希表头，源不变时重编译 0 diff；明确 `--mem` 是 MEMORY 薄壳、不要指向 CLAUDE.md
- **fix(sp_handoff)**: 允许 4/5 段交接（第 5 段为跨载体扩展），C1 仍要求 1–4 段
- **fix(sp_migrate)**: 已登记 `applied` 的步骤也重查 `check()`，后装 harness 的产物仍可补字段（各步只做加法且幂等）
- **test**: 新增版本化覆盖/构建读数、源发现、归档幂等/hardlink、recall 脱敏、草稿只读、触发词正反例、嵌入基准/autotune/profile 配置回归

## [0.13.2] - 2026-11-13 — 公开案例与组织治理连载

- **docs**: 新增 `docs/CASE-STUDY.md`，把问题、设计原则、实现、连载证据、边界与验证收束为一个公开作品集入口
- **docs**: README 中英文入口链接到《可换届的组织》系列；GitHub repository homepage 指向该系列
- **docs**: 记录 735–740 从会话寿命、角色任期、状态户口、任务级等待到子代理生命期和可逆控制的连续演进

## [0.13.1] - 2026-11-12 — 公开面试官视角终审与自动化隐私闸

- **fix(public-surface)**: 清理历史验收文档中的个人绝对路径与内部机器称谓；公开文档统一为“本地实例 + 可选分发”表述
- **fix(docs)**: 移除不随包工具和不存在文件的错误引用；修正中英文 README、架构、升级与贡献文档之间的状态、路径和验证口径漂移
- **fix(sp_bootstrap)**: capture 阶段仅在 `sp_sweep.py` 与 `sp_capture.py` 同时存在时启用，公开子集不再规划或执行缺失阶段；新增回归测试
- **feat(ci)**: 新增 `scripts/public-audit.sh`，自动检查凭据形态、个人绝对路径、私有网段和 Markdown 断链，并接入 macOS CI
- **chore(deps)**: 新增 Dependabot GitHub Actions 每周更新配置

## [0.13.0] - 2026-11-12 — 候选冲突检测从全库 O(n²) 改为倒排增量

- **perf(sp_candidates)**: 冲突检测改用倒排 token 索引，只把本次新增候选与反极性近邻比较；旧候选仍参与匹配，冲突双向标记语义不变
- **feat(sp_candidates)**: 新增 `--conflict-mode incremental|full|none`（默认 incremental）与 `--session <sid8>` 定向抽取；全库扫描不再每次两两遍历
- **fix(sp_candidates)**: 新候选固定写入 `schema: 2`；生成 review 时去除行尾空白
- **acc（macmini 实测）**: 4,828 条候选、新增 71、合并证据 11、近邻比较 3,921，完成 **6.64s**（修复前 6 分钟未收敛）；同输入复跑 `touched=0`；单会话定向抽取 **0.75s**
- **test**: 新增 `sp_candidates_conflict_test.sh` + Python 回归：4,000 条无关候选 + 1 条反极性近邻只检查 1 对、冲突幂等、`--session` 过滤、候选 schema=2
- **ci**: 新增 GitHub Actions macOS 门：release metadata、shell/Python 语法、随包测试、隔离安装/升级 preflight；版本 tag 强制等于 `v<VERSION>`
- **docs**: CHANGELOG 切换为 Keep a Changelog 格式（`[Unreleased]` + `[x.y.z] - YYYY-MM-DD`）；新增 `CONTRIBUTING.md`、`GOVERNANCE.md`、`SECURITY.md`、PR 模板与 `scripts/release-check.sh`
- **docs**: 公开发布使用 English-first README，保留 `README.zh-CN.md`；公开审计与干净历史策略记录在 `docs/OPEN-SOURCE-AUDIT.md`


## [0.12.0] - 2026-11-12 — 索引发布版本化（构建与在线解耦）

- **feat(sp_index)**: 版本化发布——`--build` 全量建到 `versions/<ts>-<sha>.building/`（不碰 active），校验后改名、写 STATUS、**原子切 `active.json`**；新增 `--activate [ver]` / `--rollback` / `--prune` / `--adopt`（把 legacy 单库收编为第一版）/ `--status`（只读，构建中可查）
- **BREAKING（默认值）**: 裸跑 `sp_index.py` 从「全量清库重建」改为**增量**；全量必须显式 `--build`。旧行为在中断时会留下不可用索引（实测事故：338,167 块 → 1,088）
- **feat(sp_semantic)**: 解析 `active.json` 读版本库，缺失回退 legacy 单库——灰度迁移不停机
- **fix(sp_index)**: `--prune` 顺带清理超过 1 天的 `.building` 残骸；版本名在非 git 目录回落 `nogit`（不再是空尾）
- **test**: 新增 `sp_index_versioning_test.sh`（adopt / activate / rollback / status 四条，随包全过）
- **acc（macmini 实测）**: 全量 338,176 块 / 20,374s（16.6 块/秒）；`kill -9` 打断构建 → active 不变、检索正常；`--activate` 0.88s / `--rollback` 0.80s


## [0.11.0] - 2026-11-06 — 块级 diff + 线页漂移 + conf 归一化

- **perf(sp_index)**: 块级 diff——变更源按 `(text, role, ts)` 复用旧向量，只嵌新块；行号变化不影响复用。实测 inbox 追加一行：**新嵌 2 块 / 复用 55 块**，完整增量 19s（此前重嵌整源）
- **feat(ssot_check)**: 线页内容漂移检查——`profile/line_sources.json` 声明「线页字段 ↔ 真源 JSON」；`[line-drift]` 直接报「线页 0.8.25 ≠ 真源 0.8.30」及 versionCode 漂移；`--strict` 下计入阻塞
- **fix(ssot_check)**: `conf` 归一化——四前缀（实测/推断/推算/待核）；常见同义词（源码/设备实测/代码/单测）归一到 `实测`；`决定/用户令/owner` 视为无置信度字段，不再报非法值
- **test**: 新增 `sp_index_chunk_diff_test.sh` / `line_drift_test.sh` / `conf_normalize_test.sh`，随包测试全过


## [0.10.0] - 2026-11-06 — OpenCode v2 适配 + 增量向量包 + 锁可见性

- **fix(sp_opencode)**: OpenCode v2 起以 `session_v2` / `session_message` 为主，legacy `session/message/part` 只补未迁移会话；正文从 `session_message.data` 解析（user.text / assistant.content[] 的 text+tool / system.text / compaction.summary，跳过 reasoning/synthetic/idle）；`session_part` 为空不再依赖；新增 `--all`、meta `store/schema:2`
- **fix(sp_coverage)**: OpenCode 原始分母改为「v2 根 + legacy-only 根」的并集；此前只数 legacy `session`，新会话永远进不了分母，导致「未接入 0」假绿
- **feat(sp_index)**: 向量包真正增量——只追加缺失 id，`stale > 2000` / `missing > 5000` 才全量压实；新增 `--no-pack` / `--pack-only` / `--full-pack`
- **perf(sp_index)**: 新增 `chunks_id_only on chunks(id)` 覆盖索引（`select id` 40s→0.3s）与 `chunks_path_idx on chunks(path)`（按源删除不再全表扫 1.9GB）；索引创建为一次性，之后增量按索引定位
- **feat(sp_index)**: 锁等待可观测——`.lock` 记录 pid/启动时间/argv，每 30s 报一次等待；新增 `--no-wait`（拿不到锁 rc=3）与 `--wait-timeout`（默认 1800s）
- **fix(sp_candidates)**: `--ingest` 新账本行补 `schema: 2`，避免契约检查把新候选判成漂移
- **fix(sp_triage)**: 「0 候选」分三态——账本无该 sid（未采集，rc=2 并提示查 S1）/ 有记录但全被拒/去重 / 真低分；不再把「没读过」说成「不够格」
- **test**: 新增随包 `tools/tests/sp_opencode_v2_test.sh`（v2 优先 / legacy 补位 / 子会话 / coverage 分母并集）


## [0.9.14] - 2026-11-05 — 提纯口径与断言取号显示（两处计数的坑）

- **fix**: `sp_assert_alloc --status` 取 `max(计数文件, 断言文件最大号+1)`，与 `alloc()` 的自愈口径一致；此前断言文件已有更大号时仍会报旧号（如文件到 A533，status 仍说「下一个 A533」）
- **docs**: PROTOCOLS/GLOSSARY 写清 inbox 提纯的**实际计数口径**——整行不含 `→` 才算未提纯（正文自带箭头会被误判为已提纯）、`→ 归位:` 可放在 `| conf:` 之后、conf 覆盖率单算且判定前先剥标记
- **docs**: SEMANTIC 补「索引新鲜度」——`落后 N commits` 只是新鲜度提示，契约升级不触发全量重建；仅嵌入模型/分块规则变更才需要重建
- **test**: 上游 `assert_alloc_test` 增 `--status` 自愈用例（计数落后时按文件最大号报下一个号）


## [0.9.13] - 2026-11-04 — 索引摘要收窄为「进块字段」（A531）

- **fix**: `sp_index` 会话指纹不再纳入整份 `meta.json`（schema 等非进块字段），只取 `title[:48] + start[:10]`；此前一次契约整库盖章会让全部会话判变、白跑一次全量重嵌（实测 24.6 万块 / 4 小时）
- **feat**: `sp_index --restamp` 一次性口径迁移：只改写 `src_state` 摘要、不重嵌；安全闸=仅当旧摘要等于「按当前文件算出的旧口径值」才改写，内容真变的源留给下一次增量
- **test**: 新增 `tools/tests/sp_index_digest_test.sh`（非进块字段不变指纹 / restamp 迁移 / 不吞内容变化）
- **fix**: `install/setup.sh`、`install/update.sh` 的 `--dry` 不再创建目录


## [0.9.12] - 2026-11-04 — 派生物 schema 由生成器自盖（A530）

- **fix**: `sp_index.write_build()` 写 `BUILD.json` 时自带 `schema`（读 `profile/contract.json`，无契约文件则降级不盖）；此前迁移器补的章会在下一次成功索引时被抹掉
- **fix**: `sp_convert` 写 S1 `meta.json` 时自带 `schema`；此前每转换一个新会话就会再产出一份 drift
- **fix**: `sp_migrate --to current` 真正可用（此前 argparse 只收整数，`update.sh` 与随包冒烟都会在这里失败）
- **test**: 上游 `sp_schema_check` 350/350 一致、`migrate_test` 新增 `--to current` 用例并全过
- **docs**: QUICKSTART 示例路径改为 `~/ssot`（避免发布禁词闸把占位路径误判）


## [0.9.11] - 2026-11-04 — 工具契约进 --help（P1）

- **feat**: 7 个核心工具（candidates/migrate/semantic/triage/convert/dispatch/ssot_check）的 `--help` 顶部加【契约】：意图 / 退出码 / 失败后怎么做；`sp_index` 无 argparse epilog，例外


## [0.9.10] - 2026-11-04 — 验收改为"意图 + 判据"（面向 agent）

- **docs**: 新增 `docs/ACCEPTANCE.md` —— 新装/升级/迁移/守卫四组验收：意图、步骤、可机裁判据、反例、统一回执格式（命令/rc/证据/判定）
- **docs**: README/QUICKSTART 挂入口；明确"随包的是冒烟测试 + 意图判据，全量测试留上游"


## [0.9.9] - 2026-11-04 — kit 侧测试入口

- **test**: `tools/tests/run_all.sh`（相对路径，不依赖 `~/ssot`）→ 跑随包冒烟；全量 16 条测试仍留在上游（含本机数据依赖）


## [0.9.8] - 2026-11-04 — 随包冒烟测试（无个人路径）

- **test**: `tools/tests/smoke_test.sh` —— 隔离 HOME：setup 拷贝框架件 → update → `ssot_check` 健康 → `sp_migrate --to current`；可随包分发


## [0.9.7] - 2026-11-04 — fail-recorded + 四数自检

- **fix(hooks)**: 三个 hook 的 `2>/dev/null` 改为 `2>>$ROOT/alerts/hook.err`（失败仍 exit 0，但留痕；F27）
- **feat(publish)**: 发布前四数自检：`VERSION` 必须在 `CHANGELOG.md` 有条目，否则拒绝


## [0.9.6] - 2026-11-04 — 发布闭环（影子 dogfood 闸门）

- **feat**: `scripts/preflight.sh` —— 影子实例 dogfood：临时 HOME → 本地 clone → setup → update --skip-pull → `ssot_check` 健康 → `sp_migrate --to current --apply` → 再体检；任一步失败非零
- **feat**: `publish.sh` 接闸：无 `--force` 时先跑 preflight，红则拒绝 commit/push
- **fix(install)**: `setup.sh` / `update.sh` 现在**真正拷贝框架件**（`tools/*.py` + `hooks/*.sh`）；此前新装实例没有 `tools/`，`ssot_check` 直接找不到文件
- **fix(sp_migrate)**: `--to current` 支持（F30）；`update.sh` 迁移调用因此可通
- **deferred**: `tools/tests/` 暂不随包（测试内含个人绝对路径，下版脱敏后随包）


## [0.9.5] - 2026-11-04 — 第二批反馈收口

- **fix(F25/P0)**: `sp_coverage.py` 无 `evidence/` 树时返回 3 元组导致 `sp_bootstrap --plan` 崩溃——改为 4 元组；`sp_coverage` 支持 `SSOT_ROOT`（隔离实例可测）
- **fix(F27)**: `hooks/user-prompt-retrieval.sh` 语义检索失败时不再静默 exit 0，向 stderr 打一行降级提示（原因见 `/tmp/ssot-semantic.err`）
- **docs(F21)**: 补 CHANGELOG `0.6.0` 条目
- **docs(F22)**: SEMANTIC 说明 `BUILD.json` 的 `commit: "-"` 为"实例非 git 仓"的正常形态
- **docs(F25 升级面)**: UPGRADE 增「v0.9.x 契约迁移」——`schema_check → migrate --status/--dry-run/--apply → schema_check` 标准顺序、守卫拒跑自愈、回滚


## [0.9.4] - 2026-11-04 — 断言编号分配器（v1.1-B）

- **feat**: `tools/sp_assert_alloc.py` —— flock + 计数文件 + 预留表；`--next/--status/--commit/--sync`；`sp_assert_ingest` 改为先分配后写入
- **fix(ssot_check)**: 缺号统计排除"已预留未落盘"的编号，避免写入窗口误报
- **test**: `assert_alloc_test.sh` 四条（初始化 / 8 进程×3 并发无撞号 / 预留可见 / 缺号排除预留）


## [0.9.3] - 2026-11-04 — 同步修正

- **chore**: 把 0.9.2 的事务化 `sp_migrate` 与 `ssot_check` 修复真正同步进 kit（0.9.2 标签时的副本未含同步件）


## [0.9.2] - 2026-11-04 — 迁移事务化（不允许半迁移）

- **fix(sp_migrate)**: `m0002` 改为事务式——先全部算好并暂存，再统一 `os.replace`；任一步失败按 `.orig` 回滚已落盘文件，**不留半迁移**
- **test**: 迁移测试增至 6 条，新增「失败注入 → 非零退出且数据文件 sha 不变」


## [0.9.1] - 2026-11-04 — 断言编号 lint 与体检修复

- **fix(ssot_check)**: 断言重号展示兼容字符串编号（A515b 等），修复 `fmt_ids` 拼接报错
- **fix**: 断言编号去重口径与字母后缀统一


## [0.9.0] - 2026-11-04 — 数据契约与迁移（v1.1-A）

- **feat**: `profile/contract.json` 实例契约（contract=2）+ S1 `meta.json` / 账本每行 / `BUILD.json` 增加 `schema` 字段
- **feat**: `tools/sp_schema_check.py` —— 只读扫描契约与产物 schema 分布，接入 `ssot_check` 的 `[contract]` 行
- **feat**: `tools/sp_migrate.py` —— 步骤表（check/apply）、`--status/--to/--dry-run/--apply/--resume`、迁移前 tar 备份、`profile/.migrating` 写锁、失败即停、幂等
- **feat**: `tools/sp_contract.py` —— 读侧守卫：实例契约 < 工具要求 → 写工具拒跑；> 工具支持 → 只读警告；四核心工具已接入
- **breaking(内部)**: 工具 `main()` 改为 `sys.exit(main())` 传播退出码（此前守卫的"拒绝运行"被吞成 0）
- **docs**: 索引类派生物**不迁移只重建**；迁移测试五条（dry-run 不写盘 / apply 全绿 / 幂等 / resume / 守卫）


## [0.8.3] - 2026-11-04 — 断言编号 lint 支持字母后缀

- **fix(ssot_check)**: 断言编号 lint 允许 `A515b` 这类字母后缀变体，不再与 `A515` 误判为重号；缺号/重号统计按完整编号


## [0.8.2] - 2026-11-04 — 状态区与叙事收口

- **docs**: README 首屏改为「单机即完整系统，多机分发可选」；状态区更新为 v0.8.x（版本/公开面/审计闭环/验证/待办）
- **docs**: 审计 X01–X10 在 CHANGELOG 里可追溯（0.7.2 → 0.8.1）


## [0.8.1] - 2026-11-04 — 英文文档补齐（X04 收尾）

- **docs**: 新增 `SETUP.en.md`（九步首装，与中文同步）与 `docs/ARCHITECTURE.en.md`（分层/部件/部署形态/路线）
- **docs**: README.en 链到英文 SETUP/ARCHITECTURE；中文 README 同挂英文入口
- **fix**: `tools/install/setup.sh` 技能目录探测补 `~/.qoder`（此前漏 Qoder，回归"装到 ~/.qoder/skills"的旧行为）


## [0.8.0] - 2026-11-04 — 公开面结构批（工作机审计 X03/X04/X07/X08/X09）

- **docs(X03)**: 部署形态改为"单机默认 + 多机分发可选"；README/SETUP/ARCHITECTURE 的"只 pull 永不 push"改为"勿把个人内容推回本仓库（改造请 fork）"
- **docs(X04)**: ARCHITECTURE 部件表与路线区对齐 v0.8（已完成项勾掉、补 QUICKSTART/部署形态）；README.en 重写为当前版本摘要并标注"中文为准"
- **docs(X07)**: 新增 `docs/GLOSSARY.md`（正本/薄壳/台账/线页/开工三问/断言/四层…中英对照）；HOOKS 里的内部断言编号改为自包含描述
- **docs(X08)**: 新增 `docs/UNINSTALL.md`（恢复记忆入口/卸服务/卸 hooks/卸技能/内容导出/验证）；SETUP 第 3 步加醒目接管警告与恢复命令
- **docs(X09)**: CAPABILITIES 重写为工具清单——核心四件 / 自动化 / LLM 管道，每件一行"用途 + 最小用法"


## [0.7.3] - 2026-11-04 — 薄壳落点可配（工作机审计 X02）

- **feat(X02)**: `sp_compile.py --target <path>`（亦可 `SSOT_MEM_TARGET`）——薄壳编译不再只能写 Qoder 的 `MEMORY.md`；SETUP 增「按 harness 选落点」表（CC `~/.claude/CLAUDE.md` / opencode `AGENTS.md` / 任意入口）
- **fix**: `--target` 与 `--deploy` 组合时，前版备份/硬限校验都作用于同一落点


## [0.7.2] - 2026-11-04 — 公开面快修（工作机审计 X01/X05/X06）

- **fix(X01)**: `docs/SEMANTIC.md` 从 legacy `kb_index.py`/`kb_search.py` 全面改写为 `sp_index.py`/`sp_semantic.py`（含命令、留痕路径、故障描述）；`docs/PROTOCOLS.md`、`docs/ARCHITECTURE.md`、`docs/HOOKS.md`、`CAPABILITIES.md` 同步清理
- **fix(X01)**: `tools/steward.sh` 语义哨兵改用 `sp_index.py --incremental`（此前因 `kb_index.py` 缺失永远 skipped）
- **fix(X05)**: 删除平铺重复安装件（`tools/{setup,update,install-service,install-steward}.sh`），安装件唯一实现在 `tools/install/`；`scripts/setup.sh`、`scripts/update.sh` 改为薄包装（旧链接仍可用）
- **fix(X06)**: `instance/profile/harness-boot.md`、`skills/ssmap/SKILL.md` 的 legacy 检索命令改为 `sp_semantic.py --mode route3`
- **docs(X10)**: SETUP 前置补 `numpy` 与平台矩阵；README/SETUP 的「只 pull 永不 push」改为「勿把个人内容推回本仓库（改造请 fork）」


## [0.7.1] - 2026-11-03 — 安装件收敛与快速开始

- **feat**: `docs/QUICKSTART.md` —— 10 分钟两路径（升级已有实例 / 从零安装），含三条可用性验证与 60 题评测复现命令
- **fix**: 安装件落到 `tools/install/{setup,update,install-service,install-steward,scan_sessions}`，`UPGRADE.md` 引用路径从此存在
- **docs**: UPGRADE v0.7.0 节同步为 `tools/install/update.sh`
- **known**: 工作机外部视角审计 X01–X10 待处理（见 CHANGELOG 下一版；3 条🔴 属"照文档走不通"）


## [0.7.0] - 2026-11-03 — 接手面 + 覆盖口径 + 脱敏

- **feat**: `tools/sp_takeover_lint.py` —— 线页接手面四规则自检（状态行新鲜度 / 在途条目「判据+owner」覆盖率 / 页内路径存在 / 站内链接可解析），接入 `ssot_check` 输出 `[takeover]` 一行；R3 死路径为建议级不阻塞
- **feat**: `tools/sp_line_status.py` —— 线页「现在时」状态行派生（git 最近提交 / inbox 提及 / 断言引用取最大日），人只写卡点
- **feat**: `tools/sp_assert_ingest.py` —— 蒸馏草稿里的断言批量入册（撞正本 0.88 + 连续编号），补上「草稿 → 正本」最后一段
- **feat**: `tools/install/{setup,update,install-service,install-steward}.sh` —— 首装/升级四件，多 harness 技能目录自动探测、`--dry` 预演、流水失败即停
- **fix**: `sp_coverage.py` dsh 口径——原始数只计 >2KB 的会话，冒烟/空会话不再算成缺口（本机 36/202 → 105/105）
- **chore**: dispatch 示例去掉个人路径（开源脱敏）；kit 子集核验 21/21 一致


## [0.6.0] - 2026-10-31 — 与 ssot v1.0 对齐

- **feat**: 同步 17 个 ssot 工具（采集/候选/检索/编排/LLM 三级/体检）+ 安装四件（setup/update/install-service/install-steward）
- **docs**: 能力清单化（CAPABILITIES.md，声明"kit 是 ssot 的子集"）
- **chore**: 归档 `kb_index.py` / `kb_search.py` 到 `tools/legacy/`（由 `sp_index.py` / `sp_semantic.py` 取代）


## [0.5.1] - 2026-10-25 — Pi 扩展接入

- **feat**: `hooks/pi/ssot-boot.ts`——Pi 全局扩展（无 shell hook 的 harness 路线）：`session_start` 跑 `$ROOT/tools/hooks/session-start.sh`（与 shell hook 同源），`before_agent_start` 写 `systemPromptOptions.sections.ssot_boot`；命中回忆句式跑 `sp_semantic --top 3` 写 `sections.ssot_recall`（:8399 不在则跳过，不拉起）
- **feat**: `scripts/install-pi-extension.sh`——装/卸到 `~/.pi/agent/extensions/`（`--dry`/`--uninstall`/`--dir`/`--root`；覆盖前备份）
- **docs**: `docs/HOOKS.md` 新增 §七 Pi 接入契约（开关/日志/单根纪律/验证命令），§六 opencode 的回忆词表状态核正为「已读 JSON」；README/SETUP 增扩展路线入口
- **兼容**: 扩展只依赖 Node ≥18 内置模块 + Pi 扩展 API；不改 instance 骨架与现有 shell hooks


## [0.5.0] - 2026-10-21 — 可信度与新鲜度

- **feat**: inbox 行格式/卡片模板增加可选 `conf: 实测|推断|待核`；`ssot_check` 统计覆盖率与非法值
- **feat**: `sp_compile` 薄壳头与编译报告带 `正本 commit`；`kb_index` 写 `kb-index/BUILD.json`（commit/chunks/built_at）
- **feat**: `ssot_check --report PATH` 生成短线冷启动报告 `SSOT_REPORT.md`（线/登记/inbox/断言/索引/草稿/演练）；`steward.sh` 每 6h 调用
- **feat**: 断言编号 lint：总数/最新/重复/缺号/标签，报告具体编号（**只报不改号**）
- **feat**: `ssot_check` 读 BUILD.json 与 HEAD 对账，索引落后时报告 `落后 N commits`
- **feat**: 隐私闸——`kb_index` 跳过含完整密钥形态的文件并计数；`sp_index` 命中即拒绝索引（`--allow-secret-files` 仅用于确认过的文档示例）；steward 被拦时发通知
- **docs**: `instance/START.md` 增 SSOT_REPORT 入口；新增 `docs/ACCEPTANCE-v0.5.0.md`
- **mini 同步**: `sp_compile`/`sp_index`/`sp_semantic`/`ssot_check`/`steward.sh` 已同步并跑通；薄壳 `--check` 通过


## [0.4.0] - 2026-10-21 — 读侧自动化与门禁

- **feat**: `hooks/` 三件——`SessionStart`（指针/现场态）、`UserPromptSubmit`（回忆句式触发 top-3）、`Stop`（机械草稿，同 sid 默认 600s 去抖，不写语义）
- **feat**: `scripts/install-hooks.sh`——幂等合并 settings（保留已有 hooks）、自动备份、`--dry`、`--uninstall`；Qoder 默认 / Claude 用 `--settings`
- **feat**: `tools/steward.sh` + `scripts/install-steward.sh`——6h 索引增量 + 自查 + 草稿计数；launchd/systemd，可卸载
- **feat**: `tools/session-gate.sh`——发布/交接门禁，查当前 sid8 是否在 `sessions/registry.md`；退出码 0/1/2
- **feat**: `tools/recall-phrases.json` 作为回忆句式单一真源；hook 读取 + 缺文件 fallback；8399 不在时 hook 可按需拉起（`SSOT_EMBED_AUTOSTART=0` 可关；steward 只探测不拉起）
- **fix**: `kb_index` 排除 `sessions/_pending`（Stop 草稿不入检索），并在排除目录/`.kbignore` 变更后清理孤儿块
- **docs**: 新增 `docs/HOOKS.md`；`PROTOCOLS.md` 增子 agent 检索与发布/交接门禁；开机块/ssmap 增「子 agent brief 必带检索规则+path:line」
- **docs**: 新增 `docs/ACCEPTANCE-v0.4.2.md`（隔离 HOME 的 hooks/门禁/去抖/索引卫生验收矩阵）
- **边界**: `update.sh` 只同步脚本，不自动改 settings/定时器；opencode 插件当前仍内嵌句式副本（下一轮迁移到 `recall-phrases.json`，见 `docs/HOOKS.md` §五）


## [0.3.1] - 2026-10-19 — 工作机反馈批一（施工单 2026-10-16/17）

- **fix(P0-1)**: `docs/SEMANTIC.md` llama.cpp 首选改官方 Release 二进制（brew 降为备选并注明滞后）；参考版本 **b11681**；模型体积改 **≈532MiB（557,950,176 B）**；新增「零、自检」（health / 768 维 / 无 NaN / 范数≈1 / 小样索引）
- **fix(P0-2)**: `SETUP.md` 第 3 步改为 `sp_compile.py --mem --deploy` 薄壳下发，删除手工并入（会被第 6 步覆盖）
- **fix(P0-3)**: 去掉模板/技能硬编码仓库路径；`setup.sh`/`update.sh` 注入 `~/ssot/profile/.kit-path`；`SETUP/UPGRADE/METHOD` 改用 `KIT` 变量
- **fix(P1-4)**: 补 0.3.0 条目；`VERSION` → 0.3.1；规则：改 `sp_compile`/协议 = 必升 VERSION + 记 CHANGELOG
- **fix(P1-5)**: `kb_index.py` 排除 `compile/` 生成物
- **fix(P1-5b)**: 块器超长行硬切（`max_len=1600`）+ 批量嵌入失败拆批重试 + 单块跳过计数（有跳过的文件下轮重试）；`UPGRADE.md` 收录「`| tail` 假绿」教训
- **feat(P1-6)**: `kb_index.py` 支持 `~/ssot/.kbignore`（fnmatch，相对 root）；`SEMANTIC.md` 补说明
- **fix(P1-7)**: `ssot_check.MEM_WARN(24000)` 与 `sp_compile.HARD_LIMIT(25000)` 注释互指
- **feat(P1-8)**: `scan_sessions.py` 递归覆盖三种盘上布局（flat / `transcript/` / 目录布局）+ app 主库（`chat_sessions`）按 sid8 双向补全；输出加第 6 列 `class`（`app-only` 可辨）
- **feat(P2-15)**: 检索可用性闭环——新增 `scripts/install-service.sh`（launchd/systemd --user，`--dry` 可预览）；开机块检索纪律给完整命令（8399）；`ssmap` 增「语义检索（开工三问第 1.5 站）」；`kb_search.py` 追加 `kb-index/search-log.tsv` 留痕，并修正旧路径提示
- **docs(P2-11)**: `PROTOCOLS.md` 增《存量记忆处置三选》（冻结保留 / 冻结+索引[默认] / 渐进提纯）
- **docs(P2-12)**: 开机块「写入口」加优先级声明（本纪律优先于 harness 出厂记忆机制）
- **feat(P2-13)**: 实例骨架新增 `sessions/corpus/_CLEANING.md`；setup/update 补缺清单同步
- **docs(P2-16)**: `PROTOCOLS.md` 增《脚本改写纪律》（读→改→写分离）；`UPGRADE.md` 增《四源重建法 + 五证校验》
- **feat(P2-14 部分)**: 新增 `instance/knowledge/_card-template.md`（四段式 s1 卡 + 大文件读法）
- **待下批**: P2-9（会话原文入索引全链路）/ P2-9b（双层清洗管道）/ P2-10（删除安全闸）/ P2-14 的 5 会话试产——需吸收下游原型并去个人化，见 `docs/FEEDBACK-RESPONSE-2026-10-16.md`
- 下游回复：`docs/FEEDBACK-RESPONSE-2026-10-16.md`


## [0.3.0] - 2026-10-16 — 薄壳全量生成（v0.3）

- `sp_compile.py` v0.3：`MEMORY.md` 改为**全量生成薄壳**——表头 + SSOT 段 + 开机块（源 `profile/harness-boot.md`）
- 存量 `*.md` 整体冻结为档案：预算裁剪 / 去重退休机制退役，新知识写 `~/ssot/inbox/`
- 本版起 `VERSION` 与 `sp_compile` 自述版本对齐（此前 `VERSION` 停在 0.2.1）


## [0.2.1] - 2026-10-16 — 开源就绪面

- 新增 `LICENSE`（MIT）· `README.en.md`（英文版）
- README 重写为公共口吻：问题三则 / 方案四件 / **与现有方案的关系**（vs 应用内嵌记忆 API、vs 记忆服务器类、vs 手维护 CLAUDE.md）/ 状态区
- 定位显式化：「文件即真相 + 编译式入口」的记忆治理模式 + 配套落地件
- 状态区固定：种子用户 dogfooding 中；开源准备（License ✅ / 英文 README ✅ / 首发演示 ⏳ / 内容零外泄闸 ✅）


## [0.2.0] - 2026-10-16 — 双机分发架构

- **重构为上游-下游分发**：上游（macmini）迭代系统件并 `publish`；下游（工作机）`git pull + update.sh` 升级
- **根路径统一为 `~/ssot`**（与上游同名同构；工具零改动直跑）
- 新增：`instance/` 实例骨架 · `tools/sp_compile.py`（薄壳编译）· `tools/ssot_check.py`（自查）· `docs/ARCHITECTURE.md`（系统全貌）· `docs/PROTOCOLS.md`（协议合订）· `UPGRADE.md`（升级通道）· `VERSION`
- 变更：`setup.sh` 改为实例展开（幂等）；`scan_sessions.py` / `kb_*.py` / `serve_embed.sh` 迁入 `tools/` 并对齐新根
- 红线明确：仓库零内容（发布白名单制）；下游只 pull 永不 push
- 注：0.1.0 的位置约定（`~/ssot-work`）已由本版取代


## [0.1.0] - 2026-10-16 — 初始骨架

- 会话台账 SSMAP + 知识库 + 可选语义检索：指南（SETUP/docs）+ 脚本基建（setup/scan/语义三件）+ 模板


## 工作机提案（经用户转交）

（空——待第一条）
