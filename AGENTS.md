# AGENTS.md — AgentVessel

This file is intended direction, not implementation status. Nothing described here is built yet. Read it before changing the repo. Treat tests, interfaces, and ADRs as evidence of what exists; do not fabricate backend capabilities, benchmark results, or passing tests.

AgentVessel is an open-source, local-first engine for the lifecycle of autonomous agents. Agents should be isolated, portable, inspectable, checkpointable, and forkable. The analogy is Docker for AI agents: microVMs are the isolation boundary, with an agent-aware state layer above them. It is infrastructure, not an agent framework, chatbot, IDE, or LLM provider.

Initial target: Rust, Linux on x86_64 with KVM. Firecracker is the proposed first VM backend. QEMU and others may come later behind one backend interface. Do not implement a custom hypervisor.

## Two kinds of state

- **Environment:** VM memory, CPU and device state where supported, disks, processes, filesystem, network configuration, resource limits.
- **Agent:** model configuration, conversation, memory, task progress, tool state, and execution metadata, when a runtime adapter exposes them.

A VM snapshot does not semantically recover an agent. State outside the VM — remote tools, model providers, and other side effects — needs explicit coordination. API calls, payments, messages, remote writes, and external sessions cannot be rolled back. Do not promise deterministic LLM replay or exactly-once execution. Use explicit policies, idempotency keys where supported, audit records, and reconciliation before retrying external work.

## Proposed CLI

These commands are not implemented:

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

Later candidates: `pull`, `build`, `run`, `export`, `import`, `migrate`. The CLI should support structured JSON output and meaningful exit codes. Forks inherit a checkpoint and then diverge. They do not merge VM memory or application state.

## Architecture

CLI talks to a local daemon (`AgentVesseld`) over a Unix socket. The daemon owns lifecycle, concurrency, recovery, and the local API. Behind it: a lifecycle manager, a state store, a snapshot store, and a policy manager, then a hypervisor backend (Firecracker first) on KVM. The guest holds a guest service, an agent runtime, tools, a workspace, and local agent state. Use a constrained guest channel such as vsock. Do not expose guest management on the public network.

| Component | Responsibility |
|---|---|
| CLI | Parse commands, talk to the daemon, present output. |
| Daemon | Lifecycle, concurrency, recovery, local API. |
| Lifecycle manager | Valid transitions and backend coordination. |
| Backend | Boot, pause, resume, stop, snapshot, as supported. |
| Image manager | Trusted guest kernel, root filesystem, image metadata. |
| State store | Instance metadata, operation status, snapshot links, resource allocations. |
| Snapshot store | Immutable checkpoints, disk lineage, verification, garbage collection. |
| Guest service | Controlled exec, output streaming, health, checkpoint coordination. |
| Runtime adapter | Optional capture and restore of framework-specific agent state. |
| Policy manager | Quotas, network policy, access restrictions. |

Whether Phase 1 is a daemon or a single process is still open. Do not add a daemon before one process can boot, exec, shut down, and clean up.

Expose capability discovery. Return a clear error when a backend lacks an operation. Never report success before the operation has finished, or mark it asynchronous if it has not. After a daemon restart, reconcile metadata with real VM processes and resources. Retries, partial failure, and concurrent requests must be safe.

## Lifecycle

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

Encode and test allowed transitions. Snapshot and restore are their own operations, not hidden states. Restarting a stopped instance is not restoring a checkpoint.

- `create`: persist configuration; do not boot.
- `start`: boot and wait for readiness, or report failure.
- `pause` / `resume`: suspend or resume execution where supported.
- `stop`: graceful shutdown with a bounded timeout, then a documented forced stop.
- `destroy`: remove the instance and owned resources. Keep independently retained snapshots unless asked not to.
- `snapshot`: immutable checkpoint with an explicit consistency level.
- `rollback`: restore a checkpoint. Require confirmation or `--force` when discarding newer local state.
- `fork`: new identity from a checkpoint, with its own writable storage and network identity.

## Checkpoints and forks

A checkpoint manifest should record parent, instance, time, hypervisor, kernel, root filesystem, memory and device artifacts when supported, disk and backing-image references, runtime type and serialized agent state when available, resource and network policy, integrity hashes, consistency level, and known external dependencies.

Crash-consistent VM checkpoints are not the same as application-consistent ones. For the latter: quiesce the agent and guest writes, capture runtime state, capture VM and disk, commit the manifest atomically, then resume if appropriate. Do not publish an incomplete checkpoint as valid.

Forks start with independent disk copies. Copy-on-write and incremental snapshots come later. Two branches must never write the same backing state. Keep immutable ancestors while anything references them.

## Security

Treat agent code, tool output, guest workloads, and imported images as untrusted. The host, daemon, approved administrators, and selected hypervisor are the trusted computing base. A microVM is not an absolute guarantee. Production multi-tenant isolation is outside the MVP. Document residual risk in `docs/threat-model.md` when that doc exists.

- Least privilege, jailer or sandbox where appropriate, restrictive host permissions.
- Do not mount arbitrary host paths or expose host credentials, SSH agents, Docker sockets, or management APIs by default.
- Network deny by default. Egress, DNS, and external services require an explicit policy. A guest firewall is not enough. The enforcement mechanism is still open; MVP acceptance still requires the default to be tested.
- Enforce CPU, RAM, disk, process, and instance limits. Reserve host resources.
- Authenticate the daemon socket. Validate instance identifiers and paths.
- Keep secrets out of argv, logs, and exported checkpoints. Treat memory and disk snapshots as sensitive.
- Verify imported images and checkpoints. Validate sizes, paths, and manifests before use.
- Audit privileged operations, restores, and external action requests. Do not log secrets by default.
- Do not run tests that use untrusted binaries on the host.

## Repository layout

A proposal, not a checklist. Do not create empty crates to match it. Split a component when its interface is useful.

```text
agentvessel/
  Cargo.toml
  AGENTS.md
  README.md
  crates/
    agentvessel-cli/
    agentvesseld/
    agentvessel-core/
    agentvessel-backend/
    agentvessel-firecracker/
    agentvessel-store/
    agentvessel-guest/
    agentvessel-protocol/
  images/
  tests/
  docs/
    architecture.md
    threat-model.md
    checkpoint-format.md
    decisions/
  scripts/
```

## Proposed stack

Rust on the stable toolchain. clap, Tokio where async I/O is needed, serde, SQLite with migrations, tracing. Firecracker via its local API. A minimal reproducible guest kernel and rootfs. vsock or another explicit local transport. Plain image files first. Pin versions after they are tested. The guest image source for the first spike is still open.

## Roadmap

- **Phase 0 — spike.** Confirm KVM, boot a minimal Firecracker guest, run a command, shut down, try snapshot/restore, and write down what worked.
- **Phase 1 — MVP.** Rust CLI and durable registry: `create`, `start`, `ps`, `inspect`, `exec`, `logs`, `stop`, `destroy`. CPU and RAM limits, isolated writable disks, default network restrictions, lifecycle checks, cleanup, restart reconciliation. One guest command or agent, no LLM framework.
- **Phase 2 — checkpoint and fork.** `pause`, `resume`, `snapshot`, `rollback`, `fork`. Immutable manifests, integrity checks, independent fork disks, quotas, retention, fault injection.
- **Phase 3 — agent-aware state.** One runtime-adapter interface and one reference adapter. Checkpoint a real task, resume it on an independent branch, compare outputs. No credential leakage.
- **Phase 4 — research, not MVP.** Copy-on-write disks, multi-agent scheduling, portable checkpoint bundles, a QEMU backend, remote execution, migration, replay of recorded interactions.

Do not start with Kubernetes, a distributed control plane, a web dashboard, live migration, or custom model training.

## Acceptance

MVP: documented setup boots a minimal guest; the CLI creates, starts, execs, collects output and exit status, and destroys cleanly; two instances have independent disks and resource limits; default network deny and host-access limits are tested; a restart reconciles resources without silent loss or duplication; failures stay observable and cleanup is verified.

Checkpoints: a guest marker survives checkpoint, mutation, and restore; two forks do not affect each other or the checkpoint; missing, corrupt, or incompatible artifacts fail with an actionable error; docs and tests say what is restored and what is not.

Agent-aware: a reference agent checkpoints at a safe point, resumes on an independent branch, and records the consistency level.

## Rules for coding agents

- Keep domain logic out of CLI parsing, transport, and hypervisor-specific code.
- Prefer small interfaces, typed errors, and explicit resource ownership. No speculative abstractions.
- Persist data and public APIs compatibly when practical. Version formats and migrate when they change.
- Test transitions, invalid input, partial failure, retries, concurrency, and cleanup. Mock backend in unit tests. Real KVM only in gated integration tests.
- When Rust code exists, run `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, and `cargo test --workspace`. Report missing prerequisites and skipped tests.
- Do not commit secrets, generated VM images, large snapshots, or private runtime state.
- Do not destroy host resources. Ask before actions outside this project's dev machines or before anything that needs elevated privileges.
- Keep the change scoped. Update docs and ADRs when the architecture actually changes.

## Open decisions

Final name, license, guest image source, Phase 1 process model (daemon or single binary), checkpoint format, privilege separation, network enforcement, supported agent framework, and the backend compatibility matrix. Publish a license before distributing the project as open source.

Study, do not copy: Firecracker, QEMU, libvirt, containerd, Cloud Hypervisor, E2B, Microsandbox. Differentiation to validate later: local-first VM lifecycle, agent-state adapters, coordinated checkpoints, independent branching, auditable recovery.

**First implementation task:** from Rust, boot a minimal Linux microVM with Firecracker, confirm readiness, run one harmless guest command, shut it down, and clean up every owned resource. Only then add a persistent lifecycle API.
