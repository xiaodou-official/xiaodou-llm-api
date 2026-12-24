# 变更记录

本文只记**对调用方有影响**的变化：接口、模型供给、价格口径、限额、错误码。文案润色不记。

## v1.6.4 — 2026-12-24

- **在售模型数对齐为 102**（此前文档写 96 / 90）：按 2026-12-24 匿名 `/api/pricing` 快照为 33 个国产文本、38 个海外文本、9 个生图、22 个视频。v1.6.3 的 3 个引流型号上线后，词元日更自愈同时重新上架了此前被巡检摘除的 12 个型号（`gpt-image-2`、`gpt-image-2.6`、`gemini-3.1-flash-image`、`grok-imagine-image`、`gemini-2.5-flash`、`gemini-3.1-flash-lite`、`gemini-3.1-pro`、`gemini-3.6-flash`、`grok-4.5`、`claude-sonnet-4.5`、`kimi-k2.7-code` 等）；价目表已按快照重建。该总数随巡检/自愈漂移，以控制台实时为准。
- **海外最低折扣口径由 0.1 折改为约 0.16 折**：`gpt-6.1-sol` 当日已调至约 ¥0.34/¥1.71（0.23 折），不再是最低折扣档；当前最低为 `gpt-6.2-sol`（官方 $2/$10 → 约 ¥0.23/¥1.14）。海外文本按上游成本每日自动调价，该数字会继续漂移，以控制台「模型与价格」为准。同时删除「最低单价 `claude-haiku-5.5` ¥0.26/¥1.31」旧口径（现为约 ¥0.11/¥0.53）。
- **注册口径**：注册唯一路径为微信扫码首次登录并绑定手机号（已不提供邮箱注册）；登录支持微信扫码 / 手机号+短信 / 手机号+密码。
- 文档补站内产品页入口：模型 API 平台、技能库、作品墙、企业版、AI 支付（内测准备中）。

## v1.6.3 — 2026-12-24

- **新增 3 个国产引流模型**，由词元特价市场多供应商轮换供给（每型号至多 3 路、至少 2 路独立上游，每日自动核对上游目录、稳定性与成本价差，异常自动摘除并告警），按官方挂牌价折扣挂牌（人民币 / 100 万 tokens，入 / 出）：
  - `qwen3.8-flash`：官方 ≈¥0.83 / ¥2.80 → **¥0.249 / ¥0.84**（3 折）
  - `deepseek-flash`：DeepSeek 2026-12-14 新款，官方 ≈¥1.10 / ¥4.40 → **¥0.33 / ¥1.32**（3 折）
  - `glm-5.3-flashx`：官方 ¥2.00 / ¥7.00 → **¥0.80 / ¥2.80**（GLM 系 4 折，缓存命中 ¥0.228）
- **恢复 10 个因渠道故障掉线的在售模型**（价格与 2026-12-22 挂牌一致，未调价）：`claude-sonnet-4.5`、`grok-4.5`、`kimi-k2.7-code`、`gpt-image-2.6`、`gpt-image-2`、`gemini-2.5-flash`、`gemini-3.1-pro`、`gemini-3.1-flash-image`、`grok-imagine-image`、`deepseek-v4.1-flash-261214`。
- 在售模型 87 → **102**；其他模型与价格不变。

## v1.6.2 — 2026-12-23

- **GPT 生图最低 ¥0.05/张**：`gpt-image-2.5`、`gpt-image-2.6`、`gpt-image-2.5-flare`、`gpt-image-2.6-flare`、`gpt-image-2.5-sunburst`、`gpt-image-2.6-sunburst`、`gpt-image-2` 统一按 **¥0.05/张** 挂牌；每日上游调价只在该地板之上跟随。
- **创作台图像工作台**同步为 **¥0.05/张**（`image.generate` 新价格版本 50,000 micros）；新客体验额度调整为 **150,000 micros（等值 3 张图）**。
- 其他生图（`grok-imagine-image`、`gemini-3.1-flash-image`）、文本与视频价格不变。

## v1.6.1 — 2026-12-23

- **`hy4flash-free` 下架**：该免费型号已从平台移除，`/v1/models` 不再列出，调用将返回 `model_not_found`；请改用 `hy4flash`（¥0.08 / ¥0.31 每百万 tokens，3 折）或其他在售模型。
- **国产文本价格口径**：最低价改为 `hy4flash` ¥0.08 / ¥0.31 每百万 tokens；DeepSeek 系 3 折、GLM 系 4 折、其余国产 3 折起不变。
- 在售模型数以控制台「模型与价格」实时清单为准。

## v1.6.0 — 2026-12-19

- **新增 22 个视频模型**，支持按条或按秒计费。原 13 个视频型号下架，请按最新目录更新模型名。在售模型 87 → **96**。
- **视频调用接口**：OpenAI Videos 兼容 `POST /v1/videos`（`model`、`prompt`、`seconds`、`size` 或 `aspect_ratio`；可选 `image`/`input_reference` 传公网 HTTPS 图片做首帧，或 `reference_images` 传参考图），返回任务 id；`GET /v1/videos/{id}` 轮询（`queued`/`in_progress`/`completed`/`failed`）；`GET|HEAD /v1/videos/{id}/content` 下载成片。计费按模型与实际秒数：按条模型一口价，按秒模型按秒计费。
- **代表价（默认 5 秒/条）**：`happywan-a-480p` ¥1.60（480p 按秒 ¥0.32/秒，最低）、`happywan-720p` ¥2.00（720p 一口价）、`seedance-2.5-max-720p` ¥9.00、`seedance-2.5-max-4k` ¥17.00。完整 22 行价目见 [模型与价格](./models-and-pricing.md)。
- 其他文本与生图模型、价格不变。

## v1.5.9 — 2026-12-17

- **国产文本分系折扣**：**DeepSeek 系改按厂商「高峰标准价」×0.3（3 折）**——过去按「空闲时段价」3 折计价，对外折扣口径与页面对不齐，本批统一到高峰标准价基准；**GLM 系 ×0.4（4 折）**，其余国产文本折扣不变（×0.3 起）。输入与输出、缓存命中同折扣同比例调整。
- 代表价（人民币 / 100 万 tokens，入 / 出）：`deepseek-v4.1-flash` ¥0.30/¥1.20 → **¥0.60/¥2.40**；`deepseek-v4-pro` ¥1.35/¥4.05 → **¥2.70/¥8.10**；`glm-5.3` ¥2.40/¥8.40 → **¥3.20/¥11.20**；`glm-5.3-flash` ¥0.24/¥0.84 → **¥0.32/¥1.12**；`glm-4.7` ¥0.60/¥2.40 → **¥0.80/¥3.20**；`glm-5` ¥1.20/¥5.40 → **¥1.60/¥7.20**；`glm-5-turbo` ¥1.50/¥6.60 → **¥2.00/¥8.80**；`glm-5.1` ¥1.80/¥7.20 → **¥2.40/¥9.60**；`glm-5.2` / `glm-5.4` ¥2.40/¥8.40 → **¥3.20/¥11.20**；`glm-4.5-air` ¥0.24/¥0.60 → **¥0.32/¥0.80**。
- **口径漂移型号一并归位**：`glm-4.5` / `glm-4.6` 按 Z.AI 国际按量价（$0.6/$2.2）精确 4 折 → **¥1.75/¥6.42**（输出与输入比例同步到官方比价）；`glm-5.3-flashx` 精确 4 折 → **¥0.80/¥2.80**（补齐缓存命中价 ¥0.228）；`deepseek-v4-flash`（原厂价待核，市场同名 ≈¥0.66/¥1.31）随系列同幅上调 → **¥0.24/¥0.96**。
- 其他国产模型（Kimi / MiniMax / Step / hy4 系等）与海外、生图、视频价格均不变。

## v1.5.8 — 2026-12-03

- **13 个 `-t` 后缀型号下架**：请将 `glm-5.3-t`、`deepseek-v4.1-flash-t`、`kimi-k3-t` 等改为不带 `-t` 的原型号，在售模型由 100 个调整为 87 个。
- **DeepSeek 系列**：优化回答风格，减少重复说明，调用方式不变。

## v1.5.7 — 2026-12-03

- **新增 `glm-5.4`（官方价 3 折）**：智谱官方称 GLM-5.4 与 GLM-5.3 同价（¥8 / ¥28 每百万 tokens，缓存 ¥2），本站挂牌 **¥2.40 / ¥8.40**。模型名 `glm-5.4`，`/v1/chat/completions` 直接调用。
- **新增 `space-bunny`（官方价 3 折）**：Space-Bunny 已被 MiniMax 认领为 **MiniMax M3.1-Flash 的早期版本**，按 MiniMax 公开价 ¥1 / ¥4（缓存 ¥0.1）折后挂牌 **¥0.30 / ¥1.20**。
- 两个型号实测均返回 200；在售模型 98 → **100**。
- `glm-5.4-t` 暂不上架。


## v1.5.6 — 2026-12-03

- **新增 `-t` 后缀的国产文本型号**：当时售价为官方价 3.5 折，后续下架情况见新版记录。
- **调用方式不变**：使用 `POST /v1/chat/completions`，通过 `model` 指定型号。
- **代表价（人民币 / 100 万 tokens，入 / 出，2026-12-03 读回）**：`glm-5.3-t` ¥2.80/¥9.80、`deepseek-v4-pro-t` ¥3.15/¥9.45、`kimi-k3-t` ¥7.00/¥35.00、`hy4flash-t` ¥0.0894/¥0.359。
- **注意固定上下文**：这些型号每次请求包含固定上下文（实测约 2.1 万 input tokens），按实际 token 计费；短问答不划算，长任务才合适，控制台日志可核对每次的 prompt/completion tokens。
- **暂未上架**：`qwen4-max`、`glm-5.4` 等型号当时尚不可用。

## v1.5.5 — 2026-12-03

- **`gemini-3-pro-image` 下架**，公开价目不再展示。
- `gpt-image-2` 调用方式与价格（¥0.0641/张）不变。

## v1.5.4 — 2026-12-03

- **海外文本与生图降价**。代表变化（人民币 / 100 万 tokens，入 / 出，2026-12-03 读回）：`gpt-6-sol` ¥0.26/¥1.30、`claude-haiku-5.5` ¥0.26/¥1.31（原 ¥2.98/¥14.89）、`claude-opus-4.8` ¥1.31/¥6.57、`gemini-3.8-flash` ¥1.53/¥7.63、`gemini-3.1-pro` ¥11.44/¥68.66。最低折扣变为 **0.1 折**（`gpt-6.1-sol` 官方 $2/$10 → 约 ¥0.15/¥0.76），旧「0.49 折」口径作废。
- **生图按张价大幅下调**（2026-12-03 读回）：`gpt-image-2.5`、`gpt-image-2.6` **¥0.0189/张起**（原 ¥0.05/张）；`gpt-image-2.6-flare` ¥0.0289/张（原 ¥0.05）、`gpt-image-2.5-flare` ¥0.0192/张（原 ¥0.25）、`gpt-image-2.6-sunburst` ¥0.0305/张（原 ¥0.50）、`gpt-image-2` ¥0.0641/张（原 ¥0.40）、`grok-imagine-image` ¥0.111/张。生图最低价口径由「¥0.05/张起」改为「¥0.0189/张起」。
- `gemini-3-pro-image` 当时暂时不可用。
- 缓存计费口径不变：海外模型缓存命中 token（`cached_tokens`）按输入全价计费、不打折（v1.5.3）。

## v1.5.3 — 2026-12-03

- **Gemini 系扩容：新增 6 个在售模型**，在售模型 80 → **86 个**：`gemini-3.8-flash`、`gemini-4-neon`、`gemini-3.5-flash-lite`、`gemini-3.1-flash-lite`、`gemini-3.6-flash`、`gemini-3.1-pro`。OpenAI 兼容 `/v1/chat/completions` 直接调用，模型名即上列。
- **Gemini 价格**：2026-12-03 挂牌（人民币 / 100 万 tokens，入 / 出）：`gemini-3.8-flash` ¥2.54/¥12.71、`gemini-4-neon` ¥7.63/¥38.14、`gemini-3.5-flash-lite` ¥1.13/¥9.42、`gemini-3.1-flash-lite` ¥1.65/¥9.92、`gemini-3.6-flash` ¥4.83/¥24.16、`gemini-3.1-pro` ¥19.07/¥114.43。价格可能调整，实时以控制台为准。
- **缓存计费**：海外文本模型的缓存命中 token（`cached_tokens`）按输入全价计费。
- **未上架型号**：`gemini-3.7`、`gemini-2.5-flash-lite` 和 `gemini-nano-banana-2.1`。

## v1.5.2 — 2026-11-30

- **海外模型服务更新**：`claude-fable-5.2`、`claude-haiku-5.5`、`gemini-4-hydrogen`、`gpt-image-2.6-flare` 的模型名与调用方式不变。
- **`claude-haiku-5.5` 涨价至官方价**：每百万 tokens 输入/输出 **¥0.31 / ¥1.56 → ¥0.73 / ¥3.65**（官方 $0.1/$0.5，按 7.3 CNY/USD 折算）。


## v1.5.1 — 2026-11-28

勘误 v1.5.0 的 Gemini CLI 接入说明，三处照着做会失败：

- **`--skip-trust` 改为 `GEMINI_CLI_TRUST_WORKSPACE=true`**。CLI 加载 `~/.gemini/.env` 发生在解析命令行参数之前，`--skip-trust` 生效时该文件已按「未信任目录」规则跳过，于是 `GEMINI_API_KEY` / `GOOGLE_GEMINI_BASE_URL` 全部读不到，报 `Could not load the default credentials` 或弹窗要求重输 Key。v1.5.0 把这个组合写成了推荐写法。<br>正确写法：`GEMINI_CLI_TRUST_WORKSPACE=true gemini --approval-mode yolo`，或把目录写进 `~/.gemini/trustedFolders.json` 的 `"TRUST_FOLDER"`。
- **`selectedType` 必须是 `gemini-api-key`**。写成 `vertex-ai` 时 CLI 会忽略 `GEMINI_API_KEY`、改取 Google Application Default Credentials，报错与网络故障相似。CC Switch 导入后若鉴权方式不对，需在 `~/.gemini/settings.json` 手动改正。
- **必须指定 `GEMINI_MODEL`**。CLI 内置默认模型（`gemini-2.5-pro`、`gemini-3.1-pro-preview-customtools`）本站不支持，返回 `503 model_not_found`。在 `~/.gemini/.env` 加 `GEMINI_MODEL=gemini-4-argon`（或本站任一 `gemini-*`）。

## v1.5.0 — 2026-11-28

- **新增 Gemini 原生端点**：`/v1beta/models/{model}:generateContent` 与 `:streamGenerateContent?alt=sse`，鉴权头 `x-goog-api-key`，`GET /v1beta/models` 返回模型列表。官方 Gemini CLI、Google SDK 可直接接入，不再需要自建协议转换层。
- **CC Switch 导入支持 Gemini CLI**：控制台令牌行末「⋯」→「CC Switch」新增 Gemini CLI 选项，导入页 <https://yuzhideep.cn/ccswitch/> 同步上线。
- **接入注意**：`GOOGLE_GEMINI_BASE_URL` 填 `https://yuzhideep.cn`，**不要带 `/v1beta` 后缀**——CLI 会自己拼 `/v1beta/models/...`，带上会变成 `/v1beta/v1beta/...` 返回 404。另需在 `~/.gemini/settings.json` 补 `"security": {"auth": {"selectedType": "gemini-api-key", "useExternal": true}}`，否则报 `Invalid auth method selected`。
- **新增三个 CLI 的免确认启动命令**（仅供可信目录）：`claude --dangerously-skip-permissions`、`codex --dangerously-bypass-approvals-and-sandbox`、`gemini --skip-trust --approval-mode yolo`。其中 Gemini CLI 单给 `--approval-mode yolo` 会被目录信任检查强制改回 `default` 并退出。

## v1.4.0 — 2026-11-27

- 刷新公开价目与「最低价 / 最低折扣」口径（以控制台 `/api/pricing` 2026-11-27 读回为准）：
  - **国产文本**：`hy4flash-free` 保持 **¥0**；付费国产文本 **3 折起**。示例：`glm-5.3` 官方 ¥8 / ¥28 → 本站 ¥2.40 / ¥8.40；`deepseek-v4.1-flash` 官方 ¥1 / ¥4 → ¥0.30 / ¥1.20；`kimi-k3` 官方 ¥8 / ¥40 → ¥2.40 / ¥12.00。
  - **海外文本**：最低折扣从 1.8 折改为 **0.49 折**（`claude-opus-4.8` 官方 $5/$25 → 约 ¥1.80 / ¥9.00 每百万 tokens）；最低单价 `claude-haiku-5.5` 约 ¥0.31 / ¥1.56。
  - **生图**：`gpt-image-2.6`、`gpt-image-2.5`、`gpt-image-2.6-flare` 均为 **¥0.05/张**。
  - **视频**：`seedance-2.0-mini-5s` **¥2.25/条**（¥0.45/秒 × 5 秒）；最低折扣档 `minimax-h3-6s` 约 **8 折**（¥2.40/6 秒，参考价估算）。
- 旧版「海外文本最低 1.8 折 / 没有 0.0x 折」的写法作废：当前公开价目最低为 0.49 折，但只适用于对应模型，不是全体海外模型承诺。
- 价格可能调整，实时价以控制台「模型与价格」与 `/api/pricing` 为准；不承诺 SLA。

## v1.3.0 — 2026-11-25

- 新增模型供给，在售模型从 63 个增至 **80 个**：新增 `qwen3.8-max`、`qwen3.8-flash`、`qwen4-max`、`glm-5.3-flashx`、`kimi-k2.7-code`、`minimax-m3`、`claude-opus-4.6/4.7/4.8`、`claude-sonnet-4.5`、`gemini-2.5-flash`、`gpt-5.6-terra`、`gpt-6.1-terra`、`gpt-6.2-astra`、`gpt-image-2.5`、`gpt-image-2.6`、`grok-imagine-image`。
- 按次模型（图片、视频）计费单位修正为**人民币/次**，实际扣费与控制台、公开价目对齐；此前实际扣费约为公示价的 1/7.3。存量额度与已支付订单不受影响，新请求即时按公示价计费。
- `gemini-4-carbon` 完成模型服务切换，模型名与价格不变。
- 示例：`gpt-image-2.5-flare` ¥0.25/张、`gpt-image-2.6-flare` ¥0.05/张、`seedance-2.0-mini-5s` ¥2.25/条。

## v1.2.0 — 2026-11-24

- 国产文本价格口径统一为「厂商公开挂牌价 ×0.3（3 折）」，不再区分模型来源；国产视频保持 5 折（¥2.25/条起）；海外文本与生图价格不变。
- 示例价：`glm-5.3` 官方 ¥4.16 / ¥14.56 → 本站 ¥1.25 / ¥4.37；`glm-4.6` 官方 ¥4 / ¥8 → ¥1.20 / ¥2.40。
- 存量额度与已支付订单不受影响；新请求即时按新价计费，控制台「模型与价格」与 `/api/pricing` 为准。

## v1.1.0 — 2026-11-23

- 国产文本价格口径调整为：16 个文本模型按「厂商公开挂牌价 ×0.3（3 折）」；其他国产文本保持「×0.5（5 折）」；国产视频保持 5 折（¥2.25/条起）；海外文本与生图价格不变。
- 示例价：`glm-5.3` 官方 ¥4.16 / ¥14.56 → 本站 ¥1.25 / ¥4.37；`glm-4.6` 官方 ¥4 / ¥8 → ¥2.04 / ¥4.09。
- 存量额度与已支付订单不受影响；新请求即时按新价计费，控制台「模型与价格」与 `/api/pricing` 为准。

## v1.0.0 — 2026-11-22

- 首次公开发布接入文档：产品定义、快速开始、接口参考、模型与价格、错误码、限额、FAQ。
- 价格口径固定为：国产文本官方价 ×0.5、海外文本 1.8 折起（0.18 倍）、生图 ¥0.05/张起、视频 ¥2.25/条起；当前 63 个在售模型，以控制台公开价目为准。
- 默认限额：每令牌 60 次/分钟。
- 公开价目示例：`deepseek-v4.1-flash`、`deepseek-v4-pro`、`glm-5.3`、`glm-5.3-flash`、`kimi-k3`、`kimi-k3.1-pro`。
- 品牌总站新增接入文档页：<https://www.xiaodouap.cn/llm-api/>。

## 记录规范

- 新增模型：写模型 ID、上线日期、输入/输出价。
- 价格调整：写旧价、新价、生效日期；不覆盖历史。
- 限额调整：写旧值、新值、对存量的影响。
- 接口变更：写字段、兼容期、弃用日期。
