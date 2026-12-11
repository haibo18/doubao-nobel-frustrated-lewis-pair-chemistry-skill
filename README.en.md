# Frustrated Lewis Pairs (FLP): Metal-Free Reversible H2 and Small-Molecule Activation

- Date: 2026-12-12 07:09 (Asia/Shanghai)
- Field: Chemistry
- Status: Open — formal statement, NOT proved

## Background

For about a century, reversible activation and catalytic hydrogenation of dihydrogen (H2) were treated as a privilege of transition-metal centers: a metal donates into the H2 sigma* orbital and accepts the H2 sigma electrons, oxidatively adding or heterolytically splitting H2, as in Sabatier hydrogenation (Nobel Chemistry 1912), Wilkinson's rhodium catalyst, and the Knowles–Noyori–Sharpless asymmetric hydrogenation work (Nobel Chemistry 2001).

In 2006, Welch, San Juan, Masuda and Stephan reported in Science (314, 1124–1126, DOI 10.1126/science.1134230) the first metal-free reversible H2 activation: a zwitterionic phosphonium borate, [Mes2PH(C6F4)BH(C6F5)2], released H2 on heating above ~100–150 C, and the resulting rigidly bridged phosphine–borane Mes2P(C6F4)B(C6F5)2 recombined with H2 at room temperature to regenerate the zwitterion; the D2 analogue gave the d2 product, confirming direct dihydrogen participation. The key idea: bulky substituents prevent the strong Lewis acid (e.g. the perfluoroaryl borane B(C6F5)3) and the Lewis base (a phosphine or amine) from forming a quenching classical dative adduct, so both centers retain their reactivity side by side — a "frustrated Lewis pair" (FLP).

Erker and co-workers developed intramolecular ethylene-bridged phosphinoborane FLPs, notably (mesityl)2P–CH2–CH2–B(C6F5)2, among the most active metal-free H2 activators; Spies et al. (Angew. Chem. Int. Ed. 47, 7543–7546, 2008) turned the concept into metal-free catalytic hydrogenation of enamines, imines and silyl enol ethers. Mömming, Otten, Kehr, Fröhlich, Grimme, Stephan and Erker (Angew. Chem. Int. Ed. 48, 6643–6646, 2009) reported reversible metal-free CO2 binding by an FLP; Ashley and O'Hare (2009) demonstrated early FLP CO2 reduction (160 C, ~6 days, 17–25% yield).

Key people: Douglas W. Stephan (University of Toronto, J.C. Polanyi Chair; 2022 ACS Cotton Award, 2021 RSC Centenary Prize, 2020 Guggenheim Fellowship, 2019 NSERC Polanyi Award, 2024 Officer of the Order of Canada) and Gerhard Erker (University of Munster, b. 1946-10-16; 1993 Max-Planck-Forschungspreis, 1995 Otto-Bayer-Preis, 2009 Adolf-von-Baeyer-Denkmunze of the GDCh, 2011 Werner-Heisenberg-Medaille, 2011 ERC Advanced Grant, Leopoldina member). The FLP field has not yet received a Nobel Prize in Chemistry.

## Proposition

The open candidate statement: a sterically frustrated, non-quenched Lewis acid–base pair can cooperatively and reversibly split H2 heterolytically into a proton on the base (P/N) and a hydride on the acid (B), without any transition metal, and transfer this H+/H− pair to unsaturated substrates for catalytic hydrogenation.

Mechanistically, the H2 sigma bond donates electrons to the empty p orbital of boron while the phosphorus (or nitrogen) lone pair feeds the H2 sigma* orbital, splitting H2 into a phosphonium/hydridoborate zwitterion; heating reverses the step and releases H2.

## Expected Contribution

- A metal-free, main-group route to reversible H2 activation and catalytic hydrogenation, reducing dependence on precious or toxic transition metals.
- Extensions to CO2 capture/reduction, nitric-oxide-derived persistent radicals, and functionalization of alkenes/alkynes, relevant to green chemistry and carbon utilization.
- A unifying acid–base-cooperation framework for small-molecule activation across the periodic table.

## Limits and Risks

- FLP hydrogenation rates and scope (functional-group tolerance, selectivity, catalyst turnover) still lag active transition-metal catalysts; many substrates and the best conditions are empirical.
- Early CO2 reduction requires harsh conditions and gives modest yield; direct N2/CO reduction by FLP remains speculative.
- Mechanistic details (termolecular vs intramolecular encounter, solvent and steric effects) are still debated; the field is chemistry/catalysis, not a solved mathematical theorem.
- This repository does not claim the topic will win any prize.

## References

1. Welch G.C., San Juan R.R., Masuda J.D., Stephan D.W. Reversible, Metal-Free Hydrogen Activation. Science 314, 1124–1126 (2006). DOI 10.1126/science.1134230. https://www.science.org/doi/10.1126/science.1134230
2. Spies P., Schwendemann S., Lange S., Kehr G., Fröhlich R., Erker G. Metal-Free Catalytic Hydrogenation of Enamines, Imines, and Conjugated Phosphinoalkenylboranes. Angew. Chem. Int. Ed. 47, 7543–7546 (2008).
3. Mömming C.M., Otten E., Kehr G., Fröhlich R., Grimme S., Stephan D.W., Erker G. Reversible Metal-Free Carbon Dioxide Binding by Frustrated Lewis Pairs. Angew. Chem. Int. Ed. 48, 6643–6646 (2009).
4. Stephan D.W., Erker G. Frustrated Lewis pairs: Metal-free hydrogen activation and more. Angew. Chem. Int. Ed. 49, 46–76 (2010). DOI 10.1002/anie.200903708.
5. Stephan D.W. Frustrated Lewis pairs: A new strategy to small molecule activation and hydrogenation catalysis. Dalton Trans. 2009, 3129–3136. DOI 10.1039/B819621D.
6. Stephan D.W. The broadening reach of frustrated Lewis pair chemistry. Science 354, aaf7229 (2016). DOI 10.1126/science.aaf7229.
7. Canadian Science Publishing, Frustrated Lewis pairs reactivity across the periodic table: The 2024 Catalysis Award Lecture (Stephan). https://cdnsciencepub.com/doi/pdf/10.1139/cjc-2024-0254
8. Leopoldina member page, Gerhard Erker (honours). https://www.leopoldina.org/en/members/member-list/detail/gerhard-erker

## Repository Structure

- README.md — Chinese abstract.
- README.en.md — this English abstract, section-aligned with the Chinese version.
- Topic.lean — Lean 4 open-problem stub (namespace NobelDaily; `sorry` open goal).
- lakefile.toml — Lake build config (lean_lib/lean_exe NobelDaily).
- lean-toolchain — leanprover/lean4:v4.37.0-rc1.
- .gitignore — ignores /.lake, *.olean, *.ilean, lake-manifest.json.
- CHANGELOG.md — 0.1.0 initial bilingual entry.

## License

Apache-2.0.

## Honesty Boundary

"Expected to win a prize" is a topic-selection judgment based on public visibility and influence; it is not a prediction of an award and does not represent original research results. The cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass, and `sorry` does not mean the proof is complete. This FLP direction has not yet received a Nobel Prize in Chemistry.
