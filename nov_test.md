# Mutations to search against the literature, in priority order, and findings worth pursuing

Mutation names use mature-protein numbering. "Carriers" = genomes in our 26,283. Nothing here is confirmed novel: a literature search is the next step. How to search: the gene plus the change (for example "DENV3 envelope I380T"), the serotype lineage name, and the genome position. The known-literature status is from my limited check (two searches returned; two were blocked), so treat "not checked" as open.

## A. Mutations and variants to check, in priority order

| Rank | Variant | Why it is first | Carriers / countries | Check first |
|---|---|---|---|---|
| 1 | **DENV2 3′UTR 10435A>G** | Rose from about 1% (2020) to about 50% (2025); 96 labs; only one linked neighbour, so the cleanest independent rise; non-coding, so easy to overlook | 1,036 / 35 | Reports of 3′UTR substitutions in DENV2 genotype III/Cosmopolitan lineages; RNA structure papers |
| 2 | **DENV1 3′UTR 19-nt deletion at 10296 (with delGG at 10317)** | Widest deletion clade: 22 countries, 41 labs, 2005–2026 | 288 / 22 | 3′UTR variable-region deletions in DENV1; Asian and Middle East reports |
| 3 | **DENV3 E I380T, NS3 D392E and NS1 I71V (2022 block)** | Jump from 10–25% to 75–90% in 2022 across 39 countries; probably one lineage replacement | 1,692 / 39 | Lineage 3III_B.3.2 (genotype III) reports and the 2022 DENV3 resurgence |
| 4 | **DENV2 NS5 S429C** | 0% before 2022 to 78% in 2026; one lineage, 2II_F.1.1.2; Brazil 94% | 900 / 6 | Brazil DENV2 2023–26 genomic reports |
| 5 | **DENV2 NS3 V567I** | About 3% (2020) to 78% (2026); 56 countries, 193 labs, 34 lineages | 3,104 / 56 | Natural NS3 polymorphisms in DENV2 cosmopolitan genotype |
| 6 | **DENV1 E K394R** | 3% (2019) to 60–85%; envelope domain III region | 3,440 / 20 | DENV1 genotype V Americas reports |
| 7 | **DENV1 NS5 Q195R** | 10% to 50–85% since 2020; 92% Brazil | 3,712 / 20 | Brazil DENV1 2020–25 |
| 8 | **DENV1 NS1 I246M** (polyprotein 1021) | Rose to 14% in 2025; a new lead from the association scan | 347 / 7 | NS1 substitutions in DENV1 Brazil |
| 9 | **São Paulo 2026 DENV1 E K202E / E203K / K204R (three-residue motif)** | Not seen in the other 10,113 DENV1 genomes; an unusual multi-residue envelope change | 10 / 1 | Envelope residues 202–204 in DENV1; antibody epitope maps |
| 10 | **DENV3 3′UTR 10277 deletion (11 nt), DENV2 10283 delT, DENV1 10308 deletion (11 nt)** | Country-restricted deletion clades (Nicaragua 99%, Saudi Arabia 97% and 84%) | 309, 372, 172 | Country outbreak reports for the deletions |
| 11 | **DENV4 NS3 F523Y** | 0% to 34% in Thailand 2022–24 | 71 / 1 | Thailand DENV4 genomic reports |
| 12 | **DENV1 NS3 A170T** | Slow rise to 6% (2025) | 150 / 13 | Weak; low priority |
| 13 | **DENV2 E E360G and NS3 G14E** | Repeatedly arising in independent lineages, but already known natural polymorphisms; check only to cite | 314 and 586 | Domain III literature; cite as known |

Lower value (not recommended): variants that were flat, declining or one-lab.

## B. Findings worth pursuing, one line each, from the start of the project

1. **DENV3 Ecuador 2024–26:** a single lineage that began about 2021 (2020.1–2022.4); obtain Colombian, Peruvian and Ecuadorian genomes from 2017–22 to find its source.
2. **DENV1 into China:** about eight separate introductions from Philippine-like virus; redo with a dated discrete-trait model to estimate the route and timing of each.
3. **DENV2 3′UTR 10435A>G:** the cleanest independent rise; predict its effect on RNA structure and test it in a replicon or reporter assay.
4. **DENV3 2022 lineage replacement (I380T, D392E, I71V):** date the 3III_B.3.2 family and compare its growth with sister lineages.
5. **DENV1 19-nt 3′UTR deletion in 22 countries:** model its RNA structure and test replication in cell culture.
6. **DENV2 NS5 S429C (Brazil):** a clean, recent sweep; follow it in new sequences.
7. **São Paulo 2026 DENV1 E 202–204 motif:** date the cluster and test antibody binding.
8. **Southeast Asia NS1 excess of protein-changing rare variants (+0.171, 2020–26):** check raw reads and whether it coincides with lineage arrivals.
9. **Capsid silent-site constraint in all four serotypes:** compare with known RNA structure coordinates and test with synonymous mutants.
10. **Uniform purifying selection (protein-changing mutations about 20× slower than silent):** extend to a per-gene model with BEAST-based rates.
11. **Lineage number as the driver of diversity (ρ = 0.63):** use it as an early-warning indicator; test with case-count data.
12. **Serotype turnover after sampling correction (DENV2 leading, DENV4 declining):** test the decline of DENV4 with a model that includes sampling effort.
13. **DENV4 prM 1-nt deletion and insertion pair in Paraguay (61 genomes):** check raw reads for sequencing error before pursuing.
14. **DENV1 NS5 frameshift candidate in Brazil (8507 delC, 54 genomes):** check raw reads and for a compensating indel.
15. **Candidate Asian variants (89 isolated coding candidates, 2 convergent hypotheses):** these are lead lists, not findings; prioritise only after literature and structure checks.

Where things are: `EMERGENT_MUTATIONS/out/EMERGENT_tiered_all.csv` and `EMERGENT_tiered_shortlist.csv` (full annotation), `GENOME_FEATURES/out/indel_curated.csv` (deletions), `sea_sa_and_gene_analysis/sea_sa_validated_shortlist.csv` (Asian list).
