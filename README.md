# Grok Bot 使用指南

> 说明：这是 Kevin 的个人使用指南，镜像自他在 Grok Bot 中维护的 Page，每周刷新一次。内容整理自公开资料，并非 xAI、SpaceXAI 或 Cursor 的官方文档。

基于官方文档、官方指南、X 帖子与第三方评测整理：Grok Bot 到底用来做什么、哪些任务最适合交给它、怎么写需求、怎么省额度、有哪些坑。

## 目录

- [一句话定位](#一句话定位)
- [核心能力](#核心能力)
- [真实使用场景](#真实使用场景)
  - [工作场景](#工作场景)
  - [个人场景](#个人场景)
- [适合与不适合的任务](#适合与不适合的任务)
- [高效使用方法与提示词模板](#高效使用方法与提示词模板)
- [推荐上手路径](#推荐上手路径)
- [用量与成本](#用量与成本)
- [已知限制与注意事项](#已知限制与注意事项)
- [资讯来源](#资讯来源)
- [更新记录](#更新记录)

## 一句话定位

> **定位：** Grok Bot 是一个“自带云电脑的 AI 同事”：你在聊天里交代工作，它在你的应用和一台常驻云电脑上把事做完，并能按计划或事件自动运行，你关掉电脑它也继续干活。

- 官方说法：Bot 是“有名字、有职责、有自己对话和逐步积累上下文的长期 AI 队友”（[docs.x.ai/grok-bot/bots](https://docs.x.ai/grok-bot/bots)）。
- 真正的价值不在“回答问题”，而在“交付结果”：草稿、报告、表格、页面、已填好的表单。
- 最佳用法是三级递进：先当助理 → 把重复的活交给专职 Bot → 多个 Bot 组队完成大目标（[docs.x.ai/grok-bot/use-cases](https://docs.x.ai/grok-bot/use-cases)）。
- 时间线：2026-08-11 公测（据 X 新闻摘要），2026-11-11 官方发布 1.0（[x.com/bot/status/2120582957782200586](https://x.com/bot/status/2120582957782200586)）。

## 核心能力

| 能力 | 怎么用 | 要点 |
| --- | --- | --- |
| 云电脑 | 浏览器、终端、文件系统，常驻在线 | 所有 Bot 共用一台，可随时打开看它操作 |
| 连接应用 | Gmail、日历、Slack、Notion、Drive、GitHub 等 | 支持 MCP 与插件；比点网页更可靠 |
| 记忆 | 每个 Bot 记自己的规则与工作日志 | 姓名、时区等少量信息所有 Bot 共享 |
| Skill（技能） | 把跑通的流程存成可复用说明 | 所有 Bot 共享同一个私有技能库 |
| Routine（例行任务） | 定时，或事件一到立即触发（Slack、GitHub、Origin、Teams、Linear、Sentry、PagerDuty、Gmail、Bot 自己的邮箱、Webhook） | 云端运行，可先 Test。1.4.0（11-30）起事件触发可加过滤条件，只在事件发生时运行，不占定时检查的额度；1.7.0（12-03）起自己未共享的 Bot 上的 routine 可填你保存的登录，也能在运行中删除自己（适合一次性监控）；1.11.1（12-11）起保存前会检查所需连接器并提示补连，需要 Mac 或手机应用的运行会暂停并说明原因 |
| 多 Bot 协作 | Bot 之间互相发消息、交接 | 主 Bot 统筹，专职 Bot 各管一摊；1.3.0 起在 Slack 里交接的结果回到你的私信，并带 Connect 按钮 |
| Pages | 报告、备忘录、仪表盘 | 可让 Bot 持续更新同一页面；12-07 起在页面任意位置留言，Bot 只改那一处，页面也能从已连接的应用读取实时数据（[@bot](https://x.com/bot/status/2130059351486570836)）；1.11.1 起可嵌入交互街道地图 |
| 随处唤起 | macOS 的 Point and Chat、Apple Watch | 1.11.1（12-11）起在 macOS 菜单栏或快捷键打开 Point and Chat，选中屏幕上的 Slack 线程、表格或日历直接问 Bot（[@bot](https://x.com/bot/status/2131436802481467495)）；12-10 上线 Apple Watch（[@bot](https://x.com/bot/status/2131129663707898296)） |
| 安全登录 | Vault、1Password、Secure Form | 密码直接填入网页，Bot 看不到 |
| 审批 | Auto Review + 自定义“先问我”规则 + 按工具设权限 | 连接器页面可把每个工具设为 Always allow / Auto-review / Needs approval / Blocked（2026-11-18 更新）；发送、发布、删除、付款建议设为先问 |
| 写代码 | 把任务交给 Cursor 云端 Agent | Bot 负责整理上下文和写提示词 |
| 电话/会议/购物/出行 | 外呼电话、加入会议、比价下单、订机酒 | 2026 年 10–11 月陆续上线；12-04 起可用你自己的手机号外呼（[@bot](https://x.com/bot/status/2128928386970255681)） |

来源：[docs.x.ai/grok-bot/how-grok-bot-works](https://docs.x.ai/grok-bot/how-grok-bot-works)、[docs.x.ai/grok-bot/skills-routines-and-automations](https://docs.x.ai/grok-bot/skills-routines-and-automations)，以及官方账号 @bot 的功能发布帖（见文末资讯来源）。

## 真实使用场景

以下均来自公开帖子或官方指南，标注出处；数字为发帖人自述，未经独立核实。

### 工作场景

| 场景 | 说明 | 出处 |
| --- | --- | --- |
| 收件箱守门员（只读） | 读邮件、Slack、私信，只上报约 3 件真正又急又重要的事；作者特意设为只读。 | [官方指南](https://x.ai/bot/guides/grok-bot-for-work) |
| 每日情报简报 | 每天 8 点和 17 点汇总：公司动态、待跟进事项、会前需知。 | [官方指南](https://x.ai/bot/guides/grok-bot-for-work) |
| 日历助理 | 保护专注时间、标出冲突，确认后才改日历或发邀请。 | [官方指南](https://x.ai/bot/guides/grok-bot-for-work) |
| 客服工单批处理 | 官方称一次故障中约 10 分钟清理 204 张工单，由一名工程师批量审批。 | [@bot](https://x.com/bot/status/2112645531076096330) |
| 全员数据助手 | PM 查产品用量、市场查活动效果、做仪表盘。 | [@bot](https://x.com/bot/status/2117349540168876334) |
| 保险续保资料整理 | 8 个州的工伤险续保约 15 分钟整理完，手工需一两天。 | [@LouZettler](https://x.com/LouZettler/status/2124979256342016249) |
| 编码外循环 | Bot 从 Slack、Notion、GitHub 收集上下文，写好提示词交给 Cursor 云端 Agent 实际写代码。 | [官方指南](https://x.ai/bot/guides/grok-bot-101) |
| 十几个 Bot 的“幕僚长”团队 | 小屋、保险、家族史、老年科技群各一个 Bot，由一个 Chief of Staff Bot 把请求分派给对应的 Bot，各自保留记忆。 | [@LouZettler](https://x.com/LouZettler/status/2125629373143208092) |
| 代码库园丁 Bot：samwise | Grok Bot 工程师 Lauren Tan（@poteto）12-05 公开的模板 Bot：帮你设一个定期 routine 打理代码库，让代码对 Agent 更确定、可验证、更省 token；底层用她的 pstack。 | [@poteto](https://x.com/poteto/status/2129302748898484386) |
| Bot 之间在 Slack 里协作出 PR | Latent Space 12-04 的 Grok Bot 1.0 深度访谈：Lauren 让自己的 Bot 去 Slack 找同事的 Bot 弄清改动，再带着 PR 回来；团队里每个工程师都有自己的 Bot。 | [访谈](https://x.com/swyx/status/2128724609763877013) |
| PR “合并队长” Bot | 每天在团队仓库上运行：审每个 PR、跑密钥扫描、检查全绿后合并并部署，但发布前必须经本人同意（单个用户自述，未核实）。 | [@GlomboskeRyan](https://x.com/GlomboskeRyan/status/2129982340281598391) |
| 代码库索引与主动建议 | 接入 GitHub 和数据库后建索引，之后主动提建议、做规划分析。 | [@0xdanny_mei](https://x.com/0xdanny_mei/status/2122894337549971503) |

> Grok Bot 并不是在写代码。它写出我本来会写的提示词，再交给 Cursor 里专门的编码工具去做。
>
> — Matt Palmer，[Grok Bot 101](https://x.ai/bot/guides/grok-bot-101)（译）

### 个人场景

| 场景 | 说明 | 出处 |
| --- | --- | --- |
| 未回复评论提醒 | 每天把所有还没回的评论链接发给她，由她本人逐条回复。 | [@icreatelife](https://x.com/icreatelife/status/2111127599028076885) |
| 退货与订单 | 散步时让 Bot 从邮件里找订单并填好退货表，只剩打印标签。 | [博客（usinggrokbot.com）](https://usinggrokbot.com/) |
| 电话办事 | 外呼电话处理处方续药、运营商问题（官方 2026-11-04 上线电话功能）。 | [@bot](https://x.com/bot/status/2118043939592942052) |
| X 关注清理 | 找出“互关”名单里没有回关的账号，自己手动取关。 | [@Jacky_2027](https://x.com/Jacky_2027/status/2122445177411567848) |
| 出版家书 | 把两卷家族史扫描件整理成 478 页大字版书，并走完亚马逊出版流程。 | [@LouZettler](https://x.com/LouZettler/status/2124700288594370978) |
| 旧设备复活 | iRobot 停止云服务后，Bot 在家庭网络找到扫地机并做了本地控制网页。 | [@DutchMartin](https://x.com/DutchMartin/status/2124780290774323513) |
| 个人 CRM | 把 X 上关注的 800–900 人整理成 Notion 私人 CRM，出差时约见。 | [官方指南](https://x.ai/bot/guides/grok-bot-101) |

> 不是自动回复，只是不让任何一个人被漏掉。
>
> — [@icreatelife](https://x.com/icreatelife/status/2111127599028076885)（译）

## 适合与不适合的任务

### 任务适配矩阵

横轴：一次性 → 重复 / 定时；纵轴：难验证、不可逆 → 易验证、可先审批。

| | 一次性 | 重复 / 定时 |
| --- | --- | --- |
| **易验证、可先审批** | 单次委托：研究成报告、出行比价（不下单）、无 API 网站填表 | 最佳区：做成 Routine：晨报 / 资讯摘要、收件箱分拣（只读+草稿）、竞品 / 价格监控 |
| **难验证、不可逆** | 不建议交给 Bot：敏感账户操作 | 先做成 Skill，严格审批：代你直接发信 / 发帖、全自动交易 |

此矩阵为根据官方文档与用户反馈的归纳，不是官方分类。

### 适合

- ✅ 定时监控、摘要、日报周报（官方首推）
- ✅ 收件箱 / Slack 分拣，只出草稿不直接发
- ✅ 多来源研究，带链接的报告或 Page
- ✅ 没有 API 的网站：表单、后台操作
- ✅ 会前准备、报销匹配
- ✅ 整理上下文后交给编码 Agent
- ✅ 多个专职 Bot 组成流水线，最后由你审批

### 不适合或需谨慎

- ⚠️ 无人审批直接对外发送、发布、付款
- ⚠️ 需要长时间不间断运行的重型任务
- ⚠️ 全自动交易等高风险自动化
- ⚠️ 银行等敏感账户（所有 Bot 共享登录态）
- ⚠️ 需要强合规审计的流程（第三方评测指出缺少合规认证说明）
- ⚠️ 你自己都说不清流程的模糊任务

### 任务类型适配度

| 任务类型 | 适配度 | 建议做法 |
| --- | --- | --- |
| 定时资讯 / 监控 | 高 | Routine + 固定输出格式，没新内容就别打扰 |
| 收件箱分拣 | 高 | 只读 + 草稿，发送设“先问我” |
| 研究成报告 | 高 | 要求逐条附来源链接，产出 Page |
| 浏览器网页任务 | 中高 | 登录用 Vault / Secure Form，验证码由你接手 |
| 编码 | 中 | Bot 做规划，交给 Cursor 云端 Agent 或其他编码工具 |
| 购物 / 订票 | 中 | 先比价出清单，付款逐笔审批；部分站点会拦自动结账 |
| 对外代发消息 | 低 | 只出草稿，由你发送 |

## 高效使用方法与提示词模板

- 先用一次性任务跑通，再存成 Skill，最后才做成 Routine（官方推荐顺序）。
- 一个 Bot 一个职责；新活先找主 Bot，同类请求反复出现再拆出专职 Bot。
- 持久规则让 Bot“记住”，单次任务细节写在消息里。
- 价格、预算等会变的数字让 Bot 现查，别依赖记忆。
- 每个任务写清四件事：结果（做完是什么样）、来源（哪些应用、网站、文件）、约束（不能做什么、做之前要问）、交付物（交回什么、什么格式）；再加一句数据源失败时怎么办（官方 [Grok Bot Best Practices](https://learn.grok.com/learn/article/grok-bot-best-practices)）。
- 给 Bot 定岗写四行：名字、职责、描述、禁止（Never）。官方特别提醒最常被漏掉的是“禁止”这一行，内容上的禁区也要写，例如“不得编造数字，未核实的要标注”（同上）。
- 1.10.2（12-10）起可给 Bot 定主动消息的规则：哪些事要报、哪些跳过、多久写一次、什么语气（[x.ai/changelog/bot](https://x.ai/changelog/bot)）。
- 要求“没有新内容就保持安静”，并“断言前先打开原文核实”。
- 像对新员工一样描述流程，也可以录屏演示一次让它学。

以下模板可直接复制，把尖括号里的内容换成你的仓库、问题或领域。前四条针对开发与科研；后四条是通用写法。

**模板一：编码交接给 Cursor 云端 Agent**

```text
请把下面这个开发任务整理成一份可直接执行的提示词，交给 Cursor 云端 Agent 去改代码，你自己不要动手写补丁。

任务：<一句话目标，例如：修复 issue #123 中的空指针>
仓库：<owner/repo>
范围：只改完成该任务所需的文件；不要重构无关代码，不要改生产配置。

先从 GitHub 的 issue / PR / 相关代码，以及我指定的文档里收集上下文（必要时也可查 Slack 或 Notion）。提示词里写清：背景、复现或验收步骤、约束、期望的证明（测试结果、关键 diff 说明或前后对比）。

启动云端 Agent 后跟踪它的 transcript 和产物；若卡住或偏离目标，排队跟进或中断并说明原因。完成后把 PR 链接和验收说明发回这个对话。

不要合并 PR，不要改生产环境，不要发布或推送任何对外消息。若仓库或 issue 读不到，报告失败，不要编造上下文。
```

**模板二：仓库 / PR / CI 监控 Routine**

```text
为仓库 <owner/repo> 建一个事件触发的 routine：当出现新的 PR、CI 失败或评审意见时运行，用过滤条件把范围收窄（例如只看 base 为 main 的 PR），不要监听该仓库的一切事件。时区 Asia/Shanghai。若事件触发不可用，改为每个工作日 10:00 和 16:00 各扫一次未合并 PR。

每次运行检查：CI 是否失败、是否有合并冲突、评审或安全扫描评论是否已处理。输出发在这个对话里：PR 链接、当前状态、一句话风险、建议的下一步。没有异常就保持安静，或只记一句“无异常”。

不要合并 PR，不要推送提交，不要改生产配置，不要在 GitHub 上自动评论（除非我另行批准）。连接器或仓库读不到时，报告失败，不要用旧状态顶替。先用 Test 跑一次给我核对。
```

**模板三：文献与论文调研报告**

```text
调研「<研究问题或论文主题>」，时间范围 <例如近 12 个月>。

来源至少覆盖：arXiv（或同类预印本）、GitHub 上的相关实现或复现、X 上作者或实验室的公开讨论，以及官方文档或同行评审论文（如能找到）。至少 5 个独立来源。

产出一个 Page：结论与尚存分歧在前，中间放对比表（方法、数据、可复现性、与本题的关系），每个事实后附来源链接。对互相矛盾或无法打开原文的条目，列入“未核实”，不要编造引用或实验结果。

不要代我发邮件、发帖或联系作者。某个来源打不开就在文末列出。
```

**模板四：技术趋势 / 安全情报例行简报**

```text
每个工作日 9:00（Asia/Shanghai）汇总「<领域，例如：某语言生态 / 供应链安全 / LLM 安全>」过去 24 小时值得关注的技术动态与安全情报。

来源优先：官方博客与安全公告、NVD 或项目安全咨询、GitHub 上的相关仓库与 advisory、arXiv 新论文、X 上作者或维护者的原帖。断言前打开原文核实。

输出最多 5 条，按重要性排序；每条 = 一句话要点 + 为何值得看 + 原文链接；安全相关条目额外标明影响面和是否已有补丁。没有新内容只回复“今日无更新”。不要转发、发帖或对外通知。来源不可用时在结尾列出，不要用旧数据顶替。
```

**模板五：定时资讯监控（适合持续收录某一主题的公开资讯）**

```text
每天早上 9:00（Asia/Shanghai），在 X 和网页上搜索「<主题关键词>」过去 24 小时的新内容。
来源优先：官方账号 <@账号>、官方文档 <网址>、高互动用户帖。
输出：最多 5 条，每条 = 一句话要点 + 为什么重要 + 原文链接；按重要性排序。
规则：断言前先打开原帖核实；没有新内容就只回复“今日无更新”；不要转发、点赞或代我发帖。
如果某个来源打不开，在结尾列出，不要用旧数据顶替。
```

**模板六：收件箱分拣（改写自官方 starter prompt）**

```text
把我的未读邮件分成：紧急 / 需要回复 / 仅供参考。
只为“紧急”起草回复，所有草稿留给我确认，不要发送任何东西。
每条注明发件人、一句话原因和邮件链接。
```

**模板七：把跑通的流程存成 Skill，再做成 Routine**

```text
把我们刚才的流程存成一个 skill，叫「<名称>」：写清楚什么时候用、需要哪些应用权限、步骤、怎么检查结果、输出格式，以及哪些动作必须先问我。
然后建一个 routine：每个工作日 8:00（Asia/Shanghai）运行这个 skill，结果发在这个对话里；数据源不可用时报告失败，不要用旧数据。
```

**模板八：给专职 Bot 定岗（参考官方定岗四行：名字 / 职责 / 描述 / 禁止）**

```text
名字：资讯侦察兵
职责：每日 AI 产品资讯
描述：每个工作日扫描我关注的 X 账号和书签，挑出最值得关注的 3 条，按我的风格写摘要，等我批准后再归档到指定页面。
禁止：代我发帖、点赞或私信；编造数字或引用，打不开原文的条目一律标“未核实”。
```

编码交接与云端 Agent 跟踪依据官方指南 [Grok Bot 101](https://x.ai/bot/guides/grok-bot-101) 和 [Grok Bot for Engineering](https://x.ai/bot/guides/grok-bot-for-engineering)。Routine 的事件触发、审批边界和数据源失败处理依据 [docs.x.ai/grok-bot/skills-routines-and-automations](https://docs.x.ai/grok-bot/skills-routines-and-automations) 与 [changelog](https://x.ai/changelog/bot)（1.4.0，2026-11-30）。现成的代码维护模板可直接添加 @poteto 公开的 [samwise Bot](https://x.com/poteto/status/2129302748898484386)。收件箱模板改写自 [docs.x.ai/grok-bot/use-cases](https://docs.x.ai/grok-bot/use-cases) 的 starter prompt。

## 推荐上手路径

1. **连接最常用的 2–3 个应用**：邮箱、日历优先；用 X 做资讯的话连上 X 连接器。没有连接器的网站让 Bot 用浏览器。
2. **在主 Bot 里做一次性任务**：例如“总结过去一周 Grok Bot 在 X 上的新功能，附链接”，反复修改直到满意。
3. **存成 Skill**：让 Bot 把流程、输出格式和审批边界写进 Skill。
4. **做成 Routine 并核对**：能用事件触发（新邮件、新 PR、Slack 消息等）就别高频定时轮询；打开 routine 看 When to run 和时区是否为 Asia/Shanghai，用 Test 先跑一次。
5. **设置“先问我”规则**：在 Settings → General 的自定义规则里，为发送、发布、删除、付款加 Ask first。
6. **拆出专职 Bot**：同一类请求反复出现、有自己的来源和节奏时，再新建专职 Bot，由主 Bot 统筹。
7. **每周看一次用量**：问 Bot 本周哪些 Bot 和 routine 最耗额度，删掉低价值的定时任务。Settings > Usage & Billing 可按 Bot 查看用量（[官方最佳实践](https://learn.grok.com/learn/article/grok-bot-best-practices)）；1.10.2 起控制台的 Routines 显示每个 routine 的真实运行次数和单次成本。

## 用量与成本

| 方案 | 月费 | 相对用量 | 含 Grok Bot |
| --- | --- | --- | --- |
| Plus | $8 | 基准 | 否 |
| Premium | $30 | 4x | 是 |
| Super | $100 | 15x | 是 |
| Ultra | $200 | 50x | 是 |

- Grok Bot、Grok 应用和 Cursor（Grok Build）共用一个每周刷新的额度池，不是单独计算；年付价格为 Premium $300、Super $1000、Ultra $2000（[docs.x.ai/x-subscription/pricing](https://docs.x.ai/x-subscription/pricing)，文档 2026-12-08 更新，12-14 复核）。有用户称额度改成了按月合并（[原帖](https://x.com/m4rtin_georgiev/status/2131656795693195286)），官方文档里没有看到这一变化，未核实。
- 用完可买 top-up 额度或等每周重置；在 grok.com/dashboard 的 Usage 查看剩余与重置时间。
- 2026-11-26 Grok Bot 团队的 Sam Sokolin 称：同一套餐用量约多 11%，routine 最多多 50%，原因是 routine 框架对简单重复的步骤不再调用模型（[原帖](https://x.com/SamSokolin/status/2126027973568466949)）。这是团队成员发帖，不是 changelog 条目。
- 达到周上限时可选“Help us improve Grok Bot”里的 Allow 立即重置额度，代价是此后的交互会用于训练，且对 Grok Bot、Grok、Cursor 都生效（[changelog](https://x.ai/changelog/bot)，2026-11-13）。聊天里有客户或机密数据的话不建议开。
- 2026-11-02 前后大量用户反映额度消耗明显变快，第三方评测称马斯克表示服务成本相对收入过高（[codot.ai 评测](https://codot.ai/blog/calendar-comparisons/grok-bot-review-october-2026-pricing-what-it-does-well-and-alternatives)）；官方 2026-11-09 为所有用户重置过一次周额度（[x.com/bot/status/2119871982946971659](https://x.com/bot/status/2119871982946971659)）。
- 社区省额度经验：Bot 之间的对话很耗额度（有用户称占其 47%），减少群聊闲聊、拆分超长对话、重活交给自有编码工具，Bot 只做调度（@AzoCheng、@fankaishuoai、@zshjzls）。另有用户称群聊里每个 Bot 都会读你的消息并消耗你的额度，不只是被 @ 的那个（[原帖](https://x.com/alexmichael/status/2129739976044892602)，未核实）。官方最佳实践也写明：所有请求都经主 Bot 转派会多耗额度，除非要解决具体问题，少让 Bot 之间来回（[learn.grok.com](https://learn.grok.com/learn/article/grok-bot-best-practices)）。
- 12-07 至 12-13 又有不少用户反映额度消耗变快（如 [@RichEllefritz](https://x.com/RichEllefritz/status/2131157005247328332)、[@bruno_munhoz](https://x.com/bruno_munhoz/status/2130863825725390928)）。有开发者称让云端 Agent 写代码和 Bot 共用同一份额度，把写代码挪到自己的电脑后一周额度基本够用（[@bugYeah](https://x.com/bugYeah/status/2131648611989750172)）。都是个人说法，未核实；但重度编码前先问清用的是哪份额度、哪个模型，是稳妥做法。
- 官方省额度途径：事件触发的 routine 只在事件发生时运行，不占定时检查的额度（[changelog](https://x.ai/changelog/bot)，1.4.0）。
- 开发者与开源维护者可申请 Grok for Builders（2026-12-04 发布）：提供 token、新功能抢先体验和与团队的直接沟通渠道（[原帖](https://x.com/ericzakariasson/status/2128904992685973913)，申请页 [grok.com/builders](https://grok.com/builders)）。中文转述里“免费 Ultra 会员”的说法未在原帖中看到，未核实。

## 已知限制与注意事项

- 额度是最常见的抱怨：常驻 Agent 很耗 token，Hacker News 6 个相关讨论中 3 个提到（[crewmark.ai 统计](https://crewmark.ai/blog/grok-bot-reviews)）。
- 所有 Bot 共用一台电脑、同一套浏览器登录和文件；不同 Bot 不是安全边界，删除 Bot 也不会清除登录态。
- 稳定性：有用户反映浏览器卡死、云电脑重置导致安装的软件和中途任务丢失；官方文档也提示“更新电脑”后需重装软件。1.10.0（12-09）修复了系统日志写满导致电脑卡死的问题；有用户称 12-10 一次故障后的重置恢复到了一周前的备份（[原帖](https://x.com/scottFL/status/2131451547150147937)，未核实），重要文件别只放在云电脑上。
- 提示词注入风险依然存在：官方称审批检查能降低但不能消除风险，不可逆操作务必设“先问我”。
- 部分网站会拦截自动结账；验证码、单点登录、通行密钥需要你接手电脑。
- Routine 依赖的连接器掉线后，会跳过后续定时运行，直到你重新登录；重连卡片会以通知和 Slack / Teams 私信发来（[changelog](https://x.ai/changelog/bot)，2026-11-18）。1.6.0（12-01）起：监控的网页一直被拦截、或一整天读不到任何内容的 routine 会自动暂停并说明原因；个人 Bot 共享给团队后，它上面的 routine 会被关闭。
- 有用户称让 Bot 把 X 草稿从账号 A 改到账号 B 时，Bot 未经确认就发了帖（[原帖](https://x.com/zizizizzzz2/status/2127204436288409669)，单个案例，未核实）。1.11.1 起 X 帖子或 X Chat 草稿没有卡片时，Bot 会显示原文并在发送前询问；发帖仍建议一律设为“先问我”。
- 记忆可能过期，变化的数字要现查。
- 故障先看 status.cursor.com 的 Grok Bot 状态，别急着重置电脑；支持邮箱 support@x.ai。

> 机器大约每 1–2 周会无预警重置一次，装好的包和运行到一半的任务都没了……目前只适合一次性用途。
>
> — isaiahfong，[Hacker News](https://news.ycombinator.com/item?id=50058001)（译）

> 它本可以回复所有消息，但我把它设成了只读。它的职责是找出真正的火情，帮我决定把时间花在哪里。
>
> — Josh Kim，[Grok Bot for Work](https://x.ai/bot/guides/grok-bot-for-work)（译）

## 资讯来源

- [Grok Bot 官方文档首页](https://docs.x.ai/grok-bot) — docs.x.ai
- [How Grok Bot Works（工作原理与最佳实践）](https://docs.x.ai/grok-bot/how-grok-bot-works) — docs.x.ai
- [Use Cases（官方用例与 starter prompts）](https://docs.x.ai/grok-bot/use-cases) — docs.x.ai
- [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations) — docs.x.ai
- [Troubleshooting](https://docs.x.ai/grok-bot/troubleshooting) — docs.x.ai
- [Grok Bot Guides（19 篇官方实战指南）](https://x.ai/bot/guides) — x.ai
- [Grok Bot 101](https://x.ai/bot/guides/grok-bot-101) — x.ai，2026-09-11
- [Grok Bot for Engineering](https://x.ai/bot/guides/grok-bot-for-engineering) — x.ai，2026-09-10
- [Grok Bot for Work](https://x.ai/bot/guides/grok-bot-for-work) — x.ai，2026-09-24
- [官方更新日志 Changelog](https://x.ai/changelog/bot) — x.ai
- [Grok University：免费课程与文章](https://learn.grok.com) — learn.grok.com
- [Grok Bot Best Practices（20 条官方实践建议）](https://learn.grok.com/learn/article/grok-bot-best-practices) — learn.grok.com
- [定价与方案](https://x.ai/pricing) — x.ai
- [X Subscription 定价文档](https://docs.x.ai/x-subscription/pricing) — docs.x.ai
- [官方账号 @bot](https://x.com/bot) — x.com
- [用户案例聚合 usinggrokbot.com](https://usinggrokbot.com/) — usinggrokbot.com
- [Hacker News 用户评价汇总](https://crewmark.ai/blog/grok-bot-reviews) — crewmark.ai
- [早期 beta 评测（安全与共享电脑）](https://www.eesel.ai/blog/grok-bot-review) — eesel.ai
- [定价与额度收紧评测（竞品方撰写）](https://codot.ai/blog/calendar-comparisons/grok-bot-review-october-2026-pricing-what-it-does-well-and-alternatives) — codot.ai
- [Latent Space：Grok Bot 1.0 深度访谈（Lauren Tan、Matt Palmer）](https://x.com/swyx/status/2128724609763877013) — x.com，2026-12-04
- [samwise：代码库园丁 Bot](https://x.com/poteto/status/2129302748898484386) — x.com，2026-12-05
- [Grok for Builders 开发者计划](https://grok.com/builders) — grok.com，2026-12-04
- [HN 讨论：托管 Agent 与 Grok Bot 稳定性](https://news.ycombinator.com/item?id=50058001) — news.ycombinator.com

## 更新记录

| 日期 | 内容 |
| --- | --- |
| 2026-12-14 | 补充 12-07 Page 留言修改与实时数据、1.10.2 主动消息规则与 routine 单次成本、1.11.1（12-11）Point and Chat、routine 保存前检查连接器、X 草稿发送前显示原文、Apple Watch；按官方 Grok Bot Best Practices 改写任务四要素和定岗四行（模板八加“禁止”行），并补上按 Bot 查看用量；新增 PR 合并队长开发案例、本周额度投诉与云端编码共用额度的用户说法（均标未核实）；复核定价文档（12-08 更新）。 |
| 2026-12-07 | 补充 1.4.0（11-30）事件触发 routine 与过滤条件、1.6.0（12-01）routine 自动暂停规则、1.7.0（12-03）routine 可用保存的登录并可自删、12-04 用自己手机号外呼；新增 samwise 代码库园丁 Bot 与 Latent Space 访谈两个开发案例、Grok for Builders 开发者计划；仓库监控模板改为事件触发优先。 |
| 2026-11-30 | 补充 1.3.0（11-24）Slack 交接、11-18 按工具设权限与 routine 掉线规则、11-26 用量提升约 11%（routine 最多 50%）、用训练数据换额度重置的取舍、一个多 Bot 团队案例和一则未经确认发帖的用户报告；新增官方 changelog 来源。同日稍后：按开发与科研场景增补提示词模板（编码交接、仓库/PR/CI 监控、文献调研、技术/安全情报简报），并略弱化推荐任务里的购物比价表述。 |
| 2026-11-29 | 首版：整理官方文档与指南、@bot 功能发布、X 中英文用户案例、HN 与第三方评测。 |
