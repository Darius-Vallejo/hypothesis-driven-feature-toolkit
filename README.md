# Hypothesis-Driven Feature Definition Toolkit

A collection of AI prompt templates that guide you from a **raw idea** to a **fully defined feature** using hypothesis-driven development. Each step builds on the previous one, creating a chain of documents that ensure you're building the right thing — not just building something.

## The Problem

Most features start as vague ideas and jump straight to implementation. Teams build first and validate later (or never). This leads to wasted effort, bloated products, and features nobody uses.

## The Approach

This toolkit applies the **scientific method to product development**. Every feature starts as a hypothesis that must be validated. The process forces you to think critically about value, scope, and measurement before writing a single line of code.

## The Flow

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  01 - Hypothesis │────▶│ 02 - Value      │────▶│ 03 - Task       │
│  Formulation     │     │ Analysis        │     │ Breakdown       │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                         │
                        ┌─────────────────┐     ┌────────▼────────┐
                        │ 05 - Validation  │◀────│ 04 - UX Flow   │
                        │ & Metrics        │     │                 │
                        └─────────────────┘     └─────────────────┘
```

### Step 1: [Hypothesis Formulation](./01-Hypothesis/)
Transform a raw idea into a **structured, testable hypothesis**. Define the problem, the persona, and what you expect to happen.

> *"We believe that [action] for [persona] will result in [outcome], as measured by [metric]"*

### Step 2: [Value Analysis](./02-Value-Analysis/)
Evaluate the hypothesis across **5 dimensions**: user impact, business impact, strategic alignment, confidence, and effort. Get a clear score and a recommendation: proceed, validate first, pivot, or park.

### Step 3: [Task Breakdown](./03-Task-Breakdown/)
Decompose the feature into **clear, behavioral tasks** with acceptance criteria. No technical jargon — just what the feature does, prioritized by what's critical to test the hypothesis.

### Step 4: [UX Flow](./04-UX-Flow/)
Map the **complete user journey** — screen by screen, action by action. Describe what the user sees, does, and decides at each point. Not visual design, but a clear screenplay of the experience.

### Step 5: [Validation & Metrics](./05-Validation-Metrics/)
Define **exactly how you'll know** if the hypothesis was right. Set metrics, design the experiment, and create a decision framework for what to do with the results.

## How to Use

### Quick Start

1. **Pick a step** — start with Step 1 (recommended) or jump to any step if you already have prior documents
2. **Copy the prompt** — open the `Guided-*.md` file in the step's folder
3. **Fill in the inputs** — replace the placeholder sections with your content
4. **Paste into your AI model** — works with Claude, GPT-4, Gemini, or any large context model
5. **Engage in the conversation** — the AI will ask 1-3 questions at a time to build the document
6. **Feed the output forward** — paste each step's output into the next step's input

### Model Recommendations

These prompts work best with **large context window models** since they involve iterative conversations:

| Model | Recommended |
|-------|-------------|
| Claude (Opus / Sonnet) | Excellent |
| GPT-4 / GPT-4o | Excellent |
| Gemini Pro / Ultra | Excellent |
| Smaller models | May lose context in longer conversations |

### Tips for Best Results

- **Be messy in your brain dump** — the AI will structure it for you
- **Don't skip steps** — each step catches things the previous one missed
- **Challenge the AI** — if something doesn't feel right, push back
- **Run the loop** — if validation shows the hypothesis was wrong, that's a win. Start over with new learning.

## Project Structure

```
Skills/
├── README.md                              ← You are here
├── toolkit.skill.json                     ← Manifest: import this to load all skills
├── skill-schema.json                      ← JSON Schema for .skill.json validation
├── LICENSE
├── .gitignore
├── 01-Hypothesis/
│   ├── README.md                          ← What this step does
│   └── Guided-Hypothesis-Formulation.md   ← The prompt template
├── 02-Value-Analysis/
│   ├── README.md
│   └── Guided-Value-Analysis.md
├── 03-Task-Breakdown/
│   ├── README.md
│   └── Guided-Task-Breakdown.md
├── 04-UX-Flow/
│   ├── README.md
│   └── Guided-UX-Flow.md
└── 05-Validation-Metrics/
    ├── README.md
    └── Guided-Validation-Metrics.md
```

## The `.skill.json` Manifest

The `toolkit.skill.json` file is the **entry point** for the entire toolkit. When you import the zip or clone the repo, any tool or agent that reads this file gets:

- **Toolkit metadata** — name, version, author, tags
- **Pipeline definition** — the ordered flow of skills
- **Skill registry** — each skill with its path, inputs, outputs, role, and sections
- **Input/output mapping** — which skill feeds into which, with source references
- **Usage instructions** — how to run the pipeline and recommended models

### How It Works

```
Import .zip / Clone repo
        │
        ▼
  Read toolkit.skill.json
        │
        ▼
  Discover 5 skills in order
        │
        ▼
  Load each skill's prompt from its "path"
        │
        ▼
  Chain inputs → outputs across the pipeline
```

### Validating the Manifest

The `skill-schema.json` file provides a JSON Schema for validation:

```bash
# Using ajv-cli
npx ajv validate -s skill-schema.json -d toolkit.skill.json

# Using check-jsonschema
check-jsonschema --schemafile skill-schema.json toolkit.skill.json
```

### Building Your Own Skills

Create a new `.skill.json` following the schema. The key fields:

| Field | Purpose |
|-------|---------|
| `pipeline.flow` | Ordered array of skill IDs |
| `skills[].path` | Relative path to the prompt `.md` file |
| `skills[].inputs[].source` | Which skill ID produces this input |
| `skills[].outputs[].feeds_into` | Which skill IDs consume this output |

## Inspired By

- [AI-Product-Development-Toolkit](https://github.com/TechNomadCode/AI-Product-Development-Toolkit) by TechNomadCode — for the guided conversational prompt pattern
- [Hypothesis-Driven Development](https://www.alexandercowan.com/hypothesis-driven-development-practitioners-guide/) by Alex Cowan — for the HDD framework
- [Lean Startup](http://theleanstartup.com/) by Eric Ries — for the build-measure-learn loop
- [Opportunity Solution Trees](https://www.producttalk.org/) by Teresa Torres — for connecting outcomes to solutions

## Contributing

Found a way to improve a prompt? Have a new step to add? PRs welcome.

## License

MIT — use it, modify it, share it.
