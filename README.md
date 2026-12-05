# Structure-Based Drug Design Pipeline for EGFR (T790M/V948R)

An in silico workflow evaluating five candidate ligands against the epidermal growth factor receptor kinase domain (PDB: [8TO4](https://www.rcsb.org/structure/8TO4)). It covers drug-likeness screening, protein preparation, binding-site prediction, ADMET profiling and AlphaFold3 structure validation.

Completed as the capstone of **The Insilico Lab 3-Week Virtual Training in Computational Drug Discovery (CADD), Cohort 6** (November 2026).

---

## Project overview

| Item | Detail |
|---|---|
| Target | Epidermal growth factor receptor (EGFR), *Homo sapiens* (T790M/V948R mutant) |
| Structure | PDB 8TO4, Chain D used for analysis |
| Ligands | Emetine, artemether, azadirone, nimbolide, nicotinamide |
| Focus | Drug-likeness, binding-site druggability, ADMET liabilities, model validation |

### Ligands

| # | Compound | PubChem CID | Formula | MW (g/mol) |
|---|---|---|---|---|
| 1 | Emetine | 10219 | C29H40N2O4 | 480.64 |
| 2 | Artemether | 68911 | C16H26O5 | 298.37 |
| 3 | Azadirone | 10906239 | C28H36O4 | 436.58 |
| 4 | Nimbolide | 12313376 | C27H30O7 | 466.52 |
| 5 | Nicotinamide | 936 | C6H6N2O | 122.12 |

---

## Workflow

```
PDB 8TO4 ──► Protein preparation (UCSF Chimera) ──► Binding-site prediction (DoGSiteScorer)
                                         │
PubChem ligands ──► Drug-likeness (SwissADME) ──► ADMET profiling (ADMETlab 3.0)
                                         │
FASTA sequence ──► AlphaFold3 model ──► Structural alignment and RMSD (PyMOL)
```

1. **Ligand retrieval:** 3D conformers (SDF) downloaded from PubChem.
2. **Drug-likeness:** Lipinski, Ghose, Veber, Egan and Muegge filters, solubility, GI absorption, BBB permeation and CYP inhibition predicted with SwissADME.
3. **Protein preparation:** Chain D of 8TO4 isolated in UCSF Chimera, water and ligands removed, hydrogens and Gasteiger charges added (`8TO4_prepared.pdb`).
4. **Binding-site prediction:** Pockets predicted on Chain D with DoGSiteScorer.
5. **ADMET profiling:** Absorption, distribution, metabolism, excretion and toxicity endpoints predicted with ADMETlab 3.0.
6. **Structure validation:** AlphaFold3 model of the EGFR sequence aligned to the prepared experimental structure in PyMOL.

---

## Key results

### Drug-likeness (SwissADME)

| Compound | Lipinski violations | Consensus LogP | TPSA (Å²) | GI absorption | Notes |
|---|---|---|---|---|---|
| Emetine | 0 | 4.22 | 52.19 | High | P-gp substrate, 3 Ghose violations |
| Artemether | 0 | 2.73 | 46.15 | High | BBB permeant, CYP1A2 inhibitor |
| Azadirone | 1 (MLOGP 4.19 > 4.15) | 5.06 | 56.51 | High | Poor predicted solubility, still passes Ro5 |
| Nimbolide | 0 | 3.11 | 92.04 | High | P-gp substrate |
| Nicotinamide | 0 | 0.10 | 55.98 | High | Very soluble, fragment-sized |

Lipinski's rule allows one violation, so all five compounds pass. Azadirone is the only compound with a violation.

### Binding-site prediction (DoGSiteScorer, Chain D)

The top-ranked pocket (P_0) was the most druggable:

| Property | Value |
|---|---|
| Volume | 1,330 Å³ |
| Surface area | 1,924 Å² |
| Depth | 34.7 Å |
| Binding-site atoms | 304 |
| Simple score | 0.66 |
| Druggability score | 0.81 |

Eight pockets were detected in total. Pocket residue files are in `results/dogsitescorer/residues/`.

### ADMET highlights (ADMETlab 3.0)

| Compound | hERG | DILI | Human hepatotoxicity (H-HT) | PPB (%) | CYP3A4 inhibitor |
|---|---|---|---|---|---|
| Emetine | 0.733 | 0.112 | 0.662 | 71.0 | 0.055 |
| Artemether | 0.228 | 0.725 | 0.613 | 60.3 | 0.009 |
| Azadirone | 0.248 | 0.836 | 0.606 | 94.0 | 0.780 |
| Nimbolide | 0.210 | 0.845 | 0.674 | 93.1 | 0.973 |
| Nicotinamide | 0.168 | 0.607 | 0.518 | 4.7 | 0.018 |

Values are ADMETlab 3.0 prediction probabilities (0 to 1), where higher means greater likelihood of the endpoint.

- **Emetine** shows the highest hERG blocker probability, a cardiotoxicity flag.
- **Azadirone and nimbolide** show high predicted DILI risk, very high plasma protein binding, and likely CYP3A4 inhibition.
- **Nicotinamide** has the cleanest profile but is fragment-sized, so it is a poor drug-like candidate in its own right.

### AlphaFold3 validation

The AlphaFold3 model of the EGFR kinase sequence (328 residues, pTM = 0.9) aligned to the prepared 8TO4 structure with an **RMSD of 0.885 Å** in PyMOL, indicating close agreement with the experimental structure.

---

## Repository structure

```
.
├── README.md
├── data/
│   ├── protein/
│   │   ├── 8TO4.pdb                 # Original structure
│   │   ├── 8TO4_cif.gz              # mmCIF from RCSB
│   │   ├── 8TO4_prepared.pdb        # Chain D, prepared in Chimera
│   │   └── rcsb_pdb_8TO4.fasta      # EGFR sequence
│   └── ligands/                     # PubChem 3D conformers (SDF)
├── results/
│   ├── swissadme/                   # SwissADME output (CSV)
│   ├── admetlab3/                   # ADMETlab 3.0 output (CSV, XLSX)
│   └── dogsitescorer/               # Pocket descriptors, residues, grids
├── figures/                         # Screenshots of tool outputs
└── docs/
    └── Capstone_Report.docx         # Full written report
```

---

## Tools and resources

| Purpose | Tool |
|---|---|
| Ligand retrieval | PubChem |
| Structure retrieval | RCSB PDB |
| Drug-likeness | SwissADME |
| Protein preparation | UCSF Chimera |
| Pocket detection | DoGSiteScorer (ProteinsPlus) |
| ADMET prediction | ADMETlab 3.0 |
| Structure prediction | AlphaFold Server (AlphaFold3) |
| Alignment and visualisation | PyMOL |

---

## Limitations

- All results are computational predictions and have not been experimentally validated.
- No docking against 8TO4 was performed in this project, so binding affinities are not reported.
- ADMET values are model probabilities and should be treated as screening flags, not conclusions.

## Author

**Yusuf Munir Aliyu**
Programme: The Insilico Lab, 3-Week Virtual Training in CADD (Cohort 6)

## Acknowledgements

The Insilico Lab for the training programme, and the developers of the open web tools used in this project.
