# Mycobacterium tuberculosis — Executable Model Survey

A companion to [`tb-nde-dosse.md`](./tb-nde-dosse.md). Catalogs runnable TB computational models (BioModels, Kirschner lab, IDM, GitHub, IMAG/MSM) and pairs each with NDE datasets that could supply parameters or validation. The driving question for every entry is: *can this be wrapped as a Docker-executable MISM registry resource and co-run with NDE data the way [`poc/vivarium/`](../poc/vivarium/) wraps GSE35940?*

Feasibility tags used below:
- **docker-ready** — code public, deps clear, containerizable in days
- **source-only** — code released but license-gated or build is nontrivial (often academic distribution)
- **paper-only-no-code** — model described in publication, no public artifact

## Coverage summary

| Scale | Models found | docker-ready | source-only | paper-only |
|---|---|---|---|---|
| Population | 2 | 1 | 0 | 1 |
| Organism / host | 3 | 0 | 3 | 0 |
| Tissue / granuloma | 5 | 0 | 3 | 2 |
| Immune-cellular | 2 | 1 | 0 | 1 |
| Molecular / metabolic | 1 | 1 | 0 | 0 |
| **Total** | **13** | **3** | **6** | **4** |

## Scale 1 — Population

Few open-source TB models at population scale; most surveillance work lives in WHO/CDC code, not as packaged models.

| Model | Repo / artifact | Formalism | License | Runtime | Paired NDE dataset(s) | Feasibility | Notes                                                                                                                                      |
|---|---|---|---|---|---|---|--------------------------------------------------------------------------------------------------------------------------------------------|
| **EMOD-TB** (IDM) | https://github.com/InstituteForDiseaseModeling/EMOD ; docs https://docs.idmod.org/projects/emod-tuberculosis/ | Individual-based stochastic compartmental (S→L→A→R) | MIT-style (IDM) | C++/Python, existing Docker pipelines | Project Tycho US TB 1890–2014 (calibration); Vivli treatment cohorts (intervention arms) | docker-ready |                                                                                                                                            |
| **HybridModelTB** (Kasereka) | https://github.com/sedjokas/HybridModelTB | Hybrid ABM + EBM meta-population, RK4-coupled | unspecified | GAMA Platform 1.8 (GAML) + R | Project Tycho counts (calibration target) | source-only | This model is interesting , from geminis analysis  this is a multiscale , hybrid system that has ABM + EBM (agent based, equation based )  |

## Scale 2 — Organism / host

Whole-host multiscale models from the Kirschner lab dominate this scale. None are on public GitHub — code is requested via the lab page or UM tech transfer.

| Model | Repo / artifact | Formalism | License | Runtime | Paired NDE dataset(s) | Feasibility |
|---|---|---|---|---|---|---|
| **HostSim** (Kirschner / Joslyn et al. 2022) | http://malthus.micro.med.umich.edu/lab/movies/HostSim/ ; J Theor Biol https://doi.org/10.1016/j.jtbi.2022.111007 | Multi-compartment ODE (lymph node + blood) coupled to granuloma sub-models, ode15s | academic | MATLAB R2020a | ImmPort SDY286 (cynomolgus NHP innate response — same NHP model used for HostSim calibration); SDY2484 humoral correlates IV-BCG | source-only |
| **MultiGran** (Wessler et al. 2020, PLOS Comp Bio) | http://malthus.micro.med.umich.edu/lab/movies/MultiGran/ ; https://doi.org/10.1371/journal.pcbi.1007280 | Hybrid ABM (per-granuloma) + ODE coupling, whole-lung | academic | MATLAB + bash for HPC | ImmPort SDY286 / SDY288 (NHP + mouse pulmonary, paired species) | source-only |
| **PK/PD-GranSim** (Pienaar/Cilfone/Linderman/Kirschner 2015–2017) | http://malthus.micro.med.umich.edu/GranSim/ ; BMC Syst Biol https://doi.org/10.1186/s12918-015-0221-8 | GranSim ABM + plasma PK ODEs + tissue diffusion PDE for INH/RIF/EMB/PZA | academic, UM-licensed | C++ on top of GranSim | Vivli Delamanid Phase 1–3 + TMC207 (PK/PD calibration); ImmPort SDY286 (granuloma immune readouts) | source-only |

## Scale 3 — Tissue / granuloma

Granuloma is the most-modeled TB scale. GranSim is the canonical artifact; everything else is either a variant or a paper without released code.

| Model | Repo / artifact | Formalism | License | Runtime | Paired NDE dataset(s) | Feasibility |
|---|---|---|---|---|---|---|
| **GranSim 2D / 3D** (Kirschner lab) | http://malthus.micro.med.umich.edu/GranSim/ ; http://malthus.micro.med.umich.edu/3D-GranSim/ ; IMAG entry https://www.imagwiki.nibib.nih.gov/resources/models-tools-databases/gransim ; UM tech-transfer https://available-inventions.umich.edu/product/gransim---a-computational-model-of-granuloma-simulation-2d--3d | Hybrid agent-based (cells + bacteria) with diffusing cytokine PDE field | UM proprietary, academic license required | C++ (CPU) / CUDA (3D, supercomputer) | ImmPort SDY286 / SDY288 (granuloma cell composition); GEO GSE238102 (biofilm-like cords); GEO GSE173774/173776 (spatial transcriptomics inflammation patterns) | source-only |
| **GranSim-CBM** (Cicchese et al. 2020) | published: Inf Immun https://doi.org/10.1128/iai.01438-15 ; built on GranSim | GranSim ABM + GSMN-TB FBA per intracellular bacterium | derived from GranSim license | C++ + COBRA Toolbox | GEO GSE271206 (TnSeq Atg5/Atg7 in IFN-γ macrophages — gene essentiality validation); GEO GSE281697 (transcriptomic UPR translation) | source-only |
| **ABM-PHYS** (multiscale ABM + Mtb metabolic ODE) | published only, see Cilfone et al.; Frontiers https://doi.org/10.3389/fcimb.2016.00006 | ABM coupled to ODE Mtb metabolic systems biology | n/a | n/a | GEO GSE281697 (mouse↔human UPR transcriptomic translation) | paper-only-no-code |
| **Feng 2023 PDE granuloma** | https://doi.org/10.1515/jncds-2023-0035 | Keller–Segel chemotaxis PDE | n/a | n/a | GEO GSE173774/173776 (spatial transcriptomic inflammation) | paper-only-no-code |
| **MultiGran** *(also listed at Scale 2 — granuloma is one of its scales)* | see above | hybrid | academic | MATLAB | ImmPort SDY286 / SDY288 | source-only |

## Scale 4 — Immune-cellular

Cell-population ODEs and cytokine networks. The Marino/Kirschner family is foundational but most code lives only in supplementary archives. The Palsson FIRM is the cleanest pre-packaged SBML.

| Model | Repo / artifact | Formalism | License | Runtime | Paired NDE dataset(s) | Feasibility |
|---|---|---|---|---|---|---|
| **Palsson 2013 — FIRM** | BioModels BIOMD0000000608 https://biomodels.org/BIOMD0000000608 ; BMC Syst Biol PMID 24074340 | Multi-compartment ODE (target organ + blood + lymphoid T/B); macrophages, T-cell lineages, B→plasma, IFN-γ/IL-4/IL-10/IL-12 | CC0 | SBML L3V1 — runnable in COPASI / libsbml / Tellurium | ImmPort SDY820 (human PBMC MTB signature) and SDY1190 (scRNA-seq MTB) for cytokine recalibration; Vivli MVA85A trials (vaccine response curves) | docker-ready |
| **Marino & Kirschner cytokine ODE family** (2004 lung+LN; 2010 macrophage rheostat; Fallahi-Sichani TNF) | Kirschner lab pubs page http://malthus.micro.med.umich.edu/lab/tb.html ; PNAS https://doi.org/10.1073/pnas.0904846106 | 11+ variable cytokine/cell ODE | academic (sup mat) | MATLAB | ImmPort SDY820 (PBMC bulk signature); SDY2483 (longitudinal MTB Ab) | paper-only-no-code |

## Scale 5 — Molecular / metabolic

| Model | Repo / artifact | Formalism | License | Runtime | Paired NDE dataset(s) | Feasibility |
|---|---|---|---|---|---|---|
| **Beste 2007 — GSMN-TB** | BioModels MODEL1507180021 https://biomodels.org/MODEL1507180021 ; Genome Biol PMID 17521419 | Genome-scale flux balance analysis (849 reactions, 739 metabolites, 726 genes) | CC0 | SBML L3V1 — runnable in cobrapy / COBRA Toolbox | GEO GSE271206 (TnSeq essentiality under IFN-γ — direct gene-knockout validation); GEO GSE277003 (TCA metabolism in MTB tolerance); GEO GSE281697 (mouse↔human translation) | docker-ready |

## Cross-scale model-to-dataset bundles worth executing

The point of MISM is multi-resource orchestration, not single-model runs. The five pairings below are the strongest candidates for a second POC after `poc/vivarium/` — each tests a *different* execution pattern than the influenza example.

1. **GSMN-TB ↔ GEO TnSeq (GSE271206) — flux essentiality validation.** Wrap the SBML in a cobrapy Docker image, register the TnSeq fitness CSV from GEO as the dataset input, run gene-by-gene single-deletion FBA, score predicted essentiality vs observed transposon depletion. *Pattern tested: SBML + tabular data → metric, no agent simulation.* Cleanest near-term docker-ready POC.

2. **FIRM (BIOMD0000000608) ↔ ImmPort SDY820 PBMC signature.** Re-fit IFN-γ / IL-12 / IL-10 trajectories in the FIRM ODE to the human MTB PBMC time-course, output recalibrated parameter set as a registry artifact. *Pattern tested: registered model produces a registered dataset (calibrated params), closing the model→data loop.*

3. **HostSim ↔ ImmPort SDY286 + Vivli Delamanid.** Use NHP cellular readouts to validate the granuloma sub-model, then drive the integrated PK/PD layer with Delamanid Phase 1–3 patient PK data. *Pattern tested: two NDE inputs of different types (immune-cell + clinical PK) feed one model.* Blocked by non-public source — would require Kirschner-lab partnership before it can be MISM-registered.

4. **GranSim-CBM ↔ GSMN-TB ↔ GSE281697.** Cross-scale chain: transcriptomic UPR data constrains GSMN-TB fluxes per timepoint, GSMN-TB feeds intracellular Mtb growth into GranSim-CBM, GranSim-CBM produces granuloma sterilization predictions. *Pattern tested: model output of resource A is required input of resource B — true MISM orchestration.* Also blocked by GranSim license, but the molecular layer alone (item 1) is a docker-ready stepping stone.

5. **EMOD-TB ↔ Project Tycho 1890–2014.** Calibrate transmission and progression parameters to the long US surveillance series, project under counterfactual interventions. *Pattern tested: population-scale registered run with a multi-decade time series as input — orthogonal to the within-host pattern in `poc/vivarium/`.*

## What's not here / gaps

- **No public PhysiCell TB model.** PhysiCell granuloma work exists in literature (Feng 2023 is PDE-only; spatial ABM TB papers reference custom code), but no entry in `MathCancer/PhysiCell` sample projects or `PhysiCell-Models/`. Building one is a credible MISM-funded contribution.
- **All Kirschner-lab models (GranSim, HostSim, MultiGran, PK/PD-GranSim) are license-gated.** Code is real and actively developed but lives behind UM tech transfer + lab agreement, not in a public Git repo. MISM execution requires a partnership channel before any of these can be registered.
- **No open vaccine-immunogenicity model.** ImmPort SDY2540 publishes a Markov-Field graphical model for IV-BCG, but no executable artifact. SDY1364 (MVA85A Treg/HMGB1) similarly. Vaccine bundle in the dossier has data but no model.
- **No actionable cross-scale glue.** Even where two models exist at adjacent scales (FBA + ABM, ABM + PK/PD), there's no published orchestrator that runs them as a chain with versioned intermediate artifacts. This is precisely the gap MISM is designed to fill — bundle 4 above is the demonstration target.
- **Granuloma single-cell spatial datasets are sparse in NDE itself**, so spatial granuloma models (Feng PDE, GranSim 3D) currently lack ideal NDE-resident validation data; supplement with ZENODO/SRA spatial transcriptomics deposits not indexed by NDE.
