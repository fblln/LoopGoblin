# LoopGoblin Learning and Implementation Plan

LoopGoblin is a small, typed agent runtime for modern .NET, inspired by the conceptual core of Hugging Face smolagents’ `ToolCallingAgent`.

The project has three goals:

1. Understand how a capable tool-calling agent actually works.
2. Document that architecture without hiding behind framework terminology.
3. Reimplement the concepts incrementally using idiomatic modern C#.

LoopGoblin is not intended to be a line-by-line translation of smolagents. It ports the ideas, not the Python implementation.

---

## Principles

### Port concepts, not syntax

Python generators, dictionaries, decorators and runtime inspection should not be reproduced literally.

The C# implementation should use:

* Records
* Generics
* Dependency injection
* `System.Text.Json`
* `CancellationToken`
* `Task`
* `IAsyncEnumerable<T>`
* Pattern matching
* OpenTelemetry
* Strongly typed tool arguments and results

### Every milestone must run

Each milestone must produce a working program, even when the behavior is still limited.

Avoid creating twenty abstractions before the first agent can call a tool.

### Use a fake model first

The core runtime must be testable without:

* An OpenAI API key
* Network calls
* Prompt variability
* Token costs

A scripted fake model should be able to return predefined messages and tool calls.

### Documentation evolves with the code

Every implementation milestone must also update the README.

A feature is not complete until:

* It works
* It has tests
* Its role in the architecture is documented
* A small example demonstrates it

### Start with local tools

The first version will use tools implemented as regular injected C# services.

MCP is explicitly outside the initial scope. It can later become an adapter over the same tool abstraction.

---

# Phase 0 — Freeze the scope

Before reading or writing code, choose the exact smolagents commit or release being studied.

Record it in `ROADMAP.md`:

```text
Reference project: huggingface/smolagents
Reference revision: <commit SHA>
Primary reference: ToolCallingAgent
Secondary references: MultiStepAgent, AgentMemory, Tool
```

This prevents the source implementation from changing underneath the learning project.

## Initial scope

LoopGoblin will initially support:

* A model abstraction
* Typed local tools
* A ReAct-style execution loop
* Structured action and observation memory
* Multiple tool calls
* A final-answer mechanism
* Maximum-step limits
* Streaming runtime events
* Optional planning
* Managed agents invoked as tools

## Initial non-goals

The first version will not include:

* MCP
* A2A
* Code execution
* Roslyn scripting
* Remote sandboxes
* Audio or image values
* Hugging Face Hub integration
* YAML agent definitions
* Durable workflow persistence
* Long-term memory
* A large provider abstraction layer
* A graphical interface

---

# Phase 1 — Understand the source

Do not read the repository from top to bottom.

Follow one complete execution path.

## Step 1: Trace one tool call

Start from `ToolCallingAgent._step_stream`.

Trace:

```text
Agent memory
    ↓
Model input messages
    ↓
Model response
    ↓
Tool-call parsing
    ↓
Argument validation
    ↓
Tool execution
    ↓
Observation
    ↓
Memory update
    ↓
Next model call
```

For each method, document:

* What enters
* What leaves
* What state changes
* What errors can occur
* Whether it belongs to the agent, model, tool or runtime

The main methods to understand are:

```text
ToolCallingAgent._step_stream
ToolCallingAgent.process_tool_calls
ToolCallingAgent.execute_tool_call
MultiStepAgent.run
MultiStepAgent.step
MultiStepAgent.write_memory_to_messages
```

## Step 2: Understand the domain objects

Study the objects used to represent execution:

```text
ChatMessage
ToolCall
ToolOutput
ActionOutput
AgentMemory
ActionStep
PlanningStep
FinalAnswerStep
RunResult
```

For each object, answer:

1. Is it provider-specific or runtime-specific?
2. Is it mutable during execution?
3. Must it be persisted?
4. Is it exposed to users?
5. What would its idiomatic C# representation be?

## Step 3: Understand tools

Study how smolagents represents:

* Tool names
* Tool descriptions
* Input definitions
* Argument validation
* Lazy initialization
* Output conversion
* Tool execution errors

Then identify what should change in C#.

For example:

```text
Python dictionary input schema
        ↓
C# record used as TArguments
        ↓
JSON Schema generated from TArguments
        ↓
JsonElement deserialized into TArguments
```

## Step 4: Understand memory

Separate two concepts:

### Conversation messages

Provider-facing messages sent to the model.

### Agent execution memory

Runtime-facing records describing what happened:

```text
Task
Plan
Model decision
Tool call
Tool result
Observation
Error
Final answer
```

LoopGoblin should store execution steps and render them into model messages when needed.

## Step 5: Understand managed agents

A managed agent is not a handoff.

```text
Handoff:
Agent A transfers control to Agent B.

Managed agent:
Agent A invokes Agent B as a tool.
Agent B returns a result.
Agent A remains responsible for the final answer.
```

Document this distinction before implementing multiple agents.

## Phase 1 deliverables

Create:

```text
docs/
├── execution-loop.md
├── memory-model.md
├── tool-model.md
└── managed-agents.md
```

Also create one architecture diagram:

```text
User
  ↓
ToolCallingAgent
  ↓
IAgentModel
  ↓
Model response
  ↓
ToolRegistry
  ↓
Local C# services
  ↓
Observation
  ↓
AgentMemory
  └──────────────→ next model call
```

Phase 1 is complete when the full loop can be explained without opening the smolagents source.

---

# Phase 2 — Prepare the README

The README should initially describe the intended architecture, clearly marking unfinished capabilities.

## README structure

```markdown
# LoopGoblin

Project description.

## Why LoopGoblin Exists

Learning goal and design philosophy.

## What It Is

A typed local-tool agent runtime for .NET.

## What It Is Not

Not an MCP framework, workflow engine or full Agents SDK replacement.

## How the Loop Works

Model → tool call → observation → repeat.

## Architecture

Core components and responsibilities.

## Example

Small executable example.

## Concepts

Tools, memory, steps, planning and managed agents.

## Design Decisions

Why typed tools, explicit memory and local services were chosen.

## Differences from smolagents

Concepts preserved and Python-specific parts replaced.

## Project Status

Implemented and planned features.

## Roadmap

Link to ROADMAP.md.
```

The README should describe only features that exist. Planned features belong in the roadmap.

---

# Phase 3 — Implement LoopGoblin incrementally

## Milestone 1 — Repository and test skeleton

Create the solution:

```text
LoopGoblin.sln

src/
├── LoopGoblin/
└── LoopGoblin.OpenAI/

tests/
├── LoopGoblin.Tests/
└── LoopGoblin.IntegrationTests/

samples/
└── LoopGoblin.GettingStarted/

docs/
```

Use:

* The current supported .NET version
* Nullable reference types
* Central package management
* Treat warnings as errors
* `Microsoft.Extensions.DependencyInjection`
* `Microsoft.Extensions.Logging`
* `System.Text.Json`
* xUnit or NUnit
* FluentAssertions or standard assertions

Create a minimal CI workflow that builds and runs tests.

### Definition of done

```text
dotnet build
dotnet test
dotnet run --project samples/LoopGoblin.GettingStarted
```

All three commands succeed.

---

## Milestone 2 — Runtime messages and model abstraction

Implement the provider-neutral objects:

```csharp
public abstract record AgentMessage;

public sealed record UserMessage(string Content) : AgentMessage;

public sealed record AssistantMessage(
    string? Content,
    IReadOnlyList<ToolCall> ToolCalls) : AgentMessage;

public sealed record ToolResultMessage(
    string ToolCallId,
    string Content) : AgentMessage;
```

Define the model contract:

```csharp
public interface IAgentModel
{
    Task<ModelResponse> GenerateAsync(
        ModelRequest request,
        CancellationToken cancellationToken);
}
```

Implement `ScriptedAgentModel` for tests.

It should return predefined model responses in sequence.

Example:

```text
Call 1 → request weather tool
Call 2 → return final answer
```

### Tests

* Scripted responses are returned in order
* Cancellation is propagated
* Exhausting scripted responses fails clearly
* Model requests contain the expected messages

### README update

Document the separation between the runtime and the model provider.

---

## Milestone 3 — Strongly typed tools

Implement:

```csharp
public interface IAgentTool
{
    string Name { get; }

    string Description { get; }

    JsonDocument InputSchema { get; }

    Task<ToolExecutionResult> InvokeAsync(
        JsonElement arguments,
        AgentRunContext context,
        CancellationToken cancellationToken);
}
```

Add a generic base:

```csharp
public abstract class AgentTool<TArguments, TResult> : IAgentTool
{
    protected abstract Task<TResult> ExecuteAsync(
        TArguments arguments,
        AgentRunContext context,
        CancellationToken cancellationToken);
}
```

Responsibilities:

1. Generate JSON Schema from `TArguments`
2. Deserialize arguments
3. Validate required fields
4. Invoke the typed implementation
5. Serialize the result
6. Convert failures into structured errors

Implement a simple sample tool:

```text
get_weather
```

or:

```text
add_numbers
```

### Tests

* Valid arguments invoke the tool
* Invalid JSON fails
* Missing required values fail
* Unknown properties follow the chosen policy
* Cancellation reaches the tool
* Tool exceptions are represented correctly

### README update

Add the first local-tool example.

---

## Milestone 4 — One agent step

Implement one execution step without a loop.

```text
Memory → messages → model → tool calls → tools → observations
```

Create:

```csharp
public sealed class ToolCallingAgent
{
    public Task<ActionStep> ExecuteStepAsync(
        AgentRunContext context,
        CancellationToken cancellationToken);
}
```

The result should contain:

```csharp
public sealed record ActionStep(
    ModelRequest ModelRequest,
    ModelResponse ModelResponse,
    IReadOnlyList<ToolCall> ToolCalls,
    IReadOnlyList<ToolExecutionResult> ToolResults);
```

Do not add planning or managed agents yet.

### Tests

* Model returns no tool calls
* Model requests one tool
* Unknown tool is handled
* Invalid arguments are handled
* Tool result becomes an observation
* Multiple tool calls preserve their identities

### README update

Document one complete agent step.

---

## Milestone 5 — The agent loop

Implement:

```text
while not finished:
    execute step
    append step to memory
    stop on final answer
    stop on limits
```

Create:

```csharp
public sealed record AgentRunOptions(
    int MaximumSteps);

public sealed record AgentRunResult(
    object? Output,
    IReadOnlyList<AgentStep> Steps,
    AgentRunStatus Status);
```

Support an explicit `final_answer` tool first.

Later, structured model output may also terminate the run.

### Tests

* Tool call followed by final answer
* Several tool calls across multiple steps
* Maximum-step limit
* Cancellation
* Unknown tool
* Tool failure followed by model recovery
* Multiple final answers are rejected

### README update

Add the first end-to-end execution transcript.

---

## Milestone 6 — Explicit memory

Implement:

```csharp
public sealed class AgentMemory
{
    public TaskStep Task { get; }

    public IReadOnlyList<AgentStep> Steps { get; }
}
```

Step types:

```text
TaskStep
PlanningStep
ActionStep
FinalAnswerStep
ErrorStep
```

Add a renderer:

```csharp
public interface IMemoryMessageRenderer
{
    IReadOnlyList<AgentMessage> Render(AgentMemory memory);
}
```

The model should never read the raw internal memory representation directly.

### Tests

* Steps are recorded in order
* Memory renders into correct messages
* Tool observations remain connected to tool-call IDs
* Errors are represented to the model
* Memory can be serialized for debugging

### README update

Explain why execution memory is different from chat history.

---

## Milestone 7 — Streaming events

Expose runtime activity through:

```csharp
IAsyncEnumerable<AgentEvent>
```

Possible events:

```text
RunStarted
StepStarted
ModelRequestStarted
ModelResponseReceived
ToolCallStarted
ToolCallCompleted
ToolCallFailed
PlanCreated
FinalAnswerProduced
RunCompleted
RunFailed
```

The runtime should not depend on a console logger to expose progress.

Consumers can decide whether events are sent to:

* A terminal
* AG-UI
* OpenTelemetry
* A desktop application
* Tests
* Persistent storage

### Tests

* Events are emitted in the correct order
* Tool failures emit failure events
* Cancellation closes the stream
* Completion is emitted once

### README update

Add an execution-event example.

---

## Milestone 8 — Parallel tool calls

When the model returns several independent tool calls:

```csharp
await Task.WhenAll(toolCalls.Select(ExecuteToolAsync));
```

Execution may complete out of order, but memory should preserve deterministic tool-call ordering.

Add configuration:

```csharp
public sealed record ToolExecutionOptions(
    int MaximumConcurrency,
    TimeSpan Timeout);
```

### Tests

* Independent calls execute concurrently
* Concurrency is limited
* Results are stored deterministically
* One failure does not corrupt other results
* Tool timeout is enforced

### README update

Explain concurrent execution versus deterministic recording.

---

## Milestone 9 — Planning

Add optional planning at configurable intervals:

```csharp
public sealed record PlanningOptions(
    bool Enabled,
    int Interval);
```

Planning should produce a `PlanningStep`, not mutate arbitrary agent state.

Example:

```text
Step 0 → initial plan
Steps 1–3 → actions
Step 4 → updated plan
```

Planning is additional model work and should remain optional.

### Tests

* Initial planning
* Periodic replanning
* Planning disabled
* Planning receives remaining-step information
* Plans appear in memory
* Planning token usage is tracked separately

### README update

Explain when planning helps and when it only wastes tokens.

---

## Milestone 10 — Managed agents

Expose another agent through the normal tool interface.

```csharp
public sealed class ManagedAgentTool : IAgentTool
{
    private readonly ToolCallingAgent _agent;
}
```

The parent agent passes a task to the child agent.

The child performs an isolated nested run and returns a report.

The parent keeps control of the original run.

### Tests

* Parent invokes child
* Child has isolated memory
* Child output returns as a tool observation
* Cancellation propagates
* Nested maximum-step limits work
* Recursive agent calls can be limited
* Child failure becomes a structured observation

### README update

Document the difference between managed agents and handoffs.

---

## Milestone 11 — Execution limits and reliability

Add:

* Model-call limits
* Tool-call limits
* Token budgets
* Wall-clock timeout
* Per-tool timeout
* Maximum nested-agent depth
* Maximum observation size
* Retry policies
* Tool allow/deny policies

Represent termination explicitly:

```csharp
public enum AgentRunStatus
{
    Completed,
    MaximumStepsReached,
    BudgetExceeded,
    TimedOut,
    Cancelled,
    Failed
}
```

Do not hide these states behind generic exceptions.

### Tests

Each termination condition should have a deterministic test.

### README update

Add a section titled:

```text
Agents Need Circuit Breakers Too
```

---

## Milestone 12 — Observability

Instrument:

* Agent runs
* Model calls
* Steps
* Tool calls
* Managed-agent calls
* Failures
* Token usage
* Execution duration

Use OpenTelemetry activities and metrics.

Suggested spans:

```text
loopgoblin.run
loopgoblin.step
loopgoblin.model.generate
loopgoblin.tool.execute
loopgoblin.agent.managed
```

Do not include sensitive tool arguments or outputs by default.

### README update

Add an observability section and a sample trace.

---

## Milestone 13 — Real model provider

Only after the runtime is deterministic under tests, add:

```text
LoopGoblin.OpenAI
```

The adapter translates:

```text
LoopGoblin messages
        ↕
OpenAI Responses or Chat API messages
```

Provider-specific types should not leak into `LoopGoblin`.

### Integration tests

* One local tool call
* Multiple tool calls
* Final answer
* Streaming
* Invalid tool arguments
* Cancellation

Integration tests requiring an API key should be excluded from the normal unit-test run.

---

# Phase 4 — Apply it to a real domain

After the generic sample works, create a race telemetry example.

```text
samples/
└── LoopGoblin.RaceEngineer/
```

Possible tools:

```text
find_session
get_classification
compare_pit_strategies
get_driver_stints
calculate_pit_loss
compare_laps
find_time_loss_segments
get_corner_telemetry
```

Possible managed agents:

```text
RaceEngineerAgent
├── StrategyAgent
└── TelemetryAgent
```

The tools should call regular application services directly.

```text
IRaceQueryService
        ▲
        │
AgentTool
```

MCP can later expose the same services through a separate adapter.

---

# Pull request strategy

Each pull request should add one understandable capability.

Suggested sequence:

```text
PR 1  — solution skeleton and CI
PR 2  — model messages and scripted model
PR 3  — typed local tools
PR 4  — one execution step
PR 5  — complete agent loop
PR 6  — explicit memory
PR 7  — streaming events
PR 8  — parallel tool calls
PR 9  — planning
PR 10 — managed agents
PR 11 — limits and policies
PR 12 — OpenTelemetry
PR 13 — OpenAI adapter
PR 14 — race telemetry example
```

Every pull request must include:

* Implementation
* Unit tests
* A runnable sample or updated sample
* README changes
* A short design-decision note when architecture changes

---

# Learning journal

Create:

```text
docs/learning-journal.md
```

For each milestone, answer:

```text
What did smolagents do?

Why did it do it that way?

What did LoopGoblin preserve?

What did LoopGoblin change for C#?

What trade-off did the new design introduce?

What broke during implementation?

What would need to change for production use?
```

This turns the repository from another agent wrapper into an actual learning artifact.

---

# Definition of success

LoopGoblin is successful when someone can read its README and source code and understand:

1. How an agent decides to call a tool.
2. How tool arguments are validated.
3. How observations return to the model.
4. How state and memory evolve across steps.
5. How an agent knows when to stop.
6. How multiple tool calls execute.
7. How planning changes the loop.
8. How a parent agent invokes a specialist.
9. How execution is limited and observed.
10. Which parts are agent mechanics and which parts are provider plumbing.

The final result should feel like a small runtime, not a bag of wrappers.

The goblin is allowed to loop. It is not allowed to hide the loop.

