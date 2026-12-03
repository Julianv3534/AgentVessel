# AGENT.md — AgentVessel

## 1. Project overview

AgentVessel is an open-source, local-first virtualization and lifecycle management engine for autonomous AI agents. Its goal is to make agents isolated, portable, inspectable, checkpointable and forkable execution units.

The conceptual analogy is **Docker for AI agents**, with microVMs as the isolation boundary and an agent-aware state layer above them. AgentVessel is infrastructure, not another agent framework, chatbot, IDE or LLM provider.

The primary implementation language is Rust. The initial target is Linux on x86_64 with hardware virtualization (KVM). Firecracker is the proposed initial VM backend; other backends, such as QEMU, may be added later through a stable abstraction. These are initial design decisions, not permanent requirements or claims about implemented functionality.

## 2. Problem statement

Autonomous agents execute code, modify files, install dependencies, interact with tools and make potentially irreversible external requests. Existing application-level orchestration is often insufficient to isolate the environment, recover a failed execution or explore several strategies from the same state.

AgentVessel aims to manage both:

- **Environment state:** VM memory, CPU/device state where supported, virtual disks, processes, filesystem, networking configuration and resource limits.
- **Agent state:** model configuration, conversation history, memory, task progress, tool state and execution metadata, when exposed by a compatible runtime adapter.

A VM snapshot alone does not guarantee semantic recovery of an agent. Application state outside the VM, remote tools, model providers and external side effects require explicit coordination.

## 3. Intended user experience

All commands below are proposed interfaces, not currently implemented commands.

```bash
agentvessel create reverse-engineer --image linux-dev --cpu 2 --ram 2G
agentvessel start reverse-engineer
agentvessel exec reverse-engineer -- python /workspace/main.py
agentvessel ps
agentvessel inspect reverse-engineer
agentvessel logs reverse-engineer
agentvessel pause reverse-engineer
agentvessel resume reverse-engineer
agentvessel snapshot reverse-engineer checkpoint-1
agentvessel rollback reverse-engineer checkpoint-1
agentvessel fork reverse-engineer agent-2 --from checkpoint-1
agentvessel stop reverse-engineer
agentvessel destroy reverse-engineer
```

Future commands may include `pull`, `build`, `run` (create and start), `export`, `import` and `migrate`. The CLI should behave predictably, expose structured JSON output for automation and return meaningful exit codes.

### Example: branching an autonomous reverse-engineering task

An agent examines an authorized binary in a controlled VM. At a stable checkpoint, the operator forks the agent into three independent instances: one performs static analysis, one dynamic analysis and one emulation. Each branch inherits the checkpointed local state and develops independently. The operator compares artifacts and selects a result. Branches do not automatically merge VM memory or application state.

## 4. Architectural model

```text
                     User / automation / agent framework
                                  |
                            AgentVessel CLI
                                  |
                      Local daemon (AgentVesseld)
                                  |
                +-----------------+------------------+
                |                 |                  |
         Lifecycle manager   State store       Policy manager
                |            / snapshot store  / resource limits
                |                 |                  |
                +-----------------+------------------+
                                  |
                         Hypervisor backend
                          (Firecracker first)
                                  |
                                KVM
                                  |
                     +------------------------+
                     | Guest microVM          |
                     | Guest service          |
                     | Agent runtime          |
                     | Tools + workspace      |
                     | Local agent state      |
                     +------------------------+
```

### Components

| Component | Responsibility |
|---|---|
| CLI | Parse commands, communicate with daemon, present output. |
| Daemon | Own lifecycle operations, concurrency, recovery and local API. |
| Lifecycle manager | Validate state transitions and coordinate backend operations. |
| Backend | Abstract VM boot, pause, resume, stop and snapshot capabilities. |
| Image manager | Manage trusted guest kernel/root filesystem and image metadata. |
| State store | Persist instance metadata, operation status, snapshot relationships and resource allocations. |
| Snapshot store | Manage immutable checkpoint artifacts, disk lineage, verification and garbage collection. |
| Guest service | Provide controlled execution, output streaming, health checks and checkpoint coordination. |
| Runtime adapter | Optionally capture and restore framework-specific agent state. |
| Policy manager | Enforce resource quotas, network policy and access restrictions. |

Use a Unix domain socket for local CLI-to-daemon communication. Use a constrained guest communication channel, such as vsock when supported, rather than exposing a guest management service to the public network.

## 5. Lifecycle semantics

```text
Created --> Starting --> Running <--> Paused
   |           |           |             |
   |           +-----------+-------------+--> Failed
   |                       |             |
   +-----------------------+-------------+--> Stopping --> Stopped
                                                              |
                                                              +--> Starting
                                                              +--> Destroyed
```

This diagram is conceptual; allowed transitions must be encoded and tested explicitly. A stopped instance may be restarted if its configuration and persistent disk remain valid. Restart is not the same as restoring a checkpoint. Transitional operations such as snapshotting and restoring must be tracked independently or represented explicitly in the state machine.

- `create`: allocate and persist instance configuration; do not implicitly boot.
- `start`: boot the configured guest and wait for readiness or report failure.
- `pause` / `resume`: suspend or resume VM execution where supported.
- `stop`: request graceful shutdown with a bounded timeout and documented forced-stop fallback.
- `destroy`: remove the instance and its owned resources; preserve independently retained snapshots unless explicitly requested otherwise.
- `snapshot`: create an immutable checkpoint, recording consistency guarantees.
- `rollback`: restore a selected checkpoint; require explicit confirmation or `--force` when discarding newer local state.
- `fork`: create a new identity from a checkpoint, with independent writable storage and network identity.

Operations must handle retries, partial failure and concurrent requests. Never report success before the relevant operation has completed or clearly identify it as asynchronous. Reconcile persistent metadata with actual VM processes and resources after daemon restarts.

## 6. Checkpoints and branching

A checkpoint should eventually contain a versioned manifest describing:

- Parent checkpoint, instance identity and creation timestamp.
- Hypervisor, guest kernel, root filesystem and compatibility information.
- VM memory and device state artifacts when supported.
- Disk state and backing-image references.
- Agent runtime type, serialized agent state and adapter version when available.
- Resource configuration, network policy and integrity hashes.
- Consistency level and known external dependencies.

Distinguish crash-consistent VM checkpoints from coordinated application-consistent checkpoints. For the latter, quiesce the agent and relevant guest writes, capture runtime state, coordinate VM and disk capture, commit the manifest atomically, then resume execution if appropriate. Handle failures without publishing an incomplete checkpoint as valid.

Forks should initially use independent disk copies if necessary for correctness. Copy-on-write storage and incremental snapshots are later optimizations. Never allow two branches to write to the same backing state. Preserve immutable ancestor artifacts while referenced.

**External effects cannot be rolled back by a VM snapshot.** API calls, payments, messages, remote database writes, model requests and external sessions may already have occurred. Use explicit policies, idempotency keys where supported, audit records and reconciliation before retrying external operations. Do not promise deterministic LLM replay or exactly-once execution across external systems.

## 7. Suggested repository layout

```text
agentvessel/
  Cargo.toml                  # Rust workspace
  AGENT.md                    # This guide
  README.md
  crates/
    agentvessel-cli/              # CLI commands
    agentvesseld/                 # Daemon and local API
    agentvessel-core/             # Domain types, lifecycle, errors
    agentvessel-backend/          # Backend contracts and capabilities
    agentvessel-firecracker/      # Firecracker implementation
    agentvessel-store/            # Metadata and checkpoint persistence
    agentvessel-guest/            # Guest service
    agentvessel-protocol/         # Versioned host/guest and CLI API types
  images/                     # Reproducible guest image definitions
  tests/                      # Integration and end-to-end tests
  docs/
    architecture.md
    threat-model.md
    checkpoint-format.md
    decisions/                # Architecture decision records (ADRs)
  scripts/                    # Local development and test helpers
```

This layout is a proposal. Avoid creating empty crates merely to match it; split components when their interfaces become useful.

## 8. Technology choices

| Area | Proposed approach |
|---|---|
| Language | Rust, stable toolchain, Cargo workspace |
| CLI | clap |
| Async runtime | Tokio where async I/O is needed |
| Serialization | serde / serde_json |
| Local metadata | SQLite with migrations and transactional updates |
| Observability | tracing, structured logs |
| Virtualization | Firecracker via its local API; KVM on Linux |
| Guest image | Minimal reproducible Linux guest kernel and root filesystem |
| Guest communication | vsock or another explicitly supported local transport |
| Storage | Plain image files first; evaluate compatible copy-on-write strategies later |

Pin dependencies and backend versions after selecting and testing them. Do not assume a backend supports every feature: expose capability discovery and return clear errors for unsupported operations. Do not implement a custom hypervisor in the MVP.

## 9. Security model

Treat agent code, tool output, guest workloads and imported images as untrusted. The host, daemon, approved administrators and selected hypervisor are within the trusted computing base. A microVM reduces exposure but is not an absolute security guarantee.

- Apply least privilege, backend jailer/sandbox facilities where appropriate, and restrictive host permissions.
- Do not mount arbitrary host directories or expose host credentials, SSH agents, Docker sockets or management APIs by default.
- Use network-deny defaults initially; require explicit policies for egress, DNS and external services. Do not rely on guest firewall configuration alone.
- Enforce CPU, RAM, disk, process and instance limits using appropriate host and guest mechanisms. Reserve host resources.
- Authenticate/authorize access to the daemon socket and management operations; validate instance identifiers and paths.
- Keep secrets out of command-line arguments, logs and exported checkpoints where possible. Treat memory and disk snapshots as sensitive; protect access and document encryption/retention requirements.
- Verify imported images and checkpoint artifacts; validate sizes, paths and manifests before processing.
- Audit privileged operations, checkpoint restore and external action requests without logging secrets by default.
- Never execute tests involving untrusted binaries against the host; use controlled, explicitly authorized samples and isolated environments.

Document residual risks in `docs/threat-model.md`. A production multi-tenant security guarantee is outside the MVP.

## 10. Development roadmap

### Phase 0 — Feasibility spike

- Confirm Linux/KVM availability and boot a minimal Firecracker guest.
- Verify guest command execution and shutdown through a minimal transport.
- Experiment with snapshot/restore and document compatibility and disk requirements.
- Record architecture decisions and reproducible setup instructions.

### Phase 1 — MVP: reliable local VM manager

- Implement a Rust CLI and daemon with a durable instance registry.
- Implement `create`, `start`, `ps`, `inspect`, `exec`, `logs`, `stop`, `destroy`.
- Allocate CPU/RAM, provide isolated writable disk state, and implement default network restrictions.
- Add lifecycle validation, structured errors, cleanup and daemon restart reconciliation.
- Run one guest-hosted agent or ordinary command without integrating a specific LLM framework.

### Phase 2 — Checkpoint and fork

- Implement `pause`, `resume`, `snapshot`, `rollback`, `fork` on supported backend configurations.
- Establish immutable checkpoint manifests, integrity verification and independent fork identities/disks.
- Test restoration of known files and in-memory state where supported.
- Add storage quotas, retention, cleanup and fault-injection tests.

### Phase 3 — Agent-aware state

- Define a small runtime adapter interface for quiescing, exporting and restoring agent state.
- Implement one reference agent runtime or adapter before adding more frameworks.
- Capture task metadata, conversation state, tool progress and model configuration without leaking credentials.
- Demonstrate branching a real task and comparing independent outputs.

### Phase 4 — Advanced infrastructure (research, not MVP commitments)

- Copy-on-write disk branching and incremental snapshots.
- Scheduling and resource allocation across many agents.
- Portable checkpoint bundles, import/export and compatibility validation.
- Optional QEMU backend for additional guest types or architectures.
- Remote execution, migration and replay of explicitly recorded interactions.

Do not start with Kubernetes, a distributed control plane, a web dashboard, live migration, or custom model training. First make a single local instance reliable.

## 11. Acceptance criteria

MVP acceptance:

1. A documented setup boots a minimal guest on a supported Linux/KVM host.
2. The CLI creates and starts an instance, executes a command, collects its output and exit status, and destroys it cleanly.
3. Two instances have independent writable filesystems and configured resource limits.
4. Default network policy and host-access restrictions are validated by tests.
5. A daemon restart reconciles existing resources without silently losing or duplicating instances.
6. Failures leave observable, recoverable state; resource cleanup is verified.

Checkpoint milestone acceptance:

1. Write a marker in a guest, checkpoint it, change the marker, restore and verify the original value.
2. Fork the same checkpoint twice and verify that modifications in one branch do not affect the other or the checkpoint.
3. Reject missing, corrupt or incompatible checkpoint artifacts with actionable errors.
4. Document and test which state is restored and which external state is not.

Agent-aware milestone acceptance: a reference agent can checkpoint at a safe point, resume its task in an independently restored branch, and produce traceable results with a documented consistency level.

## 12. Engineering rules for coding agents

- Read this file and relevant existing implementation before changing code. Treat current tests, interfaces and ADRs as evidence; this file describes intended direction, not guaranteed implementation status.
- Keep business logic separate from CLI parsing, transport and hypervisor-specific code.
- Prefer small, testable interfaces, typed errors and explicit ownership of resources. Avoid speculative abstractions until there is a concrete need.
- Never fabricate backend capabilities, benchmark results, successful tests or implementation status. Consult official backend documentation when unsure.
- Preserve backward compatibility of persisted data and public APIs when practical; introduce explicit migrations or format versions when changing them.
- Write tests for state transitions, invalid input, partial failures, retries, concurrent operations and cleanup. Use a mock backend for unit tests and a real KVM backend for gated integration tests.
- Run `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace` when applicable. Report any unavailable environment prerequisites or skipped tests.
- Do not add secrets, generated VM images, large snapshot artifacts or private runtime state to Git.
- Avoid destructive operations on host resources. Obtain operator approval for actions outside the project's dedicated development resources or requiring elevated privileges.
- Keep changes scoped to the requested task; update documentation and ADRs when making material architecture changes.

## 13. Prior art and reference material

Study rather than duplicate existing virtualization and sandbox infrastructure. The following are starting points, not an exhaustive competitive analysis or a claim that their current feature sets have been verified for this document.

- Firecracker: https://github.com/firecracker-microvm/firecracker
- QEMU: https://www.qemu.org/
- libvirt: https://libvirt.org/
- containerd: https://github.com/containerd/containerd
- Cloud Hypervisor: https://github.com/cloud-hypervisor/cloud-hypervisor
- E2B: https://github.com/e2b-dev/E2B
- Microsandbox: https://github.com/microsandbox/microsandbox

The intended differentiation is the combination of local-first VM lifecycle management, explicit agent-state adapters, coordinated checkpoints, independent agent branching and auditable recovery. Validate that differentiation against existing projects before making novelty claims.

## 14. Non-goals and open decisions

AgentVessel is not an LLM, agent reasoning framework, generic cloud provider or guarantee of deterministic AI execution. It does not attempt to undo arbitrary external actions, automatically merge independent agent branches or provide production multi-tenant isolation in its first release.

Open decisions include the final project name and license, precise image format, supported agent framework, checkpoint storage format, privilege separation model, network enforcement implementation and backend compatibility matrix. The project is intended to be open source; select and publish a license before distributing it as such.

**First implementation task:** boot a minimal Linux microVM with Firecracker from Rust, verify readiness, execute a harmless command in the guest, shut it down and reliably clean up all owned resources. Only then build the persistent lifecycle API on top of that verified foundation.
