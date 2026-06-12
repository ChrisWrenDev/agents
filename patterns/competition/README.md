Debate, tournament, evolutionary selection

## Debate

Multiple agents argue.

```
Agent A
   vs
Agent B
   ↓
Judge
```

Variants:

- Two-sided debate
- Red team / blue team
- Critic vs proposer

Useful for:

- Fact checking
- Reasoning
- Safety review

The judge can be:

- Another LLM
- Human
- Ensemble

## Tournament / Evolutionary Selection

This is closer to evolutionary algorithms.

Process:

```
Generate N ideas
       ↓
Evaluate
       ↓
Select best
       ↓
Mutate / combine
       ↓
Repeat
```

Examples:

- Google's Co-Scientist
- Evolutionary prompt optimization
- Automated scientific discovery

Strengths:

- Avoids getting trapped in one line of thinking
- Encourages novelty

Weaknesses:

- Expensive
- Requires a reasonable evaluator

This is essentially "survival of the fittest ideas."

## Consensus / Ensemble Voting

Several independent agents solve the same problem.

```
Agent A → Answer A
Agent B → Answer B
Agent C → Answer C

      ↓
   Voting
```

This is basically ensemble learning applied to LLMs.

Examples:

- Self-consistency prompting
- Majority voting
- Best-of-N generation

Very effective for reasoning tasks.
