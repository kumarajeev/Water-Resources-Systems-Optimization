# Water-Resources-Systems-Optimization

# 🌊 Optimization of Water Resource Systems in the Teesta River Basin

### CE718 Course Project | Department of Civil Engineering, IIT Kanpur

**Date:** January 2025 - April 2025

---

## 🧭 Project Overview

This project develops an **optimization-based decision support model** for managing **reservoir operations and water allocation** across the **Teesta River system**, extending from **Glacial Lake Khangchung Chho to the Bay of Bengal**.

The objective was to **maximize total water-use benefits** from **irrigation, hydropower, and domestic consumption** under **physical, operational, and treaty constraints**, using real hydrological and demand data.

The study combines **hydrology**, **systems engineering**, and **optimization modeling** to support sustainable and equitable water management for a transboundary river basin.

---

## ⚙️ Technical Scope

### **Key Components**

* **Hydrological Data Integration:** Monthly inflow and demand data (2005–2015) sourced from India-WRIS, FAO, and NHPC databases.
* **System Representation:** Two major reservoirs (Teesta III and V), two irrigation command areas, and Bangladesh downstream obligations.
* **Optimization Framework:** Linear Programming (LP) model formulated in MATLAB and solved using **LINGO**.
* **Decision Variables:** Reservoir releases, storage volumes, irrigation allocations, and downstream discharges.

---

## 🧮 Model Formulation

### **Objective Function**

Maximize total benefit:
[
Z = \sum_t (B_{hydro}·HYD_iR(t) + B_{irrigation}·IR_iR(t) + B_{human}·HR(t))
]

### **Subject to:**

1. **Mass Balance:**
   ( S_i(t+1) = S_i(t) + Q(t) - HYD_iR(t) )
2. **Storage Limits:**
   ( S_i(t) ≤ \text{Reservoir Capacity} )
3. **Demand Satisfaction:**
   ( HR(t) = HD(t), \quad IR_iR(t) ≤ IR_iD(t) )
4. **Treaty Constraint:**
   ( BNDR(t) ≥ 0.36·Q(t) )

---

## 🧰 Tools & Techniques

| Domain                              | Tools / Methods                                            |
| :---------------------------------- | :--------------------------------------------------------- |
| **Optimization & Modeling**         | MATLAB · LINGO (Linear Programming)                        |
| **Data Processing & Visualization** | Microsoft Excel · MATLAB Plots                             |
| **Data Sources**                    | India-WRIS · NHPC · CPHEEO Guidelines · FAO Water Database |
| **Timescale**                       | Monthly (Jan 2005 – Dec 2015)                              |
| **Model Type**                      | Linear, Deterministic                                      |

---

## 📈 Key Findings

* **Hydropower Dams:** Teesta III and Teesta V primarily operate for power generation with negligible live storage.
* **Treaty Compliance:** Outflow to Bangladesh consistently exceeded the 36% treaty obligation, ensuring legal compliance.
* **Irrigation Deficit:** Irrigation zones showed seasonal shortages during low-inflow months, indicating inadequate storage capacity.
* **Human Demand:** Domestic demand rose steadily and was consistently met.

---

## 🧩 Engineering Insights

* **Reservoir Capacity Enhancement:** Existing storage (13.5 MCM and 5.08 MCM) is insufficient to buffer seasonal variability.
* **Diversified Irrigation Sourcing:** Supplementary irrigation through regional rivers in West Bengal could improve reliability.
* **Adaptive Management:** Integrating **real-time inflow data** and **climate projections** can improve system resilience.
* **Model Utility:** Framework can assist in **operation planning**, **policy formulation**, and **inter-state water sharing decisions**.

