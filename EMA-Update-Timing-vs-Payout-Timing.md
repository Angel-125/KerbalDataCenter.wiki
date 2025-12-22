# ⏱ EMA Update Timing vs Payout Timing

This page clarifies how **delta-time (Δt)** is used in the Exponential Moving Average (EMA) system, and why **EMA updates and payouts should be treated as separate concerns** in Kerbal Cloud Services (KCS).

---

## Key Clarification

> **Δt does not define a payout interval.**

Δt simply means:

> *“How much in-game time has passed since the last EMA update?”*

It is **not**:
- A required update frequency  
- A mandated hourly tick  
- A payout schedule  

---

## Two Independent Timelines

KCS uses two conceptually separate clocks:

### ⏱ EMA / State Tracking
Used to smooth:
- Distance to Kerbin
- Operational stability inputs
- Revenue multipliers
- Payout delay estimates

EMA updates are:
- Lightweight
- Time-based
- Independent of payout cadence

---

### 💰 Payout Processing
Used to:
- Generate Funds
- Apply delayed settlement
- Notify the player

Payouts should be:
- Coarse-grained
- Easy to read
- Accounting-like, not spammy

---

## EMA Update Cadence

EMA can be updated at **any interval**, as long as Δt reflects the elapsed in-game time.

Valid options include:
- Every in-game hour
- Every KCS controller tick
- Only when payouts are evaluated

Because EMA derives its responsiveness from time (`τ`), it is:
- Frame-rate independent
- Time-warp safe
- Stable with large Δt values

---

## Payout Cadence (Recommended)

Payouts should be **less frequent than EMA updates**.

Recommended default:
- **Once per Kerbin day**

Benefits:
- Clear financial reporting
- Fewer notifications
- Easier save/load behavior
- Better “infrastructure accounting” feel

---

## Simple & Robust v1 Architecture (Recommended)

For a first implementation:

- **EMA updates:**  
  Performed at payout time

- **Δt:**  
  Time elapsed since last payout

- **Payout cadence:**  
  Once per Kerbin day

This approach:
- Produces stable distance smoothing
- Averages out orbital eccentricity naturally
- Minimizes bookkeeping
- Works cleanly under time warp

---

## Example Timeline

### Daily Payout Tick

Δt = timeSinceLastPayoutSeconds

updateSmoothedDistance(Δt)
computeRevenueMultiplier()
computePayoutDelay()
issuePayoutIfDue()


EMA smoothing feeds stable values into the payout calculation without requiring frequent updates.

---

## What Not to Do

Avoid:
- Frame-based EMA updates
- Hourly payout spam
- Assuming constant Δt
- Coupling EMA math directly to UI refresh

EMA already handles variability — let it.

---

## Summary

- Δt represents **elapsed in-game time**
- EMA update frequency does **not** dictate payout frequency
- EMA and payouts should be **decoupled**
- Daily payouts with EMA-at-payout is valid and recommended for v1
- Choose payout cadence based on **player clarity**, not math convenience

This separation keeps KCS stable, readable, and time-warp friendly.
