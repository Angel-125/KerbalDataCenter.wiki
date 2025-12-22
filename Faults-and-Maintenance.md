# ⚠️ Faults & Maintenance (KCS Reliability Model)

Kerbal Cloud Services (KCS) uses a **simplified, event-driven fault system** to make orbital data centers feel alive without requiring constant player attention.

This system is **self-contained**, purpose-built for economic infrastructure, and intentionally distinct from EVA Repairs’ continuous MTBF simulation.

---

## Design Philosophy

> Infrastructure should be reliable, not fragile.

The KCS fault model is designed to:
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

## Role of MTBF

KCS still assigns MTBF values to Compute Modules, but MTBF is **not tracked as wear over time**.

Instead, MTBF acts as a **reliability modifier** that influences:

- Probability of fault events
- Severity of faults when they occur
- Speed of fault escalation
- Likelihood of catastrophic outcomes

### Example MTBF Values
- **MechMort ][ Core:** 30,000 hours
- **MechMort ][ Lite:** 20,000 hours

Higher MTBF means faults are rarer, milder, and escalate more slowly.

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

KCS uses a small number of clear, readable fault types.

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

With typical MTBF values (20k–30k hours):

- Stable stations:  
  - One minor fault every **1–3 Kerbin years**
- Stressed stations:  
  - Higher fault probability
- Overbuilt stations:  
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

- No continuous MTBF decay
- No hidden timers
- No random vessel destruction
- No constant maintenance chores

KCS faults create **interest**, not anxiety.

---

## Summary

- KCS uses an **event-driven fault model**
- MTBF is a reliability modifier, not a wear counter
- Faults degrade revenue, not hardware
- Stress increases fault probability
- Repairs are simple and physical
- System is AFK-friendly and transparent

> EVA Repairs keeps ships flying.  
> KCS Repairs keep accountants happy.
