# 📊 Data Center Calibration & Commissioning

Before generating revenue, **Kerbal Data Center (KDC)** data centers must complete a **calibration phase**.  
Calibration establishes baseline operational parameters and ensures the data center is stable, connected, and properly engineered.

Calibration is required:
- When a data center is first deployed
- Whenever compute modules are added or removed

No revenue is generated until calibration is complete.

---

## Purpose of Calibration

Calibration is not arbitrary. During this phase, KDC monitors the vessel to establish baseline values for:

- **Power generation stability**
- **CommNet connectivity stability**
- **Thermal equilibrium**

These baselines are later used to:
- Detect degradation
- Identify brownouts
- Identify communication instability
- Evaluate long-term performance

> Calibration proves the data center works in practice, not just on paper.

---

## Calibration Requirements

Calibration requirements depend on whether the data center is **orbital** or **landed**.

---

### 🛰️ Orbital Data Centers

Orbital data centers require completing a fixed number of full orbits.

CalibrationOrbitsRequired = number-of-orbits


**Requirements:**
- The vessel must remain in a stable orbit
- N full orbits must be completed
- The vessel must be the **active vessel**
- **Time warp is allowed**

Calibration progress is based on completed orbital periods.

---

### 🏗️ Landed Data Centers

Landed data centers require continuous operation over time.

CalibrationDaysRequired = number-of-sidereal-days


**Requirements:**
- Vessel must remain landed
- Power and CommNet must remain stable
- The vessel must be the **active vessel**
- **Time warp is allowed**

This encourages careful planning for surface-based installations.

---

## Active Vessel Requirement

During calibration:
- The data center vessel must be the **active vessel**
- Time warp may be used freely
- Switching to another vessel **pauses calibration**
- Calibration progress is preserved while paused

This prevents background calibration exploits while keeping the process painless.

---

## Recalibration Triggers

Calibration is **invalidated** if the data center’s compute configuration changes.

Recalibration is required when:
- A compute module is added
- A compute module is removed

When calibration is invalidated:
- Revenue generation immediately pauses
- The data center enters a **Recalibration Required** state
- Calibration must be completed again before revenue resumes

---

## Calibration States

A data center can be in one of the following states:

- **Uncalibrated** – newly deployed, no revenue
- **Calibrating** – calibration in progress
- **Calibrated** – eligible for revenue generation
- **Recalibration Required** – configuration changed, revenue paused

These states are intended to be visible to the player.

---

## Calibration Outcome

Upon successful completion of calibration:

- Baseline power output is recorded
- Baseline CommNet stability is recorded
- Thermal equilibrium is confirmed
- Revenue generation becomes eligible (subject to other operational requirements)

Calibration completes once all required conditions are satisfied.

---

## Design Notes

- Calibration is a **one-time commissioning process**, not continuous micromanagement
- Time warp is explicitly supported
- Failures during calibration do not destroy the vessel
- Calibration integrates naturally with:
  - Power margin mechanics
  - System Heat
  - `ReliabilityFactor` and operational fault checks
  - CommNet requirements

> Calibration is the bridge between construction and operation.

---

## Summary

- Data centers must be calibrated before earning revenue
- Orbital stations calibrate by completing orbits
- Landed stations calibrate by operating for one sidereal day
- Configuration changes require recalibration
- Calibration establishes real operational baselines

This system ensures that Kerbal Data Center rewards **stable engineering**, not just part spam.
