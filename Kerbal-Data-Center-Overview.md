# ☁️ Kerbal Data Center (KDC)
**Build Orbital Data Centers & Generate Funds**

---

## Overview

**Kerbal Data Center (KDC)** is a Career Mode–focused mod that introduces **orbital data centers as long-term revenue-generating infrastructure**.

Players launch heavy compute modules into orbit, integrate them with power and thermal systems, and earn **Funds over time** based on operational health, location, and maintenance.

> You’re not just launching rockets — you’re running orbital infrastructure.

---

## Core Gameplay Concept

Orbital data centers generate passive income **only while operating within acceptable parameters**.  
There are **no explosions for failure** — poor design results in throttling, downtime, and reduced revenue.

Revenue depends on four mandatory operational factors:

1. **Uptime** – continuous, uninterrupted operation  
2. **Thermal Stability** – proper heat rejection (System Heat integration)  
3. **Power Margin** – surplus ElectricCharge beyond minimum requirements  
4. **Orbit** – location-based multipliers rewarding harder deployments  

---

## Design Pillars

These six pillars define the scope and philosophy of Kerbal Data Center.  
They are **conceptual anchors**, not an implementation order.

---

### 1️⃣ Orbital Data Centers as Career Revenue

- Compute modules generate **Funds per day**
- Revenue is passive but conditional
- High upfront cost with delayed payoff
- Provides a persistent purpose for space stations in Career Mode

---

### 2️⃣ Operational Health–Based Revenue Model

Revenue scales dynamically based on station health.

Conceptual formula:

Funds / day =
Compute Capacity
× Distance Multiplier
× Uptime
× Thermal Efficiency
× Power Margin


- Brownouts, overheating, or downtime reduce income
- Stable, well-engineered stations outperform brute-force designs

---

### 3️⃣ System Heat Integration

- Compute modules produce **continuous System Heat**
- Radiators are mandatory infrastructure
- Overheating causes:
  - Compute throttling
  - Reduced revenue
  - Increased failure probability
- Failures are **economic and systemic**, not explosive

---

### 4️⃣ Power Margin as a First-Class Mechanic

- Data centers require baseline ElectricCharge
- Revenue scales with **power surplus**
- Insufficient power leads to:
  - Throttling
  - Forced downtime
- Solar vs nuclear power becomes a meaningful design choice

---

### 5️⃣ Event-Driven Faults & Maintenance

KDC uses a **self-contained reliability system** designed for economic
infrastructure. It is intentionally separate from EVA Repairs' continuous wear
simulation.

- `ReliabilityFactor` is a dimensionless hardware modifier, not a wear counter
- Operational stress influences discrete fault events
- Faults reduce revenue or take a Compute Module offline
- Faults never destroy the vessel
- Repairs require EVA and consume stock Repair Kits
- Repairs are deterministic and restore the affected operation

Stable engineering reduces maintenance pressure. Engineers still matter,
without turning the station into a collection of hidden countdown timers.

---

### 6️⃣ Distance-Based Revenue Multipliers

Location directly affects profitability through a config-free multiplier derived
from the data center's EMA-smoothed distance to Kerbin.

- Revenue grows logarithmically with distance
- The multiplier is capped to remain stable in large planet packs
- Polar or near-polar orbits receive a separate +20% bonus
- The same smoothed distance determines payout settlement delay

Farther infrastructure earns more, while its revenue takes longer to settle.

---

## Career Mode Balance

- Mid-to-late Career unlock
- Expensive deployment costs
- Slow return on investment
- Requires ongoing maintenance
- Designed to **complement**, not replace, contracts

> Contracts fund infrastructure.  
> Infrastructure funds ambition.

---

## Design Philosophy

- Graceful failure over explosions
- Long-term infrastructure gameplay
- EVA relevance beyond emergencies
- Rewards planning, redundancy, and maintenance
- Modern tech parody with classic Kerbal execution

> *Not AI overlords — AI interns you have to babysit in orbit.*

---
