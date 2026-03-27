**[中文](./README_zh.md)** | English

# Knowledge to Course

A Claude Code skill that transforms knowledge documents (Markdown, PDF, TXT, HTML) into interactive single-page HTML courses.

> **Based on [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course)** — adapted for non-technical knowledge documents instead of source code.

## Usage

This is a Claude Code skill. Use it by asking Claude to transform a document:

```
Transform ./path/to/document.pdf into an interactive course.
Save the output as ./document-course.html
```

## Supported Formats

| Format | Strategy |
|--------|----------|
| `.md` | Regex and line-by-line parsing. Detects frontmatter, headers, code blocks, tables, lists |
| `.pdf` | Uses `pdftotext` command-line tool. Falls back to reading as UTF-8 if unavailable |
| `.html` | Regex or simple DOM parsing. Extracts `<article>`, `<main>`, headings, paragraphs |
| `.txt` | Structure detection from blank lines, dashes, numbered lists |

## Curriculum Design

The generated course is structured into **5-8 modules** based on content complexity:

### Each Module Contains

1. **Hero section** — The main concept + one sentence on why it matters
2. **Core definition screen** — Metaphor first, then reality
3. **Sub-concept screens** — Details, examples, relationships
4. **Key takeaways quiz** — At least one quiz question per module

## Knowledge to Course vs. Codebase to Course

| Codebase-to-Course | Knowledge-to-Course |
|--------------------|---------------------|
| Animated data-flow diagrams | Concept maps and relationship diagrams |
| Code actors (components/functions) | Key concepts and terms as "actors" |
| Data-flow animations | Timelines, cause-effect chains |
| Code snippet translations | Concept explanations with metaphors |
| Technical audience | Non-technical learners |
| No glossaries needed | Extensive glossary tooltip system |

## Output

A **single self-contained HTML file** with:

- Only external dependency: Google Fonts CDN
- CSS `scroll-snap-type: y proximity` for scroll-based navigation
- `position: fixed` glossary tooltips (never clipped by overflow)
- All content wrapped in `white-space: pre-wrap` — no horizontal scrollbars
- Exact copies of source content (never modified)
- Quiz wrong-answer explanations that teach something new

## Project Structure

```
knowledge-to-course/
├── skill.md                          # Main skill definition
└── references/
    ├── design-system.md              # Complete CSS design tokens
    ├── document-extraction.md         # Parsing strategies for each format
    └── interactive-elements.md       # All interactive element patterns
```

## License

MIT License — Based on [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) by [zarazhangrui](https://github.com/zarazhangrui).
