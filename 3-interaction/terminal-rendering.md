# Terminal Rendering and Interface Patterns

Terminal-based user interfaces for agentic systems present unique challenges: limited display real estate, varied terminal capabilities, and the need to present rich conversational content within a text-only medium. This section explores architectural patterns for building responsive, capable terminal interfaces.

## Terminal UI Architecture Patterns

Two dominant approaches exist for terminal interface construction: retained-mode component systems and immediate-mode rendering.

### Retained-Mode (Component-Based) Systems

In this model, the interface maintains a tree of components that persist across frames, similar to web or desktop GUI frameworks:

```
┌─────────────────────────────────────┐
│  Component Tree                     │
│  ├── App                           │
│  │   ├── Header                    │
│  │   ├── MessageList               │
│  │   │   ├── Message (n)           │
│  │   │   └── Message (n+1)        │
│  │   └── InputArea                 │
└─────────────────────────────────────┘
         │
         ▼ Reconciliation
┌─────────────────────────────────────┐
│  Layout Engine (Flexbox/Yoga)       │
│  ├── Calculate positions            │
│  └── Determine dimensions           │
└─────────────────────────────────────┘
         │
         ▼ Diffing
┌─────────────────────────────────────┐
│  Frame Buffer                       │
│  ├── Previous state                 │
│  ├── Current state                  │
│  └── Delta calculation              │
└─────────────────────────────────────┘
         │
         ▼ Output
┌─────────────────────────────────────┐
│  ANSI Escape Sequences              │
└─────────────────────────────────────┘
```

**Benefits**
- Familiar component model for developers
- Automatic dirty-tracking minimizes unnecessary redraws
- Layout engines handle positioning automatically
- State management follows established patterns

**Costs**
- Memory overhead from retained component tree
- Reconciliation complexity for large trees
- Dependency on layout engine performance

### Immediate-Mode Rendering

In immediate mode, the interface is redrawn completely each frame, with no persistent component state:

```
Frame Loop:
  1. Collect current state
  2. Draw header based on state
  3. Draw visible messages
  4. Draw input area
  5. Output complete frame
```

**Benefits**
- Simplicity: no reconciliation, no retained state
- Predictable performance characteristics
- Lower memory footprint

**Costs**
- Higher baseline CPU usage (redraw everything)
- No automatic layout management
- Manual optimization for large content areas

### Hybrid Approaches

Many systems combine both models:
- **Structural components**: Retained-mode for layout containers (headers, sidebars)
- **Content areas**: Immediate-mode or virtualized for large scrollable regions
- **Input handling**: Immediate-mode for real-time responsiveness

## The REPL Pattern in Agentic Systems

The Read-Eval-Print Loop is the fundamental interaction pattern for conversational CLI tools, but agentic systems extend it significantly.

### Classical REPL

Traditional REPLs follow a strict linear sequence:

```
Read → Eval → Print → [Loop]
```

Each phase is blocking and sequential, with the user waiting for evaluation to complete before the next input.

### Extended REPL for Agentic Systems

Agentic interfaces require a more sophisticated loop:

```
┌─────────────────────────────────────────────────────────────┐
│                        Input Phase                          │
│  Read user input, handle interrupts, manage attachments     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Processing Phase                       │
│  Submit to reasoning engine, show progress indicators       │
│  Handle concurrent: tool execution, background tasks        │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                       Output Phase                          │
│  Stream responses, render tool results, update display      │
│  Handle: partial outputs, syntax highlighting, formatting   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Background Monitoring                    │
│ Continue tracking: async tasks, notifications, state changes│
└─────────────────────────────────────────────────────────────┘
```

### Non-Blocking Input

A critical requirement is maintaining input responsiveness while processing:

- **Interrupt handling**: Ctrl+C or equivalent to cancel current operation
- **Background status**: Showing that work continues even when not actively printing
- **Input queuing**: Allowing users to type the next query while the current one processes

## Message Display and Virtualization

Conversational interfaces quickly accumulate content that exceeds terminal capacity.

### Message Architecture

Messages typically contain multiple content types:

- **Plain text**: Natural language responses
- **Code blocks**: Syntax-highlighted source code
- **Tool representations**: Collapsible views of tool invocations and results
- **Structured data**: Tables, lists, formatted output
- **Interactive elements**: Buttons, links, or action triggers

### Virtualization Strategies

For long conversations, rendering every message becomes prohibitively expensive:

**Viewport-Based Virtualization**
- Only render messages visible in the current scroll viewport
- Maintain lightweight metadata for off-screen messages
- Dynamically load content as user scrolls

**Windowed History**
- Keep N most recent messages in full detail
- Summarize or collapse older content
- Provide navigation to expand specific historical messages

**Progressive Disclosure**
- Render message headers immediately
- Load content lazily when scrolled into view
- Collapse large outputs (logs, stack traces) behind expand controls

### Message Grouping and Threading

Complex interactions benefit from visual grouping:

- **Turn grouping**: User query + agent response as a visual unit
- **Tool sequences**: Related tool invocations grouped under a common header
- **Sub-agent activity**: Teammate or background task output visually distinguished
- **Thinking blocks**: Intermediate reasoning shown separately from final output

## Terminal Capabilities and ANSI

Terminals vary dramatically in supported features. Robust systems adapt gracefully.

### Capability Detection

Rather than assuming feature availability, systems detect or probe:

- **Color support**: 16 colors, 256 colors, true color (24-bit)
- **Cursor control**: Positioning, visibility, shape changes
- **Mouse tracking**: Click and scroll events
- **Hyperlinks**: OSC 8 hyperlinks (clickable URLs)
- **Alternative screen**: Dedicated buffer for fullscreen apps

Detection methods include:
- Environment variable inspection (`TERM`, `COLORTERM`)
- Terminfo database queries
- Feature probing (sending queries and parsing responses)
- Heuristics based on terminal emulator identification

### ANSI Escape Sequences

The lingua franca of terminal control:

**Cursor Control**
- Positioning: Move to specific row/column
- Visibility: Show/hide cursor
- Shape: Block, underline, bar styles

**Text Formatting**
- Colors: Foreground, background, via 16/256/RGB palettes
- Styles: Bold, italic, underline, strikethrough
- Reset: Return to default state

**Screen Management**
- Clear: Full screen, line, or to end of line
- Scroll: Scroll regions, alternate screen buffer
- Title: Set terminal window title

**Input Control**
- Mouse: Enable/disable mouse event reporting
- Bracketed paste: Distinguish pasted text from typed input

### Graceful Degradation

When features are unavailable, systems fall back gracefully:

- **No true color**: Use 256-color palette approximations
- **No mouse**: Provide keyboard-only navigation
- **No alternate screen**: Manage scrollback carefully in main buffer
- **Limited Unicode**: Prefer ASCII art or simple indicators

## Layout in Character Grids

Terminals are fundamentally grids of character cells, not pixel-addressable canvases.

### Layout Engines

Several approaches handle positioning within the grid:

**Fixed Layout**
- Explicit row/column positioning
- Simple but rigid, doesn't adapt to terminal resizing

**Flow Layout**
- Content fills available width, wraps to next line
- Works well for text, challenging for complex UIs

**Constraint-Based (Flexbox)**
- Flex direction, alignment, justification
- Automatic distribution of available space
- Adaptable to varying terminal sizes

### Responsive Considerations

Terminal UIs must handle varying dimensions:

- **Minimum viable size**: Core functionality must work at small sizes (e.g., 80x24)
- **Wide terminal utilization**: Using additional width for side-by-side content
- **Height adaptation**: Scrolling, virtualization, or pagination for limited height
- **Resize handling**: Re-layout when terminal dimensions change

## Progress Feedback and Activity Indication

Users need visibility into ongoing operations, especially during long-running reasoning or tool execution.

### Thinking Indicators

When the reasoning engine is processing but not yet producing output:

- **Animated indicators**: Spinners, dots, or progress bars
- **Throttle sensitivity**: Animation speed appropriate to operation duration
- **Completion transition**: Clear visual shift from "processing" to "done"

### Tool Execution Feedback

Visual representation of tool invocation:

- **Pending**: Tool requested but not yet executed (awaiting permission)
- **Running**: Tool actively executing
- **Completed**: Tool finished, result available
- **Failed**: Error occurred, details accessible

### Multi-Agent Activity

When multiple agents operate concurrently:

- **Individual indicators**: Per-agent progress or status
- **Summary views**: High-level aggregate status
- **Detail expansion**: Drill-down into specific agent activity

### Notification Systems

Background events that require user attention:

- **Toast-style**: Brief, auto-dismissing notifications
- **Persistent badges**: Indicators requiring explicit acknowledgment
- **Inbox model**: Centralized location for all notifications

## Design Trade-offs

### Visual Richness vs. Compatibility

More sophisticated rendering requires newer terminal emulators:
- **Rich approach**: True color, Unicode box-drawing, complex layouts
- **Compatible approach**: 16 colors, ASCII art, simple layouts

Hybrid strategies provide progressive enhancement based on detected capabilities.

### Latency vs. Fidelity

High-quality rendering may increase latency:
- **Immediate feedback**: Render simple indicators instantly, enhance progressively
- **Full quality**: Wait for complete layout before displaying
- **Streaming**: Render partial results as they arrive

### Consistency vs. Platform Fit

Terminals vary across platforms:
- **Consistent experience**: Same appearance everywhere (may feel foreign on some platforms)
- **Native feel**: Adapt to platform conventions (more work, potentially inconsistent training)

## Failure Modes

### Rendering Failures

- **Escape sequence leaks**: Raw ANSI codes appearing as text
- **Layout corruption**: Misaligned elements due to width miscalculations
- **Screen artifacts**: Previous frame content not properly cleared
- **Flickering**: Insufficient double-buffering causing visible redraws

### Capability Misdetection

- **False positives**: Assuming features that aren't actually supported
- **False negatives**: Falling back unnecessarily, degrading experience
- **Terminal emulator changes**: Features appearing/disappearing during session

### Performance Pathologies

- **Infinite layout loops**: Cyclical dependencies in constraint solving
- **Memory leaks**: Retained component trees growing without bound
- **Redraw storms**: Excessive frame updates consuming CPU

### Interaction Failures

- **Focus loss**: Keyboard input not reaching intended component
- **Keybinding conflicts**: Multiple handlers competing for same shortcuts
- **Race conditions**: Input processed during state transitions

## Alternative Approaches

### Web-Based Interfaces

Rather than terminal rendering, provide a web interface:
- **Pros**: Rich rendering, familiar interaction patterns, media support
- **Cons**: Requires browser, network connectivity, different security model

### Editor Integration

Embedding within an IDE or editor:
- **Pros**: Context awareness, file navigation, integrated debugging
- **Cons**: Tied to specific editor, varying extension capabilities

### Plain Text with Escapes

Minimalist approach using basic ANSI only:
- **Pros**: Universal compatibility, simple implementation, low resource use
- **Cons**: Limited expressiveness, harder to build complex interactions
