# Detailed methods: how the DENV1-4 SNP association results were produced

All code is in `scripts/` (run in order, with python from conda env `play`: pandas 2.3, numpy 2.2, scipy, statsmodels, biopython 1.87).
Intermediate files (pickles) lived in a temporary scratch directory; only final tables were copied here.

## 0. Inputs
| Input | Use |
|---|---|
| `denv1_all.paf`, `denv2_all.paf`, `denv3_all.paf`, `denv4_full_dataset.paf` | one row per isolate aligned (minimap2, asm-style, `cs:Z` tag present) to its serotype RefSeq |
| `data/reference/*.gb` (NC_001477.1, NC_001474.2, NC_001475.2, NC_002640.1) | gene/CDS coordinates and reference sequence |
| `data/processed/final_integrated_dengue_dataset_analysis_ready.csv` | harmonized metadata (country, year, genotype, lineage, host) for ~26.3k isolates |

PAF checks before analysis: one primary (`tp:A:P`) row per isolate, no duplicate query names, all mapq 60, divergence (`de`) <= 0.19,
all `+` strand except one DENV3 isolate. 26,285 isolates parsed (DENV1 10,112; DENV2 9,034; DENV3 5,322; DENV4 1,817).

## 1. SNP calling (`01_call_snps.py`)
- For every PAF row the `cs:Z` string was walked from the target start (`:N` = N matches, `*xy` = substitution ref x -> query y,
  `-seq` = deletion, `+seq` = insertion). Each `*xy` gives a 1-based reference position, ref base and alt base.
- Substitutions where the query base is `n` or non-ACGT were treated as missing data, not SNPs (counted per isolate in `nN`).
- Indels were counted per isolate but NOT analysed as variants; only SNPs are in the results.
- Output: 18,562,419 SNP calls; per-isolate alignment table (start, end, query length, counts).

## 2. Variant aggregation, coverage and annotation (`02_annotate.py`)
- Calls were collapsed to distinct variants (serotype, position, ref, alt): 40,322, with `carriers` = number of isolates carrying it.
- **Coverage** at each position = number of isolates whose alignment spans it (difference-array over alignment start/end).
  `freq = carriers / coverage`. This avoids counting isolates with truncated alignments as "reference".
- **Annotation** from GenBank: gene boundaries come from the mat_peptide features (C, prM, E, NS1, NS2A, NS2B, NS3, NS4A, 2K, NS4B, NS5);
  codon frame from the single polyprotein CDS. For each coding SNP the reference codon was mutated and translated (Biopython):
  synonymous (LOW), missense (MODERATE), stop_gained (HIGH). 5'/3' UTR = noncoding (MODIFIER).
  Sanity check: reference base matched the RefSeq at all 40,322 positions (0 mismatches), confirming frame and coordinates.
- Descriptive sub-regions (used only as a label): E fusion loop aa 98-109, E domain III aa 295-400, NS3 protease aa 1-180,
  NS3 helicase aa >180, NS5 MTase aa 1-265, NS5 RdRp aa >265. These are approximate boundaries I chose, not taken from a database.
- Amino-acid numbers are within each mature protein, counted from its first residue.

## 3. Metadata join and macro-regions (`03_metadata.py`)
- NCBI-style isolate names (e.g. `QB220948.1`) were joined to `FASTA_Accession` (fallback: version-stripped `Accession_x`).
- GISAID-style names (`hDenV1/Brazil/.../2022|EPI_ISL_xxxx|2022-03-31`) were joined via the `EPI_ISL` token to `Accession ID`
  (7,830 of 7,830 extracted tokens matched for DENV1). Country and year parsed from the name were used as a fallback.
- Country = `Harmonized_Country` (116 countries); year = `Collection_Year`.
- Macro-regions are my own manual mapping of countries: South Asia, Southeast Asia, East Asia, Latin America & Caribbean, Africa
  (includes Réunion, Mayotte, Seychelles, Comoros), Oceania, Middle East, Europe, North America. Value `un` (12 isolates) and
  missing countries became "Other/Unknown" and were not tested.
- Result: 99.7% of isolates have a country, 99.3% a year, 87% a genotype, 81% a lineage.

## 4. Well-supported variant filter (`04_enrich.py`, first half)
A variant is "well supported" if ALL of:
1. carried by >= 10 isolates;
2. NOT carried by >= 10 covered isolates (polymorphic);
3. frequency <= 98% (drops sites where the old RefSeq simply differs from the modern consensus; 62 variants);
4. >= 25 nt from either genome end (guards against trimming/alignment-end artefacts).
Result: 18,771 variants (DENV1 5,144; DENV2 5,529; DENV3 4,330; DENV4 3,768) -> `wellsupported_variants.csv`.
These thresholds are judgement calls; they are not derived from read-level quality, which was unavailable.

## 5. Association testing
### 5a. First attempt (Fisher/hypergeometric, `04_enrich.py`) - NOT used for final results
Per variant x stratum (country, macro-region, year; within serotype): hypergeometric upper tail, BH-FDR.
Tested only when >= 5 carriers in the stratum and >= 20 isolates in the stratum. About 60% of tests were "significant" and the top hits
were all lineage markers (e.g. DENV1 lineage 1V_E.1 in Latin America). This showed the unadjusted test mostly measures lineage composition.
### 5b. Lineage-fine stratification (`05_cmh.py`) - tried, not used
CMH with strata = lineage truncated at the first dot (e.g. `1V_E`). Still dominated by genotype-V markers and lumped the 19% of isolates
with no lineage into one stratum. Output `cmh_all.pkl` is not in the results.
### 5c. Final: genotype-stratified Cochran-Mantel-Haenszel (`05b_cmh_genotype.py`)
- Strata = genotype (roman numerals I-VII only; numeric/free-text labels discarded; missing genotype filled from the lineage prefix,
  e.g. `1V_E.1` -> V). Isolates with neither were EXCLUDED from this test (21,462 of 26,285 kept).
- For each variant v and stratum s (country / region / year), within each genotype g:
  a_g = carriers in s, N_g = isolates in s, K_g = carriers overall, M_g = isolates overall (within the serotype and axis-known population).
  Expected E_g = K_g N_g / M_g; variance V_g = K_g N_g (M_g-K_g)(M_g-N_g) / (M_g^2 (M_g-1)).
  CMH chi-square (1 df) = (sum(a_g - E_g))^2 / sum(V_g). One-sided: p set to 1 if observed <= expected (we only look for enrichment).
  Mantel-Haenszel odds ratio = sum(a_g d_g / M_g) / sum(b_g c_g / M_g).
- Tested only when total carriers in the stratum >= 5 and stratum size >= 20. BH-FDR within each axis.
- Output columns include `n_lineages_with_carriers` (number of genotypes with a carrier in the stratum) and `top_lineage_share`.
- All 326,188 tests are in `associations_genotype_adjusted_all_tests.csv.gz`.

## 6. Priority filters and ranking (`06_final.py`)
Associations kept if: q_CMH < 1e-6, MH-OR >= 10, >= 8 carriers in stratum, >= 20% of stratum isolates carry it (`freq_in`),
and >= 50% of all carriers of the variant are in the stratum (`specificity`), carriers overall >= 10. -> 5,390 rows.
- **Score** = min(-log10 q, 50) x specificity x freq_in x log10(carriers_in_stratum + 1). Ranking is purely statistical/effect-size
  (all well-supported SNPs treated equally, as requested); protein impact is shown as a column, not a weight.
- **Collapsing**: rows with identical (serotype, axis, stratum, carriers_in_stratum, total carriers) were treated as one linked block, and the
  most severe effect (stop > missense > other > synonymous) is the representative; `block_members` lists up to 12 members.
  In practice few rows collapsed (4,915 blocks), so linked SNPs mostly still appear separately.
- `tier`: 1 stop_gained, 2 missense (or block containing a missense), 3 silent/noncoding.
- The "coding" files keep only missense/stop representatives; year is split from country/region.

## 7. Output files
| File | Content |
|---|---|
| `priority_country_region_coding.csv` | missense/stop blocks for country and region axes, ranked |
| `priority_year_coding.csv` | same for collection year |
| `priority_findings_all.csv` | all 4,915 blocks including synonymous |
| `wellsupported_variants.csv` | the 18,771-variant catalogue with annotation |
| `associations_all_variants_passing_filters.csv.gz` | the 5,390 rows before collapsing |
| `associations_genotype_adjusted_all_tests.csv.gz` | every CMH test (326,188 rows) |
Key columns: `a` carriers in stratum, `N_stratum` isolates in stratum, `K_carriers` carriers overall, `freq_in`, `specificity`, `OR_MH`, `q_cmh`.

## 8. Known limitations
- Brazil is ~32% of isolates; Brazil/Réunion/Puerto Rico/Nicaragua hits mostly mark single outbreak clades below genotype level.
- Genotype strata are coarse; sub-lineage structure, phylogenetic non-independence and recombination are not modelled. P-values are
  therefore overconfident and should be used for ranking only.
- Country labels reflect where sequences were sampled and deposited, not necessarily where variants arose.
- Variants are relative to one RefSeq per serotype; a hit can be a difference of the reference rather than a derived change.
- Stop-gained variants (11 well-supported) and anything near homopolymers/ends are likely sequencing/assembly artefacts until checked on reads.
- Indels, ambiguous bases and mixed infections were not analysed. No dN/dS, no structural mapping, no functional data.
- Gene/domain boundaries in section 2 are approximate.
- Numbers in `README.md` come from the same run; if thresholds change, rerun `scripts/04_enrich.py`, `05b_cmh_genotype.py` and `06_final.py`.
- Scripts have hard-coded scratch paths (`/tmp/claude-30684/...`) for intermediate pickles; edit `HERE`/paths before rerunning elsewhere.

## 9. Addendum
Later analyses (South/Southeast Asia focus, clonality, haplotype blocks, gene-level inference, codon-aware correction) are documented in
`ANALYSIS_REPORT_gene_inference_SEA_SouthAsia.md`. Known flaw in sections 2/6 above: variants were annotated one SNP at a time, so multi-SNP codons can be mislabelled (including most stop-gained calls).
