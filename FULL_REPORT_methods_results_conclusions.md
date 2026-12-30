# Genome-wide SNP associations and convergent evolution in dengue virus serotypes 1-4
### Methods, results and conclusions (consolidated report)

All tables and scripts referred to are in `/lustre/jnarayan/mukul/DENGUE/results/` (top level = global analysis; `sea_sa_and_gene_analysis/` = South/Southeast Asia, gene-level and convergence analyses; scripts in the `scripts/` folders).
Earlier, shorter documents (`README.md`, `METHODS.md`, `ANALYSIS_REPORT_gene_inference_SEA_SouthAsia.md`, `NOVEL_FINDING_candidates_and_validation_plan.md`) are superseded by this report where they differ; corrections are listed in section 5.

---

## Abstract
We called single-nucleotide variants (SNVs) from pairwise alignments of 26,285 dengue virus (DENV) genomes against one RefSeq genome per serotype, annotated them, and tested which well-supported variants are associated with country, macro-region and collection year, adjusting for viral genotype. We then focused on South and Southeast Asia, collapsed linked variants into haplotype blocks, added clonality and codon-aware checks, and analysed gene-level patterns. Finally we searched for convergent evolution with a phylogeny-aware scan that models mutation bias, applying artefact filters and structure-based checks. Main results: (i) most apparent geographic associations are lineage markers; 83% of supported South/Southeast Asian variants sit in about 117 haplotype blocks; (ii) 89 protein-changing candidates remain after independence and codon checks; (iii) associated and recurrent variants are strongly depleted of amino-acid-changing mutations in every gene (purifying selection), with envelope (E) and prM the most constrained; (iv) two hypothesis-grade convergent candidates remain: DENV2 E360G (envelope domain III) and DENV2 NS3 G14E. Several early leads, including all stop-gained calls, were shown to be artefacts and are documented. No functional or read-level validation has been done.

---

## 1. Data

| Input | Description |
|---|---|
| `denv1_all.paf`, `denv2_all.paf`, `denv3_all.paf`, `denv4_full_dataset.paf` | one primary alignment per isolate (minimap2, `cs:Z` tags) to NC_001477.1 (DENV1), NC_001474.2 (DENV2), NC_001475.2 (DENV3), NC_002640.1 (DENV4); 10,112 / 9,034 / 5,322 / 1,817 rows |
| `data/reference/*.gb` | RefSeq GenBank files (CDS and mature-peptide coordinates) |
| `data/processed/final_integrated_dengue_dataset_analysis_ready.csv` | harmonised metadata (country, year, genotype, lineage, host); NCBI and GISAID records |
| RCSB PDB 1OAN, 2FOM, 3U1I, 1UZG | DENV2 E dimer, DENV2 NS2B/NS3 protease, DENV3 NS2B/NS3 protease, DENV3 E ectodomain (downloaded; only the first three were analysed) |

PAF checks: one primary row per isolate, MAPQ 60 for all rows, divergence <= 0.19, all `+` strand except one DENV3 row. Two isolate names are duplicated in the DENV2 PAF (JQ922552.1 and one GISAID record); they are de-duplicated from step 3 onward, leaving 26,283 unique isolates (DENV2 = 9,032). The first global analysis (section 2.4) counted these two twice (negligible effect).

Metadata completeness: country 99.7%, year 99.3%, genotype 87.1%, lineage 80.8% (116 countries). Brazil supplies about one third of all isolates (8,517), followed by Thailand 1,973, Vietnam 1,818, China 1,747, USA 1,202.

---

## 2. Methods

### 2.1 SNV calling (`scripts/01_call_snps.py`)
Each `cs:Z` string was walked from the target start. `:N` advances the reference by N matches; `*xy` is a substitution (reference base x, query base y) at the next reference position; `-seq` is a deletion; `+seq` is an insertion. Substitutions with `n`/non-ACGT query bases were treated as missing, not as SNVs. Indels were counted but not analysed. Output: 18,562,419 SNV calls.

### 2.2 Variant aggregation, coverage and annotation (`02_annotate.py`)
- Calls were collapsed to distinct variants (serotype, position, ref, alt): 40,322. Carrier count = isolates carrying the variant.
- **Coverage** at each position = number of isolates whose alignment spans it (difference array); frequency = carriers / coverage, so truncated sequences are not counted as reference.
- **Genes** were taken from GenBank mature peptides (C, prM, E, NS1, NS2A, NS2B, NS3, NS4A, 2K, NS4B, NS5); UTRs = non-coding. **Codon effects**: the reference codon was mutated and translated (Biopython): synonymous, missense or stop-gained. Amino-acid numbers are within each mature protein. The reference base matched at all 40,322 positions (0 mismatches).
- Approximate sub-regions (labels only): E fusion loop 98-109, E domain III 295-400 (later structure work uses 296-394), NS3 protease 1-180 and helicase >180, NS5 methyltransferase 1-265 and polymerase >265.
- **Known limitation:** each SNV was annotated independently. If a second SNV falls in the same codon the net amino-acid change can differ (section 5).

### 2.3 Metadata join and macro-regions (`03_metadata.py`)
NCBI isolates were matched by accession (`FASTA_Accession`, then version-stripped `Accession_x`); GISAID isolates via the embedded `EPI_ISL` token (7,830/7,830 DENV1 tokens matched) with country/year parsed from the isolate name as fallback. Countries were manually grouped into Latin America & Caribbean (12,732 isolates), Southeast Asia (6,227), East Asia (1,816), Africa (1,568, includes Réunion), North America (1,202), South Asia (1,180), Middle East (1,067), Oceania (290), Europe (122), Other/Unknown (81).

### 2.4 Global association analysis (`04_enrich.py`, `05b_cmh_genotype.py`, `06_final.py`)
- **Well-supported variants:** >= 10 carriers, >= 10 non-carriers, frequency <= 98% (removes sites where the reference differs from the modern consensus), >= 25 nt from either genome end: 18,771 variants.
- **First attempt, Fisher/hypergeometric tests** per variant and stratum (country, region, year; >= 5 carriers in stratum, >= 20 isolates): about 60% of tests significant, top hits all lineage markers (e.g. DENV1 lineage 1V_E.1 in Latin America). Not used for results.
- **Final test, genotype-stratified Cochran-Mantel-Haenszel (CMH):** strata = genotype (roman numerals I-VII from the metadata, else the lineage prefix; unlabeled isolates excluded in this first analysis, 21,462 retained). For variant v and stratum s, within each genotype g: a_g carriers in s, N_g isolates in s, K_g carriers overall, M_g isolates overall; E_g = K_g N_g / M_g, V_g = K_g N_g (M_g-K_g)(M_g-N_g) / (M_g^2 (M_g-1)); chi-square (1 df) = (sum(a_g - E_g))^2 / sum V_g, one-sided (p = 1 if observed <= expected); Mantel-Haenszel odds ratio. Benjamini-Hochberg FDR per axis. 326,188 tests.
- **Filters:** q < 1e-6, MH OR >= 10, >= 8 carriers in stratum, >= 20% of stratum isolates carry it, >= 50% of the variant's carriers inside the stratum, >= 10 carriers overall. 5,390 associations; rows with identical (serotype, axis, stratum, a, K) collapsed to 4,915 blocks.
- **Score** = min(-log10 q, 50) x specificity x frequency-in-stratum x log10(a+1); impact class reported but not used for ranking (as requested).

### 2.5 Genotype imputation (`07_sea_sa.py`, `07v_validate_imputation.py`)
Sparse isolate x SNV matrix of all calls (including private SNVs); distance = |A| + |B| - 2|A and B|. Isolates lacking a usable genotype (after metadata, then lineage prefix) were assigned the majority genotype of their 5 nearest labelled genomes if the nearest was <= 250 SNVs away and >= 4 of 5 neighbours agreed: 4,705 assigned, 117 left unassigned. Hold-out test (10% of labelled genomes hidden): 99-100% assigned, 100% correct. Final genotype sources: metadata 21,444; lineage prefix 17; imputed 4,705; none 117 (`isolate_metadata_with_imputed_genotype.csv.gz`).

### 2.6 South/Southeast Asia analysis (`07_sea_sa.py`, `08_genes_recurrence.py`, `08b_tiers.py`, `08c_blocks.py`, `08d_gene_isolated.py`, `08e_codon_check.py`)
1. **Variant set ("well supported, > 5 records"):** >= 6 carriers overall, >= 6 non-carriers, frequency <= 98%, >= 25 nt from ends: 21,582 variants.
2. **Tests** (genotype-stratified CMH as above; >= 6 carriers in stratum; >= 20 genotyped isolates): each SEA/SA country vs world; country vs rest of its macro-region; macro-region vs world; South Asia vs Southeast Asia. 133,608 tests; BH-FDR within each family.
3. **Supported** = q < 0.01, >= 6 carriers in stratum, >= 10% of stratum isolates, MH OR >= 5.
4. **Clonality check:** for each supported test, pairwise SNV distance between the carriers' whole genomes (up to 300 carriers sampled); genomes <= 25 SNVs apart are one transmission cluster (connected components; 50 SNVs stored as sensitivity). **Non-clonal** = carriers form >= 2 clusters of >= 2 genomes each.
5. **Haplotype blocks:** within each country, variants whose carrier sets have Jaccard >= 0.90 were merged; block size <= 3 = isolated, >= 10 = lineage block.
6. **Independence tiers** (country-vs-world, coding): A = carriers span >= 2 genotypes with >= 3 genomes each; B = one genotype but >= 3 clusters and >= 3 years; C = other. Flags: `specific_in_region` (also significant vs own macro-region), `recurrent` (>= 2 genotypes each with >= 5 carriers and 0.5-50% prevalence, overall frequency <= 50%).
7. **Codon-aware re-check** of the shortlist: all SNVs in the same codon in the carrier genomes were applied, the codon translated, and variants whose net amino acid equals the reference were dropped.
8. **Gene-level inference:** binomial test of observed vs background gene/domain share (isolated missense variants); Fisher tests of missense:synonymous ratio in associated vs background variants per gene; Fisher tests of recurrence rate, missense vs synonymous, per gene; multi-allelic codon table; BH-FDR.

### 2.7 Convergence scan and artefact filters (`09_homoplasy.py` to `17_e360_env.py`)
1. **Tree and parsimony:** per serotype, average-linkage tree on pairwise SNV-set distances; Fitch parsimony per variant (ref/alt, uncovered positions missing) gives the minimum number of independent changes ("origins"), an upper-biased estimate because the tree is a quick distance tree.
2. **Mutation-bias model:** quasi-Poisson GLM of origins on log10 carriers (+ square), substitution class (12), codon position, serotype and effect (overdispersion 5.39); z = (observed - expected)/sqrt(phi x expected). Candidates: missense, >= 15 carriers, z >= 2.5, frequency <= 50% (71 candidates).
3. **Robustness:** >= 2 genotypes with >= 3 carriers, >= 4 countries, no single country-year > 50% of carriers (40 robust); number of lineages (>= 15 genomes) in which the allele is polymorphic (3-97%, >= 3 carriers); codon-aware re-translation; batch and N-call checks near the site.
4. **Cross-serotype positions:** proteins aligned to DENV2 (BLOSUM62, global); hits = within-carrier-bin percentile >= 0.9 and >= 15 origins; observed overlap vs 2,000 random draws.
5. **Structure:** PDB files in a separate folder, parsed in isolated Python mode. Shrake-Rupley solvent accessibility (relative to Tien et al. maxima), phi/psi, 4.5 A contacts, and a permutation test of spatial clustering (20,000 draws from all tested polymorphic E positions, CB distances). No stability or binding energies were computed (FoldX, Rosetta, AlphaFold and MD software are not installed).

---

## 3. Results

### 3.1 Variant landscape
- 18.56M calls; 40,322 distinct variants: 21,265 synonymous, 16,549 missense, 2,054 non-coding, 242 other, 212 stop-gained (the stop-gained class is largely artefactual, see 5). Transition fraction 0.557 (a 22% fraction in an earlier HTML-derived set was a warning of artefacts that these PAF calls do not show).
- Many top-frequency variants (up to 99.8%) are simply reference-vs-consensus differences (e.g. DENV1 E I293T in 10,095/10,112 genomes); these were excluded (62 variants).
- 18,771 globally well-supported variants (DENV1 5,144; DENV2 5,529; DENV3 4,330; DENV4 3,768; 14,673 synonymous, 3,445 missense).

### 3.2 Global country, region and year associations
- Unadjusted tests flagged almost everything; genotype adjustment plus effect-size filters left 5,390 associations (2,506 country, 1,826 region, 583 year in 4,915 blocks; 870 missense, 4,043 silent/non-coding, 2 stop).
- Strongest protein-changing examples (`priority_country_region_coding.csv`; **not codon-aware**): DENV2 NS2B T77A in Réunion/Africa (95% of 883 Réunion genomes), DENV2 NS5 R749Q in Latin America (85%), DENV1 Brazil E I480V and NS1 Y247F, DENV1 Puerto Rico E A180S, DENV3 Nicaragua NS1 A146V (98%), DENV3 Bhutan E N302S (42/44), DENV4 Southeast Asia E N384D and NS1 S109N. Most mark single outbreak clades.
- 222 missense variants were enriched in >= 2 countries from different regions, mainly DENV2 variants of the Cosmopolitan genotype II lineage spreading across South Asia, Southeast Asia, the Middle East and Africa (e.g. NS5 A648V in 12 countries): shared descent, not parallel mutation.
- Year signals are dominated by recent clades: DENV2 2024 (25 associated missense blocks), DENV4 2024 (16), DENV1 2019 (8).

### 3.3 South and Southeast Asia
- **Funnel:** 133,608 tests; 55,497 with q < 0.05; 30,186 pass effect-size filters; 27,121 non-clonal (3,065 excluded as clonal; the filter alone is weak); 14,601 "strong".
- **Linkage dominates:** supported country-vs-world variants fall into 1,543 blocks (12,385 variant-country pairs); 117 blocks of >= 10 variants hold 10,345 (83.5%) of them. For instance, the DENV3 Philippines lineage 3I_C accounts for about 90 linked variants. Per-country counts (hundreds of variants) therefore overstate independent signals.
- **Shortlist:** coding country-vs-world rows were 1,214 missense (A 202, B 795, C 217) and 7 stop-gained. Isolated (block <= 3) tier A/B missense: 94; after the codon-aware check 89 remain (5 net-synonymous removed; 8 amino-acid labels corrected): 27 tier A, 62 tier B; 46 recurrent across genotypes; 68 specific within their macro-region.
- **Where:** Philippines 19, Indonesia 15, Thailand 15, India 13, Vietnam 10, Cambodia 6, Singapore 6, Sri Lanka 3, Malaysia 1, Laos 1. No isolated candidate in Bangladesh, Pakistan, Bhutan, Nepal, Maldives or Myanmar (small or single-introduction samples). By gene: NS5 25, NS2A 17, NS3 11, NS1 11, E 9, C 4, prM/NS2B/NS4A 3 each, NS4B 2, 2K 1.
- **Strongest candidates** (tier A/B, recurrent, region-specific): DENV3 Thailand E P124L; DENV2 Vietnam NS1 N246S and NS5 V628I; DENV1 Vietnam NS1 H111Y (82% of 1,076 genomes, one lineage); DENV1 India E S339I (domain III) and NS2A M168I; DENV3 Sri Lanka NS1 L217F and V350A; DENV3 India NS5 R47K; DENV3 Cambodia NS5 A631T, T644I and NS3 S86N; DENV4 Indonesia NS5 I51T and T267I; DENV3 Philippines NS2A F38L/P203S, NS2B I76V, NS3 V146I (see `sea_sa_validated_shortlist.csv`, use `aa_change_codon_aware`). Note that DENV3 E P124L was later found not to be an excess-convergence outlier (3.5).
- **Cross-country:** 193 variants are supported in >= 2 SEA/SA countries (DENV2 E I164V in 9 countries, NS5 Y247H 9, NS1 L247F 8, C K9R 7, prM H148Y 6; DENV4 NS5 V373I 6), mostly lineage spread. South Asia vs Southeast Asia: 153 supported missense differences (NS5 42, E 28, NS2A 22, NS3 19, NS1 14) reflecting different circulating lineages.

### 3.4 Gene-level inference
- **Associated variants are depleted of missense change.** Odds of missense vs synonymous in supported SEA/SA variants relative to background: 0.31 (NS2B) to 0.55 (prM) in every gene (NS5 0.46, E 0.38, NS2A 0.38, NS3 0.41, NS1 0.50; all q < 0.001 except 2K). Lineage-defining blocks are mostly neutral passengers.
- **Recurrence across genotypes is also synonymous-biased:** 9-17% of missense variants recur vs 28-41% of synonymous (OR 0.18-0.37, all q < 1e-5; 503 recurrent missense variants). Relative to silent sites, missense recurrence is highest in NS4A (OR 0.37), C (0.26), NS1 and NS2A (0.24) and lowest in E and prM (0.18), NS4B and NS2B (0.19), suggesting E and prM are the most constrained.
- **No gene or domain is enriched among isolated candidates** (124 isolated supported missense variants; NS1 1.49x p = 0.055, E 0.58x p = 0.046, both q = 0.30). The NS3 enrichment seen among all supported variants (1.09x, q = 0.002) comes from linked block members.
- **Multi-allelic codons:** 973 codons carry >= 2 alternative amino acids; 29 have >= 2 alleles each recurrent across genotypes (e.g. DENV1 NS4A 97, DENV2 NS5 271/429/628, DENV3 E 124, DENV1 NS1 246, DENV2 NS4B 18). DENV2 NS5 codon 644 has six alleles but only Q644H recurs across genotypes under the strict rule.

### 3.5 Convergence scan
- **Cross-serotype:** 65 / 63 / 17 / 10 codon-level hits in DENV1/2/3/4; 7 homologous positions are hits in two serotypes vs 2.4 expected (95th percentile 5, p = 0.01); none in three. The clearest are Tyr->His changes (E 132 in DENV1/DENV3, NS1 175 in DENV1/DENV3), which are **mutation bias**: all 39 Tyr->His variants are T>C at the first codon position and many arise 20-55 times everywhere; DENV2/DENV4 have Pro/Ile at E132.
- **Model:** after accounting for carriers, substitution class and codon position, missense variants have slightly fewer origins than silent ones (coefficient -0.13).
- **Top raw excess was mostly artefact:** DENV1 E K394R (256 origins vs 27 expected) and NS5 K311R/Q195R are carried by ~36% of genomes inside one huge near-identical Brazilian clade; DENV4 prM residues 2-4 and DENV2 NS5 I637T are carried by 75-90% of genomes (reference-specific differences); five DENV1 E domain III variants (S390C, W391C, K393Q/M/N) are carried by 26-28 genomes each, all Brazilian, 2021-2022, in a 15-nt stretch (batch artefact).
- **Domain III enrichment:** among 2,584 minority-allele missense variants, domain III is the only domain enriched for excess convergence (10/122 vs background; OR 4.31, q = 0.006), driven by DENV1 (9/48, OR 6.85); but five of these ten hits are the batch artefact, and the signal is not robust without them.
- **Robust candidates:** 40 of 71 pass independence filters. Ranked by number of lineages in which the allele is polymorphic: DENV1 prM L138F (10 lineages, but ~half the carriers have a second SNV that restores Leu), DENV2 NS3 G14E (9), DENV1 NS5 R253K (7), DENV3 NS5 T188A (7), DENV1 prM E72D (7), DENV1 NS5 K647R (6).
- **DENV3 E codon 124** (P124S 33 origins, P124L 38) is not an excess outlier (z 0.7 and 1.4) and its alleles are near-fixed within lineages (92-100%); the lead raised in section 3.2/3.3 is withdrawn.
- **Structure (DENV2 E, 1OAN):** the five robust envelope sites (DENV2 numbering 203, 338, 360, 384, 394) are all surface-exposed (relative accessibility 0.39-0.79; median of tested E sites 0.28) but do not cluster in space (mean pairwise CB distance 35.2 A vs 39.4 A random, p = 0.32; domain III only, p = 0.99). Five sites is too few to conclude absence of clustering.

### 3.6 Two hypothesis-grade candidates
**DENV2 E360G (envelope domain III).** 330 genomes (3.7% of DENV2); all 330 truly encode Gly; 22 countries; genotype II 289, III 29, V 11; 17 lineages. Polymorphic in 2II_A.1.1.1 (5/56), 2II_A.2.2 (173/194), 2II_F.1.1 (49/1,599); also 2III_D.1.1 (8/8) and 2V_A.4 (7/12). 273 of 330 carriers sampled in the 2020s; 165 are Chinese (East Asia: 26% of DENV2 genomes since 2015), 42 Saudi Arabia, 21 Ecuador. 70 origins vs 17.8 expected (z = 5.3; realistically about 5-8 lineages). In 1OAN, Glu360 is surface exposed (relative accessibility 0.49), in an extended strand (phi/psi -161/121), with no polar contact within 4 A; neighbours Thr359, Lys361, Asp362, Ser363; net charge within 10 A is -1; 14 A (CA-CA) from Lys305/Lys307. A folding defect is unlikely; any effect is expected to be on surface recognition or local flexibility.

**DENV2 NS3 G14E (protease N-terminal tail).** 630 genomes (7.0% of DENV2); 630/644 carriers truly Glu; 27 countries; genotype III 527/1,940 (27%), genotype II 102/6,101 (1.7%), none in I, IV, V, VI. Polymorphic in 9 lineages (2II_F.1.1 75/1,599; 2III_C.1.1 50/749; 2III_C.2 20/41; 2III_D.2 12/101; 2III_B 10/17; and others), near-fixed in 2III_D.1.2 (173/181; Nicaragua, Costa Rica, Mexico, 2016-2025) and 2III_D.1.1 (8/8, USA). Genotype II occurrences include the 2023-24 Central African Republic outbreak clone (56 genomes), Saudi Arabia, India 2II_A (5/8) and Indonesia. Prevalence in DENV2 since 2015: North America 25%, Latin America 7%, Africa 5.5%, Middle East 1.8%, East/Southeast/South Asia 0-1%. 92 origins vs 23.7 expected (z = 6.0; likely overstated; much of the signal is an old genotype III polymorphism). Position 14 differs among serotypes (DENV1 Glu, DENV2 Gly, DENV3 Gln, DENV4 Lys). Residues 1-17 (2FOM) and 11-15 (3U1I) are not resolved, so crystal structures cannot test it.

---

## 4. Conclusions
1. **Most geographic and temporal "associations" in dengue genomes reflect lineage structure and sampling.** After genotype adjustment, 83% of supported South/Southeast Asian variants still fall in about 117 co-travelling blocks; the effective number of independent signals is orders of magnitude smaller than the number of significant variants. Brazil's share of the data (one third) and single-outbreak clades (Réunion DENV2 2024, Puerto Rico DENV1, Nicaragua DENV3) drive many of the strongest hits.
2. **A cautious priority list exists:** 89 codon-checked, non-clonal, independent protein-changing candidates in South and Southeast Asia (Philippines, Indonesia, Thailand, India, Vietnam lead), plus the global tables. These are leads, not findings.
3. **Purifying selection dominates.** Variants associated with places or recurrent across genotypes are strongly depleted of amino-acid changes in every gene, with E and prM the most constrained and NS1, NS2A, NS4A and C the most tolerant. We found no gene or domain enriched among independent candidates.
4. **Convergence is rarer than first appeared.** Most striking early signals (stop codons, Tyr->His, E domain III cluster, E124, prM L138F) were explained by annotation errors, mutation bias, batch artefacts or reference differences. Two candidates remain: DENV2 E360G (best for structural modelling) and DENV2 NS3 G14E (best for epidemiological and non-structural tests). Neither is proven to be selected or functional.
5. **Demographic observations worth noting:** the Cosmopolitan DENV2 genotype II lineage connects South Asia, Southeast Asia, the Middle East and Africa through shared variants; E360G rises in the 2020s in East Asia and the Middle East; G14E is concentrated in the Americas and was found in the 2023-24 Central African Republic outbreak.
6. **Recommended next steps:** raw-read verification of the shortlisted variants; a maximum-likelihood or time-scaled phylogeny per serotype to count independent origins and test selection (e.g. FUBAR/MEME at E360 and NS3 14); structure-based modelling of E360G (FoldX/Rosetta, electrostatics, MD, antibody-footprint overlay) and ensemble modelling of the NS3 tail; HLA-binding prediction; reverse-genetics and neutralisation assays; and a codon-aware recomputation of the global top-level tables.

---

## 5. Corrections and limitations
**Corrections made during the analysis**
- **Stop-gained calls are artefacts of single-SNV annotation.** Of 7 stop-gained rows in the SEA/SA list, 6 are false (e.g. DENV4 NS5 Q548* is Q548L in all carriers; Q635* is Y; DENV3 L443* is Q). Only DENV4 India NS1 L324* (15/50 genomes) is confirmed and needs read-level checking. The "11 stop-gained variants" in the top-level files should be disregarded.
- **Multi-SNV codons:** 13 of 94 shortlisted missense labels had a different real amino acid; about 14% of top-level missense labels may be affected. The top-level `priority_*.csv` and `wellsupported_variants.csv` were not recomputed codon-aware.
- **Clonality bug:** a cached dictionary was briefly shared between tests, attaching cluster statistics to the wrong rows; found, fixed and rerun; all SEA/SA outputs come from the corrected run.
- **E124, prM L138F and the E domain III hotspot** were withdrawn or downgraded for the reasons in 3.5.
- Earlier statements that DENV2 NS5 codon 644 is a recurrent hotspot are weakened (only Q644H recurs across genotypes).

**Limitations**
- The convergence tree is a quick average-linkage distance tree; origin counts are upper bounds. Genotype strata do not remove sub-genotype lineage structure; P-values are overconfident and used for ranking only.
- 4,705 genotypes were imputed; the hold-out validation is optimistic. 13% of isolates lacked any genotype/lineage in the first global analysis and were excluded there.
- Sampling is highly uneven (Brazil 8,517 isolates; Maldives 19); several countries have < 30 genomes per serotype; country = place of sampling/deposit.
- Variants are measured against one RefSeq per serotype; some "associations" are differences of the reference.
- Domain boundaries are approximate; indels, ambiguous bases and mixed infections were not analysed; no raw reads, no dN/dS or branch-site tests, no stability, binding or functional data.
- Several interactive checks (G14E/E360G/L138F codon context, NS3 lineage profiles, N-terminal resolution of 2FOM/3U1I) used the same functions as the scripts but were not saved as separate scripts; script 16 (NS3 structure metrics) failed because residue 14 is unresolved and is not included.
- Scripts read intermediates from a temporary scratch directory (`/tmp/claude-30684/...`); edit the paths before rerunning elsewhere.

---

## 6. File index
| Location | Content |
|---|---|
| `results/README.md`, `METHODS.md` | first-stage global analysis (superseded where noted) |
| `results/priority_*.csv`, `associations_*.csv.gz`, `wellsupported_variants.csv` | global analysis tables (single-SNV annotation) |
| `results/ANALYSIS_REPORT_gene_inference_SEA_SouthAsia.md` | South/Southeast Asia and gene-level report |
| `results/NOVEL_FINDING_candidates_and_validation_plan.md` | convergence candidates and validation plan |
| `sea_sa_and_gene_analysis/sea_sa_validated_shortlist.csv` | **89 final codon-checked SEA/SA candidates** |
| `.../sea_sa_priority_coding_tiers.csv`, `sea_sa_haplotype_blocks.csv`, `sea_sa_block_summary_by_country.csv`, `sea_sa_country_summary.csv` | tiers, blocks, per-country summaries |
| `.../sea_sa_all_significant_tests_with_clonality.csv.gz`, `sea_sa_supported_nonclonal_variants.csv`, `sea_sa_strong_nonclonal.csv`, `sea_sa_excluded_clonal.csv` | supported, strong and clonal-excluded tests with cluster statistics |
| `.../sea_sa_variants_shared_across_countries.csv`, `sea_sa_region_level_coding.csv` | cross-country and region-level variants |
| `.../gene_*.csv`, `recurrence_by_gene_missense_vs_synonymous.csv`, `recurrent_missense_across_genotypes.csv`, `multiallelic_codon_hotspots.csv` | gene-level inference |
| `.../homoplasy_DENV1-4.csv`, `homoplasy_excess_model_all_variants.csv.gz`, `homoplasy_excess_candidates_with_robustness.csv`, `homoplasy_codon_level_all_serotypes.csv`, `homoplasy_cross_serotype_positions.csv` | convergence scan |
| `.../structure_1OAN_*.csv`, `NS3_G14E_per_lineage_profile.csv`, `shortlist_codon_context_check.csv` | structure and candidate profiles |
| `.../isolate_metadata_with_imputed_genotype.csv.gz` | per-isolate country, region, year, lineage, genotype used and source |
| `.../variants_gt5_carriers_annotated_with_recurrence.csv.gz` | 21,582 variants with annotation and recurrence |
| `scripts/` and `sea_sa_and_gene_analysis/scripts/` | all analysis code (01-17) |
