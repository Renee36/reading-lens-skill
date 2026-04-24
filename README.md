# Reading Lens Skill

[![Works with Claude Code](https://img.shields.io/badge/Works%20with-Claude%20Code-blueviolet?logo=anthropic)](https://claude.ai/claude-code)
[![Works with Any LLM](https://img.shields.io/badge/Also%20works%20with-Any%20LLM-green)](#method-2-any-ai-tool)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Turn your reading highlights into a 9-chapter personal reading portrait — see who you really are through the lines you underlined.**

[中文版 README](README_CN.md) | Companion project: [Reading Analyst Skill](https://github.com/Renee36/reading-analyst-skill)

---

## Reading Lens vs Reading Analyst

These two skills are **complementary, not overlapping** — use both for the complete picture.

| | Reading Lens (this repo) | Reading Analyst | Generic Book Notes |
|--|--------------------------|----------------|-------------------|
| **Input** | Highlight/annotation exports (.md) | Book list (Excel/CSV/titles) | Manual notes |
| **Analyzes** | What you actually paid attention to | What books you read | Single book summaries |
| **Perspective** | Microscope — deep into highlight content | Bird's eye — across your book list | Per-book |
| **Core output** | Hidden themes, motivation decoding, reader portrait | Taste profile, knowledge radar, recommendations | Summary/review |
| Cross-book theme discovery | :white_check_mark: | :x: | :x: |
| Highlight density heatmaps | :white_check_mark: | :x: | :x: |
| Reading evolution by highlight patterns | :white_check_mark: | :white_check_mark: | :x: |
| Motivation decoding (why you underlined) | :white_check_mark: | :x: | :x: |
| Reader portrait from highlights | :white_check_mark: | :x: | :x: |
| 30-dimension knowledge radar | :x: | :white_check_mark: | :x: |
| Book recommendations | :x: | :white_check_mark: | :x: |
| Works offline / local | :white_check_mark: | :white_check_mark: | Varies |

## Features

- **Cross-Book Theme Map** — Discovers 5-8 hidden "threads" you've been tracking across dozens of books without realizing it
- **Highlight-Based Knowledge Assessment** — Rates your knowledge not by "books read" but by "how deeply you highlighted" — a stricter, more honest evaluation
- **Reading Evolution by Highlights** — Traces how your highlight patterns shifted over the years (e.g., from self-help → neuroscience → classics)
- **Reader Portrait** — Distills your thinking style and life concerns from highlight choices (e.g., `proof-before-action` `systems thinker` `experiment mindset`)
- **Fascinating Insights** — Surfaces hidden behaviors: immersion days, book-revisiting habits, highlight-vs-review divergence
- **Creative Value** — Reveals unique cross-domain intersections where your highlights converge

## What You Get: The 9-Chapter Report

| Chapter | Title | Core Question |
|---------|-------|--------------|
| 1 | Highlight Overview | How much did you invest? |
| 2 | Category Distribution by Highlights | Where did your attention really go? |
| 3 | Highlight Density Top 20 | Which books did you read most intensely? |
| 4 | Cross-Book Theme Map | What hidden threads run through all your reading? |
| 5 | Reading Evolution | How did your highlight focus shift over the years? |
| 6 | Reader Portrait | What kind of person does your highlighting reveal? |
| 7 | Knowledge Network (highlight-based) | Where are you strong vs. blank — by highlight depth? |
| 8 | Fascinating Insights | What surprising patterns are hiding in your data? |
| 9 | Creative Value | What unique value can your reading create? |

## Input Requirements

### Data Format

WeChat Reading (微信读书) export `.md` files — typically exported via Obsidian plugin. Each book is one `.md` file containing:

```
---
YAML frontmatter (title, author, noteCount, readingDate, finishedDate, progress, readingTime...)
---
# Highlights
  ### Chapter Title
    > 📌 Highlighted text
    > ⏱ Timestamp

# Reading Notes
  ### Chapter Title
    > 📌 Original text
    - 💭 Reader's annotation
    - ⏱ Timestamp

# Book Reviews
  ## Review No.1
    Reader's review text
```

### What Each Data Element Enables

| Data Element | What It Enables |
|-------------|----------------|
| `📌` Highlights | **Core** — all analysis depends on this |
| `⏱` Timestamps | Reading rhythm, immersion days, revisit detection |
| `💭` Annotations | Motivation analysis, thinking style |
| Book reviews | Action verification, practice patterns |
| Chapter headings | Attention distribution heatmap |
| Frontmatter metadata | Reading duration, dates, progress |

### Compatibility

While designed for WeChat Reading exports, the skill works with **any highlight export** that uses similar markdown structure (Kindle exports, Readwise, etc.) — as long as highlights are marked with a consistent symbol.

## Quick Start

### Method 1: Claude Code (Recommended)

**Step 1**: Create the skill directory
```bash
mkdir -p ~/.claude/skills/reading-lens
```

**Step 2**: Copy the skill file
```bash
# Download directly
curl -o ~/.claude/skills/reading-lens/skill.md \
  https://raw.githubusercontent.com/Renee36/reading-lens-skill/main/skill.md
```

Or for Chinese version:
```bash
curl -o ~/.claude/skills/reading-lens/skill.md \
  https://raw.githubusercontent.com/Renee36/reading-lens-skill/main/skill_cn.md
```

**Step 3**: Use it!
```
# In Claude Code, point to your highlight export directory:
"Here are my WeChat Reading highlights in ~/exports/, please generate a reading lens report"
```

The skill triggers automatically when you provide highlight data and request analysis.

### Method 2: Any AI Tool

This skill works with **any AI assistant** — Claude.ai, ChatGPT, Gemini, or other LLMs:

1. Open [`skill.md`](skill.md) (or [`skill_cn.md`](skill_cn.md) for Chinese)
2. Copy the entire content
3. Paste it into your AI conversation
4. Then provide your highlight data and ask for analysis

> **Tip**: For best results with large datasets, provide a summary of your highlight statistics first, then feed in the high-highlight books in batches.

## Sample Output

See [examples/sample-report.md](examples/sample-report.md) for excerpts from a real report, showcasing:
- Chapter 1: Highlight Overview with annual trend chart
- Chapter 4: Cross-Book Theme Map (2 sample threads)
- Chapter 6: Reader Portrait
- Chapter 8: Fascinating Insights

## Language

- **English skill**: [`skill.md`](skill.md)
- **Chinese skill (中文版)**: [`skill_cn.md`](skill_cn.md)
- **Chinese README**: [`README_CN.md`](README_CN.md)

## Related Projects

- **[Reading Analyst Skill](https://github.com/Renee36/reading-analyst-skill)** — The companion skill that analyzes your book list (what you read). Use Reading Analyst for the bird's-eye view, Reading Lens for the deep dive.

## License

[MIT](LICENSE) — use it, modify it, share it.
