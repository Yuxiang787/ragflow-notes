# 04 — Agent System (Canvas)

## What It Is

The Canvas is a visual workflow builder where you connect nodes (components) into a directed graph. At runtime the graph executes like a state machine — each node runs, passes output to connected nodes, and the workflow terminates at an `End` node.

This is similar to LangGraph or Flowise, but built in-house.

---

## Key Concepts

| Concept | Location | Description |
|---------|----------|-------------|
| **Canvas** | `api/apps/canvas_app.py` | HTTP routes for save/load/run |
| **Canvas Service** | `api/db/services/canvas_service.py` | Execution logic |
| **Component base** | `agent/component/base.py` | Abstract base all nodes inherit |
| **Components** | `agent/component/` | Individual node implementations |
| **Templates** | `agent/templates/` | Pre-built workflow JSON configs |

---

## Component Types

Each file in `agent/component/` is a node type:

| File | Node type |
|------|-----------|
| `begin.py` | Entry point — initial user input |
| `llm.py` | Call an LLM |
| `agent_with_tools.py` | LLM with tool-use (function calling) |
| `categorize.py` | Route based on LLM classification |
| `switch.py` | Conditional branching on variable values |
| `loop.py` / `loopitem.py` | Iteration over a list |
| `iteration.py` / `iterationitem.py` | Parallel iteration |
| `invoke.py` | Call an external HTTP API |
| `message.py` | Static message node |
| `variable_assigner.py` | Set a variable |
| `variable_aggregator.py` | Merge outputs from parallel branches |
| `data_operations.py` | JSON/list manipulation |
| `string_transform.py` | String formatting |
| `excel_processor.py` | Read/write Excel |
| `docs_generator.py` | Generate documents |
| `fillup.py` | Fill template variables |
| `exit_loop.py` | Break out of a loop |

---

## How a Canvas Runs

1. User sends a message → `canvas_app.py` receives it
2. Canvas JSON (node graph) is loaded from MySQL
3. `canvas_service.py` starts execution at the `Begin` node
4. Each component's `run()` method is called in topological order
5. Component output is stored in a shared state dict
6. Downstream components read from state by variable reference
7. Execution ends at a terminal node; response streams back via SSE

---

## Writing a New Component

1. Create `agent/component/my_component.py`
2. Inherit from `Base` in `agent/component/base.py`
3. Implement `run(self, history, **kwargs)` — return output dict
4. Register it in `agent/component/__init__.py`
5. Add a frontend node type in `web/src/pages/flow/`

The base class handles: input variable resolution, output storage, error handling.

---

## Tools

`agent_with_tools.py` lets an LLM call external tools. Tool definitions live in `agent/tools/`:
- Tavily web search
- Wikipedia lookup
- SQL execution
- Custom HTTP endpoints

Tools are declared as JSON schemas (OpenAI function-calling format) and passed to the LLM.

---

## Sandbox

`agent/sandbox/` provides a sandboxed Python execution environment for code-running nodes. This isolates user-provided code from the host process.

---

## Things to Explore

- Load a template from `agent/templates/` and trace each node's role.
- Add a `print` debug statement inside a component's `run()` and trigger it from the UI.
- Read `base.py` first — it reveals how variable interpolation (`{{var_name}}`) works.
