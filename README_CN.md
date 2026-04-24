# 阅读透镜 Skill (Reading Lens)

[![适用于 Claude Code](https://img.shields.io/badge/适用于-Claude%20Code-blueviolet?logo=anthropic)](https://claude.ai/claude-code)
[![适用于任何 LLM](https://img.shields.io/badge/同样适用于-任何%20LLM-green)](#方式二任何-ai-工具)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**从你的阅读划线中，生成一份九章深度阅读全景报告——透过你划的每一条线，看见真实的你。**

[English README](README.md) | 姊妹项目：[阅读分析师 Skill](https://github.com/Renee36/reading-analyst-skill)

---

## 阅读透镜 vs 阅读分析师

两个 Skill **互补而非替代**——搭配使用才是完整的阅读画像。

| | 阅读透镜（本仓库） | 阅读分析师 | 通用读书笔记 |
|--|------------------|-----------|------------|
| **输入** | 划线/笔记导出文件（.md） | 书单（Excel/CSV/书名列表） | 手动记录 |
| **分析对象** | 你真正关注了什么 | 你读了什么书 | 单本书内容 |
| **视角** | 显微镜——深入划线内容 | 鸟瞰——俯瞰书单全局 | 逐本 |
| **核心产出** | 暗线主题、动机解码、读者画像 | 品味画像、知识雷达、书单推荐 | 摘要/书评 |
| 跨书主题发现 | :white_check_mark: | :x: | :x: |
| 划线密度热力图 | :white_check_mark: | :x: | :x: |
| 基于划线的阅读演化 | :white_check_mark: | :white_check_mark: | :x: |
| 划线动机解码 | :white_check_mark: | :x: | :x: |
| 划线版读者画像 | :white_check_mark: | :x: | :x: |
| 30 维度知识雷达 | :x: | :white_check_mark: | :x: |
| 书单推荐 | :x: | :white_check_mark: | :x: |
| 离线 / 本地运行 | :white_check_mark: | :white_check_mark: | 视情况 |

## 核心能力

- **跨书主题图谱** —— 发现你在几十本书中不自觉追踪的 5-8 条"暗线"
- **基于划线的知识评估** —— 不按"读过几本"评分，而是按"划线有多深"——更严格、更诚实
- **划线演化脉络** —— 追踪划线模式如何随年份迁移（如：自助 → 脑科学 → 经典）
- **读者画像** —— 从划线选择中提炼你的思维特征和人生关注（如 `先证明再执行` `系统化思考` `实验精神`）
- **有趣的洞察** —— 发现隐藏行为：沉浸日、书籍回访、划线 vs 书评的分离
- **开创价值** —— 揭示你的划线在哪些跨领域交叉点上聚合出独特价值

## 报告内容：九章概览

| 章节 | 标题 | 核心问题 |
|------|------|---------|
| 1 | 划线总览 | 你投入了多少？ |
| 2 | 划线品类分布 | 你的注意力真正投向了哪里？ |
| 3 | 划线密度 Top 20 | 你最"用力"读的是哪些书？ |
| 4 | 跨书主题图谱 | 所有划线背后有哪些暗线？ |
| 5 | 划线演化脉络 | 你的关注焦点这些年如何迁移？ |
| 6 | 读者画像 | 划线揭示了一个什么样的你？ |
| 7 | 划线版知识网络 | 按划线深度看，你的强项和空白在哪？ |
| 8 | 有趣的洞察 | 数据里藏着什么惊人的模式？ |
| 9 | 开创价值 | 你的阅读能创造什么独特价值？ |

## 输入要求

### 数据格式

微信读书导出的 `.md` 文件（通常由 Obsidian 插件导出），每本书一个文件，包含：

```
---
YAML frontmatter（书名、作者、noteCount、readingDate、finishedDate、progress、readingTime……）
---
# 高亮划线
  ### 章节标题
    > 📌 划线原文
    > ⏱ 时间戳

# 读书笔记
  ### 章节标题
    > 📌 原文
    - 💭 读者批注
    - ⏱ 时间戳

# 本书评论
  ## 书评 No.1
    读者书评内容
```

### 各数据元素的作用

| 数据元素 | 用途 |
|---------|------|
| `📌` 划线内容 | **核心**——所有分析基于此 |
| `⏱` 时间戳 | 阅读节奏、沉浸日、回访行为识别 |
| `💭` 批注 | 动机分析、思维风格判断 |
| 书评内容 | 行动验证、实践模式识别 |
| 章节标题 | 注意力分布热力图 |
| frontmatter 元数据 | 阅读时长、日期、进度 |

### 兼容性

虽然为微信读书导出设计，但本 Skill 适用于**任何使用类似 Markdown 结构的划线导出**（Kindle 导出、Readwise 等）——只要划线有统一的标记符号。

## 快速开始

### 方式一：Claude Code（推荐）

**第 1 步**：创建 skill 目录
```bash
mkdir -p ~/.claude/skills/reading-lens
```

**第 2 步**：下载 skill 文件
```bash
# 中文版
curl -o ~/.claude/skills/reading-lens/skill.md \
  https://raw.githubusercontent.com/Renee36/reading-lens-skill/main/skill_cn.md
```

或英文版：
```bash
curl -o ~/.claude/skills/reading-lens/skill.md \
  https://raw.githubusercontent.com/Renee36/reading-lens-skill/main/skill.md
```

**第 3 步**：使用！
```
# 在 Claude Code 中，指向你的划线导出目录：
"这是我的微信读书划线数据，在 ~/exports/ 目录下，请帮我生成阅读透镜报告"
```

当你提供划线数据并要求分析时，skill 会自动触发。

### 方式二：任何 AI 工具

这个 skill 适用于**任何 AI 助手** —— Claude.ai、ChatGPT、Gemini 或其他 LLM：

1. 打开 [`skill_cn.md`](skill_cn.md)（或英文版 [`skill.md`](skill.md)）
2. 复制全部内容
3. 粘贴到你的 AI 对话中
4. 然后提供你的划线数据，要求生成分析报告

> **提示**：数据量大时，建议先提供划线统计概要，再分批提供高划线书目的内容。

## 示例输出

查看 [examples/sample-report.md](examples/sample-report.md)，其中展示了真实报告的 4 个核心章节片段：
- 第一章：划线总览（年度走势图）
- 第四章：跨书暗线（2 条示例暗线）
- 第六章：读者画像
- 第八章：有趣的洞察

## 语言版本

- **中文版 Skill**：[`skill_cn.md`](skill_cn.md)
- **英文版 Skill**：[`skill.md`](skill.md)
- **英文 README**：[`README.md`](README.md)

## 相关项目

- **[阅读分析师 Skill](https://github.com/Renee36/reading-analyst-skill)** —— 姊妹 Skill，从书单（你读了什么）进行分析。阅读分析师给你鸟瞰视角，阅读透镜给你深度洞察。

## 许可证

[MIT](LICENSE) —— 自由使用、修改、分享。
