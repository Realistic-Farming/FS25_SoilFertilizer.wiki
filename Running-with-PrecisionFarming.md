## PrecisionFarming + SoilFertilizer — Compatibility Guide

Running both mods at the same time is fully supported and common. This page explains exactly how they interact so you know what to expect.

---

### The short answer

**You do not need to fertilize twice.** One sprayer pass updates both mods simultaneously. They run independently — they track *different* things, not conflicting things.

---

### How they work together

When your sprayer runs across a field, both mods see the same game event:

- **PrecisionFarming** updates its soil fertility layer (the colored zones on the PF map)
- **SoilFertilizer** updates its own N/P/K/pH/OM values (shown in the HUD and soil report)

Neither mod reads from the other. They each observe the same action and respond independently.

---

### Will the values diverge over time?

Yes — and here is exactly why:

| | PrecisionFarming | SoilFertilizer |
|---|---|---|
| **Resolution** | Sub-field zones (variable-rate areas within one field) | One value per field ID (whole-field average) |
| **Starting values** | PF's own baseline | N=40, P=30, K=35, pH=6.0 — calibrated to "needs work" at game start |
| **Fertilizer model** | 0/1/2 application state (base game system) | Actual nutrient chemistry per type (N/P/K/pH/OM) |

This means: PF might show one zone of a field as low-N while SoilFertilizer shows the whole field as moderate-N. That is expected — they are measuring at different scales.

Over many seasons they stay **broadly aligned** because both respond to the same field events. They will not produce logical contradictions — you will never be told to add fertilizer by one mod while the other tells you the field is already burned.

---

### Practical workflow for running both

- Use the **PF map** to see *where* in a field needs attention (sub-zone precision)
- Use the **SoilFertilizer HUD** (live overlay) and **soil report (K key)** to see *what* nutrient to apply
- A single fertilizer pass that satisfies PF's demand will also raise SoilFertilizer's values — check the HUD to confirm N vs P vs K balance
- Lime applied for PF's lime recommendation also raises SoilFertilizer's pH — one pass, both mods updated

---

### Why the mods do not share data

SoilFertilizer does not read from PrecisionFarming's soil layer by design:

1. **Standalone viability** — both mods must work without the other installed
2. **API stability** — coupling to PF's internal data format would break on PF updates
3. **Different models** — PF's 0/1/2 fertility state and SoilFertilizer's 0–100 PPM scale are not the same unit and cannot be meaningfully merged without lossy conversion

---

### Summary

Running both is supported and common. They complement each other: PF gives you spatial precision, SoilFertilizer gives you nutrient chemistry depth. One fertilizer pass, two systems updated, no conflicts.

If you find a specific case where the two mods produce contradictory advice, open an issue with your log and we will look at it.

---

*See also: [issue #110](https://github.com/TheCodingDad-TisonK/FS25_SoilFertilizer/issues/110) — original discussion thread*
