---
name: hypothesis-driven-feature
description: Define features using hypothesis-driven development. Use when the user wants to define a new feature, validate a product idea, write a hypothesis for a feature, break down a feature into tasks, map a user flow, or plan how to measure feature success. Also trigger when users mention product discovery, feature definition, MVP scoping, or lean product development.
---

# Hypothesis-Driven Feature Definition

A 5-step guided process that takes a raw idea and produces a fully defined feature — hypothesis, value analysis, tasks, UX flow, and validation metrics.

## When to Use This Skill

- User wants to define a new feature or product idea
- User has a hypothesis they want to structure and validate
- User needs to break down a feature into actionable tasks
- User wants to map a user journey or workflow for a feature
- User wants to know how to measure if a feature succeeds
- User mentions "hypothesis", "feature definition", "product discovery", "MVP", or "lean"

## How This Skill Works

This skill runs as a **sequential pipeline**. Each step produces a document that feeds into the next. You can start at any step if the user already has prior documents.

```
Step 1 → Step 2 → Step 3 → Step 4 → Step 5
Hypothesis → Value → Tasks → UX Flow → Metrics
```

## Step-by-Step Process

### Step 1: Hypothesis Formulation

**Goal**: Transform a raw idea into a testable hypothesis.

**Ask the user for**: Their raw idea, problem, or opportunity (brain dump style — messy is fine).

**Then follow this process**:

1. Analyze the brain dump. Identify the core idea, problems, target users, and implicit assumptions.
2. Ask 1-3 clarifying questions at a time. Work through: Problem → Persona → Proposed Action → Expected Outcome → Measurable Signal.
3. Surface assumptions explicitly. Ask the user to validate or challenge them.
4. Ensure the hypothesis is falsifiable — if it can't be proven wrong, it's not a hypothesis.
5. Confirm direction with the user before drafting.

**Output a document with these sections**:

1. **Problem Statement** — What problem, who has it, how they deal with it now, evidence it's real
2. **Target Persona** — Who specifically, key characteristics, why they're the right first audience
3. **Hypothesis Statement** — Format: "We believe that [doing X] for [persona Y] will result in [outcome Z], as measured by [metric M]"
4. **Key Assumptions** — List each with High/Medium/Low confidence. Flag critical assumptions that would invalidate the hypothesis if wrong
5. **Success Criteria** — Specific metrics, thresholds, timeframe
6. **Failure Criteria** — What proves it wrong, when to pivot/abandon
7. **Scope Boundaries** — IN scope, OUT of scope, known constraints

**Reference**: Read `01-Hypothesis/Guided-Hypothesis-Formulation.md` for the full detailed prompt.

---

### Step 2: Value Analysis

**Goal**: Evaluate whether the hypothesis is worth pursuing.

**Requires**: Hypothesis document from Step 1. Optionally: business context (OKRs, strategy, constraints).

**Then follow this process**:

1. Analyze the hypothesis document. Extract problem, persona, expected outcome, assumptions.
2. Score across 5 dimensions (1-10 each):
   - **User Impact** (Reach × Intensity) — how many users, how much improvement
   - **Business Impact** — revenue, retention, cost reduction, competitive advantage
   - **Strategic Alignment** — alignment with OKRs, future opportunities, product focus
   - **Confidence Level** — evidence quality, assumption validation status
   - **Effort Estimate** — complexity (S/M/L/XL), dependencies, timeline, maintenance
3. Calculate composite score: (User + Business + Strategic) × Confidence ÷ Effort, normalized to 1-100.
4. Identify top 3-5 risks with likelihood and impact ratings.
5. Consider opportunity cost — what else could be built with the same effort?
6. Deliver a clear recommendation: **Proceed** / **Validate First** / **Pivot** / **Park**.

**Output a document with these sections**:

1. **Hypothesis Summary**
2. **Value Dimensions** (each scored 1-10 with justification)
3. **Composite Score** (1-100 with interpretation)
4. **Risk Matrix** (top risks with likelihood/impact and mitigation)
5. **Opportunity Cost**
6. **Recommendation** (with clear reasoning)

**Reference**: Read `02-Value-Analysis/Guided-Value-Analysis.md` for the full detailed prompt.

---

### Step 3: Task Breakdown

**Goal**: Decompose the feature into clear, simple tasks that describe what it must do.

**Requires**: Hypothesis document + Value Analysis.

**Then follow this process**:

1. Analyze both documents. Understand the scope, assumptions, and which assumptions need validation.
2. Frame every task as **user behavior** — "User can filter results by date" not "Add date picker component."
3. Prioritize by hypothesis validation importance:
   - **P0**: Critical for hypothesis validation (must have)
   - **P1**: Important for a complete experience
   - **P2**: Nice-to-have enhancements
4. Write acceptance criteria in **Given-When-Then** format for every task.
5. Map dependencies between tasks. Identify the critical path.
6. Guard scope — if something isn't needed to validate the hypothesis, flag it as post-validation.

**Output a document with these sections**:

1. **Feature Summary** — one sentence, hypothesis it validates
2. **Task List by Priority** — for each task:
   - Description (what the user/system does)
   - Persona (who does this)
   - Acceptance Criteria (Given-When-Then)
   - Priority (P0/P1/P2 with justification)
   - Dependencies
3. **Dependency Map** — critical path and parallelization opportunities
4. **Scope Summary** — task counts by priority, effort range for P0
5. **Open Questions**

**Reference**: Read `03-Task-Breakdown/Guided-Task-Breakdown.md` for the full detailed prompt.

---

### Step 4: UX Flow

**Goal**: Map the complete user journey — screen by screen, action by action.

**Requires**: Hypothesis + Value Analysis + Task Breakdown.

**Important**: This is NOT visual design. Describe what happens, not how it looks. Think screenplay, not painting.

**Then follow this process**:

1. Map each task to a point in the user flow. Every task must appear somewhere.
2. Identify entry points — how does the user get to this feature?
3. Map the **happy path** first (everything goes right), then layer in errors and edge cases.
4. For each screen/state, describe:
   - What the user sees (information, data, available actions)
   - What the user can do (primary action, secondary actions, navigation)
   - What happens next (transitions, system response, feedback)
   - State variations (empty, loading, populated, error)
5. Mark decision points clearly — what happens for each choice.
6. Use **Mermaid syntax** for flow diagrams.
7. Consider: empty states, loading states, error recovery, browser back button, session timeout.

**Output a document with these sections**:

1. **Flow Overview** — purpose, persona, entry points, overview Mermaid diagram
2. **Screen/State Inventory** — all screens listed with task references
3. **Detailed Flow** (per screen):
   - Purpose, entry conditions
   - Information displayed (hierarchy, dynamic vs static)
   - Available actions (primary, secondary, navigation)
   - State variations (empty, loading, populated, error)
   - Transitions (on action → go to screen X)
4. **Decision Points** — branching logic with Mermaid diagrams
5. **Error Handling Summary** — error types, messaging approach, recovery patterns
6. **Edge Cases** — uncommon but must-handle scenarios
7. **Flow Metrics** — where to instrument analytics, drop-off risk points

**Reference**: Read `04-UX-Flow/Guided-UX-Flow.md` for the full detailed prompt.

---

### Step 5: Validation & Metrics

**Goal**: Define exactly how you'll know if the hypothesis was right or wrong.

**Requires**: All four previous documents.

**Then follow this process**:

1. Define a metric hierarchy:
   - **1 Primary Metric** — directly tests the hypothesis
   - **2-3 Secondary Metrics** — supporting signals
   - **1-2 Guardrail Metrics** — things that must NOT degrade
2. Design the validation experiment (A/B test, fake door, cohort analysis, etc.) based on available data volume.
3. Be honest about statistical limitations — if there aren't enough users for an A/B test, say so.
4. Set measurement timeframes and thresholds.
5. Create a decision framework — what action does each result trigger?

**Output a document with these sections**:

1. **Hypothesis Recap** — one sentence + success/failure definitions
2. **Metric Hierarchy**:
   - Primary (name, formula, baseline, target, why this metric)
   - Secondary (2-3 supporting metrics)
   - Guardrail (1-2 must-not-degrade metrics)
3. **Instrumentation Plan** — events to track mapped to UX flow screens
4. **Experiment Design** — method, sample size, duration, control vs treatment
5. **Timeline** — instrumentation → start → checkpoints → final evaluation
6. **Decision Framework**:
   - Metric hits target + guardrails hold → proceed
   - Metric hits target + guardrails degrade → investigate
   - Metric misses target → pivot/park
   - Inconclusive → extend/redesign experiment
7. **Learning Plan** — what to learn regardless of outcome

**Reference**: Read `05-Validation-Metrics/Guided-Validation-Metrics.md` for the full detailed prompt.

---

## General Rules for All Steps

1. **Always ask first, draft later** — gather information through 1-3 questions at a time before writing any document.
2. **Don't repeat yourself** — if information exists in a previous document, reference it, don't re-ask.
3. **Check in before transitions** — confirm direction with the user before moving to the next section or step.
4. **Be direct** — push back on vague answers, challenge optimism, surface risks.
5. **Reference across documents** — use "Ref Task T-03", "Ref Screen S-02" to maintain traceability.
6. **Keep documents concise** — 1-2 pages each, scannable, actionable.
