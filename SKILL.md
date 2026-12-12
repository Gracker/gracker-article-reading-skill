---
name: gracker-article-reading
description: "Gracker 文章阅读工作流：抓取中英文文章/X Article，英文先全文中译，生成 Obsidian 学习笔记、Gracker 信息图（GPT Image 2，按内容决定张数）、约 800 字可发布社交文案（共鸣+去 AI 质检）。也覆盖「只出图」与「N 条语录/一小标题一图/全文不裁切」。触发词：文章阅读、总结这篇文章、读这篇文章、X 文章总结、英文文章翻译总结、Gracker 文章阅读、文章出图、语录信息图。"
---

# Gracker 文章阅读

把一篇文章变成可复用、可发布、可追溯的产出包，流程对齐 `gracker-video-learning` / `gracker-english-learning`：

**source → 中译（英文）→ 学习笔记 → 图结构/copy/prompt → GPT Image 2 成图 → 社交文案质检 → Obsidian 落盘 → Telegram 交付**

## 用户发来的文章

用户发给的每一篇文章，默认都要在 vault `文章阅读/<date>-<slug>/` 留存，并配上中英对照：原文全文、英文源的全文中译、原图放回对应位置。这是配套，不是用摘要代替译文。

聊天总结不卡字数，说人话，不压成僵硬提纲。800/1000 字只用于小红书成稿。

以后做合集或 review，先读这份本地包。原文、译文、总结和原图都在，就不要重新抓取。只有文件缺失、完整度不是 full、或用户明确要求刷新时才再抓。

当前安装副本的面向人文件名是 `<Title>.md`、`<Title>-中文翻译.md`、`<Title>-总结.md`。本仓库正文仍有旧的 `原始材料.md` / `中文翻译.md` 写法，以安装副本为准，不要为了这条规则整文件覆盖。

## 运行模式

| 用户意图 | 模式 | 必交付 | 可跳过 |
|----------|------|--------|--------|
| 总结/阅读/社交文案 | **full**（默认） | 原文、笔记、图、社交总结、index | — |
| 只要图 / 生成对应图片 / 一小标题一图 | **image-only** | 原文、gracker-process、全部 PNG、index | 中文源可省中译；学习笔记、社交总结 |
| N 条必须完整上图、不要裁切 | **full-text cards** | 见「Full-text cards」硬规则 | 不得摘要合并条目 |

image-only 仍要完整 `原始材料.md` + process 五件套 + MEDIA 原图；不要为“只要图”跳过 source 落盘。

## 路由与依赖

加载时用分类路径，避免裸名冲突：

| 需要 | Skill |
|------|--------|
| 图 | `gracker/gracker-diagrams`（Gracker 信息图 style C；默认 GPT Image 2） |
| 社交共鸣/去 AI | `gracker/gracker-resonance-writing` |
| 长文/禁用词/质检参考 | `gracker/gracker-writing`（转述别人发言时加读 `references/reporting.md`） |
| X/Twitter | `opencli-web` 优先：`opencli twitter article "<url>"`；备选 `x-tweet-fetcher` |
| 网页 | `opencli-web`：`opencli web read --url ...` |
| Vault | `obsidian-hermes` + vault `AGENTS.md` |

`gracker-article-reading-output` 已并入本 skill。加载到旧名时仍执行本流程，不要维护第二套文章产出包。

## Vault 路径

```text
/Users/gracker/Library/Mobile Documents/iCloud~md~obsidian/Documents/Obsidian/文章阅读/<YYYY-MM-DD>-<slug>/
├── index.md
├── 原始材料.md
├── 中文翻译.md          # 仅英文源
├── 学习笔记.md          # full 模式
├── 社交总结.md          # full 模式
├── gracker信息图-01.png
└── gracker-process/
    ├── source.md
    ├── analysis.md
    ├── structured-content.md
    ├── copy.md
    └── prompts/infographic-0N.md
```

规则：

- 日期用本机 `date +%Y-%m-%d`，禁止猜日期。
- `<slug>` 来自标题短横线英文/拼音；冲突则 `-2`、`-3`，不覆盖。
- **严禁 Hermes `write_file`/`patch` 写 iCloud vault**。一律 `terminal` + `python3` + `pathlib` + 绝对路径。
- 正式产物在 vault；`~/.hermes` 只放临时缓存/脚本。

## 工作流

### 1. 抓取原文

- 不根据标题空编。
- X Article：`opencli twitter article "<url>" -f json`
- 普通 URL：opencli web read；失败再降级并说明。
- 用户粘贴正文：原样保存，标注 `source_type: user-provided-text`。
- **粘贴截断优先自补全文**：若粘贴在「以下是我们收集到的 N 条…」或半句处断开，且有标题/出处线索，先用 `opencli duckduckgo search` + `opencli web read` 拉完整转载；补全后标注 `source_type: user-paste+web-complete` 与 URL。只有搜不到完整版时才暂停请用户补文。
- 明显截断且无法自补：先落已有片段，暂停终稿与成图（image-only 同理）。

完成标准：`原始材料.md` 含标题、作者/出处、URL（若有）、日期、完整原文；若宣称 N 条语录，编号连续覆盖 1..N。

### 2. 英文 → 中文翻译

源语言为英文时必须生成 `中文翻译.md`（full 模式）。中文源跳过，在 `index.md` 注明。

### 3. 学习笔记（full 模式）

写 `学习笔记.md`：一句话判断、主线、核心观点、事实/解释/建议/预测分开、边界与下一步。禁止编造。

### 4. 决定图数量并做 Gracker 图

默认 **Gracker 信息图 + GPT Image 2**（`image_generate`，`aspect_ratio=portrait`）。禁止 HTML/SVG/截图冒充终图。

**张数决策（写进 `gracker-process/analysis.md`）：**

| 内容形状 | 默认张数 |
|----------|----------|
| 原文有官方章节 / 小标题 / 时间轴 | **= 章节数**（过薄钩子可并入下一章，不发明额外章） |
| 无官方章节，但有明确主题转折 | 按转折切，一章一图 |
| 用户说「只要一张图 / 单页」 | 1 |
| 用户说「一个小标题一个图片」 | **= 小标题数** |
| N 条编号语录 +「完整不要裁切」 | **按小标题/自然分组拆图**；禁止压成 1–2 张摘要海报 |
| 强对比 / 用户明确要小红书双图 | 2（XHS） |
| 用户指定张数 | 听用户 |

默认不是「模块少就压成 1 张」。长文先按章节分页，把该章讲细。

转述作者、被访者或第三方发言时，锁定 `copy.md` 前执行 `references/social-and-copy.md`。

#### Full-text cards

用户要求「所有 N 条都要出现、字数完整不要裁切」时，覆盖默认“筛选压缩”习惯。清单见 `references/full-text-section-cards.md`。

1. 代码校验编号 `== list(range(1, N+1))`，缺号不得开画。
2. 按小标题一节一图；prompt **逐字**贴该节全部条目。
3. 禁止摘要、合并、省略号截断；可双栏/略小字号。
4. `copy.md` = 原文全句，不是改写短标签。
5. `vision_analyze` 至少抽检最密 2–3 页（编号齐全 + 句尾完整）；该页最多重试 1 次。
6. 单张 `image_generate` 瞬时网络/SSL 失败：立即重试该张 1 次，不整批作废。

强制中间文件：`source.md`、`analysis.md`、`structured-content.md`、`copy.md`、`prompts/infographic-0N.md`。

渲染后：PNG → `gracker信息图-0N.png`；`stat` 非空；Telegram `MEDIA:` 原图按 01..N 连续发送。

### 5. 社交总结（full 模式，约 800 字）

可直接发布；开头三句内给判断；标明阅读边界；共鸣 + 去 AI 质检。image-only 不强制。

转述别人发言时，先执行 `references/social-and-copy.md`，并加载 `gracker/gracker-writing` 的报道与问答。从原文的一问一答或带说话人的判断写起，不要把分析提纲写进发布稿。

Gracker Writing gate 必须执行：

- 禁结构性元叙述：`首先`、`其次`、`最后`、`接下来我将`、`下面我们来看` 等。
- 禁否定纠正句式：`不是`、`而是`、`不只是`、`并非`、`与其说`、`不在于` 等；不要写成「先否定 A，再给 B」的结构，直接陈述 B。
- 禁泛评价开头：`最值得看`、`值得一看`、`最重要的是`、`核心在于`、`值得注意的是`。
- 不编造一手经历、数据、用户反馈。
- 结尾不要强塞「今天可以带走一个问题/动作」；只有内容自然需要、且用户未要求删除时才保留。

发布稿落盘前必须做一次字符串检查，正文零命中：`不是`、`而是`、`不只是`、`并非`、`与其说`、`不在于`、`首先`、`其次`、`最后`、`值得注意的是`、`核心在于`、`最值得看`、`值得一看`、`最重要的是`。命中则改写后重检，并把检查结果写入 `社交总结.md` 自检。

### 6. index 与交付

- full：回执 → MEDIA 图 → 社交正文
- image-only：回执（标题、目录、图张数/小标题对照）→ MEDIA 图

## 常见陷阱

1. 只摘要不翻译英文全文。
2. 固定只出 1 张图，把多章/九类/N 条挤成海报。除非用户明确只要一张图。
3. 要求「完整不要裁切」时仍摘要或 `…` 截断。
4. 粘贴半截就停工，不先 opencli 自补全文。
5. 跳过 copy.md 直接塞 analysis 进 prompt。
6. 社交稿目录复述或焦虑营销。
7. 把分析提纲写进发布稿，或把提问者的指控写成回答。
8. 用 `write_file` 写 iCloud vault。
9. 成图用本地 HTML 冒充 GPT Image 2。
10. 多图只抽检第 1 张，密页漏检。
11. image-only 仍刷完整社交总结。

## 相关文件

- `references/full-text-section-cards.md`
- `references/social-and-copy.md`

## 验证清单

- [ ] 原文完整；N 条时编号连续 1..N
- [ ] 英文源中译（full）；中文源可跳过
- [ ] full：学习笔记 + ~800 字社交总结质检；转述别人发言时已过 social-and-copy
- [ ] analysis 写明张数理由与模式
- [ ] process 齐全；N 图 N prompt
- [ ] PNG 非空；密页 vision 抽检通过
- [ ] 落在 `文章阅读/<date>-<slug>/`
- [ ] Telegram：回执 + MEDIA 原图（+ full 社交正文）
