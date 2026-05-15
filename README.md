# Production Multi-Agent Debugging System

A production-oriented multi-agent debugging and automated remediation framework built using:

* [LangGraph](https://www.langchain.com/langgraph?utm_source=chatgpt.com)
* [CrewAI](https://www.crewai.com/?utm_source=chatgpt.com)
* Pytest
* Autonomous iterative QA loops

This system simulates an AI-powered software engineering workflow where specialized agents collaborate to:

1. Analyze production bugs
2. Research root causes
3. Generate production-safe fixes
4. Create isolated pytest test suites
5. Execute tests automatically
6. Validate fixes through QA guardrails
7. Iterate until success or retry exhaustion

Source code reference: 

---

# Architecture Overview

```text
Bug Report
    │
    ▼
Research Agent
    │
    ▼
Debug Agent
    │
    ▼
Generate Fix + Tests
    │
    ▼
Pytest Execution
    │
    ▼
QA Validation
    │
 ┌──┴──────────┐
 │             │
PASS         FAIL
 │             │
 ▼             ▼
END        Retry Loop
```

---

# Key Features

* Multi-agent autonomous debugging workflow
* Iterative self-healing execution graph
* AI-generated production-safe fixes
* Automatic pytest generation
* Thread-safe architecture enforcement
* Guardrails against unsafe patterns
* Retry-based refinement loop
* Sandboxed execution using temporary directories
* Structured JSON-based agent communication

---

# Technologies Used

| Component                 | Technology |
| ------------------------- | ---------- |
| Workflow Orchestration    | LangGraph  |
| Multi-Agent Collaboration | CrewAI     |
| Test Framework            | Pytest     |
| State Management          | TypedDict  |
| Sandboxing                | tempfile   |
| Process Execution         | subprocess |
| Language                  | Python 3   |

---

# Project Structure

```text
project/
│
├── production_multiagent_isolated.py
├── README.md
└── requirements.txt
```

---

# Installation

## 1. Clone Repository

```bash
git clone https://github.com/your-username/multi-agent-debugger.git
cd multi-agent-debugger
```

---

## 2. Install Dependencies

```bash
pip install langgraph crewai pytest
```

---

# Core Concepts

## Multi-Agent Architecture

The system uses two specialized AI agents:

### Research Engineer

Responsible for:

* Root cause analysis
* Concurrency issue investigation
* System failure diagnosis
* Strategy generation

### Senior Debug Engineer

Responsible for:

* Generating production-safe fixes
* Creating isolated pytest tests
* Avoiding unsafe concurrency patterns
* Ensuring thread-safe design

---

# Workflow Pipeline

## Step 1 — Research Phase

The research agent analyzes the bug:

```python
{
  "root_causes": [],
  "strategy": ""
}
```

Example investigation topics:

* Race conditions
* Shared mutable state
* Deadlocks
* API contention
* Thread synchronization

---

## Step 2 — Debugging Phase

The debug agent generates:

* Full working module code
* Isolated pytest tests

Strict engineering constraints are enforced:

```text
- No global variables
- Dependency injection only
- Thread-safe architecture
- Isolated tests
```

---

## Step 3 — Sandboxed Test Execution

Generated code is executed safely inside a temporary directory:

```python
with tempfile.TemporaryDirectory() as td:
```

Pytest runs independently:

```python
proc = subprocess.run(
    ["python3", "-m", "pytest", "-q"]
)
```

---

## Step 4 — QA Validation

Automated QA checks:

* Detect test failures
* Detect runtime errors
* Reject unsafe global state
* Validate successful test passes

Guardrail example:

```python
if "global " in state["fix_code"]:
    return {**state, "verdict": "FAIL"}
```

---

## Step 5 — Iterative Retry Loop

The system retries automatically until:

* Tests pass
* Maximum iteration count is reached

Configured using:

```python
MAX_ITERS = 3
```

---

# State Management

The workflow state is maintained using a typed graph state:

```python
class RnDState(TypedDict):
```

State includes:

| Field          | Purpose                  |
| -------------- | ------------------------ |
| bug            | Original bug description |
| research_notes | Root cause analysis      |
| fix_code       | Generated solution       |
| test_code      | Generated pytest suite   |
| test_stdout    | Test output              |
| test_stderr    | Error logs               |
| verdict        | PASS / FAIL              |
| iterations     | Retry count              |

---

# LangGraph Workflow

The workflow graph:

```python
graph = StateGraph(RnDState)
```

Execution pipeline:

```text
research → debug → execute → qa
```

Conditional retry logic:

```python
graph.add_conditional_edges(
    "qa",
    should_continue,
    {"loop": "research", "end": END}
)
```

---

# Running the System

Execute:

```bash
python production_multiagent_isolated.py
```

---

# Example Input

```python
"API returns 500 error under concurrent requests"
```

---

# Example Output

```text
===== FINAL RESULT =====

Verdict: PASS

Test Output:
4 passed in 0.42s
```

---

# Safety Features

## Thread-Safe Design Enforcement

The system explicitly prohibits:

* Global mutable state
* Unsafe shared memory
* Non-isolated test behavior

---

## Sandboxed Execution

All generated code runs inside:

```python
tempfile.TemporaryDirectory()
```

This prevents contamination of the host environment.

---

## Timeout Protection

Pytest execution is limited:

```python
TIMEOUT = 20
```

Protects against:

* Infinite loops
* Deadlocks
* Hung processes

---

# Design Principles

## Autonomous Engineering Loop

The system mimics a real engineering organization:

| Agent             | Responsibility |
| ----------------- | -------------- |
| Research Engineer | Investigation  |
| Debug Engineer    | Remediation    |
| QA System         | Validation     |

---

## Production-Oriented Constraints

Focuses on:

* Scalability
* Isolation
* Reliability
* Deterministic testing
* Concurrent safety

---

# Potential Enhancements

## LLM Integration

Integrate:

* GPT-4.1
* Claude
* Gemini
* Local LLMs

---

## Advanced Concurrency Testing

Add:

* Stress testing
* Load testing
* Async execution
* Chaos engineering

---

## Persistent Knowledge Base

Store:

* Past fixes
* Root cause patterns
* Test histories
* Failure fingerprints

---

## Docker Sandboxing

Replace temporary directory execution with:

* Docker containers
* Firecracker microVMs
* Kubernetes jobs

---

## CI/CD Integration

Potential integrations:

* GitHub Actions
* Jenkins
* GitLab CI
* Argo Workflows

---

# Real-World Applications

* Autonomous bug remediation
* AI-assisted DevOps
* Production incident triage
* Concurrency debugging
* Self-healing infrastructure
* AI-powered QA systems
* Automated regression testing

---

# Example Engineering Scenario

Input:

```text
API returns 500 error under concurrent requests
```

Possible AI-generated remediation:

* Remove shared mutable cache
* Introduce request-scoped dependency injection
* Add thread synchronization
* Create concurrent pytest stress tests

---

# requirements.txt

```text
langgraph
crewai
pytest
```

---

# Limitations

* Depends on LLM output quality
* Generated fixes may require human review
* No container-level isolation by default
* Basic QA heuristics only
* Limited retry strategy

---

# Future Roadmap

* Multi-level agent specialization
* Distributed execution
* Memory-based debugging
* Automated performance benchmarking
* Security vulnerability analysis
* Reinforcement-learning refinement loops

---

# License

MIT License

---

# Author

Venkata Sailesh Kumar Kilari
