# Gene-level inference and South / Southeast Asia findings (DENV1-4)

All numbers come from `sea_sa_and_gene_analysis/` (tables) produced by `sea_sa_and_gene_analysis/scripts/` (07 -> 08e).
Requested rules: variants must be **well supported (>5 records, here >=6 carriers)** and **not clonal**.

## 1. Bottom line (read this first)
1. **Most country associations are lineage markers, not independent signals.** 83% of the supported South/Southeast Asian variants (10,345 of 12,385
   variant-country pairs) sit in just 117 haplotype blocks of >=10 perfectly co-travelling variants. They count as ~117 signals, not ~12,000.
   Filtering by "not clonal" alone removed only ~10% of hits, because one lineage still produces many divergent sub-clusters.
2. After collapsing blocks and requiring independent support, **89 coding (missense) candidates** remain across SEA/SA (`sea_sa_validated_shortlist.csv`):
   27 supported in >=2 genotypes inside the same country (tier A), 62 sustained over several years/clusters in one lineage (tier B);
   46 also recur across genotypes globally; 68 are also country-specific within their macro-region.
3. **No gene or domain is significantly enriched** among those isolated candidates (all q > 0.3). The only formal gene-level signals are about *purifying
   selection*: associated and recurrent variants are strongly depleted of amino-acid-changing (missense) sites compared with silent ones, in every gene.
4. **Treat everything as hypotheses.** No read-level validation, no phylogeny, no functional data. Several earlier outputs were corrected during this
   analysis (section 6) - notably the stop-gained variants are almost all annotation artefacts.

## 2. Funnel (how many variants survive each rule)
| Step | Count |
|---|---|
| Variants carried by >=6 isolates, polymorphic, >=25 nt from ends, freq <=98% | 21,582 |
| Tests (country vs world, country vs own region, region vs world, South vs Southeast Asia) | 133,608 |
| BH q < 0.05 | 55,497 |
| + q<0.01, >=6 carriers in stratum, >=10% of stratum, MH odds ratio >=5 | 30,186 |
| + non-clonal (carriers form >=2 clusters of >=2 genomes, <=25 SNP linkage) | 27,121 (3,065 excluded as clonal) |
| Country-vs-world, coding (missense) rows | 1,214 (+7 stop-gained, 6 later shown artefactual) |
| In lineage blocks of >=10 variants | 703+162+169 tier rows; 83% of all supported variants |
| Isolated (<=3 linked variants), tier A/B, codon-checked missense | **89** |

## 3. South and Southeast Asia
**Where the 89 candidates are** (country -> number): Philippines 19, Indonesia 15, Thailand 15, India 13, Vietnam 10, Cambodia 6, Singapore 6, Sri Lanka 3, Malaysia 1, Laos 1.
Bangladesh, Pakistan, Bhutan, Nepal, Maldives, Myanmar have lineage-block signals but **no isolated candidate** (small or single-introduction samples; Pakistan DENV1
is 27 genomes from 2023-24 only). By gene: NS5 25, NS2A 17, NS3 11, NS1 11, E 9, C 4, NS2B/prM/NS4A 3 each, NS4B 2, 2K 1.

**Strongest candidates** (tier A or B, recurrent across genotypes AND country-specific in region; `a` carriers / N genomes in country):
| Serotype | Country | Change | Domain | Evidence |
|---|---|---|---|---|
| DENV3 | Thailand | E P124L | E ectodomain | 99/686, 15 years, 6 lineages, in 3 genotypes; codon 124 is also a global 4-allele hotspot |
| DENV2 | Vietnam | NS1 N246S; NS5 V628I | NS1; NS5 RdRp | 228 and 237 of 487; >=2 genotypes each; V628 also a global multi-allele codon |
| DENV1 | Vietnam | NS1 H111Y | NS1 | 883/1,076 (82%), 17 years, but one lineage (1I_E.1): tier B |
| DENV1 | India | E S339I (domain III); NS2A M168I | E domain III | 15/71 and 24/71, 6 and 9 years |
| DENV3 | Sri Lanka | NS1 L217F, V350A | NS1 | 42 and 15 of 122, 3-6 years |
| DENV3 | India | NS5 R47K | NS5 MTase | 16/128 |
| DENV3 | Cambodia | NS5 A631T, T644I; NS3 S86N | NS5 RdRp; NS3 protease | 21-36 of 152, in >=2 genotypes |
| DENV4 | Indonesia | NS5 I51T, T267I | NS5 MTase / RdRp | 37 and 21 of 142, in genotypes I and II |
| DENV3 | Philippines | NS2A F38L, P203S; NS2B I76V; NS3 V146I | NS2A/NS2B/NS3 protease | 81-113 of 291 (one lineage 3I_C mostly) |
| DENV1 | Thailand / Cambodia | NS3 I443V / NS5 T135V (E12K also) | NS3 helicase; MTase | 46/243; 35/186 |
Full list with all columns: `sea_sa_validated_shortlist.csv` (use `aa_change_codon_aware`, not `aa_change`).

**Regional patterns (descriptive, not independent evidence).**
- Variants supported in >=2 SEA/SA countries: 193 (`sea_sa_variants_shared_across_countries.csv`). Widest: DENV2 E I164V (9 countries), NS5 Y247H (9), NS1 L247F (8),
  C K9R (7), prM H148Y (6); DENV4 NS5 V373I (6 countries, also recurrent). The DENV2 set mostly marks the Cosmopolitan genotype II lineage that spread across South Asia,
  Southeast Asia, the Middle East and Africa - shared descent, not parallel mutation. These were NOT codon-checked individually.
- South Asia vs Southeast Asia: 153 supported missense differences (NS5 42, E 28, NS2A 22, NS3 19, NS1 14) but they mostly reflect different circulating lineages
  per serotype, so no region-specific adaptation can be claimed.
- Southeast Asia DENV4 is dominated by two big blocks (genotype I lineage 4I_A.2 in Thailand/Vietnam; genotype II 4II_A.1 in Indonesia/Malaysia/Singapore/Philippines),
  containing hundreds of linked variants each.
- Singapore DENV1 and the Philippines/Thailand/India candidates sit in country series spanning 6-18 years, so they are not single-outbreak clones.

## 4. Gene-level inferences
All statistics are in `sea_sa_and_gene_analysis/` as named.
1. **Associated variants are depleted of missense changes (purifying selection / hitchhiking).** Among supported SEA/SA variants the odds of being missense (vs synonymous),
   relative to all variants of that gene, are 0.31-0.55 in every gene (NS5 0.46, E 0.38, NS2A 0.38, NS3 0.41, NS1 0.50, NS2B 0.31, NS4B 0.34, C 0.41; all q < 0.001;
   `gene_missense_vs_synonymous_sea_sa.csv`; 2K is not significant). Lineage-defining blocks are mostly neutral passengers; protein change is rarely retained.
2. **Recurrent change is also strongly synonymous-biased** (`recurrence_by_gene_missense_vs_synonymous.csv`). A variant counts as recurrent if present in >=2 genotypes
   (>=5 carriers, 0.5-50% inside each). Only 9-17% of missense variants recur vs 28-41% of synonymous (OR 0.18-0.37, q < 1e-5). Relative to silent sites, missense recurrence is
   *highest* in NS4A (OR 0.37), C (0.26), NS1 and NS2A (0.24) and *lowest* in E and prM (0.18), NS4B and NS2B (0.19). So E and prM are the most constrained, NS1/NS2A/NS4A/C the most tolerant.
   Synonymous recurrence also reflects mutation hot spots, so only the *ratio* between genes is informative.
3. **No functional hotspot among the independent candidates.** For the 124 isolated supported missense variants no gene or domain is enriched after FDR
   (NS1 1.49x, p 0.055; E 0.58x, p 0.046; both q = 0.30; `gene_domain_enrichment_isolated_missense.csv`). The apparent NS3 enrichment (1.09x, q = 0.002) in the full set
   comes from linked block members and should not be interpreted.
4. **Envelope.** Only 9 E candidates (3 tier A) and 2 in domain III (DENV1 India S339I; DENV2 Laos H346Y). None in the fusion loop. E is the most recurrence-constrained
   gene, so any E domain III change that recurs (S339I, H346Y, DENV3 P124L in the ectodomain) is a priority for antigenic follow-up.
5. **Multi-allelic codons.** 973 codons carry >=2 different alternative amino acids; 29 have >=2 alleles each recurrent across genotypes
   (`multiallelic_codon_hotspots.csv`), e.g. DENV1 NS4A 97 (3 alleles), DENV2 NS5 271 and 429, DENV3 E 124, DENV1 NS1 246, DENV2 NS4B 18, DENV2 NS2A 109, DENV2 NS5 628.
   Most are NS5, NS2A, NS1, NS4A. DENV2 NS5 codon 644 (discussed earlier) has 6 alleles but only Q644H recurs across genotypes under this strict rule, so its "hotspot" status is weaker than first stated.
6. **Gene tendencies in the shortlist**: NS5 (25) and NS2A (17) dominate; NS2A over-representation (1.38x, p 0.11) matches the earlier report but is not significant.

## 5. Methodology (what exactly was done)
1. **SNP calls** from `cs:Z` tags of the four PAFs (26,285 isolates, 18.56M calls). N/ambiguous bases = missing.
2. **Annotation** of each SNP independently on the RefSeq codon (GenBank CDS + mat_peptide), see `../METHODS.md` sections 1-3 (metadata join, macro-regions).
3. **Genotype imputation.** 21% of South/Southeast Asian isolates lacked a usable genotype. Missing genotypes (after using the metadata roman numeral, then the lineage prefix) were
   assigned from the 5 nearest labelled genomes by SNP-set distance (accepted if nearest <=250 SNPs and >=4/5 neighbours agree): 4,705 of 4,822 assigned, 117 left out.
   Hold-out test (10% of labelled genomes hidden): 99-100% assigned, 100% correct (optimistic: relatives remain labelled).
4. **Variant set**: >=6 carriers overall, >=6 non-carriers, freq <=98%, >=25 nt from ends (21,582 variants; threshold relaxed from 10 to 6 for ">5 records").
5. **Association tests** - genotype-stratified Cochran-Mantel-Haenszel (1 df, one-sided for enrichment, Mantel-Haenszel odds ratio) in four families: each SEA/SA country vs world;
   country vs rest of its macro-region; macro-region vs world; South vs Southeast Asia. Tested only if >=6 carriers in stratum and >=20 genotyped isolates;
   BH-FDR within family. Isolates with no genotype after imputation were excluded.
6. **Supported** = q < 0.01, >=6 carriers in stratum, >=10% of stratum isolates, OR >=5.
7. **Clonality check.** For each supported test, pairwise SNP distance between carriers' full genomes (sparse set arithmetic, max 300 carriers sampled). Genomes <=25 SNPs apart are linked (connected components)
   = one transmission cluster (sensitivity at <=50 stored). **Non-clonal** = >=2 clusters each of >=2 carriers.
8. **Haplotype blocks.** Within each country, variants whose carrier sets overlap by Jaccard >=0.90 were merged (connected components) so a lineage-defining block counts once.
   Block size <=3 = "isolated"; >=10 = "lineage block".
9. **Independence tiers** (country-vs-world coding variants): A = carriers in the country span >=2 genotypes with >=3 genomes each; B = one genotype but >=3 clusters and >=3 years; C = other.
   Flags: `specific_in_region` (also significant vs its own macro-region), `recurrent` (see 4.2).
10. **Codon-aware re-check** of the shortlist: the actual codon (all SNPs in the same genomes) was rebuilt and translated; variants whose net amino acid equals the reference were dropped (5) and
    8 amino-acid labels corrected (`shortlist_codon_context_check.csv`).
11. **Gene/domain inference**: binomial test of observed vs background gene share; Fisher test of missense:synonymous in associated vs background; Fisher test of recurrence missense vs synonymous per gene; BH-FDR.
12. **Recurrence (homoplasy proxy)**: present in >=2 genotypes, each with >=5 carriers and 0.5-50% frequency, overall freq <=50%.

## 6. Corrections and known flaws (important)
- **Stop-gained variants were mostly artefacts of single-SNP annotation.** A neighbouring SNP in the same codon removes the stop: DENV4 NS5 Q548* is really Q548L in all carriers; Q635* is Y; DENV3 NS5 L443* is Q.
  Only DENV4 India NS1 L324* (15/50 genomes, 3 years) is confirmed, and it still needs read-level checking. The "11 stop-gained variants" in the earlier `results/README.md` and top-level priority files should be disregarded;
  ~14% of earlier missense labels may likewise carry the wrong amino acid (13 of 94 shortlist entries here did). The earlier top-level files (`priority_*.csv`) were NOT recomputed codon-aware.
- During this analysis a caching bug (shared dictionary) briefly attached clonality statistics to the wrong tests; it was found and fixed and all outputs here come from the corrected rerun.
- Two isolate names appear twice in the DENV2 PAF; they were de-duplicated here (they are double-counted in the earlier global files; negligible).
- Clonality filter alone is weak; blocks/tiers are the real safeguard. Block threshold (Jaccard 0.9), 25-SNP linkage and tier cut-offs are judgement calls.
- Genotype strata do not remove sub-genotype lineage structure; p-values are overconfident and used for ranking only. Truncated sequences have fewer SNPs and may look more clonal.
- Sampling is highly uneven (Thailand 1,973 vs Maldives 19 isolates); several countries have <30 genomes per serotype; Myanmar, Laos, Bangladesh, Pakistan are largely single-lineage.
- Country = place of sampling/deposit. Amino-acid positions are within mature proteins, domain boundaries approximate.

## 7. Files (all in `sea_sa_and_gene_analysis/`)
| File | Content |
|---|---|
| `sea_sa_validated_shortlist.csv` | **89 final codon-checked missense candidates** (start here) |
| `sea_sa_priority_coding_tiers.csv` | all supported country-vs-world coding rows with tier, block, flags |
| `sea_sa_haplotype_blocks.csv`, `sea_sa_block_summary_by_country.csv` | lineage blocks per country |
| `sea_sa_country_summary.csv` | per country/serotype counts (variant totals are mostly block members) |
| `sea_sa_variants_shared_across_countries.csv` | variants supported in >=2 countries |
| `sea_sa_region_level_coding.csv` | region-vs-world and South-vs-Southeast Asia coding variants |
| `sea_sa_supported_nonclonal_variants.csv`, `sea_sa_strong_nonclonal.csv`, `sea_sa_excluded_clonal.csv`, `sea_sa_all_significant_tests_with_clonality.csv.gz` | supported, strong, clonal-excluded and all significant tests with cluster statistics |
| `gene_*.csv`, `recurrence_by_gene_missense_vs_synonymous.csv`, `recurrent_missense_across_genotypes.csv`, `multiallelic_codon_hotspots.csv` | gene-level inference tables |
| `variants_gt5_carriers_annotated_with_recurrence.csv.gz` | the 21,582 variants with annotation and recurrence flags |
| `shortlist_codon_context_check.csv` | codon-aware verification |
| `scripts/` | 07 (SNP-profile matrix, imputation, CMH, clonality), 08 (final set, gene analysis, recurrence), 08b (tiers), 08c (blocks), 08d (isolated-gene enrichment), 08e (codon check), 07v (imputation validation). Scripts read intermediates from a temporary scratch directory; edit paths before rerunning. |

## 8. Suggested next steps
Verify the 89 candidates (especially DENV3 E P124L, DENV1 India E S339I, DENV2 Vietnam NS1 N246S / NS5 V628I, DENV1 Vietnam NS1 H111Y) in raw reads; build per-serotype phylogenies to count
independent origins properly and test selection (dN/dS, branch-site); and recompute the global top-level tables codon-aware.
