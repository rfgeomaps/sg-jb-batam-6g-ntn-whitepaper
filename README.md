# Cross-Border 5G-Advanced, 6G FR3 & LEO NTN Capacity Planning Across Singapore, Johor Bahru & Batam (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25270117.svg)](https://doi.org/10.5281/zenodo.25270117)

**Technical White Paper & High-Resolution Geospatial Showcase**  
**Author:** Sithu Hein (RFGeoMaps & RFeX Research)  
**Permanent DOI:** [`10.5281/zenodo.25270117`](https://doi.org/10.5281/zenodo.25270117) *(All versions: [`10.5281/zenodo.25270116`](https://doi.org/10.5281/zenodo.25270116))*  
**Coordinate Frame:** `EPSG:32648` (WGS84 / UTM Zone 48N) · **Format:** Portrait A4 Two-Column Publication (9 Pages) · **License:** `CC BY 4.0`

> **Authoritative 9-Page Publication PDF (`4.15 MB`, Classic Black-and-White Portrait Two-Column Layout):**  
> Published permanently on **[Zenodo (`10.5281/zenodo.25270117`)](https://doi.org/10.5281/zenodo.25270117)** and attached to the **[`v1.0.0` GitHub Release](https://github.com/rfgeomaps/sg-jb-batam-6g-ntn-whitepaper/releases/tag/v1.0.0)** (`5G_6G_NTN_SEZ_CrossBorder_WhitePaper_2026.pdf`). This repository serves as the open **high-resolution figure (`10` plates) & summary-table (`8` CSVs) companion**.  
> **Companion 2026 White Paper (3D RF Ray-Tracing, Open-LiDAR Resolution Physics & GPU Scaling):**  
> [`rfgeomaps/3d-raytracing-frequency-resolution-whitepaper`](https://github.com/rfgeomaps/3d-raytracing-frequency-resolution-whitepaper) · DOI: [`10.5281/zenodo.25270246`](https://doi.org/10.5281/zenodo.25270246)

---

## Executive Summary

Mobile network operators (MNOs) in Singapore, Johor Bahru (Malaysia), and Batam (Indonesia) normally dimension radio capacity inside separate national borders, even though user traffic and coastal radio signals cross the Johor Strait and Singapore Strait every hour.

Using a unified **78.0 × 88.5 km 3D baseline** (`1,313,645` 3D buildings across `57` metric tiles) calibrated to official 2025/2026 public records (SingStat June 2025, ICA 2025 `244.9M` annual clearances / `589K` single-day land record, Changi Airport `69.98M` passengers, LTA `7.46M` daily transit rides), this practical white paper evaluates **five cross-border engineering study cases plus two weekend-evening appendices** and compares European Union corridor practices (`CEF Digital`, `5G-MOBIX`, `5GCroCo`, `CEPT ECC Rec (15)01`) with practical actions for ASEAN Special Economic Zones (**JS-SEZ** and **Nongsa SEZ**).

### Headline Quantitative Findings

| Engineering Metric | Verified Result | Operational Implication |
| :--- | :---: | :--- |
| **Unified 3D Physical Model** | `1,313,645` buildings (`57` tiles) | Full SG (`1.0 m`), Full Batam/Nongsa (`1.0 m`), Greater JB/Sedenak (`2.0 m`), `2,910` `Class 29` Data Centers |
| **Conserved Tri-Country Population** | `9,150,000` (`0.00%` drift) | Weekday (`SG 6.35M / JB 1.55M / BTM 1.25M`) ↔ Weekend (`SG 5.772M / JB 2.10M / BTM 1.278M`) |
| **Singapore 7-Scenario Peak Envelope** | `13,137,608` (`2.15×` base) | Covers S1–S5 domestic mobility, cross-border gateways, S6 beaches/BBQ parks, and S7 Sunday night ICA jam |
| **Mode-Aware Active RF Duty** | `0.10` moto → `0.88–0.95` bus/CIQ | Cuts highway PRB over-sizing by `33%–40%` while focusing indoor DAS where queues sit |
| **Mid-Strait Roaming Overlap Belt** | `898.8 km²` (`11` switches) | `Batam Centre ↔ Stulang Laut` crosses `25.1 km` of Singapore signal dominance (`ID → SG → MY` trap) |
| **LEO NTN Maritime Offload (`550 km`)** | `1,279 km²` (`4.2–6.6 ms` RTT) | Geofenced `3GPP Rel-19/20` Direct-to-Device + Ka-band ferry picocells over overlap & weak-signal sea |
| **6G FR3 (`7.125 GHz`) & ISAC Zones** | `230 km²` FR3 · `74.0 km²` ISAC | Retains `84.3%` of `3.5 GHz` outdoor cell radius with XL-MIMO; all-weather port & queue sensing |
| **AI-RAN Weekend Sleep & Guardrail** | `121 km²` sleep · `37.9 km²` guard | `34%–42%` weekend industrial RAN energy savings while keeping Woodlands/Tuas awake until `00:30` Mon |

---

## High-Resolution Figure Gallery (Click Any Plate to Zoom)

### Figure 01 — SIJORI AI Data Center, Power Grid & Water Infrastructure Context
![SIJORI AI Data Center, Power Grid & Water Infrastructure Context](figures/01_sijori_ai_dc_power_water_overlay.jpg)

*Tri-country regional overlay mapping 2,910 concrete-shielded data center structures (Class 29), substations, and water infrastructure across Singapore, Johor Bahru (JS-SEZ), and Batam (Nongsa SEZ).*

### Figure 02 — Master Tri-Country 3D Baseline (EPSG:32648 · 57 Metric Tiles)
![Master Tri-Country 3D Baseline (EPSG:32648 · 57 Metric Tiles)](figures/02_combined_sg_jb_batam_master_2026.jpg)

*Unified 3D digital baseline covering 1,313,645 buildings across full Singapore (1.0 m), full Batam and Nongsa (1.0 m), and Greater Johor Bahru and Sedenak (2.0 m).*

### Figure 03 — Singapore Building-Level 3D Population & Official Housing Typology
![Singapore Building-Level 3D Population & Official Housing Typology](figures/03_singapore_3d_pop_hdb_condo_landed_2026.jpg)

*Building-level distribution calibrated to SingStat June 2025 (6.11M) using 11,060 residential HDB blocks (1,163,441 matched flat units), 1,898 zero-pop multi-storey carparks, condominiums, landed estates, and EMA SolarNova rooftops.*

### Figure 04 — Native 1.0 m Building-Footprint Population & Vertical Floor Split
![Native 1.0 m Building-Footprint Population & Vertical Floor Split](figures/04_singapore_1m_pop_zoom_cbd_tampines_2026.jpg)

*High-resolution 1.0 m population views across Marina Bay CBD and Tampines showing zero leakage onto roads/water and vertical ground-floor vs. upper-floor demand separation (91.3% night users above ground floor).*

### Figure 05 — Singapore Public Transit (MRT & Bus Lanes) & Five-Scenario Mobility
![Singapore Public Transit (MRT & Bus Lanes) & Five-Scenario Mobility](figures/05_singapore_mrt_bus_5scenario_hotspots_2026.jpg)

*LTA 2024 ridership (7.46M rides/day) distributed across 899 elevated macro MRT segments, 279 underground IBS tunnel segments, 10,299 bus-lane arterials, Saturday 1:00 PM shift-out waves, and 14 Sunday cultural uplink hotspots (2.0x to 3.2x UL load).*

### Figure 06 — Cross-Border Land, Ferry & Air Gateways with Mode-Aware RF Duty
![Cross-Border Land, Ferry & Air Gateways with Mode-Aware RF Duty](figures/06_singapore_crossborder_gateways_roaming_2026.jpg)

*Ten Singapore gateways calibrated to ICA 2025 (244.9M clearances/yr; 589K peak land day) and Changi Airport 2025 (69.98M pax), separating low-duty moving motorbikes (0.10) from high-duty bus, CIQ, ferry, and airport queues (0.88 to 0.92).*

### Figure 07 — Tri-Country Synchronized Mobility (9.15M) & Maritime Sea-Roaming
![Tri-Country Synchronized Mobility (9.15M) & Maritime Sea-Roaming](figures/07_tricountry_sync_mobility_searoaming_2026.jpg)

*Unified 78.0 x 88.5 km coastal baseline (DTM > 0.35 m), 898.8 km2 mid-strait PLMN overlap belt, 10 ferry operator routes (including 11-switch ID->SG->MY routes), and Johor Bahru / Batam weekend indoor mall surges.*

### Figure 08 — 6G FR3 (7-15 GHz), 3GPP Rel-19/20 LEO NTN & AI-RAN Energy Sleep Map
![6G FR3 (7-15 GHz), 3GPP Rel-19/20 LEO NTN & AI-RAN Energy Sleep Map](figures/08_tricountry_6g_ntn_sez_roadmap_2026.jpg)

*Six-zone spatial deployment blueprint allocating 230 km2 of 6G FR3 cores, 549 km2 of 5G-A n78 metro macros, 54 km2 of ECC border TDD-sync belts, 1,279 km2 of LEO NTN maritime offload, 74 km2 of ISAC corridors, and weekend carrier sleep potential.*

### Figure 09 — Scenario S6: Weekend Evening (16:00-22:00) Beaches, BBQ Parks & Waterfronts
![Scenario S6: Weekend Evening (16:00-22:00) Beaches, BBQ Parks & Waterfronts](figures/09_tricountry_s6_beaches_bbq_parks_2026.jpg)

*Shape-true outdoor crowd modeling strictly inside 1,701 official Singapore URA Park, Beach, and Sports polygons (45.81 km2, zero ocean leakage) plus 16 Johor Bahru and Batam coastal leisure hubs.*

### Figure 10 — Scenario S7: Sunday 17:00-00:00 JB->SG ICA Return Jam & Sleep Guardrail
![Scenario S7: Sunday 17:00-00:00 JB->SG ICA Return Jam & Sleep Guardrail](figures/10_singapore_s7_sunday_night_ica_return_2026.jpg)

*Stationary-jam mode-duty shift (Car 0.85, Stopped Moto 0.65, Bus/CIQ 0.95) peaking at 229K RF-active users (151.2K at ICA) and mapping the 37.9 km2 midnight AI-RAN sleep-deferral guardrail (awake until 00:30 AM Monday).*


---

## Open Aggregated Summary Tables (`data/summary_tables/`)

Lightweight CSV tables supporting the charts and tables in the white paper are included for engineering review and peer validation:

| File | Size |
| :--- | :---: |
| [`Singapore_332_Subzone_Population_Housing_Solar_2026.csv`](data/summary_tables/Singapore_332_Subzone_Population_Housing_Solar_2026.csv) | `25.4 KB` |
| [`Singapore_Top_5G_Temporal_Hotspots_2026.csv`](data/summary_tables/Singapore_Top_5G_Temporal_Hotspots_2026.csv) | `3.4 KB` |
| [`Singapore_CrossBorder_Gateways_RF_Table_2026.csv`](data/summary_tables/Singapore_CrossBorder_Gateways_RF_Table_2026.csv) | `2.5 KB` |
| [`Singapore_S7_Sunday_1700_0000_Hourly_ICA_Ramp_2026.csv`](data/summary_tables/Singapore_S7_Sunday_1700_0000_Hourly_ICA_Ramp_2026.csv) | `1.0 KB` |
| [`TriCountry_Ferry_Routes_SeaRoaming_Profiles_2026.csv`](data/summary_tables/TriCountry_Ferry_Routes_SeaRoaming_Profiles_2026.csv) | `1.6 KB` |
| [`TriCountry_JB_Batam_Indoor_Weekend_Hotspots_2026.csv`](data/summary_tables/TriCountry_JB_Batam_Indoor_Weekend_Hotspots_2026.csv) | `4.1 KB` |
| [`TriCountry_6G_NTN_StudyCase_KPI_Matrix_2026.csv`](data/summary_tables/TriCountry_6G_NTN_StudyCase_KPI_Matrix_2026.csv) | `2.3 KB` |
| [`TriCountry_S6_Beaches_BBQ_Parks_RF_Table_2026.csv`](data/summary_tables/TriCountry_S6_Beaches_BBQ_Parks_RF_Table_2026.csv) | `4.0 KB` |

*Note: Full commercial `1.0 m / 2.0 m` 3D GeoTIFF rasters (`DTM`, `DSM`, `BuildingHeight`, `Clutter`, `Population`), building GeoPackages, and native RF planner bundles (`Atoll`, `Planet`, `HTZ`, `Huawei U-Net`, `RFeX Planning`, `Sionna RT`) are licensed separately via **[rfgeomaps.com](https://rfgeomaps.com)** and **[rfex.one](https://rfex.one)**.*

---

## How to Cite

Click GitHub's **"Cite this repository"** button (powered by [`CITATION.cff`](CITATION.cff)) or copy the BibTeX entry from [`whitepaper/RFGeoMaps_6G_NTN_SEZ_2026.bib`](whitepaper/RFGeoMaps_6G_NTN_SEZ_2026.bib):

```bibtex
@misc{hein2026crossborder6gntn,
  author       = {Sithu Hein},
  title        = {{Cross-Border 5G-Advanced, 6G FR3 \& LEO NTN Capacity Planning Across Singapore, Johor Bahru \& Batam: Spatial-Temporal Mobility, Maritime Sea-Roaming \& SEZ Case Studies}},
  howpublished = {Zenodo Technical White Paper \& Open Showcase Repository},
  month        = dec,
  year         = {2026},
  doi          = {10.5281/zenodo.25270117},
  url          = {https://doi.org/10.5281/zenodo.25270117},
  note         = {RFGeoMaps \& RFeX Research; Coordinate Frame EPSG:32648; Companion repo: https://github.com/rfgeomaps/sg-jb-batam-6g-ntn-whitepaper}
}
```

---

## Data Credits & Editorial Transparency

- Full open-data licensing attributions (`Singapore Open Data Licence v1.0`, `Overture Maps CDLA-Permissive-2.0 / ODbL`, `Copernicus`, `Google GEM-15 v1 CC BY 4.0`, and `3GPP / ITU-R / CEPT` standards) are listed in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) and Page 9 of the PDF.
- **AI-Assisted Workflow & Study Scope Disclosure:** This technical white paper is shared openly as a practical engineering reference and lesson-learning study. In the spirit of IEEE Publication Services and Products Board (PSPB) transparency guidelines, it was prepared with direct help from AI coding and writing assistants, primarily **Google Antigravity (Gemini)**, alongside **Anthropic Claude**, **OpenAI Codex**, and **MCP plugins driving headless CLI and GUI workflows**. The author directed the engineering objectives, provided domain inputs, defined required test outputs, and reviewed the results, while the AI assistants handled headless tool orchestration, Python automation, report preparation, and English writing. Because parts of this study combine public datasets with engineering assumptions and forward-looking forecasts (such as 6G FR3, NTN, and future SEZ traffic), readers and network operators should treat all findings as reference lessons and validate parameters against their own field measurements and design standards.
- **Collaboration & Trials:** Contact via **rfgeomaps.com** for MNO field validation, GSMA APAC briefings, or joint university studies (SUTD / NTU / UTM).
