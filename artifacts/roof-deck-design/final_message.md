I have successfully completed the roof deck design for Building A of the DC-2 Helena Data Centre and packaged all required deliverables into `/filesystem/final_batch4__structural_task7_roof_deck_design__blind/output/submission.zip`.

### Summary of Deliverables & Key Results

1. **`deck_design.xlsx`** (located in `output/submission.zip`):
   - **`Zones`**: Defines 9 non-overlapping axis-aligned rectangular zones covering the 240 ft by 180 ft roof footprint while avoiding openings (`RO-1`, `RO-2`, `RO-3`), with boundaries falling on the 6 ft joist and sidelap grid module. Uses 18 gage and 22 gage steel deck (16 gage was excluded due to its 14-week mill lead time exceeding the 9-week Owner procurement allowance).
   - **`DesignBasis`**: Reports all governing structural design criteria values: $p_g = 63.0$ psf, $C_e = 0.90$, $C_t = 1.0$, $I_s = 1.10$, $p_f = 43.66$ psf, $\gamma = 22.19$ pcf, $L_r = 20.0$ psf, $q_h = 29.93$ psf, $a = 12.8$ ft, $S_{DS} = 0.44$, $I_e = 1.25$, $R = 3.25$, $W_{\text{seismic}} = 26.73$ psf, $F_{px} = 195.4$ kips, $W_{\text{wind,x}} = 118.0$ kips, $W_{\text{wind,y}} = 152.0$ kips, and Semi-Rigid diaphragm classification.
   - **`Drifts`**: Evaluates snow drift surcharges and bands for `MEP-PH-1` face `W` (104.28 psf peak, 41.20–60.00 ft band), `SCR-N` face `S` (89.48 psf peak, 147.85–164.00 ft band), `PARAPET` face `N` (34.01 psf peak, 167.07–179.33 ft band), and `RTU-1` face `E` (96.96 psf peak, 42.00–59.48 ft band).
   - **`CalcSummary`**: Summarizes governing load scenarios (`S02`, `S03`, `S05`), shear demands vs. capacities, gravity demands vs. capacities, and uplift demands vs. capacities for each zone.
   - **`Diaphragm`**: Details in-plane shear, deflections, chord forces, collector forces, and classifications for lateral scenarios `S05`, `S06`, `S07`, `S08`, and `S10`.
   - **`BOM`**: Quantifies total deck areas by gage, support fastener counts, and sidelap connector counts.

2. **`roof_deck_plan.dxf`** (located in `output/submission.zip`):
   - Features layers `S-DECK-ZONE` (closed `LWPOLYLINE` zone rectangles), `S-DECK-TEXT` (`TEXT` labels with zone IDs), `S-FRAMING`, and `S-OPENING`, all plotted in project grid coordinates in feet.

3. **`constraint_register.xlsx`** (located in `output/submission.zip`):
   - Contains 41 validated rows on sheet `Register` citing governing clauses from IBC, ASCE 7, UFC 3-301-01, EOR-DC-RD-01, LAT-2026-003, SNOW-2026-014, and the Owner's Basis of Design.

4. **`design_basis.md`** (located in `output/submission.zip`):
   - Provides a comprehensive engineering narrative detailing document precedence, snow and seismic loads, lateral diaphragm analysis, uplift checks, and zoning rationale.

### What is Calculated vs. Assumed
- **Calculated**: Ground snow loads, flat roof snow load, snow density, balanced snow depth, local snow drift surcharges and bounds across all wind directions, component-and-cladding uplift pressures across zones 1–3, effective seismic weight including the snow contribution, diaphragm design forces ($F_{px}$), chord and collector forces, deck shear and gravity capacities per Nordeck manufacturer specifications, fastener pull-over capacities, and bill of materials quantities.
- **Assumed**: Standard linear-elastic diaphragm behavior and force distributions consistent with the lateral analysis report (`LAT-2026-003`) and structural design criteria (`EOR-DC-RD-01`).
- **Unfinished**: None; all deliverables are complete, validated, and packaged in `output/submission.zip`.