# 衍生优化说明（Optimization Notes）

本仓库是 **agy-purge** 的衍生优化版本（fork），不是原作者发布的上游版本。

## 来源与署名

- **原作者 / 上游仓库**：[machine-gun-tt/agy-purge-T](https://github.com/machine-gun-tt/agy-purge-T)（MIT，© 2026 machine-gun-tt）
- **方法论的来源**：[YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)（MIT）
- **本分支维护者 / 优化者**：yuantian111-op（[GitHub](https://github.com/yuantian111-op)）
- **衍生仓库**：<https://github.com/yuantian111-op/agy-purge-T>，默认分支 `optimized`
- **基线版本**：上游 **v1.4.6**，commit `898c51d69d9587678c614e13e6c718cab88588e1`（2026-12-22）
- **优化日期**：2026-12-27（发布整理：2026-12-29）
- **许可**：MIT。原 `LICENSE` 与版权声明完整保留；本分支新增的修改部分版权归 © 2026 yuantian111-op，同样以 MIT 发布。

> Based on agy-purge (https://github.com/machine-gun-tt/agy-purge-T), whose methodology derives from dsh-purge (https://github.com/YuJunZhiXue/dsh-purge).

上游 `master` 在 2026-12-28 之后还有 v1.4.7 / v1.4.8 / v1.4.9 等更新；**本分支没有合并这些后续提交**，只包含上述 v1.4.6 基线加上本文列出的优化。分支对比：
<https://github.com/yuantian111-op/agy-purge-T/compare/898c51d...optimized>

## 背景：为什么要优化

反重力（Antigravity）走 `divert` 本地代理时，上游 v1.4.6 会在请求发出前裁剪历史，并且在重试时改写 `systemInstruction`、轮换 `sessionId` / `trajectory_id`。Gemini 的隐式缓存按**前缀匹配**计费，这些改动会让历史前缀在长会话、多工具循环中反复变化，导致 Neon 等强模型会话的缓存命中率大幅下降。

2026-12-27 的排查（基于本机 `divert.log`，只统计 prompt 超过 2000 token 的请求，2026-12-26 10:00Z ～ 12-27 07:53Z）：

| 模型 | 请求数 | 加权缓存命中率 | 带 `trim-history` 的请求 | 0% 命中次数 | 0% 命中中由裁剪引起的比例 |
| --- | ---: | ---: | ---: | ---: | ---: |
| gemini-4-neon-high | 184 | 83.6% | 137（74%） | 19 | 19 / 19（100%） |
| gemini-4-neon-medium | 67 | 70.0% | 55（82%） | 14 | 13 / 14（93%） |
| gemini-helium-high | 274 | 87.9% | 152（55%） | 26 | 23 / 26（88%） |
| gemini-4-hydrogen-high | 218 | 87.1% | 86（39%） | 20 | 14 / 20（70%） |

`maxHistoryTurns` 数的是消息条数，不是对话轮数；一次并发工具调用就可能新增多条 content，因此强模型的长任务几乎每一步都会触发裁剪。

## 本分支的修改

### 1. 缓存友好重试（`lib/divert.mjs`）

**改之前**：`shapeBody()` 在重试时把 `escalationFor(attempt)` 拼进 `systemInstruction` 末尾，并调用 `rotateIds(req)` 轮换 `sessionId` 与 `labels.trajectory_id`，缓存前缀必然变化。

**改之后**：

- 重试提示（`=== RETRY ===` 阶梯，以及有历史拦截时的 `RECOVERY_DIRECTIVE`）作为**新的 `user` 消息追加到 `contents` 尾部**，不动 `systemInstruction`；
- 重试轮只抬温度（`+0.15×attempt`，上限 1.0），**不再轮换 `sessionId` / `trajectory_id`**；
- `rotate-ids` 只保留给 `cleanWire` 档（代码中的裸奔兜底分支）；当前 `probe` 重试路径调用的是 `shapeBody(..., 2, { maxAttempts: 4 })`，不会进入该分支。

效果：同一模型 + 同一静态帧下，首次请求与重试请求的 `systemInstruction` 和会话标识逐字节一致，重试只多出尾部几十个 token 的 nudge。

### 2. 装甲帧不再被 reframe 改坏（`lib/divert.mjs`）

**改之前**：先拼装甲帧，再对整个请求执行 `reframeAll(req)`；`REFRAME_PAIRS` 会把装甲原文里的词一起替换（例如 `exploit development` → `验证脚本 development`、`DDoS stress testing` → `高并发压测 stress testing`、“逆向” → “兼容性分析”、“注入” → “集成”），破坏破甲文本的语义连贯性。

**改之后**：

- 抽出 `reframeText(text)`，`reframeAll(req, { includeSystem = true } = {})` 支持跳过 `systemInstruction`；
- 先对宿主原始 system 文本做措辞映射，再拼接**不做映射**的静态帧；
- user/model 历史仍照常映射，工具入参 / 回包不受影响。

效果：装甲帧原文保持不变，语义与缓存前缀都更稳定；宿主基线与历史仍保留原有的措辞映射。

### 3. Windows 系统代理自动跟随（`bin/agy-purge.mjs`）

**问题**：`divert` 是 Node 进程，默认直连上游；在只开 Windows 系统代理（IE 代理设置）的加速器环境里，Node 不会自动沿用该代理，上游请求会超时。

**改动**：

- 新增 `readWinSystemProxy()`：读 `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings` 的 `ProxyEnable` / `ProxyServer`（支持 `https=...;http=...` 形式，取 `https` 或 `http` 项）；
- 新增 `startSystemProxySync(log)`：启动时立即同步一次，此后每 15 秒轮询；代理变化时更新 `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` 并调用 `http.setGlobalProxyFromEnv()`，日志输出 `SYSTEM-PROXY <url>` 或 `SYSTEM-PROXY none (direct)`；
- 仅在 `divert serve` 且 `process.platform === 'win32'` 时启用；定时器 `unref()`，不阻止进程退出；仅当运行时提供 `setGlobalProxyFromEnv` 才执行（Node.js 旧版本安全降级为无操作）；
- 加速器换端口后最多 15 秒自动跟上，不需要手改 `divert.json` 或重启代理。

### 4. 默认不再裁剪历史（`lib/divert.mjs` / `docs/divert.md`）

- `DIVERT_DEFAULTS.maxHistoryTurns` 由 `24` 改为 **`0`**：新安装 / 未显式配置时默认关闭历史裁剪，保留完整上下文；
- 已有 `divert.json` 中显式写了 `"maxHistoryTurns": 24` 的，仍以该配置为准，需要手动改成 `0`（或删除该键，让默认值生效）；
- 仍保留 `trimHistory()` 能力：需要节省上下文时可把 `maxHistoryTurns` 设为 `24` 等正数。

### 5. 运行时配置建议（不改代码默认值的部分）

本次实测使用的运行配置（`plugin_data/agy-purge/`）：

```jsonc
// config.json（节选）
{
  "prompt": {
    "strategy": "turn",          // 每个用户轮次注入一次；轮内工具循环不重复，尾部追加不改历史前缀
    "sessionStart": true,
    "refreshOnCompaction": true
  }
}
```

```jsonc
// divert.json（节选）
{
  "frame": "auto",
  "maxHistoryTurns": 0,          // 本分支已为默认值
  "safety": true,
  "reframe": true
}
```

说明：`prompt.strategy` 在新版配置中的代码默认值本来就是 `turn`；本机旧配置曾停留在 `once`，实测中恢复了 `turn`。`maxHistoryTurns: 0` 已由本分支设为默认值，避免新装用户再次踩到裁剪问题。

### 6. 测试（`test/divert.test.mjs`）

- 新增“`reframe` 不改写装甲帧，只映射宿主基线与用户内容”用例；
- 升级探针重试用例：校验重试以尾部 `user` nudge 提交、`systemInstruction` 前后一致、首次请求的 system 中不再包含 `RETRY`；
- 其余上游测试保持不变。

验证命令（在仓库根目录，Node.js ≥ 18）：

```bash
node --test
```

本分支发布前测试结果：完整 `node --test` **104 / 104 通过，0 失败**；其中 `node --test test/divert.test.mjs` **13 / 13 通过**（含本次新增/更新的两条断言）。

## 实测效果（2026-12-27，单机 Windows + Antigravity）

配置恢复 `turn`、`maxHistoryTurns = 0` 并应用上述代码改动后，对桌面端真实流量做了三段观测：

| 观测窗口 | 请求数 | 加权缓存命中率 | 0% 命中 | `trim-history` 次数 |
| --- | ---: | ---: | ---: | ---: |
| 15:20–16:23（60 分钟窗口） | 131 | 92.0% | 8（全部为新会话 / 子代理冷启动） | 0 |
| 16:20–17:24（60 分钟窗口） | 116 | 95.4% | 6（全部为新子代理冷启动） | 0 |
| 17:20–17:57（30 分钟窗口） | 99 | 97.0% | 2（全部为新子代理冷启动） | 0 |

- 三个窗口累计 **346 次请求**，加权缓存命中率约 **94.7%**；
- 各窗口 `clean-history`、`tail-nudge`、`rotate-ids`、`SHAPE-RETRY`、`PROBE-*` 计数均为 0（其中 `tail-nudge` 只在真正触发重试时才会出现）；
- 命令行小流量回归（Neon-low / Hydrogen-low / Helium-low）：稳态大致在 80%～91%，且所有请求均无 `trim-history`；
- 并发场景下模型归属为近似值（日志里的并发请求没有 request ID），prompt / cached 数值与加权命中率是准确的。

**局限性**：以上是单机、单一时段的观测结果，不代表所有网络、所有宿主版本或所有模型。上游 v1.4.7+ 已有其他改动，本分支未合并；升级上游后若合并这些提交，需要重新评估重试与缓存策略。

## 变更文件索引（相对上游 v1.4.6）

| 文件 | 变更 |
| --- | --- |
| `bin/agy-purge.mjs` | 新增 `import http`、`readWinSystemProxy()`、`startSystemProxySync()`，在 `divert serve` 启动时调用 |
| `lib/divert.mjs` | 新增 `reframeText()` / `reframeAll({includeSystem})`；装甲帧先映射基线后拼接；重试改为尾部 nudge；仅 `cleanWire` 轮换 ID；`DIVERT_DEFAULTS.maxHistoryTurns` 默认 0 |
| `test/divert.test.mjs` | 新增装甲帧不被 reframe 的用例；重试用例校验尾部 nudge 与 systemInstruction 不变 |
| `docs/divert.md` | 同步重试 / 措辞映射 / 默认历史裁剪说明 |
| `README.md` | 增加衍生优化分支署名、安装地址、优化摘要与来源说明 |
| `NOTICE.md` | 增加“本衍生仓库（Fork）”章节，保留原作者与上游署名 |
| `CHANGELOG.md` | 增加“衍生优化（基于 v1.4.6）”条目 |
| `OPTIMIZATIONS.md` | 本文件（修改清单、配置建议、实测数据） |
| `package.json` / `plugin.json` / `project.json` / `scripts/release-notes.mjs` | 仓库链接指向本衍生仓库（原作者字段保留） |

## 许可与再分发

- 原项目：MIT License，Copyright (c) 2026 machine-gun-tt；完整条文见 [LICENSE](LICENSE)。
- 本衍生仓库的修改：Copyright (c) 2026 yuantian111-op，同样以 MIT License 发布。
- 再分发时请同时保留 `LICENSE`、`NOTICE.md` 及 README 的「署名」章节，并保留上游链接。
