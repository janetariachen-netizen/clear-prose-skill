# Write Clear｜写清楚

2026-12-08 加入 **Write 系列**，调用名由 `clear-prose` 统一为 `$write-clear`。历史测试记录保留测试时的名称。

## Write 系列｜写作三件套

| 调用名 | 中文名称 | 侧重点 | 来源书 |
| --- | --- | --- | --- |
| [`$write-clear`](https://github.com/janetariachen-netizen/clear-prose-skill) | 写清楚 | 读者理解、句子与篇章结构 | The Sense of Style |
| [`$write-voice`](https://github.com/janetariachen-netizen/zinsser-write-skill) | 写出自己 | 自然表达、个人声音与非虚构写作 | On Writing Well |
| [`$write-sell`](https://github.com/janetariachen-netizen/copyflow-skill) | 写出说服力 | 广告、销售文案与行动引导 | The Adweek Copywriting Handbook |

可分别调用；处理同一篇稿时，按实际问题选用，不要求三者全部运行。

把 Steven Pinker《The Sense of Style》中的读者视角、句法与篇章方法，转成能实际起草、改稿和辅导写作的 Agent Skill。以中文说明为主，适用于中英文非虚构写作。

**调用名：`$write-clear`**

它帮助你发现读者卡在哪里，再选择合适的改法：补必要背景、讲清抽象概念、减轻长句负担、维持话题与指代、校准逻辑关系，以及判断用法与标点。保留作者语气，也保留已经有效的原句。

## 三个直接可用的调用

```text
使用 $write-clear 修改下面这段文字，让第一次接触这个主题的人也能读懂。
保留事实、限定条件和我的语气，只给修改稿：
[粘贴原文]
```

```text
使用 $write-clear 检查这篇文章的结构和逻辑。
先指出最影响理解的三个问题，再给修改稿，并解释关键变化：
[粘贴文章]
```

```text
使用 $write-clear 根据这些材料起草一封给客户的英文邮件。
简洁自然，保留不确定性，不添加材料里没有的承诺：
[粘贴材料、收件人背景和写作目的]
```

也可以要求“只修语法”“保留原句节奏”“解释一个修改”“给我一个练习”。无需每次完整执行一套审稿流程。

## 安装

Codex 的本机个人技能目录安装示例：

```bash
git clone https://github.com/janetariachen-netizen/clear-prose-skill.git ~/.codex/skills/write-clear
```

目标目录已存在时，先查看现有内容，不要覆盖。安装后开启新对话，再用 `$write-clear` 调用。其他兼容 Agent Skills 的客户端，将仓库放入该客户端支持的技能目录，并保留目录名 `write-clear`。

使用本技能无需原 EPUB、额外程序依赖或付费 API。它提供指引，实际写作仍由调用它的模型完成。

## 内容

| 文件 | 用途 |
|---|---|
| [SKILL.md](SKILL.md) | 日常入口：任务选择、参考路由、修订与交付原则 |
| [读者与场景](references/reader-and-scene.md) | 经典风格、知识的诅咒、组块、功能固着、反馈与范文练习 |
| [句子设计](references/sentence-design.md) | 主干与层级、并列、嵌套、诱导路径、修饰和语态选择 |
| [篇章连贯](references/coherence.md) | 话题、要点、对象身份、命题关系、比较、否定与主题线 |
| [用法与标点](references/usage-and-punctuation.md) | 区分错误、语域、样式与偏好；保护精确含义 |
| [任务方式与中文迁移](references/writing-modes.md) | 起草、精修、诊断、辅导和不同场合的取舍 |
| [研究提要](docs/book-study.md) | 六章的论证怎样连接成一套写作判断 |
| [来源与方法](docs/method-and-provenance.md) | GitHub 方法比较、章节定位、研究覆盖与限制 |
| [验证记录](evals/results.md) | 独立实际写作测试、发现的问题与修订 |

## 设计边界

本技能没有固定句长上限、被动禁令、禁词总表或统一文章模板。中文迁移聚焦读者理解和信息组织，英文具体语法规则仍按英文判断。

它能改善表达，不证明事实为真，也不保证流量、转化或所有读者的理解效果。正文与47个 HTML 表格已审读和补漏；插图仅核查关键部分，完整覆盖说明见来源文件。

原书版权归权利人所有。本仓库不含原书、译本、原图或大段摘录；指引、例子和测试材料为原创。它不是作者或出版社的官方产品。MIT 许可仅覆盖本仓库原创材料，见 [LICENSE](LICENSE)。

English: A Chinese-first, bilingual writing skill inspired by *The Sense of Style*. It improves reader orientation, syntax, coherence, and editorial judgment while preserving meaning, uncertainty, and the writer's own voice.
