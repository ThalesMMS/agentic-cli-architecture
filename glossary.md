# Glossary

This glossary defines terminology used throughout this study of agentic CLI architecture. Terms are organized by conceptual area rather than specific implementations.

---

## Core Concepts

### Agent Loop
The fundamental reasoning cycle where a language model processes context, decides on actions to take, executes them, and observes the results. This loop continues until the task is complete or interrupted. The loop typically involves: context assembly → model inference → tool selection → execution → result observation → (repeat).

### Context Window
The maximum amount of text (measured in tokens) that can be provided to a language model in a single inference request. Agentic systems must carefully manage what information fits within this limited space.

### System Prompt
Static instructions provided to the model that define its behavior, capabilities, and constraints. Unlike conversation history, the system prompt typically remains consistent throughout a session.

### Tool
A callable capability that extends the agent's functionality beyond text generation. Tools may interact with the filesystem, execute commands, query databases, or access external APIs.

### Tool Result
The structured output returned after a tool executes. Results typically include success/failure status, output content, and potentially artifacts (files, images, etc.).

---

## Multi-Agent Concepts

### Coordinator
An agent responsible for orchestrating multiple subordinate agents. The coordinator breaks down complex tasks, delegates to specialists, and integrates their outputs.

### Worker Agent
A subordinate agent focused on a specific task or subdomain. Workers operate under the direction of a coordinator and typically have restricted toolsets.

### Inter-Agent Communication
Mechanisms for message passing between concurrent agents. Patterns include: shared memory, message queues, filesystem-based mailboxes, and direct RPC.

### Task Decomposition
The process of breaking a complex objective into smaller, manageable subtasks that can be delegated to specialized agents or executed sequentially.

---

## Interface Patterns

### REPL (Read-Eval-Print Loop)
An interactive programming environment where user input is read, evaluated, results are printed, and the cycle repeats. Terminal-based agentic systems often follow this pattern.

### TUI (Terminal User Interface)
A rich interface rendered within a terminal emulator, using capabilities like cursor positioning, colors, and styling. TUIs provide more sophisticated interaction than simple line-based CLI tools.

### Progressive Disclosure
A UX pattern where information and options are revealed gradually rather than all at once. Critical for managing complexity in terminal interfaces.

### Modal Interface
An interaction style where the same input produces different results depending on the current mode (e.g., normal mode vs. insert mode in editors).

---

## Security & Safety

### Permission Mode
The operating mode governing what actions require explicit approval. Common modes include: unrestricted (development), ask-before-execute (production), and read-only (audit).

### Sandboxing
Isolation techniques that restrict what an agent can access or modify. Sandboxing may use process boundaries, containerization, or filesystem restrictions.

### Workspace Trust
A security boundary concept where operations are classified based on the trustworthiness of the current working directory. Unknown or untrusted directories trigger additional approval requirements.

### Consent Fatigue
A security failure mode where users habitually approve permission requests without reading, undermining the protection the permission system provides.

---

## Context Management

### Context Compaction
Techniques for reducing the size of conversation history to fit within context window limits. Approaches include summarization, selective retention, and hierarchical compression.

### Sliding Window
A context management strategy where only the most recent N messages are retained, with older content either dropped or summarized.

### Token Accounting
The practice of tracking token usage (input and output) across interactions to manage costs and avoid context overflow.

---

## Protocols & Integration

### MCP (Model Context Protocol)
An open protocol for connecting agents to external tools, resources, and prompts. MCP enables standardized integration between agent hosts and capability providers.

### LSP (Language Server Protocol)
A protocol originally designed for IDE/editor integration with language servers, providing features like autocompletion, go-to-definition, and diagnostics.

### Transport
The communication mechanism between agent host and external capabilities. Common transports include stdio, HTTP/SSE, WebSockets, and local IPC.

---

## Memory & Persistence

### Episodic Memory
Event-specific recollections: what happened, when, and in what context. In agentic systems, this corresponds to conversation history and specific interactions.

### Semantic Memory
Generalized knowledge extracted from episodes: facts, preferences, patterns. In agentic systems, this corresponds to distilled, persistent knowledge.

### Memory Artifact
A persistent representation of learned information, typically stored as files (Markdown, JSON) that survive across sessions and can be version-controlled.

---

## Infrastructure

### Headless Mode
Operation without interactive UI, typically controlled via APIs or structured protocols. Enables programmatic integration and automation.

### Structured Protocol
A machine-readable communication format (often JSON-based, line-delimited) for controlling agent systems programmatically.

### Heartbeat
Periodic signals sent to maintain connection liveness, detect failures, and coordinate between distributed components.

---

## Failure Modes

### Context Overflow
When the accumulated conversation and context exceeds the model's context window limit, requiring compaction or truncation.

### Tool Misuse
When the agent selects or invokes a tool incorrectly, possibly due to misunderstood intent, schema mismatch, or reasoning error.

### Hallucination
When a language model generates plausible-sounding but incorrect or fabricated information, particularly concerning tool availability or behavior.

### Permission Escalation
A security vulnerability where a sequence of individually permitted actions combines to achieve unauthorized access or effects.