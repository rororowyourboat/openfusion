# Control Loops and Council Compare

OpenFusion can evolve from a council builder into a practical inference controller. The clean product split is:

- **Canvas**: build, test, name, duplicate, and save councils.
- **Compare**: run saved councils or presets side by side on the same task.
- **Runs**: inspect past chats, comparisons, traces, scores, and failures.

The goal is not to expose an eval platform first. The user-facing loop should stay simple:

```text
Build councils -> compare responses -> score quality/cost/latency -> save the winner
```

The most important payoff is one click:

```text
Save winner as my council
```

That action promotes the winning council to the graph served by the local OpenAI-compatible endpoint.

## Control Model

A single OpenFusion run can be treated as one trajectory through a parameter space.

```text
task x
  -> parameters theta
     {models, graph shape, prompts, temperature, effort, tool policy, budgets}
  -> council execution
  -> answer y, trace, cost, latency
  -> evaluator score J
```

The optimization target is:

```text
maximize answer quality
minimize latency and cost
subject to reliability and task-fit constraints
```

In control-system terms:

- **Plant**: the OpenFusion graph execution.
- **Control input**: council parameters and selected saved graph.
- **Disturbance**: task difficulty, provider variance, tool noise, and context quality.
- **Sensor**: evaluator score, human score, trace metadata, failures, cost, and latency.
- **Controller**: the compare workflow today; later a learned router or optimizer.
- **Setpoint**: teacher-quality response, target score, or target quality-per-dollar.

## Teacher and Candidate Runs

For a task, any saved council can be marked as the quality reference:

```text
teacher council -> teacher answer
candidate councils -> candidate answers
evaluator -> scores and rationale
```

The teacher is a role inside a comparison, not a hardcoded preset. A user should choose a saved council as the teacher, or run without one. Do not ship a fake "Strong Teacher" preset that has not been configured by the user.

Candidate councils may be saved councils from the canvas or built-in presets:

- Current default
- Research Council
- Fast Answer
- Budget Council
- Coding Review

## Presets

Ship three concrete presets as real `FusionGraph` snapshots. Each must be openable on the Canvas so users can inspect and edit the nodes.

- **Fast Answer**: one fast panel, no judge, synthesizer is the same fast model. Use when latency matters or to prove a council is worth the overhead.
- **Budget Council**: three cheap panels, one mini judge, one cheap synthesizer. Use for quality-per-dollar comparisons.
- **Coding Review**: two tool-capable panels, judge enabled, synthesizer tools off, strict output. Use for the developer workflow this app is built around.

Three presets are enough for v1. More categories make the Compare page feel like a model marketplace instead of an arena.

## Compare Page

The Compare page should behave like an arena, focused entirely on chat outputs and traces.

Top-level inputs:

- task prompt
- selected saved councils and presets
- target: Quality, Value, or Speed

Main result area:

- side-by-side response columns
- one column per council run
- final answer visible first
- expandable trace for panels, judge, synthesizer, tool calls, and node outputs

Bottom metric strip per column:

- latency
- cost
- LLM score
- human score
- tokens

Primary actions:

- Run arena
- Score responses
- Save winner as my council
- View run trace

Secondary or overflow action:

- Save winner as new council

The recommended winner should be computed from the selected target, not hardcoded:

```text
Quality = highest LLM score
Value   = highest LLM score / cost
Speed   = highest LLM score / latency
```

If cost or latency is unknown, show `-` and exclude that metric from value/speed ranking rather than treating unknown as zero.

## Scoring

The first scoring model should be deliberately small and legible. Keep the v1 judge output to a score, one-sentence rationale, and optional teacher delta.

```ts
type EvalScore = {
  overall: number;
  rationale: string;
  missed_vs_teacher?: string;
};
```

The UI should present this as a single score and a short reason:

```text
LLM score: 89
Rationale: Matched the teacher's main risks and added rollout advice, but missed one edge case.
```

Human scoring should be lightweight:

- mark best answer
- thumbs up/down

Do not ship 1-5 ratings or notes in v1. They add UI and storage surface without proving the core loop.

## Data Model

Saved councils are graph snapshots.

```ts
type SavedCouncil = {
  id: string;
  name: string;
  description?: string;
  graph: FusionGraph;
  created_at: string;
  updated_at: string;
};
```

Comparisons group runs over the same task.

```ts
type Comparison = {
  id: string;
  task: string;
  target: "quality" | "value" | "speed";
  candidate_council_ids: string[];
  created_at: string;
};

type ComparisonRun = {
  id: string;
  comparison_id: string;
  council_id: string;
  run_id: string;
};

type RunScore = {
  id: string;
  run_id: string;
  comparison_id?: string;
  type: "llm" | "human";
  score: number;
  label?: string;
  rationale?: string;
  created_at: string;
};
```

## Product Boundaries

Do first:

- saved councils
- three concrete presets: Fast Answer, Budget Council, Coding Review
- compare page with side-by-side saved-council runs
- reused run activity trace
- overall score and metric strip
- computed recommendation from Quality, Value, or Speed
- thumbs up/down and Mark best
- save winner as my council
- persist each comparison and its runs

Do later:

- task sets
- benchmark suites
- Bayesian search or bandits
- learned task-to-council routing
- MLflow or Langfuse export

The product should avoid control-theory language in the UI. The implementation may be a control loop, but the user experience should stay:

```text
Ask once. Compare councils. Save what works.
```
