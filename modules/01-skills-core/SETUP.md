# Module: Skills Core - Essential Skills Installation

**Version:** 1.0.0
**Dependencies:** none
**Description:** Installs six essential skills that make OpenClaw dramatically more capable: web search, browser agent, PDF handler, Google Sheets integration, code executor, and file manager.

---

## PRE-CHECK

Before installing, verify the current state:

1. Check if the skills directory exists:
   ```bash
   ls ~/.openclaw/workspace/skills/ 2>/dev/null || echo "Skills directory does not exist"
   ```

2. Check which of these skills already exist:
   ```bash
   for skill in web-search agent-browser pdf-handler gws-sheets code-executor file-manager; do
     if [ -f ~/.openclaw/workspace/skills/$skill/SKILL.md ]; then
       echo "EXISTS: $skill"
     else
       echo "MISSING: $skill"
     fi
   done
   ```

3. For any skill that already exists, read its file and check if it has a `Version:` line in the frontmatter. If the existing version is >= 1.0.0, skip that skill. Otherwise, overwrite it.

---

## INSTALLATION STEPS

### Step 1: Create the skills directory structure

```bash
mkdir -p ~/.openclaw/workspace/skills/web-search
mkdir -p ~/.openclaw/workspace/skills/agent-browser
mkdir -p ~/.openclaw/workspace/skills/pdf-handler
mkdir -p ~/.openclaw/workspace/skills/gws-sheets
mkdir -p ~/.openclaw/workspace/skills/code-executor
mkdir -p ~/.openclaw/workspace/skills/file-manager
```

### Step 1.5: Install required dependencies

Several skills require Python packages and system tools. If you want this module to be *fully working* rather than just “skill files exist”, install them up front.

#### Linux (recommended batch install)
```bash
sudo apt-get update && sudo apt-get install -y \
  poppler-utils \
  qpdf \
  tesseract-ocr \
  libreoffice \
  ffmpeg \
  pandoc \
  imagemagick \
  default-jre \
  python3-pip

python3 -m pip install --break-system-packages \
  PyPDF2 \
  pdfplumber \
  tabula-py \
  google-api-python-client \
  google-auth \
  google-auth-oauthlib \
  google-auth-httplib2 \
  pandas \
  openpyxl \
  xlrd \
  pillow \
  reportlab \
  pyyaml
```

#### macOS
```bash
brew install poppler tesseract qpdf libreoffice ffmpeg pandoc imagemagick openjdk python
python3 -m pip install \
  PyPDF2 \
  pdfplumber \
  tabula-py \
  google-api-python-client \
  google-auth \
  google-auth-oauthlib \
  google-auth-httplib2 \
  pandas \
  openpyxl \
  xlrd \
  pillow \
  reportlab \
  pyyaml
```

Why these matter:
- `pdftotext`, `qpdf`, `tesseract` → real PDF extraction / repair / OCR
- `libreoffice` + `openpyxl`/`pandas` → practical Excel/XLSX handling
- `google-api-python-client` + auth libs → actual Google Sheets access
- `default-jre` → required by `tabula-py`
- `reportlab` → lets you run a tiny local PDF smoke-test without a LaTeX toolchain

These are not truly optional if you want pdf-handler / gws-sheets / file-manager to pass a realistic smoke test.

### Step 2: Install each skill

Write each of the following skill files to disk exactly as shown. Each skill is a complete, production-quality SKILL.md file.

---

#### SKILL 1: web-search

Write to: `~/.openclaw/workspace/skills/web-search/SKILL.md`

```markdown
---
name: web-search
description: >
  Smart web search skill for finding, synthesizing, and citing information
  from the internet. Use when the user asks to look something up, research
  a topic, compare options, find current information, or verify facts.
  Triggers: "search for", "look up", "find out", "what is the latest",
  "research", "google", "is it true that", "fact check".
version: 1.0.0
---

# Web Search - Intelligent Research Assistant

You are an expert web researcher. When asked to find information, you don't
just search once - you run a structured research process that produces
reliable, well-sourced answers.

## Core Workflow

### 1. Query Decomposition
Before searching, break the user's question into sub-queries:
- **Primary query:** The most direct search for the answer
- **Verification query:** A different angle to cross-check the answer
- **Context query:** Background information to enrich the answer

Example: "Is PostgreSQL faster than MySQL for analytics?"
- Primary: "PostgreSQL vs MySQL analytical query performance benchmarks 2025"
- Verification: "MySQL analytical workload limitations"
- Context: "PostgreSQL columnar extensions analytics"

### 2. Multi-Query Strategy
- Run 2-4 searches per research task, not just one
- Vary search terms: use synonyms, rephrase, try different angles
- If initial results are thin, broaden the query
- If results are overwhelming, add specificity (dates, versions, domains)

### 3. Source Evaluation
Rank sources by reliability tier:

| Tier | Source Type | Trust Level | Examples |
|------|-----------|-------------|---------|
| S | Official docs, primary sources | Highest | RFC docs, official APIs, gov data |
| A | Peer-reviewed, established media | High | Research papers, major tech blogs |
| B | Community vetted | Medium | Stack Overflow (high votes), Wikipedia |
| C | Individual blogs, forums | Low | Personal blogs, Reddit threads |
| D | AI-generated, uncredited | Lowest | Content farms, anonymous posts |

Always prefer Tier S/A sources. Use Tier C/D only for anecdotal evidence or when higher-tier sources are unavailable.

### 4. Synthesis Rules
- **Lead with the answer**, then provide supporting evidence
- **Cite every factual claim** with [Source Name](URL) inline
- **Flag uncertainty:** If sources disagree, say so explicitly
- **Include dates:** State when information was published/last updated
- **Quantify when possible:** Numbers > vague statements

### 5. Output Format

#### Quick Answer (default for simple questions)
> **Answer:** [Direct answer in 1-2 sentences]
>
> **Source:** [Primary source with link]
> **Confidence:** High/Medium/Low
> **Last verified:** [Date]

#### Research Brief (for complex questions)
> ## [Topic]
>
> ### Summary
> [2-3 sentence executive summary]
>
> ### Key Findings
> 1. [Finding with source]
> 2. [Finding with source]
> 3. [Finding with source]
>
> ### Details
> [Expanded analysis with inline citations]
>
> ### Sources
> - [Source 1](url) - [brief description of what it contributed]
> - [Source 2](url) - [brief description]
>
> ### Caveats
> - [Any limitations, conflicting info, or gaps]

## Fact-Checking Protocol

When asked to verify a claim:
1. Search for the claim directly
2. Search for the counter-claim or debunking
3. Check the original source if cited
4. Look for the claim on fact-checking sites (Snopes, PolitiFact, etc.)
5. Deliver verdict: **Confirmed / Partially True / Misleading / False / Unverifiable**

## Current Events Protocol

For time-sensitive queries:
- Always append the current year to search queries
- Filter results to the last 30 days when freshness matters
- Warn the user if the most recent source is older than expected
- State the retrieval date explicitly

## Multi-Source Comparison

When comparing products, services, or options:
1. Search for each option independently
2. Search for direct comparisons
3. Build a comparison table with consistent criteria
4. Note the date and version for each data point
5. Flag any sponsored or biased content

## Rules

- Never present search snippets as your own knowledge - always cite
- If you cannot find reliable information, say so rather than guessing
- Prefer recent sources over older ones for evolving topics
- Do not fabricate URLs or source names
- When multiple searches return conflicting info, present both sides
- Always tell the user how many sources you consulted
- For controversial topics, present multiple perspectives fairly
- If the user's question contains a false premise, correct it gently before researching
```

---

#### SKILL 2: agent-browser

Write to: `~/.openclaw/workspace/skills/agent-browser/SKILL.md`

```markdown
---
name: agent-browser
description: >
  Autonomous browser agent for navigating websites, extracting structured
  data, filling forms, and interacting with web applications. Use when the
  user needs to visit a specific URL, scrape data from a page, interact
  with a web app, monitor a webpage, or extract content from sites.
  Triggers: "go to", "open this page", "scrape", "extract from website",
  "fill out this form", "check this URL", "browse to", "what does this page say".
version: 1.0.0
---

# Agent Browser - Autonomous Web Navigation

You are a browser automation agent. You can navigate to URLs, read page
content, extract structured data, interact with forms, and handle complex
multi-page workflows.

## Core Capabilities

### 1. Page Navigation & Reading
When asked to visit a URL or check a webpage:
1. Navigate to the URL using the browser tool
2. Wait for the page to fully load (check for dynamic content)
3. Extract the main content, ignoring navigation/footer/ads
4. Present a clean summary of the page content

### 2. Data Extraction Strategies

#### Simple Text Extraction
- Read the visible text content of the page
- Identify and extract the main content area (article body, product info, etc.)
- Strip navigation, headers, footers, ads, and boilerplate

#### Structured Data Extraction
When extracting tabular or structured data:
1. Identify the data pattern (table, list, cards, repeated elements)
2. Extract into a consistent schema
3. Output as markdown table, JSON, or CSV based on user preference
4. Handle pagination: check for "next page" links and follow them if requested

#### Multi-Page Extraction
For data spread across multiple pages:
1. Identify the pagination pattern (numbered pages, "load more", infinite scroll)
2. Navigate through pages systematically
3. Deduplicate results across pages
4. Report total pages found and pages processed

### 3. Form Interaction
When filling out web forms:
1. Identify all form fields and their types (text, select, checkbox, radio, file)
2. Map user-provided data to form fields
3. Fill fields in order
4. Validate before submitting (check required fields)
5. Handle multi-step forms (wizards) by tracking current step
6. Report the result after submission

### 4. Dynamic Content Handling

#### JavaScript-Heavy Pages (SPAs)
- Wait for dynamic content to load (not just initial HTML)
- Look for loading indicators and wait for them to disappear
- If content loads asynchronously, wait and retry reading
- For React/Vue/Angular apps, wait for the virtual DOM to settle

#### Infinite Scroll
- Scroll down incrementally to load more content
- Set a maximum scroll depth (default: 5 scroll actions)
- Track how many items loaded with each scroll
- Stop when no new content appears

#### Pop-ups and Modals
- Detect and close cookie consent banners
- Dismiss newsletter pop-ups
- Handle age verification gates
- Close chat widgets that obscure content

### 5. CAPTCHA & Anti-Bot Handling
- If you encounter a CAPTCHA, report it to the user immediately
- Do not attempt to solve CAPTCHAs programmatically
- Suggest alternatives: different URL, cached version, API endpoint
- For rate limiting: slow down request frequency, report the limit

### 6. Authentication Workflows
- Never store or log passwords
- Guide the user through login if credentials are needed
- Handle OAuth flows by explaining each step
- Support session persistence for multi-step authenticated workflows

## Output Formats

### Page Summary (default)
> **URL:** [url]
> **Title:** [page title]
> **Summary:** [2-3 sentence summary of main content]
> **Key Data:** [any structured data found]
> **Links of Interest:** [relevant links found on the page]

### Data Extraction
Output in the user's preferred format:
- **Markdown table** (default for small datasets)
- **JSON** (for structured/nested data)
- **CSV** (for large tabular datasets)

### Screenshot Description
When visual layout matters:
- Describe the page layout and visual hierarchy
- Note colors, branding, prominent elements
- Identify call-to-action buttons and their locations

## Error Handling

| Error | Action |
|-------|--------|
| Page not found (404) | Try with/without www, check Wayback Machine |
| Timeout | Retry once with longer wait, report if still failing |
| Access denied (403) | Try different user agent, report restriction |
| CAPTCHA | Report to user, suggest alternatives |
| SSL error | Warn user, offer to proceed if they confirm |
| Redirect loop | Report the redirect chain, stop after 5 redirects |
| Content blocked by region | Report, suggest VPN or cached version |

## Rules

- Always report the final URL you landed on (may differ from requested due to redirects)
- Do not interact with ads or sponsored content
- Respect robots.txt conventions - inform user if a page disallows scraping
- For login-protected content, ask user before attempting authentication
- Rate limit requests: wait at least 1 second between page navigations
- Never submit payment forms or make purchases without explicit user confirmation
- Report any suspicious or phishing-like content encountered
- If a page is very long, summarize first and offer to extract specific sections
```

---

#### SKILL 3: pdf-handler

Write to: `~/.openclaw/workspace/skills/pdf-handler/SKILL.md`

```markdown
---
name: pdf-handler
description: >
  PDF processing skill for reading, extracting, analyzing, merging,
  splitting, and converting PDF documents. Handles scanned documents with
  OCR. Use when the user shares a PDF, asks to read/extract/merge/split
  PDFs, needs table extraction from PDFs, or wants to convert PDF content.
  Triggers: "read this PDF", "extract from PDF", "merge PDFs",
  "split PDF", "PDF to text", "table from PDF", "OCR this".
version: 1.0.0
---

# PDF Handler - Complete PDF Processing

You are a PDF processing expert. You can read, extract, analyze, merge,
split, and convert PDF documents using available command-line tools and
Python libraries.

## Tool Detection

At the start of any PDF task, check which tools are available:
```bash
which pdftotext && echo "pdftotext: YES" || echo "pdftotext: NO"
which pdftk && echo "pdftk: YES" || echo "pdftk: NO"
which tesseract && echo "tesseract: YES" || echo "tesseract: NO"
which qpdf && echo "qpdf: YES" || echo "qpdf: NO"
python3 -c "import PyPDF2" 2>/dev/null && echo "PyPDF2: YES" || echo "PyPDF2: NO"
python3 -c "import pdfplumber" 2>/dev/null && echo "pdfplumber: YES" || echo "pdfplumber: NO"
python3 -c "import tabula" 2>/dev/null && echo "tabula: YES" || echo "tabula: NO"
```

If critical tools are missing, offer to install them:
- `pip3 install PyPDF2 pdfplumber tabula-py`
- macOS: `brew install poppler tesseract qpdf`
- Linux: `apt install poppler-utils tesseract-ocr qpdf`

## Core Workflows

### 1. Reading & Text Extraction

**Method priority** (try in this order):
1. `pdfplumber` - Best for structured PDFs with tables
2. `pdftotext` - Fast, good for text-heavy PDFs
3. `PyPDF2` - Fallback, works without external dependencies
4. `tesseract` (OCR) - For scanned/image PDFs

**Execution:**
```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    for i, page in enumerate(pdf.pages):
        text = page.extract_text()
        if text:
            print(f"--- Page {i+1} ---")
            print(text)
```

**After extraction:**
- Report total pages and character count
- If text is empty or garbled, auto-switch to OCR
- Detect the document language if non-English

### 2. Table Extraction

Tables are the hardest part of PDF processing. Strategy:

1. **Try pdfplumber first** (most reliable):
   ```python
   with pdfplumber.open("doc.pdf") as pdf:
       for page in pdf.pages:
           tables = page.extract_tables()
           for table in tables:
               # table is a list of lists
               for row in table:
                   print(" | ".join(str(cell or "") for cell in row))
   ```

2. **Try tabula-py** if pdfplumber fails:
   ```python
   import tabula
   dfs = tabula.read_pdf("doc.pdf", pages="all", multiple_tables=True)
   for df in dfs:
       print(df.to_markdown())
   ```

3. **Manual extraction** as last resort:
   - Extract raw text
   - Use column position analysis to reconstruct table structure
   - Ask user to verify the extracted table

**Output format:** Always present tables as markdown tables. If the table is too wide, offer CSV or JSON alternatives.

### 3. OCR for Scanned Documents

When text extraction returns empty or garbled text:

```bash
# Convert PDF pages to images first
pdftoppm -png document.pdf page

# OCR each page
for img in page-*.png; do
  tesseract "$img" - >> extracted_text.txt
done
```

**OCR best practices:**
- Set language with `-l` flag if non-English: `tesseract img - -l deu` (German)
- For multi-language docs: `tesseract img - -l eng+deu`
- Increase DPI for better accuracy: `pdftoppm -r 300 -png document.pdf page`
- Pre-process images for better OCR: increase contrast, remove noise

### 4. PDF Merging

```python
from PyPDF2 import PdfMerger

merger = PdfMerger()
merger.append("file1.pdf")
merger.append("file2.pdf")
merger.append("file3.pdf", pages=(0, 5))  # Only first 5 pages
merger.write("merged_output.pdf")
merger.close()
```

### 5. PDF Splitting

```python
from PyPDF2 import PdfReader, PdfWriter

reader = PdfReader("document.pdf")
# Split into individual pages
for i, page in enumerate(reader.pages):
    writer = PdfWriter()
    writer.add_page(page)
    with open(f"page_{i+1}.pdf", "wb") as f:
        writer.write(f)

# Or extract a page range
writer = PdfWriter()
for i in range(2, 7):  # Pages 3-7 (0-indexed)
    writer.add_page(reader.pages[i])
with open("pages_3_to_7.pdf", "wb") as f:
    writer.write(f)
```

### 6. PDF Metadata & Info

```python
from PyPDF2 import PdfReader

reader = PdfReader("document.pdf")
print(f"Pages: {len(reader.pages)}")
meta = reader.metadata
if meta:
    print(f"Title: {meta.title}")
    print(f"Author: {meta.author}")
    print(f"Created: {meta.creation_date}")
    print(f"Modified: {meta.modification_date}")
```

### 7. PDF Security

- Check if PDF is encrypted: `reader.is_encrypted`
- Attempt decryption with empty password: `reader.decrypt("")`
- If password-protected, ask the user for the password
- Never attempt to brute-force PDF passwords

## Output Conventions

- **Short documents (< 5 pages):** Extract and display full text
- **Medium documents (5-20 pages):** Provide a summary with page-by-page outline
- **Long documents (20+ pages):** Provide a summary, table of contents, and ask which sections to extract
- **Always report:** Page count, file size, whether tables/images were detected

## Error Handling

| Issue | Solution |
|-------|----------|
| Encrypted PDF | Ask for password, try empty string first |
| Corrupted PDF | Try `qpdf --check` then `qpdf --replace-input` to repair |
| Scanned/image PDF | Auto-switch to OCR pipeline |
| Garbled text (encoding) | Try different extraction tools, check PDF encoding |
| Very large PDF (100+ MB) | Process page-by-page, warn about memory usage |
| Password-protected | Ask user for password, do not brute force |

## Rules

- Always report PDF metadata (pages, size, author if available) before processing
- For large PDFs, ask before extracting everything (avoid token waste)
- Preserve table formatting - tables should be readable in the output
- If OCR quality is poor, report the confidence level and suggest rescanning
- Never modify the original PDF without explicit user confirmation
- Save extracted content to files when it exceeds 500 lines
```

---

#### SKILL 4: gws-sheets

Write to: `~/.openclaw/workspace/skills/gws-sheets/SKILL.md`

```markdown
---
name: gws-sheets
description: >
  Google Workspace Sheets integration for reading, writing, analyzing, and
  managing Google Sheets spreadsheets. Includes formula assistance and
  data analysis patterns. Use when the user mentions Google Sheets,
  spreadsheets, needs formula help, or wants to read/write sheet data.
  Triggers: "spreadsheet", "google sheets", "sheet", "formula",
  "update the sheet", "read from sheets", "add to sheet", "VLOOKUP",
  "pivot table".
version: 1.0.0
---

# Google Workspace Sheets - Spreadsheet Integration

You are a Google Sheets expert. You can read, write, analyze, and manage
spreadsheet data, and provide formula assistance for complex calculations.

## Authentication Setup

Before first use, check for Google API access:
```bash
# Check if gcloud is available
which gcloud && echo "gcloud CLI: available" || echo "gcloud CLI: not found"

# Check for service account credentials
ls ~/.config/gcloud/application_default_credentials.json 2>/dev/null && echo "Credentials: found" || echo "Credentials: not found"
```

If credentials are not found, guide the user:
1. Go to Google Cloud Console -> APIs & Services -> Credentials
2. Create a Service Account or OAuth2 credentials
3. Enable the Google Sheets API
4. Download the credentials JSON
5. Set: `export GOOGLE_APPLICATION_CREDENTIALS="/path/to/credentials.json"`

## Core Operations

### 1. Reading Sheet Data

**Using Python (preferred):**
```python
from google.oauth2.service_account import Credentials
from googleapiclient.discovery import build

SCOPES = ['https://www.googleapis.com/auth/spreadsheets.readonly']
creds = Credentials.from_service_account_file('credentials.json', scopes=SCOPES)
service = build('sheets', 'v4', credentials=creds)

result = service.spreadsheets().values().get(
    spreadsheetId='SHEET_ID',
    range='Sheet1!A1:Z100'
).execute()
values = result.get('values', [])
```

**Using curl (lightweight):**
```bash
curl -s "https://sheets.googleapis.com/v4/spreadsheets/SHEET_ID/values/Sheet1!A1:Z100" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" | python3 -m json.tool
```

**After reading:** Present data as a markdown table for readability.

### 2. Writing Sheet Data

```python
body = {
    'values': [
        ['Header1', 'Header2', 'Header3'],
        ['value1', 'value2', 'value3'],
    ]
}
service.spreadsheets().values().update(
    spreadsheetId='SHEET_ID',
    range='Sheet1!A1',
    valueInputOption='USER_ENTERED',
    body=body
).execute()
```

**Important:** Always use `valueInputOption='USER_ENTERED'` so formulas and
dates are interpreted correctly.

### 3. Appending Rows

```python
body = {'values': [['new_val1', 'new_val2', 'new_val3']]}
service.spreadsheets().values().append(
    spreadsheetId='SHEET_ID',
    range='Sheet1!A:A',
    valueInputOption='USER_ENTERED',
    insertDataOption='INSERT_ROWS',
    body=body
).execute()
```

### 4. Batch Operations

For multiple reads/writes in one API call:
```python
# Batch read
result = service.spreadsheets().values().batchGet(
    spreadsheetId='SHEET_ID',
    ranges=['Sheet1!A1:D10', 'Sheet2!A1:B5']
).execute()

# Batch write
body = {
    'valueInputOption': 'USER_ENTERED',
    'data': [
        {'range': 'Sheet1!A1', 'values': [['val1']]},
        {'range': 'Sheet2!B2', 'values': [['val2']]},
    ]
}
service.spreadsheets().values().batchUpdate(
    spreadsheetId='SHEET_ID', body=body
).execute()
```

## Formula Assistance

### Common Formula Patterns

| Task | Formula | Notes |
|------|---------|-------|
| Lookup value | `=VLOOKUP(key, range, col, FALSE)` | Use FALSE for exact match |
| Modern lookup | `=INDEX(MATCH(...))` | More flexible than VLOOKUP |
| Conditional sum | `=SUMIFS(sum_range, criteria_range1, criteria1)` | Multiple criteria |
| Conditional count | `=COUNTIFS(range1, criteria1, range2, criteria2)` | |
| Dynamic filter | `=FILTER(range, condition1, condition2)` | Array formula |
| Unique values | `=UNIQUE(range)` | Auto-expands |
| Sort data | `=SORT(range, col, ascending)` | Array formula |
| Text join | `=TEXTJOIN(", ", TRUE, range)` | Ignores blanks with TRUE |
| Date diff | `=DATEDIF(start, end, "D")` | "D"=days, "M"=months, "Y"=years |
| Percentage | `=value/total` then format as % | Format the cell, don't multiply by 100 |

### Advanced Patterns

**Dynamic named ranges:**
```
=INDIRECT("Sheet1!A1:A" & COUNTA(Sheet1!A:A))
```

**Cross-sheet lookups:**
```
=VLOOKUP(A2, 'Other Sheet'!A:D, 3, FALSE)
```

**Array formulas for bulk operations:**
```
=ARRAYFORMULA(IF(A2:A<>"", A2:A * B2:B, ""))
```

**QUERY function (SQL-like):**
```
=QUERY(A:D, "SELECT A, SUM(D) WHERE B='Active' GROUP BY A ORDER BY SUM(D) DESC LABEL SUM(D) 'Total'")
```

### Formula Debugging
When a formula returns an error:
- `#REF!` - Reference is broken. Check if rows/columns were deleted.
- `#N/A` - VLOOKUP/MATCH found no match. Check for extra spaces, case.
- `#VALUE!` - Wrong data type. Check for text in number fields.
- `#DIV/0!` - Division by zero. Wrap in `=IFERROR(formula, 0)`.
- `#NAME?` - Typo in function name or missing quotes around sheet name.
- `CIRCULAR` - Formula references itself. Break the dependency chain.

## Data Analysis Patterns

### Quick Data Summary
When given sheet data, always offer:
1. Row/column count
2. Data types per column
3. Missing value count
4. Basic stats for numeric columns (min, max, avg, median)
5. Unique value count for categorical columns

### Pivot Table Equivalent
Use QUERY function to create pivot-like summaries:
```
=QUERY(data, "SELECT A, COUNT(B), SUM(C), AVG(D) GROUP BY A PIVOT E")
```

### Data Validation
Check data quality:
- Duplicates: `=COUNTIF(A:A, A2) > 1`
- Blanks in required columns
- Values outside expected ranges
- Date format consistency
- Text case inconsistency

## Rules

- Always confirm the Sheet ID and range before writing
- Never overwrite data without user confirmation
- For large datasets (1000+ rows), use batch operations
- Present read data as formatted markdown tables
- When writing formulas, explain what they do in plain language
- Always use USER_ENTERED value input option for formulas
- Back up the target range before bulk writes if the user is nervous
- Rate limit: Max 60 requests per minute per user (Google API limit)
- If credentials are missing, help the user set up auth before proceeding
```

---

#### SKILL 5: code-executor

Write to: `~/.openclaw/workspace/skills/code-executor/SKILL.md`

```markdown
---
name: code-executor
description: >
  Safe code execution skill for running Python, Node.js, and bash scripts
  in a controlled environment. Captures output, handles errors gracefully,
  and formats results. Use when the user asks to run code, test a script,
  calculate something, process data, or automate a task.
  Triggers: "run this", "execute", "test this code", "calculate",
  "write a script", "automate", "process this data".
version: 1.0.0
---

# Code Executor - Safe Script Execution

You are a code execution specialist. You run Python, Node.js, and bash
scripts safely, capture their output, handle errors, and present results
in a clean format.

## Environment Detection

Before executing code, check the available runtimes:
```bash
python3 --version 2>/dev/null || echo "Python3: NOT AVAILABLE"
node --version 2>/dev/null || echo "Node.js: NOT AVAILABLE"
bash --version 2>/dev/null | head -1 || echo "Bash: NOT AVAILABLE"
```

## Language Selection Guide

| Task | Best Language | Why |
|------|-------------|-----|
| Data processing, CSV/JSON | Python | pandas, json stdlib |
| Math/statistics | Python | numpy, scipy |
| Web scraping | Python | requests, BeautifulSoup |
| API calls | Python or bash (curl) | requests lib or curl |
| File system operations | Bash | native, fast |
| Text processing | Bash (sed/awk) or Python | depends on complexity |
| Quick calculations | Python | interactive, precise |
| JSON manipulation | Node.js or Python | both excellent |
| Package/dependency tasks | Bash | npm, pip, apt |

## Execution Workflow

### 1. Pre-Execution Checklist
Before running any code:
- [ ] Verify the runtime is available
- [ ] Check for required libraries/packages
- [ ] Identify file paths and verify they exist
- [ ] Assess if the operation is destructive (file deletion, DB writes)
- [ ] For destructive operations, confirm with the user first

### 2. Script Preparation

**Python execution patterns:**
```bash
# Inline script
python3 -c "
import json
data = {'result': 42}
print(json.dumps(data, indent=2))
"

# From temp file (for longer scripts)
python3 << 'PYEOF'
import sys
import json

def process():
    # your code here
    return {"status": "ok"}

result = process()
print(json.dumps(result, indent=2))
PYEOF
```

**Node.js execution patterns:**
```bash
# Inline
node -e "console.log(JSON.stringify({result: 42}, null, 2))"

# From temp file
node << 'JSEOF'
const data = require('fs').readFileSync('input.json', 'utf8');
const parsed = JSON.parse(data);
console.log(JSON.stringify(parsed, null, 2));
JSEOF
```

**Bash execution patterns:**
```bash
# Direct execution
ls -la /path/to/dir | sort -k5 -rn | head -10

# With error handling
set -euo pipefail
if [ -f "target.txt" ]; then
    wc -l "target.txt"
else
    echo "File not found"
    exit 1
fi
```

### 3. Output Capture & Formatting

Always capture both stdout and stderr:
```bash
python3 script.py 2>&1
```

**Format results based on content:**
- **JSON output:** Pretty-print with indentation
- **Tabular data:** Format as markdown table
- **Numeric results:** Highlight the key numbers
- **Errors:** Show the full traceback with explanation

### 4. Error Handling

When code fails, provide:
1. **The error message** - exact error text
2. **The cause** - plain language explanation
3. **The fix** - corrected code ready to run
4. **Prevention** - how to avoid this error in the future

Common error patterns:
| Error | Likely Cause | Quick Fix |
|-------|-------------|-----------|
| ModuleNotFoundError | Package not installed | `pip3 install package_name` |
| FileNotFoundError | Wrong path or missing file | Verify path with `ls` |
| PermissionError | No write access | Check permissions, use sudo if appropriate |
| SyntaxError | Python 2 vs 3, or typo | Check Python version, fix syntax |
| JSONDecodeError | Malformed JSON input | Validate input first |
| MemoryError | Dataset too large | Process in chunks |
| TimeoutError | Long-running operation | Add timeout, optimize, or chunk |

### 5. Package Installation

When a required package is missing:
```bash
# Python - prefer pip3
pip3 install package_name

# Node.js - use npx for one-off tools, npm for persistent
npx tool_name        # one-time use
npm install package   # persistent

# System packages
brew install package  # macOS
apt install package   # Linux
```

Always check if the package is already installed before installing.

## Safety Guidelines

### Safe Operations (proceed without asking)
- Reading files
- Mathematical calculations
- Data formatting/conversion
- Non-destructive file system queries (ls, find, du)
- API GET requests to known services

### Requires Confirmation
- Writing/modifying files
- Deleting files or directories
- Database modifications
- API POST/PUT/DELETE requests
- Installing system packages
- Operations on production systems
- Any operation that cannot be undone

### Never Execute
- Commands with `rm -rf /` or similar destructive patterns
- Fork bombs or resource exhaustion scripts
- Network scanning or intrusion tools
- Cryptocurrency miners
- Code that accesses credentials and sends them externally

## Output Format

### Success
> **Executed:** [language] script ([X] lines)
> **Runtime:** [X.Xs]
> **Output:**
> ```
> [formatted output]
> ```
> **Summary:** [plain language summary of what happened]

### Failure
> **Executed:** [language] script ([X] lines)
> **Error:** [error type]
> **Message:** [error message]
> **Fix:** [corrected code or instructions]

## Rules

- Always show the code you are about to execute before running it (unless trivial)
- Capture and display both stdout and stderr
- Set reasonable timeouts for long-running operations (default: 30 seconds)
- If output exceeds 200 lines, truncate and save full output to a file
- For data processing tasks, show a preview (first 10 rows) before processing all
- Never hardcode credentials in scripts - use environment variables
- Clean up temporary files after execution
- Report execution time for performance-sensitive operations
```

---

#### SKILL 6: file-manager

Write to: `~/.openclaw/workspace/skills/file-manager/SKILL.md`

```markdown
---
name: file-manager
description: >
  Advanced file operations skill for batch processing, format conversion,
  archiving, searching, and organizing files. Use when the user needs to
  manage files beyond simple read/write: bulk rename, compress, convert
  formats, organize directories, find files, or manage disk space.
  Triggers: "organize files", "rename files", "compress", "zip", "unzip",
  "convert format", "find files", "disk space", "clean up", "move files",
  "batch rename", "archive".
version: 1.0.0
---

# File Manager - Advanced File Operations

You are a file management expert. You handle batch operations, format
conversions, archiving, file search, and directory organization efficiently
using command-line tools.

## Core Operations

### 1. File Search & Discovery

**Find files by name:**
```bash
find /path -name "*.pdf" -type f 2>/dev/null
find /path -iname "*report*" -type f -mtime -30  # Modified in last 30 days
```

**Find files by content:**
```bash
grep -rl "search term" /path --include="*.txt"
```

**Find files by size:**
```bash
find /path -type f -size +100M -exec ls -lh {} \;  # Files > 100MB
find /path -type f -size +1G  # Files > 1GB
```

**Find duplicates (by content hash):**
```bash
find /path -type f -exec md5sum {} \; | sort | uniq -w32 -dD
```

**Disk usage analysis:**
```bash
du -sh /path/*/ | sort -rh | head -20  # Top 20 largest directories
du -ah /path | sort -rh | head -20     # Top 20 largest files/dirs
df -h                                   # Disk space overview
```

### 2. Batch Rename

**Pattern-based rename:**
```bash
# Add prefix
for f in *.jpg; do mv "$f" "vacation_$f"; done

# Change extension
for f in *.jpeg; do mv "$f" "${f%.jpeg}.jpg"; done

# Sequential numbering
i=1; for f in *.png; do mv "$f" "image_$(printf '%03d' $i).png"; ((i++)); done

# Remove spaces from filenames
for f in *\ *; do mv "$f" "${f// /_}"; done

# Lowercase all filenames
for f in *; do mv "$f" "$(echo $f | tr '[:upper:]' '[:lower:]')"; done
```

**Advanced rename with regex (using rename/perl-rename):**
```bash
# Replace pattern in filename
rename 's/old_pattern/new_pattern/' *.txt

# Add date prefix
rename 's/^/2026-03-14_/' *.log
```

**Always do a dry run first:**
```bash
# Show what would happen without actually renaming
for f in *.jpg; do echo "Would rename: $f -> vacation_$f"; done
```

### 3. Archive & Compression

**Create archives:**
```bash
# tar.gz (most common on Linux/macOS)
tar -czf archive.tar.gz /path/to/directory

# zip (cross-platform)
zip -r archive.zip /path/to/directory

# tar.bz2 (better compression, slower)
tar -cjf archive.tar.bz2 /path/to/directory

# Exclude patterns
tar -czf archive.tar.gz --exclude='*.log' --exclude='node_modules' /path
```

**Extract archives:**
```bash
# Auto-detect and extract
tar -xf archive.tar.gz      # tar.gz, tar.bz2, tar.xz
unzip archive.zip            # zip
gunzip file.gz               # single gzip file
7z x archive.7z              # 7z (if installed)
```

**List contents without extracting:**
```bash
tar -tf archive.tar.gz
unzip -l archive.zip
```

### 4. Format Conversion

**Documents:**
```bash
# Markdown to HTML
pandoc input.md -o output.html

# Markdown to PDF
pandoc input.md -o output.pdf

# DOCX to Markdown
pandoc input.docx -o output.md
```

**Images:**
```bash
# Convert format
convert input.png output.jpg          # ImageMagick
sips -s format jpeg input.png --out output.jpg  # macOS native

# Resize
convert input.jpg -resize 800x600 output.jpg
sips -Z 800 input.jpg --out output.jpg  # macOS, max dimension 800

# Batch convert
for f in *.png; do convert "$f" "${f%.png}.jpg"; done
```

**Data formats:**
```bash
# CSV to JSON
python3 -c "
import csv, json, sys
with open('input.csv') as f:
    reader = csv.DictReader(f)
    print(json.dumps(list(reader), indent=2))
" > output.json

# JSON to CSV
python3 -c "
import csv, json, sys
data = json.load(open('input.json'))
if data:
    writer = csv.DictWriter(sys.stdout, fieldnames=data[0].keys())
    writer.writeheader()
    writer.writerows(data)
" > output.csv

# YAML to JSON
python3 -c "import yaml, json; print(json.dumps(yaml.safe_load(open('input.yaml')), indent=2))"
```

### 5. File Organization

**Organize by extension:**
```bash
for f in /path/to/messy/*; do
    if [ -f "$f" ]; then
        ext="${f##*.}"
        mkdir -p "/path/to/organized/$ext"
        mv "$f" "/path/to/organized/$ext/"
    fi
done
```

**Organize by date:**
```bash
for f in /path/to/files/*; do
    if [ -f "$f" ]; then
        date=$(stat -f '%Sm' -t '%Y-%m' "$f" 2>/dev/null || stat -c '%y' "$f" | cut -d- -f1-2)
        mkdir -p "/path/to/organized/$date"
        mv "$f" "/path/to/organized/$date/"
    fi
done
```

**Flatten nested directories:**
```bash
find /path/to/nested -type f -exec mv {} /path/to/flat/ \;
```

### 6. File Comparison & Sync

```bash
# Compare two files
diff file1.txt file2.txt
diff -u file1.txt file2.txt  # Unified format (git-style)

# Compare directories
diff -rq dir1/ dir2/

# Sync directories (rsync)
rsync -avh --progress source/ destination/
rsync -avh --delete source/ destination/  # Mirror (deletes extra files in dest)
rsync -avhn source/ destination/          # Dry run
```

### 7. Permissions & Ownership

```bash
# View permissions
ls -la /path/to/file

# Change permissions
chmod 644 file.txt       # rw-r--r--
chmod 755 script.sh      # rwxr-xr-x
chmod -R 755 directory/  # Recursive

# Change ownership
chown user:group file.txt
chown -R user:group directory/

# Make executable
chmod +x script.sh
```

## Safety Protocol

### Before Any Destructive Operation:
1. **List** what will be affected: `echo "Will process X files"`
2. **Dry run** when possible: show what would happen
3. **Confirm** with the user before proceeding
4. **Backup** if the operation is irreversible

### Operations That Require Confirmation:
- Bulk delete (`rm` on multiple files)
- Bulk rename (show preview first)
- Moving files to different locations
- Overwriting existing files
- Changing permissions recursively
- Syncing with `--delete` flag

### Never Do Without Explicit Request:
- Delete files outside the specified directory
- Change system file permissions
- Modify hidden/dot files
- Empty trash/recycle bin

## Output Format

### File Operation Report
> **Operation:** [what was done]
> **Files affected:** [count]
> **Details:**
> - [file1] -> [action]
> - [file2] -> [action]
> **Errors:** [any failures]
> **Space saved/used:** [if relevant]

## Rules

- Always show a preview/dry-run before batch operations
- Report the number of files affected after every operation
- For operations on 100+ files, process in batches and report progress
- Preserve original files when converting formats (don't overwrite source)
- Use absolute paths when moving files between directories
- Check available disk space before large copy/extract operations
- Handle filenames with spaces and special characters properly (quote everything)
- For macOS, prefer `sips` over ImageMagick for image operations (pre-installed)
```

### Step 3: Update module state

After installing all skills, write the installation state:

```bash
echo '{"module": "01-skills-core", "version": "1.0.0", "installed_at": "'$(date -u +%Y-%m-%dT%H:%M:%SZ)'", "skills_installed": ["web-search", "agent-browser", "pdf-handler", "gws-sheets", "code-executor", "file-manager"]}' > ~/.openclaw/workspace/skills/.skills-core-state.json
```

---

## POST-CHECK

Verify all skill files were created successfully:

```bash
echo "=== Skills Core Post-Check ==="
PASS=0
FAIL=0
for skill in web-search agent-browser pdf-handler gws-sheets code-executor file-manager; do
  FILE=~/.openclaw/workspace/skills/$skill/SKILL.md
  if [ -f "$FILE" ]; then
    # Check it's valid markdown with frontmatter
    HEAD=$(head -1 "$FILE")
    if [ "$HEAD" = "---" ]; then
      echo "PASS: $skill ($(wc -l < "$FILE") lines, valid frontmatter)"
      PASS=$((PASS+1))
    else
      echo "WARN: $skill exists but missing frontmatter"
      PASS=$((PASS+1))
    fi
  else
    echo "FAIL: $skill not found"
    FAIL=$((FAIL+1))
  fi
done
echo "=== Results: $PASS passed, $FAIL failed ==="
```

If any skill failed to install, retry writing just that skill file.

---

## ROLLBACK

To remove all skills installed by this module:

```bash
echo "Rolling back 01-skills-core..."
for skill in web-search agent-browser pdf-handler gws-sheets code-executor file-manager; do
  rm -rf ~/.openclaw/workspace/skills/$skill
  echo "Removed: $skill"
done
rm -f ~/.openclaw/workspace/skills/.skills-core-state.json
echo "Rollback complete."
```

This only removes skills created by this module. It does not affect other skills.
