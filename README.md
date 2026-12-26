# 电磁学论文撰写

从组会汇报、公式和实验数据开始，把已经完成的电磁学研究写成一篇可以和导师、合作者讨论的论文初稿。

`$write-electromagnetics-paper` 是面向 Codex 的中文写作 Skill，支持中文、英文和中英对照稿。适用于电磁散射、电波传播、电磁建模、计算电磁学算法和场分布分析。写作经验主要来自方法类论文，当前为 **v0.1.0 试用版**。

[看一次从材料到框架的示例](examples/first-response.md) · [查看八项写作取舍](skills/write-electromagnetics-paper/references/revisions.md) · [更新记录](CHANGELOG.md)

## 安装

在 Codex 对话框中发送下面一行。

```text
$skill-installer install https://github.com/hanamai0930/write-electromagnetics-paper/tree/main/skills/write-electromagnetics-paper
```

也可以[下载仓库 ZIP](https://github.com/hanamai0930/write-electromagnetics-paper/archive/refs/heads/main.zip)，取出 [skills/write-electromagnetics-paper](skills/write-electromagnetics-paper) 整个文件夹，放到用户主目录的 `.agents/skills/` 下。确认安装后的路径为 `~/.agents/skills/write-electromagnetics-paper/SKILL.md`。两种方式任选其一。若列表还没刷新，可重启 Codex。详见 [OpenAI 的 Skill 使用说明](https://developers.openai.com/codex/skills/)。

## 第一次使用

在 Codex 中打开研究目录，把下面的路径换成自己的。还没有题名或提纲也可以开始。

```text
请用 $write-electromagnetics-paper 读一下 ./研究材料，帮我写一篇论文。
```

只给目录时，AI 会先梳理哪些工作应当合讲、哪些有独立的结果，再推荐写哪一篇。每个方案说明要回答什么问题、依据在哪里、适合长文还是短文，以及先讲什么、后讲什么。只有一条主线时，直接给出建议和简要框架，等你确认范围。

如果已知道想写什么，可以直接说明希望怎样合作。

### 分阶段讨论

```text
请用 $write-electromagnetics-paper 根据 ./研究材料 写一篇中文短文。
我想讲室内传播模型在不同墙体材料下的误差。一步一步来，先给我框架。
```

| 阶段 | 这一轮会拿到什么 |
| --- | --- |
| 框架 | 每部分用一两句说明具体内容、先后关系和重点 |
| 完整底稿 | 连贯的论述、必要推导和结果分析，先把理由讲清 |
| 瘦身与重构 | 调整章节和段落，压缩重复内容，保留影响判断的条件与反例 |
| 精修合稿 | 从头通读，核对术语、公式、引文、图表及结论，合成一稿 |

每阶段交一版文档，确认后继续。起草后，AI 会换到第一次接触这项工作的电磁学同行的视角，检查读者到此处能否理解下一步，再把发现的问题改回稿件。

### 直接交稿

```text
请用 $write-electromagnetics-paper 阅读 ./研究材料。
从现有证据最完整的一项工作开始，方向由你选。只交一份中文 Markdown 初稿。
```

### 只审一段

```text
请用 $write-electromagnetics-paper 读引言和原理章的开头。
指出读者从哪句话开始跟不上、缺了什么依据、应当怎样改。只提意见，保留原文。
```

## 准备哪些材料

可提供研究笔记、组会汇报、方法推导、数据表、图及图注、参考文献、旧稿和修改意见。若有调试数据、作废版本、沿用的团队成果或停留在计划中的工作，简单注明区别会有帮助。

作者负责研究工作和结论的最终确认。使用初稿前，尤其要核对数据来源、引文原文、公式约定和贡献归属。仓库中的示例为虚构材料，不能作为科研证据引用。

## 反馈与许可

欢迎在 [Issues](https://github.com/hanamai0930/write-electromagnetics-paper/issues) 描述使用中的阅读困难、修改建议和改后效果。请用去除身份信息的短例，避免贴出未公开稿件、原始数据或私人批注。

[MIT License](LICENSE) · [写作指引](skills/write-electromagnetics-paper/SKILL.md)
