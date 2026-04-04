# Fertilizer Types

The mod recognizes all base-game fertilizer types plus 9 custom types. Each type has a different nutrient profile applied per 1,000 litres of product.

All custom fertilizer types (UAN-32, MAP, potash, etc.) are available for purchase as big bags (10,000 L each) at in-game shops when compatible equipment mods are installed.

---

## Base game types

| Fill type | N | P | K | pH | OM | Best use |
|-----------|---|---|---|----|----|----------|
| Liquid Fertilizer | 0.50 | 0.21 | 0.33 | — | — | General balanced top-dressing |
| Fertilizer (solid) | 0.67 | 0.33 | 0.25 | — | — | High N+P, pre-plant broadcast |
| Manure | 0.25 | 0.17 | 0.29 | — | +0.05 | Organic; builds OM over time |
| Slurry (Liquid Manure) | 0.33 | 0.17 | 0.42 | — | +0.03 | High K, liquid organic |
| Digestate | 0.42 | 0.18 | 0.46 | — | +0.04 | Biogas byproduct; high K |
| Lime | — | — | — | +0.4 | — | pH correction only |

---

## Nitrogen sources (custom)

| Fill type | N | P | K | Notes |
|-----------|---|---|---|-------|
| UAN-32 | 0.87 | 0 | 0 | 32-0-0 liquid; efficient high-N application |
| UAN-28 | 0.76 | 0 | 0 | 28-0-0 liquid; slightly lower concentration |
| Anhydrous Ammonia | 1.00 | 0 | 0 | 82-0-0; highest N per litre |
| AMS | 0.46 | 0 | 0 | 21-0-0-24S ammonium sulfate; dry |
| Urea | 0.95 | 0 | 0 | 46-0-0 dry granular |

---

## Phosphorus & potassium sources (custom)

| Fill type | N | P | K | Notes |
|-----------|---|---|---|-------|
| MAP | 0.30 | 1.41 | 0 | 11-52-0; highest P per litre |
| DAP | 0.49 | 1.26 | 0 | 18-46-0; high P with some N |
| Potash | 0 | 0 | 1.63 | 0-0-60 muriate of potash; K only |

---

## Starter fertilizer (custom)

| Fill type | N | P | K | Notes |
|-----------|---|---|---|-------|
| Starter | 0.27 | 0.68 | 0.18 | 10-34-0 equivalent; high-P in-furrow starter |

---

## Organic & slow-release (custom)

| Fill type | N | P | K | OM | Notes |
|-----------|---|---|---|-----|-------|
| Compost | 0.08 | 0.05 | 0.06 | +0.12 | Strong OM builder; low N |
| Biosolids | 0.28 | 0.22 | 0.08 | +0.07 | High N+P organic |
| Chicken Litter | 0.35 | 0.29 | 0.18 | +0.08 | Balanced organic; high N+P |
| Pelletized Manure | 0.65 | 0.45 | 0.55 | +0.08 | Concentrated balanced organic |

---

## pH adjustment (custom)

| Fill type | pH effect | Notes |
|-----------|-----------|-------|
| Lime (base game) | +0.4 | Strongest per-litre pH correction |
| Liquid Lime | +0.3 | Slightly weaker per volume than dry |
| Gypsum | +0.1 / +0.01 OM | Stabilizes pH, minor OM benefit |

---

## Overapplication burn risk

Applying nitrogen-rich fertilizer above 1.25× the base application rate risks burning the field:

| Rate | Effect |
|------|--------|
| > 1.25× | Probabilistic burn: −0.15 pH, −5 N |
| ≥ 1.50× | Guaranteed burn every application: −0.30 pH, −12 N |

Adjust the application rate using **SF Rate Up / Rate Down** key bindings while in a vehicle. The Auto-Rate Control feature automatically targets optimal nutrient levels and avoids burn risk.

---

## Crop protection products

Two products reduce field health pressure. They do not add nutrients.

| Fill type | Effect | Duration | Notes |
|-----------|--------|----------|-------|
| Insecticide | Reduces pest pressure by 25 pts | Suppresses regrowth for 10 days | Liquid; accepted by all sprayers |
| Fungicide | Reduces disease pressure by 20 pts | Suppresses regrowth for 12 days | Liquid; accepted by all sprayers |

Both are available at shops when compatible sprayer equipment is installed.

---

## Unknown / multifruit fill types

Fertilizer types not listed above are not recognized and will have no effect on soil. If you are using a custom equipment mod that adds new fill types, open a [GitHub issue](https://github.com/TheCodingDad-TisonK/FS25_SoilFertilizer/issues) and we can add a profile for it.
