# Authentication, Policy, and Sandboxing

Agentic CLI tools operate at the intersection of user convenience and system security. They execute with the user's privileges, access sensitive resources, and make autonomous decisions. This section explores the mechanisms for establishing identity, enforcing policies, and containing potential harm.

## Configuration Hierarchy and Precedence

Before any operation, the system must resolve its configuration from potentially conflicting sources. A well-designed hierarchy balances user autonomy with administrative control and operational flexibility.

### Typical Precedence Levels

Configurations typically resolve from lowest to highest precedence:

1. **Built-in defaults**: Hardcoded safe defaults ensuring basic functionality
2. **Global user settings**: User-specific preferences applied across all projects
3. **Project settings**: Shared configuration committed with the repository
4. **Local overrides**: Machine-specific or sensitive settings (typically excluded from version control)
5. **CLI flags**: Runtime overrides for one-time adjustments
6. **Enterprise policies**: Administrator-defined settings that cannot be overridden

Higher-precedence sources override lower ones. This layering allows teams to establish common defaults while accommodating individual needs and organizational requirements.

### Enterprise Policy Integration

In managed environments, administrators need assurance that user tools comply with organizational policies:

- **OS-level enforcement**: On macOS via configuration profiles, on Windows via registry policies
- **Immutable policies**: Enterprise settings that cannot be modified by the user through CLI or UI
- **Auditing and reporting**: Logging configuration state for compliance verification

The mechanism varies by platform but the principle remains: administrative controls take precedence over user preferences.

### Configuration Resolution Pipeline

Resolving final configuration values involves several steps:

```
1. Load each source independently
   └── Parse file (JSON, YAML)
   └── Validate schema
   └── Apply source-specific defaults
2. Merge sources by precedence
   └── Deep merge objects
   └── Concatenate arrays (for permission rules, etc.)
3. Apply runtime environment
   └── Substitute environment variables
   └── Resolve relative paths
4. Final validation
   └── Check cross-setting consistency
   └── Ensure required values are present
```

### Hot Reloading and Change Detection

Configuration isn't necessarily static. Systems may monitor configuration files for changes:

- **File watching**: Detecting external edits (e.g., user modifying settings in an editor)
- **Debouncing**: Waiting for write operations to complete before reloading
- **Internal write filtering**: Ignoring changes triggered by the tool's own configuration updates
- **Policy polling**: Periodically checking for enterprise policy changes when filesystem watching isn't available

This enables dynamic reconfiguration without restarting sessions, though some changes (like model selection) may require explicit acknowledgment.

## Authentication Patterns

Agentic tools often require authentication to external services: API providers, version control systems, cloud platforms.

### Token Management

Secure storage of credentials is paramount:

- **System keychains**: Using OS-provided credential storage (macOS Keychain, Windows Credential Manager, Linux secret-service)
- **Environment variables**: Accepting credentials from environment for containerized or CI environments
- **Configuration files**: Storing tokens in user-specific settings files (with appropriate file permissions)

### OAuth Flows

For services supporting OAuth, the typical flow involves:

1. **Initiation**: User requests authentication, system opens browser to authorization endpoint
2. **Callback handling**: Local HTTP server or protocol handler receives authorization code
3. **Token exchange**: Trading code for access and refresh tokens
4. **Secure storage**: Persisting tokens in system keychain, never in plain text files
5. **Refresh handling**: Automatically obtaining new access tokens when current ones expire

### Trust Boundaries

Authentication establishes what the tool is allowed to do on behalf of the user:

- **Explicit scopes**: Requesting only permissions actually needed (read vs. write access)
- **User consent**: Requiring explicit approval for sensitive scopes
- **Revocation support**: Providing mechanisms to disconnect and invalidate tokens

## OAuth 2.0 and PKCE Patterns

Modern authentication for CLI tools increasingly relies on OAuth 2.0 rather than static API keys, enabling delegated authorization without credential sharing.

### Authorization Code Flow with PKCE

The Authorization Code flow with Proof Key for Code Exchange (PKCE) is the recommended pattern for native applications:

```
1. Client generates code_verifier and code_challenge
2. Opens browser to authorization endpoint with code_challenge
3. User authenticates and authorizes
4. Authorization server redirects to local callback with authorization code
5. Client exchanges code + code_verifier for tokens
6. Receives access_token and refresh_token
```

**PKCE Protection**
The code_challenge prevents authorization code interception attacks. Even if an attacker captures the authorization code, they cannot exchange it without the original code_verifier.

### Token Lifecycle Management

OAuth tokens have distinct lifetimes and purposes:

**Access Tokens**
- Short-lived (minutes to hours)
- Used for API authentication
- Contains embedded authorization claims (scopes)

**Refresh Tokens**
- Long-lived (days to months)
- Used solely to obtain new access tokens
- Requires secure storage with rotation on use

**Token Refresh Strategies**
- **Proactive**: Refresh before expiration during idle periods
- **Reactive**: Refresh on 401 responses, with retry logic
- **Grace periods**: Accepting slightly expired tokens during refresh windows

### Scope Management

Scopes define the boundaries of delegated access:

- **Minimal scopes**: Requesting only permissions immediately needed
- **Progressive authorization**: Adding scopes as new features are used
- **Scope verification**: Validating token grants match requested permissions

### Alternative: API Key Patterns

OAuth is not always appropriate. API keys remain viable for:
- **Non-interactive environments**: CI/CD pipelines, background jobs
- **Service accounts**: Machine-to-machine authentication
- **Quick start**: Simpler setup for initial experimentation

API key hierarchies typically prioritize:
1. Environment variables (per-session override)
2. External secret managers (1Password, AWS Secrets Manager, HashiCorp Vault)
3. Local secure storage (keychain, credential managers)
4. Configuration files (with appropriate file permissions)

## Workspace Trust Models

Before executing operations, systems must establish trust boundaries. The concept of "workspace trust" addresses whether the current directory and its contents should be treated as safe for automated operations.

### Trust Boundaries

Trust decisions typically consider:

- **Explicit trust**: User has previously marked this directory as trusted
- **Parent directory trust**: Child directories of trusted paths inherit trust
- **Version control context**: Git repositories with recognized remotes
- **Recency**: Directories accessed recently maintain temporary trust

### Managed vs Unmanaged Contexts

Different execution contexts warrant different trust assumptions:

**Unmanaged (Personal)**
- User is fully responsible for trust decisions
- Local configuration files are authoritative
- No external policy enforcement

**Managed (Enterprise)**
- Organization controls trust boundaries
- Restricted fallback to local credentials
- Audit requirements may mandate explicit approval

### Cross-Contamination Prevention

When switching between contexts, systems should:
- Clear caches that might contain sensitive data
- Re-validate trust assumptions
- Prevent credential leakage between managed and unmanaged sessions

## Permission Systems

Beyond authentication (who are you?), agentic systems need authorization (what can you do?). Permission systems govern what actions the agent can take autonomously versus what requires explicit user approval.

### Permission Granularity

Permissions may be defined at various levels:

- **Global policies**: Default rules applied to all operations
- **Per-tool permissions**: Rules specific to categories of actions (file operations, shell execution, web access)
- **Resource-specific rules**: Permissions tied to specific paths, hosts, or resources
- **Contextual permissions**: Rules that vary based on detected environment (trusted vs. untrusted workspace)

### Common Permission Modes

Most systems implement a tiered approach:

- **Allow**: The operation proceeds without interruption
- **Ask**: The system pauses and requests explicit user confirmation
- **Deny**: The operation is rejected immediately

These modes may apply differently based on the specific operation and context. For example, reading files might be allowed by default, while writing requires explicit confirmation.

### Permission Caching and Persistence

To reduce friction, decisions can be cached:

- **Session-scoped**: Remembering approvals for the duration of the current session
- **Persistent**: Storing approvals across sessions (with expiration or revocation)
- **Rule generation**: Converting individual approvals into reusable permission rules

Care must be taken to ensure cached permissions don't become stale as contexts change (e.g., after switching to a different project).

## Advanced Permission Validation Techniques

Beyond simple allow/deny rules, sophisticated systems employ deeper analysis to make permission decisions.

### Command Validation Strategies

Different approaches to determining whether a shell command should be permitted:

**Pattern-Based Validation**
- **Regular expressions**: Matching command strings against safe/unsafe patterns
- **Glob patterns**: File path matching with wildcards
- **Limitations**: Vulnerable to parser differentials where commands look safe to regex but execute differently in shell

**Abstract Syntax Tree (AST) Parsing**
- **Structural analysis**: Parsing commands into syntax trees before execution
- **Fail-closed principles**: If parsing produces unexpected node types, default to "ask" rather than allowing
- **Argv extraction**: Extracting trustworthy argument lists from parsed structure
- **Complexity handling**: Commands too complex to parse safely default to manual approval

**Semantic Analysis**
- **Path resolution**: Determining which files a command will actually access
- **Command classification**: Identifying read-only vs. destructive operations
- **Network detection**: Recognizing commands with external communication

### Path Constraint Validation

Filesystem operations require careful path validation:

**Directory Traversal Prevention**
- Rejecting paths containing parent directory references (../)
- Normalizing paths before validation
- Validating resolved absolute paths against allowed directories

**System Directory Protection**
- Blocking or requiring explicit approval for operations on system paths
- Maintaining lists of sensitive directories (home configuration, system binaries)
- Preventing accidental modification of critical system state

**Working Directory Boundaries**
- Enforcing that operations stay within project scope
- Requiring explicit approval for operations escaping the workspace
- Handling symlinks that might point outside boundaries

### Dynamic vs Static Analysis

Permission validation can occur at different times:

**Static Analysis (Before Execution)**
- Analyzing command strings without executing them
- Determining potential effects without side effects
- Limitations: Cannot predict runtime-dependent behavior

**Dynamic Analysis (During Execution)**
- Observing actual behavior as it happens
- Using system call interposition or LD_PRELOAD
- Can detect and block unexpected actions in real-time

**Hybrid Approaches**
- Static analysis for initial filtering
- Dynamic monitoring as defense in depth
- Escalating to dynamic analysis when static analysis is insufficient

## Sandboxing and Isolation

Even with permission systems, bugs or prompt injection attacks may cause unintended actions. Sandboxing provides defense in depth.

### Execution Contexts

Different operations may run in varying isolation levels:

- **In-process**: Direct function calls with full memory access (fastest, least isolated)
- **Subprocess**: Separate process with limited privileges (moderate overhead, OS-enforced boundaries)
- **Containerized**: Namespaces and cgroups providing filesystem, network, and resource isolation (higher overhead, stronger boundaries)
- **Virtualized**: Full VM isolation (highest overhead, strongest boundaries)

The appropriate level depends on the trustworthiness of the operation and the potential consequences of failure.

### Filesystem Restrictions

Common sandboxing techniques for filesystem access:

- **Chroot/jail**: Confining operations to a subtree of the filesystem
- **Read-only mounts**: Preventing modifications to system directories
- **Temporary workspaces**: Performing operations in isolated directories that can be discarded or reviewed before applying
- **Backup creation**: Automatically snapshotting files before modification

### Network Restrictions

For operations with network implications:

- **Egress filtering**: Limiting outbound connections to specific hosts or ports
- **No-network zones**: Executing sensitive operations without any network access
- **Proxy enforcement**: Routing all traffic through monitored proxies

### Resource Limits

Preventing denial-of-service through resource exhaustion:

- **CPU time limits**: Terminating operations that exceed allocated processing time
- **Memory caps**: Preventing memory exhaustion from large file operations or infinite loops
- **Disk quotas**: Limiting temporary file usage
- **Rate limiting**: Throttling frequent operations

## Tool-Specific Safety

Different tool categories warrant different safety approaches:

### Shell Execution

Shell commands are particularly dangerous due to their power and potential for side effects:

- **Command preview**: Showing the exact command to be executed before running
- **Dry-run modes**: Simulating execution to show what would change
- **Working directory restrictions**: Preventing commands that escape the project context
- **Dangerous pattern detection**: Recognizing commands with irreversible or wide-ranging effects

### File Operations

Reading and writing files requires careful handling:

- **Path traversal prevention**: Rejecting or sanitizing paths containing parent directory references
- **Binary detection**: Recognizing and handling binary files differently from text
- **Large file handling**: Streaming or chunking large files rather than loading entirely into memory
- **Concurrent access**: Handling cases where files are modified by external processes during agent operations

### Code Execution

When the agent generates and executes code:

- **Syntax validation**: Verifying generated code is syntactically valid before execution
- **Timeout enforcement**: Preventing infinite loops or long-running computations
- **Output sanitization**: Filtering potentially harmful escape sequences from command output

## Audit and Observability

Security mechanisms are only effective if their operation is observable:

### Logging

Comprehensive logging of security-relevant events:

- **Permission decisions**: Recording when operations were allowed, denied, or required approval
- **Configuration changes**: Tracking modifications to settings and policies
- **Authentication events**: Logging sign-ins, token refreshes, and disconnections

### Tamper Evidence

Mechanisms to detect if security controls have been bypassed:

- **Configuration integrity**: Hashing or signing policy files to detect unauthorized modification
- **Audit trail protection**: Append-only logs that record attempted deletions or modifications

### User Visibility

Ensuring users understand what the system is doing:

- **Clear permission UI**: Unambiguous presentation of what is being requested and why
- **Operation summaries**: Concise descriptions of tool invocations before execution
- **Post-hoc review**: Ability to see what actions were taken during a session

## Design Trade-offs

### Security vs. Convenience
More restrictive permission systems reduce risk but increase friction. Each approval request interrupts the user's flow.

Strategies to balance these concerns:
- **Smart defaults**: Allowing safe operations (reading files in the project) while requiring approval for risky ones (deletions, shell commands)
- **Progressive trust**: Starting restrictive and offering to remember approvals for specific resources
- **Batch approvals**: Grouping related operations for single confirmation

### Completeness vs. Performance
Comprehensive sandboxing adds overhead. Container startup time, in particular, may exceed the duration of the operation being isolated.

Strategies to balance these concerns:
- **Tiered isolation**: Lightweight restrictions for common operations, heavier isolation for unusual or high-risk actions
- **Pre-warmed sandboxes**: Maintaining ready-to-use isolated environments
- **Selective application**: Applying sandboxing only to untrusted or high-stakes operations

### Flexibility vs. Simplicity
Rich permission systems allow fine-grained control but become difficult to reason about.

Strategies to balance these concerns:
- **Principled defaults**: Sensible out-of-box behavior requiring no configuration
- **Rule visualization**: Helping users understand what rules apply and why
- **Conflict detection**: Warning when rules may interact unexpectedly

### OAuth vs. API Keys
Different authentication mechanisms suit different contexts:

**OAuth 2.0 Advantages**
- Delegated authorization without credential sharing
- Granular scope control
- Built-in expiration and refresh mechanisms
- User can revoke access without changing passwords

**OAuth 2.0 Disadvantages**
- Complex implementation
- Requires browser interaction (challenging for headless environments)
- Token management complexity (refresh, rotation, storage)
- Dependency on external identity providers

**API Key Advantages**
- Simple to implement and understand
- Works in non-interactive environments
- No external dependencies for authentication

**API Key Disadvantages**
- All-or-nothing access (no granular scopes)
- Long-lived credentials increase breach impact
- No standardized revocation mechanism
- Difficult to audit specific key usage

### Pattern Matching vs. AST Analysis
Command validation can use different techniques with different trade-offs:

**Pattern Matching (Regex/Glob)**
- **Pros**: Fast, simple to implement, easy to audit
- **Cons**: Vulnerable to parser differentials, false positives/negatives, cannot understand complex structures

**AST Analysis**
- **Pros**: Structural understanding, handles complex commands, more accurate classification
- **Cons**: Slower, requires language-specific parsers, complex implementation, may fail on edge cases

**Hybrid Recommendation**
- Use pattern matching for quick filtering
- Escalate to AST analysis when patterns are insufficient
- Maintain audit logs of which validation method was used

## Failure Modes

### Authentication Failures

**Token Leakage**
- Access tokens or refresh tokens exposed in logs, process listings, or error messages
- Insecure storage (plain text files, unencrypted environment variables)
- Clipboard retention of copied tokens

**Refresh Token Rotation Failures**
- Race conditions during concurrent refresh attempts
- Network failures during rotation leaving tokens in inconsistent state
- Clock skew causing premature token expiration detection

**Trust Boundary Violations**
- Operating on untrusted directories without explicit approval
- Trust inheritance across directory boundaries unexpectedly
- Cross-contamination between managed and unmanaged contexts

### Permission System Failures

**Permission escalation**: A sequence of individually permitted actions combining into unauthorized access
**Policy bypass**: Exploiting gaps between different enforcement mechanisms
**Sandbox escape**: Vulnerabilities in isolation mechanisms allowing breakout
**Configuration injection**: Malicious settings files causing unintended permissions
**Consent fatigue**: Users habitually approving requests without reading, undermining the permission system
**Stale permissions**: Cached approvals applying to resources that have changed ownership or sensitivity

### Validation Technique Failures

**AST Parsing Bypasses**
- Parser differentials where malicious commands parse safely but execute dangerously
- Unicode or encoding tricks that confuse the parser
- Shell-specific syntax not handled by generic parsers

**Pattern Matching Failures**
- Overly permissive regex patterns matching unintended commands
- Escaped characters bypassing simple string matching
- Case sensitivity or locale-dependent matching issues

**Path Validation Bypasses**
- Symlink attacks redirecting allowed paths to sensitive locations
- Unicode normalization differences between validation and execution
- Race conditions between path validation and file access
