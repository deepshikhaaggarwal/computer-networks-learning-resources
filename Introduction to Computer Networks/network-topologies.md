
# Network Topologies

A network topology refers to the physical or logical arrangement of devices (nodes) and communication links in a computer network.

## 1. Bus Topology

All devices are connected to a single central cable called the backbone.

```mermaid
flowchart LR
    A[Computer 1] --- B[Computer 2] --- C[Computer 3] --- D[Computer 4]
```

**Advantages**
- Easy to install.
- Requires less cable.
- Suitable for small networks.

**Disadvantages**
- Backbone failure can bring down the entire network.
- Performance decreases as traffic increases.
- Troubleshooting can be difficult.

## 2. Star Topology

All devices are connected to a central device such as a switch or hub.

```mermaid
flowchart TB
    S((Central Switch))
    A[Computer 1] --- S
    B[Computer 2] --- S
    C[Computer 3] --- S
    D[Computer 4] --- S
    E[Computer 5] --- S
```

**Advantages**
- Easy to install and manage.
- Failure of one cable affects only one device.
- Easy to add new devices.

**Disadvantages**
- Failure of the central device affects the entire network.
- Requires more cable than bus topology.

## 3. Ring Topology

Each device is connected to two neighbouring devices, forming a closed loop.

```mermaid
flowchart LR
    A[Computer 1] --- B[Computer 2]
    B --- C[Computer 3]
    C --- D[Computer 4]
    D --- A
```

**Advantages**
- Data can travel in an orderly manner.
- Predictable performance under controlled traffic.

**Disadvantages**
- A break in the ring can disrupt communication in a basic single-ring network.
- Adding or removing devices may interrupt communication.

## 4. Mesh Topology

Devices are connected through multiple links. In a full mesh, every device has a direct connection to every other device.

```mermaid
flowchart TB
    A[Node A] --- B[Node B]
    A --- C[Node C]
    A --- D[Node D]
    B --- C
    B --- D
    C --- D
```

**Advantages**
- High reliability and redundancy.
- Multiple paths are available for data transmission.
- Failure of one link does not necessarily disrupt communication.

**Disadvantages**
- Expensive to install.
- Requires more cables and ports.
- Complex to maintain.

## 5. Tree Topology

A hierarchical arrangement in which devices are connected through parent and child nodes.

```mermaid
flowchart TB
    R[Root Switch]
    R --- A[Switch A]
    R --- B[Switch B]
    A --- C[Computer 1]
    A --- D[Computer 2]
    B --- E[Computer 3]
    B --- F[Computer 4]
```

**Advantages**
- Suitable for large networks.
- Easy to expand hierarchically.
- Supports network segmentation.

**Disadvantages**
- Failure of a major backbone or upper-level device can affect multiple branches.
- Requires more cabling and configuration.

## Comparison of Network Topologies

| Topology | Main Feature | Major Limitation |
|---|---|---|
| Bus | Single backbone cable | Backbone failure |
| Star | Central connecting device | Central device failure |
| Ring | Closed-loop connection | Ring disruption |
| Mesh | Multiple interconnections | High cost |
| Tree | Hierarchical structure | Dependence on upper-level devices |

## Quick Revision Questions

1. Which topology uses a central connecting device?
2. What is the backbone in bus topology?
3. Which topology offers multiple paths between devices?
4. What is the main disadvantage of ring topology?
5. Why is tree topology suitable for large networks?

## Learning Outcome

After studying this topic, students should be able to identify common network topologies, draw their structures, compare their advantages and limitations, and select an appropriate topology for a given situation.
