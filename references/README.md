# references/ — 参考文件索引

> 按需加载，不要全量读。文件按主题分子目录存放，SKILL.md 主流程中已标注各文件的加载时机。

| 子目录 | 主题 | 文件数 |
|--------|------|--------|
| [core/](core/) | 核心协议与模板 | 5 |
| [core/commands/](core/commands/) | 命令详解（SKILL 只留速查表，执行前按需加载） | 8 |
| [core/features/](core/features/) | 追踪档与发布闸门细则（SKILL 只留词表与命令主干） | 3 |
| [outline/](outline/) | 大纲与剧情设计 | 8 |
| [structure/](structure/) | 故事结构理论 | 5 |
| [hook/](hook/) | 钩子与期待感 | 3 |
| [opening/](opening/) | 开篇与上架物料 | 4 |
| [genre/](genre/) | 题材框架 | 3 |
| [character/](character/) | 角色设计 | 4 |
| [style/](style/) | 风格与写法 | 8 |
| [quality/](quality/) | 质量与去 AI | 7 |
| [notes/](notes/) | 作者经验与心态 | 2 |
| [integrations/](integrations/) | 语雀集成（可选） | 1 |

---

## P0 — 写章节时必读

### core/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [changes-protocol.md](core/changes-protocol.md) | 写/续写章节时 | CHANGES 格式、**初版质量门（写前锚定+写后五查）**、写作技巧速查、字数节奏、开头结尾类型 |
| [anti-ai-gates.md](quality/anti-ai-gates.md) | 写/续写章节后门禁阶段 | 6 Gate 门禁细则、质量维度、7 种 AI 模式检测、高压区 1-7（含揭晓体/结构性重写）、结构指纹·讲解章（对话驱动章的高危结构与章法改造）、快速自检口诀（含跨文本证伪，谨慎采信）、旧「禁用词」概念说明 |

### core/commands/

**执行这几条命令之前**才读，不是写章节时的必读项。SKILL.md「命令列表」只剩一行速查表，完整流程、参数、产物与判据都在这里。

| 文件 | 何时加载 | 内容 |
|------|----------|------|
| [init.md](core/commands/init.md) | 新建小说 / 切换小说 / 状态 | 8 问顺序、配置确认、目录创建、书名查重、简介生成 |
| [outline.md](core/commands/outline.md) | 写大纲 / 查大纲 | 三步大纲（全书→卷→细纲）、蓝图出场清单、细纲表列 |
| [writing.md](core/commands/writing.md) | 写章节 / 续写 / 回溯 | 阶段骨架（准备、写作与 CHANGES）、门禁清单、阶段三/四指针、上下文与回改纪律 |
| [writing-gates.md](core/commands/writing-gates.md) | 阶段三（写章节流程内） | 12 门禁逐条判据、顺序铁律、收尾与交付前检查、报告格式、验收分级 |
| [writing-publish.md](core/commands/writing-publish.md) | 阶段四（写章节流程内） | 落地、双写对账、全书体检、CHANGES 回写、冲突检测、摘要更新 |
| [settings.md](core/commands/settings.md) | 更新设定 / 补充设定 / 查设定 / 查冲突 | 改哪几份档案、冲突怎么判 |
| [other.md](core/commands/other.md) | 更新图 | Mermaid 关系图类型与生成规则 |
| [deconstruct.md](core/commands/deconstruct.md) | 拆书 | 长篇三段式：分批笔记 → 归并笔记 → 最终档案；短篇整篇一次成档（人物动力学 / 情绪曲线）；角色 / 情节结构 / 文风 + 可迁移设计蓝图；按需出仿写指南（七块） |

## P1 — 大纲相关


### core/features/

| 文件 | 覆盖的命令 / 阶段 | 内容 |
|------|------------------|------|
| [tracking.md](core/features/tracking.md) | 写章节后 | 爽点/钩子/情绪/冲突/群像/伏笔/等级/完本八节细则 |
| [publish-gate.md](core/features/publish-gate.md) | 发布闸门 | 退出码、指纹、AI 声明、状态欠账、批量连发、收尾清理 |
| [manual-revisions.md](core/features/manual-revisions.md) | 记改稿 / 改稿经验 / 精修 | 手改记录格式、改稿经验归并口径、精修流程与边界 |
### outline/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [outline-arrangement.md](outline/outline-arrangement.md) | 写大纲/写章节前 | 五步大纲法、剧情质量控制、升级感、节点设计、矛盾设计、故事卡系统 |
| [outline-arrangement-2.md](outline/outline-arrangement-2.md) | 进阶设计时 | 反派视角/题材循环/困境循环/黄金五章/核心梗三分/三步两线/升级文技法（断期待诊断已并入 writing-craft.md） |
| [outline-arrangement-3.md](outline/outline-arrangement-3.md) | 工程化设计时 | 桥段节奏/多线写长/卖点需求/开篇切入点/创作辅助方法论 |
| [expectation-techniques.md](outline/expectation-techniques.md) | 写大纲/写章节前 | 期待感设计、铺垫/爽点/多线期待、信息差、情绪模型 |
| [advanced-plot-techniques.md](outline/advanced-plot-techniques.md) | 深入设计剧情时 | 小纲四步法、高潮逆推、情绪拉扯、金手指、双线法则 |
| [micro-innovation.md](outline/micro-innovation.md) | 差异化设计时 | 题材微创新方法 |
| [reversal-toolkit.md](outline/reversal-toolkit.md) | 设计反转时 | 反转类型、时机、误导底层路径 |
| [emotional-arc-design.md](outline/emotional-arc-design.md) | 情绪追踪/设计高潮时 | 情绪弧线模板（6种）+ 期待感管理 + 情绪调动 + 题材赛道策略 |

## P1.5 — 钩子与期待（写章节/设计剧情时）

### hook/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [hook-techniques.md](hook/hook-techniques.md) | 写章节时 | 章尾钩子13式+章首钩子7式+实战模板+段落级钩子+悬念编排+钩子禁忌 |
| [hook-techniques-2.md](hook/hook-techniques-2.md) | 期待感设计时 | 期待感模型/心理操控/反预判/高潮/情绪波浪/以退为进（断期待已并入 writing-craft.md） |
| [hook-techniques-3.md](hook/hook-techniques-3.md) | 进阶钩子时 | 上瘾模型/狗哨理论/看点爽点/金手指替换/飞卢风向（三翻四震/钩子链已并入 writing-craft / expectation-techniques） |

## P2 — 开头与上架物料

### opening/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [opening-design.md](opening/opening-design.md) | 开头章节/查大纲前 | 黄金一章法则、六大标准、开头模板、诊断方法 |
| [genre-opening-database.md](opening/genre-opening-database.md) | 新书开头时 | 8 大题材开头模板、真实范例、决策树、起名法 |
| [book-name-vetting.md](opening/book-name-vetting.md) | 番茄上线前 / 新书起名、改书名时 | 书名造名与查重：造名六式+查重方法+判据+改名准则+实弹记录 |
| [description-tags.md](opening/description-tags.md) | 写简介/上架时 | 简介正文写法（钩子句 / 高光看点 / 悬念结尾 / 三候选多角度）+ 番茄 Tag 生成策略：阅读标签规则+四类选项列表+选 tag 决策准则+实战示例 |

## P3 — 题材与结构（按需加载）

### genre/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [genre-frameworks-unified.md](genre/genre-frameworks-unified.md) | 确定题材时 | 题材框架一~十三（追妻/重生/婚恋/世情/仙侠/死人/高武/霸总/同人/脑洞/凡人流/历史/文娱）+通用选择原则 |
| [genre-frameworks-unified-2.md](genre/genre-frameworks-unified-2.md) | 题材深化时 | 核心梗解析与运用、事业线/爱情线设计 |
| [genre-frameworks-unified-3.md](genre/genre-frameworks-unified-3.md) | 扩展题材时 | 规则怪谈/长生流/西幻/新媒体/搞笑/四合院/飞卢/刺猬猫/各题材进阶补充 |

### structure/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [story-structure.md](structure/story-structure.md) | 写大纲/结构设计时 | 核心理论：大纲设计/循环写法/并列式/节奏控制/结构体系/情绪驱动/爽点/双线/分镜 |
| [story-structure-2.md](structure/story-structure-2.md) | 剧情推进设计时 | 剧情过渡与衔接/拉长剧情/换地图/长线节奏/矛盾设计与动机链 |
| [story-structure-3.md](structure/story-structure-3.md) | 章节结构设计时 | 八节点故事结构+实用技巧（五重驱动/嵌套结构/真相逆推/细纲实务） |
| [story-structure-4.md](structure/story-structure-4.md) | 经验参考（上） | 逆天邪神拆解/三幕五幕六幕/主线类型/冲突结构/拆书法（卖报笔记已并入 maibao-live-notes.md） |
| [story-structure-5.md](structure/story-structure-5.md) | 经验参考（下） | 强主线弱主线/故事本质论/核心梗/阵营手牌/矛盾理论/悬念与冲突 + **换地图方法论权威版**（宅猪三法/蜜汁姬进化论） |

## P4 — 角色设计（按需加载）

### character/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [character-design.md](character/character-design.md) | 设定/更新角色时 | 人物设计核心：主角卡/配角卡/反派层级/人物关系/动机链/人设/性格体系/配角功能 |
| [character-design-2.md](character/character-design-2.md) | 角色成长设计时 | 主角调子/反派分量/人推事件/感情流/男频女频/主角逼格/群像 |
| [character-design-3.md](character/character-design-3.md) | 经验参考（上） | 九维人设/以梗塑造/情绪调动/金手指与人设/万订大师课/实操方法（卖报笔记已并入 maibao-live-notes.md） |
| [character-design-4.md](character/character-design-4.md) | 经验参考（下） | 男频恋爱文攻略/装逼打脸/移情与标签/高级爽点模板 |

## P5 — 风格与润色（按需加载）

### style/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [style-modules.md](style/style-modules.md) | 写章节时可参考 | 8 大题材风格模块：幽默/悬疑/言情/推理/恐怖/奇幻玄幻/现实世情/升级流爽文 |
| [style-modules-2.md](style/style-modules-2.md) | 代入感/爽点设计时 | 代入感构建/事业爱情线/人设塑造/装逼/开局基点/爽点释放/毒点/救赎/边界感（断期待已并入 writing-craft.md） |
| [style-modules-3.md](style/style-modules-3.md) | 场景风格设计时 | 轻小说/沙雕/赛博朋克/盘点文/模拟文/直播流/网站差异/打斗智斗 |
| [style-modules-4.md](style/style-modules-4.md) | 写作技法参考时 | 镜头式写作/基础技巧/舞台搭建/基本功/打脸节奏/战斗描写/文笔 |
| [style-modules-5.md](style/style-modules-5.md) | 经验参考（上） | 新媒体文/商业写作/书名（**格式大全权威版**）/留存/情绪技法/脑洞/蜻蜓直播（卖报笔记已并入 maibao-live-notes.md） |
| [style-modules-6.md](style/style-modules-6.md) | 经验参考（下） | 黄金三章/市场定位/题材本质/期待感/文笔解析/新人全流程/梗收集 |
| [dialogue-mastery.md](style/dialogue-mastery.md) | 对话场景写作时 | 对话节奏、潜台词、信息控制、对话模式数据库 |
| [writing-craft.md](style/writing-craft.md) | 按需偶读 | 写作心法、补充技巧、题材策略、长篇结构管理、毒点清单、断期待（权威版）、三翻四震、心态 |

### quality/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [quality-checklist.md](quality/quality-checklist.md) | 完本/阶段性检查时 | 质量检查清单、毒点排查、常见问题速查 |
| [anti-water-checklist.md](quality/anti-water-checklist.md) | 写/续写章节后、交付前、卷末/完本体检 | 低质水文六查：书名排版、篇幅文风、对话描写、场景概述、人物因果、承接收束（长篇/短篇通用） |
| [hard-defects-checklist.md](quality/hard-defects-checklist.md) | 写/续写章节后自检、交付前、投稿/上架/发布前 | 投稿前文字硬伤八查：错别字、病句、指代、章首、章尾、内容干瘪、详略、节奏（所有品类、长篇/短篇通用） |
| [style-layout-checklist.md](quality/style-layout-checklist.md) | 写/续写章节后自检、交付前、投稿/上架/发布前 | 文风与排版自查：描写用力过猛、句式过度工整、短对话堆砌、标点滥用、段落排版混乱（所有品类、长篇/短篇通用） |
| [repetition-density-checklist.md](quality/repetition-density-checklist.md) | 写/续写章节后自检、交付前、投稿/上架/发布前 | 表达重复与信息密度自查：每章新进展、语言具体化、细节三问筛选、叙事手法多样（所有品类、长篇/短篇通用） |
| [anti-ai-gates.md](quality/anti-ai-gates.md) | 写/续写章节后门禁阶段 | 6 Gate 门禁细则、AI 模式检测、高压区（见 P0 详述） |
| [anti-ai-polish.md](quality/anti-ai-polish.md) | 门禁打回/润色/重写时 | 去 AI 三遍法、补充技法、全套改写范例 |

## P6 — 作者经验与心态（放松时读）

### notes/

| 文件 | 加载时机 | 内容 |
|------|----------|------|
| [maibao-live-notes.md](notes/maibao-live-notes.md) | 按需加载 | 卖报小郎君直播笔记合并归档：人物塑造/题材解析/黄金开篇/节奏与高潮/悬念与伏笔/创作实务（2026-10-11 由 6 文件合并） |
| [writer-psychology.md](notes/writer-psychology.md) | 卡文/低谷时可参考 | 写作心理建设、职业规划、码字习惯（卖报笔记已并入 maibao-live-notes.md） |

---

## 技能自有参考文件

### core/ · integrations/

| 文件 | 内容 | 加载时机 |
|------|------|----------|
| [setup-templates.md](core/setup-templates.md) | 所有设定文档模板（角色/物品/地点/势力/时间线/伏笔/爽点/钩子/情绪曲线/章节摘要/等级体系/对话记录/变更日志/大纲） | 创建设定时按需加载 |
| [state-snapshot.md](core/state-snapshot.md) | 状态快照格式说明 | 写章节时生成/更新快照用 |
| [new-novel-flow.md](core/new-novel-flow.md) | 首次建书时 | 新建小说 14 步问答、存储方式与目录、大纲先行、书名查重 |
| [complete-summary-template.md](core/complete-summary-template.md) | 完本时 | 完本总结模板与各节统计口径（数字从 book-report / 快照 / 账本取） |
| [yuque-integration.md](integrations/yuque-integration.md) | **语雀集成手册（可选）**：建库分组/API 速查/上传挂载/changes 归档/audit/sync/全踩坑记录 | 仅 save_location=yuque/both（或 backup.mode=yuque_history）时加载；**纯本地模式不读** |
