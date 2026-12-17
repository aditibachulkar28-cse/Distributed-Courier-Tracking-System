# Distributed Courier Tracking System

A Java-based distributed application that demonstrates courier tracking across multiple geographical nodes using TCP communication, Lamport Logical Clocks, Vector Clocks, Leader Election, Heartbeat Protocol, and Mutual Exclusion.

## Project Overview

The Distributed Courier Tracking System is a distributed-systems project designed to demonstrate how multiple independent nodes communicate, exchange messages, and maintain courier information across different locations.

The system consists of three distributed nodes representing Pune, Mumbai, and Delhi. Each node operates independently using TCP socket communication and maintains its own courier records, logical clocks, and event logs.

The project demonstrates important distributed computing concepts such as event ordering, clock synchronization concepts, vector clocks, global state collection, node availability detection, leader election, and mutual exclusion.

## Key Features

- **Multi-Node Communication:** Three independent nodes communicate through TCP socket connections.
- **Courier Creation:** Create courier records with sender and receiver information.
- **Courier Tracking:** Track courier information across different nodes.
- **Lamport Logical Clock:** Maintains the logical ordering of distributed events.
- **Vector Clock:** Tracks causal relationships between events across multiple nodes.
- **Global State Collection:** Collects and displays the local state of all three nodes.
- **Heartbeat Protocol:** Checks whether distributed nodes are available or unavailable.
- **Leader Election:** Demonstrates simplified Bully-style leader selection.
- **Mutual Exclusion:** Demonstrates controlled access to a shared critical section.
- **Event Logging:** Maintains an append-only event log for tracking distributed operations.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Core application development |
| TCP Sockets | Communication between distributed nodes |
| Multithreading | Handling multiple client connections |
| Lamport Logical Clock | Ordering distributed events |
| Vector Clock | Tracking causal relationships |
| File Handling | Maintaining event logs |
| Object Serialization | Exchanging messages between nodes |

## System Architecture

The system follows a distributed client-server architecture in which three independent nodes communicate through TCP connections.

### Node Configuration

| Node | Location | Port |
|---|---|---|
| Node 1 | Pune | 5001 |
| Node 2 | Mumbai | 5002 |
| Node 3 | Delhi | 5003 |

### Architecture Diagram

```text
                 Courier Client
                       |
                 TCP Communication
                       |
          +------------+------------+
          |            |            |
          v            v            v
     +---------+  +---------+  +---------+
     | Node 1  |  | Node 2  |  | Node 3  |
     |  Pune   |  | Mumbai  |  |  Delhi  |
     | Port    |  | Port    |  | Port    |
     |  5001   |  |  5002   |  |  5003   |
     +---------+  +---------+  +---------+
          |            |            |
          v            v            v
     Courier Data  Courier Data  Courier Data
     Lamport Clock Vector Clock  Event Logs
```

### Working Architecture

1. The user interacts with the Courier Client to perform courier operations.
2. The client sends requests to the selected node using TCP communication.
3. Each node processes incoming requests using a separate ClientHandler thread.
4. MessageSender establishes TCP connections to communicate with other nodes.
5. Nodes maintain courier records and update their logical clocks.
6. Distributed events are recorded in the event log.
7. The client can collect local states and display information from all available nodes.

## Distributed System Concepts Implemented

### 1. Lamport Logical Clock

Lamport Logical Clocks are used to maintain the logical ordering of events in a distributed system.

- Each node maintains its own logical clock.
- The clock is incremented whenever a local event occurs.
- When a message is received, the clock is updated using the received timestamp.
- Logical timestamps help establish the ordering of distributed events.

### 2. Vector Clock

Vector Clocks are used to track causal relationships between events across distributed nodes.

- Each node maintains a three-entry vector clock.
- The vector clock is updated during local events.
- When a message is received, the node merges the received vector with its own vector.
- It helps identify whether events are causally related or concurrent.

### 3. Global State Collection

The system collects the current local state of all three nodes.

The client requests information from each live node and displays:

- Node information
- Available courier records
- Lamport logical clock values
- Vector clock values

Note: This is a simplified global-state collection mechanism, not a Chandy-Lamport distributed snapshot algorithm.

### 4. Leader Election

The project demonstrates a simplified Bully-style leader election approach.

- Nodes are checked for availability.
- The highest reachable node ID is selected as the leader.
- If the highest-ID node becomes unavailable, another reachable node can become the leader.

### 5. Heartbeat Protocol

The heartbeat mechanism checks the availability of distributed nodes.

- The client sends heartbeat requests to configured nodes.
- Available nodes respond with an ALIVE status.
- Nodes that cannot be reached are reported as UNAVAILABLE.

### 6. Mutual Exclusion

The project demonstrates mutual exclusion using Java synchronization.

- Only one thread can enter the critical section at a time.
- Other threads wait until the current thread releases the lock.
- This prevents simultaneous access to the shared critical section.

Note: This is a local Java synchronization demonstration, not a network-based distributed mutual exclusion algorithm.

## Project Workflow

The following example demonstrates courier C101 moving across the three nodes.

1. **Courier Creation:** Create courier C101 at Node 1 (Pune).
2. **Courier Reception:** Send the courier request to Node 2 (Mumbai).
3. **Next Node:** Send the courier request to Node 3 (Delhi).
4. **Courier Tracking:** Retrieve courier details from Node 3.
5. **Global State:** Collect and display information from all three nodes.
6. **Node Availability:** Check whether all nodes are active.
7. **Leader Election:** Identify the highest reachable node as the leader.
8. **Mutual Exclusion:** Demonstrate controlled access to the critical section.

## Project Structure

```text
DistributedCourierSystem/
│
├── src/
│   └── courier/
│       ├── Main.java
│       ├── Node.java
│       ├── NodeConfig.java
│       ├── ClientHandler.java
│       ├── Courier.java
│       ├── CourierClient.java
│       ├── Message.java
│       ├── MessageSender.java
│       ├── MessageType.java
│       ├── LamportClock.java
│       ├── VectorClock.java
│       ├── CourierEvent.java
│       ├── EventLogger.java
│       ├── BeaconProtocol.java
│       ├── LeaderElection.java
│       ├── MutualExclusion.java
│       │
│       ├── clock/
│       ├── beacon/
│       ├── election/
│       ├── mutex/
│       └── unit4/
│
├── data/
│   └── events.txt
│
├── docs/
│   ├── TESTING.md
│   ├── SYLLABUS_MAPPING.md
│   ├── VIVA.md
│   ├── diagrams/
│   ├── unit3/
│   └── unit4/
│
├── run_compile.bat
├── run_pune.bat
├── run_mumbai.bat
├── run_delhi.bat
├── run_client.bat
│
├── out/
└── README.md
```

## Installation and Setup

### Prerequisites

- Java Development Kit (JDK)
- Visual Studio Code or any Java-supported IDE
- Windows Command Prompt or PowerShell
- Basic understanding of Java and networking concepts

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd DistributedCourierSystem
```

### Step 3: Compile the Project

To compile the main courier application:

```powershell
javac -d out src\courier\*.java
```

To compile the original application along with all independent demonstration programs:

```powershell
run_compile.bat
```

## How to Run the Project

### Step 1: Start the Three Distributed Nodes

Open three separate terminal windows.

**Terminal 1 – Pune Node**

```bash
java -cp out courier.Main
```

Enter:

```text
1
```

**Terminal 2 – Mumbai Node**

```bash
java -cp out courier.Main
```

Enter:

```text
2
```

**Terminal 3 – Delhi Node**

```bash
java -cp out courier.Main
```

Enter:

```text
3
```

### Step 2: Start the Courier Client

Open a fourth terminal:

```bash
java -cp out courier.CourierClient
```

The client provides options to perform courier operations.

### Step 3: Perform Courier Operations

The application supports the following operations:

| Option | Operation |
|---|---|
| 1 | Create a courier |
| 2 | Receive a courier at another node |
| 3 | Track courier details |
| 4 | View global state |
| 5 | Check node availability |
| 6 | Perform leader election |

Follow the application prompts to enter courier IDs, sender details, receiver details, and destination node information.

## Standalone Demonstrations

The project also includes independent programs to demonstrate additional distributed-systems concepts.

After running `run_compile.bat`, execute the following commands:

**Clock Synchronization**

```bash
java -cp out courier.clock.ClockSynchronizationDemo
```

**Lamport Logical Clock**

```bash
java -cp out courier.clock.LamportDemo
```

**Vector Clock**

```bash
java -cp out courier.clock.VectorClockDemo
```

**Mutual Exclusion**

```bash
java -cp out courier.mutex.MutualExclusionDemo
```

**Distributed Object-Based System**

```bash
java -cp out courier.unit4.DistributedObjectDemo
```

**Distributed File System**

```bash
java -cp out courier.unit4.DistributedFileSystemDemo
```

### Heartbeat and Leader Election Demonstrations

Start one or more project nodes before running these TCP-based demonstrations.

**Heartbeat Demonstration**

```bash
java -cp out courier.beacon.BeaconDemo
```

**Bully Election Demonstration**

```bash
java -cp out courier.election.BullyElectionDemo
```

## Expected Demonstration

The following example describes a typical C101 courier demonstration.

| Step | Action | Expected Result |
|---|---|---|
| 1 | Create C101 at Pune | Courier created with logical timestamps |
| 2 | Receive C101 at Mumbai | Receipt event recorded |
| 3 | Receive C101 at Delhi | Receipt event recorded |
| 4 | Track C101 | Courier details displayed |
| 5 | View global state | Information from all three nodes displayed |
| 6 | Check availability | Nodes report ALIVE or UNAVAILABLE |
| 7 | Leader election | Highest reachable node selected |
| 8 | Mutual exclusion | Threads access the critical section one at a time |

## Important Implementation Details

- The Berkeley-style clock synchronization demonstration simulates average-time calculation without changing the computer's operating-system clock.
- LamportDemo demonstrates local events, message sending, and message receiving.
- VectorClockDemo demonstrates causal ordering and concurrent events.
- The global-state collection is not an atomic distributed snapshot.
- Leader election uses a simplified reachability-based approach.
- Mutual exclusion uses a synchronized Java lock within one JVM.

## Advantages

- Demonstrates practical distributed-systems concepts.
- Uses TCP socket communication between independent nodes.
- Provides a simple and understandable courier tracking workflow.
- Implements Lamport and Vector Logical Clocks.
- Demonstrates node availability and leader selection.
- Maintains an event log for distributed operations.
- Uses Java without requiring external libraries.

## Limitations

- Courier information is maintained in memory and is not permanently stored in a database.
- Courier transfer is implemented as a request to the destination node rather than a physical node-to-node handoff.
- Global-state collection is not atomic.
- Failure detection is based on TCP connection availability.
- Leader election is a simplified implementation rather than the complete Bully algorithm.
- Mutual exclusion is demonstrated within a single JVM.

## Future Enhancements

- Integrate a database for persistent courier storage.
- Implement actual node-to-node courier transfer acknowledgements.
- Add communication timeouts and automatic retry mechanisms.
- Implement authentication and secure communication.
- Develop a true Chandy-Lamport distributed snapshot mechanism.
- Implement a complete distributed leader election protocol.
- Add a web-based dashboard for real-time courier tracking.
- Improve failure detection and fault tolerance.

## Learning Outcomes

Through this project, we gained practical understanding of:

- Distributed client-server architecture.
- TCP socket programming in Java.
- Multithreading and concurrent processing.
- Logical clock synchronization concepts.
- Lamport and Vector Clock algorithms.
- Global state collection.
- Leader election mechanisms.
- Heartbeat protocols.
- Mutual exclusion.
- Distributed object-based and file-system concepts.

## Conclusion

The Distributed Courier Tracking System demonstrates how multiple independent nodes can communicate and coordinate to perform courier-related operations in a distributed environment.

By implementing logical clocks, vector clocks, heartbeat protocols, leader election, global-state collection, and mutual exclusion, the project provides practical exposure to important distributed-systems concepts using Java and TCP socket communication.

---

