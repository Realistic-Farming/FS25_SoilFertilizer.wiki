# FS25_SoilFertilizer Wiki

**Realistic Soil & Fertilizer** adds per-field nutrient management to Farming Simulator 25. Every field on the map tracks Nitrogen (N), Phosphorus (P), Potassium (K), Organic Matter (OM), and pH independently. Crops deplete nutrients at harvest; fertilizer, manure, and lime restore them. Rain leaches nutrients, seasons shift nitrogen, and neglected fields slowly recover on their own.

> [!WARNING]
> **Not compatible with Precision Farming (FS25_precisionFarming).** When Precision Farming is detected as active, this mod automatically disables itself at startup to prevent data corruption. Disable PF in the mod manager to use this mod instead. If PF is installed but disabled in the mod manager, this mod will run normally.

---

## Pages

| Page | What it covers |
|------|---------------|
| [[Installation]] | How to install and verify the mod |
| [[Getting Started]] | First steps - what to do in your first season |
| [[Soil Nutrients]] | How N, P, K, pH, and Organic Matter work |
| [[Fertilizer Types]] | Every fertilizer type and crop protection product |
| [[Field Health System]] | Weed, pest, and disease pressure - how they work and how to treat them |
| [[HUD Guide]] | Reading the live soil HUD overlay |
| [[Soil Report]] | The full farm soil report (PDA Farm Overview tab) |
| [[Settings]] | Every setting explained |
| [[Multiplayer and Dedicated Servers]] | How the mod works in multiplayer and on dedicated servers |
| [[Console Commands]] | Developer and admin console commands |
| [[Soil Compaction]] | How heavy equipment compacts soil and how to fix it |
| [[Multifruit Compatibility]] | Custom maps and non-base crops |
| [[Troubleshooting]] | Common problems and fixes |

---

## Quick facts

- **Current version:** 2.4.5.0
- **Multiplayer:** fully supported - server-authoritative settings, admin-only changes
- **Dedicated server:** fully supported - HUD and GUI are disabled server-side, simulation runs normally; minimap heatmap layer is client-only and automatically disabled on dedicated servers
- **Precision Farming:** NOT compatible - the mod auto-detects PF and disables itself when PF is active
- **Multifruit maps:** supported - unknown crops use a balanced fallback extraction rate
- **Field Health System:** weed, pest, and disease pressure tracked per field - apply herbicide, insecticide, or fungicide to reduce
- **Soil Compaction:** vehicles ≥ 8 t compact soil (0–100%), capped at 20% nutrient penalty; subsoiler reduces by 15% per pass - see [[Soil Compaction]]
- **Coverage Tracking:** sprayer tracks per-cell coverage; fully-treated notification requires ≥ 70% field coverage
- **PDA Soil Page:** open the in-game menu (**ESC**) and pick the **Soil & Fertilizer** tab for the Farm Overview and Treatment Plan tabs
- **Soil Map overlay:** press **ESC → Map** and use the sidebar to toggle and cycle overlay layers (11 layers: N, P, K, pH, OM, Urgency, Weed, Pest, Disease, Compaction, Yield)
- **Disease and chemistry:** crops catch named real-world diseases; **Scout** a field (Shift+K) to identify one, then pick from 23 fungicides
- **In-vehicle smart systems:** Smart Sensor, See & Spray, and Variable Rate panels for supported sprayers
- **Save compatibility:** soil data saved to `soilData.xml` in your savegame folder

---

## Issue tracker

Bugs and feature requests: [GitHub Issues](https://github.com/Realistic-Farming/FS25_SoilFertilizer/issues)
