# Context Assembly, Tools, and Safety

The reasoning engine at the heart of an agentic CLI operates on a carefully constructed context that bridges user intent, system state, and available capabilities. This section explores how context is assembled, how limitations are managed, and how the system safely translates intentions into actions.

## Context Assembly Patterns

The system prompt is not a static template but a dynamically assembled artifact that changes based on session state, user preferences, and environmental factors.

### Static vs. Dynamic Content

A common optimization strategy separates prompt content into cacheable and variable sections:

**Static Content (Cacheable)**
- Core behavioral guidelines and personality definitions
- General tool usage patterns and constraints
- Common failure modes and recovery strategies
- Format specifications for structured outputs

**Dynamic Content (Session-Specific)**
- Current working directory and environment metadata
- Project-specific conventions and constraints
- Session memory and conversation history
- Available capabilities filtered by current context

This separation allows systems to optimize API usage by caching the static portion across requests, reducing token consumption and latency for the dynamic portion.

### Context Component Hierarchy

Context typically layers from foundational to specific:

```
1. Foundation Layer
   └── Core identity and behavioral constraints
   └── Safety guidelines and ethical boundaries
   
2. Capability Layer
   └── Available tool descriptions
   └── Permission boundaries and override conditions
   └── Integration capabilities (MCP, plugins)
   
3. Environmental Layer
   └── Operating system and shell context
   └── Project structure and conventions
   └── Detected IDE or editor integration
   
4. Session Layer
   └── Conversation history (recent messages)
   └── Summarized context from earlier in the session
   └── Active tasks and their status
   
5. Immediate Layer
   └── Current user input
   └── Pending clarifications or approvals
```

### Deferred Loading and Discovery

Not all capabilities need to be present in the context at all times:

- **On-demand loading**: Injecting tool descriptions only when the agent expresses intent to use them
- **Capability search**: Maintaining a registry that the agent can query to discover tools not currently in context
- **Progressive disclosure**: Starting with a minimal toolset and expanding as the session complexity increases

This approach conserves context window space but introduces latency for tool discovery operations.

## Context Window Management

Every reasoning iteration consumes tokens, and models have finite context windows. Effective management strategies balance completeness against constraints.

### Token Accounting

Sophisticated systems track token consumption across categories:

- **System instructions**: The assembled prompt and tool definitions
- **Message history**: User inputs, assistant responses, and tool results
- **Working buffers**: Reserved space for the model's response generation
- **Safety margins**: Headroom to prevent sudden context overflow

Accurate token counting enables proactive management rather than reactive failure.

### Compaction Strategies

When context approaches limits, systems employ various compaction techniques:

**Micro-Compaction (Lossless)**
- Removing redundant metadata from messages
- Collapsing consecutive tool outputs with identical patterns
- Normalizing whitespace and formatting

**Summarization (Lossy but Semantic-Preserving)**
- Replacing early conversation turns with concise summaries
- Maintaining key facts while removing verbatim exchanges
- Preserving decision points and their rationale

**Selective Eviction**
- Removing tool result details while keeping the outcome
- Trimming file contents to relevant sections
- Archiving complete message history to external storage

**Hierarchical Memory**
- Immediate context: Last N messages in full detail
- Working memory: Summarized earlier conversation
- Reference memory: Key facts without conversational context

### Context Overflow Handling

When compaction is insufficient, systems must handle hard limits:

- **Graceful truncation**: Dropping oldest messages with user notification
- **Checkpoint and restart**: Summarizing the entire session and starting fresh
- **External context**: Moving large artifacts (file contents, search results) to retrievable storage

## Tool Execution Pipeline

Tools are the bridge between reasoning and action. A robust pipeline ensures safe, predictable execution.

### Pipeline Stages

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Validation │───>│  Permission │───>│  Execution  │───>│  Post-Proc  │
│   (Schema)  │    │   (Policy)  │    │   (Tool)    │    │  (Result)   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                  │                  │                  │
       ▼                  ▼                  ▼                  ▼
  Reject Bad         Ask/Deny/Allow    Run Logic        Format & Log
   Inputs            Speculative Auth   w/ Timeout      Cache Result
```

**Validation Phase**
- Schema enforcement ensuring required fields are present
- Type coercion where safe (strings to booleans, etc.)
- Early rejection of malformed invocations

**Permission Phase**
- Static rule evaluation (allow/deny lists)
- Dynamic classifier assessment for ambiguous cases
- User prompting for operations not covered by cached permissions
- Speculative authorization starting high-latency checks early

**Execution Phase**
- Actual tool logic invocation
- Resource limits (timeouts, memory, output size)
- Progress reporting for long-running operations
- Cancellation handling for interrupted operations

**Post-Processing Phase**
- Result formatting and truncation
- Error message humanization
- Outcome logging for future reference
- Cache updates for permission decisions

### Permission Resolution Patterns

The permission system typically evaluates multiple sources in precedence order:

1. **Explicit CLI overrides**: Session-specific flags
2. **Cached session approvals**: Permissions granted earlier in the conversation
3. **Persistent rules**: User-defined or project-specific policies
4. **Enterprise policies**: Administrative controls that cannot be overridden
5. **Default heuristics**: Conservative defaults when no specific rule applies

Rules may specify:
- **Scope**: Which tools, paths, or operations are covered
- **Behavior**: Allow, deny, or ask
- **Duration**: One-time, session, or persistent

## Capability Categories

Rather than cataloging specific tools, agentic systems provide categories of capabilities that may be implemented by various backends.

### Filesystem Operations

Reading and writing files with safety constraints:

- **Read capabilities**: File contents, directory listings, metadata
- **Write constraints**: Read-before-write validation, backup creation, atomic updates
- **Path safety**: Traversal prevention, sandbox boundaries, symbolic link handling

Safety patterns include:
- Requiring explicit read operations before edits
- Validating path boundaries before operations
- Creating automatic backups before destructive changes

### Shell Execution

Command execution with varying isolation levels:

- **Direct execution**: Commands run in the user's shell environment
- **Sandboxed execution**: Commands isolated via chroot, containers, or restricted shells
- **Dry-run modes**: Previewing what commands would do without executing

Risk mitigation includes:
- Command pattern analysis for destructive operations
- Working directory restrictions
- Network egress controls
- Timeout and resource limits

### Search and Discovery

Finding information across codebases and external sources:

- **Text search**: Pattern matching within files (grep, ripgrep)
- **File search**: Locating files by name or pattern (glob, find)
- **Semantic search**: Finding conceptually related code
- **Web search**: Retrieving current information from external sources

Search capabilities may be implemented via:
- External command-line tools
- Embedded optimized binaries
- Language-specific indexing services

### Code Intelligence

Understanding code structure beyond simple text:

- **Syntax analysis**: Parsing code to understand structure
- **Symbol resolution**: Finding definitions and references
- **Type information**: Understanding data flow and interfaces
- **Refactoring support**: Safe structural transformations

These capabilities may integrate with:
- Language Server Protocol (LSP) implementations
- Tree-sitter parsers
- Static analysis tools

### Structured Editing

Specialized handling of non-plaintext formats:

- **Notebook interfaces**: Cell-based execution environments
- **Configuration formats**: Safe editing of JSON, YAML, TOML with schema validation
- **Documentation formats**: Markdown with frontmatter awareness

### External Integrations

Connecting to third-party services and tools:

- **Protocol-based**: MCP, LSP, and other standardized protocols
- **API-based**: REST, GraphQL, and custom API integrations
- **Plugin-based**: Extension systems with defined capability boundaries

## Design Trade-offs

### Context Completeness vs. Latency

More comprehensive context enables better reasoning but increases:
- Token costs per request
- API latency
- Risk of hitting context limits

Strategies for balancing:
- **Tiered loading**: Essential context always present, detailed context on demand
- **Intelligent truncation**: Keeping semantically important content over recent but trivial exchanges
- **External reference**: Moving large artifacts out of context with retrieval mechanisms

### Tool Granularity vs. Cognitive Load

Fine-grained tools offer precision but require more reasoning steps:
- **Coarse tools**: Fewer decisions, less flexibility (e.g., "edit file")
- **Fine-grained tools**: More control, higher complexity (e.g., "insert line", "replace range", "delete block")

The right granularity depends on the typical complexity of tasks and the reliability of the reasoning engine.

### Safety vs. Friction

Permission checks protect against accidents but interrupt flow:
- **Conservative**: Ask for confirmation frequently (safe but tedious)
- **Permissive**: Allow most operations automatically (efficient but risky)
- **Adaptive**: Learning from user patterns to adjust permission boundaries

### Synchronicity vs. Throughput

Synchronous tool execution is simpler but limits parallelism:
- **Synchronous**: Easier reasoning, sequential dependency handling
- **Asynchronous**: Better resource utilization, more complex state management
- **Hybrid**: Background tasks for long-running operations, synchronous for quick actions

## Failure Modes

### Context-Related Failures

- **Context overflow**: Critical instructions evicted due to long conversation
- **Distortion**: Summarization losing essential details
- **Staleness**: Cached context not reflecting external environment changes
- **Attention dilution**: Important instructions buried in verbose context

### Tool Execution Failures

- **Hallucinated tools**: Reasoning engine invoking non-existent capabilities
- **Malformed inputs**: Schema violations or type errors
- **Timeout cascades**: Long-running operations blocking the main loop
- **Resource exhaustion**: Accumulated background tasks consuming system resources
- **Permission escalation**: Sequence of individually approved actions combining into unauthorized access

### Safety System Failures

- **Consent fatigue**: Users habitually approving without reading
- **Stale permissions**: Cached approvals applying to changed resources
- **Classifier errors**: Automated permission decisions being incorrect
- **Sandbox escapes**: Isolation mechanisms failing under edge cases

## Implementation Alternatives

### Pure vs. Hybrid Context Management

- **Pure in-context**: All state maintained within the LLM context window (simple, limited scale)
- **Hybrid with external memory**: Key facts in context, full history in searchable storage (scalable, retrieval complexity)
- **Stateless with reconstruction**: Each request includes only essential state, full context reconstructed from logs (resilient, high overhead)

### Centralized vs. Distributed Tool Registry

- **Centralized**: Single tool registry with all capabilities (simpler, potential bottleneck)
- **Federated**: Capabilities registered by plugins or MCP servers (extensible, discovery complexity)
- **Capability-based**: Tools advertise capabilities, reasoning engine requests by intent (flexible, matching complexity)
