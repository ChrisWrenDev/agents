# Optimization

## Iterative Refinement

This is what you're describing with AutoResearch-style systems.

Loop:

1. Generate solution
2. Critique/evaluate
3. Improve
4. Repeat until stopping criteria

```
Draft → Critique → Revise
   ↑              ↓
   └──── Loop ────┘

```

Examples:

- Research agents
- Coding agents
- Writing agents
- Deep research systems

Strengths:

-Improves quality over time

- Works when correctness can be evaluated

Weaknesses:

- Can get stuck in local optima
- Expensive due to repeated inference

This pattern is heavily inspired by optimization and human editing processes.

---

## Reflection + Memory

The agent learns from previous attempts.

```
Attempt
↓
Reflection
↓
Store lesson
↓
Future attempts improve
```

Examples:

- Voyager
- Generative Agents
- Long-lived coding agents

The key idea is:

Don't just improve the current answer—improve future answers.

## Self-Critique / Constitutional Pattern

A specialized version of iterative refinement.

```
Answer
 ↓
Critique against principles
 ↓
Revise
```

Examples:

- Constitutional AI
- Safety reviewers
- Compliance agents

Instead of asking "is this good?" the agent asks:

Does this satisfy these rules?
