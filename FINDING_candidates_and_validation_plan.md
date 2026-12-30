# Searching for a novel, testable finding: what survived, what did not, and how to validate it

## 1. Short answer
After a phylogeny-aware convergence scan of all four serotypes and many artefact checks, two leads remain. Neither is proven; both are hypotheses for follow-up.

| | **A. DENV2 E360G** (envelope domain III) | **B. DENV2 NS3 G14E** (protease N-terminal tail) |
|---|---|---|
| Best for | protein modelling (resolved crystal structure) | demographic / evolutionary and non-structural tests |
| Carriers | 330 (3.7% of DENV2); all 330 truly encode Gly (codon-checked) | 630 (7.0% of DENV2); 630 of 644 truly Glu (2% multi-SNP codons) |
| Spread | 22 countries; genotypes II 289, III 29, V 11 | 27 countries; genotype III 527 of 1,940 (27%) vs genotype II 102 of 6,101 (1.7%); absent from I, IV, V, VI |
| Independent lineages | polymorphic in 3 lineages (2II_A.1.1.1 5/56, 2II_A.2.2 173/194, 2II_F.1.1 49/1,599) and also in 2III_D.1.1 (8/8), 2V_A.4 (7/12) | polymorphic in 9 lineages (e.g. 2II_F.1.1 75/1,599, 2III_C.1.1 50/749, 2III_C.2 20/41, 2III_D.2 12/101, 2III_B 10/17) plus near-fixed in 2III_D.1.2 (173/181) |
| Excess over mutation-bias model | 70 origins vs 17.8 expected (z = 5.3) | 92 origins vs 23.7 expected (z = 6.0) |
| Timing | 273 of 330 carriers sampled in the 2020s | 1993-2025; rising in North America (25% of DENV2 since 2015) |
| Structure | resolved (1OAN) | **not resolved** in crystal structures 2FOM (res. 1-17 missing) and 3U1I (res. 11-15 missing) |
Origin counts come from a crude distance-based tree and are **upper bounds**; the lineage counts are the more conservative evidence. Realistically E360G arose a handful of times (about 5-8 lineages), and G14E is mainly an old genotype III polymorphism with a few separate re-emergences in genotype II (e.g. the 2023-24 Central African Republic outbreak clone, India 2II_A, Saudi Arabia).

### Why each is intriguing
- **E360G:** a protein-changing, surface-exposed domain III change arising in separate Asian, Middle Eastern and American lineages, mostly since 2020. In East Asia 26% of DENV2 genomes sampled since 2015 carry it (mainly the Chinese clade 2II_A.2.2).
- **G14E:** at NS3 position 14 the four serotypes differ (DENV1 Glu, DENV2 Gly, DENV3 Gln, DENV4 Lys), so G14E moves DENV2 toward the residue DENV1 carries; it recurs across American, African and Middle Eastern lineages in a protein region that is rarely examined.

## 2. Structural findings so far (all computed here, no stability prediction)
- **E360 in DENV2 E (PDB 1OAN, 2.75 A, numbering identical to ours):** Glu360 is in domain III, relative solvent accessibility 0.49 (median of polymorphic E sites 0.28), backbone phi/psi (-161, 121) = extended strand, carboxylate has no polar partner within 4 A, neighbours Thr359/Lys361/Asp362/Ser363, net charge within 10 A = -1. Gly is compatible with this backbone, so a folding defect is unlikely; any effect is more likely on surface recognition (antibodies, receptor) or local flexibility. It is 14 A (CA-CA) from Lys305/307 and 97 A from the fusion loop (distances only, no functional claim).
- **Five robust convergent envelope sites** (DENV2 numbering 203, 338, 360, 384, 394) are all surface-exposed (rSASA 0.39-0.79) but do **not** cluster in space (mean pairwise distance 35.2 A vs 39.4 A random, p = 0.32; domain III only p = 0.99). `structure_1OAN_convergent_E_sites.csv`.
- **NS3 position 14:** unresolved in both crystal structures, so crystal-based modelling cannot test it; use ensemble modelling (section 4).

## 3. What did NOT survive (important)
1. **A "domain III hotspot" in DENV1 (S390C, W391C, K393Q/M/N):** five variants with 26-28 carriers each, all Brazilian genomes sampled 2021-2022, in a 15-nt stretch: a sequencing/batch artefact, discarded.
2. **DENV4 prM residues 2-4 (S2Y, S4C/T/R/I), DENV2 NS5 I637T, DENV1 K394R / NS5 K311R / Q195R:** carried by 36-90% of genomes in huge near-identical clades or equal to RefSeq-specific differences; origin counts inflated by tree resolution. Not used.
3. **Cross-serotype Tyr->His convergence (E132H in DENV1/DENV3, NS1 175H):** all 39 Tyr->His changes are T>C at the first codon position and many have 20-55 origins everywhere, so this is mutation bias, not selection. Residue 132 is Pro/Ile in DENV2/DENV4, not His.
4. **Earlier lead DENV3 E codon 124 (P124S/L):** not an excess-convergence outlier (z = 0.7 and 1.4) and its alleles are near-fixed within lineages (92-100%); the earlier "hotspot" was lineage structure. Withdrawn as a lead.
5. **DENV1 prM L138F (z = 7.0):** about half of its carriers have a second SNP in the codon that restores Leu (315 truly Phe, 297 Leu); downgraded.
6. **Envelope domain III as an enriched region:** domain III is the only domain enriched for excess convergence (OR 4.3, q = 0.006), but five of the ten hits are the artefact in (1) and the effect falls to non-significance without them; treat as suggestive only.
7. Cross-serotype matches: 7 homologous positions have excess convergence in two serotypes vs 2.4 expected by chance (p = 0.01); none in three; the clearest ones are the Tyr->His cases in (3).

## 4. Validation plan (not run here: no FoldX, Rosetta, AlphaFold or MD software on this system)
**A. DENV2 E360G**
1. Model E360G on DENV2 E structures (1OAN dimer; a cryo-EM virion structure for quaternary context) with FoldX / Rosetta cartesian_ddg; run APBS electrostatics on domain III; short MD (100 ns replicates, GROMACS is installed on this cluster) to compare local flexibility and surface charge.
2. Overlay on available domain III-Fab and receptor-binding structures to test whether residue 360 falls inside any epitope footprint; test binding of recombinant domain III (WT vs E360G) to a panel of anti-domain III antibodies and convalescent sera (ELISA/BLI).
3. Phenotype: reverse-genetics infectious clone (E360G in a 2II_A.2.2- or 2II_F.1.1-like backbone), growth kinetics in mammalian and mosquito cells, focus-reduction neutralisation with sera.
4. Evolution: build a proper time-scaled tree for DENV2 genotype II and test codon 360 with MEME/FUBAR; estimate the real number of independent origins and any growth advantage within 2II_A.2.2.
**B. DENV2 NS3 G14E**
1. Ensemble modelling of the NS2B-NS3 N-terminal tail (AlphaFold/ColabFold multimer plus MD) to test for transient contacts with NS2B or the protease core.
2. HLA-binding prediction (NetMHCpan) for NS3 1-30 peptides, WT vs G14E, across alleles typical of the Americas and Africa, to test for T-cell epitope change.
3. FRET protease assay and replicon assay, WT vs G14E.
4. Phylogenetic selection tests at NS3 codon 14 on a genotype III and a genotype II tree.
**Both:** re-check carrier genomes against raw reads; confirm the alleles in the original submitters' sequences.

## 5. Method summary (details in scripts 09-17)
1. **Tree and parsimony (09):** per serotype, average-linkage tree on pairwise SNP-set distances between all genomes; Fitch parsimony per variant (ref/alt, uncovered positions missing) = minimum independent changes ("origins").
2. **Mutation-bias model (11):** Poisson GLM (quasi-Poisson, overdispersion 5.4) of origins on log carriers (+ square), substitution class (12), codon position, serotype and effect; z = (observed - expected)/sqrt(phi x expected). Variants with z >= 2.5, >= 15 carriers and freq <= 0.5 are candidates.
3. **Robustness (13, 15):** >= 2 genotypes with >= 3 carriers each, >= 4 countries, no country-year > 50% of carriers; number of lineages (>= 15 genomes) in which the allele is polymorphic (3-97%, >= 3 carriers); codon-aware re-translation of carrier genomes.
4. **Cross-serotype (10):** proteins aligned to DENV2 (BLOSUM62, global), hits = z-percentile >= 0.9 and >= 15 origins, observed overlap vs 2,000 random draws.
5. **Structure (14, 17):** PDB 1OAN/2FOM/3U1I from RCSB; Shrake-Rupley solvent accessibility (relative to Tien et al. maxima), phi/psi, contacts, spatial-clustering permutation test (20,000 draws from all polymorphic E positions). Downloaded files were parsed in isolated mode in a separate folder.
6. The NS3 codon and lineage checks for G14E/E360G/L138F were run interactively with the same functions.

## 6. Files (`sea_sa_and_gene_analysis/`)
`homoplasy_DENV1-4.csv` (origins per variant), `homoplasy_excess_model_all_variants.csv.gz` (expected, z), `homoplasy_excess_candidates_with_robustness.csv` (71 candidates with all robustness columns),
`homoplasy_codon_level_all_serotypes.csv`, `homoplasy_cross_serotype_positions.csv`, `structure_1OAN_convergent_E_sites.csv`, `structure_1OAN_residue_table.csv`, `NS3_G14E_per_lineage_profile.csv`, `scripts/09-17`.
(The NS3 2FOM script, 16, failed because residue 14 is unresolved and is therefore not included.)

## 7. Limitations
Tree is a quick distance tree (not maximum likelihood), genotype for 4,705 isolates is imputed, origin counts are upper bounds, p-values are for ranking, sampling is strongly biased towards Brazil and Thailand/China/Vietnam, no raw-read or functional data, and no stability or binding energies were computed.
