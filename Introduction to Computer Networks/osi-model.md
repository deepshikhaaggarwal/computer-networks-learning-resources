
# The OSI Reference Model

The Open Systems Interconnection (OSI) model is a conceptual framework that explains how data travels between devices over a network.

It divides network communication into seven layers.

## The Seven Layers of the OSI Model

```mermaid
flowchart TB
    A["7. Application Layer<br/>Network services for applications"]
    B["6. Presentation Layer<br/>Translation, encryption and compression"]
    C["5. Session Layer<br/>Establishes and manages sessions"]
    D["4. Transport Layer<br/>End-to-end delivery and reliability"]
    E["3. Network Layer<br/>Logical addressing and routing"]
    F["2. Data Link Layer<br/>Framing and MAC addressing"]
    G["1. Physical Layer<br/>Transmission of bits"]

    A <--> B
    B <--> C
    C <--> D
    D <--> E
    E <--> F
    F <--> G
```

## Functions of Each Layer

| Layer | Main Function | Example |
|---|---|---|
| 7. Application | Provides network services to applications | HTTP, FTP, SMTP |
| 6. Presentation | Data translation, encryption and compression | JPEG, encryption |
| 5. Session | Manages communication sessions | Session management |
| 4. Transport | End-to-end delivery and reliability | TCP, UDP |
| 3. Network | Logical addressing and routing | IP, routers |
| 2. Data Link | Framing and physical addressing | Ethernet, MAC |
| 1. Physical | Transmits raw bits | Cables, signals, hubs |

## Remember the Order

**Top to Bottom:** Application → Presentation → Session → Transport → Network → Data Link → Physical

**Bottom to Top:** Physical → Data Link → Network → Transport → Session → Presentation → Application

## Quick Revision Questions

1. How many layers are present in the OSI model?
2. Which layer is responsible for routing?
3. Which layer provides end-to-end communication?
4. What is the role of the Presentation layer?
5. Which layer is responsible for transmitting raw bits?

## Learning Outcome

After studying this topic, students should be able to identify all seven OSI layers, explain their functions and relate common networking protocols and devices to the appropriate layers.
