# 💰 Price Structure

This page describes how **Kerbal Cloud Services (KCS)** calculates revenue from orbital data centers, including base generation, multipliers, and delayed payouts based on distance.

The goal is to reward **difficulty and distance** without breaking Career Mode balance.

---

## Overview

KCS revenue is governed by two independent concepts:

1. **Revenue Generation** – how much money a data center earns
2. **Revenue Payout** – how often that money is delivered to the player

Harder orbits generate **more value**, but distant locations deliver that value **more slowly**.

> Difficulty increases profit.  
> Distance delays gratification.

---

## Revenue Generation Formula

Revenue is generated continuously while a data center is operational.

### Conceptual Formula

FundsGeneratedPerDay =
BaseComputeValue
× OrbitMultiplier
× PolarOrbitBonus
× UptimeFactor
× ThermalEfficiency
× PowerMarginFactor
× OwnershipFactor

All factors are multiplicative.

---

## Base Compute Value

Each **Compute Module** defines a base value:

BaseComputeValue = Funds per day at 1.0× multiplier


This represents:
- Hardware capability
- Installed compute capacity
- Market value at Kerbin baseline

---

## Orbit Multiplier (Science-Derived)

KCS uses **stock KSP science situation multipliers** as revenue multipliers.

### Low vs High Orbit

- **Low Orbit**: below the body’s “high space” threshold
- **High Orbit**: above that threshold, within the SOI

### Example Multipliers (Reference Values)

| Celestial Body | High Orbit | Low Orbit |
|---------------|-----------:|----------:|
| Kerbin | 0.3× | 1.0× |
| Mun | 2.0× | 3.0× |
| Minmus | 3.0× | 4.0× |
| Duna | 5.0× | 7.0× |
| Eve | 5.0× | 7.0× |
| Jool | 6.0× | 8.0× |
| Eeloo | 7.0× | 9.0× |

> These values mirror stock science balance and player expectations.

Exact values may be tuned during implementation.

---

## Polar Orbit Bonus

Polar or near-polar orbits provide improved coverage and analytics.

### Rule

PolarOrbitBonus = 1.2×


- Applies on top of the orbit multiplier
- Requires inclination within a defined polar range
- Exact inclination thresholds will be defined later using real-world conventions

---

## Operational Health Factors

Revenue is reduced if the data center is not operating optimally.

### Uptime Factor
- 1.0 when fully operational
- 0.0 when shut down
- Partial values possible during throttling

### Thermal Efficiency
- Based on System Heat integration
- Overheating reduces effective output
- Severe overheating increases failure probability

### Power Margin Factor
- Requires minimum ElectricCharge input
- Surplus power improves stability
- Insufficient power causes throttling or downtime

---

## Revenue Payout Model (Delayed Funding)

Revenue is **generated continuously**, but **paid out in intervals** determined by distance.

This prevents distant data centers from trivializing Career Mode cash flow.

---

## Payout Interval by Distance Tier

| Distance Tier | Example Bodies | Payout Interval |
|--------------|---------------|-----------------|
| Local | Kerbin | 1 day |
| Near | Mun, Minmus | 7 days |
| Interplanetary | Duna, Eve | 30 days |
| Deep Space | Jool, Eeloo | 90 days |

---

## Payout Logic

Internally, funds accumulate continuously:

AccumulatedFunds += FundsGeneratedPerDay × deltaTime


When the payout interval elapses:
- Accumulated funds are transferred to the player
- The accumulator resets
- A notification is displayed

---

## Design Rationale

- **Harder destinations pay more**
- **Farther destinations pay slower**
- Long-term profitability is higher off-world
- Short-term cash flow remains Kerbin-focused

This mirrors:
- Science progression
- Contract pacing
- Interplanetary mission planning

---

## Design Goals

- No single mission creates infinite money
- Infrastructure feels like an investment
- Career Mode pacing remains intact
- Rewards patience, planning, and maintenance

> Interplanetary data centers are not “free money” —  
> they are capital projects.

---

## Future Extensions (Not Required)

These ideas are intentionally **out of scope for v1**:

- Communications infrastructure reducing payout delay
- Premium uplink parts
- Contract-based temporary revenue boosts
- Dynamic market modifiers

They are listed here only to show expansion headroom.

---

## Summary

- **Science multipliers → revenue multipliers**
- **Polar orbits add +20%**
- **Distance delays payout, not value**
- **Revenue is continuous, delivery is discrete**

This structure forms the economic backbone of Kerbal Cloud Services.
