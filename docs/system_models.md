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

#### Sequence Diagram

```mermaid
sequenceDiagram
    participant R as Robot Agents
    participant T as Telemetry Bus
    participant S as Scenario Module
    participant G as GRA Solver
    participant O as Swarm Orchestrator
    participant K as Kubernetes API
    participant E as etcd

    loop Control Cycle
        R--)T: Telemetry updates (conceptual)
        O->>T: Request telemetry snapshot
        T-->>O: Current swarm state
        O->>S: Evaluate telemetry and mission demand
        S-->>O: Qualification matrix Q and role bounds
        O->>G: Solve role assignment
        G-->>O: Optimal assignment X
        O->>K: GET current pod roles
        K-->>O: Current role metadata
        alt Role assignment has changed
            O->>K: PATCH ecargo.role
            K->>E: Persist updated metadata
            E-->>K: Confirmation
            K-->>O: Updated pod response
        else No role changes required
            Note over O: Maintain current configuration
        end
        Note over R,K: Continue operation without container restart
    end
```

#### Interaction Analysis

The interaction model demonstrates how the components of the E-CARGO distributed robotic swarm communicate, exchange information, and coordinate role assignments. The control cycle begins with the collection of robot telemetry, followed by the evaluation of operational conditions, optimization of role assignments, and modification of Kubernetes pod metadata when necessary.

##### Synchronous vs. Asynchronous Communication

The system combines synchronous and asynchronous communication approaches. In the intended physical architecture, robot agents asynchronously provide telemetry information, including battery levels, signal strength, LiDAR health, payload capacity, and distance from the base. This allows individual robots to operate independently without waiting for the centralized controller to acknowledge every measurement.

The telemetry bus acts as an intermediary between the robot agents and the centralized controller. The controller retrieves a snapshot of the available telemetry and uses the scenario module to calculate the qualification matrix and role staffing constraints. The GRA solver then determines the optimal role assignments.

Communication between the swarm orchestrator and the Kubernetes API server is synchronous. The orchestrator issues GET requests to retrieve current pod roles and PATCH requests to modify role labels when necessary. It waits for the corresponding API responses before proceeding.

This combination allows independent telemetry collection while maintaining coordinated decision-making and controlled updates to the swarm configuration. However, synchronous API operations may delay the control cycle if the Kubernetes API server becomes slow or unavailable.

The current demonstration uses simulated telemetry rather than a physical asynchronous wireless communication network.

##### Network Latency Bounds

Network latency refers to the time required for information to travel between communicating components. In a physical deployment, communication latency between the edge robots and the centralized controller may vary depending on wireless signal strength, network congestion, physical distance, and environmental interference.

In Track 3, robot-a0 experiences communication degradation as its signal strength falls below the predefined RSSI threshold. This could result in increased communication delays, packet loss, or an eventual network partition.

The total response time of the system includes telemetry transmission, scenario evaluation, GRA optimization, Kubernetes API communication, and metadata persistence.

The system cannot assume a guaranteed maximum network delay in an asynchronous wireless environment. Therefore, a strict upper latency bound cannot be established without additional timing assumptions and measurements. The current simulated implementation does not establish a verified end-to-end latency bound.

A physical implementation could use request timeouts, retry mechanisms, telemetry expiration thresholds, and network monitoring to reduce the effects of unpredictable communication delays.

##### Clock Drift, Clock Skew, and Telemetry Freshness

Clock drift occurs when different device clocks progress at slightly different rates over time. Clock skew refers to the difference between the clock readings of two devices at a particular moment.

In a distributed robotic swarm, independently operating robots may have clocks that are not perfectly synchronized. Consequently, telemetry measurements received by the controller may have been collected at different times.

This creates a challenge when constructing a global state snapshot. A snapshot may contain recent information from one robot and outdated information from another. The resulting qualification matrix may therefore represent an inaccurate view of the current swarm conditions.

For example, if robot-a0 experiences a sudden decrease in signal strength but the controller continues using an older telemetry measurement, the system may fail to activate the signal-relay role at the appropriate time.

Potential solutions include synchronizing robot clocks using the Network Time Protocol (NTP), attaching timestamps and sequence numbers to telemetry messages, and rejecting measurements that exceed a predefined freshness threshold.

These mechanisms would improve the reliability of the global state snapshot and reduce the likelihood of incorrect role assignments. They are recommended improvements for a physical deployment rather than verified features of the current simulation.

##### Overall Evaluation

The interaction model demonstrates a hybrid communication architecture that combines independent telemetry collection with centralized optimization and synchronous Kubernetes operations. This approach supports coordinated decision-making and dynamic role reconfiguration without requiring container restarts.

However, the accuracy and responsiveness of the system depend on telemetry freshness, network reliability, solver execution time, and Kubernetes API availability. Addressing these limitations would improve the reliability and scalability of the system in a real-world distributed robotic environment.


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
