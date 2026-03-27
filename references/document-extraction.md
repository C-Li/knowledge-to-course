# Document Extraction Reference

Strategies for parsing and extracting content from various document formats to build a knowledge course.

## Table of Contents
1. [Markdown Parsing](#markdown-parsing)
2. [PDF Parsing](#pdf-parsing)
3. [HTML Parsing](#html-parsing)
4. [Plain Text Parsing](#plain-text-parsing)
5. [Concept Extraction Algorithm](#concept-extraction-algorithm)
6. [Glossary Generation](#glossary-generation)
7. [Quiz Generation](#quiz-generation)
8. [Module Structure Template](#module-structure-template)

---

## Markdown Parsing

Markdown is the most structured text format and responds well to line-by-line and regex parsing.

### Frontmatter Detection

```javascript
// Detect YAML frontmatter between ---
function extractFrontmatter(markdown) {
  const frontmatterRegex = /^---\s*\n([\s\S]*?)\n---\s*\n/;
  const match = markdown.match(frontmatterRegex);
  if (match) {
    return {
      frontmatter: match[1],
      content: markdown.slice(match[0].length)
    };
  }
  return { frontmatter: null, content: markdown };
}
```

### Header Extraction

```javascript
// Extract headers at various levels
function extractHeaders(markdown) {
  const headers = [];
  const lines = markdown.split('\n');

  for (const line of lines) {
    const match = line.match(/^(#{1,6})\s+(.+)$/);
    if (match) {
      headers.push({
        level: match[1].length,
        text: match[2].trim(),
        line: line
      });
    }
  }
  return headers;
}
```

### Code Block Extraction

```javascript
// Extract fenced code blocks
function extractCodeBlocks(markdown) {
  const codeBlocks = [];
  const regex = /```(\w*)\n([\s\S]*?)```/g;
  let match;

  while ((match = regex.exec(markdown)) !== null) {
    codeBlocks.push({
      language: match[1] || 'text',
      code: match[2].trim(),
      startIndex: match.index,
      endIndex: match.index + match[0].length
    });
  }
  return codeBlocks;
}
```

### Table Extraction

```javascript
// Extract markdown tables
function extractTables(markdown) {
  const tables = [];
  const lines = markdown.split('\n');
  let inTable = false;
  let tableLines = [];
  let headers = [];

  for (const line of lines) {
    if (line.includes('|') && line.trim().startsWith('|')) {
      if (!inTable) {
        inTable = true;
        headers = line.split('|').filter(c => c.trim()).map(c => c.trim());
      } else if (!line.match(/^\|[\s-|]+\|$/)) {
        tableLines.push(line.split('|').filter(c => c.trim()).map(c => c.trim()));
      }
    } else if (inTable) {
      tables.push({ headers, rows: tableLines });
      inTable = false;
      tableLines = [];
    }
  }

  if (inTable) tables.push({ headers, rows: tableLines });
  return tables;
}
```

### List Detection

```javascript
// Detect ordered and unordered lists
function extractLists(markdown) {
  const lines = markdown.split('\n');
  const lists = [];
  let currentList = null;

  for (const line of lines) {
    const ulMatch = line.match(/^(\s*)([-*+])\s+(.+)$/);
    const olMatch = line.match(/^(\s*)(\d+)\.\s+(.+)$/);

    if (ulMatch) {
      if (!currentList || currentList.type !== 'ul') {
        if (currentList) lists.push(currentList);
        currentList = { type: 'ul', items: [], indent: ulMatch[1].length };
      }
      currentList.items.push(ulMatch[3]);
    } else if (olMatch) {
      if (!currentList || currentList.type !== 'ol') {
        if (currentList) lists.push(currentList);
        currentList = { type: 'ol', items: [], indent: olMatch[1].length };
      }
      currentList.items.push(olMatch[3]);
    } else {
      if (currentList) {
        lists.push(currentList);
        currentList = null;
      }
    }
  }

  if (currentList) lists.push(currentList);
  return lists;
}
```

### Section Parsing Strategy

```javascript
// Parse markdown into header-anchored sections
function parseMarkdownSections(markdown) {
  const { content } = extractFrontmatter(markdown);
  const sections = [];
  const lines = content.split('\n');
  let currentSection = null;

  for (const line of lines) {
    const headerMatch = line.match(/^(#{1,6})\s+(.+)$/);

    if (headerMatch) {
      if (currentSection) sections.push(currentSection);
      currentSection = {
        level: headerMatch[1].length,
        title: headerMatch[2].trim(),
        content: [],
        subsections: []
      };
    } else if (currentSection) {
      currentSection.content.push(line);
    }
  }

  if (currentSection) sections.push(currentSection);
  return sections;
}
```

---

## PDF Parsing

PDF parsing requires external tools since JavaScript cannot read PDFs directly.

### Tool Detection

```javascript
// Check if pdftotext is available
async function checkPdftotext() {
  // Windows
  const { stdout: winCheck } = await new Promise(resolve => {
    require('child_process').exec('where pdftotext', (err, stdout) => resolve({ err, stdout }));
  });

  // macOS/Linux
  const { stdout: nixCheck } = await new Promise(resolve => {
    require('child_process').exec('which pdftotext', (err, stdout) => resolve({ err, stdout }));
  });

  return {
    available: !!(winCheck.trim() || nixCheck.trim()),
    path: winCheck.trim() || nixCheck.trim()
  };
}
```

### PDF Text Extraction

```javascript
// Extract text from PDF using pdftotext
const { exec } = require('child_process');
const path = require('path');

async function extractTextFromPDF(pdfPath, outputPath) {
  return new Promise((resolve, reject) => {
    // pdftotext -layout preserves structure
    const command = `pdftotext -layout "${pdfPath}" "${outputPath}"`;

    exec(command, (error, stdout, stderr) => {
      if (error) {
        // Fallback: try without layout flag
        const fallbackCommand = `pdftotext "${pdfPath}" "${outputPath}"`;
        exec(fallbackCommand, (err2, out2) => {
          if (err2) {
            reject(new Error(`pdftotext failed: ${err2.message}`));
          } else {
            require('fs').readFile(outputPath, 'utf8', (err3, data) => {
              if (err3) reject(err3);
              else resolve(data);
            });
          }
        });
      } else {
        require('fs').readFile(outputPath, 'utf8', (err, data) => {
          if (err) reject(err);
          else resolve(data);
        });
      }
    });
  });
}
```

### PDF Fallback Strategy

```javascript
// Fallback: Read PDF as binary/UTF-8 if pdftotext unavailable
async function extractPDFAsText(pdfPath) {
  const fs = require('fs');
  const buffer = fs.readFileSync(pdfPath);

  // Extract readable text from PDF binary
  // This is a last resort and will only get embedded text
  const text = buffer.toString('utf8');

  // Extract text between stream markers (crude but sometimes works)
  const textBlocks = [];
  const streamRegex = /stream\s*([\s\S]*?)\s*endstream/g;
  let match;

  while ((match = streamRegex.exec(text)) !== null) {
    const block = match[1]
      .replace(/[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]/g, '') // Remove control chars
      .replace(/\s+/g, ' ')
      .trim();
    if (block.length > 50) {
      textBlocks.push(block);
    }
  }

  return textBlocks.join('\n\n');
}
```

### Paragraph Extraction from PDF Text

```javascript
// Parse extracted PDF text into paragraphs
function parsePDFText(text) {
  // PDF text often has hyphenation at line breaks
  const cleanText = text
    .replace(/-\n(\w)/g, '$1')  // Remove line-break hyphenation
    .replace(/\n+/g, '\n')
    .replace(/(\w)\n(\w)/g, '$1 $2');  // Join broken words

  // Split into paragraphs (double newlines or single large gaps)
  const paragraphs = cleanText
    .split(/\n\s*\n/)
    .map(p => p.trim())
    .filter(p => p.length > 50);  // Filter out short fragments

  return paragraphs;
}
```

### Header Detection in PDF Text

PDF extracted text often has headers mixed with body text. Detect them by:

```javascript
function detectPDFHeaders(lines) {
  const headers = [];
  let inHeader = false;
  let currentHeader = '';

  for (const line of lines) {
    const isShort = line.length < 80 && !line.endsWith('.') && line === line.toUpperCase();
    const isFollowedByBlank = lines[lines.indexOf(line) + 1]?.trim() === '';

    if (isShort && isFollowedByBlank && line.trim().length > 3) {
      headers.push({ text: line.trim(), index: lines.indexOf(line) });
    }
  }

  return headers;
}
```

---

## HTML Parsing

HTML requires careful extraction to avoid navigation, sidebars, and other non-content elements.

### HTML Structure Extraction

```javascript
// Extract main content from HTML
function extractHTMLContent(html) {
  // Create a temporary DOM-like structure
  let content = html;

  // Remove script, style, nav, header, footer, aside
  const removePatterns = [
    /<script[\s\S]*?<\/script>/gi,
    /<style[\s\S]*?<\/style>/gi,
    /<nav[\s\S]*?<\/nav>/gi,
    /<header[\s\S]*?<\/header>/gi,
    /<footer[\s\S]*?<\/footer>/gi,
    /<aside[\s\S]*?<\/aside>/gi,
    /<!--[\s\S]*?-->/g
  ];

  for (const pattern of removePatterns) {
    content = content.replace(pattern, '');
  }

  return content;
}
```

### Heading and Paragraph Extraction

```javascript
// Extract headings, paragraphs, and structure
function parseHTMLElement(html) {
  const content = extractHTMLContent(html);
  const result = {
    title: '',
    sections: [],
    paragraphs: []
  };

  // Extract title
  const titleMatch = content.match(/<title[^>]*>([^<]+)<\/title>/i);
  if (titleMatch) result.title = titleMatch[1].trim();

  // Extract h1-h6 headings
  const headingRegex = /<h([1-6])[^>]*>([^<]+)<\/h\1>/gi;
  let headingMatch;
  const headings = [];

  while ((headingMatch = headingRegex.exec(content)) !== null) {
    headings.push({
      level: parseInt(headingMatch[1]),
      text: headingMatch[2].replace(/<[^>]+>/g, '').trim()
    });
  }
  result.sections = headings;

  // Extract paragraphs
  const pRegex = /<p[^>]*>([\s\S]*?)<\/p>/gi;
  let pMatch;

  while ((pMatch = pRegex.exec(content)) !== null) {
    const text = pMatch[1].replace(/<[^>]+>/g, '').trim();
    if (text.length > 20) {
      result.paragraphs.push(text);
    }
  }

  return result;
}
```

### Article and Main Content Detection

```javascript
// Prioritize semantic HTML elements
function extractMainContent(html) {
  // Look for <article> first
  const articleMatch = html.match(/<article[^>]*>([\s\S]*?)<\/article>/i);
  if (articleMatch) return articleMatch[1];

  // Look for <main>
  const mainMatch = html.match(/<main[^>]*>([\s\S]*?)<\/main>/i);
  if (mainMatch) return mainMatch[1];

  // Look for element with id="content" or class="content"
  const contentMatch = html.match(/<div[^>]*(?:id|class)[^>]*=["']?(?:content|article|post)["'][^>]*>([\s\S]*?)<\/div>/i);
  if (contentMatch) return contentMatch[1];

  // Fallback: use body
  const bodyMatch = html.match(/<body[^>]*>([\s\S]*?)<\/body>/i);
  if (bodyMatch) return bodyMatch[1];

  return html;
}
```

### Table Extraction from HTML

```javascript
// Extract HTML tables
function extractHTMLTables(html) {
  const tables = [];
  const tableRegex = /<table[^>]*>([\s\S]*?)<\/table>/gi;
  let tableMatch;

  while ((tableMatch = tableRegex.exec(html)) !== null) {
    const tableContent = tableMatch[1];
    const headers = [];
    const rows = [];

    // Extract headers
    const thRegex = /<th[^>]*>([\s\S]*?)<\/th>/gi;
    let thMatch;
    while ((thMatch = thRegex.exec(tableContent)) !== null) {
      headers.push(thMatch[1].replace(/<[^>]+>/g, '').trim());
    }

    // Extract rows
    const trRegex = /<tr[^>]*>([\s\S]*?)<\/tr>/gi;
    let trMatch;
    while ((trMatch = trRegex.exec(tableContent)) !== null) {
      const cells = [];
      const tdRegex = /<td[^>]*>([\s\S]*?)<\/td>/gi;
      let tdMatch;
      while ((tdMatch = tdRegex.exec(trMatch[1])) !== null) {
        cells.push(tdMatch[1].replace(/<[^>]+>/g, '').trim());
      }
      if (cells.length > 0) rows.push(cells);
    }

    tables.push({ headers, rows });
  }

  return tables;
}
```

---

## Plain Text Parsing

Plain text files have the least structure but can still be parsed effectively.

### Blank Line Segmentation

```javascript
// Segment by blank lines (paragraphs)
function segmentByBlankLines(text) {
  return text
    .split(/\n\s*\n/)
    .map(p => p.replace(/\s+/g, ' ').trim())
    .filter(p => p.length > 30);
}
```

### Dash List Detection

```javascript
// Detect bullet lists starting with dash or asterisk
function detectDashLists(text) {
  const lines = text.split('\n');
  const lists = [];
  let currentList = null;

  for (const line of lines) {
    const match = line.match(/^[\s]*[-*+]\s+(.+)$/);

    if (match) {
      if (!currentList) {
        currentList = { type: 'bullet', items: [] };
      }
      currentList.items.push(match[1]);
    } else {
      if (currentList) {
        lists.push(currentList);
        currentList = null;
      }
    }
  }

  if (currentList) lists.push(currentList);
  return lists;
}
```

### Numbered List Detection

```javascript
// Detect numbered lists
function detectNumberedLists(text) {
  const lines = text.split('\n');
  const lists = [];
  let currentList = null;

  for (const line of lines) {
    const match = line.match(/^[\s]*(\d+)[\.\)]\s+(.+)$/);

    if (match) {
      if (!currentList) {
        currentList = { type: 'numbered', items: [] };
      }
      currentList.items.push(match[2]);
    } else {
      if (currentList) {
        lists.push(currentList);
        currentList = null;
      }
    }
  }

  if (currentList) lists.push(currentList);
  return lists;
}
```

### Header-like Line Detection

```javascript
// Detect lines that look like headers (short, no period, often caps)
function detectTextHeaders(text) {
  const lines = text.split('\n');
  const headers = [];

  for (let i = 0; i < lines.length; i++) {
    const line = lines[i].trim();
    const nextLine = lines[i + 1]?.trim();

    // Heuristics for headers:
    // - Shorter than 60 chars
    // - Often doesn't end with period
    // - Sometimes all caps or title case
    // - Usually followed by a blank line or longer text
    const isShort = line.length < 60;
    const noPeriod = !line.endsWith('.');
    const blankFollows = nextLine === '' || !nextLine;
    const looksLikeHeader = isShort && noPeriod && (line === line.toUpperCase() || line === line.charAt(0).toUpperCase() + line.slice(1));

    if (looksLikeHeader && (blankFollows || i === 0)) {
      headers.push({ text: line, index: i });
    }
  }

  return headers;
}
```

---

## Concept Extraction Algorithm

### Step 1: Find Header-Anchored Sections

```javascript
function findSections(document) {
  const sections = [];

  for (const section of document.sections) {
    sections.push({
      header: section.title,
      level: section.level,
      content: section.content,
      contentText: section.content.join(' ')
    });
  }

  return sections;
}
```

### Step 2: Extract Definitions and Key Terms

```javascript
// Extract first 2 sentences as concept definition
function extractDefinition(contentText) {
  const sentences = contentText.match(/[^.!?]+[.!?]+/g) || [contentText];
  const firstTwo = sentences.slice(0, 2).join(' ').trim();
  return firstTwo.length > 20 ? firstTwo : sentences[0];
}

// Extract multi-word capitalized terms
function extractKeyTerms(contentText) {
  // Match capitalized multi-word phrases
  const termRegex = /\b([A-Z][a-z]+(?:\s+[A-Z][a-z]+)+)\b/g;
  const matches = [];
  let match;

  while ((match = termRegex.exec(contentText)) !== null) {
    matches.push(match[1]);
  }

  return [...new Set(matches)];  // Deduplicate
}
```

### Step 3: Build Concept List

```javascript
// Build term → definition mapping
function buildConceptList(sections) {
  const concepts = [];

  for (const section of sections) {
    const terms = extractKeyTerms(section.contentText);
    const definition = extractDefinition(section.contentText);

    for (const term of terms) {
      concepts.push({
        term,
        definition: definition,
        sourceSection: section.header
      });
    }
  }

  // Deduplicate by term, keeping first definition
  const deduplicated = [];
  const seen = new Set();

  for (const concept of concepts) {
    if (!seen.has(concept.term)) {
      seen.add(concept.term);
      deduplicated.push(concept);
    }
  }

  return deduplicated;
}
```

### Step 4: Detect Relationships

```javascript
// Relationship patterns
const relationshipPatterns = [
  { pattern: /\b(\w+)\s+leads\s+to\s+(\w+)/gi, type: 'leads-to' },
  { pattern: /\b(\w+)\s+causes\s+(\w+)/gi, type: 'causes' },
  { pattern: /\b(\w+)\s+uses\s+(\w+)/gi, type: 'uses' },
  { pattern: /\b(\w+)\s+vs\.?\s+(\w+)/gi, type: 'comparison' },
  { pattern: /\b(\w+)\s+is\s+a\s+type\s+of\s+(\w+)/gi, type: 'is-type-of' },
  { pattern: /\b(\w+)\s+depends\s+on\s+(\w+)/gi, type: 'depends-on' }
];

function extractRelationships(text) {
  const relationships = [];

  for (const { pattern, type } of relationshipPatterns) {
    let match;
    while ((match = pattern.exec(text)) !== null) {
      relationships.push({
        from: match[1],
        to: match[2],
        type
      });
    }
  }

  return relationships;
}
```

### Step 5: Determine Audience Level

```javascript
// Technical jargon list (expand based on domain)
const technicalTerms = new Set([
  'API', 'HTTP', 'JSON', 'XML', 'SQL', 'REST', 'OAuth',
  'algorithm', 'framework', 'architecture', 'protocol',
  'implementation', 'optimization', 'deployment', 'integration'
]);

function determineAudienceLevel(contentText, glossaryTerms) {
  const words = contentText.split(/\s+/);
  const technicalCount = words.filter(w =>
    technicalTerms.has(w.replace(/[^a-zA-Z]/g, ''))
  ).length;

  const jargonDensity = technicalCount / words.length;
  const avgSentenceLength = words.length / (contentText.match(/[.!?]+/g)?.length || 1);
  const glossaryCoverage = glossaryTerms.length / words.length;

  // If >30% of terms are in glossary, assume technical audience
  if (jargonDensity > 0.05 || glossaryCoverage > 0.03 || avgSentenceLength > 25) {
    return 'technical';
  }

  return 'beginner';
}
```

---

## Glossary Generation

```javascript
// Generate comprehensive glossary
function generateGlossary(concepts, relationshipMap) {
  const glossary = [];

  for (const concept of concepts) {
    // Find any relationships involving this term
    const relationships = relationshipMap.filter(
      r => r.from === concept.term || r.to === concept.term
    );

    let relationshipNote = '';
    if (relationships.length > 0) {
      const rel = relationships[0];
      if (rel.type === 'comparison') {
        relationshipNote = ` Compare with: ${rel.to}`;
      } else if (rel.type === 'leads-to') {
        relationshipNote = ` Leads to: ${rel.to}`;
      }
    }

    glossary.push({
      term: concept.term,
      definition: concept.definition + relationshipNote,
      sourceSection: concept.sourceSection
    });
  }

  return glossary;
}
```

---

## Quiz Generation

```javascript
// Generate quiz questions from content
function generateQuizzes(sections, relationships) {
  const quizzes = [];

  for (const section of sections) {
    const sectionQuizzes = [];

    // From "X vs Y" comparisons
    const comparisons = relationships.filter(r => r.type === 'comparison');
    for (const comp of comparisons) {
      if (section.contentText.includes(comp.from) && section.contentText.includes(comp.to)) {
        sectionQuizzes.push({
          type: 'multiple-choice',
          question: `What's the difference between ${comp.from} and ${comp.to}?`,
          options: [
            `${comp.from} is used for ${section.header.toLowerCase()}`,
            `${comp.to} is focused on ${section.header.toLowerCase()}`,
            `Both are the same thing`,
            `Neither relates to ${section.header}`
          ],
          correct: 0,
          explanation: `While both may appear in the same context, ${comp.from} and ${comp.to} serve different purposes: ${comp.from} focuses on one aspect while ${comp.to} addresses another.`
        });
      }
    }

    // From definitions
    const keyTerms = extractKeyTerms(section.contentText);
    if (keyTerms.length > 0) {
      const term = keyTerms[0];
      const definition = extractDefinition(section.contentText);
      sectionQuizzes.push({
        type: 'multiple-choice',
        question: `What is ${term}?`,
        options: [
          definition.substring(0, Math.floor(definition.length / 2)) + '...',
          section.contentText.substring(0, 50) + '...',
          'An unrelated concept',
          'Not enough information to determine'
        ],
        correct: 0,
        explanation: `The definition directly describes ${term} as: ${definition}`
      });
    }

    // From sequences (first, second, then, finally)
    const sequenceIndicators = ['first', 'then', 'next', 'finally', 'after', 'before'];
    const hasSequence = sequenceIndicators.some(ind => section.contentText.toLowerCase().includes(ind));

    if (hasSequence && sectionQuizzes.length < 2) {
      sectionQuizzes.push({
        type: 'multiple-choice',
        question: `What happens after the initial step in ${section.header}?`,
        options: [
          'The process repeats from the beginning',
          'The system moves to the next phase',
          'The process ends immediately',
          'An error occurs'
        ],
        correct: 1,
        explanation: `Based on the sequential nature of ${section.header}, the process typically moves through multiple phases in order.`
      });
    }

    quizzes.push({
      section: section.header,
      questions: sectionQuizzes
    });
  }

  return quizzes;
}
```

---

## Module Structure Template

```javascript
// Template for each module
const moduleTemplate = {
  hero: {
    concept: '',        // Main concept name
    importance: '',     // One sentence on why it matters
    metaphor: ''        // Optional metaphor for quick understanding
  },

  screens: [
    {
      type: 'core-definition',
      heading: 'What is [Concept]?',
      content: '',      // Metaphor first, then reality
      glossaryTerms: [] // Terms to highlight
    },
    {
      type: 'sub-concept',
      heading: 'Key Aspect 1',
      content: '',
      relationships: [], // Links to related concepts
      examples: []
    },
    {
      type: 'sub-concept',
      heading: 'Key Aspect 2',
      content: '',
      codeSnippets: [], // If applicable
      diagrams: []
    }
  ],

  quiz: {
    questions: []      // 1-3 questions per module
  }
};
```

### Building the Complete Course Structure

```javascript
function buildCourseStructure(document) {
  const sections = findSections(document);
  const concepts = buildConceptList(sections);
  const relationships = extractRelationships(document.fullText);
  const glossary = generateGlossary(concepts, relationships);
  const quizzes = generateQuizzes(sections, relationships);
  const audienceLevel = determineAudienceLevel(document.fullText, concepts);

  // Determine number of modules based on content complexity
  const moduleCount = Math.min(
    Math.max(5, Math.ceil(sections.length / 2)),
    8
  );

  // Distribute sections across modules
  const sectionsPerModule = Math.ceil(sections.length / moduleCount);
  const modules = [];

  for (let i = 0; i < moduleCount; i++) {
    const moduleSections = sections.slice(i * sectionsPerModule, (i + 1) * sectionsPerModule);
    const moduleConcepts = concepts.filter(c =>
      moduleSections.some(s => s.header === c.sourceSection)
    );

    modules.push({
      number: i + 1,
      title: moduleSections[0]?.header || `Module ${i + 1}`,
      sections: moduleSections,
      concepts: moduleConcepts,
      quizzes: quizzes[i]?.questions || []
    });
  }

  return {
    title: document.title || 'Untitled Course',
    modules,
    glossary,
    relationships,
    audienceLevel
  };
}
```
