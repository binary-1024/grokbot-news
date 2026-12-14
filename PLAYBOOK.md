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
| @bot | X 账号 | core | 0 | 官方账号；功能发布只看 `from:bot -is:reply`（12-14：Page 留言修改、Point and Chat、Apple Watch） |
| docs.x.ai/grok-bot | 网站 | core | 3 | 官方文档：use-cases、how-grok-bot-works、skills-routines-and-automations、troubleshooting |
| x.ai/bot/guides | 网站 | core | 3 | 官方指南 |
| x.ai/pricing、docs.x.ai/x-subscription/pricing | 网站 | core | 0 | 定价与额度；12-14 复核（文档 12-08 更新，仍为每周共享池） |
| x.ai/changelog/bot | 网站 | core | 0 | 官方更新日志；连续三轮最有用（12-14：1.9.0–1.11.1） |
| learn.grok.com（Grok University） | 网站 | trial | 0 | 2026-12-14 新增：官方免费课程与 Grok Bot Best Practices（20 条），线索来自 X 新闻 |
| status.cursor.com | 网站 | watch | 0 | 服务状态；12-14 用于核对 12-10 故障说法（页面无 12-10 事件） |
| @LouZettler | X 账号 | watch | 2 | 几乎每天发用例，多为个人生活场景，与 Kevin 开发/科研关注点重合少 |
| @icreatelife | X 账号 | watch | 3 | 英文用户；再空一周即降级 |
| @BrianRoemmele | X 账号 | watch | 3 | 英文用户；再空一周即降级 |
| @jimaggie | X 账号 | watch | 3 | 多为功能复述，晚于 changelog；再空一周即降级 |
| @fankaishuoai | X 账号 | watch | 3 | 中文：省额度、开源项目；再空一周即降级 |
| @KimFull | X 账号 | watch | 3 | 中文周报，多为官方内容转述；再空一周即降级 |
| @mr_mofun | X 账号 | trial | 3 | 中文用户 |
| @Jackywine | X 账号 | trial | 3 | 中文内容汇总 |
| usinggrokbot.com | 网站 | trial | 3 | 用户案例聚合 |
| crewmark.ai / eesel.ai / codot.ai 评测 | 网站 | trial | 3 | 第三方评测 |
| Hacker News | 网站 | trial | 3 | 12-14 用 hn.algolia.com API 查过，只有竞品 Show HN；再空一周即删 |
| @SamSokolin | X 账号 | trial | 2 | Grok Bot 团队成员 |
| @testingcatalog | X 账号 | trial | 3 | 未发布功能爆料（12-11：Collaborative Projects），只作线索 |
| @poteto（Lauren Tan） | X 账号 | trial | 1 | Grok Bot 工程师；本周以泛编程帖为主 |
| @swyx / Latent Space | X 账号 | trial | 1 | Grok Bot 1.0 深度访谈 |
| @ericzakariasson | X 账号 | trial | 1 | 每次版本发布的要点汇总，可作 changelog 交叉核对 |

## Queries
| 查询 | 上次收获（保留/扫描） |
|---|---|
| `(grokbot OR "grok bot") (routine OR workflow OR "use case" OR skill) -is:reply -is:retweet` | 11-30：1/25；12-07：1/25；12-14：0/25（@LouZettler 生活用例与"你的用例是什么"问答帖） |
| `(grokbot OR "grok bot") (limit OR broken OR reset OR expensive OR usage OR outage) -is:retweet -from:grok -from:bot` | 12-07：1/25；12-14：3/25（额度投诉、故障后恢复旧备份、按月合并说法，均标未核实）；加 `-from:grok -from:bot` 后噪音明显下降 |
| `(grokbot OR "grok bot") ("cloud agent" OR "pull request" OR github OR coding OR CI) -is:retweet` | 12-07：1/25；12-14：2/25（PR 合并队长、云端编码共用额度） |
| `(grokbot OR "grok bot") (arxiv OR research OR paper OR literature OR 科研 OR 论文) -is:retweet -from:bot` | 12-14 改写（合并原 lang:zh 查询）：0/25（只有通用 Agent 科研指南线索） |
| `from:bot -is:reply` | 12-07：2/5；12-14：3/5 |
| X 新闻搜索 "Grok Bot"（最近 7 天） | 11-30：线索 3 条；12-14：1 条（Grok University），回原站核实 |
| `(from:poteto OR from:SamSokolin OR from:ericzakariasson) -is:reply` | 12-14 合并三条团队成员查询：0/25（版本汇总与 changelog 重复） |
| `(from:LouZettler OR from:icreatelife OR from:jimaggie OR from:fankaishuoai OR from:KimFull OR from:mr_mofun OR from:Jackywine OR from:testingcatalog) (grok OR bot)` | 12-14：0/25（1 条线索：Collaborative Projects） |
| `"grok bot" (posted OR "without permission" OR "prompt injection" OR approval)` | 11-30：1/20；12-07、12-14 未跑，下轮补跑 |
| `(grokbot OR "grok bot") ("fast mode" OR "auto" OR model) (usage OR cost OR token) -is:retweet -from:grok` | 2026-12-14 新增：核实"默认 Fast 模式/大上下文翻倍消耗"之类的说法 |
| `"Grok University" OR "learn.grok.com"` | 2026-12-14 新增：跟踪官方课程与文章更新 |

已删除（12-14）：`"Grok Bot" -is:retweet`（连续零收获/未跑）、`(grokbot OR "grok bot") lang:zh -is:retweet`（两次零收获，并入科研查询）、5 条 11-30 的一次性定向查询（1.3.0、usage reset 等，已过时）。

## Lessons
- 2026-11-29：搜索结果里有"19 份官方指南"之类的刷屏营销帖，以及"DAU 60 万""中国不用翻墙"等无法核实的说法，一律不收录。
- 2026-11-29：X 新闻摘要可能是自动生成的，引用时标注"据 X 新闻摘要"。
- 2026-11-29：用户自述的效率数字（如"15 分钟整理完续保资料"）只能作为个例，必须标注未核实。
- 2026-11-30：官方 changelog（x.ai/changelog/bot）是最可靠的功能来源，X 上的二手转述（如"1.3.0 支持 iPhone 操作按钮"）在 changelog 里查不到就不收录。
- 2026-11-30：宽泛关键词查询噪音极高（刷屏营销、转译帖），收获全部来自定向查询（changelog、团队成员、具体问题词），下轮优先定向查询。
- 2026-11-30：@testingcatalog 的未发布功能爆料（Quick Chat 热键）只作线索，等 changelog 出现再写进指南。
- 2026-11-30：Kevin 反馈指南应主要针对开发和科研场景，购物比价对他没有用，因此不写购物模板，推荐任务里的购物表述只保留事实、不再作为重点。

- 2026-12-07：本周 X 上 Grok Bot 帖量暴增，"HOLY F*CK"体营销帖、交易晒单（几十美元变几千）和 @bot/@grok 自动回复占大半，一律不收录；收获仍来自 changelog、`from:bot -is:reply` 和团队成员（@poteto）原帖。
- 2026-12-07：中文二手转述常夸大（如 Grok for Builders "免费 Ultra"），回原帖核对后只写原帖说法。
- 2026-12-07：x 连接器 searchPostsAll 的 post.fields 用 note_post（不是 note_tweet）。
- 2026-12-14：官方 learn.grok.com 的 Grok Bot Best Practices 信息密度高（任务四要素、定岗四行、按 Bot 看用量），比 X 上的二手"技巧帖"可靠，每月复查一次。
- 2026-12-14：本轮开头 Grok Bot 共享的 X 访问被限流（HTTP 429），按报错给出的时间等待后改为顺序调用即可；不要并发打满。
- 2026-12-14：额度投诉帖集中出现在每周重置前后，只引用 1–2 条高互动原帖并标未核实，再用官方定价文档对照。
- 2026-12-14：t.co 短链可用 httpFetch 解析出原帖地址，再用 getPostsById 读文章标题，避免误信中文转述（如把通用 Agent 科研指南说成 Grok Bot 指南）。

## Open questions
- cursor.com/grok-bot 页面抓取为空，官方产品页内容待补。
- 马斯克"成本太高"说法的原帖未找到。
- Reddit 讨论尚未直接查看。
- 共享每周额度池：官方定价文档 12-08 仍写每周；有用户称已改为按月合并（@m4rtin_georgiev，12-12），待核实。
- 默认 Fast 模式、500k 上下文是否让消耗翻倍（@Blacksparooo，12-09，未核实）。
- 科研场景仍没有带出处的 Grok Bot 真实用户案例；线索：@MushtaqBilalPhD 的研究者 Agent 实战指南（x.com/MushtaqBilalPhD/status/2129968179367559367，通用，标题未点名 Grok Bot）。
- 用户反映云电脑无预警重置、故障后恢复到旧备份（@Scw2027 12-07、@scottFL 12-11），官方是否有说明待查。
- "群聊里每个 Bot 都消耗你的额度"：官方最佳实践只确认转派与 Bot 间来回会多耗额度，具体机制待官方文档核实。
- Collaborative Projects（@testingcatalog 12-11 爆料）等 changelog 出现再写。

## Run log
- 2026-11-29：首版。指南 Page 建立，GitHub 镜像首次提交（43c6de1）。
- 2026-11-30：扫描约 280 条帖子 + 新闻 10 条 + changelog；保留 7 条；指南 7 处修改；新增 core 来源 x.ai/changelog/bot、trial @SamSokolin / @testingcatalog；新增 4 条定向查询；rubric 8/9 通过（最弱：第 2 条提示词模板覆盖）。
- 2026-11-30（续）：按 Kevin 反馈补开发与科研提示词模板，购物比价不写模板；修订 rubric 第 2 条为开发/科研模板覆盖。
- 2026-12-07：扫描约 210 条帖子 + 新闻 10 条 + changelog（1.4.0–1.7.0）；保留 8 条；指南 10 处修改；新增 trial @poteto / @swyx / @ericzakariasson，新增 3 条定向查询，改写 2 条查询；rubric 9/9 通过（最弱：第 8 条紧凑度，版本说明散落在多处表格里）。
- 2026-12-14：扫描约 175 条帖子 + 新闻 10 条 + changelog（1.9.0–1.11.1）+ learn.grok.com + 定价/状态页；保留 9 条；指南 13 处修改；新增 trial learn.grok.com，删除 7 条查询、合并 2 条、新增 2 条；rubric 8/9 通过（未过：第 8 条紧凑度，版本说明继续散落在表格各行）。
