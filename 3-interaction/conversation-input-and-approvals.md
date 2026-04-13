# Conversation Input and Approval Patterns

The input layer of an agentic CLI bridges user intent and system action, handling everything from simple queries to complex multi-line inputs, file attachments, and permission workflows.

## Input Patterns for Terminal Applications

Text input in terminal environments operates under constraints: no pointing device (typically), limited screen real estate, and the expectation of immediate feedback.

### Single-Line vs. Multi-Line Input

**Single-Line Mode**
- Optimized for quick queries and commands
- Immediate submission (Enter key)
- History navigation (up/down arrows)
- Compact display fitting in one row

**Multi-Line Mode**
- Supports longer content: code blocks, configuration, detailed descriptions
- Requires explicit submission (special key combination or delimiter)
- Height-adjustable input area
- Indentation handling for structured content

### Input State Machines

Sophisticated input handling often uses state machines to manage complexity:

```
┌─────────┐      ┌─────────┐      ┌─────────┐
│  Idle   │─────>│  Input  │─────>│ Submit  │
└─────────┘      └─────────┘      └────┬────┘
       ▲                      │        │
       └──────────────────────┘        ▼
                                  ┌─────────┐
                                  │ Process │
                                  └─────────┘
```

Common states include:
- **Idle**: Awaiting input, possibly showing placeholder
- **Composing**: Actively entering text
- **Reviewing**: Examining attached context or proposed actions
- **Submitting**: Transitioning to processing
- **Processing**: Input handled, awaiting response

## Text Editing Modes

Different editing paradigms suit different user preferences and tasks.

### Standard Line Editing

Default behavior modeled after common shell conventions:

- **Cursor movement**: Arrow keys, Home/End
- **Text manipulation**: Backspace, Delete, Ctrl+K (kill to end)
- **History**: Up/Down for previous inputs
- **Submission**: Enter submits, Shift+Enter for new line

Benefits: Familiar to shell users, minimal learning curve.

### Modal Editing

Advanced users may prefer modal patterns (similar to Vim):

**Insert Mode**
- Text entry as in standard editors
- Esc exits to command mode

**Command Mode**
- Single-key commands for navigation and editing
- Composable operations (e.g., "delete 2 words")
- Registers for copy/paste
- Search and replace

Benefits: Efficient for power users, reduced keystrokes for common operations.
Costs: Learning curve, mode confusion, potential for unintended commands.

### Decision Factors

| Factor | Standard | Modal |
|--------|----------|-------|
| Learning curve | Low | High |
| Efficiency (expert) | Moderate | High |
| Error rate (novice) | Low | Higher |
| Implementation complexity | Lower | Higher |

## Keyboard Handling and Shortcuts

Terminal applications must manage a complex landscape of keyboard shortcuts, balancing user expectations against conflicts.

### Shortcut Categories

**Global Shortcuts**
- Active regardless of current mode or focus
- Examples: Cancel operation, quit application, toggle help

**Contextual Shortcuts**
- Meaningful only in specific states
- Examples: Submit in input area, expand in message list

**Chord Sequences**
- Multi-key combinations (e.g., Ctrl+K followed by Ctrl+C)
- Enable more shortcuts than single-key chords allow
- Require timeout handling for incomplete chords

### Conflict Resolution

Multiple subsystems may compete for the same keys:

- **Priority levels**: Input handling takes precedence over global shortcuts
- **Context stacking**: Inner contexts intercept keys before outer contexts
- **Escape hatches**: Universal key to bypass all handlers (e.g., Ctrl+C)
- **User configuration**: Allowing customization of bindings

### Discoverability Challenges

Terminal UIs lack menu bars or visible button hints:

- **Help overlays**: On-demand display of available shortcuts
- **Contextual hints**: Showing relevant shortcuts based on current state
- **Tutorial modes**: Guided introduction to key bindings
- **Cheat sheets**: External documentation for reference

## Contextual Overlays and Autocomplete

Input assistance mechanisms appear temporarily over the main interface.

### Autocomplete Systems

**Completion Sources**
- File paths: Directory contents, fuzzy matching
- Commands: History, available slash commands
- Context-aware: Symbol names, variable references
- Semantic: Based on conversation content

**Presentation Patterns**
- Dropdown list below cursor
- Inline ghost text showing suggested completion
- Sidebar with documentation preview

**Interaction Model**
- Tab accepts highlighted suggestion
- Arrow keys navigate suggestions
- Escape or continue typing dismisses overlay
- Partial completion accepts common prefix

### Input Attachments

Beyond plain text, users may attach:

- **Files**: Drag-and-drop or paste paths, with preview
- **Images**: Rendered as thumbnails or links
- **Context references**: Previous messages, code blocks
- **Structured data**: Tables, diagrams

Attachment UI considerations:
- **Space efficiency**: Compact representation not consuming excessive rows
- **Removability**: Clear mechanism to detach before submission
- **Validation**: Immediate feedback on attachment validity

### Overlay Management

Multiple overlays may compete for display:

- **Stacking**: Last-opened overlay on top
- **Mutual exclusion**: Certain overlays close others
- **Z-order**: Predefined priority for common cases
- **Dimming**: Background content dimmed to emphasize overlay

## Permission and Approval UX

Agentic systems require user consent for sensitive operations. The approval interface must balance security with flow.

### Urgency Levels

Not all approvals warrant equal interruption:

**Blocking**
- Halt all activity until resolved
- Full-screen or prominent modal display
- Appropriate for destructive or irreversible actions

**Non-Blocking**
- Allow continued interaction
- Badge or indicator in peripheral UI
- Suitable for low-risk operations or background tasks

**Batch Queue**
- Collect multiple approvals for bulk review
- Reduce interruption frequency
- Risk: Delayed awareness of pending operations

### Information Architecture

Effective approval dialogs communicate:

- **What**: Clear description of the requested action
- **Why**: Context explaining why the agent is requesting this
- **Scope**: Boundaries of what will be affected
- **Consequences**: Potential side effects or risks
- **Alternatives**: Other options if this is declined

### Granularity Options

Users need control over permission scope:

- **Once**: Allow only this specific invocation
- **Session**: Allow for duration of current conversation
- **Always**: Persistent approval for this pattern
- **Conditional**: Allow with constraints (e.g., "only in this directory")

### Semantic Permission Bundles

Rather than approving individual operations, users may grant categories:

- **Operation type**: "Allow all file reads"
- **Resource scope**: "Allow edits to test files only"
- **Risk level**: "Allow safe operations automatically"
- **Time bound**: "Allow for next 5 minutes"

Bundle presentation:
- Pre-defined bundles for common workflows
- Custom bundle construction
- Review and modification of active bundles

## Focus Management in Terminal UIs

Unlike windowed interfaces, terminal UIs have a single cursor and must manage focus explicitly.

### Focus States

**Input Focus**
- Keyboard input directed to text entry
- Cursor visible in input area
- Typing immediately affects input buffer

**Navigation Focus**
- Arrow keys scroll or move selection
- Enter activates focused element
- Input area inactive but visible

**Modal Focus**
- Temporary overlay has exclusive focus
- Background interaction disabled
- Dismissal returns to previous focus

### Focus Transitions

Movement between states:

- **Explicit**: Tab/shift-tab or arrow keys
- **Implicit**: Opening an overlay shifts focus automatically
- **Contextual**: Completing input shifts focus to output
- **Emergency**: Cancel key returns focus to safe state

### Scrollback and History

Conversational interfaces accumulate content requiring navigation:

- **Scroll modes**: Free scrolling, follow-bottom, pinned to specific message
- **Search**: Finding text in history
- **Jump navigation**: First/last message, specific message ID
- **Context restoration**: Returning to relevant section after interruption

## Design Trade-offs

### Modal vs. Modeless Approvals

**Modal (Interrupting)**
- Forces attention to the decision
- Higher comprehension, lower error rate
- Interrupts flow, potentially frustrating

**Modeless (Background)**
- Maintains conversation momentum
- Risk of missing important decisions
- Requires vigilant peripheral awareness

### Verbose vs. Concise Approvals

**Verbose**
- Full context, explanation, consequences
- Higher confidence in decisions
- Slower to process, more screen space

**Concise**
- Minimal essential information
- Quick decisions
- Risk of overlooking important details

### Consistency vs. Context Sensitivity

**Consistent Interface**
- Same approval pattern regardless of operation
- Easier to learn, muscle memory develops
- May not optimally suit all operation types

**Context-Sensitive**
- Tailored presentation per operation category
- More relevant information, faster decisions
- More patterns to learn, potential inconsistency

## Failure Modes

### Input-Related Failures

- **Buffer corruption**: Character encoding issues, escape sequence injection
- **Keybinding conflicts**: Multiple handlers claiming same key, unpredictable behavior
- **Focus loss**: Keyboard input not reaching intended target
- **Paste handling**: Large pastes overwhelming input buffer or triggering unintended submissions

### Approval System Failures

- **Consent fatigue**: Users habitually approving without reading, undermining security
- **Alert desensitization**: Too many non-critical approvals causing important ones to be missed
- **Timing attacks**: Malicious operations timed to appear when users are likely to auto-approve
- **Scope confusion**: Users misunderstanding what they are approving

### Accessibility Concerns

- **Screen readers**: Complex terminal UIs may not expose semantics correctly
- **Motor impairments**: Reliance on keyboard shortcuts without alternatives
- **Cognitive load**: Too many simultaneous UI elements overwhelming users

## Alternative Approaches

### Pre-Authorized Policies

Rather than per-operation approval:
- **Risk-based**: Automatically approve low-risk, flag high-risk
- **Time-based**: Maintenance windows with elevated permissions
- **Policy files**: Declarative rules governing what requires approval

### Post-Hoc Review

- **Audit trails**: Comprehensive logging of all actions
- **Undo capabilities**: Ability to reverse operations
- **Anomaly detection**: Flagging unusual patterns for review

### Progressive Disclosure

- **Simple mode**: Default approval patterns, minimal interruptions
- **Advanced mode**: Granular control for power users
- **Automatic escalation**: Increasing scrutiny as operation risk increases
