# 📡 KCS Operations Dashboard

The **KCS Operations Dashboard** is an in-game application that provides a centralized overview of all Kerbal Cloud Services (KCS) data centers.

It allows players to monitor operational status and revenue **without needing to manually visit each vessel**.

The app is accessible from the **Space Center scene**.

---

## Purpose

KCS data centers are long-lived infrastructure that operate largely unattended.  
The Operations Dashboard exists to:

- Reduce micromanagement
- Provide situational awareness
- Surface problems early
- Make large KCS networks manageable

> The player runs infrastructure, not individual ships.

---

## Access

- Available from the **Space Center**
- Implemented as a KSP App (toolbar / AppLauncher)
- Does not require the vessel to be loaded

---

## Data Center Overview

The Operations Dashboard displays a list of all detected KCS data centers.

For each data center, the app shows:

- **Vessel Name**
- **Location**
  - Celestial body
  - Orbiting or Landed
- **Calibration Status**
  - Uncalibrated
  - Calibrating
  - Calibrated
  - Recalibration Required
- **Operational Status**
  - Online
  - Throttled
  - Offline
- **Power Status**
  - Stable
  - Marginal
  - Insufficient
- **CommNet Status**
  - Connected
  - Intermittent
  - Disconnected
- **Thermal Status**
  - Nominal
  - Elevated
  - Overheating
- **Revenue Generation**
  - Current Funds per day
  - Ownership-adjusted payout

---

## Revenue Summary

The app provides high-level revenue information:

- **Per-Data-Center Revenue**
  - Effective Funds per day
  - Ownership-adjusted share
- **Network Total**
  - Total Funds generated per payout cycle
  - Next scheduled payout time

This allows players to understand their KCS cash flow at a glance.

---

## Vessel Interaction

Each listed data center includes a **“Go To Vessel”** button.

- Switches focus to the vessel
- Loads the vessel in the appropriate scene
- Allows immediate inspection, EVA, or modification

This eliminates the need to search through the Tracking Station.

---

## Notifications & Alerts (Conceptual)

The Operations Dashboard may surface alerts such as:

- Calibration completed
- Recalibration required
- Power instability detected
- CommNet connection lost
- Revenue payout completed

Alerts are informational and non-blocking.

---

## Design Principles

- Read-only by default
- No required interaction to keep systems running
- Clear status indicators over detailed graphs
- Scales gracefully with many data centers

> If something needs attention, the app should tell you why.

---

## Summary

- Centralized monitoring for all KCS data centers
- Accessible from the Space Center
- Provides status, revenue, and alerts
- One-click access to vessels
- Designed to reduce micromanagement

The KCS Operations Dashboard makes large-scale orbital infrastructure **practical and understandable**.
