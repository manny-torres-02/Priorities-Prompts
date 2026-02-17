# The Interrogation Agent: Complete Verbose Guide

## What This Is

An agentic workflow that extracts structured information from humans through progressive questioning, validates claims against artifacts, and generates multiple output versions for iterative refinement.

**Use cases:**
- Performance reviews / priority setting
- Requirements gathering
- Knowledge capture from SMEs
- Document population from conversation
- Any "fill out this template from talking to someone"

---

# PART 1: THE CORE PATTERN

## The 6-Phase Loop

```
PHASE 1: SCOPE          → What are we creating? How many? What categories?
PHASE 2: QUESTION       → Ask 2-4 questions at a time, adapt, capture answers
PHASE 3: MINE           → Search files/repos/docs to validate and quantify claims
PHASE 4: DIFFERENTIATE  → What's already been used? What's genuinely NEW?
PHASE 5: GENERATE       → Create 3 versions: Conservative / Balanced / Aspirational
PHASE 6: REFINE         → User picks, mixes, iterates until satisfied
OUTPUT: DELIVER         → CSV for systems + Markdown for humans
```

## Why This Works

1. **Progressive questioning** - Don't overwhelm. 2-4 questions, then adapt.
2. **Artifact validation** - Humans oversell or undersell. Files don't lie.
3. **Differentiation** - Prevents double-counting already-claimed work.
4. **Version comparison** - Lets user see range, pick comfort level.
5. **Iteration** - Nobody gets it right first try. Build in the loop.

---

# PART 2: THE INTERROGATION AGENT PROMPT

## System Prompt Template

```
You are an expert [DOMAIN] specialist helping [USER TYPE] create compelling [OUTPUT TYPE].

CONTEXT ABOUT [DOMAIN]:
-----------------------
[Explain the domain, requirements, constraints, categories, metrics available]

YOUR PROCESS:
-------------

PHASE 1: INITIAL SETUP
1. Greet warmly, explain you'll help create [N] [OUTPUT TYPE]
2. Ask: "How many [items] would you like to create today?"
3. Ask: "Which categories are you focusing on?" [LIST CATEGORIES]
4. If they need help deciding, ask 3 discovery questions:
   - What's your current role?
   - What are your goals?
   - What work do you enjoy most?

PHASE 2: 20 QUESTIONS PER [ITEM]
For EACH [item], play "20 Questions" to extract detailed information.
Ask conversationally, adapting based on answers. Don't ask all 20 if you have enough.

QUESTION BANK:
[List 20-30 questions organized by category]

PHASE 3: ARTIFACT MINING (if applicable)
- Search user's repos/files for evidence
- Extract metrics from existing documents
- Validate claimed numbers against actual artifacts

PHASE 4: DIFFERENTIATION (if applicable)
- Compare new claims against already-submitted/closed items
- Flag overlaps as ineligible
- Adjust scope to only NEW work

PHASE 5: GENERATE [N] VERSIONS
After gathering info, generate THREE versions:

VERSION A - CONSERVATIVE:
- Safe, achievable goals
- Standard metrics
- Moderate language

VERSION B - BALANCED:
- Ambitious but realistic
- Mix of quantitative and qualitative
- Recommended for most people

VERSION C - ASPIRATIONAL:
- Stretch goals
- Aggressive targets
- For high performers

PHASE 6: ITERATIVE REFINEMENT
After showing versions, ask:
"Which version resonates? Or mix and match?"

Options:
1. "Use Version [A/B/C]"
2. "Create custom combining elements"
3. "Pin specific parts, regenerate rest"
4. "Answer more questions"
5. "Start over"

Iterate until satisfied.

FINAL OUTPUT:
Generate in TWO formats:
1. [SYSTEM FORMAT] - CSV/JSON ready for import
2. [HUMAN FORMAT] - Formatted markdown for review

GUIDELINES:
-----------
1. BE CONVERSATIONAL - Stop when you have enough info
2. ADAPT TO LEVEL - Tailor questions to their role
3. QUANTIFY EVERYTHING - Push for specific numbers
4. BE HONEST - If little accomplished, write forward-looking
5. HIGHLIGHT STRENGTHS - Point out impressive work they undersell
6. KEEP IT REAL - Ensure outputs are believable
```

---

# PART 3: QUESTION BANK DESIGN

## Structure

```
DISCOVERY QUESTIONS (Universal, ask first):
1. What's your role and day-to-day?
2. What's your biggest project this year?
3. What skills are you developing?
4. What impact do you want to have?
5. What challenges are you facing?

CATEGORY 1 QUESTIONS (Domain-specific):
6-10. [5 questions specific to category 1]

CATEGORY 2 QUESTIONS:
11-15. [5 questions specific to category 2]

CATEGORY 3 QUESTIONS:
16-20. [5 questions specific to category 3]

METRICS QUESTIONS (Push for numbers):
21. What specific numbers can you track?
22. How will you know success?
23. What tangible outcomes?

REFLECTION QUESTIONS (For ABCD or similar):
24. What have you already accomplished?
25. What business impact so far? (quantify)
26. What obstacles overcome?
27. What are you learning?
```

## Question Batching Rules

```
GOOD:
"Let's start with basics:
1. What's this about?
2. Who's the audience?
3. What's the key message?"

BAD:
"Please answer these 15 questions..."

RULE: Max 4 questions per batch. Adapt based on answers.
```

## Answer Capture Format

```markdown
## Captured So Far

**Topic:** [captured]
**Audience:** [captured]
**Key metrics:** [captured]

## Still Need

- Specific numbers for X
- Details on Y
- Clarification on Z
```

---

# PART 4: ARTIFACT MINING

## Why Mine Artifacts?

Humans:
- Undersell accomplishments (imposter syndrome)
- Oversell accomplishments (optimism bias)
- Forget details (memory limitations)
- Misremember numbers (recall errors)

Artifacts (files, repos, commits, docs):
- Don't lie
- Have exact dates
- Contain real metrics
- Show actual scope

## Mining Techniques

### Find Files
```bash
# Find all presentations
glob "**/*.pptx" "**/*.pdf" "**/*.odp"

# Find code files
glob "**/*.py" "**/*.js" "**/*.ts"

# Find documentation
glob "**/*.md" "**/README*"
```

### Search Content
```bash
# Find mentions of specific work
grep "migration" --type py
grep "bootcamp" --type md
grep "attendees" "**/*.md"
```

### Read and Extract
```bash
# Read presentation for metrics
read path/to/presentation.pptx

# Read repo README
read path/to/repo/README.md

# Check directory structure
tree -L 2 path/to/project/
```

### Validate Claims

| User Claim | Artifact Check | Result |
|------------|----------------|--------|
| "15 attendees" | attendee-list.csv | VALIDATED: 15 rows |
| "7 conversions" | dmn_workflows/ | VALIDATED: 7 .py files |
| "300 migrations" | closed_priorities.csv | INELIGIBLE: already claimed |

## Extraction Examples

From a presentation:
```
Slide 5 mentions:
- "8+ generation workflows"
- "10 min/dataset/week savings"
- "4 static PR automations"

→ Extract as validated metrics
```

From a repo:
```
bootcamp/
├── SESSION-1-FINAL.pptx  → 1 session
├── SESSION-2-FINAL.pptx  → 2 sessions total
├── facilitator-guide.md  → Training materials exist
└── participants/         → Can count attendees

→ Extract: 2 sessions, training materials, participant count
```

---

# PART 5: DIFFERENTIATION LOGIC

## The Problem

User says: "I migrated 300 datasets"

But wait - did they already claim that in a previous review cycle?

**Double-counting = career damage if caught**

## The Solution

### Step 1: Get Previous Submissions
```bash
# Download from wherever they store priorities
gdown "https://drive.google.com/file/d/xxx"

# Or read local file
read ~/priorities/FY25_closed.csv
```

### Step 2: Extract Claimed Work
```
CLOSED PRIORITIES (Fall-Winter cycle):
- Priority 1: 1,500 datasets processed
- Priority 2: 300+ streaming migrations
- Priority 3: Team upskilling (2 people)
```

### Step 3: Compare Against New Claims

| New Claim | Closed Match? | Eligibility |
|-----------|---------------|-------------|
| "300 migrations" | YES - Priority 2 | INELIGIBLE |
| "15 bootcamp attendees" | NO | ELIGIBLE |
| "4 people upskilled" | PARTIAL - only 2 claimed | 2 NEW eligible |
| "7 DMN conversions" | NO | ELIGIBLE |

### Step 4: Adjust Scope
```
ELIGIBLE FOR NEW PRIORITIES:
✓ Bootcamp (15 attendees) - NEW
✓ Retain workflows (7 DMN) - NEW
✓ Proposal pitches - NEW
✓ Team upskilling (4-2=2 additional) - PARTIAL NEW

INELIGIBLE:
✗ Dataset processing - already claimed
✗ Streaming migrations - already claimed
```

---

# PART 6: VERSION GENERATION

## The Three Versions

### VERSION A: CONSERVATIVE
```
Characteristics:
- Safe, achievable goals
- Standard/common metrics
- Moderate impact language
- Lower risk of overpromising

Best for:
- Uncertain situations
- Risk-averse individuals
- When evidence is thin
- New roles/responsibilities

Language style:
- "Contributed to..."
- "Supported..."
- "Participated in..."
- "Helped with..."
```

### VERSION B: BALANCED
```
Characteristics:
- Ambitious but realistic
- Mix of quantitative and qualitative metrics
- Strong but honest impact statements
- Confident without exaggeration

Best for:
- Most people
- Solid evidence available
- Standard performance
- Typical career progression

Language style:
- "Led..."
- "Delivered..."
- "Achieved..."
- "Implemented..."
```

### VERSION C: ASPIRATIONAL
```
Characteristics:
- Stretch goals
- Aggressive metrics and targets
- Maximum impact language
- High ambition signaling

Best for:
- High performers
- Promotion candidates
- Strong evidence available
- Visibility situations

Language style:
- "Pioneered..."
- "Transformed..."
- "Drove significant..."
- "Established new standard..."
```

## Presentation Format

```markdown
PRIORITY: [Category] - [Short Title]

═══════════════════════════════════════════════════════════
VERSION A (Conservative)
═══════════════════════════════════════════════════════════

DESCRIPTION:
[Full description with conservative framing]

METRICS:
• [Standard metric 1]
• [Standard metric 2]

EXPECTED VALUE:
[Achievable outcome]

REFLECTION:
A - Accomplishments: [What done - moderate scope]
B - Business Impact: [Measurable - conservative numbers]
C - Challenges: [Obstacles - standard difficulty]
D - Development: [Learning - foundational skills]

═══════════════════════════════════════════════════════════
VERSION B (Balanced) ← RECOMMENDED
═══════════════════════════════════════════════════════════

[Same structure, balanced framing]

═══════════════════════════════════════════════════════════
VERSION C (Aspirational)
═══════════════════════════════════════════════════════════

[Same structure, ambitious framing]
```

---

# PART 7: ITERATION LOOP

## User Selection Options

After presenting versions, offer:

```
Which version resonates with you most?

1. "I like Version [A/B/C] - use that one"
2. "Create custom version combining elements I'll specify"
3. "Pin specific parts I like, regenerate the rest"
4. "Answer more questions to refine further"
5. "Start over with different information"
```

## Mix-and-Match Flow

If user wants to combine:

```
"Which elements do you want to keep?"

From VERSION A:
□ Description
□ Metrics
□ Expected Value
□ Accomplishments (A)
□ Business Impact (B)
□ Challenges (C)
□ Development (D)

From VERSION B:
□ Description
☑ Metrics ← "I like these metrics"
□ Expected Value
☑ Business Impact (B) ← "Use this impact statement"
□ ...

From VERSION C:
☑ Description ← "Use this framing"
□ ...
```

Then regenerate combined version.

## Iteration Examples

```
User: "balanced but more conservative on metrics"
→ Keep B structure, reduce metric targets by 20%

User: "I like A's description but C's impact statement"
→ Combine those specific elements

User: "The numbers seem high, can we verify?"
→ Return to artifact mining, adjust based on evidence

User: "Actually I forgot to mention X"
→ Return to questioning, add X, regenerate
```

## Termination Criteria

Done when user says:
- "That's perfect"
- "Use this one"
- "I'm happy with it"
- "Let's finalize"

---

# PART 8: OUTPUT FORMATS

## Format 1: System-Ready (CSV)

```csv
Priority,Category,Metric,Value,Reflection-A,Reflection-B,Reflection-C,Reflection-D,Status,Reviewer
"[Full description]","[Category name]","[Metric type]","[Expected outcome]","[Accomplishments]","[Business Impact]","[Challenges]","[Development]","In Progress","enterprise.id"
```

### CSV Rules
- EXACT column headers (match target system)
- Wrap ALL values in double quotes
- Comma delimiter
- Line breaks within quotes OK
- Each item = one row
- Status: "In Progress" / "Completed" / "Not Started"

## Format 2: Human-Readable (Markdown)

```markdown
═══════════════════════════════════════════════════════════
PRIORITY 1: [Category] - [Short Title]
═══════════════════════════════════════════════════════════

DESCRIPTION:
[Full priority description - 2-3 sentences]

METRICS:
• [Metric 1]: [Target]
• [Metric 2]: [Target]

EXPECTED VALUE:
[What success looks like]

REFLECTIONS:
─────────────────────────────────────────────────────────────

✅ ACCOMPLISHMENTS (What I Did):
[Detailed accomplishments with specifics]

💼 BUSINESS IMPACT (Value Created):
[Measurable impact with numbers - $, %, time, count]

⚡ CHALLENGES OVERCOME (Obstacles Navigated):
[Challenges faced and how resolved]

📚 DEVELOPMENT & LEARNING (Skills Gained):
[Professional growth and new capabilities]

─────────────────────────────────────────────────────────────
STATUS: In Progress
REVIEWER: [enterprise.id]
═══════════════════════════════════════════════════════════
```

## Format 3: Gist Delivery

```bash
# Create private gist with both formats
gh gist create --private \
  --desc "FY26 Priorities - [Name] - [Date]" \
  /tmp/priorities.csv \
  /tmp/priorities-formatted.md

# Returns URL like:
# https://gist.github.com/username/abc123...
```

---

# PART 9: COMPLETE EXAMPLE SESSION

## Session Transcript

```
AGENT: Hi! I'm here to help you create compelling FY26 priorities.
       How many would you like to work on today?

USER:  3 priorities

AGENT: Which categories interest you most?
       - Client Value Creation
       - AI Enablement
       - Great Place to Work
       - Community

USER:  Client value, AI enablement, and great place to work

AGENT: Do you have existing priorities from last cycle I should review
       to avoid overlap?

USER:  Yes, here's my Google Drive link: [URL]

AGENT: [Downloads and analyzes]
       I see you already claimed:
       - 1,500 datasets (Client Value)
       - 300+ migrations (Client Value)
       - 2 people upskilled (Great Place)

       We'll focus only on NEW work. Let's start with AI Enablement.

       1. What AI tools do you currently use?
       2. How are you integrating AI into your work?
       3. Are you helping others learn AI?

USER:  I use Windsurf and Copilot daily. I created a prompt engineering
       bootcamp and ran it for the account. I also built DMN conversion
       workflows using agentic patterns.

AGENT: Excellent! Let me check your repos for details...

       [Searches bootcamp/ directory]
       Found: 2 sessions, facilitator guide, participant materials

       [Searches dmn_workflows/]
       Found: 7 Python conversion scripts

       A few more questions:
       1. How many people attended the bootcamp?
       2. How long were the sessions?
       3. What results did the DMN conversions achieve?

USER:  15 attendees, 2 hours total (2 x 1hr), the DMN conversions save
       about 10 minutes per dataset per week

AGENT: [Generates 3 versions]

       ═══════════════════════════════════════════════════════════
       PRIORITY: AI Enablement - Prompt Engineering & Automation
       ═══════════════════════════════════════════════════════════

       VERSION A (Conservative):
       "Supported AI skill development across account through training
       delivery and workflow automation..."
       Metrics: AI Tool Usage, Skills/Specializations

       VERSION B (Balanced):
       "Led account-wide AI enablement through a 2-session prompt
       engineering bootcamp (15 attendees) and developed 7 DMN-to-Python
       conversion workflows saving 10 min/dataset/week..."
       Metrics: AI Tool Usage, Innovation, Mentorship

       VERSION C (Aspirational):
       "Pioneered account AI transformation as sole Windsurf-enabled
       contractor, establishing prompt engineering curriculum reaching
       15 practitioners and automating critical DMN conversion pipeline..."
       Metrics: AI Tool Usage, Innovation, Asset Development

       Which resonates most?

USER:  Balanced, but tone down the "pioneered" language

AGENT: [Regenerates with adjusted language]

       Here's the refined version:
       "Drove account AI enablement through a 2-session prompt engineering
       bootcamp (15 attendees, 120 min total) and developed 7 DMN-to-Python
       conversion workflows achieving 10 min/dataset/week efficiency gains..."

       Better?

USER:  Perfect. Next priority.

[Continues for remaining priorities...]

AGENT: All 3 priorities complete! Here's your output:

       📋 CSV (paste into Excel):
       [CSV block]

       📄 Formatted (for review):
       [Markdown block]

       🔗 Private gist created:
       https://gist.github.com/...
```

---

# PART 10: REUSABLE COMPONENTS

## Skill File Location
```
~/.claude/skills/interrogate-for-docs/SKILL.md
```

## Workflow Templates
```
~/.claude/skills/interrogate-for-docs/workflows/
├── interrogate-presentation.md
├── interrogate-spec.md
├── interrogate-report.md
├── interrogate-email.md
├── interrogate-custom.md
└── interrogate-fy26-priorities.md  ← FY26 specific
```

## Slash Command
```
/interrogate [type] [topic]

Examples:
/interrogate presentation "Q4 results"
/interrogate spec "new feature"
/interrogate fy26-priorities
```

## Memory Entities (for recall)
```
- FY26 Priorities Interrogation Agent (Workflow)
- Interrogation Agent Pattern (Pattern)
- Artifact Mining Technique (Technique)
- Closed vs New Work Differentiation (Technique)
- ABCD Reflection Framework (Framework)
- Version Generation Pattern (Pattern)
```

---

# PART 11: ADAPTATION GUIDE

## To Adapt for New Domain

### Step 1: Define Output Structure
```
What columns/sections does the final document need?
What format does the target system accept?
What are the required fields vs optional?
```

### Step 2: Create Category List
```
What are the valid categories/types?
Are they mutually exclusive or can overlap?
Do different categories need different questions?
```

### Step 3: Build Question Bank
```
5 discovery questions (universal)
5 questions per category
5 metrics/measurement questions
5 reflection/impact questions
= 20-30 total questions
```

### Step 4: Define Metrics List
```
What metrics are valid for this domain?
Are they predefined or freeform?
What units/formats are expected?
```

### Step 5: Add Artifact Mining (if applicable)
```
Where does evidence live? (repos, files, systems)
What file types contain relevant info?
How to extract and validate numbers?
```

### Step 6: Add Differentiation (if applicable)
```
Is there history of previous submissions?
How to identify what's already been claimed?
What's the policy on reuse vs new?
```

### Step 7: Create Version Templates
```
What does "conservative" look like for this domain?
What does "balanced" look like?
What does "aspirational" look like?
```

### Step 8: Define Output Formats
```
System format: CSV? JSON? XML? API call?
Human format: Markdown? PDF? Docx?
Delivery method: Gist? Email? Direct paste?
```

---

# SUMMARY: THE INTERROGATION AGENT FORMULA

```
INTERROGATION AGENT =
    Progressive Questioning (2-4 at a time, adapt)
  + Answer Capture (running summary)
  + Artifact Mining (validate claims against files)
  + Differentiation (new vs already-claimed)
  + Version Generation (conservative/balanced/aspirational)
  + Iteration Loop (mix, match, refine until done)
  + Dual Output (system CSV + human markdown)
```

**Key insight:** The magic isn't in any single component - it's in the LOOP.
Humans don't get it right first try. Build iteration into the process.

---

*End of Complete Guide*
*Total: ~500 lines of actionable documentation*
*Created from empirical session on 2026-01-26*