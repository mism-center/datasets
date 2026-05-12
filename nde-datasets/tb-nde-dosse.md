# Mycobacterium tuberculosis — NDE Data Dossier

A per-scale inventory of TB-related datasets discoverable through the NIAID Data Ecosystem, intended as input material for parameterizing and validating multiscale immune system models. Counts use structured `infectiousAgent` and `healthCondition` predicates rather than name keyword matching.

## Coverage summary

| Scale | NDE catalog(s) | TB datasets |
|---|---|---|
| Molecular / cellular | NCBI GEO | 1,255 |
| Immune-cellular | ImmPort | 27 |
| Immune-cellular | ImmuneSpace | 8 |
| Organism / clinical | Vivli | 10 |
| Population | Project Tycho | 3 |
| Misc / re-deposit | Zenodo | 3 (Tycho mirrors) |
| **Total (deduped)** | | **~1,300** |

## Scale 1 — Population

Project Tycho provides U.S. surveillance counts; very long historical span for TB makes this the strongest population-scale calibration source available.

| Dataset | URL |
|---|---|
| TB counts, USA, 1890–2014 (full series) | https://www.tycho.pitt.edu/dataset/US.56717001 |
| Active TB counts, USA, 1972–1974 | https://www.tycho.pitt.edu/dataset/US.427099000 |
| Leprosy counts, USA, 1924–1991 (mycobacterial control reference) | https://www.tycho.pitt.edu/dataset/US.81004002 |

## Scale 2 — Organism / Clinical

Vivli holds individual-patient-level data from Phase 1–3 trials of TB drugs and vaccines. Excellent for host-scale model calibration (PK/PD, treatment response, vaccine immunogenicity).

| Dataset | DOI |
|---|---|
| GeneXpert / X-ray / TST household contact assessment (cluster RCT) — 2025 | https://doi.org/10.25934/PR00011500 |
| Delamanid Phase 2, pediatric MDR-TB, 6-month — 2023 | https://doi.org/10.25934/PR00008981 |
| Delamanid Phase 1, pediatric MDR-TB, age de-escalation — 2023 | https://doi.org/10.25934/PR00008980 |
| Delamanid Phase 3, MDR-TB, 200mg/day, 6-month — 2022 | https://doi.org/10.25934/PR00008649 |
| MVA85A vaccine Phase 1, IM vs ID routes — 2022 | https://doi.org/10.25934/PR00008016 |
| MVA85A mucosal Phase 1 — 2020 | https://doi.org/10.25934/00005497 |
| TMC207 (bedaquiline) extended early bactericidal activity — 2020 | https://doi.org/10.25934/00005481 |
| TMC207 Phase 2 placebo-controlled MDR-TB — 2019 | https://doi.org/10.25934/00004732 |
| TMC207 Phase 2 open-label MDR-TB regimen — 2019 | https://doi.org/10.25934/00004777 |
| GSK 692342 TB vaccine safety/immunogenicity — 2018 | https://doi.org/10.25934/00002135 |

## Scale 3 — Immune-cellular

ImmPort holds NIAID-funded immunology studies, ImmuneSpace adds cross-study harmonized analyses. Together: 35 unique TB-tagged studies. Highlights below; full set retrievable via the same query.

### ImmPort (selected)

| Study | URL | Relevance |
|---|---|---|
| Comparable non-canonical T cell responses associated with protection from TB (mice + humans) — SDY2820 | https://immport.org/shared/study/SDY2820 | Cross-species comparative T cell |
| Humoral correlates of protection: IV-BCG in rhesus macaques — SDY2484 | https://immport.org/shared/study/SDY2484 | NHP IV-BCG immunology |
| Multi-modal data integration / Markov Field graphical networks: IV-BCG protection — SDY2540 | https://immport.org/shared/study/SDY2540 | **Modeling study + data** |
| MR1-restricted clonotypes & resistance to MTB — SDY2621 | https://immport.org/shared/study/SDY2621 | Innate-like T cell |
| MTB-specific antibodies detect progression to active TB (South African adolescents) — SDY2483 | https://immport.org/shared/study/SDY2483 | Longitudinal biomarker |
| Modeling Pulmonary Immunity: F. tularensis / MTB / Influenza A in cynomolgus macaques — SDY286 | https://immport.org/shared/study/SDY286 | NHP innate response |
| Modeling Pulmonary Immunity: same pathogens in mice — SDY288 | https://immport.org/shared/study/SDY288 | Murine counterpart |
| Antibody-Fab and -Fc features promote MTB restriction — SDY2977 | https://immport.org/shared/study/SDY2977 | Antibody effector function |
| Human immune signature of MTB infection — SDY820 | https://immport.org/shared/study/SDY820 | Bulk PBMC signature |
| Single-cell RNA-Seq, MTB and DENV immune responses — SDY1190 | https://immport.org/shared/study/SDY1190 | scRNA-seq |
| CD4+ T cell phenotypes and bacterial control in "resisters" — SDY2277 | https://immport.org/shared/study/SDY2277 | Resister phenotype |
| BAL immune cells, Ugandan adults: resist vs latent MTB — SDY2268 | https://immport.org/shared/study/SDY2268 | Tissue-compartment immune |
| Aerosol vs intradermal MVA85A boost regimens — SDY1446 | https://immport.org/shared/study/SDY1446 | Vaccine route comparison |
| Host determinants of protection in adolescents — SDY1381 | https://immport.org/shared/study/SDY1381 | Cohort study |

### ImmuneSpace (full)

| Study | URL |
|---|---|
| Transcriptomic analysis of CD4+ T cells, latent TB signatures — SDY1324 | https://immport.org/shared/study/SDY1324 |
| Roles for Treg / HMGB1 / TLR1-2-6 in MVA85A response — SDY1364 | https://immport.org/shared/study/SDY1364 |
| IFN-γ-independent immune markers of MTB exposure — SDY1385 | https://immport.org/shared/study/SDY1385 |
| HLA class II alleles and active TB risk (gene expression) — SDY2948 | https://immport.org/shared/study/SDY2948 |
| Human immune signature of MTB (PBMC) — SDY820 | https://immport.org/shared/study/SDY820 |
| scRNA-seq, MTB and DENV — SDY1190 | https://immport.org/shared/study/SDY1190 |
| Small Sample / Big Data: The Gambia — SDY1256 | https://immport.org/shared/study/SDY1256 |
| Small Sample / Big Data: Papua New Guinea newborn pilot — SDY1412 | https://immport.org/shared/study/SDY1412 |

## Scale 4 — Molecular / cellular

NCBI GEO has 1,255 TB-tagged studies — far too many to enumerate. Below are the most recent (Jan 2025 back to mid-2024). Pull policy: query the same SPARQL with date or sample-size filters when narrowing for specific model needs (e.g., infected macrophage transcriptomes, granuloma single-cell).

| Recent dataset | GEO ID |
|---|---|
| Phagosomal RNA sensing through TLR8 controls TB susceptibility — 2025-01-31 | GSE288494 |
| Antigen-specific CD4+ T cells promote glycolytic lung macrophages controlling MTB — 2025-01-22 | GSE287753 |
| Single-cell sequencing of hematogenous disseminated TB — 2025-01-17 | GSE287288 |
| **Systems-level computational translation: mouse↔human transcriptomics, UPR in MTB infection — 2024-11-12** | **GSE281697** |
| ESX-1 phase variants and MTB fitness under host/antibiotic pressure — 2024-11-06 | GSE281239 |
| TCA metabolism regulates DNA hypermethylation in LPS/MTB immune tolerance — 2024-09-12 | GSE277003 |
| Anti-TB polyherbal preparation NiuBeiXiaoHe transcriptomic mechanism — 2024-09-11 | GSE276937 |
| miR-30c-1-3p inhibits macrophage autophagy via ATG4B/ATG9B — 2024-09-02 | GSE276178 |
| Hepatic transcriptome of pulmonary TB infection — 2024-08-01 | GSE273691 |
| T cell–monocyte complexes during infection (single-cell, ATB) — 2024-07-24 | GSE273015–273018 |
| Type I IFN signaling without IRGM1 promotes MTB replication — 2024-07-03 | GSE271425 |
| TnSeq: Atg5/Atg7 effects on MTB transposon mutants in IFN-γ macrophages — 2024-07-01 | GSE271206 |

The bolded study (GSE281697) is the cleanest example of a TB transcriptomic dataset published as part of a *systems-level computational* analysis — i.e., the modeling and the data are paired.

## Modeling-flavored studies (description-based pass)

A second pass searching dataset descriptions (not just titles) for TB + modeling vocabulary returned the following genuine modeling-related entries (GEO results filtered to remove `Yersinia pseudotuberculosis` false positives, which are a separate organism):

| Source | Study | URL |
|---|---|---|
| ImmPort | Markov Field graphical network model: IV-BCG protection (SDY2540) | https://immport.org/shared/study/SDY2540 |
| NCBI GEO | Systems-level computational translation, MTB UPR (GSE281697) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE281697 |
| NCBI GEO | Transcriptome / translatome of MTB-infected human DC, GSK-3β switch (GSE163531) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE163531 |
| NCBI GEO | Multi-resolution deconvolution of spatial transcriptomics, inflammation patterns (GSE173774, GSE173776) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE173774 |
| NCBI GEO | Mechanopathology of biofilm-like MTB cords (GSE238102) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE238102 |
| NCBI GEO | MAC pulmonary disease radiologic phenotypes — comparative transcriptomics (GSE270278) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE270278 |

These are the studies most likely to come bundled with computational models (or model-aligned analytical frameworks) in their associated publications.

## Cross-scale data triples worth assembling

For a multiscale platform, the most valuable bundles are sets of datasets that span scales for the *same biological context*. Suggested starting bundles:

- **IV-BCG protection in NHP.** ImmPort SDY2484 (humoral correlates) + SDY2540 (Markov Field model) + SDY286 (cynomolgus innate response). All three are paired NHP studies with model-relevant readouts.
- **MTB resister phenotype.** ImmPort SDY2277 (CD4+ phenotypes in resisters) + SDY2268 (BAL immune cells, resist vs latent) + recent GEO scRNA-seq studies on infected macrophages. Useful for host-heterogeneity calibration.
- **MVA85A vaccine.** Vivli MVA85A Phase 1 (IM/ID and mucosal) + ImmPort SDY1364 + SDY1446 — full host-to-immune-cell stack on one vaccine candidate.
- **Drug PK/PD bundle.** Vivli Delamanid Phase 1–3 + TMC207 trials. For organism-scale drug-treatment modeling, this is a near-complete dataset for two front-line MDR-TB drugs.

## What's not here

- No executable model artifacts (SBML, PhysiCell XML, code repos). Source those from BioModels, PhysiCell, GitHub, IMAG/MSM Consortium.
- No granuloma-specific spatial datasets indexed under TB (GranSim and related models are documented in publications, not indexed in NDE).
- Population-scale TB data is U.S.-only (Project Tycho); WHO global TB surveillance is not in NDE.
- ImmPort/ImmuneSpace TB studies skew adult and Northern-hemisphere; pediatric and high-burden-region cohorts are sparse.
