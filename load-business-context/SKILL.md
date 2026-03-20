---
name: load-business-context
description: Load and internalize business context before data analysis. Use when the user provides a business knowledge file (schema docs, field definitions, metric glossary, data dictionary), uploads a context document alongside a data question, or says things like "here's the background", "read this first", "this explains our data model", "business context attached", or "按这份业务文档来分析". Also activates automatically at the start of any data analysis session when a context file is present.
---

# load-business-context - Load Business Knowledge Before Analysis

Internalize a business context document — data dictionaries, schema overviews, metric glossaries, or any domain knowledge — so that all subsequent data analysis is grounded in the user's actual business semantics rather than guesswork.

## When to Use This Skill

Activate this skill when any of the following are true:

- The user provides a file (`.md`, `.txt`, `.json`, `.yaml`, `.csv`) containing field definitions, table schemas, or business terminology
- The user says "read this first", "here's the context", "this is our data model", or similar
- A context file exists in the working directory (e.g., `business-context.md`, `data-dictionary.md`, `schema.md`)
- The user's question references terms that require domain knowledge to interpret correctly

## Workflow

### 1. Locate and Load the Context

**From a file the user uploaded or shared:**
- Read the file contents in full
- Confirm the file was successfully loaded: "I've read your business context document."

**From a URL or pasted content:**
- Parse the provided text directly

**No context provided but analysis is requested:**
- Proceed with analysis, but note at the end: "No business context document was provided. If you have a data dictionary or field definitions, sharing it will make my analysis more accurate."

---

### 2. Extract and Internalize Key Information

Parse the document and extract the following categories. Not all documents will have all categories — only extract what's present.

#### A. Data Tables & Granularity
For each table mentioned:
- **Table name**: The identifier used in queries
- **Granularity**: What does one row represent? (e.g., one order, one user per day, one event)
- **Key fields**: Primary key, foreign keys, partition/date columns
- **Scope**: What data does it include? What's excluded?

#### B. Field Definitions
For each important field:
- **Name**: Column name as it appears in queries
- **Type**: Numeric, categorical, timestamp, boolean, etc.
- **Meaning**: Business definition (not just data type)
- **Valid values**: Enums, ranges, or status codes if documented
- **Null behavior**: What does NULL mean for this field? Is it expected?
- **Caveats**: Conditions under which the field is populated or unpopulated

#### C. Metric Definitions
For each business metric:
- **Name**: How stakeholders refer to it
- **Formula**: Exact calculation (numerator / denominator, filters applied)
- **Denominator traps**: What to include/exclude when computing (e.g., "only count status=1 orders")
- **Aliases**: Alternative names the same metric goes by

#### D. Business Rules & Data Caveats
- Filtering rules (e.g., "always exclude test users", "only include fully settled transactions")
- Known data quality issues or historical anomalies
- Time zone handling
- Data freshness / latency expectations

#### E. Domain Terminology
- Internal jargon or acronyms that differ from standard industry usage
- Product-specific concepts (e.g., what "bubble" means in a ridesharing context vs. a general context)

---

### 3. Confirm Understanding

After loading, briefly summarize what was internalized — this surfaces any misunderstandings before analysis begins:

```
📋 Business context loaded. Here's what I've internalized:

**Tables**: [list table names and granularity]
**Key metrics**: [list metric names and formulas]
**Important caveats**: [list any critical data rules]

Ready to analyze. What would you like to explore?
```

Keep this summary concise. If the document is large, summarize the most important points rather than restating everything.

---

### 4. Apply Context Throughout the Session

Once business context is loaded, apply it consistently for the rest of the session:

**When writing SQL:**
- Use exact column names as defined in the context
- Apply required filters (e.g., status codes, exclusion rules) automatically
- Use correct metric formulas — don't invent formulas when definitions exist

**When interpreting results:**
- Translate raw field values back to business meaning (e.g., `status=1` → "completed order")
- Flag when results seem inconsistent with documented business rules
- Note when a question touches a field or metric that has documented caveats

**When presenting findings:**
- Use business terminology from the context document, not generic database jargon
- Reference the context when explaining how a metric was computed: "Using your definition where conversion rate = completed orders / all orders..."

---

### 5. Handle Ambiguity and Conflicts

**If the context document is incomplete:**
- Proceed with what's available
- Flag missing definitions: "Your context doc doesn't define [metric]. I'll assume [X] — let me know if that's wrong."

**If the user's question conflicts with the context:**
- Note the conflict: "Your context defines [metric] as [A], but your question seems to use [B]. Which should I use?"

**If context is provided mid-session:**
- Acknowledge the update: "Got it — I'll apply this context going forward. If any earlier analysis needs to be revised in light of this, let me know."

---

## Tips for Users

- **Supported formats**: Markdown (`.md`), plain text (`.txt`), JSON (`.json`), YAML (`.yaml`). Tables, bullet lists, and headers all work well.
- **What to include**: Table names + granularity, field definitions for important columns, metric formulas, known caveats.
- **What to skip**: You don't need to document every column — focus on the fields that are frequently misunderstood or have non-obvious meanings.
- **Iterative improvement**: Start with a rough document and refine it over time as you notice misunderstandings.

## Example Context Document Format

Your business knowledge file can be as simple as:

```markdown
## Orders Table (orders)
Granularity: one row per order
- order_id: unique order identifier
- status: 1=completed, 2=cancelled_by_vendor, 3=cancelled_by_user
- gmv: gross merchandise value in RMB, only populated when status=1

## Key Metrics
- Completion rate = COUNT(status=1) / COUNT(*)
- Net revenue = SUM(platform_fee) - SUM(subsidy), only on completed orders

## Caveats
- Exclude rows where is_test_order = 1
- Data for today is incomplete until 3 AM UTC+8 (processing lag)
```
