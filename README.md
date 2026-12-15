### Feiyang Huang

Working on **Agent Infra**, **Cloud-Native Sandbox Runtimes**, and **LLM Inference / Execution Co-Scheduling** (Go, Linux, Kubernetes, Python/C++).

#### Focus
- **Sandbox Runtime & Isolation** — gVisor (`runsc`), Linux namespaces & cgroups v2, CoW filesystem snapshots (`btrfs`), zero-credential egress proxy & response redaction.
- **Control Plane & Lifecycle** — Kubernetes warm-pool orchestration (`agent-sandbox`), multi-tenant state durability, active-active control-plane failover, crash recovery.
- **Inference & Execution Systems** — Prefix-cache-aware routing (`vLLM` / `SGLang`), pause/resume state migration for long-horizon coding and personal agents.

#### Project
- **[AegisPlane-Fork](https://github.com/Young-1231/aegisplane)** — Stateful multi-tenant agent sandbox runtime in Go (`gVisor` + `btrfs` CoW snapshots + S3 cold tier + PostgreSQL HA control plane + zero-credential egress vault), validated with chaos and multi-hour soak testing on Linux.

#### Open Source
| Repo | PR | Summary |
| --- | --- | --- |
| `kubernetes-sigs/agent-sandbox` | [#2684](https://github.com/kubernetes-sigs/agent-sandbox/pull/2684) | Verify `SandboxWarmPool` controller UID before adopting warm sandboxes across queue, recovery, and conflict paths |
| `opensandbox-group/OpenSandbox` | [#3723](https://github.com/opensandbox-group/OpenSandbox/pull/3723) | Fail closed (`503`) on egress policy IPC timeout, fix v2 lock ordering and snapshot atomicity |
| `gvisor/gvisor` | [#18640](https://github.com/gvisor/gvisor/pull/18640) | Ignore non-empty ancestor `EBUSY`/`ENOTEMPTY` in `cgroupV2.Uninstall()` during concurrent container teardown |
| `agent-substrate/substrate` | [#4564](https://github.com/agent-substrate/substrate/pull/4564) | Add `--snapshot-write-slots` flag and scale snapshot memory reserve in `ateworker` |
