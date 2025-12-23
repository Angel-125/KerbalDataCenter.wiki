# 📈 Distance-Based Revenue Multiplier & Payout Delay (Config-Free)

This model derives **both** the revenue multiplier and payout delay from a data center’s **smoothed (averaged) distance to Kerbin**.  
It avoids per-planet (or per-planet-pack) configuration by relying only on geometry.

---

## Practical Default Set (v1)

### Distance Smoothing
- `smoothingTimeConstantSeconds (τ)` = **12 hours** = `12 * 3600 = 43200`

### Revenue Multiplier Curve
- `distanceScaleMeters (d0)` = **10 Mm** = `10_000_000`
- `multiplierSlope (k)` = **2.0**
- `maxMultiplier (mMax)` = **8.0**

### Payout Delay
- `settlementSpeedMetersPerSecond (vSettlement)` = **100 km/s** = `100_000`

### Polar Bonus
- `polarBonusFactor` = **1.2** *(+20%)*

---

## Step 1 — Measure Instantaneous Distance to Kerbin

Let:

- `dataCenterPosition` = world position of the data center vessel
- `kerbinPosition` = world position of Kerbin
- `instantDistanceMeters` = instantaneous distance between them

instantDistanceMeters = |dataCenterPosition - kerbinPosition|


---

## Step 2 — Compute Smoothed Distance (EMA)

We use an **Exponential Moving Average (EMA)** to prevent multiplier flicker from eccentric orbits.

### Inputs
- `smoothedDistanceMeters` = persistent state value per vessel
- `deltaTimeSeconds` = time since last update (seconds)
- `smoothingTimeConstantSeconds` = τ (seconds)

### Compute EMA Blend Factor

emaAlpha = 1 - exp( -deltaTimeSeconds / smoothingTimeConstantSeconds )

### Update Smoothed Distance

smoothedDistanceMeters =
smoothedDistanceMeters + (instantDistanceMeters - smoothedDistanceMeters) * emaAlpha


> Notes:
> - Initialize `smoothedDistanceMeters = instantDistanceMeters` when the vessel first becomes a KDC data center.
> - Recommended evaluation cadence: once per in-game hour, or per payout tick.

---

## Step 3 — Convert Smoothed Distance to Revenue Multiplier

We use capped logarithmic growth so rewards rise with distance but remain sane for planet packs.

### Inputs
- `distanceScaleMeters` = d0
- `multiplierSlope` = k
- `maxMultiplier` = mMax

### Formula

distanceMultiplier =
1 + multiplierSlope * log10( 1 + smoothedDistanceMeters / distanceScaleMeters )

distanceMultiplier = clamp( 1, distanceMultiplier, maxMultiplier )


---

## Step 4 — Apply Polar Orbit Bonus (Optional)

If the orbit qualifies as polar:

if isPolarOrbit:
distanceMultiplier *= polarBonusFactor


---

## Step 5 — Compute Payout Delay (Same Distance Source)

Payouts can be delayed as a function of distance to represent settlement/clearing latency,
operations overhead, and deep-space logistics (not literal speed-of-light).

### Inputs
- `settlementSpeedMetersPerSecond` = vSettlement

### Formula

payoutDelaySeconds = smoothedDistanceMeters / settlementSpeedMetersPerSecond


> Optional clamps (recommended):
> - `payoutDelaySeconds = clamp(delayMinSeconds, payoutDelaySeconds, delayMaxSeconds)`
> - This keeps payouts from being instant near Kerbin and from becoming absurd for extreme planet packs.

---

## Summary

- Use `smoothedDistanceMeters` (EMA of Kerbin distance) as the single stable input.
- Revenue multiplier scales by a capped logarithmic curve:
  - Near Kerbin: ~1×
  - Farther away: higher, but bounded
- Payout delay uses the same smoothed distance for consistent “distance causes delay” behavior.
- Polar orbit provides an additional +20% multiplier.

This approach remains **config-free** for planet packs and produces science-like reward scaling.
