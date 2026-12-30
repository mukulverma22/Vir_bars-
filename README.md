# DENV1-4 PAF-derived SNP associations (country / macro-region / year)

Pipeline (scripts/): 01 call SNPs from PAF cs tags -> 02 annotate (gene/codon/AA/impact, RefSeq GenBank) -> 03 join metadata + macro-regions
-> 04 well-supported filter -> 05b genotype-stratified Cochran-Mantel-Haenszel enrichment + BH-FDR -> 06 filters + tables.

Counts: 26,285 isolates; 18.56M SNP calls; 40,322 distinct variants; 18,771 well-supported polymorphic variants
(>=10 carriers, >=10 non-carriers, freq<=98%, >=25 nt from genome ends). Transition fraction 0.56 (sane).
Association filters: q<1e-6 (CMH, strata = genotype), MH-OR>=10, >=8 carriers in stratum, >=20% of stratum, >=50% of all carriers in stratum.
Result: 5,390 variant-stratum associations (4,915 after collapsing identical carrier sets).

Files
- priority_country_region_coding.csv : missense/stop associations by country or region (start here)
- priority_year_coding.csv           : missense/stop associations by collection year
- priority_findings_all.csv          : everything incl. synonymous (tier column)
- wellsupported_variants.csv         : full catalogue with gene, AA change, impact, frequency
- associations_*.csv.gz              : all tests / all passing rows

Caveats (read before interpreting)
- Genotype adjustment removes genotype-level markers but NOT sub-genotype clades or single outbreaks. Most top hits (Brazil DENV1/2,
  Reunion DENV2 2024, Puerto Rico DENV1, Nicaragua DENV3) are clade/outbreak markers carried by one introduction, not independent evidence of selection.
- Brazil is ~32% of all isolates; sampling is heavily biased. 13% of isolates lack genotype/lineage and were excluded from the adjusted test.
- Variants are measured vs one old RefSeq per serotype; linked variants appear as separate rows (carrier counts rarely identical, so little collapsing).
- Stop-gained (11 well-supported; 2 in filtered list: DENV4 Indonesia NS5 Q548*, DENV4 NS1 L324*) are likely assembly/sequencing artefacts until checked against reads.
- No read-level validation, no recombination or selection (dN/dS) test was run. Priorities are leads, not findings.

## Correction added after the South/Southeast Asia analysis
Annotation in these top-level files scores each SNP on its own. When a second SNP hits the same codon the amino acid can be wrong; most "stop_gained" entries
(e.g. DENV4 NS5 Q548*, really Q548L) are such artefacts. See `ANALYSIS_REPORT_gene_inference_SEA_SouthAsia.md` section 6 and `sea_sa_and_gene_analysis/` for codon-aware, block-collapsed results.
