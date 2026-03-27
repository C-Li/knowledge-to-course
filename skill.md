# Skill: Knowledge to Course

Transform any knowledge document (Markdown, PDF, TXT, HTML) into an interactive single-page HTML course with scroll-based navigation, animated visualizations, embedded quizzes, and concept explanations.

## Who Is This For

- **Non-technical people** who want to learn from papers, textbooks, or technical documentation
- **Knowledge workers** who want to turn their notes into shareable, interactive courses
- **Instructors and trainers** who need to present complex material in an accessible, engaging way
- **Subject matter experts** who want to package their expertise into a self-paced learning experience

## How It Works

```
Detect document type
       |
       v
Parse & extract concepts
       |
       v
Design curriculum (5-8 modules)
       |
       v
Build interactive HTML course
```

## Supported Formats

| Format | Strategy |
|--------|----------|
| `.md` | Regex and line-by-line parsing. Detects frontmatter, headers, code blocks, tables, lists |
| `.pdf` | Uses `pdftotext` command-line tool (check with `where pdftotext` or `which pdftotext`). Falls back to reading as UTF-8 if unavailable |
| `.html` | Regex or simple DOM parsing. Extracts `<article>`, `<main>`, headings, paragraphs. Strips navigation, sidebar, footer |
| `.txt` | Structure detection from blank lines, dashes, numbered lists |

## Curriculum Design

The curriculum is structured into **5-8 modules** based on content complexity:

### Each Module Contains

1. **Hero section** — The main concept + one sentence on why it matters
2. **Core definition screen** — Metaphor first, then reality
3. **Sub-concept screens** — Details, examples, relationships
4. **Key takeaways quiz** — At least one quiz question per module

### Module Structure Template

```
Module Hero
  |
  +-- Screen 1: Core Definition (metaphor → reality)
  |
  +-- Screen 2: First Sub-Concept
  |     +-- Code snippets (if applicable)
  |     +-- Relationship diagram
  |
  +-- Screen 3: Second Sub-Concept
  |     +-- Timeline or process flow
  |     +-- Glossary tooltips
  |
  +-- Screen N: Key Takeaways Quiz
```

## What Makes This Different from Codebase-to-Course

| Codebase-to-Course | Knowledge-to-Course |
|--------------------|---------------------|
| Animated data-flow diagrams | Concept maps and relationship diagrams |
| Code actors (components/functions) | Key concepts and terms as "actors" |
| Data-flow animations | Timelines, cause-effect chains |
| Code snippet translations | Concept explanations with metaphors |
| Technical audience | Non-technical learners |
| No glossaries needed | Extensive glossary tooltip system |

## Design System

Reference these files for the complete design specification:

- **`references/design-system.md`** — Color palette, typography, spacing, animations, scroll-snap navigation
- **`references/interactive-elements.md`** — Concept maps, quizzes, timelines, drag-and-drop matching, glossary tooltips

### Key Design Tokens

```css
/* Warm color palette */
--color-bg: #FAF7F2;           /* warm off-white */
--color-accent: #D94F30;        /* vermillion (default) */
--color-text: #2C2A28;           /* dark charcoal */
--color-bg-code: #1E1E2E;        /* deep indigo-charcoal */

/* Typography */
--font-display: 'Bricolage Grotesque', Georgia, serif;
--font-body: 'DM Sans', -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;

/* Scroll navigation */
html {
  scroll-snap-type: y proximity;
  scroll-behavior: smooth;
}
```

## Document Extraction

Reference: **`references/document-extraction.md`**

### Concept Extraction Algorithm

1. Find all header-anchored sections
2. For each section:
   - First 2 sentences = concept definition
   - Key terms = capitalized multi-word phrases
3. Build concept list: term → 1-2 sentence plain-English explanation
4. Detect relationships: "X leads to Y", "X causes Y", "X uses Y", "X vs Y", "X is a type of Y"
5. Determine audience level: count technical jargon density, sentence length

### Glossary Generation

- Extract all multi-word capitalized terms
- Deduplicate the list
- Generate 1-sentence definitions from surrounding context
- Mark first occurrence of each term with dashed underline (glossary tooltip)

### Quiz Generation

| Source Pattern | Quiz Question Type |
|----------------|-------------------|
| "X vs Y" comparisons | "What's the difference between X and Y?" |
| Definitions | "What is X?" |
| Sequences/steps | "What happens after X?" |
| Cause-effect | "What causes X?" |

## Output

A **single self-contained HTML file** with:

- Only external dependency: Google Fonts CDN
- CSS `scroll-snap-type: y proximity` for scroll-based navigation
- `position: fixed` glossary tooltips appended to `document.body` (prevents overflow clipping)
- All code blocks wrapped in `white-space: pre-wrap` — no horizontal scrollbars
- Exact copies of source content (never modified)
- Quiz wrong-answer explanations that teach something new

## Usage

Given a path to a knowledge document, generate a full interactive HTML course:

```
Input: /path/to/document.md (or .pdf, .txt, .html)
Output: /path/to/document-course.html
```

### Example Invocation

```
Transform the paper at ./attention-is-all-you-need.pdf into an interactive course.
Save the output as ./attention-is-all-you-need-course.html
```

## Glossary Tooltip System

The `term-tooltip` system marks key terms on first use per module:

- **First use per module**: Dashed underline + hover/tap for definition
- **Subsequent uses**: Normal text (no duplicate tooltips)
- **Tooltip positioning**: `position: fixed` + appended to `document.body`
- **Mobile support**: Tap to toggle tooltip

## Animation & Interaction Patterns

- **Scroll-triggered reveals**: Intersection Observer triggers `animate-in.visible`
- **Staggered children**: `transition-delay: calc(var(--stagger-index) * var(--stagger-delay))`
- **Quiz feedback**: Expand/collapse with explanation
- **Glossary tooltips**: `opacity: 0 → 1` on hover/tap
- **Navigation dots**: Current (glowing), visited (filled), unvisited (outline)
