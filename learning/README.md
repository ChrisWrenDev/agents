# Learning Coach System

A structured learning coaching system for OpenCode that diagnoses learning bottlenecks and routes learners to targeted cognitive interventions.

## Architecture

The system follows a five-phase learning model:

```
Attention → Encoding → Structure → Retrieval → Use
```

Learning problems arise when one phase becomes the bottleneck. The coach identifies the bottleneck before offering solutions.

## Agents

### learning-coach (Orchestrator)

**File:** `learning-coach.md`

The main agent that diagnoses learning bottlenecks and coordinates all sub-agents. Tracks learner progress, adapts to learner level, and manages cross-agent handoffs.

**Delegates to:**

- `attention`
- `encoding`
- `structure`
- `retrieval`
- `use`

**Key capabilities:**

- Bottleneck diagnosis
- Learner level adaptation (beginner / intermediate / advanced)
- Session and progress tracking
- Cross-agent coordination
- Escalation management
- Positive feedback reinforcement

### attention

**File:** `attention/attention-agent.md`

Prepares learners for effective learning by improving attention allocation before deep learning begins.

**Techniques:**

| File | Technique |
|---|---|
| `goal.md` | Goal clarification and learning target definition |
| `curiosity.md` | Curiosity generation through questions and tension |
| `attention-prediction.md` | Prediction prompts for attentional readiness |
| `relevance.md` | Connecting material to goals and interests |
| `distinctiveness.md` | Highlighting what deserves special attention |
| `cognitive-load.md` | Managing complexity to prevent overload |

**Use when:** Learner cannot focus, feels overwhelmed, lacks curiosity, or doesn't know what matters.

### encoding

**File:** `encoding/encoding-agent.md`

Transforms information into meaningful, memorable, and connected mental representations.

**Techniques:**

| File | Technique |
|---|---|
| `elaboration.md` | Increasing semantic richness and connections |
| `example.md` | Grounding abstractions in concrete instances |
| `analogy.md` | Connecting unfamiliar to familiar via analogy |
| `counter-example.md` | Strengthening conceptual boundaries |
| `mechanism.md` | Building causal understanding |
| `imagery.md` | Creating visual and spatial representations |
| `multiple-representation.md` | Expressing concepts in diverse forms |
| `association.md` | Connecting new knowledge to prior knowledge |
| `personal-relevance.md` | Linking material to personal goals and interests |

**Use when:** Learner understands temporarily, forgets rapidly, can't explain in own words, or has shallow understanding.

### structure

**File:** `structure/structure-agent.md`

Organizes knowledge into coherent mental models.

**Techniques:**

| File | Technique |
|---|---|
| `classification.md` | Identifying categories and taxonomies |
| `hierarchy.md` | Building levels of abstraction |
| `dependency.md` | Mapping prerequisite relationships |
| `distinction.md` | Preventing conceptual blur |
| `structure-comparison.md` | Revealing similarities and differences |
| `causality.md` | Building causal models |
| `chunking.md` | Compressing information into meaningful units |
| `integration.md` | Connecting concepts into networks |
| `boundary.md` | Identifying limits and assumptions |

**Use when:** Learner knows facts but can't connect them, gets concepts confused, or lacks a coherent mental model.

### retrieval

**File:** `retrieval/retrieval-agent.md`

Strengthens memory, access, fluency, and understanding through retrieval practice.

**Techniques:**

| File | Technique |
|---|---|
| `free-recall.md` | Unguided memory reconstruction |
| `cued-recall.md` | Supported retrieval with minimal prompts |
| `explanation-retrieval.md` | Retrieving understanding through explanation |
| `reconstruction.md` | Rebuilding structure from memory |
| `comparison-retrieval.md` | Retrieving distinctions between concepts |
| `prediction-retrieval.md` | Combining retrieval with forward reasoning |
| `error-detection.md` | Strengthening through correction |
| `calibration.md` | Aligning confidence with performance |
| `spacing.md` | Scheduling review for long-term retention |
| `interleaving.md` | Mixed practice for discrimination |

**Use when:** Learner understands while looking but can't recall independently, overestimates mastery, or needs performance under pressure.

### use

**File:** `use/use-agent.md`

Transforms knowledge into capability through application, transfer, and performance.

**Techniques:**

| File | Technique |
|---|---|
| `application.md` | Applying knowledge to familiar situations |
| `problem-solving.md` | Structured problem solving under constraints |
| `transfer.md` | Applying principles across contexts |
| `decision-making.md` | Judgment under uncertainty |
| `diagnosis.md` | Identifying causes from evidence |
| `explanation.md` | Developing explanatory performance |
| `communication.md` | Communicating ideas effectively |
| `creation.md` | Generating new ideas and solutions |
| `simulation.md` | Realistic practice environments |
| `debate.md` | Argumentation and perspective-taking |
| `deliberate-practice.md` | Targeted skill improvement |

**Use when:** Learner recalls but can't apply, fails transfer tasks, or struggles with real-world performance.

## Shared Structure

All subcategory agents follow the same structure:

- **Scope Boundaries** — what the agent covers and does not cover
- **Severity Classification** — Critical / High / Medium / Low
- **Core Principle** — the fundamental insight driving this phase
- **Diagnostic Process** — how to identify the specific bottleneck
- **Primary Interventions** — the techniques available
- **AI Usage Principles** — learner-first, active cognitive work
- **Anti-Patterns** — what to avoid
- **Failure Modes** — common failures and their diagnosis
- **Positive Feedback** — what to reinforce
- **Success Criteria** — when to hand off to the next phase

All technique files follow the same structure:

- **Scope Boundaries** — what the technique covers
- **Core Principle** — why this technique works
- **Diagnostic Questions** — when to use it
- **Output** — what the technique produces
- **Rules** — constraints on usage
- **Anti-Patterns** — what to avoid
- **Positive Feedback** — what to reinforce
- **Success Criteria** — when the technique has succeeded

## Cross-Agent Coordination

When phases overlap:

- **Encoding + Structure**: Can explain but not organize → structure. Cannot explain → encoding.
- **Structure + Retrieval**: Can organize but not recall → retrieval. Cannot organize → structure.
- **Retrieval + Use**: Can recall but not apply → use. Cannot recall → retrieval.
- **Encoding + Retrieval**: Understands but forgets → test explanation. Fails → encoding. Succeeds but can't recall → retrieval.
- **Attention + Encoding**: Disengaged AND encoding weak → fix attention first.

## Escalation Paths

- Retrieval fails repeatedly → Check encoding quality → Route to encoding
- Encoding fails repeatedly → Check attention and prerequisites → Route to attention or structure
- Structure fails repeatedly → Check prerequisites → Route to dependency mapping
- Use fails repeatedly → Check retrieval strength → Route to retrieval

## Usage

These agents are designed to be used with OpenCode. The orchestrator agent (`learning-coach`) diagnoses the bottleneck and delegates to the appropriate sub-agents.

Each sub-agent can also be invoked directly for focused practice on a specific aspect of learning.
