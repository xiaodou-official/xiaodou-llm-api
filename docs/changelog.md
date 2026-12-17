# 变更记录

本文只记**对调用方有影响**的变化：接口、模型供给、价格口径、限额、错误码。文案润色不记。

## v1.5.9 — 2026-12-17

- **国产文本分系折扣**：**DeepSeek 系改按厂商「高峰标准价」×0.3（3 折）**——过去按「空闲时段价」3 折计价，对外折扣口径与页面对不齐，本批统一到高峰标准价基准；**GLM 系 ×0.4（4 折）**，其余国产文本折扣不变（×0.3 起）。输入与输出、缓存命中同折扣同比例调整。
- 代表价（人民币 / 100 万 tokens，入 / 出）：`deepseek-v4.1-flash` ¥0.30/¥1.20 → **¥0.60/¥2.40**；`deepseek-v4-pro` ¥1.35/¥4.05 → **¥2.70/¥8.10**；`glm-5.3` ¥2.40/¥8.40 → **¥3.20/¥11.20**；`glm-5.3-flash` ¥0.24/¥0.84 → **¥0.32/¥1.12**；`glm-4.7` ¥0.60/¥2.40 → **¥0.80/¥3.20**；`glm-5` ¥1.20/¥5.40 → **¥1.60/¥7.20**；`glm-5-turbo` ¥1.50/¥6.60 → **¥2.00/¥8.80**；`glm-5.1` ¥1.80/¥7.20 → **¥2.40/¥9.60**；`glm-5.2` / `glm-5.4` ¥2.40/¥8.40 → **¥3.20/¥11.20**；`glm-4.5-air` ¥0.24/¥0.60 → **¥0.32/¥0.80**。
- **口径漂移型号一并归位**：`glm-4.5` / `glm-4.6` 按 Z.AI 国际按量价（$0.6/$2.2）精确 4 折 → **¥1.75/¥6.42**（输出与输入比例同步到官方比价）；`glm-5.3-flashx` 精确 4 折 → **¥0.80/¥2.80**（补齐缓存命中价 ¥0.228）；`deepseek-v4-flash`（原厂价待核，市场同名 ≈¥0.66/¥1.31）随系列同幅上调 → **¥0.24/¥0.96**。
- 其他国产模型（Kimi / MiniMax / Step / hy4 系等）与海外、生图、视频价格均不变。

## v1.5.8 — 2026-12-03

- **下架 Trea 供货线（`-t` 后缀型号）**：Trae 账号池凭证全部过期，13 个 `-t` 型号（`glm-5.3-t`、`deepseek-v4.1-flash-t`、`kimi-k3-t` 等）已停供并从模型列表与价目撤下，在售 100 → 87。WorkBuddy 线（`glm-5.3`、`deepseek-v4.1-flash` 等原名）不受影响。仍在用 `-t` 型号的调用请改回原名；Trae 账号恢复后会按变更记录重新上架。
- **DeepSeek 系列启用「专注模式」**：对 `deepseek-*` 型号的请求前置注入专注模式 system 提示（直接给结果、少铺垫、不复述边界），并在模型软拒绝时自动换措辞重发（最多两次）；接口、模型名与计费口径不变。流式首字节可能略延迟（缓冲约 400 字符用于判定）。

## v1.5.7 — 2026-12-03

- **新增 `glm-5.4`（WorkBuddy 线，官方价 3 折）**：智谱官方称 GLM-5.4 与 GLM-5.3 同价（¥8 / ¥28 每百万 tokens，缓存 ¥2），本站挂牌 **¥2.40 / ¥8.40**。模型名 `glm-5.4`，`/v1/chat/completions` 直接调用。
- **新增 `space-bunny`（WorkBuddy 线，官方价 3 折）**：Space-Bunny 已被 MiniMax 认领为 **MiniMax M3.1-Flash 的早期版本**，按 MiniMax 公开价 ¥1 / ¥4（缓存 ¥0.1）折后挂牌 **¥0.30 / ¥1.20**；上游可能随后下线该匿名名，下线时会按变更记录通知。
- 两个型号实测均返回 200；在售模型 98 → **100**。
- **Trea 线 `glm-5.4` 暂不上架**：`glm-5.4-t` 实测上游 502（与 `qwen4-max` 同因，账号档位不含），已从渠道摘除，等上游放量再加。
- **Trea 签到池偶发 HTTP 444**：返回 `Access Denied / X-TT-System-Error: 3`，是上游风控 WAF 拦截面板的高频查询，不是账号失效——模型调用、签到本身均正常（面板侧 72h 累计 1363 次请求、2834 积分）。已把面板余额刷新间隔从 5 分钟调到 30 分钟降低触发频率。

## v1.5.6 — 2026-12-03

- **国产文本新增 Trea 供货线（官方价 3.5 折）**：同名模型在价目里出现两次——原名（如 `glm-5.3`）走 WorkBuddy 账号池按官方价 3 折；带 `-t` 后缀的 `glm-5.3-t` 走 Trae 账号池按官方价 **3.5 折**。上线 13 个型号：`glm-5.3-t`、`glm-5.3-flash-t`、`glm-5.3-flashx-t`、`deepseek-v4.1-flash-t`、`deepseek-v4-pro-t`、`kimi-k3-t`、`kimi-k3.1-pro-t`、`minimax-m3-t`、`minimax-m3.1-flash-t`、`mimo-v2.6-pro-t`、`qwen3.8-flash-t`、`qwen3.8-max-t`、`step-5-preview-t`。
- **调用方式不变**：仍是 `POST /v1/chat/completions` + `https://yuzhideep.cn/v1`，把 `model` 换成带 `-t` 的名字即可走 Trea 线；两条线的计费分别按各自倍率结算，输出价同样 3.5 折（输入/输出比例保持官方口径）。
- **代表价（人民币 / 100 万 tokens，入 / 出，2026-12-03 读回）**：`glm-5.3-t` ¥2.80/¥9.80、`deepseek-v4-pro-t` ¥3.15/¥9.45、`kimi-k3-t` ¥7.00/¥35.00、`hy4flash-t` ¥0.0894/¥0.359。
- **注意固定上下文**：Trae 线每次请求会带上游 IDE 的固定上下文（实测约 2.1 万 input tokens），按实际 token 计费；短问答不划算，长任务才合适，控制台日志可核对每次的 prompt/completion tokens。
- **暂未上架**：`qwen4-max` 上游当前返回 502（账号档位不含），`glm-5.4`、`Doubao-Seed-*`、`kimi-k3.1-pro-highspeed`、`mimo-v2.6-flash` 缺官方公开挂牌价；补齐后按同一规则加入。

## v1.5.5 — 2026-12-03

- **`gemini-3-pro-image` 下架**：灵鹿上游已将该型号从目录撤除，词元市场暂无稳定货源（唯一挂牌 24h 成功率 40%，未达 95% 门槛）。已从渠道摘除，公开价目不再展示；在售模型 86 → **85 个**。恢复供给（词元出稳定档或换源）后会按变更记录另行通知。
- **`gpt-image-2` 供给渠道收敛**：该型号已迁词元渠道（v1.5.4），本次从已失效的灵鹿渠道同步摘除，调用方式与价格（¥0.0641/张）不变。

## v1.5.4 — 2026-12-03

- **海外文本与生图全线降价：零售价从「上游成本 ×5」调整为「上游成本 ×3」**，每天 05:00 随上游轮换自动调价的机制不变。代表变化（人民币 / 100 万 tokens，入 / 出，2026-12-03 读回）：`gpt-6-sol` ¥0.26/¥1.30、`claude-haiku-5.5` ¥0.26/¥1.31（原 ¥2.98/¥14.89）、`claude-opus-4.8` ¥1.31/¥6.57、`gemini-3.8-flash` ¥1.53/¥7.63、`gemini-3.1-pro` ¥11.44/¥68.66。最低折扣变为 **0.1 折**（`gpt-6.1-sol` 官方 $2/$10 → 约 ¥0.15/¥0.76），旧「0.49 折」口径作废。
- **生图按张价大幅下调**（同口径 ×3，2026-12-03 读回）：`gpt-image-2.5`、`gpt-image-2.6` **¥0.0189/张起**（原 ¥0.05/张）；`gpt-image-2.6-flare` ¥0.0289/张（原 ¥0.05）、`gpt-image-2.5-flare` ¥0.0192/张（原 ¥0.25）、`gpt-image-2.6-sunburst` ¥0.0305/张（原 ¥0.50）、`gpt-image-2` ¥0.0641/张（原 ¥0.40）、`grok-imagine-image` ¥0.111/张。生图最低价口径由「¥0.05/张起」改为「¥0.0189/张起」。
- **`gpt-image-2` 供货渠道由灵鹿迁至词元**（灵鹿目录已撤该型号）；`gemini-3-pro-image` 灵鹿已撤目录、词元暂无稳定货源，暂时保留挂牌但实际无供给，待下架或换源后另行通知。
- 缓存计费口径不变：海外模型缓存命中 token（`cached_tokens`）按输入全价计费、不打折（v1.5.3）。

## v1.5.3 — 2026-12-03

- **Gemini 系扩容：新增 6 个在售模型**，在售模型 80 → **86 个**：`gemini-3.8-flash`、`gemini-4-neon`、`gemini-3.5-flash-lite`、`gemini-3.1-flash-lite`、`gemini-3.6-flash`、`gemini-3.1-pro`。OpenAI 兼容 `/v1/chat/completions` 直接调用，模型名即上列。
- **定价口径**：Gemini 海外文本按**上游采购成本 ×5** 挂牌，每天 05:00 随上游轮换自动调价（与 2026-12-01 起的海外文本自动调价同机制）。2026-12-03 挂牌（人民币 / 100 万 tokens，入 / 出）：`gemini-3.8-flash` ¥2.54/¥12.71、`gemini-4-neon` ¥7.63/¥38.14、`gemini-3.5-flash-lite` ¥1.13/¥9.42、`gemini-3.1-flash-lite` ¥1.65/¥9.92、`gemini-3.6-flash` ¥4.83/¥24.16、`gemini-3.1-pro` ¥19.07/¥114.43。价格会随上游成本逐日浮动，实时以控制台为准。
- **缓存计费口径**：全部海外文本模型的缓存命中 token（`cached_tokens`）按输入全价计费、不打折（`CacheRatio=1`）。当前词元上游计量不单独结算缓存折扣，此口径保证缓存 token 与普通 token 同为 5 倍毛利，不会出现缓存倒挂亏损。
- **未接入说明**：上游暂无 `gemini-3.7` 供给；`gemini-2.5-flash-lite`（24h 成功率 39%）、`gemini-nano-banana-2.1`（样本不足）未达稳定性门槛，暂不上架。

## v1.5.2 — 2026-11-30

- **上游整合：灵鹿特价号池退出，海外模型全部改由词元（tk1688 市场）供货**。灵鹿上游已把海外文本/生图档下线（`normal` 档返回 `offer_forbidden`，多模型返回 `model_not_found`）；`claude-fable-5.2`、`claude-haiku-5.5`、`gemini-4-hydrogen`、`gpt-image-2.6-flare` 自 2026-11-30 起改挂 tk1688 轮换渠道，模型名与调用方式不变。
- **`claude-haiku-5.5` 涨价至官方价**：每百万 tokens 输入/输出 **¥0.31 / ¥1.56 → ¥0.73 / ¥3.65**（官方 $0.1/$0.5，按 7.3 CNY/USD 折算）。原特价档随灵鹿下线，词元采购成本约为官方价 7.7 折，无法再按原价零售；调整后仍是在售海外文本最低单价。
- **视频与两张档期图片模型仍在灵鹿**：`seedance-*`、`wan-3.0-*`、`minimax-h3-6s` 等视频模型与 `gemini-3-pro-image`、`gpt-image-2` 词元市场暂无同款货源，暂由灵鹿特价档继续供货；若灵鹿侧再下线，会按变更记录另行通知。

## v1.5.1 — 2026-11-28

勘误 v1.5.0 的 Gemini CLI 接入说明，三处照着做会失败：

- **`--skip-trust` 改为 `GEMINI_CLI_TRUST_WORKSPACE=true`**。CLI 加载 `~/.gemini/.env` 发生在解析命令行参数之前，`--skip-trust` 生效时该文件已按「未信任目录」规则跳过，于是 `GEMINI_API_KEY` / `GOOGLE_GEMINI_BASE_URL` 全部读不到，报 `Could not load the default credentials` 或弹窗要求重输 Key。v1.5.0 把这个组合写成了推荐写法。<br>正确写法：`GEMINI_CLI_TRUST_WORKSPACE=true gemini --approval-mode yolo`，或把目录写进 `~/.gemini/trustedFolders.json` 的 `"TRUST_FOLDER"`。
- **`selectedType` 必须是 `gemini-api-key`**。写成 `vertex-ai` 时 CLI 会忽略 `GEMINI_API_KEY`、改取 Google Application Default Credentials，报错与网络故障相似。CC Switch 导入后若鉴权方式不对，需在 `~/.gemini/settings.json` 手动改正。
- **必须指定 `GEMINI_MODEL`**。CLI 内置默认模型（`gemini-2.5-pro`、`gemini-3.1-pro-preview-customtools`）本站没有渠道，返回 `503 model_not_found`。在 `~/.gemini/.env` 加 `GEMINI_MODEL=gemini-4-argon`（或本站任一 `gemini-*`）。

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
