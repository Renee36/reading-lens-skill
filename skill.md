---
name: reading-lens
description: "Generates a 9-chapter reading portrait report from reading highlight exports (WeChat Reading / Kindle / Readwise .md files). Analyzes highlight content across all books to discover hidden themes, reading evolution, motivation patterns, and reader portrait. Complements reading-analyst (which analyzes book lists). Use when the user provides highlight/annotation data and requests highlight analysis, reading lens, reading portrait, or deep reading report."
---

# Reading Lens Skill

## Input requirements

Accepts a directory of `.md` files exported from reading apps (WeChat Reading via Obsidian plugin, Kindle, Readwise, etc.).

Each file represents one book and contains:

| Data Element | Marker | Role |
|-------------|--------|------|
| Highlights | `> 📌` | **Core** — all analysis depends on this |
| Timestamps | `> ⏱` | Reading rhythm, immersion days, revisit detection |
| Annotations | `- 💭` | Motivation analysis, thinking style |
| Book reviews | `## Review` | Action verification, practice patterns |
| Chapter headings | `### Chapter` | Attention distribution |
| YAML frontmatter | `title`, `author`, `readingDate`, `finishedDate`, `readingTime`, `progress`, `noteCount` | Metadata |
| Category | `分类：` in metadata block | Genre classification |

## Data processing workflow

```
Processing Progress:
- [ ] Step 1: Full scan & statistics
- [ ] Step 2: Highlight density ranking
- [ ] Step 3: Content sampling & theme analysis
- [ ] Step 4: Annual category evolution
- [ ] Step 5: Special behavior detection
- [ ] Step 6: Generate 9-chapter report
- [ ] Step 7: Quality verification
```

### Step 1: Full scan & statistics
1. Scan all `.md` files in directory
2. Per book: count `📌` markers, extract frontmatter (title, author, dates, duration, progress, category), count `💭` annotations, count `## Review` entries
3. Aggregate: total highlights, books with highlights, annual highlight volume, category highlight distribution

### Step 2: Highlight density ranking
Sort books by highlight count descending → identify Top 20-30 for deep content analysis.

### Step 3: Content sampling & theme analysis
1. From Top 20-30 books, extract actual highlight text (10-15 representative highlights per book)
2. Sample from different categories for coverage
3. **Cross-book semantic clustering** — group by theme, not by book
4. Identify recurring "threads" the reader tracks across multiple books

### Step 4: Annual category evolution
By `readingDate` year, calculate highlight volume per category. Identify: sudden surges, sustained interests, migration paths.

### Step 5: Special behavior detection
- **Immersion days**: 20+ highlights from one book in a single day (via timestamps)
- **Revisiting**: highlights timestamped after `finishedDate`
- **Practice reviews**: book reviews containing action/practice language
- **Book clusters**: 3+ books attacking the same theme

### Step 6: Generate 9-chapter report

Follow the structure below.

### Step 7: Quality verification

Run the quality checklist before delivering.

---

## Report structure (9 chapters)

### Ch1: Highlight Overview
- Books with highlights / total exports
- Total highlight count, books with reviews, books with annotations
- **Annual highlight trend chart** using `█░` blocks, annotate turning points
- One-sentence trend summary

### Ch2: Category Distribution by Highlights
- Table: Category | Highlight Count | % | Core Focus — sorted by highlight count descending
- **Required sub-analysis: "Highlight category vs. book category divergence"** — which categories have many books but few highlights (immersive reading) vs. few books but dense highlights (extractive reading), and what this means

### Ch3: Highlight Density Top 20
- Table: Rank | Title | Highlight Count | Reading Duration | Category — sorted by highlight count desc
- 2-3 sentence summary: what this ranking reveals about the reader's deepest concerns

### Ch4: Cross-Book Theme Map

**Core chapter of the report.**

Cluster all highlights into 5-8 "threads" — life themes the reader tracks across many books.

Per thread:
- **Thread name** (reader's perspective, e.g., "How to be a good parent", not "Education Studies")
- **Books involved**: list all books contributing to this thread
- **Estimated % of total highlights**
- **Key highlights**: 2-4 representative quotes from different books (exact quotes required)
- **Insight** (2-3 paragraphs): why this thread matters to the reader, how it evolved across books, what inner need it reveals

**Thread relationships**: describe how threads connect — progressive, complementary, or in tension.

⚠ **Key principles**:
- Threads are cross-book semantic clusters, not category groupings
- One book can belong to multiple threads
- Name threads from the reader's life perspective
- Every thread must have exact highlight quotes as evidence

### Ch5: Reading Evolution
- 3-5 phases: Phase Name | Years | Highlight Volume | Dominant Categories | Representative Books | Key Shift
- Must answer: interest migration path, what triggered each shift, current phase, predicted next phase

### Ch6: Reader Portrait

#### 6.1 Core Profile
- **One-line summary** (e.g., "A systems thinker who studies classics with scientific rigor and experiments on herself")
- **6-10 character keywords** in inline code format

#### 6.2 Unique Thinking Traits (3-5)
Each trait backed by specific highlight behavior evidence — not "you like learning" but "you attack one problem with 3-5 books, e.g., brain science → Cognitive Awakening + Efficiency Brain Science + Brain Rules + Brain at Work"

### Ch7: Knowledge Network (Highlight-Based)
- **7.1 Intensely highlighted domains** (absolute strengths): Dimension | Evidence (book count + highlight count) | Rating ★1-5
- **7.2 Highlighted but unsystematic**: Dimension | Evidence | Rating | Trend
- **7.3 Almost no highlights** (blank zones): Dimension | Notes

Note: This assessment is stricter than reading-analyst Ch6 — reading-analyst rates by "books read", reading-lens rates by "highlight depth".

### Ch8: Fascinating Insights
5-7 data-driven discoveries from: immersion day patterns, revisiting behavior, book cluster attacks, category-vs-highlight divergence, highlight-vs-review differences, sudden new domain surges, exponential highlight growth, extreme single-topic highlight density.

Every insight backed by **specific book titles and data**.

### Ch9: Creative Value
- **9.1 Unique knowledge combination**: `A × B × C` format, rarity analysis
- **9.2 Output directions** (2-3): name, why you can do it (linked to which threads), target audience, format
- **9.3 Most unique value**: replicable reading paths, best sharing entry point, connection to life roles

---

## Output requirements

- **Format**: Markdown file (`.md`)
- **Language**: match user's language preference
- **Save path**: ask user, default to Desktop
- **File name**: `{username}_Reading_Lens_{start_year}-{end_year}.md`
- **Length**: 5,000-10,000 words (scales with data volume)
- **Tone**: second person "you", warm and insightful, not preachy — like a perceptive friend helping you reflect
- **Highlight quotes must be exact** — no paraphrasing

## Quality checklist

```
Quality Verification:
- [ ] All quoted highlights match source files exactly
- [ ] Highlight counts match actual 📌 marker counts
- [ ] Annual distribution uses readingDate year
- [ ] Category highlight sums ≈ total highlights
- [ ] Ch1 annual data consistent with Ch5 phase divisions
- [ ] Ch3 Top 20 books referenced in Ch4 thread analysis
- [ ] Ch6 thinking traits have highlight evidence from Ch4
- [ ] Ch7 ratings consistent with Ch3 highlight density data
- [ ] Threads are cross-book semantic clusters, not category groups
- [ ] Each thread has quotes from ≥2 different books
- [ ] Reader portrait has personalized insights, not generic templates
- [ ] Every Ch8 insight has specific data support
```

## Core principles

1. **Highlights = attitude**: every highlight is a "vote" — analyze the reader, not the book
2. **Insight over summary**: not "what the book says" but "why you cared about this and not that"
3. **Data-driven**: all conclusions from actual highlight data (counts, distribution, content)
4. **Cross-book perspective**: the most valuable findings live between books — the same theme echoing across different works
5. **Mirror effect**: a good report makes the reader say "you understand me better than I understand myself"
6. **Respect originals**: quote highlights exactly, no alterations
7. **Complement reading-analyst**: knowledge assessment can reference reading-analyst's framework but uses stricter criteria (highlight depth, not reading breadth)

## Error handling

- **<20 books with highlights**: warn user, simplify Ch5 and Ch8
- **No timestamps**: skip immersion day and revisit analysis, note limitation
- **No annotations (💭)**: skip motivation analysis, focus on highlight content and distribution
- **Non-standard format**: ask user to clarify marker symbols, provide example
- **>500 books**: scan all for statistics, deep-analyze Top 50 for content
- **Single-book mode**: if user specifies one book, generate a single-book deep report instead (chapter heatmap, reading rhythm, theme clustering, motivation decoding, top 10 highlights, reader mirror, writing conversion suggestions)
