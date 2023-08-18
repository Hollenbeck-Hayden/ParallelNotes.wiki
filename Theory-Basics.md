# Definitions
**Processing Unit** - A single computational unit with a set of local registers

**Memory** - A set of addressed memory locations (e.g. random access memory)

**Random Access Machine** - A processing unit with associated memory. The associated memory can be accessed in a single redirection (no IO).

# Multiprocessor Models
For systems with two or more processors we need different models of the computer:
* Parallel Random Access Machine (PRAM)
* Local Memory Machine (LMM)
* Modular Memory Machine (MMM)

## Parallel Random Access Machine
All processors have the same memory as in a single processor RAM. Because different processors can access the same memory location, care needs to be taken to enforce consistency.
* Exclusive Read - Exclusive Write: No simultaneous access
* Concurrent Read - Exclusive Write: Simultaneous read OK; write must be exclusive
* Concurrent Read - Concurrent Write: Simultaneous reads and writes:
  * Consistent - Only simultaneous writes of the same value allowed
  * Arbitrary - Only one successful write (unpredictable)
  * Priority - Highest priority processor successfully writes
  * Fusion - Perform a fold on the writes and write the result of the fold

## Local Memory Machine
Each processor has a local memory and can send data across a network connection. This is equivalent to multiple RAMs connected by a network. All local read/writes are safe, and concurrency only depends on the network IO.

## Memory Module Machine
All processors and memory are connected via a network, so all memory can be accessed by every processor via a network request.

# Communication

Each network is a graph $G(N,C)$ of communication nodes $N$ and links $C$. 
* Node degree: number $d$ of links for a node
* Regular: all nodes have the same degree
* Symmetric: Given an edge $u_1 - u_2$ there's an automorphism that maps it to any other edge $v_1 - v_2$.
* Path: a continuous set of edges between two nodes
* Path Length: number of nodes in a path
* Graph diameter: Longest of the minimum path length connections between two nodes in a graph. Longest time it takes to get between nodes in a graph.

**Routing** - Selecting a path for traffic in a network