# Unit 3 Architectural & Fundamental System Models (CDK5 Chapter 2)

**Group Members:** `<List Group Members>`  
**Assigned Track:** `<Track 1 / Track 2 / Track 3 / Track 4>`  

---

## 1. Architectural Model (CDK5 Section 2.3)

### 1.1 System Architecture Diagram
> **[GROUP TODO]:** Insert your custom architectural diagram/illustration here (Mermaid diagram, SVG/PNG image in `docs/images/`, or ASCII architecture blueprint) showing:
> - Communicating entities (`robot-a0`..`robot-a3`, Telemetry State Bus, E-CARGO GRA Solver, Kubernetes API Server / `etcd`)
> - Indirect communication (asynchronous telemetry snapshots) vs. direct request-reply RPC (`PATCH` pod metadata)
> - Logical/physical placement across simulated edge agents and centralized Kubernetes control plane

```mermaid
flowchart TD
    %% Replace or expand this starter diagram with your detailed architectural model
    A0[Robot Pod a0] -->|Telemetry| BUS[Telemetry & State Bus]
    A1[Robot Pod a1] -->|Telemetry| BUS
    A2[Robot Pod a2] -->|Telemetry| BUS
    A3[Robot Pod a3] -->|Telemetry| BUS
    BUS -->|Q Matrix & L Bounds| SOLVER[E-CARGO GRA ILP Solver]
    SOLVER -->|Optimal Matrix X| ORCH[Swarm Orchestrator]
    ORCH -->|RPC PATCH ecargo.role| K8S[Kubernetes API Server]
```

### 1.2 Architectural Analysis
> **[GROUP TODO]:** Provide your analysis covering:
> 1. **Communicating Entities:** Roles and responsibilities of each component.
> 2. **Communication Paradigms:** Contrast indirect communication vs. direct RPC calls.
> 3. **Placement & Reconfiguration Transparency:** Explain how patching `ecargo.role` pod labels achieves dynamic role reassignment without container restarts.

---

## 2. Fundamental Models (CDK5 Section 2.4)

### 2.1 Interaction Model
> **[GROUP TODO]:** Add a sequence/timing diagram and analyze:
> - Synchronous vs. asynchronous communication assumptions in your control loop
> - Network latency bounds between edge robots and the Kubernetes control plane
> - How clock drift/skew affects telemetry freshness and global state snapshots

### 2.2 Failure Model
 
```mermaid
flowchart TD
    F1["Nominal Equilibrium<br/>a0: lead-scout | a1: precision-mapper<br/>a2: cargo-carrier | a3: standby"] --> F2["Physical Disruption<br/>robot-a0 advances to 120.0m"]
    F2 --> F3["Communication Degradation<br/>RSSI drops to -91.0 dBm<br/>(Below -85.0 dBm threshold)"]
    F3 --> F4{"Omission Failure Risk:<br/>Imminent Link Partition"}
 
    F4 -->|"Control Plane Detection"| F5["Policy Trigger (group_scenario.py)<br/>relay_needed = 1<br/>L_min[signal-relay] = 1"]
    F5 --> F6["E-CARGO GRA Optimization<br/>a1 midpoint fit (60.0m) = 1.000<br/>a3 standby promoted to mapper"]
    F6 --> F7["Idempotent K8s Label PATCH<br/>a1: precision-mapper -> signal-relay<br/>a3: standby -> precision-mapper"]
    F7 --> F8["Graceful Recovery<br/>Mesh link bridged | RESTARTS = 0<br/>Zero container downtime"]
```
 
#### Failure Analysis
 
* **Track 3 Failure Mode (Communication Omission Degradation):**
  Under CDK5 Section 2.4, **omission failures** occur when a process or communication channel fails to send, transmit, or receive messages. Track 3 models an *incipient channel omission failure*: as `robot-a0` moves to `120.0m`, its signal strength decays to `-91.0 dBm`, crossing `RSSI_PARTITION_THRESHOLD = -85.0 dBm`. Left unaddressed, this leads to dropped packets and a full network partition isolating `robot-a0` from the base gateway. Instead of waiting for total packet loss, the control plane treats the RSSI threshold breach as a **preemptive fault trigger**:
  1. `compute_q_and_bounds()` dynamically raises `L_min[signal-relay]` from `0` to `1`.
  2. Spatial midpoint scoring evaluates all agents against `max_dist / 2.0 = 60.0m`, giving `robot-a1` (located at `60.0m`) a maximum qualification score of `1.000` for `signal-relay`.
  3. The GRA solver reassigns `robot-a1` to `signal-relay` to bridge the wireless link and promotes `robot-a3` from `standby` to `precision-mapper` to preserve mapping coverage.
 
* **Crash-Stop Failures (Unit 2) vs. Graceful Role Reconfiguration (Unit 3):**
 
| Dimension | Unit 2: Crash-Stop Model (Reactive) | Unit 3: E-CARGO Reconfiguration (Preemptive) |
| :--- | :--- | :--- |
| **Fault Assumption** | Process halts completely and stops responding (fail-stop / crash-stop). | Partial hardware or link degradation (e.g., RSSI decay) detected before total failure. |
| **Detection Mechanism** | Missed heartbeats or failed Kubernetes liveness probes. | Continuous telemetry evaluation against policy thresholds (`RSSI < -85.0 dBm`). |
| **Recovery Action** | Reactive pod deletion and replacement by a ReplicaSet/Deployment. | Preemptive ILP re-optimization (`solve_gra`) and live `ecargo.role` metadata `PATCH`. |
| **Container Lifecycle** | Destructive: pod is terminated and recreated (`RESTARTS > 0`), losing in-memory state. | Non-destructive: pods stay running (`RESTARTS = 0`) with reconfiguration transparency. |
| **Fleet Assumption** | Homogeneous, stateless, interchangeable replicas. | Heterogeneous, spatially spread cyber-physical agents with distinct capabilities. |

### 2.3 Security Model
> **[GROUP TODO]:** Add a trust-boundary and threat-model diagram and analyze:
> - Trust boundaries between field robot pods and the Kubernetes control plane
> - Potential threats (e.g., spoofed telemetry falsifying `Q[i,j]`, unauthorized pod label `PATCH` operations, wireless link tampering)
> - Concrete security defenses (Kubernetes RBAC least-privilege `ServiceAccount`, mTLS API authentication, cryptographic payload signing)
