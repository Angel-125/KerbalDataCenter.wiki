# ⚠️ Faults & Maintenance (KDC Reliability Model)

Kerbal Data Center (KDC) uses a **simplified, event-driven fault system** to make orbital data centers feel alive without requiring constant player attention.

This system is **self-contained**, purpose-built for economic infrastructure, and intentionally distinct from EVA Repairs' continuous wear simulation.

---

## Design Philosophy

> Infrastructure should be reliable, not fragile.

The KDC fault model is designed to:
- Be **AFK-friendly**
- Create occasional, meaningful intervention
- Degrade **revenue**, not destroy vessels
- Reward good engineering
- Avoid constant micromanagement

Faults are **events**, not timers.

---

## High-Level Model

- Faults occur as **discrete events**
- Events reduce **revenue generation efficiency**
- Events are influenced by operational stress
- Faults persist until repaired
- Repairs are simple and physical

There is no continuous wear bar or ticking failure counter.

---

## Role of `ReliabilityFactor`

KDC assigns each Compute Module a dimensionless `ReliabilityFactor`. Higher
values represent more reliable hardware; the value never decays over time.

`ReliabilityFactor` influences:

- Probability of fault events
- Severity of faults when they occur
- Speed of fault escalation
- Likelihood of catastrophic outcomes

### Initial `ReliabilityFactor` Values
- **MechMort ][ Core:** 1.0
- **MechMort ][ Lite:** 0.67

The Core defines the standard reliability baseline. The Lite's lower factor
makes faults more likely under otherwise identical operating conditions.

### Fault Probability

KDC combines the hardware factor with a globally balanced base fault rate and
the module's current operational stress:

```text
ModuleFaultRate =
    BaseFaultRate × OperationalStress / ReliabilityFactor

FaultProbability =
    1 - exp(-ModuleFaultRate × ElapsedHours)
```

This probability model is time-warp safe and supports variable controller tick
intervals. A fault remains a random event; there is no scheduled failure time.
The ratio `OperationalStress / ReliabilityFactor` may also bias fault severity
and escalation when an event occurs.

---

## Fault Triggers

Fault probability is influenced by **operational stress**, not time alone.

Key stress factors include:
- Low power margin
- High thermal load
- CommNet instability
- High compute density
- Recent reconfiguration or recalibration

Well-designed stations experience fewer and milder faults.

---

## Fault Categories

KDC uses a small number of clear, readable fault types.

### ⚡ Power Conditioning Fault
- Reduced revenue output
- Increased EC consumption

### 🌡️ Thermal Loop Degradation
- Reduced revenue output
- Increased heat generation

### 📡 Data Integrity / Comms Fault
- Delayed or missed revenue payouts
- Temporary revenue suspension

### 🧠 Control System Drift
- Reduced revenue output
- Calibration invalidated

### 💥 Rare Catastrophic Event
- One Compute Module taken offline
- Sharp revenue reduction
- Station remains functional

Catastrophic events are **very rare** and never destroy the vessel.

---

## Fault Frequency

With the base fault rate tuned for `ReliabilityFactor` values near 1.0:

- Stable stations:  
  - One minor fault every **1–3 Kerbin years**
- Stressed stations:  
  - Higher fault probability
- Well-engineered stations:
  - Faults are rare and mild

Faults scale with stress, not calendar time.

---

## Player Notification

Faults are communicated via:

### Operations Monitor
- Status icons and short descriptions
- Always visible, never intrusive

### Optional Event Cards
- Used sparingly
- Reserved for major or first-time events

No constant pop-ups or alarms.

---

## Repair Mechanics

### Repair Kits
- Uses **stock Repair Kits**
- Kerbals can carry up to **4 Repair Kits**
- Repairs consume:
  - 1 kit (minor fault)
  - 2 kits (major fault)
  - 3–4 kits (catastrophic fault)

### Repair Rules
- EVA required
- Right-click interaction
- Immediate or short-duration repair
- Fault cleared, revenue restored

Repairs are deterministic and never fail.

---

## What This System Avoids

- No continuous reliability decay
- No hidden timers
- No random vessel destruction
- No constant maintenance chores

KDC faults create **interest**, not anxiety.

---

## Summary

- KDC uses an **event-driven fault model**
- `ReliabilityFactor` modifies fault rate; it is not a wear counter
- Faults degrade revenue, not hardware
- Stress increases fault probability
- Repairs are simple and physical
- System is AFK-friendly and transparent

> EVA Repairs keeps ships flying.  
> KDC Repairs keep accountants happy.
