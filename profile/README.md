<p align="center"><img src="logo.png" alt="Semitarius logo" width="160"></p>

# Semitarius

Semitarius helps a coding agent write unit tests that follow paths computed from a program's
control-flow graph, and checks by execution trace that each test really followed its path.

Status: early development. The packages are being built up from a working research pilot;
nothing is released yet.

## The name

*Semita* is Latin for a footpath, a narrow track. The suffix *-arius* marks someone who belongs
to or works with a thing, so *semitarius* is "one who keeps to the footpaths". That is what the
tool asks of a test: keep to the given path. The word is rare in classical Latin; its one
well-known use, in Catullus, is a jibe at men who hang around back alleys.

## What it is for

LLM agents write unit tests quickly, but nothing tells them which executions of the program are
still untested, and nothing confirms that a test exercised what its author claims. Semitarius
adds both:

1. **Deterministic targets.** The whole-program graph is built from the code by the compiler, and
   a graph algorithm computes a set of test paths that satisfies a coverage criterion. No model is
   involved in either step.
2. **One path, one test.** The agent receives a path as source lines and branch outcomes, plus the
   list of external functions it has to stub, and writes a test for it.
3. **Verification by trace.** The test runs on an instrumented build. The executed blocks are
   compared with the target path, and the agent is told where the run diverged.
4. **Infeasible paths.** Some computed paths cannot be executed by any input. The agent reports
   such a path with a reason, and the planner computes a replacement that avoids it.

Only the program's own code is tested. Functions that are declared but not defined in it
(hardware layers, third-party libraries) are black boxes, replaced by stubs in the tests.

## Architecture

```
            coding agent (Claude Code, or an experiment harness)
                              │  MCP tools
                    ┌─────────▼─────────┐
                    │   semitarius-mcp  │   thin wrapper, no logic
                    └─────────┬─────────┘
                              │  service functions
                    ┌─────────▼─────────┐
                    │  semitarius-core  │   graph model, planner, matcher, state
                    └───┬───────────┬───┘
        language adapter│           │path algorithms
              ┌─────────▼───────┐ ┌─▼──────┐
              │ semitarius-llvm │ │ diblob │
              └─────────────────┘ └────────┘
```

The core knows nothing about any programming language. A language adapter gives it a graph in
the canonical format and, after a test run, the trace of executed nodes. C through LLVM is the
first adapter; others (Java, Python) can be added without changing the core.

The core offers four operations, which the MCP server exposes as tools:

| Operation | What it does |
|---|---|
| Sync project | Rebuild the graph when sources changed and recompute the paths. |
| Next path | Return the next pending path: source lines, required branch outcomes, stubs needed. |
| Verify test | Run a named test on the instrumented build and compare its trace with the path. |
| Report infeasible | Record the agent's claim and reason, and plan a replacement path. |

Rules the design follows:

- Graphs, paths, trace matching and all measurements come from deterministic code, never from a
  model.
- A path counts as covered only when a trace shows it. An agent's statement is not evidence.
- "Infeasible" reported by an agent is a recorded claim. It redirects the planner but is counted
  separately from paths proven infeasible.

## Packages

Each package is its own repository.

| Repository | Package | Responsibility | Status |
|---|---|---|---|
| [core](https://github.com/semitarius/core) | `semitarius-core` | Canonical graph and path formats, planner built on diblob, trace matcher, SQLite state (graph snapshot, path queue, constraints, coverage ledger), service functions. | Skeleton |
| [llvm](https://github.com/semitarius/llvm) | `semitarius-llvm` | C adapter: whole-program graph from LLVM IR, block tracer, build and run of tests in a container, list of stubs per path. | Skeleton |
| [mcp](https://github.com/semitarius/mcp) | `semitarius-mcp` | MCP server over the core's service functions, and the skill file that teaches an agent the workflow. | Skeleton |

Related:

- [diblob](https://github.com/JakubZelek/Diblob) computes the test paths. It is a separate project
  by another author.
- Experiments (benchmark programs, harness, results) live in their own repositories, so the tool
  can be released and cited on its own.

## Roadmap

1. Tracer and trace matcher.
2. Data model, state store and the four service functions (without replanning).
3. MCP server and skill file.
4. Replanning around infeasible paths.
