---
name: interrogate-for-docs
description: Extract information from user through structured questioning to populate documents, slides, specs, or any template. Use when gathering requirements, filling templates, or capturing knowledge from conversation.
---

<essential_principles>
## How Interrogation Works

This skill extracts structured information through conversational questioning, then outputs to a target format.

### Core Pattern

```
1. Identify target document type
2. Load question template for that type
3. Ask questions progressively (not all at once)
4. Capture answers in structured format
5. Generate output document
```

### Interrogation Styles

**Rapid-fire**: Quick single-answer questions
```
What's the project name? → "OneStream Migration"
Who's the audience? → "C-level executives"
```

**Exploratory**: Open-ended, follow-up based
```
Tell me about the project... → [long response]
You mentioned X, can you elaborate? → [clarification]
```

**Structured**: Category by category
```
Let's cover BACKGROUND first:
- What problem does this solve?
- Who experiences this problem?
- What's the current state?

Now SOLUTION:
- What's your approach?
...
```

### Question Batching

Ask 2-4 questions at a time max. More overwhelms.

**Good:**
```
Let's start with basics:
1. What's this presentation about?
2. Who's the audience?
3. What's the key message they should leave with?
```

**Bad:**
```
Answer all 15 of these questions...
```

### Answer Capture

Track answers in a running summary:

```markdown
## Captured So Far

**Topic:** OneStream Convergence
**Audience:** Bank leadership
**Key message:** Accenture delivers 30-50% acceleration
**Duration:** 15 minutes

## Still Need
- Specific metrics/numbers
- Case study details
- Call to action
```
</essential_principles>

<intake>
What type of document are you trying to create?

1. **Presentation/slides** - Extract content for deck
2. **Technical spec** - Gather requirements for spec doc
3. **Report/summary** - Capture insights for written report
4. **Email/communication** - Draft message from conversation
5. **Custom template** - You provide the structure
6. **FY26 Priorities** - Accenture performance priorities with ABCD reflections

**Also tell me:** What's the general topic/context?
</intake>

<routing>
| Response | Workflow |
|----------|----------|
| 1, "presentation", "slides", "deck" | `workflows/interrogate-presentation.md` |
| 2, "spec", "technical", "requirements" | `workflows/interrogate-spec.md` |
| 3, "report", "summary", "document" | `workflows/interrogate-report.md` |
| 4, "email", "message", "communication" | `workflows/interrogate-email.md` |
| 5, "custom", "template" | `workflows/interrogate-custom.md` |
| 6, "priorities", "fy26", "performance" | `workflows/interrogate-fy26-priorities.md` |

**After identifying type, begin questioning immediately.**
</routing>

<question_bank>
## Universal Opening Questions

**Context:**
- What's this about in one sentence?
- Who is the audience?
- What should they think/feel/do after?

**Content:**
- What are the 3 main points?
- What evidence/data supports this?
- What's the story arc? (problem → solution → result)

**Constraints:**
- How long/how many pages/slides?
- Any required sections or format?
- What tone? (formal, casual, technical)
</question_bank>

<output_format>
## Captured Information Format

After interrogation, output structured data:

```markdown
# Document Brief: [Title]

## Metadata
- **Type:** Presentation
- **Audience:** [who]
- **Length:** [constraint]
- **Tone:** [style]

## Core Message
[One sentence takeaway]

## Structure
1. **Section 1:** [title]
   - Point A
   - Point B
2. **Section 2:** [title]
   ...

## Key Data/Evidence
- Metric 1: [value]
- Metric 2: [value]
- Quote/testimonial: [text]

## Raw Notes
[Verbatim captures from conversation]
```

This can then feed into `/create-presentation` or `/manage-odp`.
</output_format>

<success_criteria>
Interrogation complete when:
- Core message clearly captured
- Audience and purpose defined
- All required sections have content
- User confirms "that captures it"
- Output ready to feed into document generation
</success_criteria>