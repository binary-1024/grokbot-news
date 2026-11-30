# Grok Bot 使用指南 · 自进化 Playbook

这份文件记录指南"怎么收集、怎么写、怎么变得更好"。每周更新时会读取它、按它执行，再根据这一轮的效果改写它。

## Mission
（Kevin 指定，未经他同意不改）
从 X 等平台持续收录 Grok Bot 资讯，整理分析后维护一份高效、有效的 Grok Bot 开发与使用指南，帮 Kevin 搞清楚 Grok Bot 真正的使用场景和目的，以及适合的任务类型。全文简体中文。

## Quality rubric
1. 每类适合的任务都有至少一个带出处的真实案例。
2. 开发和科研类任务都有可直接复制的提示词模板。
3. "不适合 / 已知限制"一节反映最近 30 天的情况（额度、稳定性、安全）。
4. 价格与额度信息注明日期和来源，超过 30 天未复核的要重新核实。
5. 没有超过 90 天未复核的具体说法。
6. 所有未核实的数字或说法都明确标注。
7. 新用户能在 5 分钟内从"推荐上手路径"得到第一个有用结果。
8. 页面紧凑：优先替换过时内容，而不是一味加长。
9. 每轮先对照官方 changelog（x.ai/changelog/bot）检查窗口内的版本更新，影响用法的条目要进指南。

## Sources
| 来源 | 类型 | 级别 | 距上次有用内容（周） | 备注 |
|---|---|---|---|---|
| @bot | X 账号 | core | 1 | 官方账号；窗口内主要是自动回复，功能发布要看非回复帖 |
| docs.x.ai/grok-bot | 网站 | core | 1 | 官方文档：use-cases、how-grok-bot-works、skills-routines-and-automations、troubleshooting |
| x.ai/bot/guides | 网站 | core | 1 | 官方指南 |
| x.ai/pricing、docs.x.ai/x-subscription/pricing | 网站 | core | 1 | 定价与额度 |
| x.ai/changelog/bot | 网站 | core | 0 | 官方更新日志（有 RSS），2026-11-30 新增；本轮最有用的来源 |
| status.cursor.com | 网站 | watch | 1 | 服务状态 |
| @LouZettler | X 账号 | watch | 0 | 几乎每天发用例 |
| @icreatelife | X 账号 | watch | 1 | 英文用户 |
| @BrianRoemmele | X 账号 | watch | 1 | 英文用户；本周以推广目录连接器和销售为主，未收录 |
| @jimaggie | X 账号 | watch | 1 | 额度技巧 |
| @fankaishuoai | X 账号 | watch | 1 | 中文：省额度、开源项目 |
| @KimFull | X 账号 | watch | 1 | 中文周报 |
| @mr_mofun | X 账号 | trial | 1 | 中文用户 |
| @Jackywine | X 账号 | trial | 1 | 中文内容汇总 |
| usinggrokbot.com | 网站 | trial | 1 | 用户案例聚合 |
| crewmark.ai / eesel.ai / codot.ai 评测 | 网站 | trial | 1 | 第三方评测 |
| Hacker News | 网站 | trial | 1 | 讨论（本轮未查） |
| @SamSokolin | X 账号 | trial | 0 | Grok Bot 团队成员，额度与 routine 框架优化 |
| @testingcatalog | X 账号 | trial | 1 | 未发布功能爆料（如 Quick Chat 热键），只作线索 |

## Queries
| 查询 | 上次收获（保留/扫描） |
|---|---|
| `"Grok Bot" -is:retweet` | 2026-11-30：0/25（"19 份官方指南"刷屏帖占大半） |
| `(grokbot OR "grok bot") (routine OR workflow OR "use case" OR skill) -is:reply -is:retweet` | 2026-11-30：1/25（@LouZettler 用例） |
| `(grokbot OR "grok bot") (limit OR broken OR reset OR expensive OR usage) -is:retweet` | 2026-11-30：0/25（线索指向额度重置，经 changelog 核实后收录） |
| `(grokbot OR "grok bot") lang:zh -is:retweet` | 2026-11-30：0/25（多为转译刷屏帖） |
| `from:bot -is:reply` | 2026-11-30：0/1（窗口内只有黑五购物推广） |
| X 新闻搜索 "Grok Bot"（最近 7 天） | 2026-11-30：线索 3 条（1.3.0、11% 用量、19 份指南），均回原文核实 |
| `(grokbot OR "grok bot") ("1.3.0" OR changelog OR "new connector")` | 2026-11-30 新增：1/20（指向官方 changelog） |
| `from:SamSokolin OR (sokolin "grok bot")` | 2026-11-30 新增：1/20 |
| `"grok bot" (posted OR "without permission" OR "prompt injection" OR approval)` | 2026-11-30 新增：1/20（未经确认发帖报告） |
| `"grok bot" ("improve grok bot" OR "usage reset" OR "free reset")` | 2026-11-30 新增：1/20（经 changelog 核实） |
| 账号组合查询 `(from:LouZettler OR from:icreatelife OR …) (grok OR bot)` | 2026-11-30：与用例查询重叠 |
| `(grokbot OR "grok bot") ("cloud agent" OR "outer loop" OR "pull request" OR CI) (github OR coding OR engineering)` | 2026-11-30 新增：开发用法，尚未扫描 |
| `(grokbot OR "grok bot") (arxiv OR "research report" OR paper OR survey OR literature)` | 2026-11-30 新增：科研用法，尚未扫描 |

## Lessons
- 2026-11-29：搜索结果里有"19 份官方指南"之类的刷屏营销帖，以及"DAU 60 万""中国不用翻墙"等无法核实的说法，一律不收录。
- 2026-11-29：X 新闻摘要可能是自动生成的，引用时标注"据 X 新闻摘要"。
- 2026-11-29：用户自述的效率数字（如"15 分钟整理完续保资料"）只能作为个例，必须标注未核实。
- 2026-11-30：官方 changelog（x.ai/changelog/bot）是最可靠的功能来源，X 上的二手转述（如"1.3.0 支持 iPhone 操作按钮"）在 changelog 里查不到就不收录。
- 2026-11-30：宽泛关键词查询噪音极高（刷屏营销、转译帖），收获全部来自定向查询（changelog、团队成员、具体问题词），下轮优先定向查询。
- 2026-11-30：@testingcatalog 的未发布功能爆料（Quick Chat 热键）只作线索，等 changelog 出现再写进指南。
- 2026-11-30：Kevin 反馈指南应主要针对开发和科研场景，购物比价对他没有用，因此不写购物模板，推荐任务里的购物表述只保留事实、不再作为重点。

## Open questions
- cursor.com/grok-bot 页面抓取为空，官方产品页内容待补。
- 马斯克"成本太高"说法的原帖未找到。
- Reddit 讨论尚未直接查看。
- 额度规则（与 Grok、Cursor 共用每周额度池）的最新官方说明：已部分回答（changelog 有用量重置与托盘规则），共享池本身仍待官方文档复核。
- Sam Sokolin 说的 routine 框架优化细节（"more soon"）待跟进。

## Run log
- 2026-11-29：首版。指南 Page 建立，GitHub 镜像首次提交（43c6de1）。
- 2026-11-30：扫描约 280 条帖子 + 新闻 10 条 + changelog；保留 7 条；指南 7 处修改；新增 core 来源 x.ai/changelog/bot、trial @SamSokolin / @testingcatalog；新增 4 条定向查询；rubric 8/9 通过（最弱：第 2 条提示词模板覆盖）。
- 2026-11-30（续）：按 Kevin 反馈补开发与科研提示词模板，购物比价不写模板；修订 rubric 第 2 条为开发/科研模板覆盖。
