# 小豆AI大模型聚合 接口平台 · API 接入文档

> 一个 OpenAI 兼容入口，调用 GLM、DeepSeek、Kimi、Gemini 等 87 个在售模型：国产文本 **¥0.08/百万 tokens 起、3 折起**，海外文本 **0.16 折起**，GPT 生图 **¥0.05/张起**，视频 **¥1.60/条起**。

<p align="center">
  <img src="./assets/readme/hero.svg" width="880" alt="小豆AI大模型聚合 接口平台：一个 OpenAI 兼容地址调用 87 个在售模型，国产文本 ¥0.08 起、海外文本 0.16 折起、GPT 生图 ¥0.05/张起、视频 ¥1.60/条起">
</p>

**价格一眼看完（2026-12-24 公开价目，在售 102 个模型）**：国产文本 **¥0.08 / ¥0.31 每百万 tokens 起**（`hy4flash`）、**3 折起**（DeepSeek 系 3 折：`deepseek-v4.1-flash` ¥0.60/¥2.40；GLM 系 4 折：`glm-5.3` ¥3.20/¥11.20）｜ 海外文本 **0.16 折起**（`gpt-6.2-sol` 官方 $2/$10 → 约 ¥0.23 / ¥1.14，比官方直连便宜约 98%）｜ 生图 **¥0.05/张起**（`gpt-image-2.5` 与 `2.6` 系列共 5 个型号）｜ 视频 **¥1.60/条起**（`happywan-a-480p`，480p 按秒 ¥0.32/秒 × 5 秒；720p 一口价 `happywan-720p` ¥2.00/条），共 22 个视频模型

> 价格口径以本页为准：海外文本最低是 **0.16 折（官方价 0.016 倍）** 的 `gpt-6.2-sol`，不是所有海外模型都 0.16 折；国产文本最低 **¥0.08 / ¥0.31 每百万 tokens**（`hy4flash`），国产模型 **3 折起**。价格可能调整，以控制台「模型与价格」为准。

**直接找**：[30 秒接入](#30-秒接入) ｜ [导入 CC Switch](#导入-cc-switchclaude-code--codex--gemini-cli) ｜ [支持哪些模型](#支持哪些模型) ｜ [价格怎么算](#价格怎么算) ｜ [接口清单](#接口清单) ｜ [错误码](#错误码与排查) ｜ [常见问题](#常见问题)

> 控制台（登录 / 令牌 / 额度）：<https://yuzhideep.cn/login> ｜ 充值：<https://yuzhideep.cn/topup/>
>
> API Base URL：`https://yuzhideep.cn/v1` ｜ 文档更新：2026-12-17

---

## 这个平台是什么

小豆AI大模型聚合 接口平台是宇智人工智能（深圳）有限公司运营的大模型 API 聚合服务：开发者只用**一个 OpenAI 兼容地址** `https://yuzhideep.cn/v1` 和一枚 `sk-` 开头的令牌，就能调用 GLM、DeepSeek、Kimi 等国产模型与部分海外模型；平台按 token、按张或按条计费：**国产文本低至 ¥0.08 / ¥0.31 每百万 tokens（`hy4flash`），国产文本 3 折起**、**海外文本低至 0.16 折（`gpt-6.2-sol`）**、**GPT 生图低至 ¥0.05/张**、**视频 ¥1.60/条起**；密钥、额度、限速与调用明细都在网页控制台管理。

它解决的是一个很具体的问题：同时用三四家模型时，每家一套密钥、一套计费、一套 SDK、一套错误码；换模型要改代码，对账要开四张表。把 `base_url` 指向本平台后，换模型只改 `model` 一个字段，账单也只有一份。

## 一分钟看清

| 项 | 值 |
| --- | --- |
| 产品名 | 小豆AI大模型聚合 接口平台 |
| 运营主体 | 宇智人工智能（深圳）有限公司 |
| 站点 / 控制台 | <https://yuzhideep.cn/> ｜ <https://yuzhideep.cn/login> |
| API Base URL | `https://yuzhideep.cn/v1` |
| 协议 | OpenAI Chat Completions（`POST /v1/chat/completions`）、OpenAI Videos（`POST /v1/videos` + 查询/下载）、模型列表（`GET /v1/models`） |
| 鉴权 | 请求头 `Authorization: Bearer sk-...` |
| 计费单位 | 人民币 / 100 万 tokens，输入与输出分别计价 |
| 国产文本价格 | **¥0.08 / ¥0.31 每百万 tokens 起**（`hy4flash`）；国产模型 **×0.3（3 折）起** |
| 海外文本价格 | 官方价 **0.16 折起**（示例：`gpt-6.2-sol` 官方 $2/$10 → 本站约 ¥0.23 / ¥1.14 每百万 tokens） |
| 生图价格 | **¥0.05/张起**（`gpt-image-2.5` 与 `2.6` 系列共 5 个型号） |
| 视频价格 | **¥1.60/条起**（`happywan-a-480p`，480p 按秒 ¥0.32/秒 × 5 秒；`happywan-720p` 720p 一口价 ¥2.00/条）；共 22 个视频模型，按条或按秒计费 |
| 注册方式 | 微信扫码首次登录，绑定手机号（短信验证）并设置密码即完成注册 |
| 默认限速 | 每令牌 **60 次/分钟** |
| 支持能力 | 流式输出（SSE）、多轮上下文、工具调用（以模型支持为准）、OpenAI SDK |
| 客户端导入 | CC Switch 一键导入 Claude Code / Codex / Gemini CLI（密钥列表行末「⋯」→「CC Switch」） |
| 计费口径 | 以控制台「模型与价格」公示为准；价格调整时平台同步公告 |
| 本仓定位 | 公开接入文档（内容 CC BY 4.0，示例代码 MIT） |

## 30 秒接入

```bash
# 1) 扫码注册并创建令牌：https://yuzhideep.cn/login  →  「令牌」页生成 sk-...
export XIAODOU_API_KEY="sk-你的令牌"

# 2) 发第一条请求：只改 base_url，其余与 OpenAI 一致
curl https://yuzhideep.cn/v1/chat/completions \
  -H "Authorization: Bearer $XIAODOU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4.1-flash",
    "messages": [{"role": "user", "content": "用一句话解释什么是 SSE"}],
    "stream": false
  }'
```

返回是标准 OpenAI 结构：

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "model": "deepseek-v4.1-flash",
  "choices": [
    { "index": 0, "message": { "role": "assistant", "content": "SSE 是……" }, "finish_reason": "stop" }
  ],
  "usage": { "prompt_tokens": 18, "completion_tokens": 36, "total_tokens": 54 }
}
```

三种语言的完整示例在 [`examples/`](./examples/)：`curl.sh`、`python_openai_sdk.py`、`node_openai_sdk.mjs`、`python_stream.py`。

## 导入 CC Switch（Claude Code / Codex / Gemini CLI）

CC Switch 是管理 Claude Code / Codex / Gemini CLI 供应商的开源工具（[ccswitch.io](https://ccswitch.io)）。本平台已内置导入入口：

1. 登录控制台，在「令牌 / API Keys」页新建一枚 `sk-` 令牌。
2. 在令牌行末点「⋯」→「CC Switch」，选 **Claude Code**、**Codex** 或 **Gemini CLI** 与主模型。
3. 浏览器唤起 CC Switch 后，核对地址与打码后的 Key，点「导入」。

没有装 CC Switch 的，先下载安装；也可以打开 <https://yuzhideep.cn/ccswitch/> 粘贴令牌，生成 `ccswitch://` 导入链接（Key 只在浏览器本地拼接，不上传服务器）。

- Claude Code 用本平台的 Claude 系列模型可直接选；用 GLM、DeepSeek 等非 Claude 模型时，选对应模型即可。
- Codex 建议选 `gpt-6-sol` 或 `gpt-6.1-sol`。
- Gemini CLI 端点填 `https://yuzhideep.cn`，**不要带 `/v1beta` 后缀**——CLI 会自己拼 `/v1beta/models/...`，带上会变成 `/v1beta/v1beta/...` 并返回 404。导入后还需补两步，见下节。
- 原生深链接不带余额查询脚本，卡片上不显示余额；余额以控制台为准。

### Gemini CLI 额外两步：声明鉴权方式、指定模型

CC Switch 只写入 `GOOGLE_GEMINI_BASE_URL` 与 `GEMINI_API_KEY`，不写鉴权方式和模型。两处都得自己补，否则报错各不相同。

**① 鉴权方式**。Gemini CLI 对自定义网关要求显式声明，且**必须是 `gemini-api-key`**。在 `~/.gemini/settings.json` 里加：

```json
"security": {
  "auth": { "selectedType": "gemini-api-key", "useExternal": true }
}
```

如果这里被写成 `vertex-ai`，CLI 会忽略 `GEMINI_API_KEY`，改去取 Google 的 Application Default Credentials，报 `Could not load the default credentials`——看着像网络问题，其实是鉴权方式错了。

**② 模型名**。CLI 的默认模型（`gemini-2.5-pro`、`gemini-3.1-pro-preview-customtools` 等）本平台没有渠道，不指定就会 `503 model_not_found`。在 `~/.gemini/.env` 里补一行，取值以 [支持哪些模型](#支持哪些模型) 里的 `gemini-*` 为准：

```bash
GEMINI_MODEL=gemini-4-argon
```

## 三个 CLI 的免确认启动命令

各 CLI 默认每次工具调用都要求人工确认，跑自动化或长时间任务时会被反复打断。需要连续执行时用下面这组参数（**会跳过所有权限确认，只在信任的项目目录里使用**）：

```bash
# Claude Code
claude --dangerously-skip-permissions

# Codex
codex --dangerously-bypass-approvals-and-sandbox

# Gemini CLI——用环境变量声明信任，不要用 --skip-trust（原因见下）
GEMINI_CLI_TRUST_WORKSPACE=true gemini --approval-mode yolo
```

关于 Gemini CLI 这一条有两个坑：

1. `--approval-mode yolo` 单独用**不够**。目录未被信任时，CLI 会把 approval mode 强制改回 `default` 并直接退出（提示 `Gemini CLI is not running in a trusted directory`）。
2. **`--skip-trust` 不能替代 `GEMINI_CLI_TRUST_WORKSPACE=true`**。CLI 加载 `~/.gemini/.env` 早于解析命令行参数，`--skip-trust` 生效得太晚，取值的那一刻目录仍被判为未信任；未信任时 CLI 只读项目内的 `./.env`，**跳过 `~/.gemini/.env`**。结果是 `GEMINI_API_KEY` 与 `GOOGLE_GEMINI_BASE_URL` 全都没进来，报 `Could not load the default credentials`，或弹窗要求重新输入 API Key——看起来像配置丢了，其实是标志位顺序问题。

`GEMINI_CLI_TRUST_WORKSPACE=true` 在进程启动前就生效，没有这个时序问题。也可以把目录写进 `~/.gemini/trustedFolders.json`，之后连环境变量都不用带：

```json
{ "/你的/项目/路径": "TRUST_FOLDER" }
```

另外，Gemini CLI 在非交互模式（`-p`）下默认只给只读工具；要写文件、跑命令同样需要 `--approval-mode yolo`。


## 支持哪些模型

当前可用模型以控制台「模型与价格」为准，也可以用接口自己拉：

```bash
curl https://yuzhideep.cn/v1/models -H "Authorization: Bearer $XIAODOU_API_KEY"
```

公开价目示例（2026-12-24 匿名 `/api/pricing` 快照；共 **87 个在售模型**：28 个国产文本、32 个海外文本、5 个 GPT 生图、22 个视频）：

**四类最低价 / 最低折扣（先看这张）**

| 类型 | 最低价（本站） | 最低折扣（按公开参考价） |
| --- | --- | --- |
| 国产文本 | 最低 `hy4flash` **¥0.08 / ¥0.31** | **3 折起**（`deepseek-v4.1-flash`、`hy4flash` 等；GLM 系 4 折） |
| 海外文本 | `gpt-6.2-sol` 约 **¥0.23 / ¥1.14**（官方 $2/$10） | **0.16 折**（仅该模型；其余海外模型按实时挂牌价，每日可能调整） |
| 生图 | **¥0.05/张**（`gpt-image-2.5` 与 `2.6` 系列 5 个型号） | 约 **3.1 折**（对比市场参考价 ¥0.16/张） |
| 视频 | **¥1.60/条**（`happywan-a-480p`，480p 按秒 ¥0.32/秒 × 5 秒） | 按条或按秒计费（`happywan-720p` ¥2.00/条） |

> 折扣以厂商公开挂牌价或标注的市场参考价为基准；标「约」的参考价为估算或市场价，不参与实际扣费。

**国产文本：官方价折扣（DeepSeek 系 3 折、GLM 系 4 折；人民币 / 100 万 tokens，入 / 出）**

> DeepSeek 系按厂商「高峰标准价」×0.3、GLM 系按厂商公开挂牌价 ×0.4（2026-12-17 起）；其余国产 ×0.3 起。

| 模型 | 官方价 | 小豆价 |
| --- | --- | --- |
| `hy4flash` | 参考价 ≈¥0.26 / ¥1.03（市场参考） | **¥0.08 / ¥0.31** |
| `qwen3.8-flash` | ¥0.83 / ¥2.80 | **¥0.249 / ¥0.84** |
| `deepseek-flash` | ¥1.10 / ¥4.40 | **¥0.33 / ¥1.32** |
| `deepseek-v4-flash` | 原厂价待核（市场同名 ≈¥0.66 / ¥1.31） | **¥0.24 / ¥0.96** |
| `deepseek-v4.1-flash` | ¥2.00 / ¥8.00 | **¥0.60 / ¥2.40** |
| `deepseek-v4-pro` | ¥9.00 / ¥27.00 | **¥2.70 / ¥8.10** |
| `glm-5.3` | ¥8.00 / ¥28.00 | **¥3.20 / ¥11.20** |
| `glm-5.3-flash` | ¥0.80 / ¥2.80 | **¥0.32 / ¥1.12** |
| `glm-5.3-flashx` | ¥2.00 / ¥7.00 | **¥0.80 / ¥2.80** |
| `glm-4.7` | ¥2.00 / ¥8.00 | **¥0.80 / ¥3.20** |
| `glm-4.5-air` | ¥0.80 / ¥2.00 | **¥0.32 / ¥0.80** |
| `kimi-k3` | ¥8.00 / ¥40.00 | **¥2.40 / ¥12.00** |
| `kimi-k3.1-pro` | ¥5.20 / ¥27.20 | **¥1.56 / ¥8.16** |
| `minimax-m3.1-flash` | ¥1.00 / ¥4.00 | **¥0.30 / ¥1.20** |
| `step-5-preview` | ¥7.00 / ¥20.00 | **¥2.10 / ¥6.00** |

**海外文本：官方价 0.16 折起（2026-12-24 快照；按上游成本每日自动调价，共 38 个型号）**

| 模型 | 官方价（USD / 100 万 tokens，入 / 出） | 本站价（CNY / 100 万 tokens） | 约折扣 |
| --- | --- | --- | --- |
| `claude-haiku-5.5` | $0.1 / $0.5 | ¥0.11 / ¥0.53 | 1.4 折 |
| `gpt-5.6-terra` | $2 / $12 | ¥0.23 / ¥1.37 | 0.16 折 |
| `gpt-6.2-sol` | $2 / $10 | ¥0.23 / ¥1.14 | 0.16 折 |
| `gpt-6.1-terra` | — | ¥0.32 / ¥1.58 | — |
| `gpt-6-sol` | — | ¥0.34 / ¥1.69 | — |
| `gpt-6.1-sol` | $2 / $10 | **¥0.34 / ¥1.71** | 0.23 折 |
| `claude-haiku-4.5` | — | ¥0.38 / ¥1.89 | — |
| `grok-4.7` | — | ¥0.46 / ¥1.37 | — |
| `gemini-3.1-flash-lite` | — | ¥0.55 / ¥3.27 | — |
| `gemini-2.5-flash` | — | ¥0.60 / ¥4.99 | — |
| `gemini-3.5-flash-lite` | — | ¥0.60 / ¥5.04 | — |
| `claude-sonnet-5` | — | ¥0.76 / ¥3.81 | — |
| `grok-4.5` | — | ¥0.78 / ¥2.35 | — |
| `grok-4.6` | — | ¥0.78 / ¥2.35 | — |
| `gpt-6.2-astra` | — | ¥0.92 / ¥4.58 | — |
| `claude-opus-4.7` | $5 / $25 | ¥0.95 / ¥4.77 | 0.26 折 |
| `claude-opus-4.8` | — | ¥0.95 / ¥4.77 | — |
| `claude-opus-4.6` | $5 / $25 | ¥0.95 / ¥4.77 | 0.26 折 |
| `claude-opus-5` | — | ¥0.95 / ¥4.77 | — |
| `claude-sonnet-5.5` | — | ¥1.05 / ¥5.26 | — |
| `gpt-6-astra` | — | ¥1.14 / ¥5.72 | — |
| `gpt-5.6-sol` | — | ¥1.14 / ¥6.87 | — |
| `gemini-3.8-flash` | — | ¥1.16 / ¥5.81 | — |
| `gpt-6.3-astra` | — | ¥1.37 / ¥6.83 | — |
| `claude-opus-5.5` | $4 / $20 | ¥1.53 / ¥7.63 | 0.52 折 |
| `gemini-3.6-flash` | — | ¥1.64 / ¥8.18 | — |
| `gemini-4-hydrogen` | — | ¥1.79 / ¥8.94 | — |
| `gemini-3.1-pro` | — | ¥1.84 / ¥11.04 | — |
| `gemini-4-helium` | — | ¥2.33 / ¥11.63 | — |
| `claude-fable-5.2` | — | ¥2.89 / ¥14.45 | — |
| `claude-fable-5` | — | ¥3.68 / ¥18.40 | — |
| `claude-fable-5.1` | — | ¥3.81 / ¥19.07 | — |
| `gemini-4-neon` | — | ¥4.47 / ¥22.34 | — |
| `gemini-4-carbon` | — | ¥5.39 / ¥26.94 | — |
| `gemini-4-argon` | — | ¥6.31 / ¥31.54 | — |
| `claude-sonnet-5.6` | — | ¥6.48 / ¥32.42 | — |
| `claude-opus-5.6` | — | ¥11.44 / ¥57.22 | — |
| `claude-sonnet-4.5` | — | ¥19.71 / ¥98.55 | — |

> 上表为参考价格，实时价格以控制台为准。

**生图：按张（2026-12-24 快照，共 9 个型号）**

| 模型 | 价格 | 约折扣 |
| --- | --- | --- |
| `gemini-3.1-flash-image` | **¥0.05/张**（最低价） | — |
| `gpt-image-2` | **¥0.05/张** | — |
| `gpt-image-2.5` | **¥0.05/张** | — |
| `gpt-image-2.5-flare` | **¥0.05/张** | — |
| `gpt-image-2.5-sunburst` | **¥0.05/张** | — |
| `gpt-image-2.6` | **¥0.05/张** | — |
| `gpt-image-2.6-flare` | **¥0.05/张** | — |
| `gpt-image-2.6-sunburst` | **¥0.05/张** | — |
| `grok-imagine-image` | **¥0.05/张** | — |

**视频：按条 / 按秒（共 22 个模型）**

| 模型 | 价格（默认/5 秒） | 分辨率 / 计费说明 |
| --- | --- | --- |
| `happywan-a-480p` | **¥1.60/条**（¥0.32/秒，4–45 秒） | 480p |
| `happywan-720p` | **¥2.00/条**（3–15 秒一口价） | 720p |
| `seedance-2.0-720p` | **¥2.00/条**（4–15 秒一口价） | 720p |
| `seedance-2.0-fast-720p` | **¥2.00/条**（4–15 秒一口价） | 720p |
| `seedance-2.5-fast-720p` | **¥2.00/条**（按秒 ¥0.40/秒（5 秒约 ¥2.00/条，4–30 秒）） | 720p |
| `pixverse-v7-480p` | **¥2.10/条**（按秒 ¥0.42/秒（5 秒约 ¥2.10/条，4–60 秒）） | 480p |
| `happywan-a-720p` | **¥2.40/条**（按秒 ¥0.48/秒（5 秒约 ¥2.40/条，4–45 秒）） | 720p |
| `kling-4.5-720p` | **¥3.20/条**（按秒 ¥0.64/秒（5 秒约 ¥3.20/条，4–45 秒）） | 720p |
| `pixverse-v7-720p` | **¥3.20/条**（按秒 ¥0.64/秒（5 秒约 ¥3.20/条，4–60 秒）） | 720p |
| `happywan-a-1080p` | **¥3.90/条**（按秒 ¥0.78/秒（5 秒约 ¥3.90/条，4–45 秒）） | 1080p |
| `pixverse-v7-1080p` | **¥5.20/条**（按秒 ¥1.04/秒（5 秒约 ¥5.20/条，4–60 秒）） | 1080p |
| `kling-4.5-1080p` | **¥6.50/条**（按秒 ¥1.30/秒（5 秒约 ¥6.50/条，4–45 秒）） | 1080p |
| `happywan-40s-480p` | **¥7.20/条**（4–40 秒一口价） | 480p |
| `happywan-prime-480p` | **¥7.80/条**（4–45 秒一口价） | 480p |
| `seedance-2.5-max-720p` | **¥9.00/条**（4–30 秒一口价） | 720p |
| `happywan-prime-720p` | **¥9.80/条**（4–45 秒一口价） | 720p |
| `pixverse-v7-2k` | **¥10.00/条**（按秒 ¥2.00/秒（5 秒约 ¥10.00/条，4–60 秒）） | 2k |
| `happywan-prime-1080p` | **¥11.00/条**（4–45 秒一口价） | 1080p |
| `seedance-2.5-max-1080p` | **¥12.00/条**（4–30 秒一口价） | 1080p |
| `seedance-2.5-max-2k` | **¥14.00/条**（4–30 秒一口价） | 2k |
| `seedance-2.5-max-2160p` | **¥17.00/条**（4–30 秒一口价） | 2160p |
| `seedance-2.5-max-4k` | **¥17.00/条**（4–30 秒一口价） | 4k |

- 视频调用：OpenAI Videos 兼容 `POST /v1/videos`（`model`、`prompt`、`seconds`、`size` 或 `aspect_ratio`；可选 `image`/`input_reference` 传公网 HTTPS 图片做首帧），用 `GET /v1/videos/{id}` 轮询，完成后 `GET /v1/videos/{id}/content` 下载。

- 表里是**示例**，完整清单、上下文长度、最大输出与实时价格以控制台「模型与价格」为准；模型上下架会在控制台与 [CHANGELOG](./docs/changelog.md) 同步。
- 需要某个表里没有的模型，可以在 GitHub Issues 提，或邮件联系。

### 视频生成示例（OpenAI Videos 兼容）

```bash
# 1) 创建视频任务（model 从 /v1/models 或控制台「模型与价格」选择）
curl https://yuzhideep.cn/v1/videos \
  -H "Authorization: Bearer $XIAODOU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"happywan-720p","prompt":"清晨的海面，镜头缓慢推进，自然光。","seconds":"5","size":"1280x720"}'

# 2) 用返回的 id 轮询，直到 status=completed
curl https://yuzhideep.cn/v1/videos/<TASK_ID> -H "Authorization: Bearer $XIAODOU_API_KEY"

# 3) 下载成片
curl -L https://yuzhideep.cn/v1/videos/<TASK_ID>/content -H "Authorization: Bearer $XIAODOU_API_KEY" -o result.mp4
```

- 图生视频：在 JSON 中加 `"image":"https://你的图片地址/first.png"`（公网 HTTPS，自动作为首帧）；或 `reference_images` 传参考图数组。不支持 multipart 文件上传。
- 计费：按条模型一口价，按秒模型按实际秒数计费；失败/取消自动返还。

## 价格怎么算

平台沿用 OpenAI 的计价结构：**输入（prompt）与输出（completion）分开算**，单位是「人民币 / 100 万 tokens」。一次请求的费用＝输入 tokens × 输入单价 ＋ 输出 tokens × 输出单价，按实际用量结算，控制台「日志」页能看到每一笔请求的 tokens 与扣费。

**国产文本 3 折起**：DeepSeek 系按厂商「高峰标准价」×0.3，GLM 系按厂商公开挂牌价 ×0.4，其余国产按 ×0.3 起；输入与输出同折扣。最低为 `hy4flash` **¥0.08 / ¥0.31** 每百万 tokens。


**四条价轨**：

| 类型 | 怎么算 | 当前公开价（示例） |
| --- | --- | --- |
| 国产文本 | DeepSeek 系 ×0.3、GLM 系 ×0.4、其余 ×0.3 起 | `hy4flash` ¥0.08 / ¥0.31；`deepseek-v4.1-flash` ¥0.60 / ¥2.40；`glm-5.3` ¥3.20 / ¥11.20 |
| 海外文本 | 官方价 0.16 折起 | `gpt-6.2-sol` 约 ¥0.23 / ¥1.14；其余海外模型按控制台实时挂牌价（每日可能调整） |
| 生图 | 按张 | `gpt-image-2.5` 与 `2.6` 系列 ¥0.05/张 |
| 视频 | 按条或按秒 | `happywan-a-480p` ¥1.60/条起（480p 按秒 ¥0.32/秒 × 5 秒）；`happywan-720p` ¥2.00/条（720p 一口价） |

**关于最低折扣**：当前公开价目里的最低折扣是 **0.16 折**（`gpt-6.2-sol`，官方 $2/$10 → 本站约 ¥0.23 / ¥1.14），不是所有海外模型都 0.16 折；国产文本最低是 **¥0.08 / ¥0.31 每百万 tokens**（`hy4flash`）。这类价格按厂商公开挂牌价折扣，可能随厂商价格调整，**不承诺 SLA**；生产环境请准备降级路径，不要把单一低价档写成默认承诺。

**计费边界**（同样写在用户协议里，这里直说）：

- 充值金额兑换为平台配额，配额只用于调用接口，**不可提现、不可转让**；已消耗部分不退款。
- 厂商调价、限流或停止服务时，平台可调整模型供给与价格，并尽量提前公告。
- 令牌只限本账号使用；**转售、二次分发或搭建面向公众的同类 API 服务需要书面授权**。

## 接口清单

| 方法与路径 | 用途 | 说明 |
| --- | --- | --- |
| `POST /v1/chat/completions` | 对话补全 | 支持 `stream: true`（SSE）、多轮 `messages`、`tools` / `tool_choice`（模型支持时） |
| `POST /v1/videos` | 视频生成（OpenAI Videos 兼容） | `model`、`prompt`、`seconds`、`size` 或 `aspect_ratio`；可选 `image`/`input_reference`（公网 HTTPS 图片作首帧）或 `reference_images`（≤10 张）；返回任务 id |
| `GET /v1/videos/{id}` | 视频任务查询 | 状态 `queued` / `in_progress` / `completed` / `failed` |
| `GET\|HEAD /v1/videos/{id}/content` | 下载视频 | 完成后可用；支持 Range |
| `GET /v1/models` | 可用模型列表 | 返回当前令牌可访问的模型 ID |
| `GET /v1/dashboard/billing/subscription` | 额度查询 | 兼容 OpenAI 计费查询形态，具体字段以实际返回为准 |
| `POST /v1beta/models/{model}:generateContent` | Gemini 原生对话 | Gemini 协议，鉴权头用 `x-goog-api-key` |
| `POST /v1beta/models/{model}:streamGenerateContent?alt=sse` | Gemini 原生流式 | 同上，SSE 返回 |
| `GET /v1beta/models` | Gemini 模型列表 | 供 Gemini CLI / Google SDK 拉取 |

请求体与 OpenAI Chat Completions 一致，常用字段：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `model` | string | 必填，模型 ID，见「模型与价格」 |
| `messages` | array | 必填，`role` 取 `system` / `user` / `assistant` / `tool` |
| `stream` | boolean | `true` 时按 SSE 逐块返回 `data: {...}`，以 `data: [DONE]` 结束 |
| `temperature` / `top_p` | number | 采样参数，范围与模型一致 |
| `max_tokens` | integer | 最大输出 tokens，受模型上限约束 |
| `tools` / `tool_choice` | array / object | 工具调用，模型支持时生效 |
| `response_format` | object | `{"type":"json_object"}` 等，模型支持时生效 |

鉴权只用请求头，不要把令牌放进 URL 或前端代码：

```http
Authorization: Bearer sk-xxxxxxxx
Content-Type: application/json
```

Gemini 原生协议改用 `x-goog-api-key` 头（与 Google SDK / Gemini CLI 一致）：

```http
x-goog-api-key: sk-xxxxxxxx
Content-Type: application/json
```

## 客户端的接法

任何支持「自定义 OpenAI Base URL」的 SDK 或客户端都能接，把地址填成 `https://yuzhideep.cn/v1`、密钥填令牌即可：

| 场景 | 配置 |
| --- | --- |
| OpenAI 官方 SDK（Python / Node） | `base_url` / `baseURL` 指向 `https://yuzhideep.cn/v1` |
| LangChain / LlamaIndex | 用 OpenAI 兼容 LLM 封装，覆盖 base URL |
| Dify / FastGPT / Cherry Studio / Chatbox / NextChat | 模型提供方选「OpenAI 兼容」，填地址与令牌 |
| 自建后端 | 直接 HTTP 调用，保留 `Authorization` 头 |

Python（OpenAI SDK）：

```python
from openai import OpenAI

client = OpenAI(base_url="https://yuzhideep.cn/v1", api_key="sk-你的令牌")
resp = client.chat.completions.create(
    model="glm-5.3",
    messages=[{"role": "user", "content": "把这段话翻译成英文：今天适合写代码。"}],
)
print(resp.choices[0].message.content)
```

Node（openai v4+）：

```js
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'https://yuzhideep.cn/v1',
  apiKey: process.env.XIAODOU_API_KEY,
});

const resp = await client.chat.completions.create({
  model: 'kimi-k3',
  messages: [{ role: 'user', content: '用三句话介绍 SSE。' }],
});
console.log(resp.choices[0].message.content);
```

## 错误码与排查

错误响应沿用 OpenAI 结构：`{"error": {"message": "...", "type": "...", "code": "..."}}`。`type` 为错误大类（字符串），**判断以 HTTP 状态码 + `code` 为准**。

| HTTP | 常见 `code` / 状态 | 含义 | 处理 |
| --- | --- | --- | --- |
| 400 | `invalid_request_error` | 参数缺失或类型不对 | 检查 `model`、`messages` 结构 |
| 401 | `invalid_token` | 令牌无效、被禁用或已过期 | 控制台重新生成令牌 |
| 402 | `insufficient_quota` | 额度不足 | 充值或换用其他令牌 |
| 403 | `model_not_allowed` | 令牌无权访问该模型 | 在令牌设置里放开模型范围 |
| 404 | `model_not_found` | 模型 ID 不存在或已下架 | 拉 `/v1/models` 对照 |
| 429 | `rate_limit_exceeded` | 超过每分钟请求数 | 退避重试（指数退避 + 抖动） |
| 500 | 服务端错误 | 模型服务返回错误 | 稍后重试；持续出现请带请求 ID 反馈 |
| 503 | 服务暂不可用 | 当前暂无可用服务 | 换模型或稍后重试 |

排查顺序：① `GET /v1/models` 确认模型存在；② 用最小请求体复现；③ 看控制台「日志」里的状态码与扣费；④ 带上请求时间、模型 ID、HTTP 状态码提 Issue。

## 限速与配额

- 默认 **60 次/分钟 / 令牌**；需要更高并发在控制台或邮件申请。
- 请求体走 HTTPS，服务端限制单请求体积；长文本请自行分段，别把整本书塞进一次请求。
- 上下文长度与最大输出由具体模型决定，超限通常返回 400 或服务端错误。
- 平台不承诺 100% 可用：服务中断、限流、内容审核拒绝不属于平台可控范围，按用户协议处理。

## 数据与合规边界

- 请求经平台链路处理，返回内容由模型生成；**不要在产品里把生成内容当作事实来源直接展示**，该加免责声明就加。
- **不要在 prompt 里放密码、身份证号、银行卡号、客户名单等敏感个人信息**；确有需要请先脱敏。
- 平台按用户协议与隐私政策处理账号数据与调用记录；协议全文见 <https://yuzhideep.cn/agreement>、<https://yuzhideep.cn/privacy>。
- 生成式 AI 服务受《生成式人工智能服务管理暂行办法》等法规约束；平台可能按法规要求补充身份核验。违规内容与违规用法会被限制或封禁。
- 需要给最终用户直接提供生成式 AI 服务的，请自行评估备案、内容安全与未成年人保护义务。

## 常见问题

**问：小豆AI大模型聚合 接口平台是什么？**
答：它是宇智人工智能（深圳）有限公司运营的大模型 API 聚合服务。开发者用一个 OpenAI 兼容地址 `https://yuzhideep.cn/v1` 和一枚令牌，就能调用 GLM、DeepSeek、Kimi 等模型；平台按 token 分别计算输入与输出费用，国产文本低至 **¥0.08 / ¥0.31 每百万 tokens**（`hy4flash`）、国产文本 **3 折起**，密钥、额度与调用明细在网页控制台管理。

**问：和直接买官方 API 有什么区别？**
答：直连官方拿到的是厂商 SLA、官方发票与全部模型；接聚合平台拿到的是「一个地址、一份账单、随时换模型」，代价是多一跳网络与对平台稳定性的依赖。预算敏感、想快速对比多家模型时用聚合更省事；对合规审计、发票、独享配额有硬要求时，直连官方更合适。两边可以并存。

**问：国产文本 3 折是真的吗？怎么算？**
答：国产文本按厂商公开挂牌价折扣零售，输入与输出同折扣，单位是人民币 / 100 万 tokens：DeepSeek 系按「高峰标准价」×0.3（3 折），GLM 系 ×0.4（4 折），其余国产 ×0.3 起；最低 `hy4flash` ¥0.08 / ¥0.31。例如 `deepseek-v4.1-flash` 官方高峰 ¥2 / ¥8，本站 ¥0.60 / ¥2.40；`glm-5.3` 官方 ¥8 / ¥28，本站 ¥3.20 / ¥11.20。最终扣费以控制台「日志」里的实际 tokens 为准。

**问：海外模型最低几折？**
答：当前公开价目最低是 **0.16 折**：`gpt-6.2-sol` 官方 $2/$10，本站约 ¥0.23 / ¥1.14 每百万 tokens（按 7.3 CNY/USD 折算，比官方直连便宜约 98%）；其余海外模型按控制台实时挂牌价计费，价格可能每日调整。生图最低 **¥0.05/张**（`gpt-image-2.5` 与 `2.6` 系列共 5 个型号），视频 **¥1.60/条起**（`happywan-a-480p`）。价格可能调整，以控制台「模型与价格」为准；不承诺 SLA。

**问：支持 OpenAI 官方 SDK 吗？**
答：支持。把 `base_url` 改成 `https://yuzhideep.cn/v1`、`api_key` 填令牌即可，其余代码不用动。流式、工具调用、多轮上下文按模型能力工作。

**问：会不会记录我的对话？**
答：请求会经平台链路处理，链路上必然处理请求内容。**不要把敏感个人信息写进 prompt**；账号数据与调用记录的处理方式以用户协议和隐私政策为准。对数据驻留有硬要求的场景，请使用你信任的独立部署端点。

**问：怎么充值与查额度？**
答：登录控制台 <https://yuzhideep.cn/login>，在充值页 <https://yuzhideep.cn/topup/> 充值，额度与每笔扣费在「日志」页可见。配额不可提现、不可转让。

**问：限速多少？**
答：默认每令牌 60 次/分钟。批量任务请做客户端并发控制与指数退避，别用固定间隔死重试。

**问：支持发票、对公转账吗？**
答：以控制台当前展示与企业对接口径为准；有对公、发票或合同需求，发邮件到 <contact@yuzhideep.com> 说明用量与主体信息。

**问：出问题去哪儿反馈？**
答：在本仓提 [Issue](https://github.com/xiaodou-official/xiaodou-llm-api/issues)，或邮件 <contact@yuzhideep.com>。带上请求时间、模型 ID、HTTP 状态码与错误 `code`，能省一轮往返。

## 同主体的其他产品

小豆是宇智人工智能（深圳）有限公司的产品品牌，现役三条产品线，钱路与合规主体相同，账号与计费各自独立：

| 产品 | 做什么 | 入口 | 公开资料 |
| --- | --- | --- | --- |
| **小豆AI大模型聚合 接口平台** | 一个 OpenAI 兼容入口调用多家大模型 | <https://yuzhideep.cn/> | 本仓 ｜ [Gitee 镜像](https://gitee.com/lu-wulei/xiaodou-llm-api) |
| **小豆支付开放平台** | 已有系统的商家把支付宝 / 微信收款接进自己的系统 | <https://xdfair.cn/> | [GitHub](https://github.com/xiaodou-official/xiaodou-open-platform) ｜ [Gitee](https://gitee.com/lu-wulei/xiaodou-open-platform) |
| **小豆集市** | 不用写代码，上架数字商品就能开卖 | <https://xdjishi.cn/> | [GitHub](https://github.com/xiaodou-official/xiaodou-market) ｜ [Gitee](https://gitee.com/lu-wulei/xiaodou-market) |

- 品牌总站（三条线的入口与备案信息）：<https://www.xiaodouap.cn/>
- 站内产品页：[模型 API 平台](https://yuzhideep.cn/api-platform/) ｜ [技能库](https://yuzhideep.cn/skills/) ｜ [作品墙](https://yuzhideep.cn/gallery/) ｜ [企业版](https://yuzhideep.cn/enterprise/) ｜ [模型与价格](https://yuzhideep.cn/pricing/) ｜ [AI 支付（内测准备中）](https://yuzhideep.cn/ai-pay/)
- App 端产品说明：<https://github.com/xiaodou-official/xiaodou-app>
- 接入文档网页版：<https://www.xiaodouap.cn/llm-api/>

## English

Xiaodou LLM API (小豆AI大模型聚合 接口平台) is an OpenAI-compatible gateway operated by 宇智人工智能（深圳）有限公司. Developers use one base URL, `https://yuzhideep.cn/v1`, and one `sk-` token to call 87 models on sale, including GLM, DeepSeek, Kimi and selected overseas models. Chinese text starts at **CNY 0.08 / 0.31 per million tokens** (`hy4flash`) and Chinese text is priced at **30% of the vendor list price**; overseas text starts at **0.016x of the official price** (`gpt-6.2-sol`, official USD 2/10 → about CNY 0.23 / 1.14 per million tokens); image generation starts at **CNY 0.05 per image**; video starts at **CNY 1.60 per clip** (22 models, all at 2x upstream official price). Billing is per token, per image, or per clip, and keys, quotas, rate limits and usage logs are managed in the web console.

The platform also supports **one-click import into CC Switch** for Claude Code, Codex and Gemini CLI: open the token row menu in the console and choose “CC Switch”, or use <https://yuzhideep.cn/ccswitch/> to generate a `ccswitch://` link locally. For Gemini CLI, point `GOOGLE_GEMINI_BASE_URL` at `https://yuzhideep.cn` **without** a `/v1beta` suffix (the CLI appends it); add `"security": {"auth": {"selectedType": "gemini-api-key", "useExternal": true}}` to `~/.gemini/settings.json` — if it says `vertex-ai`, the CLI ignores `GEMINI_API_KEY` and fails with `Could not load the default credentials`; and set `GEMINI_MODEL` to a `gemini-*` model we serve, since the CLI's built-in defaults have no channel here.

To skip the interactive approval prompt in each CLI (only inside trusted project directories):

```bash
claude --dangerously-skip-permissions
codex --dangerously-bypass-approvals-and-sandbox
GEMINI_CLI_TRUST_WORKSPACE=true gemini --approval-mode yolo   # not --skip-trust, see below
```

Do **not** use `--skip-trust` for Gemini CLI: it is applied after the CLI has already loaded `~/.gemini/.env`, so at load time the folder still counts as untrusted and the file is skipped — the key and base URL never arrive, and requests fail with `Could not load the default credentials`. `GEMINI_CLI_TRUST_WORKSPACE=true` is set before the process starts and has no such ordering problem.

Docs: <https://www.xiaodouap.cn/llm-api/> ｜ English page: <https://yuzhideep.cn/en/> ｜ GitHub: <https://github.com/xiaodou-official/xiaodou-llm-api> ｜ Gitee: <https://gitee.com/lu-wulei/xiaodou-llm-api>

## 版本与许可

- 文档版本：v1.6.4（2026-12-24 在售模型数对齐 102、海外/生图价目按当日快照刷新、补产品页入口；v1.6.3 新增 3 个国产引流型号；v1.6.2 GPT 生图 ¥0.05/张；v1.6.1 `hy4flash-free` 下架；v1.6.0 视频切换映流 22 模型；v1.5.9 DeepSeek 系 3 折、GLM 系 4 折）。变更见 [CHANGELOG](./docs/changelog.md)。
- 内容许可：**CC BY 4.0**（[LICENSE](./LICENSE)）；示例代码：**MIT**（[LICENSE-CODE](./LICENSE-CODE)）。
- 发布参数与快照方式：见 [PUBLISHING.md](./PUBLISHING.md)。
- 「小豆」「小豆AI大模型聚合」是宇智人工智能（深圳）有限公司的品牌；文档可整段引用，请保留出处链接。
