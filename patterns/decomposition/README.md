Planner/executor, manager/worker, workflow graphs

## Planner → Executor

One model plans, another executes.

```
Goal
 ↓
Planner
 ↓
Task List
 ↓
Executor(s)
```

Examples:

- Many enterprise agents
- OpenAI Operator-like systems
- Multi-step workflow automation

For example:

```
Build market report

1. Find competitors
2. Gather pricing
3. Summarize trends
4. Write report
```

The plan is created first, then executed.

Often more reliable than pure looping.

## Manager / Worker Hierarchy

Multiple agents with specialized roles.

```
Manager
  |
 /|\
A B C
```

Examples:

Manager:

- Defines tasks
- Delegates work
- Integrates results

Workers:

- Research
- Analysis
- Writing

Often called:

- Hierarchical agents
- Agent swarms
- Multi-agent systems

Examples:

- CrewAI
- AutoGen teams
- Enterprise research agents

## Workflow Graphs (LangGraph-style)

Tasks are represented as a graph rather than a loop.

```
Research
   ↓
Analysis
 ↙     ↘
Data   Writing
  \     /
   Review
```

Each node is:

- An LLM
- A tool
- A workflow

This is becoming popular in production because it's:

- Observable
- jReliable
- Easier to debug
