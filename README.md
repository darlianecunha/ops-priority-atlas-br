# Atlas de Prioridade de OPS no Brasil

**Ranks Brazilian cargo berths by the at-berth CO₂ that onshore power supply (OPS) could avoid, using 2025 ANTAQ vessel calls and auxiliary-engine archetypes from the Fourth IMO GHG Study 2020**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![Live page](https://img.shields.io/badge/Live-ops--priority--atlas--br.vercel.app-2ea44f)](https://ops-priority-atlas-br.vercel.app)

The live page is in Portuguese. This README is in English.

## What this is

A static atlas and interactive concentration curve for Brazil. A ship at berth keeps its auxiliary engines running to generate electricity. OPS connects the ship to the port grid so those engines can be shut down. The page asks which berths to electrify first.

Live page: [ops-priority-atlas-br.vercel.app](https://ops-priority-atlas-br.vercel.app)

All results are embedded in `index.html` (object `D`). From that dataset:

| Item | Value in `D.summary` (year 2025) |
|---|---|
| Berths (`bercos`) | 375 |
| Port installations (`inst`) | 106 |
| Calls used (`escalas`) | 30,181 |
| Auxiliary-engine energy (`mwh`) | 755,854 MWh |
| Auxiliary-engine CO₂ (`aux`) | 458,977 t |
| At-berth CO₂ including items OPS does not replace (`atr`) | 1,254,894 t |
| Coverage (`cov`) | 95.9% of calls by identified ships |

The page headline and sliders are computed from the cumulative series `D.cum` (auxiliary-engine CO₂, berths in priority order):

- 27 berths (about 7% of 375) account for 25% of that CO₂
- 68 berths (about 18%) account for 50%
- 139 berths account for 75%

The default table lists the first 27 berths. A slider and presets (10, 25%, 50%, 75%, all) change the map, the curve and the highlighted rows. The page also states, as a rounded figure, that each MWh supplied from the grid avoids about 0.6 t of CO₂.

Cargo-type totals in `D.segmentos`:

| Segment | Calls | MWh | Aux. CO₂ (t) | At-berth CO₂ (t) |
|---|---:|---:|---:|---:|
| Liquid bulk (*Granel líquido*) | 7,960 | 255,900 | 155,390 | 640,148 |
| Container | 8,782 | 213,038 | 129,363 | 248,329 |
| Dry bulk (*Granel sólido*) | 10,194 | 151,405 | 91,938 | 253,559 |
| General cargo (*Carga geral*) | 3,245 | 135,511 | 82,287 | 112,858 |

OPS replaces auxiliary engines but not the boilers that heat cargo and drive pumps on tankers, so the share of at-berth CO₂ that OPS can avoid differs by cargo type (the page plots `aux / atr` by segment).

## Method

### Data

- Long-haul and cabotage cargo calls in 2025 from ANTAQ's *Estatístico Aquaviário*, with berth, time at berth, cargo type and IMO number ([ANTAQ panel](https://web3.antaq.gov.br/ea/sense/index.html)).
- Cleaning log in `D.summary.log`: 43,964 cargo long-haul and cabotage calls; 9,862 calls at an offshore support base excluded; 41 duplicate records removed; 2,576 without IMO and without DWT; 636 with invalid time at berth; 251 without a segment; 417 with DWT that could not be imputed; 30,181 calls used. DWT was imputed for 642 calls and segment for 869. The page text says the unused identified-ship calls are mainly an offshore support base, calls without a vessel identifier (mostly barges), the 41 duplicates, and calls without a valid time at berth.
- Ships that also operate in the EU: calls whose IMO number appears on the EU MRV 2025 list (EMSA, [THETIS-MRV](https://mrv.emsa.europa.eu/)). The page states that this does **not** mean the Brazilian call came from Europe, and that the European shore-power obligation applies to container and passenger ships; for tankers and bulk carriers, being on the EU MRV list does not mean the ship has an OPS socket. Each berth has an `eu` field: the percentage of that berth's calls (2025) whose ship's IMO number is on the "2025 Full ERs" sheet of the EU MRV publication (v95, 17,481 ships; the "Partial ERs" sheet, 1,494 ships, is not used). Calls are counted, not distinct ships, and every call used has an IMO number. Across all 30,181 calls the share is 46.9% (not shown on the page). Matching ships that appear on the partial sheet too would raise it to 47.8%.

### Calculation

- Auxiliary-engine power at berth by ship type and size class, from the archetypes in the [Fourth IMO GHG Study 2020](https://www.imo.org/en/ourwork/Environment/Pages/Fourth-IMO-Greenhouse-Gas-Study-2020.aspx).
- OPS-avoidable CO₂ = auxiliary-engine CO₂ (195 g/kWh × 3.114 t CO₂/t fuel) minus grid emissions for the same energy, at 0.0461 t CO₂/MWh, the 2025 annual average SIN factor published by MCTI ([gov.br/mcti, "Fator médio – Inventários corporativos"](https://www.gov.br/mcti/pt-br/acompanhe-o-mcti/sirene/dados-e-ferramentas/fatores-de-emissao)). The table uses `FE = 0.0461` and displays avoidable tonnes as `aux − mwh × FE` (rounded to the nearest 100 t).
- Validation stated on the page: at Porto do Itaqui, 2025 auxiliary-engine CO₂ at berth computed from the ANTAQ calls (988 calls) is 2.9% below the same calculation, with the same model, from the port authority's (EMAP) call records (991 calls): 17,150 t against 17,661 t (28,243 MWh against 29,085 MWh). The comparison tests the call base, not the model, and the percentage does not depend on the grid emission factor, because avoidable CO₂ is proportional to auxiliary-engine CO₂ in the model.

Berths are ranked by auxiliary-engine CO₂ (`aux`). Coordinates on the map are those of the installation, not of each berth.

## How to run

There is no build step and no separate data file: `index.html` is self-contained.

```bash
python3 -m http.server
```

Open `http://localhost:8000`. Deployment is a static Vercel project (`vercel.json` sets `cleanUrls`).

The scripts that built `D` from ANTAQ and MRV extracts are not in this repository (they were removed in earlier commits). TODO: say whether you will publish them, and where.

## Limitations

Taken from the page:

- Passenger and cruise ships are not in the cargo-call base.
- Coordinates are of the installation, not of each berth.
- Some berths record more than one ship alongside at the same time (a pier with two sides, or double-banking); in those cases the berth may correspond to more than one connection point (`multi` in the table).
- Estimates come from a model, not from on-board measurement. They are meant to prioritise feasibility studies, not to size the installation or estimate costs.

## How to cite

Metadata in [`CITATION.cff`](CITATION.cff).

Cunha, D. R. (2026). Atlas de Prioridade de OPS no Brasil: CO₂ dos motores auxiliares por berço, 2025. https://ops-priority-atlas-br.vercel.app

## Licence

Analysis and presentation © 2026 Darliane Ribeiro Cunha, [CC BY 4.0](LICENSE). The live page shows the same licence line. ANTAQ-derived call statistics remain subject to ANTAQ's open-data terms (the consolidated Brazil Port Data tables use ODbL). EMSA THETIS-MRV and the IMO study remain under their own terms.
