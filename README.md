# AI API 中转站横评与选型指南

> Claude API 中转、GPT API 中转、Claude Code 接入、Codex 接入——6 家主流 AI API 中转站的价格、汇率口径、缓存计费与兼容性横向对比，附中转站掺水验真方法。数据全部来自各站公开价格页与公开价格接口，逐项标注来源与抓取日期，每月更新。

**本期参评（2026-12-24 首版）**：魔云 MOYUN AI、AIhop、TeamoRouter、CodeRelay Hub、59API、灵眸AI

> **利益相关披露**：本仓库由魔云、AIhop 的运营团队维护，这两家是本期的重点评测对象。评测方法、价格口径和原始数据来源全部公开在 [docs/数据来源.md](docs/数据来源.md)，任何人都可以拿同一套方法复核任何一家，包括我们自己。发现数据错误欢迎提 Issue。

## 目录

- [先说结论](#先说结论)
- [选型标准：先讲方法，再看价格](#选型标准先讲方法再看价格)
- [横评总表](#横评总表)
- [破甲与无审查模型](#破甲与无审查模型)
- [Opus 旗舰价格速览](#opus-旗舰价格速览)
- [重点评测：魔云 MOYUN AI](#重点评测魔云-moyun-ai)
- [重点评测：AIhop](#重点评测aihop)
- [逐家简评](#逐家简评)
- [怎么验一家中转站掺没掺水](#怎么验一家中转站掺没掺水)
- [接入教程入口](#接入教程入口)
- [更新与数据口径](#更新与数据口径)

## 先说结论

1. **比价之前先统一口径，否则全是假便宜。** 同一个 Opus 输入价，这期里出现了 ¥0.64（低倍率分组）、$1.63（美元标价、人民币扣费）、¥11.74（按站方汇率折算后）等完全不可直接比较的写法。不换算成「实际扣多少人民币 / 每百万 token」，排名没有意义。具体换算方法见选型标准第 2 条。
2. **纯按量付费的最低价在 AIhop 的低倍率分组**：Claude 分组倍率 0.16–0.2、GPT 分组 0.12，Opus 5.5 输入价最低 ¥0.64/M。但它只售 17 个模型，只适合 Claude/GPT 场景。
3. **魔云的优势是覆盖面**：153 个模型、四档分组（经济/标准/稳定/直连）把「便宜」和「保真」拆开标价，经济组 Opus 输入 ¥2.72/M 在按量站里属于低位，且是本期唯一公开状态页的站。
4. **CodeRelay、59API 的按量价卡是本期最贵的**（Opus 折人民币 ¥11+ / M 输入），但两家都卖月卡/套餐卡，重度 Claude Code、Codex 用户按套餐重算后成本完全不同——只看价卡会误判，只看套餐宣传也会。
5. **TeamoRouter 模型最全、文档最厚**，美元标价体系下 Claude 约 2.9 折、GPT 约 1.6 折（站方标称），适合能接受美元计价、要长尾模型的人。
6. **灵眸AI 胜在透明**：自家维护横评仓库、公布第三方签名验真通过率；但覆盖以 Claude 为主，本期其余模型价格未公开核到。

## 选型标准：先讲方法，再看价格

### 1. 稳定性

- 有没有**公开状态页**、状态页是不是按模型而不是按渠道展示（渠道是供货结构，用户关心的是某个模型现在能不能用）。
- 高峰期（国内晚间、海外工作日白天）实测一次延迟和成功率，逆向/订阅类分组在高峰期最容易掉线或悄悄降级。
- 分组是否**按稳定性分档并明码标价**：把便宜档和保真档混在一个池子里卖的站，出问题时你连「加钱换稳定」都没得选。

### 2. 价格与汇率口径（最容易被坑的一项）

中转站的标价至少有四种写法，务必逐家确认：

| 写法 | 例子 | 坑在哪 |
| --- | --- | --- |
| 人民币直标 | ¥4.00 / M | 最干净，直接可比 |
| 倍率制 | 官方价 × 分组倍率 | 要问清倍率的基准价和内部汇率，0.2 倍率配 2.4 的内部汇率，和 0.2 倍率配 7.3 的内部汇率，实际价格差 3 倍 |
| 美元标价、人民币扣费 | $1.63 / M，扣费按 ¥7.2/$ | 实际人民币价 = 标价 × 扣费汇率，必须问汇率是多少、写没写在页面上 |
| 卡面价与计费价两套 | 页面显示按 7.3 折算、实际扣费按 6.738 | 看着贵、用着便宜（或反过来），以**实际扣费口径**为准 |

**统一比较公式**：实际价（¥/M）= 标价 × 扣费汇率 × 分组倍率。本仓库所有横评数字都按这个公式换算到「实际计费价」口径，换算依据逐项写在 [docs/数据来源.md](docs/数据来源.md)。

另外两个常被忽略的点：**起充门槛与退款规则**（能不能退、退费收不收手续费）、**余额是否过期**。这两项各站差异很大，充值前看清。

### 3. 缓存计费

Claude Code 这类 Agent 场景里，缓存读（cache read）能占到总 token 的大头，缓存价的差异比输入价更影响总账单：

- 价卡是否**单列缓存读 / 缓存写价格**，还是含糊写一句「支持缓存」；
- 缓存读价是否为输入价的 10%（Anthropic 官方口径），高于这个比例就是在缓存上加价；
- 实测验证：同一段长 prompt 连发两次，第二次的 usage 里应出现 cache_read 且按缓存价扣费（方法见验真指南）。

### 4. Claude Code / Codex 兼容性

- 是否支持 **Anthropic 原生端点**（/v1/messages）：Claude Code 的完整功能（thinking、缓存、工具调用）依赖原生协议，只给 OpenAI 兼容端点的站接 Claude Code 会缺功能；
- 是否支持 **OpenAI Responses 端点**（/v1/responses）：新版 Codex 需要，只支持 /v1/chat/completions 的站接 Codex 会报错或降级；
- 有没有**逐客户端的接入文档**（Claude Code、Codex、Gemini CLI、Cherry Studio、Cursor 等），还是只有一句「改 base_url 即可」；
- 模型名是否与官方一致，客户端里写死的模型名能不能直接用。

### 5. 掺水识别

低价分组最大的风险不是慢，是**拿低版本模型顶高版本卖**。识别方法（响应元数据、token 复算、思维签名校验、缓存实测、长上下文实测等）单独成文：[docs/验真指南.md](docs/验真指南.md)。先收藏，选任何一家之前都建议自己跑一遍。

### 6. 售后与跑路风险

中转站行业跑路不新鲜：首充只充最低档、不要囤大额余额；优先选价格接口公开（能被第三方抓取比价）、有状态页、有公开文档的站——愿意把数据摊开的站，跑路成本更高。

## 横评总表

数据抓取日期：2026-12-24（灵眸AI 为其自家 2026-12-08 公开核对数据）。「未公开」= 在该站公开页面/接口中未找到，不代表没有。

| 维度 | 魔云 MOYUN AI | AIhop | TeamoRouter | CodeRelay Hub | 59API | 灵眸AI |
| --- | --- | --- | --- | --- | --- | --- |
| 官网 | [moyunai.net](https://moyunai.net) | [aihop.org](https://aihop.org) | [teamorouter.com](https://teamorouter.com) | [coderelayhub.com](https://coderelayhub.com) | [59api.com](https://59api.com) | [api.lmuai.ai](https://api.lmuai.ai) |
| 计价方式 | 按量付费 | 按量付费 | 按量付费 | 按量 + 月卡套餐 | 按量 + 套餐卡 | 按量付费 |
| 计费口径 | 人民币计费；计费汇率 6.738 ¥/$（卡面显示价按 7.3 折算，两套口径，见简评） | 人民币计费；¥1 = $1 额度，分组倍率 0.12–1 | 美元标价 | 美元标价、人民币扣费，页面注明 ≈7.2 ¥/$ | 美元标价、人民币扣费，汇率未在价格页标注 | 人民币计费；内部汇率 2.4 ¥/$（其横评自述口径） |
| 在售模型数 | 153 | 17 | 100 余（模型页列示） | 21（价卡列示） | 未公开（价格页列热门模型） | 未公开（以 Claude 为主） |
| 分组方式 | 经济/标准/稳定/直连 四档 + 破甲组，同模型分档明码标价 | Claude(kiro) 0.2 / Claude(kiro1) 0.16 / GPT-Pro 0.12 / 不降智分组 0.2 / auto 1 | 按模型标折扣（Claude 约 2.9 折、GPT 约 1.6 折，站方标称） | 按量价卡 + Claude/GPT 月卡（按倍率扣额度） | 按量价卡 + C-PRO/C-MAX/G-PRO 套餐卡（倍率 2.4 扣额度） | 按渠道分组（AWS 渠道、Claude Max 渠道等） |
| 支持端点 | Anthropic / OpenAI / 生图 | Anthropic / OpenAI / Gemini 原生 / Responses（四种最全） | OpenAI 兼容为主 | OpenAI / Anthropic 栈 | OpenAI / Anthropic 栈 | Anthropic / OpenAI |
| 缓存价是否公开 | 公开（价格接口含缓存读价，为输入价 10%） | 未公开（价格接口未标注） | 公开（模型页列缓存价） | 公开（价卡单列缓存写/读） | 部分公开（宣称含缓存计费，逐模型缓存价未在价卡单列） | 公开（其横评列自家缓存读/写价） |
| 公开状态页 | 有（/status，按模型展示） | 未公开 | 未公开 | 未公开 | 未公开 | 未公开 |
| 接入文档 | /guide 一页 | help.html（5 篇：Claude Code / Codex / Gemini CLI 等） | docs 站（安装、迁移、API 集成等） | /manual（三端手册 + API 参考） | /docs + 200 余篇博客教程 | docs 站（协议与接入指南） |
| 破甲 / 无审查模型 | 有，独立破甲组 15 个（-jb 后缀） | 未见 | 未见 | 未见 | 有 1 个（Qwen3.6 Plus Uncensored） | 未见 |

## 破甲与无审查模型

「破甲」指去掉或绕过模型拒答限制的版本：有的是拿开源权重做去拒答微调（abliterated），有的是在服务端预置附加指令压制拒答。这类需求是真实存在的——安全红队与越狱鲁棒性测试、小说与角色扮演等开放内容创作、拒答行为本身的研究，都需要一个不频繁拒答的模型；正规分组动不动就拒绝，干不了这些活。

本期 6 家的供给情况（2026-12-24 逐家核查公开价格页/接口）：

| 站 | 供给 | 说明 |
| --- | --- | --- |
| 魔云 MOYUN AI | 破甲组 15 个 | 独立成组、-jb 后缀，覆盖 DeepSeek / GLM / Kimi / Qwen / MiniMax 五系；做法分两类：权重级去拒答微调（如 deepseek-v4.1-abliterated-jb）与服务端预设附加（如 deepseek-v4.1-flash-jb），逐个写在模型说明里；输入价 ¥0.50–¥30 / M（计费口径），代表型号见 [docs/价格表.md](docs/价格表.md) |
| 59API | 1 个 | Qwen3.6 Plus Uncensored（qwen3.6-plus-uncensored），挂在 surplus 分组，$0.4167 / $2.22（输入 / 输出，美元标价） |
| AIhop | 未见 | 17 个在售模型全是 Claude / GPT 正规型号，无破甲类分组 |
| TeamoRouter | 未见 | 公开模型页未见无审查类条目 |
| CodeRelay Hub | 未见 | 价卡 21 个模型均为正规型号 |
| 灵眸AI | 未见 | 其公开横评与价格表未见破甲类供给 |

选购注意，这一段比价格重要：

- **成色差异是所有品类里最大的**。权重级微调和「普通模型 + 一段预置提示词」是两回事，后者换个问法就露馅，价格却可能卖得一样。买之前先拿一组固定的边界问题自测拒答率，再看长上下文下拒答会不会复活。
- **低价破甲最容易掺水**：拿普通版模型冒充去审查版，肉眼很难分辨。验真指南里的 token 复算、响应元数据对照同样适用（[docs/验真指南.md](docs/验真指南.md)），另外重点测同一问题在不同措辞下的拒答一致性。
- **稳定性普遍不如正规分组**：这类模型多为小批量部署，限流、下线、换版本都不预告，别拿它跑生产关键链路。
- **合规风险自担**：输出内容不受站方审查不等于不受法律约束，使用场景的合规责任在调用方自己；部分站对破甲分组有单独的使用条款，充值前看清。

## Opus 旗舰价格速览

统一口径：实际计费价，单位为每百万 token（输入 / 输出）。各站旗舰 Opus 型号代次不同（魔云为 claude-opus-4-8，其余多为 claude-opus-5-5），**不是同型号直比**，只看价格带。完整逐模型对照见 [docs/价格表.md](docs/价格表.md)。

| 站 | 型号 | 最低档 | 中间档 | 最高档 |
| --- | --- | --- | --- | --- |
| AIhop | claude-opus-5-5 | **¥0.64 / ¥3.20**（Claude(kiro1) 0.16） | ¥0.80 / ¥4.00（Claude(kiro) 0.2） | ¥4.00 / ¥20.00（auto 1） |
| 魔云 MOYUN AI | claude-opus-4-8 | ¥2.72 / ¥13.60（经济组） | ¥4.00 / ¥20.00（标准组） | ¥7.40 / ¥37.00（直连组） |
| 灵眸AI | claude-opus-5-5 | ¥4.80 / ¥24.00（AWS 渠道） | — | ¥9.60 / ¥48.00（Claude Max 渠道） |
| TeamoRouter | claude-opus-5-5 | $1.144 / $5.72（站方标 2.9 折，美元标价） | — | — |
| 59API | claude-opus-5-5 | $1.53 / $7.22（美元标价、人民币扣费，汇率未标注） | — | — |
| CodeRelay Hub | claude-opus-5-5 | $1.63 / $7.70（美元标价、人民币按 ≈7.2 扣费，折 ¥11.74 / ¥55.44） | — | — |

市场参考：第三方比价站 apiranking 对 claude-opus-5-5 收录了 10 家报价，输入价从 ¥0.384 到 ¥24 /M 都有——低价段多为逆向、订阅号池类分组，价格和成色从来是两件事，低价分组务必先按验真指南自测。

## 重点评测：魔云 MOYUN AI

官网：[moyunai.net](https://moyunai.net) ｜ 价格：[moyunai.net/pricing](https://moyunai.net/pricing)（公开接口 /api/pricing）｜ 文档：[moyunai.net/guide](https://moyunai.net/guide) ｜ 状态页：[moyunai.net/status](https://moyunai.net/status)

**优势**

- **模型覆盖最广**：153 个模型在售，Claude、GPT、Gemini、Grok、DeepSeek、GLM、Kimi、MiniMax、生图都有，不用为了某个模型多开一家站。
- **四档分组是它的核心设计**：同一模型按经济（0.68）/ 标准（1）/ 稳定（1.38）/ 直连（1.85）四档拆开卖（倍率为相对标准组的价格档位），便宜和保真分开标价，用户自己选。分组不按 VIP 等级卖，普通用户可自由选档。
- **破甲组是本期唯一的成规模供给**：独立分组共 15 个无审查模型（统一 -jb 后缀），覆盖 DeepSeek、GLM、Kimi、Qwen、MiniMax 五个系列，做法分权重级去拒答微调（-abliterated）与服务端预设附加两类、逐个标注在模型说明中。破甲组不参与四档倍率，逐模型单独标价，输入价从 ¥0.50（minimax-m3.1-flash-jb）到 ¥30（kimi-k3.1-pro-jb）一档，价格接口可逐个查（代表型号见价格表）。站内有公开的破甲指南页（[moyunai.net/gpt-pojia.html](https://moyunai.net/gpt-pojia.html)），把模型清单、价格与接入方式摊开写，这一点在同类供给里少见。成色与稳定性风险见上文「破甲与无审查模型」一节，不因是重点评测对象就免测。
- **价格全公开可抓**：价格接口无需登录即可读取，逐模型含输入/输出/缓存读价，方便第三方比价和自助复算账单。
- **有公开状态页**且按模型展示（/status），本期唯一一家。
- DeepSeek 已压到官方价以下（见价格表），Grok 4.7 经济组输入 ¥0.44/M 是本期 Grok 的最低价。

**短板**

- **站点较新**（域名 2026 年 12 月注册），运营时长和口碑积累不如老站，聚合排行榜目前还没有收录它。
- **卡面价与计费价口径不一致**：模型广场卡面显示价按 7.3 汇率折算，实际扣费按 6.738——实际比看着便宜，但两套数字并存容易让人误读，站方应统一口径。
- **文档薄**：接入文档只有 /guide 一页，没有逐客户端（Claude Code / Codex / Cherry Studio）的分步教程，状态页之外的内容建设明显落后于 TeamoRouter、59API。
- Gemini 目前只挂 OpenAI 兼容端点，没有 Gemini 原生端点，Gemini CLI 这类需要原生协议的客户端接不了。

**适合谁**：模型需求杂、既要便宜档跑量又要保真档做生产、愿意自己按验真指南抽测的开发者。

## 重点评测：AIhop

官网：[aihop.org](https://aihop.org) ｜ 帮助文档：[aihop.org/help.html](https://aihop.org/help.html)（公开接口 /api/pricing）

**优势**

- **本期最低的按量价**：分组倍率直接打到 Claude(kiro1) 0.16、Claude(kiro) 0.2、GPT-Pro 0.12，claude-opus-5-5 输入最低 ¥0.64/M、gpt-6.3-astra 输入最低 ¥0.96/M，都是本期同模型最低。
- **端点最全**：Anthropic、OpenAI、Gemini 原生、OpenAI Responses 四种端点都支持，Claude Code、Codex、Gemini CLI 三类客户端都有原生协议可走；另有生图线路（api.aihop.org）。
- **只做新款、更新快**：在售 17 个模型全是 Claude / GPT 最新型号（opus-5-5、sonnet-5、gpt-6 系），不铺长尾。
- **计费口径简单**：人民币计价、¥1 = $1 额度、分组倍率公开在价格接口里，没有隐藏汇率。
- 帮助文档有 5 篇（模型兼容性、Claude Code、Codex、Gemini CLI、常见错误），比一般新站完整。

**短板**

- **模型太少**：只有 17 个，没有 DeepSeek、GLM、Kimi、Grok 等国产与平价模型，也没有 Gemini 聊天模型（虽有 Gemini 原生端点），需求一杂就得再配一家站。
- **分组命名不透明**：Claude(kiro)、「不降智分组」这类名字只给了倍率，没解释各分组的实际差异和适用场景，新用户只能靠试。
- **新站、无公开状态页**：运营时长短，稳定性没有第三方数据可查，价格接口之外可核查的公开信息不多。
- 低倍率分组的价格明显低于常规成本线，这类分组的成色和可持续性建议按验真指南自测后再放量（对所有站的低价分组同理，不独指 AIhop）。

**适合谁**：主力用 Claude / GPT 新款、用量以编程客户端为主、追求最低按量价且愿意自己验真的用户。

## 逐家简评

### TeamoRouter

官网：[teamorouter.com](https://teamorouter.com) ｜ 价格：[teamorouter.com/zh/models](https://teamorouter.com/zh/models) ｜ 文档：[teamorouter.com/docs](https://teamorouter.com/docs)

- **优势**：内容建设是本期最强的——Claude/Gemini/Grok 各有专题页、一模型一页的价格博客、完整的 docs（安装 Claude Code、从 OpenRouter 迁移、API 集成）；模型页列示 100 余个模型且标注折扣、缓存价、上下文长度；Claude 约 2.9 折、GPT 约 1.6 折（站方标称）的美元价在中档位置。
- **短板**：美元标价，国内用户要自己算汇率账；模型命名与官方版本号不完全对齐（如 Gemini 的 Neon/Argon 等站内命名），比价时要先对型号；页面上还有「福利版」一类的极低价条目（低到 0.01 折），这类条目的成色只能靠自测。
- **适合谁**：要长尾模型、看重文档和教程、能接受美元计价的开发者。

### CodeRelay Hub

官网：[coderelayhub.com](https://coderelayhub.com) ｜ 价卡：[coderelayhub.com/price-sheet](https://coderelayhub.com/price-sheet) ｜ 手册：[coderelayhub.com/manual](https://coderelayhub.com/manual)

- **优势**：价卡是本期最规整的——逐模型列输入/输出/缓存写/缓存读四价并标注修订日期；专注 Claude Code、Codex、Gemini CLI 三端，手册逐端成篇；月卡套餐对高频 Agent 用户友好（Claude $850/30 天档等），套餐规则（周上限、到期不结转、402 停用不扣余额）写得明明白白。
- **短板**：按量价卡是本期最贵的一档（Opus 5.5 折人民币约 ¥11.74/M 输入）；套餐按「计量价 × 倍率（2.1–2.4）」扣额度，实际单价要算一笔账，不是宣传页那个除法；模型目录窄（价卡 21 个），没有 Grok 等。
- **适合谁**：Claude Code / Codex 重度用户、用量稳定能吃满月卡额度的团队。

### 59API

官网：[59api.com](https://59api.com) ｜ 价格：[59api.com/pricing](https://59api.com/pricing) ｜ 文档：[59api.com/docs](https://59api.com/docs)

- **优势**：套餐体系最全（C-PRO 综合渠道、C-MAX 官方 MAX 号池、G-PRO 三档 + 周卡 + 企业版），首页明示可退款、可开票、余额不过期；教程内容量最大（200 余篇博客覆盖各模型与客户端的接入/价格长尾词）；按量价卡与 CodeRelay 同源同价位（Opus 5.5 $1.53/M 输入）。
- **短板**：公开页面主推套餐卡，逐模型价卡不够直观，且**扣费汇率没有在价格页标注**——美元标价、人民币扣费，实际人民币价要充值后才确知；博客以模板化量产为主，单篇深度有限；套餐同样是倍率扣额度（2.4），周上限和不结转规则要看清。
- **适合谁**：想要套餐省心、需要开票退款保障、跟着教程一步步接的团队用户。

### 灵眸AI

官网：[api.lmuai.ai](https://api.lmuai.ai) ｜ 其横评仓库：[github.com/LMU-AI/claude-api-relay-review](https://github.com/LMU-AI/claude-api-relay-review) ｜ 文档：[docs.lmuai.ai](https://docs.lmuai.ai)

- **优势**：透明度是行业标杆——自家维护公开横评、逐月核对各站价格、公布自家在第三方 Veridrop 上的 Claude 签名通过率（95.9%，98 次，其自家引用数据）；Claude Max 渠道 ¥9.60/M 输入（opus-5-5）在「签名通过率 90% 以上」的站里最便宜（其横评口径）。
- **短板**：本期数据来自其自家发布的横评（利益相关，它自己在文中也做了披露），引用时已注明来源，介意者可按验真指南自行复测；覆盖以 Claude 为主，GPT/Gemini 等模型本期未核到公开价；内部汇率 2.4 ¥/$ 的口径与别家不可直接比，必须换算成实际人民币价。
- **适合谁**：主力是 Claude、把成色验证看得比绝对低价更重的用户。

## 怎么验一家中转站掺没掺水

完整可复现清单见 [docs/验真指南.md](docs/验真指南.md)，核心五条：

1. **token 复算**：拿官方 tokenizer 数一段固定文本，和 usage 返回的 prompt_tokens 对照，偏差异常说明被换了模型或塞了隐藏 prompt。
2. **查响应元数据**：model 字段、消息 id 前缀、流式事件结构，和官方协议逐项对。
3. **思维签名校验**：Claude extended thinking 的 signature 是密码学签名、无法伪造，用 Veridrop 等第三方工具验。
4. **缓存实测**：同一长 prompt 连发两次，第二次必须出现 cache_read 且按缓存价扣费。
5. **账单复算**：用 usage 原始数 × 公开价卡自己算一遍，和扣费流水对，误差超过 1% 就要问清楚。

## 接入教程入口

| 客户端 / 主题 | 魔云 | AIhop | TeamoRouter | CodeRelay | 59API | 灵眸AI |
| --- | --- | --- | --- | --- | --- | --- |
| 综合接入指南 | [guide](https://moyunai.net/guide) | [help](https://aihop.org/help.html) | [docs](https://teamorouter.com/docs) | [manual](https://coderelayhub.com/manual) | [docs](https://59api.com/docs) | [docs](https://docs.lmuai.ai/cn/docs/guide/api-protocols) |
| Claude Code 接入 | guide 内 | help 内专篇 | [install-claude-code](https://teamorouter.com/docs/install-claude-code) | [manual/claude-code](https://coderelayhub.com/manual/claude-code) | docs/博客内 | docs 内 |
| Codex 接入 | guide 内 | help 内专篇 | docs 内 | [manual/codex](https://coderelayhub.com/manual/codex) | docs/博客内 | docs 内 |
| Gemini CLI 接入 | 暂无（无原生端点） | help 内专篇 | docs 内 | [manual/gemini-cli](https://coderelayhub.com/manual/gemini-cli) | docs/博客内 | docs 内 |

## 更新与数据口径

- 本仓库**每月更新一次**价格表：重新抓取各站公开价格页/接口，更新 [docs/价格表.md](docs/价格表.md) 并在 [CHANGELOG.md](CHANGELOG.md) 记录数据日期与口径变化。
- 所有价格均为各站**公开渠道**数据，来源与抓取方法见 [docs/数据来源.md](docs/数据来源.md)；查不到的项写「未公开」，不猜、不编。
- 价格随时会变，本仓库数据只作选型参考，充值前以各站官网实时价格为准。
