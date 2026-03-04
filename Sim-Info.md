# 1. UE, PRB, Time Slots — Brief Explanation

**UE (User Equipment)** is simply any device connected to the network — a phone, laptop, IoT sensor.  
In the simulator each UE has:

- a **CQI (Channel Quality Indicator, 1–15)** telling how good its signal is right now
- a **buffer of packets** waiting to be sent

---

**PRB (Physical Resource Block)** is the smallest unit of radio spectrum the base station can allocate.  
Think of it like a **lane on a highway** — you can assign lanes to different drivers each second.

The **total PRBs available per slot** is your **total bandwidth budget**.

---

**Time Slot** is one scheduling interval (≈ **1 ms in real 5G**).

Each slot the scheduler:

1. Looks at all UEs' current **CQI**
2. Checks **buffer state**
3. Decides **who gets how many PRBs**
4. Transmits data
5. Repeats the cycle

---

## Relationship

Each time slot:

```

Network updates CQI + traffic for each UE
↓
Scheduler divides N_PRBs across M_UEs
↓
Each UE drains buffer by (PRBs_given × CQI × constant) packets
↓
KPIs logged → next slot

```

- **More UEs competing for fixed PRBs** → harder scheduling problem  
- **More slots** → longer experiment → smoother averages

---

# 3 & 4. Quantum Speed + Performance

The exponential slowdown is real — **Simulated Annealing (SA)** over a **QUBO** of size `U × R` binary variables is:

```

O(U²R²) per step

```

The **"always average" behaviour** happens because the QUBO is solved on a **truncated PRB window (R = 12)** with **no awareness of per-UE traffic urgency**.

Result:

- It finds a **feasible solution**
- But **not an optimal one**

---

## Two Fixes

### 1. Speed

Replace full SA with:

- **Greedy QUBO warm-start**
- **Short SA refinement**
- **Smarter variable capping**

Also add a:

```

fast_mode

```

This skips SA entirely and uses a **quantum-inspired greedy descent**, running in **<1% of the time**.

---

### 2. Performance

Improve the **QUBO objective function** by adding:

- **Buffer urgency**
- **QoS delay weighting**

This ensures the quantum solver optimizes **real network priorities**, not just **raw CQI**.
```
