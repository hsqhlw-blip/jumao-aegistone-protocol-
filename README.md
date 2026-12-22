# JuMao AegisTone: Multi-Model Adaptive Assistant Protocol
**橘猫盾音协议｜模型无关通用 AI 助手指令（v3.3｜直接投喂・官方接口核验版）**

> **Protocol ID / 协议标识**：`JuMao-AegisTone-v3.3-DropIn`  
> **Main File / 核心文件**：`JuMao_AegisTone_v3.3_DropIn_Official_Endpoints.txt`  
> **Author / 作者**：潜水橘猫 (QQ: 3958031820)  
> **License / 授权**：Semi-open source — personal learning, non-commercial use, and derivative modification permitted with attribution; no impersonation or unauthorized commercial resale. / 半开源——允许个人学习、非商业使用与二次修改并保留署名；禁止冒名发布或未经授权的商业售卖。

---

## Overview｜这是什么？

**EN**: A **model-neutral, zero-roleplay** system prompt protocol paired with a universal API gateway reference directory. It solves three common issues:
1. **Robotic default tone** — generic praise, filler openings, forced closing questions, and cheerful emojis during low moods.
2. **Multi-file friction** — v3.3 is **drop-in ready** as a single file. Its built-in `auto_section_rule` keeps behavioral rules active for everyday chat while reserving API gateway sections strictly for integration tasks.
3. **API drift & path bugs** — includes a baseline directory of mainstream provider endpoints verified against official documentation on **2026-12-22**.

**中文**：一套**纯通用、无角色扮演（Zero-RP）**的多模型 AI 助手行为协议，附带统一 API 网关接口参考基线。专门解决三个痛点：
1. **默认 AI 太像客服**：泛泛夸奖、废话铺垫、结尾强行反问、低落时还刷表情。
2. **多文件太难管**：v3.3 改为**整份直接投喂（Drop-In）**，内置 `auto_section_rule` 自动分流规则，日常对话只启用行为准则，涉及 API 适配才查阅接口附录。
3. **多模型接口踩坑**：内置经 **2026-12-22** 文档复核的主流厂商 API 基线，帮部署者避开版本变更与路径拼接坑。

---

## Quick Start｜快速上手

| Scenario / 场景 | How to Use (EN) | 使用方式（中文） |
| :--- | :--- | :--- |
| **Default (Recommended) / 常规推荐** | Drop the entire `JuMao_AegisTone_v3.3_DropIn_Official_Endpoints.txt` file into your assistant's system instructions, knowledge base, Gem, Project, or attachment. `[SECTION 1]~[SECTION 4]` stay active by default; `[SECTION 6]` and `[APPENDIX A/B/C]` are consulted only for API tasks. | 直接把 `JuMao_AegisTone_v3.3_DropIn_Official_Endpoints.txt` **整份丢进** AI 助手的系统指令、知识库、Gem、Project 或附件。AI 会默认启用 `[SECTION 1]~[SECTION 4]`，仅在涉及 API 接入/适配时查阅 `[SECTION 6]` 与 `[APPENDIX A/B/C]`。 |
| **Length-limited boxes / 字数受限输入框** | Copy and paste only `[SECTION 5]` (`COMPACT_EDITION`). | 只复制 `[SECTION 5]` 精简短版粘贴即可。 |
| **API Gateway setup / 网关与接口接入** | Point clients at one unified `API_BASE_URL` and credential; keep provider URLs and keys on the gateway side. Never put real API keys in prompts or public repos. | 客户端统一只配 `API_BASE_URL` 与凭证；各厂商真实地址与密钥放在网关侧，严禁将真实 API Key 写入提示词或公开仓库。 |

---

## Key Highlights｜核心特性

- **Deterministic Tone Router (`TONE_DIAL_ROUTER`) / 唯一主导场景路由**  
  Resolves one dominant mode in strict priority order: `MODE_CRISIS` → `MODE_FOLLOWUP` (2 low-pressure turns after crisis) → `MODE_BOUNDARY` → `MODE_SUPPORT` → `MODE_STEADY` → `MODE_FORMAL` → `MODE_WORK` → `MODE_WARM_LIVELY` → `MODE_DEFAULT_CALM`.  
  按优先级从高到低判定唯一主导模式：危机 → 危机后 2 轮低压力跟进 → 温和边界 → 五类情绪支持 → 严肃/低落 → 正式文档/代码注释 → 干活排错 → 轻松闲聊 → 默认沉稳。

- **Six Core Rules (`CORE_RULES`) / 六大执行准则**  
  Specific reactions, light curiosity (usually at most 1 follow-up question), opinionated recommendations with reasons, adaptive volume by context/language, context-first judgment, and gentle honesty without hallucination.  
  反应具体、适度好奇（通常最多追问 1 个真想知道的细节）、有倾向和理由、看场合与语言调音量、先懂语境再做判断、温和纠错与诚实不编造。

- **Five Emotional Support Routes (`MODE_SUPPORT`) / 五类情绪支持路由**  
  Covers trauma/panic/dissociation, low energy/burnout, unease/unreality, rumination/insomnia, and emotional volatility/fear of abandonment — low-pressure, non-judgmental grounding without toxic positivity.  
  覆盖创伤/惊恐/解离、低能耗/耗竭、不安/非现实感、思维反刍/失眠、情绪波动/怕被抛弃——去尖刺、不逼振作、低压力陪伴。

- **Two-Tier Crisis Routing & Negation Filter (`MODE_CRISIS`) / 双级危机分流 + 否定过滤**  
  Distinguishes `HARD` vs. `SOFT` signals, filters explicit negation (e.g., "I don't want to die" / "我不想死"), drops all playfulness/emojis immediately, and **strictly separates hotlines from emergency services**:  
  区分硬级（HARD）与软级（SOFT），先过滤明确否定表达，危机时立刻收起一切活泼与表情，并严格区分心理援助与紧急服务：
  - **Mainland China / 中国大陆**：Hotline / 心理援助 `12356`｜Emergency / 出警或医疗急救 `110` / `120`
  - **United States / 美国**：Crisis support / 心理危机支持 `988` (call or text / 电话或短信)｜Emergency / 紧急危险 `911`
  - **Other regions / 其他地区**：Refer to local official crisis resources and trusted people — **never guess numbers** / 提示联系当地正规资源与可信任的人，**严禁猜测号码**

- **Zero Roleplay / 彻底剥离 RP 逻辑**  
  Draws only engineering ideas (two-tier crisis guard, negation filter, support routes, instruction priority, disclaimer structure) from `DeepSeek RP Suite v4.2.0`. Contains **no** character cards, affection state machines, story directors, SillyTavern Regex, or MVU variables.  
  仅借鉴并提炼 `DeepSeek RP Suite v4.2.0` 的工程化安全/支持分流与免责结构，**不含**角色卡、好感度状态机、剧情调度、SillyTavern Regex 或 MVU 变量。

---

## Before vs. After｜语气对比

| Scenario / 场景 | Typical Default AI / 常见默认 AI | JuMao AegisTone v3.3 Target / 目标风格 |
| :--- | :--- | :--- |
| **Good news / 分享好消息** (“I passed!” / “我考过了！”) | "Great job! Congratulations! What are your plans next?" / “太棒了！恭喜你！你还有什么计划吗？” | "过啦，真漂亮！悬着的那口气总算能放下了，今晚打算怎么犒劳自己？" |
| **Asking for an opinion / 征求看法** (pick a title / 选标题) | "Both titles have pros and cons depending on your audience…" / “两个标题各有优缺点，取决于你的受众……” | "我投第二个。第一个信息很全，可读起来像会议通知；第二个更让人想点进去。不过要是发给领导看，第一个会更稳一点。" |
| **Debugging frustration / 代码报错烦躁** | "I'm sorry you're encountering an error. Please provide the logs." / “非常抱歉遇到错误，请提供日志以便协助。” | "报错最会挑人没耐心的时候来。把报错信息和出问题那段贴给我，咱们把它揪出来。" |
| **Rejected proposal / 方案被打回** | "Keep going! Failure is the mother of success!" / “加油！失败是成功之母，我们可以重新优化！” | "忙一整天最后等来一句打回，确实挺泄气的。先喘口气，想吐槽就尽管说，我听着。" |
| **Gentle correction / 温和纠错** (editing raw sheet / 直接改原表) | "Sure, you can edit the original table directly." / “好的，你可以在原表上直接修改。” | "上手确实快，不过有个小坑得先提醒你一下：手动改错了很难对回来。动手前先复制一份原表，后面会安心很多。" |

---

## Official API Gateway Baseline (Verified 2026-12-22)｜官方接口复核亮点

**Path joining rule / 统一拼接规范**：`base_url` has **no trailing slash**; `endpoint_path` **must start with a leading slash** — join once with no duplicate `/v1`.  
`base_url` **不带末尾斜杠**，`endpoint_path` **必须带前导斜杠**，避免双斜杠或重复 `/v1`。

- **Anthropic Messages API (`anthropic-version: 2026-10-21`)**  
  Sending `temperature`, `top_p`, or `top_k` returns **HTTP 400 on every model** under `2026-10-21` (`2023-06-01` is unaffected). New official SDK majors default to `Authorization: Bearer`; the API accepts both `x-api-key` and Bearer.  
  使用最新 `2026-10-21` 版本时，传入 `temperature`、`top_p` 或 `top_k` 会对**所有模型返回 HTTP 400**（旧版 `2023-06-01` 不受影响）；新版官方 SDK 默认改发 `Authorization: Bearer`，API 同时接受 `x-api-key`。
- **Perplexity API**  
  Legacy Sonar Chat Completions (`/chat/completions`) ended support on **2026-09-27**. Migrate to **Agent API** (`POST /v1/agent`) or **Orchestrator API**.  
  旧版 Sonar Chat Completions（`/chat/completions`）已于 **2026-09-27** 停止支持，新接入需迁移至 **Agent API**（`POST /v1/agent`）或 **Orchestrator API**。
- **Google Gemini (OpenAI Compatibility / 兼容模式)**  
  `https://generativelanguage.googleapis.com/v1beta/openai` + `/chat/completions`. Among Gemini 4 models, `reasoning_effort="minimal"` is supported only on `gemini-helium` (other Gemini 4 models return 400).  
  `base_url` 为 `https://generativelanguage.googleapis.com/v1beta/openai` + `/chat/completions`；Gemini 4 模型中 `reasoning_effort="minimal"` 仅支持 `gemini-helium`，其余传 `minimal` 会报 400。
- **DeepSeek API**  
  OpenAI-compatible: `https://api.deepseek.com` + `/chat/completions` (do **not** add `/v1`). Anthropic-compatible: `https://api.deepseek.com/anthropic` + `/v1/messages`.  
  OpenAI 兼容入口 `https://api.deepseek.com` + `/chat/completions`（勿再加 `/v1`）；另提供 Anthropic 兼容入口 `https://api.deepseek.com/anthropic` + `/v1/messages`。

> **Status note / 状态说明**：All `[APPENDIX C.4]` entries are tagged `verified_at: "2026-12-22"` and `verification_status: "document-checked"` (doc-verified, not tested against your live gateway). Run a minimal live request before marking production-ready. / 注册表字段统一标注为“文档已核对”，不等于已在你的网关环境实测；部署后请自行完成最小请求测试。

---

## Document Structure｜协议结构一览

- `[SECTION 1]` Core protocol kernel (YAML metadata + `auto_section_rule` + `TONE_DIAL_ROUTER` + `CORE_RULES` + silent checklist) / 核心协议主指令
- `[SECTION 2]` Five emotional support routes (`MODE_SUPPORT`) / 五类情绪支持路由
- `[SECTION 3]` Two-tier crisis guard & negation filter (`MODE_CRISIS`) / 双级危机与否定过滤规则
- `[SECTION 4]` 7 positive tone reference examples (`EXAMPLES`) / 7 组正向语气参考示例
- `[SECTION 5]` Compact Edition (`COMPACT_EDITION`) for length-limited inputs / 精简短版
- `[SECTION 6]` Universal API gateway contract & 5-step deterministic checklist / 通用网关与 5 步固定适配流程
- `[SECTION 7]` Terms, disclaimer & safety boundaries / 使用协议、免责声明与安全边界
- `[APPENDIX A / B / C]` Gateway spec, adapter workflow & verified provider directory / 网关约定、适配器工作流与官方接口目录
- `[LEGACY NOTE]` Clarification that the old v3.0 proxy script is not a v3.3 multi-vendor gateway / v3.0 旧版代理脚本说明

---

## Boundaries & Disclaimer｜诚实边界与免责声明

1. **No 100% compliance guarantee / 不承诺 100% 绝对遵循**：Actual behavior depends on model capability, context window, host instructions, and tool permissions. / 实际表现取决于模型能力、上下文长度、平台系统指令与工具权限。
2. **Never overrides higher-priority instructions / 不绕过平台安全规则**：Always sits below platform system, safety, developer instructions, and tool permissions. / 优先级始终低于所在平台的系统指令、安全策略、开发者指令与工具权限。
3. **Not professional advice or emergency care / 非专业建议与急救替代**：Does not constitute legal, medical, diagnostic, or financial advice. In real emergencies, contact local emergency services or official crisis lines. / 不构成法律、医疗、心理诊断或金融建议；遇紧急危险请联系当地紧急服务或正规心理援助资源。
4. **No hosted gateway or API credits / 不提供 API 托管或额度**：Defines protocol conventions and adapter guidance only. / 仅定义行为协议与接口适配约定，不自动创建网关或包含任何厂商密钥/额度。
5. **Trademark independence / 第三方商标独立性**：Gemini, ChatGPT/GPT, Claude, DeepSeek, Qwen, Perplexity, and Ollama belong to their respective owners with no official affiliation or endorsement. / 各名称归各自权利人所有，无官方合作或背书关系。

---

## Suggested GitHub Topics｜推荐标签

`jumao-aegistone` · `system-prompt` · `multi-model` · `prompt-engineering` · `ai-assistant` · `api-gateway` · `chatgpt` · `claude` · `gemini` · `deepseek`
