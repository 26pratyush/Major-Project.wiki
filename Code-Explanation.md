## Summary

This program simulates **resource allocation (packet scheduling)** in a cellular network and compares **classical scheduling algorithms** with a **quantum-inspired scheduler**.  

It models how **Physical Resource Blocks (PRBs)** are distributed among **User Equipment (UEs)** in an **O-RAN wireless network environment**.

**PRBs (Physical Resource Blocks)** are the smallest units of time-frequency resources that a base station (e.g., 4G LTE) can allocate to user equipment for transmitting or receiving data.

The goal of the simulator is to evaluate scheduling performance using metrics such as:

- Throughput  
- Fairness  
- Delay  
- Packet drop rate  

Results are visualized through a **GUI dashboard with graphs**.

---

## Main Components of the Code

### UE (User Equipment) Class
Represents each network user with properties such as:

- Buffer size  
- Channel Quality Indicator (CQI)  
- Delay  
- Traffic profile (VoIP, Video, Web, IoT)

---

### Network Environment
Simulates the wireless network by updating:

- User traffic arrivals  
- Channel conditions  

These updates occur **every time slot**.

---

## Simulation Process

For each **time slot**, the following steps occur:

1. Update network state  
   - Traffic arrivals  
   - Channel conditions  

2. Run the selected scheduler

3. Allocate PRBs to users

4. Simulate packet transmission

5. Compute performance metrics:
   - Throughput  
   - Jain Fairness Index  
   - Average delay  
   - Packet drop rate

---

## GUI Interface

The program includes a **Tkinter-based graphical interface** that allows users to:

- Configure simulation parameters (number of UEs, PRBs, time slots)
- Select schedulers to compare
- Run the simulation
- View live graphs and logs
- Compare performance across algorithms

---

## Scheduling Algorithms

### 1. Round Robin Scheduler

**Definition:**  
`scheduler_round_robin(ues, n_prbs)`

**Core idea:**

- Every user receives the same number of PRBs
- Remaining PRBs are distributed sequentially

**Characteristics:**

- Very fair  
- Ignores channel quality  
- Lower throughput in poor channel conditions

---

### 2. Max CQI Scheduler

**Definition:**  
`scheduler_max_cqi(ues, n_prbs)`

**Algorithm:**

1. Sort users by **CQI (Channel Quality Indicator)**
2. Allocate PRBs to users with the **best channel quality first**

**Characteristics:**

- Maximizes throughput  
- Highly unfair  
- Users with weak channels may starve

---

### 3. Proportional Fair Scheduler

**Definition:**  
`scheduler_proportional_fair(ues, n_prbs, history)`

**Core idea:**

Users with **good channel quality** but **low historical throughput** are prioritized.

**Characteristics:**

- Balances throughput and fairness  
- Widely used in **LTE and 5G schedulers**

---

### 4. Quantum-Inspired Scheduler

The PRB allocation task is formulated as a **QUBO optimization problem**.

Key concepts:

- Each possible assignment of a **PRB to a user** is represented by a **binary variable (0 or 1)**.
- The scheduler minimizes an **energy function** that encodes both:
  - Scheduling objectives
  - Allocation constraints

**Objectives prioritize:**

- Channel quality (CQI)
- Buffer pressure
- Delay urgency

**Constraints ensure:**

- Each PRB is assigned to **at most one user**

The optimization is solved using:

- **Simulated Annealing**, or  
- A faster **Greedy heuristic**

While executed on classical hardware, this method mimics the **energy-minimization process used in quantum annealers**, making it a **quantum-inspired MAC-layer scheduling approach**.
