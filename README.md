# AkanshaSinghal
# Cellulose Acetate Pickering Emulsions for Sustainable Agriculture

**Graduate Student Researcher — Dr. Saad Khan's Lab, NC State University**
*Department of Chemical & Biomolecular Engineering, 911 Partners Way, Raleigh, NC 27606*
*May 2025 – Present*

[![NC State](https://img.shields.io/badge/NC%20State-CBE-CC0000)](https://www.chbe.ncsu.edu/)
[![Published](https://img.shields.io/badge/Published-ACS%20Sustainable%20Chem%20Eng-blue)](https://pubs.acs.org/doi/10.1021/acssuschemeng.3c02428)
[![Status](https://img.shields.io/badge/Status-Active%20Research-green)]()

---

## What Are Pickering Emulsions?

A **Pickering emulsion** is an oil-in-water (or water-in-oil) emulsion stabilized by **solid nanoparticles** adsorbing at the oil–water interface — instead of conventional molecular surfactants (soap-like chemicals). Because solid particles adsorb **irreversibly** at the interface (adsorption energy >> kT), these emulsions are far more stable than their surfactant-stabilized counterparts and do not require continuous replenishment of surfactant molecules.

The concept dates to S.U. Pickering's 1907 paper, but the modern drive toward **bio-based, biodegradable stabilizers** has made cellulose nanoparticles a leading candidate. Conventional emulsifiers used in pesticide formulations — alkyl polyglucosides, ethoxylated fatty alcohols, synthetic polymers — persist in soil, disrupt soil microbial ecology, and leach into groundwater. Replacing them with **cellulose acetate (CA) nanoparticles** derived from renewable biomass offers a direct route to greener agricultural chemistry.

---

## Scientific Background

### Why Cellulose Acetate?

Cellulose is the most abundant natural polymer on Earth (~1.5 × 10¹² tonnes produced annually by plants). Cellulose **acetate** (CA) is produced by esterification of cellulose with acetic anhydride, partially substituting the hydroxyl groups (typical degree of substitution: 2.0–2.5). This acetylation:

- Reduces hydrophilicity, giving CA **intermediate wettability** — critical for sitting at the oil–water interface
- Improves solubility in common organic solvents (acetone), enabling **solvent displacement nanoparticle synthesis**
- Retains biodegradability under enzymatic (cellulase, esterase) and hydrolytic conditions
- Produces nanoparticles with **aggregated morphology** (~852 nm hydrodynamic diameter by DLS) that form 3D networks between droplets

This work builds directly on the 2023 ACS Sustainable Chemistry & Engineering publication from Khan Lab (Sohail et al., 2023) and the 2025 Advanced Functional Materials follow-up demonstrating PGPB viability extension.

### The Emulsion System

**Oil phase:** Various vegetable oils (soybean, canola) — food-grade, compatible with agricultural spraying equipment

**Aqueous phase:** Deionized water with dispersed CA nanoparticles (0.5–2.0 wt%)

**Stabilization mechanism:**
The CA nanoaggregates do not form a simple monolayer. Instead, they build **dense interfacial layers** and extend into the continuous phase as interconnected **3D networks**. This dual structure:
1. Creates a mechanical barrier resisting coalescence (interfacial layer)
2. Traps and immobilizes droplets in a gel-like network (bulk phase network)
3. Produces **non-Newtonian, shear-thinning** rheology with **double yielding** — two yield stresses corresponding to (i) breakup of the bulk network and (ii) desorption of particles from the droplet interface

### Double Yielding — What Does It Mean?

When you apply increasing shear stress to the emulsion:
- **First yield point (σ₁):** The 3D NP network between droplets breaks up → emulsion starts to flow
- **Second yield point (σ₂):** Droplet clusters themselves are disrupted → full flow achieved

This double-yielding behavior is **desirable for field application**: emulsions are gel-like at rest (prevents settling, improves shelf life), shear-thin through a spray nozzle (easy spraying), and reform the gel structure on leaf surfaces (prevents runoff).

---

## Agricultural Applications

### 1. Controlled Release of Abamectin (Pesticide)

**Abamectin** is a macrocyclic lactone insecticide/acaricide (molecular formula C₄₈H₇₂O₁₄/C₄₇H₇₀O₁₄) effective against mites, leaf miners, and nematodes. It is highly active at low concentrations but degrades rapidly under UV exposure and shows limited soil persistence.

Encapsulating abamectin in CA Pickering emulsions:
- **Protects active ingredient** from UV degradation and premature evaporation
- **Sustained release** through diffusion and CA nanoparticle erosion — demonstrated in release assays with sustained Abm release profiles
- Reduces the required application volume, lowering cost and environmental loading
- Compatible with existing spray equipment (shear-thinning ensures pumpability)

### 2. Preservation of *Pseudomonas simiae* (Plant Growth-Promoting Bacterium)

**The problem with non-sporulating PGPB:** Unlike *Bacillus* species (which form heat- and desiccation-resistant endospores), *Pseudomonas simiae* and *Azospirillum brasilense* are non-sporulating. They die rapidly in formulations due to:
- Nutrient depletion in liquid suspensions (PBS controls showed rapid decline)
- Desiccation in dry carriers
- Oxidative stress during storage

**Emulsion as a microenvironment:** CA Pickering emulsions provide:
- An oil-rich microenvironment that limits oxygen diffusion (reduces oxidative stress)
- Nutrient-laden continuous phase accessible to bacteria
- Physical barrier limiting direct contact with harsh external conditions

Results from the 2025 Advanced Functional Materials paper: PGPB incorporated in emulsions showed **significantly higher viability vs. PBS controls after 70 days of storage**. Transcriptomics analysis revealed upregulated genes associated with nitrogen metabolism and amino acid biosynthesis — indicating active nutrient utilization rather than dormancy.

---

## Methods

| Step | Technique | Equipment/Conditions |
|---|---|---|
| CA nanoparticle synthesis | Solvent displacement (nanoprecipitation) | 2 wt% CA in acetone; equal volume DI water added rapidly |
| Particle characterization | Dynamic Light Scattering (DLS) | Malvern Nano ZSP Zetasizer; Z-average size ~852 nm |
| Morphology | Scanning Electron Microscopy (SEM) | Multiple magnifications; aggregated nanoparticle networks |
| Emulsion preparation | High-shear homogenization | Various oil concentrations; CA NP 0.5–2.0 wt% |
| Droplet visualization | Optical & confocal microscopy | Fluorescent labeling of oil phase |
| Rheology — flow sweep | Rotational rheometry | Shear rate sweep; viscosity vs. shear rate; double yielding |
| Rheology — oscillatory | Oscillatory rheometry | G' and G'' vs. strain/frequency; gel character |
| Release assay | UV-Vis spectroscopy | Abamectin release kinetics into aqueous phase |
| Viability | Colony-forming unit counts / Live-dead staining | 0–70 day storage study |
| Transcriptomics | RNA sequencing | Differential gene expression: emulsion vs. PBS |

---

## Repository Structure

```
cellulose-acetate-pickering-emulsions/
├── README.md
├── data/
│   ├── raw/
│   │   ├── dls_particle_size.csv          # Hydrodynamic size, PDI, zeta potential
│   │   ├── flow_sweep_rheology.csv        # Shear rate vs. viscosity & stress
│   │   ├── oscillatory_rheology.csv       # G', G'' vs. strain/frequency
│   │   ├── release_profile_abamectin.csv  # Time vs. % Abm released
│   │   └── viability_pgpb.csv             # Day vs. CFU count (emulsion vs. PBS)
│   └── processed/
│       └── summary_stats.csv
├── analysis/
│   ├── 01_particle_characterization.ipynb    # DLS analysis, size distributions
│   ├── 02_rheology_analysis.ipynb            # Flow sweep, double yielding, G'/G''
│   ├── 03_release_kinetics.ipynb             # Higuchi, Korsmeyer-Peppas fitting
│   └── 04_viability_analysis.ipynb           # CFU survival curves, statistics
├── figures/
│   ├── flow_sweep.png
│   ├── double_yielding.png
│   ├── release_profile.png
│   └── viability_comparison.png
├── protocols/
│   ├── CA_nanoparticle_synthesis.md          # Step-by-step synthesis protocol
│   ├── emulsion_preparation.md
│   └── rheology_measurement_procedure.md
└── references/
    └── key_papers.md                         # Annotated bibliography
```

---

## Key Results

| Parameter | Result |
|---|---|
| CA NP hydrodynamic size (DLS) | ~852 ± 60 nm (nanoaggregates) |
| Minimum NP concentration for emulsification | 0.5 wt% |
| Rheological behavior | Non-Newtonian; shear-thinning |
| Yield stress behavior | Double yielding (two distinct σ_y) |
| Abamectin release | Sustained controlled release demonstrated |
| *P. simiae* viability at 70 days | Significantly higher vs. PBS control |
| Environmental profile | Fully biodegradable; no synthetic surfactants |

---

## References

1. Sohail, M.; Pirzada, T.; Guenther, R.; Barbieri, E.; Sit, T.; Menegatti, S.; Crook, N.; Opperman, C.H.; Khan, S.A. *Cellulose Acetate-Stabilized Pickering Emulsions: Preparation, Rheology, and Incorporation of Agricultural Active Ingredients.* **ACS Sustainable Chem. Eng.** 2023, 11, 42, 15178–15191. DOI: 10.1021/acssuschemeng.3c02428

2. Sohail, M. et al. *Pickering Emulsion for Enhanced Viability of Plant Growth Promoting Bacteria and Combined Delivery of Agrochemicals and Biologics.* **Advanced Functional Materials** 2025. DOI: 10.1002/adfm.202418272

3. Liu, Y. et al. *Pickering multiphase materials using plant-based cellulosic micro/nanoparticles.* **Aggregate** 2024. DOI: 10.1002/agt2.486

---

## Contact
**Akansha Singhal** | akanksha0598@gmail.com | [LinkedIn](https://www.linkedin.com/in/singhalakansha)
*Graduate Researcher, Khan Lab, NC State University — Department of Chemical & Biomolecular Engineering*
