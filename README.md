# 💻 CPU Performance Improvement Study

## 📋 Overview
This study analyzes performance improvements on Intel and AMD processors by modifying key parameters such as pipeline width, memory bandwidth, number of memory ports, and memory latency.  
The goal is to increase the **Instructions Per Cycle (IPC)** of each processor under controlled simulations.

---

## 🔧 Proposals and Evaluations

### Proposal 1: Increase Pipeline Width
**Description:**  
- Intel: Doubling the number of instructions per cycle in each pipeline stage slightly improves IPC.  
- AMD: Doubling pipeline values increases IPC significantly, although it may introduce higher design complexity and latency.

**Observation:**  
- Intel: Pipeline capacity exceeds the amount of data it can receive.  
- AMD: The improvement is substantial, achieving higher IPC, which is the goal of this research.

---

### Proposal 2: Increase Memory Bandwidth
**Configuration:**  
- Bandwidth set to 256 bytes/cycle for both Intel and AMD.

**Evaluation:**  
- Intel: Higher bandwidth increases IPC in one simulator; more memory ports would further enhance IPC.  
- AMD: Little improvement; increasing bandwidth would raise production costs without meaningful performance gains.

---

### Proposal 3: Increase Number of Memory Ports
**Configuration:**  
- Maximum memory ports set to 8 for both Intel and AMD.

**Evaluation:**  
- Intel: Adding three new memory ports significantly increases IPC. More data is available from L1 cache, reducing stalls.  
- AMD: Slight improvement in IPC; however, motherboard compatibility should be considered. Still a worthwhile enhancement.

---

### Proposal 4: Reduce Memory Latency
**Configuration:**  
- Main memory CAS latency reduced to 2 cycles for both Intel and AMD.

**Evaluation:**  
- Intel: Reduced latency improves IPC slightly; bandwidth and ports already sufficient.  
- AMD: Lower latency can marginally improve IPC, but requires changes to internal components.

---

## 📊 Final Conclusions
- **Pipeline improvements**:  
  - Intel: IPC increased by 8.19%  
  - AMD: IPC increased by 38.58%  
  Increasing instructions per stage allows more parallelism per cycle.

- **Memory improvements**:  
  - Bandwidth, ports, and latency tuning slightly improve IPC, particularly on Intel.  
  - AMD benefits are smaller but noticeable when adjusting memory ports.

**Additional notes:**  
- Increasing instructions per pipeline stage requires sophisticated out-of-order execution hardware to handle dependencies and control hazards.  
- The memory subsystem improvements help processors better utilize their high instruction processing capability by ensuring instructions and data arrive efficiently.

> Summary: Optimizing the pipeline and memory configuration leads to higher IPC, but practical implementation would require advanced hardware and careful design considerations.

---
