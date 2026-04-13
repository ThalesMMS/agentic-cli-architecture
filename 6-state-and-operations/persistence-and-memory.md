# Persistence and Memory Patterns

Agentic systems face a fundamental tension: they operate within limited context windows but need to accumulate knowledge across sessions. Memory systems bridge this gap, transforming ephemeral conversations into persistent, actionable knowledge.

## Memory in Agentic Systems

Unlike traditional chatbots with linear conversation history, sophisticated agents employ multi-layered memory architectures.

### Types of Memory

**Short-Term (Working Memory)**
- The immediate context window provided to the model
- Contains recent conversation turns, tool results, and current task focus
- Limited by token capacity and cost constraints
- Automatically managed through compaction when approaching limits

**Long-Term (Persistent Memory)**
- Survives across sessions and conversations
- Stores user preferences, project conventions, accumulated knowledge
- Implemented through external storage (files, databases, vector stores)
- Requires explicit read/write operations

**Episodic vs. Semantic**
- **Episodic**: Specific events, conversations, and interactions ("User asked about X on Tuesday")
- **Semantic**: Generalized knowledge extracted from episodes ("User prefers Y approach for Z tasks")

### The Memory Lifecycle

```
1. Experience: Conversation happens, tools execute, outcomes observed
2. Extraction: Background processes identify salient information
3. Categorization: Information classified (user preference, project context, etc.)
4. Storage: Persisted in appropriate memory tier
5. Retrieval: Relevant memories loaded into context when needed
6. Maintenance: Outdated information removed, conflicts resolved
```

## Project-Local Memory Artifacts

One effective pattern stores memory as project-local artifacts, making knowledge portable and version-controllable.

### Memory Organization Patterns

**Hierarchical Storage**

```
~/.config/agent/
├── projects/
│   ├── project-slug-1/
│   │   ├── memory/
│   │   │   ├── MEMORY.md          # Index file
│   │   │   ├── user-preferences.md
│   │   │   ├── project-context.md
│   │   │   └── team/
│   │   │       └── shared-knowledge.md
│   │   └── sessions/
│   └── project-slug-2/
│       └── memory/
└── global/
    └── user-profile.md
```

**Index and Topic Separation**
- **Index files**: Lightweight pointers summarizing available memory
- **Topic files**: Detailed content organized by theme or category
- This separation prevents context window flooding while maintaining discoverability

### Memory Taxonomy

Project memories typically categorize into:

- **User preferences**: How the individual user likes to work
- **Project context**: Domain knowledge, conventions, build processes
- **Feedback**: What has worked or not worked in previous interactions
- **Reference**: External resources, documentation links, examples

### Private vs. Shared Memory

**Private Memory**
- User-specific, stored in user directories
- Contains personal preferences and habits
- Not visible to other project contributors

**Shared Memory**
- Committed to version control (e.g., via convention files)
- Team-wide conventions and standards
- Onboarding guides and project-specific knowledge

**Synchronization Boundaries**
- Private memories should never leak into shared spaces
- Shared memories provide common ground while private memories personalize

## Session Summaries and Context Distillation

As conversations grow, the full history exceeds context limits. Systems must distill essence while discarding detail.

### Background Memory Extraction

Rather than interrupting users to ask "what should I remember?", sophisticated systems employ background extraction:

1. **Forked Analysis**: A separate process analyzes conversation history
2. **Salience Detection**: Identifying what merits long-term retention
3. **Content Generation**: Writing structured memory files
4. **Index Updates**: Adding pointers for discoverability

**Constraints on Extraction**
- Limited to specific scopes (e.g., only within designated memory directories)
- Read-only access to most resources
- Rate-limited to prevent resource exhaustion

### Memory Categorization

Extracted information is categorized by type:

- **User preferences**: Coding style, communication preferences, domain expertise
- **Project context**: Architecture decisions, build commands, dependencies
- **Feedback**: Corrections, clarifications, outcomes of previous suggestions
- **Ephemeral vs. persistent**: Distinguishing temporary issues from lasting patterns

### Content Limitations

Index files require size constraints to prevent context pollution:
- **Line limits**: Preventing unbounded growth
- **Byte limits**: Ensuring content fits within context budgets
- **Truncation warnings**: Notifying when limits are exceeded

## Context Compaction Strategies

When context windows fill, different strategies offer different trade-offs.

### Traditional Summarization

Replace a sequence of messages with a condensed summary:

**Pros**: Maximum token savings, simple implementation
**Cons**: Loss of granular detail, potential to omit important nuance

**When to use**: Late in long conversations where only high-level outcomes matter

### Selective Retention with Session Memory

Rather than summarizing everything, selectively retain key findings:

1. **Identify critical information**: Key decisions, discovered facts, user corrections
2. **Store in session memory**: A structured record of essential context
3. **Remove detailed history**: Original messages pruned but findings preserved
4. **Maintain message buffer**: Keep recent conversation for continuity

**Preservation Rules**
- Tool call pairs (request + result) must stay together
- Recent user/assistant exchanges maintained for conversational flow
- Boundary selection ensures logical coherence

### Hybrid Approaches

Combine multiple strategies:
- **Early session**: Keep full detail
- **Mid session**: Selective retention for recent work
- **Late session**: Heavy summarization for distant history

## Trade-offs in Memory Systems

### Completeness vs. Context Efficiency

More memory consumes more tokens, reducing space for current task:
- **Comprehensive**: Rich context improves relevance but reduces working space
- **Minimal**: Maximum working space but may miss important background

Strategies:
- **Relevance ranking**: Prioritize memories most pertinent to current query
- **Lazy loading**: Fetch memories on demand rather than pre-loading
- **Summarization tiers**: Different detail levels for different ages of memory

### Persistence vs. Privacy

Storing memories raises privacy concerns:
- **Persistent**: Better assistance over time
- **Ephemeral**: Reduced surveillance footprint

Strategies:
- **User control**: Explicit opt-in for memory categories
- **Expiration**: Time-bounded retention with automatic deletion
- **Local-first**: Storage on user's machine rather than cloud

### Shared vs. Private Knowledge

Balancing individual personalization with team consistency:
- **Fully shared**: Team alignment but no personalization
- **Fully private**: Personal optimization but repeated onboarding

Strategies:
- **Convention files**: Shared knowledge in version control
- **Private overlays**: Personal preferences layered atop shared base
- **Selective sharing**: User chooses what to contribute to team knowledge

## Failure Modes

### Memory Corruption

- **Partial writes**: System crashes leaving memory files inconsistent
- **Concurrent modifications**: Multiple sessions writing simultaneously
- **Schema drift**: Changes in memory format breaking older entries

### Index Overflow

- **Unbounded growth**: Indexes growing beyond context window limits
- **Discovery failures**: Too many entries making relevant memories hard to find
- **Maintenance burden**: Excessive storage and synchronization overhead

### Stale Memories

- **Outdated information**: Project changes rendering memories incorrect
- **Conflict accumulation**: Contradictory memories from different sessions
- **False confidence**: Agent relying on obsolete knowledge

### Extraction Failures

- **Missed salience**: Important information not recognized as worth storing
- **Over-extraction**: Trivial details cluttering memory
- **Misattribution**: Incorrect categorization (user preference vs. temporary context)

## Alternative Approaches

### Vector Database Retrieval

Store memories as embeddings with semantic retrieval:
- **Pros**: Query by meaning, not just keywords
- **Cons**: Requires embedding model, retrieval can be noisy

### Structured Knowledge Graphs

Represent knowledge as entities and relationships:
- **Pros**: Explicit relationships, inference capabilities
- **Cons**: Complex schema management, query construction overhead

### External Knowledge Bases

Integrate with external systems (wikis, documentation, CRM):
- **Pros**: Leverage existing organizational knowledge
- **Cons**: Synchronization complexity, access control challenges

### Ephemeral Context Only

Avoid persistence entirely, relying solely on context window:
- **Pros**: No privacy concerns, no stale data, simpler implementation
- **Cons**: Repeated onboarding, no learning across sessions
