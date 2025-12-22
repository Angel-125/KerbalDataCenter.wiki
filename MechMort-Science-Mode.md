# 🔬 MechMort ][ Science Mode

In addition to commercial revenue generation, **MechMort ][ Compute Modules** may be configured to operate in **Science Mode**.

In Science Mode, MechMort does **not** generate Science points directly.  
Instead, it generates **Science Data**, which must be processed by existing KSP science systems.

This preserves Career balance while allowing late-game orbital research infrastructure.

Tech node required: Advanced Science Tech (advScienceTech); Experimental Science (experimentalScience) - CTT. This is a part upgrade for the MechMort.

Science mode should be a separate part module from finances mode.

---

## Design Philosophy

> Compute accelerates discovery; it does not create discovery.

Science Mode is designed to:
- Supplement exploration, not replace it
- Respect KSP’s finite-science progression model
- Avoid infinite or unattended Science generation
- Keep the Mobile Processing Lab (MPL) relevant

---

## Operational Modes

MechMort ][ operates in one mode at a time:

| Mode | Output |
|----|----|
| **Commercial Mode** | Funds |
| **Science Mode** | Science Data |

Switching modes:
- Requires recalibration
- Pauses the previous output
- Represents a workload reconfiguration

---

## What Is Science Data?

**Science Data** is an abstract research output representing:
- Simulations
- Observational analysis
- Computational modeling

Science Data:
- Is **not** Science points
- Has no intrinsic value
- Must be:
  - Transmitted to Kerbin, or
  - Processed by a **Mobile Processing Lab**

---

## Planetary Science Data Budget

Each celestial body has a **finite Science Data Budget**.

### Budget Definition

ScienceDataBudget(body) =
750 × BaseLoads × ScienceMultiplier(body)


Default values:
- `BaseLoads = 2`
- `750` = MPL data capacity per lab

Budgets are:
- **Planet-specific**
- **Not biome-specific**
- Computed once per save

---

## Example Budgets (Illustrative)

| Body | Science Multiplier | Data Budget |
|----|-------------------|-------------|
| Kerbin | 1.0 | 1,500 |
| Mun | 2.0 | 3,000 |
| Minmus | 2.5 | 3,750 |
| Duna | 3.0 | 4,500 |
| Jool | 5.0 | 7,500 |

Once a body’s budget is exhausted, no additional Science Data can be extracted from that body.

---

## Science Data Extraction

When operating in Science Mode, MechMort ][:

- Extracts Science Data from the **remaining planetary budget**
- Extraction rate depends on:
  - Compute capacity
  - Science multiplier
  - Diminishing returns from module stacking
  - Power, thermal, and CommNet health
  - Active faults

### Key Rule
> Adding more MechMort modules increases **extraction rate**, not total Science.

---

## Diminishing Returns & Exhaustion

Two layers of diminishing returns apply:

### 1. Compute Stacking

EffectiveCompute = Σ(Modules)^k where k < 1


Prevents part spam on a single vessel.

### 2. Planetary Exhaustion
As remaining Science Data approaches zero:
- Extraction efficiency decreases
- Final discoveries take longer

There is no hard cutoff—only tapering returns.

---

## Interaction with the Mobile Processing Lab

Science Data must be processed by an MPL to become Science points.

The MPL:
- Retains crew bonuses
- Applies stock diminishing returns
- Processes data over time
- Remains the primary Science conversion system

MechMort feeds the lab; it does not replace it.

---

## Balance Safeguards

Science Mode intentionally avoids:
- Direct Science point generation
- Infinite Science loops
- Biome completion bypass
- Early-game tech tree trivialization

Recommended constraints:
- Science Mode unlocks late in the tech tree
- Visible (or approximate) remaining Science Data indicator per body
- Mutually exclusive with revenue generation

---

## Fault Interaction

Faults in Science Mode may:
- Reduce Science Data extraction rate
- Delay data packets
- Invalidate calibration

Faults never create or destroy Science Data.

---

## Summary

- MechMort ][ can operate in Science Mode
- Science Mode generates **Science Data**, not Science
- Each celestial body has a finite Science Data Budget
- Additional compute increases **speed**, not **total yield**
- Data must be processed by an MPL
- System preserves Career progression balance

> MechMort ][ can accelerate understanding.  
> It cannot invent new physics.