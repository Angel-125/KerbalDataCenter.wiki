# 💰 Price Structure

This page describes how **Kerbal Data Center (KDC)** calculates revenue from orbital data centers, including base generation, multipliers, and delayed payouts based on distance.

The goal is to reward **difficulty and distance** without breaking Career Mode balance.

---

## Overview

KDC revenue is governed by two independent concepts:

1. **Revenue Generation** – how much money a data center earns
2. **Revenue Payout** – how often that money is delivered to the player

Farther deployments generate **more value**, but deliver that value **more slowly**.

> Distance increases profit.
> Distance delays gratification.

---

## Revenue Generation Formula

Revenue is generated continuously while a data center is operational.

### Conceptual Formula

FundsGeneratedPerDay =
BaseComputeValue
× DistanceMultiplier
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

## Distance Multiplier (Config-Free)

KDC derives revenue scaling from the data center's EMA-smoothed distance to
Kerbin. It does not use stock science situation multipliers or per-body
configuration.

```text
DistanceMultiplier =
    1 + MultiplierSlope × log10(1 + SmoothedDistanceMeters / DistanceScaleMeters)

DistanceMultiplier = clamp(1, DistanceMultiplier, MaxMultiplier)
```

Practical v1 defaults:

- `DistanceScaleMeters` = 10,000,000 meters
- `MultiplierSlope` = 2.0
- `MaxMultiplier` = 8.0
- EMA smoothing time constant = 12 hours

This rewards distant infrastructure while remaining stable and planet-pack
agnostic. See [Distance Based Revenue Multiplier And Payout Delay](Distance-Based-Revenue-Multiplier-And-Payout-Delay)
for the complete formula and EMA inputs.

---

## Polar Orbit Bonus

Polar or near-polar orbits provide improved coverage and analytics.

### Rule

PolarOrbitBonus = 1.2×


- Applies on top of the distance multiplier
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

## Payout Delay from Smoothed Distance

Payout delay uses the same EMA-smoothed distance as the revenue multiplier:

```text
PayoutDelaySeconds =
    SmoothedDistanceMeters / SettlementSpeedMetersPerSecond
```

The practical v1 settlement speed is `100,000 m/s`. Optional minimum and maximum
clamps may be added during balancing. This continuous formula replaces fixed
body or distance tiers and remains compatible with planet packs.

---

## Payout Logic

Internally, funds accumulate continuously:

AccumulatedFunds += FundsGeneratedPerDay × deltaTime


When accumulated revenue has reached its distance-derived settlement time:
- Accumulated funds are transferred to the player
- The accumulator resets
- A notification is displayed

---

## Design Rationale

- **Harder destinations pay more**
- **Farther destinations pay slower**
- Long-term profitability is higher off-world
- Short-term cash flow remains Kerbin-focused

This complements contract pacing and interplanetary mission planning without
coupling revenue to stock science multipliers.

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

- **EMA-smoothed distance → capped revenue multiplier**
- **Polar orbits add +20%**
- **Distance delays payout, not value**
- **Revenue is continuous, delivery is discrete**

This structure forms the economic backbone of Kerbal Data Center.
