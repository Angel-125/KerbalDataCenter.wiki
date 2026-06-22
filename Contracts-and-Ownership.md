# 📜 Contracts & Ownership

Kerbal Data Center (KDC) integrates with Career Mode contracts to support **funded construction of orbital data centers**.

Contracts provide **upfront capital** to help players build expensive infrastructure, in exchange for a **permanent share of operational revenue**.

This system allows early access to large projects without destabilizing long-term Career balance.

---

## Contract System Overview

- KDC uses **Contract Configurator** (required) to generate custom contracts
- Contracts focus on:
  - Constructing KDC data centers
  - Deploying them in specific orbits or locations
- Completing a contract:
  - Grants the contract’s Funds reward
  - Applies an **ownership modifier** to the completed data center

> If someone else pays to build it, they get a cut.

---

## Ownership as Revenue Sharing

Each KDC data center has an **Ownership Factor** that determines what fraction of its revenue is paid to the player.

Ownership is permanent unless explicitly modified by future mechanics (e.g., buyouts).

---

## Ownership Factors by Contract Type

| Contract Type | Ownership Factor | Narrative |
|--------------|-----------------|-----------|
| Private KDC investment | 1.0 | You fully own the data center |
| Kerbin government contract | 0.7 | Public–private partnership |
| Corporate megacontract | 0.5 | You operate, they profit |
| Interplanetary consortium | 0.3 | You are effectively a contractor |

---

## Revenue Calculation with Ownership

Ownership is applied as a multiplier to revenue generation:

FundsGeneratedPerDay =
BaseRevenue
× DistanceMultiplier
× PolarBonus
× OperationalHealth
× OwnershipFactor


Ownership affects **amount**, not **payout timing**.

Distance-based payout delays still apply normally.

---

## Contract Transparency

Contracts must clearly state their ownership implications.

Example contract language:

> “KDC will retain 40% of operational revenue in exchange for construction funding.”

This ensures the player explicitly consents to the tradeoff.

---

## Contract Completion Hook

KDC listens for contract completion events to apply ownership modifiers.

### Relevant KSP API

```csharp
public static EventData<Contracts.Contract> onCompleted;

Contract.onCompleted.Add(MyMethodName);

```

## Contract Completion Handling

This event fires when **any contract is completed** and can be used to:

- Detect KDC-specific contracts
- Identify the associated vessel
- Apply an **Ownership Factor** to that vessel’s data center
- Persist ownership data for future revenue calculations

## Contract Notes

There is a Notes, Description, and Synopsys field in the Contract object that might enable me to add the Ownership Implications

---

## Vessel-Level Ownership

Ownership is applied at the **vessel level**, not per-module.

### Rationale
- Simpler to reason about
- Easier to communicate to the player
- Avoids partial-ownership edge cases when modifying vessels

### Vessel Modifications
If a vessel is modified after contract completion:

- Ownership remains unchanged
- **Recalibration may still be required**  
  (see *Calibration & Commissioning*)

---

## Advanced Concept: Ownership Buyout (Optional)

An optional future extension that is **out of scope for v1**.

### Concept
- Allow players to **buy out remaining ownership**
- Convert reduced long-term revenue into **full ownership**
- Represented as a **lump-sum payment**

This feature is listed only as an expansion hook.

---

## Design Goals

- Provide early access to expensive infrastructure
- Prevent “one contract = infinite money” exploits
- Encourage meaningful player choice:
  - **Upfront funding** vs **long-term income**
- Keep logic simple and transparent

> Contracts fund construction.  
> Ownership defines who profits afterward.

---

## Summary

- KDC construction contracts provide **upfront Funds**
- Contracts permanently reduce ownership unless self-funded
- Ownership is implemented as a **revenue multiplier**
- Contract completion is detected via `Contract.onCompleted`
- System integrates cleanly with:
  - Delayed payouts
  - Calibration requirements

This contract model adds depth **without micromanagement** and fits naturally into **KSP Career Mode**.
