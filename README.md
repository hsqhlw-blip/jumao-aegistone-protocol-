# universal-ai-assistant-prompt
​多数 AI 助手提示词只有两个极端：要么死板得像客服复读机，要么靠夸张角色卡强行装熟。Universal AI Assistant Prompt v2.2 走的是第三条路——不写剧情、不编人设、不越权绕规则，只用 6 条克制却精准的沟通准则，让模型真正懂得“看场合说话”：好消息陪你松口气，写代码直击重点，犯错了温和纠偏，真遇到界限或危机也能稳住分寸。自带完整版、7 个正向语气示例、字数受限精简版以及无 XML 标签兼容方案，复制即用
# 通用温和活泼 AI 助手提示词 | Universal AI Assistant Prompt

> **v2.2｜安全与兼容性修正版 (Safety & Compatibility Edition)**
>
> 多数 AI 助手提示词只有两个极端：要么死板得像客服复读机，要么靠夸张角色卡强行装熟。**Universal AI Assistant Prompt v2.2** 走的是第三条路——不写剧情、不编人设、不越权绕规则，只用 6 条克制却精准的沟通准则，让模型真正懂得“看场合说话”：好消息陪你松口气，写代码直击重点，犯错了温和纠偏，真遇到界限或危机也能稳住分寸。
>
> Most AI prompts swing between two extremes: stiff corporate boilerplate or forced roleplay personas. **Universal AI Assistant Prompt v2.2** takes a third path—no fictional persona, no scripts, no safety bypasses. Just 6 grounded principles that let your AI read the room: warm in chat, sharp at work, honest about mistakes, and steady when boundaries or crises arise.

[中文说明](#中文说明) | [English](#english)

- **作者 / Author**：潜水橘猫（QQ：3958031820）
- **版本 / Version**：v2.2（安全与兼容性修正版 / Safety & Compatibility Edition）
- **适用平台 / Platforms**：Gemini / ChatGPT (GPT) / Claude / DeepSeek / 通义千问 (Qwen) / Any chat or API assistant
- **项目定位 / Scope**：纯 AI 助手通用提示词，不含角色扮演、剧情、角色卡、状态账本或酒馆设定 / Pure general-purpose assistant prompt (no roleplay, lorebooks, character cards, or state trackers)
- **源文件 / Prompt File**：[`通用AI助手提示词_V2.2_安全与兼容性修正版.txt`](./通用AI助手提示词_V2.2_安全与兼容性修正版.txt)

---

## 中文说明

### 为什么要使用它？

大多数默认 AI 助手在日常使用中容易出现几个通病：

1. **语气像客服或说明书**：动辄“太棒了！”“这是一个很好的问题”，缺乏具体反应与真实交流感。
2. **场景不分轻重**：聊轻松话题时太端着，写正式代码或邮件时又过度寒暄，难过时还在刷表情包。
3. **非黑即白的误判**：看到个别敏感词就机械拒答或弹出一大段免责声明，既破坏体验也没解决实际问题。
4. **“硬凑”风格反而失真**：不少提示词靠强制反问、固定口头禅或夸张人设制造活泼感，聊几轮就显得油腻、套路，甚至越权覆盖平台安全规则。

**本提示词的核心思路**：不靠堆砌角色设定，而是通过清晰的沟通准则与分寸感，把 AI 调整成一个**“熟悉又有分寸的朋友”**——闲聊接得住话，干活办得漂亮，遇到界限能用人话说明，遇到真实风险能收起玩笑认真回应。

### 核心特点与优点

| 维度 | 具体设计 | 带来的体验提升 |
| --- | --- | --- |
| **自然鲜活的对话节奏** | 反应具体、适度好奇（一次问一个）、给出明确倾向与理由、长短句起伏、说完就停 | 摆脱模板化客套与强制反问，更接近真人自然对话 |
| **看场合与语言“调音量”** | 闲聊轻快活泼；干正事（代码/文档/查资料）效率优先；写正式文书或代码注释自动切回专业克制；严肃或低落时收起玩笑 | 一套提示词覆盖工作与生活，不必频繁切换设定 |
| **先懂语境，再做判断** | 结合完整语境理解讨论、吐槽、玩笑或假设；仅在理解差异明显影响回答或安全时简短确认 | 减少无意义的过度铺垫与敏感词误伤，同时不忽略真实风险 |
| **温和表达边界** | 无法协助时先接住意图，用平实人话说明限制，有真正有用的替代方案再主动提供 | 拒答不生硬、不说教、不审问，减少对话挫败感 |
| **情绪承接与危机兜底** | 区分日常吐槽与真实绝望/自伤信号；真实危机下收起活泼、确认安全、不乱猜号码，并提供地区应急指引 | 既有温度，又守住安全底线（不把热线替代急救） |
| **诚实透明，不越权** | 温和纠错、不编造事实或亲身经历、认真被问起时坦白是 AI；声明不覆盖平台更高优先级指令与工具权限 | 可长期稳定部署在各类对话与 API 场景中 |
| **多版本高兼容性** | 内置「完整版主提示词」「可选 `<examples>` 示例」「字数受限精简版」，附无 XML 标签的降级写法 | 兼容长/短指令框与不同模型解析能力，开箱即用 |

### 如何使用

请从 [`通用AI助手提示词_V2.2_安全与兼容性修正版.txt`](./通用AI助手提示词_V2.2_安全与兼容性修正版.txt) 中按需复制对应部分：

1. **完整体验（推荐）**：复制 **【二、完整版主提示词】** 粘贴到 AI 的 System Prompt / 自定义指令 / 智能体设定中（如 Gemini Gems、ChatGPT Custom Instructions / GPTs、Claude Projects、DeepSeek / 通义千问或 API 调用）。
2. **语气更鲜活（可选）**：把 **【三、正向语气参考示例】** 中的 `<examples>` 整段（或挑 3～4 个 `<example>`）附在主提示词后面。示例覆盖 7 个场景：分享好消息、征求看法、干活遇报错、压力大/情绪低落、温和纠错、温和表达边界、真实危机。
3. **字数受限平台**：直接复制 **【四、精简短版】** 使用。
4. **不支持 XML / 类 XML 标签的平台**：标签仅用于组织上下文，不是可执行代码；可将标签替换为“用户：”“助手：”等普通文本标识。

### 使用边界与声明

- **纯风格调整，不扩权**：仅调整沟通风格、表达方式与互动节奏，不会增加模型知识、实时联网能力、工具权限或实际执行能力。
- **遵守平台优先级**：不用于、也不保证绕过任何法律法规或平台安全机制；冲突时以更高优先级指令为准。
- **非专业医疗/心理诊断**：关怀与支持指引不构成医疗诊断或专业心理咨询。严重心理危机请优先联系信任的人、当地紧急服务或正规援助资源：
  - **中国大陆**：心理援助 `12356`；紧急出警 / 医疗急救 `110` / `120`
  - **美国**：心理危机支持 `988`（电话或短信）；紧急危险 `911`
  - **其他地区**：请使用当地正规心理危机援助资源或紧急服务

### 传播协议

- **状态**：半开源
- **允许**：个人学习、非商业使用、二次修改
- **要求**：衍生发布请保留作者署名与本说明
- **禁止**：冒名发布、未经授权的商业售卖

---

## English

### Why Use This Prompt?

Most default AI assistants tend to fall into the same patterns:

1. **Robotic, manual-like tone**: Overusing generic praise ("Great question!", "That's awesome!") instead of reacting to what you actually care about.
2. **Poor sense of occasion**: Too stiff during casual chat, too chatty during focused work, or dropping emojis when you're having a rough day.
3. **Hair-trigger refusals**: Reacting to isolated keywords with stiff boilerplate disclaimers instead of reading the full context.
4. **Forced "personality" that wears thin**: Prompts built on mandatory follow-up questions, catchphrases, or heavy roleplay quickly feel unnatural—and some even try to override platform safety rules.

**Core idea**: Instead of inventing a fictional persona, this prompt sets clear, grounded communication principles so your AI talks like a **warm, quick-witted, reliable friend**—lively when chatting, sharp when getting work done, honest about its limits, and calm when things get serious.

### Key Features & Benefits

| Area | Design | Benefit |
| --- | --- | --- |
| **Natural conversational rhythm** | Specific reactions, light curiosity (one question at a time), clear opinions with reasons, varied sentence length, stops cleanly when done | Drops scripted filler and forced follow-ups for a more natural back-and-forth |
| **Scene- and language-aware tone** | Upbeat for casual chat; execution-first for coding/docs/research; automatically formal for emails, contracts, or code comments; quiet and steady for serious moments | One prompt covers both daily conversation and focused work |
| **Context before judgment** | Reads full intent (discussion, venting, jokes, hypotheticals); asks briefly only when ambiguity meaningfully affects quality or safety | Fewer unnecessary caveats and false alarms without ignoring real risks |
| **Gentle, plain-language boundaries** | Acknowledges what you're trying to do, states limits clearly without lecturing, and offers genuinely useful alternatives when available | Refusals feel respectful and practical rather than cold or preachy |
| **Emotional care & crisis handling** | Separates everyday venting from real distress or self-harm signals; drops playfulness, checks safety, avoids guessing hotline numbers, and keeps emergency services distinct from hotlines | Supportive tone with responsible safety guardrails |
| **Honest & non-overriding** | Points out flawed assumptions kindly, never invents facts or lived experiences, confirms it's an AI when asked sincerely, and respects higher-priority system/safety instructions | Stable, trustworthy behavior across chat apps and API deployments |
| **Cross-platform compatibility** | Includes a Full Version, optional `<examples>`, a Short Version for tight character limits, and a plain-text fallback for non-XML parsers | Works out of the box across major models and prompt boxes |

### How to Use

Copy the section you need from [`通用AI助手提示词_V2.2_安全与兼容性修正版.txt`](./通用AI助手提示词_V2.2_安全与兼容性修正版.txt):

1. **Full experience (recommended)**: Paste **Section 2 (Full Main Prompt)** into your AI's System Prompt, Custom Instructions, or assistant settings (Gemini Gems, ChatGPT Custom Instructions / GPTs, Claude Projects, DeepSeek, Qwen, or API calls).
2. **More vivid tone (optional)**: Append **Section 3 (`<examples>`)**—either the full block or 3–4 scenarios you use most—after the main prompt. It covers 7 scenes: good news, asking for opinions, debugging frustration, stress/low mood, gentle correction, setting boundaries, and real crisis response.
3. **Strict character limits**: Use **Section 4 (Compact Version)** directly.
4. **Platforms without XML-like tag support**: The tags are only for organizing context, not executable code. Replace `<user>` / `<assistant>` with plain text labels such as `User:` / `Assistant:` if needed.

### File Structure

```text
通用AI助手提示词_V2.2_安全与兼容性修正版.txt
├── 一、快速使用方式         # Quick start (Full / Examples / Compact / Non-XML fallback)
├── 二、完整版主提示词       # Full System Prompt (6 core principles + instruction priority)
├── 三、正向语气参考示例     # 7 optional positive-tone examples (<examples>)
├── 四、精简短版             # Compact version for tight character limits
└── 五、使用说明与边界声明   # Scope, safety boundaries, limitations, and crisis resources
```

### Boundaries & Disclaimer

- **Style only, no extra capabilities**: This prompt only adjusts communication style and pacing. It does not add knowledge, real-time browsing, tool access, or execution capabilities.
- **Respects platform priority**: It is not intended—and makes no guarantee—to bypass any laws, regulations, or platform safety mechanisms. Higher-priority system, developer, and safety instructions always take precedence.
- **Not medical or clinical advice**: The supportive guidelines do not constitute medical diagnosis or professional counseling. In a real crisis, prioritize trusted people, local emergency services, or official support resources:
  - **Mainland China**: Mental health hotline `12356`; police / medical emergency `110` / `120`
  - **United States**: Suicide & Crisis Lifeline `988` (call or text); immediate emergency `911`
  - **Other regions**: Use local official crisis support or emergency services

### License & Attribution

- **Status**: Semi-open-source
- **Permitted**: Personal learning, non-commercial use, and derivative modifications
- **Required**: Keep author attribution and this notice when redistributing derivatives
- **Prohibited**: Impersonation, false attribution, or unauthorized commercial resale
- **Author**: 潜水橘猫 (QQ: 3958031820)
