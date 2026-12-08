# Unit 3 Architectural & Fundamental System Models (CDK5 Chapter 2)

**Group Members:** `<List Group Members>`  
**Assigned Track:** `<Track 1 / Track 2 / Track 3 / Track 4>`  

---

## 1. Architectural Model (CDK5 Section 2.3)

### 1.1 System Architecture Diagram
```mermaid
flowchart TD
    subgraph Edge["Tier 1 - Simulated Edge Robot Fleet"]
        A0["robot-a0"]
        A1["robot-a1"]
        A2["robot-a2"]
        A3["robot-a3"]
    end

    subgraph Controller["Tier 2 - Centralized Python Controller"]
        T["Telemetry State Bus"]
        D["Track 3 Event Injection"]
        J["Pending Cargo Jobs"]
        S["Scenario Module"]
        G["E-CARGO GRA Solver"]
        O["Swarm Orchestrator"]

        D -->|"Modify simulated telemetry"| T
        T -->|"Agent telemetry snapshot"| S
        J -->|"Mission demand"| S
        S -->|"Q, L_min, L_max"| G
        G -->|"Optimal assignment X"| O
    end

    subgraph K8s["Tier 3 - Kubernetes Control Plane"]
        API["Kubernetes API Server"]
        DB[("etcd")]
        API <-->|"Cluster state"| DB
    end

    A0 -.-> T
    A1 -.-> T
    A2 -.-> T
    A3 -.-> T

    O -->|"HTTPS GET / PATCH"| API
    API -->|"API response"| O
    API -->|"Update pod role metadata"| Edge

    classDef edge fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef control fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef infra fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A0,A1,A2,A3 edge
    class T,D,J,S,G,O control
    class API,DB infra
```

### 1.2 Architectural Analysis

#### 1.2.1 Communicating Entities

| Entity | Placement | Role and Implementation |
| :--- | :--- | :--- |
| **Robot agent pods** | Simulated edge tier | Four Kubernetes pods representing heterogeneous robots. Each has a unique identity and an `ecargo.role` label identifying its assigned responsibility. |
| **Telemetry state bus** | Centralized Python process | `telemetry_bus.py` provides a snapshot of agent battery levels, LiDAR health, payload capacity, signal strength, distance, and pending cargo jobs. |
| **Scenario module** | Centralized Python process | `group_scenario.py` evaluates telemetry to calculate agent qualification scores and role staffing requirements. It also simulates the Track 3 communication decay event. |
| **E-CARGO GRA solver** | Centralized controller, locally invoked solver | `ecargo_gra_solver.py` uses integer linear programming to maximize overall swarm utility while satisfying role staffing constraints. |
| **Swarm orchestrator** | Centralized Python process | `swarm_orchestrator.py` coordinates optimization, retrieves current pod roles, and applies necessary metadata changes through the Kubernetes API. |
| **Kubernetes API server** | Kubernetes control plane | Provides a remote interface for retrieving and modifying Kubernetes resources. |
| **etcd** | Kubernetes control plane | Provides persistent storage for Kubernetes cluster state, including pod metadata and assigned roles. |
reconfiguration.

**Indirect Communication — Telemetry Ingestion**

Indirect communication uses an intermediary to separate information producers from consumers. This separation is through space and time uncoupling, where communicating entities do not necessarily need to know one another or operate simultaneously.

```mermaid
flowchart LR
    A["Robot Agents"] -.->|"Telemetry updates"| B["Telemetry State Bus"]
    B -->|"State snapshot"| C["Scenario Module"]
    C -->|"Q and L"| D["GRA Solver"]
```

In the intended architecture, robot agents publish hardware and environmental measurements to the telemetry bus, allowing the controller to evaluate swarm conditions without directly requesting measurements from each robot. This resembles the publish-subscribe paradigm.

**Direct Communication — Kubernetes Request-Reply**

remote invocation is a two-way communication exchange in which a client invokes an operation on a remote server and receives a corresponding response.

```mermaid
sequenceDiagram
    participant O as Swarm Orchestrator
    participant A as Kubernetes API Server
    participant E as etcd

    O->>A: GET pod metadata
    A-->>O: Current role

    alt Current role differs from optimal role
        O->>A: PATCH ecargo.role
        A->>E: Persist updated metadata
        E-->>A: Confirmation
        A-->>O: Updated pod response
    else Roles match
        Note over O: No modification required
    end
```

The orchestrator uses `read_namespaced_pod()` to retrieve each agent's current role and `patch_namespaced_pod()` to update its role when necessary. These operations provide an RPC-like abstraction through the Kubernetes Python client.

Unlike indirect telemetry communication, these operations explicitly target a remote service and execute synchronously, with the orchestrator waiting for a response before proceeding.

#### 1.2.3 Placement and Mapping

placement is the mapping of logical entities onto physical distributed infrastructure. Tiered architectures further separate functionality into distinct responsibilities that can be deployed across different processes or physical nodes.

The swarm architecture consists of three logical tiers.

| Tier | Components | Responsibility |
| :--- | :--- | :--- |
| **Distributed edge tier** | Robot agent pods | Represents geographically distributed robots with independent hardware capabilities and operational responsibilities. |
| **Centralized application tier** | Telemetry bus, scenario module, GRA solver, orchestrator | Evaluates global swarm conditions and determines optimal role assignments. |
| **Kubernetes control plane** | API server and etcd | Manages and persists the operational configuration of the swarm. |

In a physical deployment, robot agents would operate on separate devices connected through a wireless network. In the demonstration, the agents are represented by Kubernetes pods, while their physical characteristics are simulated through telemetry values.

**Reconfiguration Transparency**

Reconfiguration transparency is achieved by separating an agent's assigned role from its container implementation. The orchestrator modifies only the `ecargo.role` metadata label, leaving the pod specification and running container unchanged.

```mermaid
flowchart LR
    subgraph Before["Before Reconfiguration"]
        A["robot-a1"]
        B["Role: precision-mapper"]
        C["Running Container"]
        A --- B
        A --- C
    end

    subgraph After["After Reconfiguration"]
        D["robot-a1"]
        E["Role: signal-relay"]
        F["Same Running Container"]
        D --- E
        D --- F
    end

    B -->|"Metadata PATCH"| E
    C -.->|"No restart required"| F
```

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
