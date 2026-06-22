# 🧠 Compute Modules

Compute Modules are the core functional parts of **Kerbal Data Center (KDC)** data centers.  
They represent orbital computing hardware that generates revenue when properly powered, cooled, connected, and calibrated.

A KDC data center may consist of one or more Compute Modules installed on a single vessel.

---

## What Is a Compute Module?

A **Compute Module** provides:

- A fixed amount of **base compute capacity**
- Continuous **ElectricCharge consumption**
- Continuous **System Heat generation**
- Participation in **calibration**, **reliability**, and **output generation**

Compute Modules do **not** generate revenue on their own.  
Revenue is calculated at the **data center (vessel) level**, based on all installed Compute Modules and operational conditions.

---

## Compute Capacity

Each Compute Module contributes a nominal amount of compute capacity:

NominalComputeCapacity = sum of all installed Compute Modules


This nominal value represents raw hardware capability before any scaling, efficiency, or penalty is applied.

---

## Diminishing Returns from Module Stacking

To prevent excessive scaling from stacking large numbers of Compute Modules on a single vessel, KDC applies **diminishing returns**.

Effective compute capacity is calculated using a sublinear scaling function:

EffectiveComputeCapacity =
NominalComputeCapacity ^ DiminishingReturnsFactor


Where:
- `DiminishingReturnsFactor` is a constant less than 1 (e.g., 0.85)
- The exact value of `DiminishingReturnsFactor` is subject to tuning

---

## Effects of Diminishing Returns

As more Compute Modules are added to a single vessel:

- Each additional module contributes **less effective compute**
- Power consumption continues to scale linearly
- Heat generation continues to scale linearly
- Compute-density stress and fault pressure increase

This encourages:
- Multiple smaller data centers
- Distributed infrastructure
- Thoughtful engineering over brute-force stacking

---

## Design Intent

This system is intentional and non-punitive:

- Players are **allowed** to stack Compute Modules
- There is no hard cap on module count
- Efficiency naturally flattens as scale increases

> Bigger data centers are possible, but not always optimal.

---

## Interaction with Other Systems

Compute Modules interact with:

- **Calibration**  
  Adding or removing a Compute Module invalidates calibration and requires recalibration.

- **Power & Thermal Systems**  
  Modules increase baseline ElectricCharge demand and System Heat output.

- **`ReliabilityFactor`**
  `ReliabilityFactor` is a dimensionless hardware modifier, not a wear counter.
  Higher values mean greater reliability. Larger clusters increase
  compute-density stress and therefore the probability or severity of discrete
  fault events.

- **Revenue Generation**  
  Effective compute capacity feeds directly into revenue calculations.

---

## Summary

- Compute Modules define raw compute capacity
- Revenue is calculated at the vessel level
- Diminishing returns discourage extreme stacking
- Operational costs scale faster than rewards
- Infrastructure design matters

Compute Modules reward **planning and balance**, not part spam.
