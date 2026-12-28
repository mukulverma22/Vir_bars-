# Dengue country-specific SNPs - findings in simple terms

Source: the four files `DENV1..4_lollipop_38_passed_min5_qc_clean.html` (1,077 SNPs: DENV1 375, DENV2 374, DENV3 138, DENV4 190).
Positions use the NCBI RefSeq genomes NC_001477 (DENV1), NC_001474 (DENV2), NC_001475 (DENV3), NC_002640 (DENV4); every reference base in the files matched. Gene, codon and amino-acid effects were computed by me from those genomes, they are not in the HTML files.
Companion table with the same explained rows: `country_specific_snps_annotated.csv`.

## How to read this

- **SNP** = a single-letter change in the virus's RNA relative to the reference genome. **Country-specific** here means the same change was reported in only one country (for that serotype) among the 38 countries with enough data; each SNP needed at least 5 genomes.
- **Silent (synonymous)** changes leave the protein alone. **Protein-changing (non-synonymous)** changes swap one amino acid.
- **Lineage / genotype** = the branch of the virus family tree the genomes belong to.
- Percentages are the share of that country's genomes (for that serotype) carrying the change.

### Genes in one line

| Gene | What it does |
|---|---|
| C | capsid: packages the RNA |
| prM / M | membrane protein; helps the virus particle mature |
| E | envelope: sits on the surface, attaches to cells, main target of antibodies (domain III is the key antibody/receptor region; the fusion loop, aa 98-109, lets it enter cells) |
| NS1 | helps the virus replicate and evade immunity; shows up in blood tests |
| NS2A, NS2B, NS4A, 2K, NS4B | membrane-bound helper proteins that build the replication factory and dampen the host immune response |
| NS3 | protease (cuts the viral protein into pieces) plus helicase (unwinds RNA) |
| NS5 | the virus's copying enzyme: methyltransferase (N-terminal, caps RNA) plus polymerase (rest) |
| 5' / 3' UTR | non-coding ends of the genome; control copying and translation |

## Part A. The most important findings

**1. The single biggest signal is in Brazilian DENV1: E protein A369E.**
Position 2040 (C>A) is carried by **612 of 4,402** Brazilian DENV1 genomes (13.9%), sampled 2019-2024, all genotype V lineage 1V_E.1. It changes alanine to glutamate at E position 369, in the domain-III region of the surface protein, a part that antibodies and cell receptors engage. This is the best-supported change in the entire dataset. Whether it affects immunity or spread is not tested here; it is a lead to follow up.

**2. Brazil's NS5 gene has a tight cluster of 23 changes in 300 letters.**
In DENV1 Brazil, 23 SNPs sit between positions 7592 and 7881 (NS5 aa 7-103, the methyltransferase end). A random scatter would put about 15 in a window like that, so this is a real excess (permutation p = 0.001). Most are rare (median 0.16% of genomes, about 7 genomes each) and come from 2022-2024. Many separate rare changes in one short stretch can mean a spot that tolerates change - or a sequencing/primer artefact. Check the read data before reading biology into it.

**3. NS2A collects more changes than its size predicts, in three serotypes independently.**
NS2A holds 1.6-1.8x the expected number of SNPs in DENV1, DENV2 and DENV4 (p = 0.0002, 0.0009, 0.007). Brazil DENV1 (33 vs 15 expected) and Brazil DENV2 (14 vs 7; a 13-SNP cluster at NS2A aa 40-121) lead it. NS5 is also over-represented in DENV1 (125 vs 94 expected). One reading: NS2A and the NS5 methyltransferase end tolerate change more than other regions.

**4. NS3, NS4B and the fusion loop are the most protected.**
Only 41-44% of the SNPs in NS3 (both parts) and NS4B change the protein, compared with 66-69% in NS2A and the NS5 polymerase. The E fusion loop (aa 98-109) has 3 SNPs and all are silent. Parts of the virus that cannot afford protein changes show mostly silent ones.

**5. Some countries' 'unique' lists are really one clone.**
Malaysia and Senegal DENV2 carry 72 and 52 SNPs, but each list is a single block carried by the same 28 and 18 genomes. They are sylvatic (forest-cycle) genotype VI. They hit **17 of the same codons** in both countries, which shows they are lineage markers of that old branch, not country adaptation. India DENV1 (two SNPs) and India DENV2 (two SNPs) are also each one clone.

**6. Other countries show many independent changes instead.**
Brazil DENV1 has 242 SNPs in 183 separate groups (largest group 8). Brazil DENV2 has 107 in 89 groups. These look like gradual accumulation across a very large epidemic (4,402 and 2,463 genomes), not a single event.

**7. Brazil's recent expansion dominates the recent signal.**
Of Brazil's SNPs, 158 of 242 (DENV1), 75 of 107 (DENV2) and 11 of 14 (DENV3) occur only in genomes from 2022 or later. The strongest DENV3 signal is NS5 E819G in 144 of 523 Brazilian genomes (27.5%), 2024-2026, lineage 3III_B.3.2: a fast-growing branch. Saudi Arabia DENV2 (10 SNPs) and Ecuador DENV3 (10 SNPs) are also entirely from genomes sampled 2022 or later.

**8. Some countries are almost entirely one outbreak lineage.**
A single SNP covers 100% of Central African Republic DENV2 (NS1 K341N, 56/56 genomes, 2024, 2II_F.1.1) and 100% of Paraguay DENV4 (NS2A V104V silent, 63/63, 4II_B.1.1). Mali DENV2 NS3 G144G 84%, New Caledonia DENV2 NS5 E289A 76%, Saudi Arabia DENV3 NS5 V124V 75% (3III_B.3). When one change is in nearly every genome, the country was sampled from one introduction.

**9. 45 codons were changed in more than one country: possible convergence.**
Examples: DENV1 NS5 aa 251 (Mexico Y251F in 35 genomes, Brazil Y251H), DENV1 E aa 89 (Thailand N89H in 35 genomes, China N89I), DENV3 NS2B aa 91 (Ecuador silent in 44 genomes, Thailand T91S). Different letters hitting the same codon in different countries may mean a tolerant or selected spot - but codon third-position sites mutate easily anyway, so treat these as candidates. Two positions recur in three serotypes at the same numeric spot: NS5 aa 44 (DENV1/2/3) and NS2A aa 65 (DENV2/3/4); the numeric match is approximate because I did not align the serotypes.

**10. The 'unique' count depends strongly on which reference genome is used and how much was sequenced.**
All changes are measured against one RefSeq genome per serotype, so countries whose circulating genotype sits far from it show many SNPs. DENV4 is highest: Thailand 200, Indonesia 171, Vietnam 148 SNPs per 1,000 genomes, versus DENV1 Brazil 55 and DENV2 Brazil 43. Much of Thailand DENV4/DENV3 and Vietnam DENV1 comes from old (1990s-2000s) genomes. SNP count also rises with genomes sequenced (Spearman 0.56).

**11. Warning: a share of these SNPs may be technical artefacts.**
Only 22% are transitions (A<->G, C<->T), which normally dominate real virus evolution. That share does not rise with SNP frequency (27% for SNPs under 1% of genomes, 19% for those at 30%+; sylvatic clones excluded). Ten SNPs create a premature stop codon in an essential protein, e.g. DENV4 India NS1 L324* in 33% of genomes. DENV1 Singapore position 14 (5' UTR) is in 39% of genomes at the very first bases of the genome, a typical trimming-artefact spot. 43% of all SNPs (464) are within one genome of the 5-genome cut-off. Real signals exist (54% fall on third codon positions, and protein-changing share varies by gene), but validate individual SNPs against raw reads before using them.

**12. 'Site status' separates two kinds of SNP.**
Of coding SNPs, 'Multi_Allelic_Site' ones (762) are mostly codon-third-position changes (69%) and only 46% change the protein; 'Untouched_Site' ones (268) are mostly first/second positions and 87% change the protein. The HTML files do not define the labels, so I read it as: multi-allelic sites mutate repeatedly in the global data, untouched sites only here.

## Part B. South Asia (India, Bangladesh, Pakistan, Sri Lanka)

No other South Asian countries pass the filters. 31 SNPs in total; 9 in NS5; half of the coding SNPs are silent. Small sample sizes (44-211 genomes per serotype) mean these are descriptive only.

| Country | Serotype | Genes hit | Main lineage | In plain words |
|---|---|---|---|---|
| India | DENV1 | C 1, NS1 1 | 1III_B | C N90I and NS1 V25V come from the same 8 genomes (genotype III, 2016): one small clone. |
| India | DENV2 | NS2A 1, NS4B 1, 3' UTR 1, NS5 1 | 2II_A.2.1 | 4 SNPs; two silent ones (NS2A, NS4B) are the same 6 genomes (2II_A.2.1, 2016-21). NS5 K841R and a 3'UTR change are separate. |
| India | DENV3 | NS3 1, NS5 1, prM 1 | 3III_B.3 | 3 SNPs in recent 3III_B.3 genomes (2022-25), including NS3 D392E in 11%. |
| India | DENV4 | NS2A 2, NS1 2, E 1, NS3 1 | 4I_B.1 | 6 SNPs, 5 at 33-50% of genomes, from one 4I_B.1 clone; includes a doubtful NS1 stop. |
| Bangladesh | DENV2 | NS5 1, E 1 | 2II_F.1.1 | E M401I and NS5 L850W in recent 2023-25 2II_F.1.1 genomes. |
| Bangladesh | DENV3 | NS5 2, E 1 | NA | Two silent changes (E, NS5) in the same 2002 genomes; NS5 T243T in 3I_A.2 (2021). |
| Pakistan | DENV2 | NS5 1 | 2II_F.1.1 | One change, NS5 E433D, in 2024 2II_F.1.1 genomes. |
| Sri Lanka | DENV2 | prM 3, NS3 1, NS2B 1 | 2II_F.1.1 | 3 changes within 9 letters of prM (A47S, L49Q, L49L) in 2II_F.1.1 (2018-19), two of them in nearly the same genomes; 2 silent changes in NS2B/NS3. |
| Sri Lanka | DENV3 | NS5 3, C 1, NS1 1 | 3I_A.1.1 | NS5 R236R (60% of genomes) and E252G (30%) mark genotype I lineage 3I_A.1.1 (2017-23), the strongest South Asian signal. Older 3III genomes (1989, 1997) carry NS1 E173D and NS5 E500D. |

Across South Asia: DENV2 recent lineage 2II_F.1.1 touches NS5 in three countries (India K841R, Bangladesh L850W, Pakistan E433D; the first two only 9 aa apart) - suggestive of regional spread but only three data points.

## Part C. Every country, in one line

### DENV1

| Country | SNPs | Genomes | Years | Share that change the protein | Top genes | Pattern |
|---|---|---|---|---|---|---|
| Brazil | 242 | 4402 | 1986-2026 | 73% | NS5 91, E 40, NS2A 33 | many independent low-level changes |
| Vietnam | 47 | 1063 | 2005-2019 | 41% | NS5 14, E 8, NS3 6 | many independent low-level changes |
| China | 20 | 712 | 2014-2024 | 87% | NS3 5, 3' UTR 4, NS1 4 | many independent low-level changes |
| Thailand | 8 | 222 | 1992-2012 | 50% | NS5 2, NS3 2, E 1 | mostly independent |
| Indonesia | 7 | 77 | 2007-2024 | 57% | NS5 2, NS4A 2, C 1 | a mix of a few clones |
| Colombia | 6 | 79 | 1998-2024 | 25% | 3' UTR 2, prM 1, NS2A 1 | mostly independent |
| Peru | 6 | 168 | 2021-2024 | 50% | NS5 3, NS2A 2, E 1 | mostly independent |
| Puerto Rico | 5 | 242 | 2020-2022 | 60% | NS5 2, E 1, NS4B 1 | mostly independent |
| Philippines | 5 | 96 | 2014-2020 | 60% | NS2B 2, NS1 1, NS4A 1 | a mix of a few clones |
| Mexico | 4 | 141 | 2006-2023 | 75% | NS5 2, E 1, NS4A 1 | mostly independent |
| United States | 4 | 103 | 1987-1998 | 25% | NS3 2, prM 1, E 1 | a mix of a few clones |
| Singapore | 3 | 187 | 2011-2016 | 50% | 5' UTR 1, prM 1, NS5 1 | mostly independent |
| Somalia | 3 | 14 | 2022-2023 | 33% | NS5 1, E 1, NS3 1 | a mix of a few clones |
| New Caledonia | 2 | 63 | 2009-2012 | 50% | NS5 2 | mostly independent |
| Cambodia | 2 | 182 | 2026-2026 | 50% | NS5 1, NS3 1 | mostly independent |
| India ★ | 2 | 62 | 2016-2016 | 50% | C 1, NS1 1 | a mix of a few clones |
| Laos | 1 | 55 | 2008-2010 | 100% | E 1 | mostly independent |
| El Salvador | 1 | 28 | 2022-2024 | 0% | NS3 1 | mostly independent |
| Ecuador | 1 | 60 | 2023-2025 | 100% | NS5 1 | mostly independent |
| Nicaragua | 1 | 64 | 2011-2012 | 100% | E 1 | mostly independent |
| Togo | 1 | 43 | 2024-2024 | 100% | prM 1 | mostly independent |
| Saudi Arabia | 1 | 236 | 2023-2023 | 0% | NS2A 1 | mostly independent |
| Paraguay | 1 | 21 | 2015-2017 | 100% | NS2A 1 | mostly independent |
| Kenya | 1 | 19 | 2022-2022 | 100% | NS5 1 | mostly independent |
| Venezuela | 1 | 75 | 2005-2006 | 0% | 3' UTR 1 | mostly independent |

### DENV2

| Country | SNPs | Genomes | Years | Share that change the protein | Top genes | Pattern |
|---|---|---|---|---|---|---|
| Brazil | 107 | 2463 | 1999-2026 | 77% | NS3 22, NS5 21, E 19 | many independent low-level changes |
| Malaysia | 72 | 28 | 2008-2024 | 31% | NS3 17, NS5 17, NS2A 9 | one clone (all SNPs come from the same few genomes) |
| Senegal | 52 | 18 | 1990-2023 | 42% | NS5 14, E 8, NS3 7 | one clone (all SNPs come from the same few genomes) |
| China | 37 | 569 | 2014-2025 | 80% | NS5 14, E 8, NS1 5 | a mix of a few clones |
| Thailand | 12 | 362 | 2001-2012 | 58% | NS5 3, NS3 2, prM 2 | mostly independent |
| Saudi Arabia | 10 | 796 | 2023-2024 | 56% | NS3 3, E 2, NS2A 2 | mostly independent |
| United States | 9 | 320 | 1992-2022 | 56% | NS2A 2, NS5 2, NS2B 1 | mostly independent |
| Vietnam | 8 | 455 | 1999-2023 | 38% | NS5 4, prM 2, NS2B 1 | mostly independent |
| Peru | 7 | 179 | 2019-2024 | 86% | NS3 2, E 2, NS2A 1 | mostly independent |
| Nicaragua | 6 | 241 | 2004-2018 | 100% | 5' UTR 4, NS3 1, NS1 1 | a mix of a few clones |
| Ecuador | 6 | 232 | 2014-2025 | 50% | NS3 3, NS5 2, NS2B 1 | mostly independent |
| Singapore | 5 | 192 | 2011-2014 | 0% | NS1 2, E 1, 5' UTR 1 | mostly independent |
| Réunion | 5 | 814 | 2024-2024 | 80% | NS2A 1, E 1, NS5 1 | mostly independent |
| Costa Rica | 5 | 58 | 2023-2024 | 80% | NS5 2, NS3 2, NS2B 1 | a mix of a few clones |
| Sri Lanka ★ | 5 | 211 | 2017-2019 | 40% | prM 3, NS3 1, NS2B 1 | mostly independent |
| India ★ | 4 | 106 | 2014-2023 | 33% | NS2A 1, NS4B 1, 3' UTR 1 | mostly independent |
| Mexico | 3 | 61 | 2022-2023 | 100% | 3' UTR 2, C 1 | mostly independent |
| Philippines | 3 | 56 | 2015-2019 | 0% | NS3 2, 3' UTR 1 | mostly independent |
| Colombia | 3 | 139 | 2000-2023 | 67% | NS5 1, NS1 1, NS2A 1 | mostly independent |
| Cambodia | 2 | 119 | 2007-2022 | 50% | NS1 1, prM 1 | mostly independent |
| Bangladesh ★ | 2 | 67 | 2023-2025 | 100% | NS5 1, E 1 | mostly independent |
| Indonesia | 2 | 69 | 2007-2008 | 50% | NS1 1, NS5 1 | a mix of a few clones |
| Central African Republic | 1 | 56 | 2024-2024 | 100% | NS1 1 | mostly independent |
| New Caledonia | 1 | 38 | 2018-2020 | 100% | NS5 1 | mostly independent |
| Mali | 1 | 32 | 2024-2024 | 0% | NS3 1 | mostly independent |
| Puerto Rico | 1 | 72 | 2023-2024 | 0% | E 1 | mostly independent |
| Solomon Islands | 1 | 6 | 2023-2024 | 100% | E 1 | mostly independent |
| Somalia | 1 | 8 | 2023-2023 | 0% | NS1 1 | mostly independent |
| Cuba | 1 | 8 | NA | 100% | NS3 1 | mostly independent |
| Pakistan ★ | 1 | 44 | 2024-2024 | 100% | NS5 1 | mostly independent |
| Laos | 1 | 93 | 2019-2019 | 0% | 3' UTR 1 | mostly independent |

### DENV3

| Country | SNPs | Genomes | Years | Share that change the protein | Top genes | Pattern |
|---|---|---|---|---|---|---|
| Thailand | 34 | 624 | 1973-2017 | 59% | NS5 8, E 7, prM 6 | many independent low-level changes |
| Philippines | 16 | 182 | 2008-2020 | 36% | NS5 5, NS2A 2, C 2 | a mix of a few clones |
| Brazil | 14 | 523 | 2006-2026 | 57% | NS5 7, NS2A 3, E 1 | mostly independent |
| Ecuador | 10 | 88 | 2022-2026 | 30% | NS3 3, NS4A 2, NS2B 1 | mostly independent |
| Sri Lanka ★ | 5 | 88 | 1989-2023 | 80% | NS5 3, C 1, NS1 1 | mostly independent |
| Nicaragua | 5 | 168 | 2009-2013 | 80% | NS1 2, NS5 2, NS2B 1 | mostly independent |
| Saudi Arabia | 4 | 28 | 2023-2024 | 67% | NS5 1, E 1, NS4B 1 | mostly independent |
| Cambodia | 4 | 86 | 2000-2026 | 33% | NS5 2, 3' UTR 1, NS2A 1 | mostly independent |
| Mexico | 4 | 46 | 2022-2023 | 100% | NS5 3, 3' UTR 1 | mostly independent |
| Indonesia | 4 | 80 | 2007-2022 | 75% | NS2A 1, NS3 1, NS4B 1 | a mix of a few clones |
| United States | 3 | 498 | 2022-2024 | 100% | NS3 1, NS4B 1, 3' UTR 1 | mostly independent |
| New Caledonia | 3 | 45 | 2014-2017 | 67% | NS2B 1, NS5 1, E 1 | mostly independent |
| Puerto Rico | 3 | 141 | 1999-2006 | 67% | NS5 2, NS1 1 | mostly independent |
| India ★ | 3 | 109 | 2022-2025 | 67% | NS3 1, NS5 1, prM 1 | mostly independent |
| Malaysia | 3 | 22 | 2019-2020 | 67% | NS3 1, 2K 1, NS5 1 | mostly independent |
| Bangladesh ★ | 3 | 45 | 2002-2021 | 0% | NS5 2, E 1 | mostly independent |
| Peru | 2 | 97 | 2002-2009 | 50% | E 1, NS4B 1 | mostly independent |
| Vietnam | 2 | 60 | 2006-2012 | 50% | NS5 1, NS3 1 | mostly independent |
| China | 2 | 122 | 2013-2014 | 100% | 3' UTR 1, NS3 1 | mostly independent |
| Cuba | 2 | 92 | 2023-2023 | 50% | E 1, NS5 1 | mostly independent |
| Singapore | 2 | 61 | 2005-2005 | 50% | NS5 1, C 1 | mostly independent |
| Colombia | 2 | 67 | 2014-2024 | 0% | NS4A 1, E 1 | mostly independent |
| Venezuela | 2 | 116 | 2003-2007 | 50% | E 2 | mostly independent |
| Somalia | 2 | 7 | 2023-2023 | 0% | NS3 1, NS5 1 | a mix of a few clones |
| Réunion | 1 | 25 | 2020-2020 | 100% | 2K 1 | mostly independent |
| Senegal | 1 | 12 | 2018-2018 | 100% | NS5 1 | mostly independent |
| Cote d'Ivoire | 1 | 52 | 2024-2024 | 0% | 3' UTR 1 | mostly independent |
| Mali | 1 | 28 | 2023-2023 | 100% | NS1 1 | mostly independent |

### DENV4

| Country | SNPs | Genomes | Years | Share that change the protein | Top genes | Pattern |
|---|---|---|---|---|---|---|
| Thailand | 118 | 591 | 1977-2024 | 36% | NS5 28, NS3 22, E 17 | a mix of a few clones |
| Indonesia | 20 | 117 | 2010-2020 | 40% | NS1 5, NS3 4, NS5 3 | a mix of a few clones |
| Vietnam | 16 | 108 | 2013-2019 | 82% | 3' UTR 5, NS1 3, C 2 | a mix of a few clones |
| Brazil | 11 | 69 | 2010-2015 | 9% | NS5 3, NS2A 1, C 1 | a mix of a few clones |
| Trinidad and Tobago | 7 | 8 | 2012-2014 | 57% | NS5 3, NS4B 2, NS2A 1 | one clone (all SNPs come from the same few genomes) |
| India ★ | 6 | 46 | 1961-2021 | 33% | NS2A 2, NS1 2, E 1 | mostly independent |
| Puerto Rico | 5 | 28 | 1994-1995 | 20% | NS3 3, E 1, C 1 | one clone (all SNPs come from the same few genomes) |
| Paraguay | 2 | 63 | 2018-2020 | 0% | NS2A 1, E 1 | mostly independent |
| China | 2 | 57 | 2010-2015 | 100% | NS2A 1, E 1 | mostly independent |
| Venezuela | 2 | 47 | 1998-2000 | 0% | E 1, NS5 1 | a mix of a few clones |
| Mexico | 1 | 16 | 2023-2023 | 100% | NS5 1 | mostly independent |

## Part D. Every SNP, explained

One row per SNP. 'Seen in' = genomes with the SNP / genomes from that country. ★ = South Asia.

### DENV1 - Brazil (242 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 133 C>T | C | 6/4402 (0.14%) | 2022, 2023 | 1V_E.1 | silent change: F stays F (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 303 G>C | C | 19/4402 (0.43%) | 2023, 2024 | 1V_D.1.1/1V_E.1/1V_F | changes the protein: G70 becomes A; recent genomes only (2022 or later) |
| 305 T>G | C | 11/4402 (0.25%) | 2023, 2024 | 1V_D.1.1/1V_E.1/1V_F | changes the protein: S71 becomes A; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 306 C>A | C | 10/4402 (0.23%) | 2023, 2024 | 1V_D.1.1/1V_E.1/1V_F | would cut the C protein short at position 71 (a 'stop' signal) - probably a sequencing/assembly error; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 307 A>C | C | 9/4402 (0.2%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | silent change: S stays S (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 308 T>A | C | 7/4402 (0.16%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: F72 becomes I; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 309 T>A | C | 9/4402 (0.2%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: F72 becomes Y; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 310 C>G | C | 7/4402 (0.16%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: F72 becomes L; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 313 G>C | C | 7/4402 (0.16%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: K73 becomes N; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 324 C>A | C | 29/4402 (0.66%) | 2024 | 1V_D.1.1/1V_E.1 | changes the protein: A77 becomes E; recent genomes only (2022 or later) |
| 408 T>C | C | 5/4402 (0.11%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: L105 becomes P; rare: just above the 5-genome cut-off; recent genomes only (2022 or later); same codon also changed in Vietnam |
| 553 G>A | prM (pr part) | 12/4402 (0.27%) | 2022, 2023 | 1V_E.1 | changes the protein: M39 becomes I; recent genomes only (2022 or later) |
| 892 G>T | prM (pr part) | 13/4402 (0.3%) | 2022, 2023, 2024 | 1V_E.1 | silent change: G stays G (protein unchanged); recent genomes only (2022 or later) |
| 968 G>A | E (E domain I) | 5/4402 (0.11%) | 2022, 2023, 2024 | 1V_E.1/1V_F | changes the protein: V12 becomes M; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1340 A>C | E (E domain I) | 8/4402 (0.18%) | 2024 | 1V_E.1 | changes the protein: K136 becomes Q; recent genomes only (2022 or later) |
| 1378 G>C | E (E domain I) | 5/4402 (0.11%) | 2022, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: Q148 becomes H; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1402 A>T | E (E domain I) | 33/4402 (0.75%) | 2021, 2022, 2023, 2024, 2025 | 1V_D.1.1/1V_E.1/1V_F | silent change: T stays T (protein unchanged); travels with 1 other SNP in the same genomes |
| 1418 G>T | E (E domain I) | 5/4402 (0.11%) | 2021, 2022, 2023 | 1V_E.1 | changes the protein: A162 becomes S; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 1453 A>G | E (E domain I) | 7/4402 (0.16%) | 2022, 2024, 2026 | 1V_E.1 | changes the protein: I173 becomes M; recent genomes only (2022 or later) |
| 1480 A>G | E (E domain I) | 8/4402 (0.18%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | silent change: T stays T (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later); same codon also changed in Nicaragua |
| 1483 G>T | E (E domain I) | 54/4402 (1.23%) | 2023, 2024, 2025 | 1V_E.1 | changes the protein: L183 becomes F; recent genomes only (2022 or later) |
| 1500 C>G | E (E domain I) | 6/4402 (0.14%) | 2020, 2021, 2023 | 1V_A | changes the protein: T189 becomes R; rare: just above the 5-genome cut-off; same codon also changed in Vietnam |
| 1576 A>C | E (E domain II) | 6/4402 (0.14%) | 2023 | 1V_A | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1655 A>G | E (E domain II) | 5/4402 (0.11%) | 2022 | 1V_A/1V_E.1 | changes the protein: K241 becomes E; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1669 A>C | E (E domain II) | 5/4402 (0.11%) | 2023, 2024, 2025 | 1V_E.1 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1797 A>C | E (E domain I) | 10/4402 (0.23%) | 2022 | 1V_E.1 | changes the protein: K288 becomes T; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 1799 A>T | E (E domain I) | 10/4402 (0.23%) | 2022 | 1V_E.1 | changes the protein: M289 becomes L; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 1800 T>C | E (E domain I) | 12/4402 (0.27%) | 2022 | 1V_E.1 | changes the protein: M289 becomes T; recent genomes only (2022 or later) |
| 1801 G>C | E (E domain I) | 6/4402 (0.14%) | 2022 | 1V_E.1 | changes the protein: M289 becomes I; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1802 G>T | E (E domain I) | 6/4402 (0.14%) | 2022 | 1V_E.1 | changes the protein: D290 becomes Y; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 1805 A>G | E (E domain I) | 6/4402 (0.14%) | 2022 | 1V_E.1 | changes the protein: K291 becomes E; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 1807 A>C | E (E domain I) | 6/4402 (0.14%) | 2022 | 1V_E.1 | changes the protein: K291 becomes N; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 1808 C>A | E (E domain I) | 5/4402 (0.11%) | 2022 | 1V_E.1 | changes the protein: L292 becomes M; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 1811 A>C | E (E domain I) | 6/4402 (0.14%) | 2022 | 1V_E.1 | changes the protein: I293 becomes L; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 1899 T>G | E (E domain III) | 6/4402 (0.14%) | 2014, 2018 | 1V_E.1/1V_F | changes the protein: V322 becomes G; rare: just above the 5-genome cut-off |
| 1925 G>A | E (E domain III) | 5/4402 (0.11%) | 2021, 2024 | 1V_E.1 | changes the protein: A331 becomes T; rare: just above the 5-genome cut-off |
| 1946 T>C | E (E domain III) | 5/4402 (0.11%) | 2013, 2022 | 1V_A | changes the protein: S338 becomes P; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 1960 G>T | E (E domain III) | 10/4402 (0.23%) | 2020, 2022 | 1V_A/1V_F | changes the protein: E342 becomes D |
| 2040 C>A | E (E domain III) | 612/4402 (13.9%) | 2019...2024 | 1V_E.1 | changes the protein: A369 becomes E |
| 2102 A>T | E (E domain III) | 26/4402 (0.59%) | 2022 | 1V_A/1V_D.1.1/1V_E.1/1V_F | changes the protein: S390 becomes C; recent genomes only (2022 or later) |
| 2107 G>C | E (E domain III) | 28/4402 (0.64%) | 2022 | 1V_A/1V_D.1.1/1V_E.1/1V_F | changes the protein: W391 becomes C; recent genomes only (2022 or later) |
| 2111 A>C | E (E domain III) | 28/4402 (0.64%) | 2022 | 1V_A/1V_D.1.1/1V_E.1/1V_F | changes the protein: K393 becomes Q; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 2112 A>T | E (E domain III) | 28/4402 (0.64%) | 2021, 2022 | 1V_A/1V_E.1/1V_F | changes the protein: K393 becomes M; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 2113 G>T | E (E domain III) | 26/4402 (0.59%) | 2021, 2022 | 1V_A/1V_E.1/1V_F | changes the protein: K393 becomes N; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 2179 G>T | E (E stem/membrane anchor) | 9/4402 (0.2%) | 2022, 2023, 2024 | 1V_E.1 | silent change: L stays L (protein unchanged); recent genomes only (2022 or later) |
| 2222 A>T | E (E stem/membrane anchor) | 16/4402 (0.36%) | 2022, 2023, 2024 | 1V_E.1 | changes the protein: T430 becomes S; recent genomes only (2022 or later); same codon also changed in Somalia |
| 2272 T>A | E (E stem/membrane anchor) | 27/4402 (0.61%) | 2019, 2021, 2022, 2023 | 1V_E.1/1V_F | silent change: V stays V (protein unchanged) |
| 2305 A>G | E (E stem/membrane anchor) | 30/4402 (0.68%) | 2020...2025 | 1V_D.1/1V_D.1.1 | changes the protein: I457 becomes M; travels with 1 other SNP in the same genomes; same codon also changed in Vietnam |
| 2309 A>G | E (E stem/membrane anchor) | 7/4402 (0.16%) | 2023, 2024 | 1V_E.1 | changes the protein: I459 becomes V; recent genomes only (2022 or later) |
| 2360 T>G | E (E stem/membrane anchor) | 7/4402 (0.16%) | 2023 | 1V_D.1.1 | changes the protein: S476 becomes A; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 2362 A>T | E (E stem/membrane anchor) | 6/4402 (0.14%) | 2022, 2024 | 1V_D.1.1/1V_E.1 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 2394 T>A | E (E stem/membrane anchor) | 5/4402 (0.11%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: L487 becomes Q; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 2404 A>T | E (E stem/membrane anchor) | 14/4402 (0.32%) | 2023, 2024, 2025 | 1V_E.1 | silent change: G stays G (protein unchanged); recent genomes only (2022 or later) |
| 2506 A>G | NS1 | 8/4402 (0.18%) | 2022, 2023 | 1V_E.1 | silent change: T stays T (protein unchanged); recent genomes only (2022 or later) |
| 2572 G>C | NS1 | 9/4402 (0.2%) | 2022 | 1V_D.1.1 | changes the protein: E51 becomes D; recent genomes only (2022 or later) |
| 2666 G>C | NS1 | 12/4402 (0.27%) | 2022, 2023, 2024 | 1V_E.1 | changes the protein: D83 becomes H; recent genomes only (2022 or later) |
| 2770 C>G | NS1 | 10/4402 (0.23%) | 2014, 2015 | 1V_F | changes the protein: S117 becomes R; travels with 3 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Vietnam |
| 2851 T>A | NS1 | 32/4402 (0.73%) | 2019, 2020, 2021, 2022, 2023 | 1V_A/1V_E.1 | silent change: P stays P (protein unchanged) |
| 2857 C>A | NS1 | 16/4402 (0.36%) | 1986...2, NA | 1V/1V_H/NA | changes the protein: N146 becomes K; travels with 5 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 3067 C>G | NS1 | 12/4402 (0.27%) | 1996...2002 | NA | silent change: S stays S (protein unchanged); travels with 5 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 3360 G>A | NS1 | 5/4402 (0.11%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: R314 becomes K; rare: just above the 5-genome cut-off; recent genomes only (2022 or later); same codon also changed in China |
| 3394 A>T | NS1 | 70/4402 (1.59%) | 2021, 2022, 2023, 2024, 2025 | 1V_E.1 | silent change: G stays G (protein unchanged) |
| 3495 G>C | NS2A | 8/4402 (0.18%) | 2022, 2023 | 1V_E.1 | changes the protein: S7 becomes T; recent genomes only (2022 or later) |
| 3527 A>T | NS2A | 16/4402 (0.36%) | 2012, 2021, 2022, 2023 | 1V_A | changes the protein: M18 becomes L |
| 3562 A>T | NS2A | 67/4402 (1.52%) | 2021...2026 | 1V_E/1V_E.1 | changes the protein: R29 becomes S; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 3568 G>A | NS2A | 19/4402 (0.43%) | 2021, 2024 | 1V_E.1/1V_E.2 | changes the protein: M31 becomes I |
| 3569 C>G | NS2A | 52/4402 (1.18%) | 2022, 2024 | 1V_E/1V_E.1 | changes the protein: L32 becomes V; recent genomes only (2022 or later) |
| 3620 A>T | NS2A | 6/4402 (0.14%) | 2023, 2024 | 1V_D.1.1 | changes the protein: T49 becomes S; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3641 C>G | NS2A | 26/4402 (0.59%) | 2024, 2025 | 1V_D.1.1/1V_E.1 | changes the protein: L56 becomes V; recent genomes only (2022 or later) |
| 3654 T>C | NS2A | 6/4402 (0.14%) | 2018, 2022, 2023 | 1V_A/1V_D.1.1 | changes the protein: V60 becomes A; rare: just above the 5-genome cut-off |
| 3655 T>A | NS2A | 8/4402 (0.18%) | 2021, 2023, 2024 | 1V_A/1V_D.1.1/1V_E.1 | silent change: V stays V (protein unchanged) |
| 3659 G>T | NS2A | 5/4402 (0.11%) | 2022 | 1V_D.1.1 | changes the protein: A62 becomes S; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3737 G>A | NS2A | 45/4402 (1.02%) | 2020, 2021, 2022, 2023, 2024 | 1V_E.1 | changes the protein: A88 becomes T |
| 3802 T>G | NS2A | 6/4402 (0.14%) | 2022 | 1V_D.1.1/1V_E.1 | changes the protein: S109 becomes R; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 3804 T>G | NS2A | 6/4402 (0.14%) | 2022 | 1V_D.1.1/1V_E.1 | changes the protein: L110 becomes R; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 3806 G>C | NS2A | 10/4402 (0.23%) | 2021, 2022 | 1V_A | changes the protein: V111 becomes L |
| 3806 G>T | NS2A | 7/4402 (0.16%) | 2018, 2022 | 1V_A/1V_D.1.1/1V_E.1 | changes the protein: V111 becomes L; travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 3813 C>A | NS2A | 10/4402 (0.23%) | 2022, 2023 | 1V_D.1.1/1V_E.1 | changes the protein: S113 becomes Y; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3816 T>G | NS2A | 7/4402 (0.16%) | 2022 | 1V_D.1.1/1V_E.1 | changes the protein: V114 becomes G; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 3819 A>C | NS2A | 7/4402 (0.16%) | 2022 | 1V_D.1.1/1V_E.1 | changes the protein: E115 becomes A; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 3822 T>G | NS2A | 9/4402 (0.2%) | 2022, 2023 | 1V_D.1.1/1V_E.1 | changes the protein: L116 becomes R; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3827 A>C | NS2A | 15/4402 (0.34%) | 2022, 2023 | 1V_D.1.1/1V_E.1 | changes the protein: N118 becomes H; recent genomes only (2022 or later) |
| 3832 C>A | NS2A | 15/4402 (0.34%) | 2022, 2023 | 1V_D.1.1/1V_E.1 | silent change: S stays S (protein unchanged); recent genomes only (2022 or later) |
| 3842 C>G | NS2A | 47/4402 (1.07%) | 2023 | 1V_E.1 | changes the protein: L123 becomes V; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3844 A>T | NS2A | 46/4402 (1.04%) | 2023 | 1V_E.1 | silent change: L stays L (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3866 A>G | NS2A | 13/4402 (0.3%) | 2018...2024 | 1V_D.1/1V_E.1 | changes the protein: I131 becomes V |
| 3939 T>C | NS2A | 11/4402 (0.25%) | 2025 | 1V_E.1 | changes the protein: V155 becomes A; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 3953 T>A | NS2A | 11/4402 (0.25%) | 2020, 2022 | 1V_A/1V_E.1 | changes the protein: S160 becomes T |
| 3977 A>T | NS2A | 22/4402 (0.5%) | 2023, 2024, 2025 | 1V_E.1 | changes the protein: M168 becomes L; recent genomes only (2022 or later) |
| 4008 T>G | NS2A | 25/4402 (0.57%) | 2022, 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: F178 becomes C; recent genomes only (2022 or later) |
| 4017 G>A | NS2A | 15/4402 (0.34%) | 2022, 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: C181 becomes Y; recent genomes only (2022 or later) |
| 4066 A>T | NS2A | 25/4402 (0.57%) | 2023, 2024 | 1V_E.1 | silent change: G stays G (protein unchanged); recent genomes only (2022 or later) |
| 4080 A>G | NS2A | 8/4402 (0.18%) | 2023, 2024 | 1V_E.1 | changes the protein: K202 becomes R; recent genomes only (2022 or later) |
| 4097 C>A | NS2A | 7/4402 (0.16%) | 2023, 2024 | 1V_E.1 | changes the protein: L208 becomes I; recent genomes only (2022 or later) |
| 4113 A>C | NS2A | 28/4402 (0.64%) | 2020, 2021, 2022, 2023 | 1V_A | changes the protein: K213 becomes T |
| 4141 C>A | NS2B | 36/4402 (0.82%) | 2013...2025 | 1V_A/1V_E/1V_E.1 | silent change: L stays L (protein unchanged) |
| 4243 A>T | NS2B | 10/4402 (0.23%) | 2023, 2024, 2025 | 1V_E/1V_E.1 | silent change: L stays L (protein unchanged); recent genomes only (2022 or later) |
| 4250 T>G | NS2B | 11/4402 (0.25%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: C41 becomes G; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 4252 T>A | NS2B | 9/4402 (0.2%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | would cut the NS2B protein short at position 41 (a 'stop' signal) - probably a sequencing/assembly error; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 4254 A>C | NS2B | 9/4402 (0.2%) | 2022, 2023, 2024 | 1V_A/1V_D.1.1/1V_E.1 | changes the protein: Y42 becomes S; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 4256 G>A | NS2B | 7/4402 (0.16%) | 2023, 2024 | 1V_D.1.1 | changes the protein: V43 becomes I; recent genomes only (2022 or later) |
| 4268 A>G | NS2B | 6/4402 (0.14%) | 2023 | 1V_A | changes the protein: S47 becomes G; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4356 T>C | NS2B | 8/4402 (0.18%) | 2020, 2022, 2023, 2024 | 1V_E.1 | changes the protein: V76 becomes A |
| 4405 T>A | NS2B | 11/4402 (0.25%) | 2016, 2025 | 1V_E.1/1V_F | changes the protein: D92 becomes E; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 4441 A>T | NS2B | 5/4402 (0.11%) | 2013, 2022 | 1V_A | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 4483 C>G | NS2B | 11/4402 (0.25%) | 2022, 2023, 2024 | 1V_D.1.1 | silent change: L stays L (protein unchanged); recent genomes only (2022 or later) |
| 4497 T>A | NS2B | 7/4402 (0.16%) | 2022, 2023 | 1V_E.1 | changes the protein: F123 becomes Y; recent genomes only (2022 or later) |
| 4700 C>G | NS3 (NS3 protease part) | 5/4402 (0.11%) | 2023, 2024 | 1V_E.1 | changes the protein: Q61 becomes E; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4707 A>G | NS3 (NS3 protease part) | 5/4402 (0.11%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: K63 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4862 A>G | NS3 (NS3 protease part) | 44/4402 (1.0%) | 2019...2026 | 1V_A/1V_D.1.1/1V_E.1 | changes the protein: T115 becomes A |
| 4864 C>A | NS3 (NS3 protease part) | 6/4402 (0.14%) | 2022, 2024 | 1V_A/1V_E.1 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4930 T>A | NS3 (NS3 protease part) | 5/4402 (0.11%) | 2025, 2026 | 1V_D.1.1 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4933 T>G | NS3 (NS3 protease part) | 7/4402 (0.16%) | 2023 | 1V_D.1.1 | silent change: P stays P (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 4990 A>C | NS3 (NS3 protease part) | 11/4402 (0.25%) | 2022, 2024, 2025, 2026 | 1V_E.1 | silent change: T stays T (protein unchanged); recent genomes only (2022 or later) |
| 5031 C>T | NS3 (NS3 protease part) | 9/4402 (0.2%) | 2020, 2023 | 1V_A/1V_E.1 | changes the protein: S171 becomes L |
| 5042 C>G | NS3 (NS3 protease part) | 7/4402 (0.16%) | 2023 | 1V_E.1 | changes the protein: P175 becomes A; recent genomes only (2022 or later); same codon also changed in Vietnam |
| 5042 C>A | NS3 (NS3 protease part) | 5/4402 (0.11%) | 2013, 2022 | 1V_A | changes the protein: P175 becomes T; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Vietnam |
| 5111 T>G | NS3 (NS3 helicase part) | 54/4402 (1.23%) | 2019, 2020, 2021, 2024 | 1V_D.1/1V_E.1 | changes the protein: S198 becomes A |
| 5146 C>A | NS3 (NS3 helicase part) | 18/4402 (0.41%) | 2023, 2024 | 1V_E.1 | silent change: V stays V (protein unchanged); recent genomes only (2022 or later) |
| 5237 C>T | NS3 (NS3 helicase part) | 19/4402 (0.43%) | 2023, 2024 | 1V_E.1 | changes the protein: P240 becomes S; recent genomes only (2022 or later) |
| 5563 C>G | NS3 (NS3 helicase part) | 69/4402 (1.57%) | 2021...2026 | 1V_D.1.1/1V_E/1V_E.1 | silent change: G stays G (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 5709 A>G | NS3 (NS3 helicase part) | 6/4402 (0.14%) | 2022 | 1V_D.1.1/1V_E.1 | changes the protein: K397 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 5886 C>G | NS3 (NS3 helicase part) | 9/4402 (0.2%) | 2019, 2022, 2024 | 1V_E.1 | changes the protein: A456 becomes G |
| 5907 G>A | NS3 (NS3 helicase part) | 6/4402 (0.14%) | 2014, 2015 | 1V_F | changes the protein: G463 becomes E; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 5908 A>C | NS3 (NS3 helicase part) | 6/4402 (0.14%) | 2014, 2015 | 1V_F | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 5909 A>T | NS3 (NS3 helicase part) | 6/4402 (0.14%) | 2014, 2015 | 1V_F | changes the protein: R464 becomes W; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 5929 C>G | NS3 (NS3 helicase part) | 15/4402 (0.34%) | 2019, 2024 | 1V_A/1V_D.1/1V_E.1 | silent change: G stays G (protein unchanged); travels with 1 other SNP in the same genomes |
| 6044 C>T | NS3 (NS3 helicase part) | 5/4402 (0.11%) | 2022, 2023 | 1V_E.1 | changes the protein: L509 becomes F; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 6190 G>C | NS3 (NS3 helicase part) | 11/4402 (0.25%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: Q557 becomes H; recent genomes only (2022 or later) |
| 6385 A>G | NS4A | 7/4402 (0.16%) | 2022, 2023, 2024 | 1V_E.1 | silent change: S stays S (protein unchanged); recent genomes only (2022 or later) |
| 6500 A>C | NS4A | 8/4402 (0.18%) | 2023, 2024, 2025 | 1V_E.1 | silent change: R stays R (protein unchanged); recent genomes only (2022 or later) |
| 6676 G>C | NS4A | 12/4402 (0.27%) | 2024, 2025 | 1V_E.1 | silent change: V stays V (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 6685 T>G | NS4A | 6/4402 (0.14%) | 2022, 2023, 2024 | 1V_E.1 | changes the protein: H103 becomes Q; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 6697 C>A | NS4A | 6/4402 (0.14%) | 2023, 2024 | 1V_D.1.1 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 6739 A>T | NS4A | 10/4402 (0.23%) | 1997, 2022, 2024 | 1V_E.1/NA | silent change: P stays P (protein unchanged) |
| 6790 G>T | 2K | 8/4402 (0.18%) | 2024, 2025, 2026 | 1V_E.1 | silent change: V stays V (protein unchanged); recent genomes only (2022 or later) |
| 6807 T>C | 2K | 16/4402 (0.36%) | 2022, 2023, 2024, 2025 | 1V_E.1 | changes the protein: M17 becomes T; recent genomes only (2022 or later) |
| 6868 G>T | NS4B | 6/4402 (0.14%) | 2023, 2024 | 1V_E.1 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 6992 A>G | NS4B | 71/4402 (1.61%) | 2021, 2022, 2023, 2024 | 1V_E.1 | changes the protein: T56 becomes A |
| 7005 C>T | NS4B | 9/4402 (0.2%) | 2021, 2022, 2023, 2024 | 1V_E.1 | changes the protein: T60 becomes I |
| 7017 T>C | NS4B | 5/4402 (0.11%) | 2023, 2024 | 1V_E.1 | changes the protein: I64 becomes T; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 7051 A>T | NS4B | 12/4402 (0.27%) | 2022, 2023 | 1V_A/1V_E.1 | silent change: I stays I (protein unchanged); recent genomes only (2022 or later) |
| 7060 A>C | NS4B | 6/4402 (0.14%) | 2023, 2024, 2025 | 1V_A/1V_D.1.1/1V_E.1 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 7094 A>C | NS4B | 13/4402 (0.3%) | 1996...2002 | 1V_H/NA | changes the protein: I90 becomes L; travels with 5 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 7114 C>A | NS4B | 24/4402 (0.55%) | 2019, 2021, 2022, 2023 | 1V_E.1/1V_F | silent change: A stays A (protein unchanged) |
| 7160 G>A | NS4B | 6/4402 (0.14%) | 2023 | 1V_E.1 | changes the protein: V112 becomes I; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 7264 A>T | NS4B | 5/4402 (0.11%) | 2021, 2022, 2023 | 1V_E.1 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 7479 T>A | NS4B | 6/4402 (0.14%) | 2018, 2019 | 1V_E.1/1V_F | changes the protein: I218 becomes K; rare: just above the 5-genome cut-off |
| 7564 A>G | NS4B | 6/4402 (0.14%) | 2022, 2024, 2026 | 1V_D.1.1/1V_E.1 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 7566 G>C | NS4B | 29/4402 (0.66%) | 2023, 2024, 2025 | 1V_E.1 | changes the protein: G247 becomes A; recent genomes only (2022 or later) |
| 7592 G>A | NS5 (NS5 methyltransferase part) | 13/4402 (0.3%) | 2019, 2021, 2022 | 1V_E.1/1V_F | changes the protein: E7 becomes K |
| 7619 C>G | NS5 (NS5 methyltransferase part) | 8/4402 (0.18%) | 2022, 2023, 2024 | 1V_D.1.1 | changes the protein: Q16 becomes E; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 7620 A>C | NS5 (NS5 methyltransferase part) | 8/4402 (0.18%) | 2022, 2023, 2024 | 1V_D.1.1 | changes the protein: Q16 becomes P; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 7688 T>G | NS5 (NS5 methyltransferase part) | 5/4402 (0.11%) | 2018, 2022 | 1V_A/1V_E.1 | changes the protein: S39 becomes A; rare: just above the 5-genome cut-off |
| 7704 G>T | NS5 (NS5 methyltransferase part) | 21/4402 (0.48%) | 2022, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: G44 becomes V; recent genomes only (2022 or later) |
| 7720 A>C | NS5 (NS5 methyltransferase part) | 5/4402 (0.11%) | 2018, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: E49 becomes D; rare: just above the 5-genome cut-off |
| 7729 A>C | NS5 (NS5 methyltransferase part) | 12/4402 (0.27%) | 2024 | 1V_E.1 | changes the protein: K52 becomes N; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 7741 G>C | NS5 (NS5 methyltransferase part) | 6/4402 (0.14%) | 2018, 2019 | 1V_E.1/1V_F | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off |
| 7752 C>G | NS5 (NS5 methyltransferase part) | 5/4402 (0.11%) | 2019 | 1V_E.1/1V_F | changes the protein: A60 becomes G; rare: just above the 5-genome cut-off |
| 7753 C>A | NS5 (NS5 methyltransferase part) | 77/4402 (1.75%) | 2019...2026 | 1V_D.1.1/1V_E/1V_E.1 | silent change: A stays A (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 7771 G>C | NS5 (NS5 methyltransferase part) | 9/4402 (0.2%) | 2023 | 1V_D.1.1/1V_E.1 | silent change: V stays V (protein unchanged); recent genomes only (2022 or later) |
| 7775 A>G | NS5 (NS5 methyltransferase part) | 6/4402 (0.14%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: R68 becomes G; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later); same codon also changed in Vietnam |
| 7776 G>C | NS5 (NS5 methyltransferase part) | 7/4402 (0.16%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: R68 becomes T; travels with 7 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later); same codon also changed in Vietnam |
| 7777 G>C | NS5 (NS5 methyltransferase part) | 6/4402 (0.14%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: R68 becomes S; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later); same codon also changed in Vietnam |
| 7779 A>T | NS5 (NS5 methyltransferase part) | 6/4402 (0.14%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: N69 becomes I; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 7781 C>A | NS5 (NS5 methyltransferase part) | 6/4402 (0.14%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: L70 becomes I; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 7782 T>A | NS5 (NS5 methyltransferase part) | 7/4402 (0.16%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: L70 becomes H; travels with 7 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 7790 C>G | NS5 (NS5 methyltransferase part) | 5/4402 (0.11%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: P73 becomes A; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 7791 C>T | NS5 (NS5 methyltransferase part) | 5/4402 (0.11%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: P73 becomes L; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 7813 C>A | NS5 (NS5 methyltransferase part) | 14/4402 (0.32%) | 2016...2025 | 1V_D.1.1/1V_E.1/1V_F | silent change: L stays L (protein unchanged) |
| 7878 G>A | NS5 (NS5 methyltransferase part) | 15/4402 (0.34%) | 2024 | 1V_E.1 | changes the protein: G102 becomes E; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 7879 A>C | NS5 (NS5 methyltransferase part) | 15/4402 (0.34%) | 2024 | 1V_E.1 | silent change: G stays G (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 7881 A>G | NS5 (NS5 methyltransferase part) | 17/4402 (0.39%) | 2024 | 1V_E.1 | changes the protein: Y103 becomes C; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 7918 A>T | NS5 (NS5 methyltransferase part) | 9/4402 (0.2%) | 2021, 2022, 2023, 2024 | 1V_E.1 | silent change: P stays P (protein unchanged) |
| 7991 T>A | NS5 (NS5 methyltransferase part) | 11/4402 (0.25%) | 2022, 2023, 2024 | 1V_E.1 | changes the protein: C140 becomes S; recent genomes only (2022 or later) |
| 8029 G>C | NS5 (NS5 methyltransferase part) | 5/4402 (0.11%) | 2023, 2024 | 1V_E.1 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 8050 A>T | NS5 (NS5 methyltransferase part) | 16/4402 (0.36%) | 1986...2, NA | 1V/1V_H/NA | silent change: G stays G (protein unchanged); travels with 5 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 8095 A>C | NS5 (NS5 methyltransferase part) | 13/4402 (0.3%) | 1996...2002 | 1V_H/NA | silent change: G stays G (protein unchanged); travels with 5 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 8168 A>G | NS5 (NS5 methyltransferase part) | 12/4402 (0.27%) | 2022, 2023 | 1V_E.1 | changes the protein: K199 becomes E; recent genomes only (2022 or later) |
| 8324 T>C | NS5 (NS5 methyltransferase part) | 6/4402 (0.14%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: Y251 becomes H; rare: just above the 5-genome cut-off; recent genomes only (2022 or later); same codon also changed in Mexico |
| 8362 T>A | NS5 (NS5 linker) | 7/4402 (0.16%) | 2024 | 1V_E.1 | changes the protein: H263 becomes Q; recent genomes only (2022 or later) |
| 8458 G>T | NS5 (NS5 linker) | 19/4402 (0.43%) | 2020, 2022, 2023, 2024 | 1V_E.1 | changes the protein: E295 becomes D |
| 8507 C>G | NS5 (NS5 linker) | 7/4402 (0.16%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: P312 becomes A; recent genomes only (2022 or later) |
| 8583 T>C | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2022 | 1V_E.1 | changes the protein: V337 becomes A; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 8660 C>T | NS5 (NS5 polymerase part) | 9/4402 (0.2%) | 2023, 2024 | 1V_D.1.1 | changes the protein: P363 becomes S; recent genomes only (2022 or later) |
| 8663 A>G | NS5 (NS5 polymerase part) | 6/4402 (0.14%) | 2022 | 1V_A/1V_D.1.1/1V_E.1 | changes the protein: K364 becomes E; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 8664 A>T | NS5 (NS5 polymerase part) | 8/4402 (0.18%) | 2022 | 1V_A/1V_D.1.1/1V_E.1 | changes the protein: K364 becomes I; recent genomes only (2022 or later) |
| 8680 A>C | NS5 (NS5 polymerase part) | 99/4402 (2.25%) | 2014...2025 | 1V_A/1V_F | silent change: T stays T (protein unchanged) |
| 8703 C>A | NS5 (NS5 polymerase part) | 31/4402 (0.7%) | 2008, 2018, 2022, 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: A377 becomes D |
| 8760 A>G | NS5 (NS5 polymerase part) | 6/4402 (0.14%) | 2014, 2023, 2024 | 1V_E.1/1V_F | changes the protein: E396 becomes G; rare: just above the 5-genome cut-off |
| 8771 A>C | NS5 (NS5 polymerase part) | 9/4402 (0.2%) | 2023, 2024 | 1V_E.1 | silent change: R stays R (protein unchanged); recent genomes only (2022 or later) |
| 8845 A>T | NS5 (NS5 polymerase part) | 6/4402 (0.14%) | 2010, 2022, 2024 | 1V_A/1V_D.1.1/1V_E.1 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off |
| 8855 G>A | NS5 (NS5 polymerase part) | 9/4402 (0.2%) | 2024 | 1V_E/1V_E.1 | changes the protein: E428 becomes K; recent genomes only (2022 or later) |
| 8858 C>G | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2021 | 1V_E.1 | changes the protein: R429 becomes G; rare: just above the 5-genome cut-off |
| 8860 G>C | NS5 (NS5 polymerase part) | 127/4402 (2.89%) | 2020, 2021, 2022, 2023 | 1V_E.1 | silent change: R stays R (protein unchanged) |
| 8868 A>G | NS5 (NS5 polymerase part) | 24/4402 (0.55%) | 2024, 2025 | 1V_E.1 | changes the protein: D432 becomes G; recent genomes only (2022 or later) |
| 8898 A>G | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2024 | 1V_E.1 | changes the protein: K442 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 8944 A>T | NS5 (NS5 polymerase part) | 9/4402 (0.2%) | 2014, 2015 | 1V_F | changes the protein: R457 becomes S; travels with 3 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Vietnam |
| 8945 G>T | NS5 (NS5 polymerase part) | 9/4402 (0.2%) | 2014, 2015 | 1V_F | would cut the NS5 protein short at position 458 (a 'stop' signal) - probably a sequencing/assembly error; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 8946 A>T | NS5 (NS5 polymerase part) | 9/4402 (0.2%) | 2014, 2015 | 1V_F | changes the protein: E458 becomes V; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 8951 A>C | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2014, 2015 | 1V_F | changes the protein: K460 becomes Q; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 8960 G>A | NS5 (NS5 polymerase part) | 6/4402 (0.14%) | 2014, 2015 | 1V_F | changes the protein: E463 becomes K; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 8961 A>G | NS5 (NS5 polymerase part) | 6/4402 (0.14%) | 2014, 2015 | 1V_F | changes the protein: E463 becomes G; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 9044 A>T | NS5 (NS5 polymerase part) | 8/4402 (0.18%) | 2023, 2024 | 1V_D.1.1 | changes the protein: M491 becomes L; recent genomes only (2022 or later) |
| 9191 A>C | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2022, 2023, 2024 | 1V_E.1 | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 9211 T>G | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2014, 2015 | 1V_F | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off |
| 9212 C>A | NS5 (NS5 polymerase part) | 19/4402 (0.43%) | 2015, 2023, 2024, 2025 | 1V_D.1.1/1V_F | changes the protein: Q547 becomes K |
| 9214 G>C | NS5 (NS5 polymerase part) | 10/4402 (0.23%) | 2014, 2015, 2023 | 1V_E.1/1V_F | changes the protein: Q547 becomes H |
| 9271 A>T | NS5 (NS5 polymerase part) | 9/4402 (0.2%) | 2022, 2023 | 1V_E.1 | silent change: S stays S (protein unchanged); recent genomes only (2022 or later) |
| 9350 T>A | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2022 | 1V_D.1.1/1V_E.1 | changes the protein: S593 becomes T; recent genomes only (2022 or later) |
| 9395 T>A | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: L608 becomes I; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 9399 A>G | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: N609 becomes S; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 9401 A>T | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: T610 becomes S; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 9404 T>G | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: F611 becomes V; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 9405 T>A | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2023 | 1V_D.1.1/1V_E.1 | changes the protein: F611 becomes Y; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 9476 A>T | NS5 (NS5 polymerase part) | 10/4402 (0.23%) | 2022, 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: T635 becomes S; recent genomes only (2022 or later) |
| 9477 C>G | NS5 (NS5 polymerase part) | 11/4402 (0.25%) | 1996...2002 | NA | changes the protein: T635 becomes S; travels with 5 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 9484 T>A | NS5 (NS5 polymerase part) | 23/4402 (0.52%) | 2024, 2025, 2026 | 1V_E.1 | changes the protein: N637 becomes K; recent genomes only (2022 or later) |
| 9490 C>G | NS5 (NS5 polymerase part) | 6/4402 (0.14%) | 2022 | 1V_E.1 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 9501 T>A | NS5 (NS5 polymerase part) | 14/4402 (0.32%) | 2018, 2022, 2023, 2024 | 1V_A/1V_E.1 | changes the protein: L643 becomes H; same codon also changed in Ecuador |
| 9523 C>G | NS5 (NS5 polymerase part) | 6/4402 (0.14%) | 2021 | 1V_A | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off |
| 9524 A>C | NS5 (NS5 polymerase part) | 8/4402 (0.18%) | 2024 | 1V_E.1 | changes the protein: T651 becomes P; recent genomes only (2022 or later) |
| 9578 A>C | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2019, 2024, 2025 | 1V_E.1 | changes the protein: I669 becomes L |
| 9580 C>A | NS5 (NS5 polymerase part) | 13/4402 (0.3%) | 2022, 2023 | 1V_E.1 | silent change: I stays I (protein unchanged); recent genomes only (2022 or later) |
| 9720 T>C | NS5 (NS5 polymerase part) | 8/4402 (0.18%) | 2022 | 1V_D.1.1/1V_E.1 | changes the protein: I716 becomes T; recent genomes only (2022 or later) |
| 9733 G>T | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2023, 2024, 2026 | 1V_D.2/1V_E.1 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 9755 C>A | NS5 (NS5 polymerase part) | 12/4402 (0.27%) | 2019, 2021, 2024 | 1V_D.1.1/1V_E.1/1V_F | changes the protein: R728 becomes S |
| 9787 A>G | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2024 | 1V_D.1.1/1V_E.1 | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 9841 A>C | NS5 (NS5 polymerase part) | 6/4402 (0.14%) | 2022, 2023, 2024 | 1V_E.1 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9875 A>T | NS5 (NS5 polymerase part) | 22/4402 (0.5%) | 2023, 2024 | 1V_E.1 | changes the protein: R768 becomes W; recent genomes only (2022 or later) |
| 9923 G>C | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2022, 2023 | 1V_D.1.1 | changes the protein: V784 becomes L; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 10036 A>G | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2020, 2022, 2023, 2024 | 1V_E.1 | silent change: P stays P (protein unchanged); travels with 1 other SNP in the same genomes |
| 10046 G>C | NS5 (NS5 polymerase part) | 21/4402 (0.48%) | 2023, 2024 | 1V_D.1.1/1V_E.1 | changes the protein: D825 becomes H; recent genomes only (2022 or later) |
| 10074 A>C | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2023 | 1V_E.1 | changes the protein: D834 becomes A; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 10086 T>G | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2023, 2024 | 1V_D.1.1 | changes the protein: L838 becomes R; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 10110 G>T | NS5 (NS5 polymerase part) | 5/4402 (0.11%) | 2023, 2024 | 1V_D.1.1 | changes the protein: C846 becomes F; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 10151 A>G | NS5 (NS5 polymerase part) | 17/4402 (0.39%) | 2018, 2022, 2023, 2024, 2025 | 1V_E.1 | changes the protein: T860 becomes A |
| 10208 C>G | NS5 (NS5 polymerase part) | 7/4402 (0.16%) | 2023, 2024, 2025 | 1V_E.1 | changes the protein: L879 becomes V; recent genomes only (2022 or later) |
| 10235 T>G | NS5 (NS5 polymerase part) | 17/4402 (0.39%) | 2022 | 1V_E.1 | changes the protein: F888 becomes V; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 10236 T>A | NS5 (NS5 polymerase part) | 17/4402 (0.39%) | 2022 | 1V_E.1 | changes the protein: F888 becomes Y; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 10237 C>G | NS5 (NS5 polymerase part) | 29/4402 (0.66%) | 2021, 2022 | 1V_E.1 | changes the protein: F888 becomes L |
| 10280 T>G | 3' UTR | 8/4402 (0.18%) | 2021, 2022, 2023, 2024 | 1V_A/1V_E.1 | sits in the non-coding 3' UTR (not turned into protein) |

### DENV1 - Cambodia (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 5608 T>G | NS3 (NS3 helicase part) | 5/182 (2.75%) | 2026 | 1I_E.1 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 9073 G>T | NS5 (NS5 polymerase part) | 10/182 (5.49%) | 2026 | 1I_K.1.1 | changes the protein: E500 becomes D; recent genomes only (2022 or later) |

### DENV1 - China (20 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 40 T>A | 5' UTR | 11/712 (1.54%) | 2014, 2015, 2016, 2017, 2018 | 1III_A/1I_E.1/1I_K.1.2/1I_K. | sits in the non-coding 5' UTR (not turned into protein) |
| 606 C>A | prM (pr part) | 47/712 (6.6%) | 2023, 2024 | 1I_K.2 | changes the protein: T57 becomes N; recent genomes only (2022 or later) |
| 1200 A>T | E (E domain II) | 6/712 (0.84%) | 2014, 2015, 2016, 2018 | 1I_K.1.2/1I_K.2/1I_K.3/1I_K. | changes the protein: N89 becomes I; rare: just above the 5-genome cut-off; same codon also changed in Thailand |
| 1252 G>T | E (E domain II) | 8/712 (1.12%) | 2014, 2015, 2016, 2017, 2018 | 1I_E.1/1I_K.1.2/1I_K.2/1I_K. | silent change: G stays G (protein unchanged) |
| 3360 G>T | NS1 | 5/712 (0.7%) | 2024 | 1I_K.2 | changes the protein: R314 becomes I; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later); same codon also changed in Brazil |
| 3368 A>C | NS1 | 5/712 (0.7%) | 2024 | 1I_K.2 | changes the protein: T317 becomes P; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 3438 A>T | NS1 | 8/712 (1.12%) | 2014 | 1III_A/NA | changes the protein: E340 becomes V |
| 3455 G>C | NS1 | 5/712 (0.7%) | 2024 | 1I_K.2 | changes the protein: V346 becomes L; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 3761 T>A | NS2A | 5/712 (0.7%) | 2014 | 1III_A/1I_K.6 | changes the protein: L96 becomes I; rare: just above the 5-genome cut-off |
| 5926 A>T | NS3 (NS3 helicase part) | 6/712 (0.84%) | 2023 | 1I_K.1.1 | changes the protein: E469 becomes D; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 6055 G>T | NS3 (NS3 helicase part) | 5/712 (0.7%) | 2014 | 1I_J | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off |
| 6215 G>T | NS3 (NS3 helicase part) | 5/712 (0.7%) | 2017 | 1I_E.1/1I_K.1.2/1I_K.3 | changes the protein: D566 becomes Y; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 6216 A>T | NS3 (NS3 helicase part) | 5/712 (0.7%) | 2017 | 1I_E.1/1I_K.1.2/1I_K.3 | changes the protein: D566 becomes V; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 6222 A>G | NS3 (NS3 helicase part) | 5/712 (0.7%) | 2017 | 1I_E.1/1I_K.1.2/1I_K.3 | changes the protein: E568 becomes G; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 6540 T>C | NS4A | 5/712 (0.7%) | 2014, 2015, 2016, 2018 | 1I_J/1I_K.1.2/1I_K.2/1I_K.6 | changes the protein: L55 becomes S; rare: just above the 5-genome cut-off |
| 9519 A>T | NS5 (NS5 polymerase part) | 13/712 (1.83%) | 2024 | 1I_K.2 | changes the protein: H649 becomes L; recent genomes only (2022 or later) |
| 10582 T>G | 3' UTR | 13/712 (1.83%) | 2023 | 1I_K.1.1 | sits in the non-coding 3' UTR (not turned into protein); recent genomes only (2022 or later) |
| 10679 T>C | 3' UTR | 5/712 (0.7%) | 2023 | 1I_K.1.1 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 10715 G>C | 3' UTR | 14/712 (1.97%) | 2014, 2016 | 1III_A/1IV_B.1/1I_E.1/1I_K.2 | sits in the non-coding 3' UTR (not turned into protein); travels with 1 other SNP in the same genomes |
| 10716 C>G | 3' UTR | 14/712 (1.97%) | 2014, 2016 | 1III_A/1IV_B.1/1I_E.1/1I_K.2 | sits in the non-coding 3' UTR (not turned into protein); travels with 1 other SNP in the same genomes |

### DENV1 - Colombia (6 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 784 T>G | prM (pr part) | 16/79 (20.25%) | 2021, 2022, 2023, 2024 | 1V_D.1 | silent change: A stays A (protein unchanged) |
| 1504 G>T | E (E domain I) | 5/79 (6.33%) | 2006, 2007 | NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 3769 T>A | NS2A | 11/79 (13.92%) | 2015, 2021, 2022, 2023, 2024 | 1V_D.2 | silent change: S stays S (protein unchanged) |
| 9928 T>A | NS5 (NS5 polymerase part) | 11/79 (13.92%) | 1998, 2004, 2005, 2006, 2007 | 1V/NA | changes the protein: D785 becomes E; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 10318 G>C | 3' UTR | 11/79 (13.92%) | 1998, 2004, 2005, 2006, 2007 | 1V/NA | sits in the non-coding 3' UTR (not turned into protein); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 10440 A>T | 3' UTR | 9/79 (11.39%) | 2023, 2024 | 1V_D.2 | sits in the non-coding 3' UTR (not turned into protein); recent genomes only (2022 or later) |

### DENV1 - Ecuador (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 9501 T>G | NS5 (NS5 polymerase part) | 10/60 (16.67%) | 2023, 2024, 2025 | 1V_D.1.2 | changes the protein: L643 becomes R; recent genomes only (2022 or later); same codon also changed in Brazil |

### DENV1 - El Salvador (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 5281 A>T | NS3 (NS3 helicase part) | 17/28 (60.71%) | 2022, 2024 | 1V_C | silent change: G stays G (protein unchanged); dominant: most genomes from this country carry it; recent genomes only (2022 or later) |

### DENV1 - India ★ (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 363 A>T | C | 8/62 (12.9%) | 2016 | 1III_B/NA | changes the protein: N90 becomes I; travels with 1 other SNP in the same genomes |
| 2494 C>A | NS1 | 8/62 (12.9%) | 2016 | 1III_B/NA | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes |

### DENV1 - Indonesia (7 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 205 G>A | C | 9/77 (11.69%) | 2007, 2008, 2023 | 1I_K.3/1I_K.4 | silent change: L stays L (protein unchanged) |
| 582 T>A | prM (pr part) | 6/77 (7.79%) | 2012, 2023, 2024 | 1I_K/NA | changes the protein: M49 becomes K; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 6400 A>T | NS4A | 5/77 (6.49%) | 2023, 2024 | 1I_K | changes the protein: L8 becomes F; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later); same codon also changed in Vietnam |
| 6563 G>C | NS4A | 5/77 (6.49%) | 2023, 2024 | 1I_K | changes the protein: V63 becomes L; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 6874 T>A | NS4B | 8/77 (10.39%) | 2024 | 1I_K.2 | silent change: G stays G (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 8176 A>T | NS5 (NS5 methyltransferase part) | 5/77 (6.49%) | 2023, 2024 | 1I_K | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 8733 A>T | NS5 (NS5 polymerase part) | 9/77 (11.69%) | 2024 | 1I_K.2 | changes the protein: N387 becomes I; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |

### DENV1 - Kenya (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 10001 T>A | NS5 (NS5 polymerase part) | 5/19 (26.32%) | 2022 | 1III_A.2 | changes the protein: S810 becomes T; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV1 - Laos (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1748 A>G | E (E domain II) | 23/55 (41.82%) | 2008, 2009, 2010 | 1I_K.5 | changes the protein: T272 becomes A; dominant: most genomes from this country carry it |

### DENV1 - Mexico (4 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2026 A>G | E (E domain III) | 24/141 (17.02%) | 2006, 2007, 2008, 2009 | NA | silent change: P stays P (protein unchanged); old genomes only (before 2010) |
| 6432 A>C | NS4A | 7/141 (4.96%) | 2007, 2008, 2009 | NA | changes the protein: Q19 becomes P; old genomes only (before 2010) |
| 8325 A>T | NS5 (NS5 methyltransferase part) | 35/141 (24.82%) | 2006, 2007, 2008, 2009 | NA | changes the protein: Y251 becomes F; old genomes only (before 2010); same codon also changed in Brazil |
| 8420 A>T | NS5 (NS5 linker) | 5/141 (3.55%) | 2023 | 1V_D.1.2 | changes the protein: I283 becomes L; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV1 - New Caledonia (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 7643 G>C | NS5 (NS5 methyltransferase part) | 10/63 (15.87%) | 2009, 2010, 2012 | 1IV_A | changes the protein: E24 becomes Q |
| 7807 A>C | NS5 (NS5 methyltransferase part) | 5/63 (7.94%) | 2010, 2012 | 1IV_A | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off |

### DENV1 - Nicaragua (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1478 A>G | E (E domain I) | 7/64 (10.94%) | 2011, 2012 | NA | changes the protein: T182 becomes A; same codon also changed in Brazil |

### DENV1 - Paraguay (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 4115 A>C | NS2A | 5/21 (23.81%) | 2015, 2017 | 1V_A | changes the protein: I214 becomes L; rare: just above the 5-genome cut-off |

### DENV1 - Peru (6 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2206 T>A | E (E stem/membrane anchor) | 7/168 (4.17%) | 2023, 2024 | 1V_D.1.1 | silent change: S stays S (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3502 A>G | NS2A | 5/168 (2.98%) | 2024 | 1V_D.1.1 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3596 C>A | NS2A | 10/168 (5.95%) | 2023, 2024 | 1V_D.1.1 | changes the protein: L41 becomes I; recent genomes only (2022 or later) |
| 9314 A>C | NS5 (NS5 polymerase part) | 6/168 (3.57%) | 2023, 2024 | 1V_D.1.1 | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9596 A>T | NS5 (NS5 polymerase part) | 9/168 (5.36%) | 2021, 2022, 2023, 2024 | 1V_D.2 | changes the protein: T675 becomes S |
| 9960 T>C | NS5 (NS5 polymerase part) | 7/168 (4.17%) | 2022, 2023, 2024 | 1V_D.1.1/1V_D.2 | changes the protein: I796 becomes T; recent genomes only (2022 or later) |

### DENV1 - Philippines (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 796 A>T | prM (pr part) | 6/96 (6.25%) | 2018 | 1IV_B.1 | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off |
| 2811 C>A | NS1 | 9/96 (9.38%) | 2014, 2018, 2019 | 1IV_B.1 | changes the protein: T131 becomes N; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Vietnam |
| 4180 T>C | NS2B | 9/96 (9.38%) | 2014, 2018, 2019 | 1IV_B.1 | silent change: L stays L (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 4466 T>G | NS2B | 11/96 (11.46%) | 2014, 2018, 2019 | 1IV_B.1 | changes the protein: S113 becomes A; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 6427 A>T | NS4A | 7/96 (7.29%) | 2018, 2019, 2020 | 1IV_B/1IV_B.2 | changes the protein: L17 becomes F |

### DENV1 - Puerto Rico (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2225 T>A | E (E stem/membrane anchor) | 12/242 (4.96%) | 2021, 2022 | 1V_E.2 | changes the protein: S431 becomes T |
| 3175 T>A | NS1 | 5/242 (2.07%) | 2020 | 1V_E.2 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off |
| 7555 T>A | NS4B | 9/242 (3.72%) | 2021, 2022 | 1V_E.2 | silent change: S stays S (protein unchanged) |
| 8369 G>A | NS5 (NS5 linker) | 37/242 (15.29%) | 2020, 2021, 2022 | 1V_E.2 | changes the protein: V266 becomes I |
| 9225 A>T | NS5 (NS5 polymerase part) | 16/242 (6.61%) | 2020, 2021, 2022 | 1V_E.2 | changes the protein: K551 becomes I |

### DENV1 - Saudi Arabia (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 3478 G>C | NS2A | 5/236 (2.12%) | 2023 | 1III_A.3 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV1 - Singapore (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 14 C>T | 5' UTR | 73/187 (39.04%) | 2011...2016 | NA | sits in the non-coding 5' UTR (not turned into protein); dominant: most genomes from this country carry it; first bases of the genome - possible end-trimming artefact |
| 502 A>T | prM (pr part) | 6/187 (3.21%) | 2014, 2015 | NA | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off |
| 7706 T>A | NS5 (NS5 methyltransferase part) | 5/187 (2.67%) | 2012, 2013 | NA | changes the protein: L45 becomes I; rare: just above the 5-genome cut-off |

### DENV1 - Somalia (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2223 C>G | E (E stem/membrane anchor) | 7/14 (50.0%) | 2022, 2023 | 1I_B | changes the protein: T430 becomes R; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later); same codon also changed in Brazil |
| 5884 C>G | NS3 (NS3 helicase part) | 7/14 (50.0%) | 2022, 2023 | 1I_B | silent change: A stays A (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 9499 C>G | NS5 (NS5 polymerase part) | 8/14 (57.14%) | 2022, 2023 | 1I_B | silent change: V stays V (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |

### DENV1 - Thailand (8 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1199 A>C | E (E domain II) | 35/222 (15.77%) | 2011 | 1I_K | changes the protein: N89 becomes H; travels with 1 other SNP in the same genomes; same codon also changed in China |
| 2686 C>G | NS1 | 5/222 (2.25%) | 2008, 2009, 2010, 2011 | 1I_F/NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off |
| 3920 T>G | NS2A | 8/222 (3.6%) | 2012 | 1I_K.5 | changes the protein: L149 becomes V; travels with 1 other SNP in the same genomes |
| 5586 C>G | NS3 (NS3 helicase part) | 9/222 (4.05%) | 2012 | 1I_K.5 | changes the protein: P356 becomes R; travels with 1 other SNP in the same genomes |
| 6284 A>C | NS3 (NS3 helicase part) | 5/222 (2.25%) | 1992, 1994, 1995, 1997 | NA | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 7216 T>G | NS4B | 5/222 (2.25%) | 1992, 1994, 1995, 1997 | NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 9142 G>T | NS5 (NS5 polymerase part) | 7/222 (3.15%) | 2011 | 1I_K | changes the protein: K523 becomes N |
| 9265 C>G | NS5 (NS5 polymerase part) | 35/222 (15.77%) | 2011, 2012 | 1I_K | silent change: A stays A (protein unchanged); travels with 1 other SNP in the same genomes |

### DENV1 - Togo (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 648 C>A | prM (pr part) | 5/43 (11.63%) | 2024 | 1III_A.2 | changes the protein: T71 becomes K; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV1 - United States (4 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 505 T>G | prM (pr part) | 21/103 (20.39%) | 1987...1998 | NA | silent change: L stays L (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 1525 G>T | E (E domain II) | 17/103 (16.5%) | 1987...1998 | NA | silent change: V stays V (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5062 C>G | NS3 (NS3 helicase part) | 13/103 (12.62%) | 1987, 1994, 1995, 1996, 1998 | NA | changes the protein: D181 becomes E; old genomes only (before 2010) |
| 6343 G>T | NS3 (NS3 helicase part) | 21/103 (20.39%) | 1987...1998 | NA | silent change: L stays L (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |

### DENV1 - Venezuela (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 10534 C>T | 3' UTR | 5/75 (6.67%) | 2005, 2006 | NA | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; old genomes only (before 2010) |

### DENV1 - Vietnam (47 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 70 T>G | 5' UTR | 5/1063 (0.47%) | 2008 | NA | sits in the non-coding 5' UTR (not turned into protein); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 232 G>T | C | 8/1063 (0.75%) | 2006, 2007, 2008 | NA | changes the protein: L46 becomes F; old genomes only (before 2010) |
| 383 A>C | C | 26/1063 (2.45%) | 2018, 2019 | 1I_E.1 | silent change: R stays R (protein unchanged); travels with 1 other SNP in the same genomes |
| 407 C>T | C | 12/1063 (1.13%) | 2007, 2008, 2017 | 1I_E.1.1/NA | changes the protein: L105 becomes F; same codon also changed in Brazil |
| 946 G>T | E (E domain I) | 26/1063 (2.45%) | 2018, 2019 | 1I_E.1 | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes |
| 1180 G>C | E (E domain II) | 8/1063 (0.75%) | 2005, 2006, 2007, 2008 | NA | silent change: L stays L (protein unchanged); old genomes only (before 2010) |
| 1499 A>T | E (E domain I) | 17/1063 (1.6%) | 2017, 2018 | 1I_E.1 | changes the protein: T189 becomes S; travels with 1 other SNP in the same genomes; same codon also changed in Brazil |
| 1547 T>G | E (E domain II) | 8/1063 (0.75%) | 2007, 2008 | NA | changes the protein: S205 becomes A; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 1645 G>T | E (E domain II) | 12/1063 (1.13%) | 2007, 2008 | NA | silent change: L stays L (protein unchanged); old genomes only (before 2010) |
| 1756 A>T | E (E domain II) | 8/1063 (0.75%) | 2007 | NA | silent change: G stays G (protein unchanged); old genomes only (before 2010) |
| 1939 C>A | E (E domain III) | 13/1063 (1.22%) | 2005, 2006, 2007, 2008 | NA | silent change: I stays I (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 2305 A>T | E (E stem/membrane anchor) | 6/1063 (0.56%) | 2014, 2017 | 1I_E | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; same codon also changed in Brazil |
| 2769 G>T | NS1 | 8/1063 (0.75%) | 2006, 2007 | NA | changes the protein: S117 becomes I; old genomes only (before 2010); same codon also changed in Brazil |
| 2812 C>A | NS1 | 15/1063 (1.41%) | 2006, 2007, 2008 | 1I_C/NA | silent change: T stays T (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010); same codon also changed in Philippines |
| 3071 A>G | NS1 | 15/1063 (1.41%) | 2016, 2017 | 1I_E/1I_E.1 | changes the protein: I218 becomes V; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 3101 T>A | NS1 | 13/1063 (1.22%) | 2016, 2017, 2019 | 1I_E.1 | changes the protein: S228 becomes T; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 3209 A>G | NS1 | 67/1063 (6.3%) | 2006, 2007, 2008 | NA | changes the protein: T264 becomes A; old genomes only (before 2010) |
| 3724 G>T | NS2A | 5/1063 (0.47%) | 2008 | NA | changes the protein: M83 becomes I; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 4359 A>T | NS2B | 13/1063 (1.22%) | 2005, 2006 | NA | changes the protein: E77 becomes V; old genomes only (before 2010) |
| 4426 C>G | NS2B | 12/1063 (1.13%) | 2006, 2007, 2008 | NA | silent change: L stays L (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 4937 G>A | NS3 (NS3 protease part) | 12/1063 (1.13%) | 2017, 2018 | 1I_E | changes the protein: V140 becomes M |
| 5044 T>A | NS3 (NS3 protease part) | 21/1063 (1.98%) | 2007, 2017, 2018 | 1I_E/NA | silent change: P stays P (protein unchanged); same codon also changed in Brazil |
| 5659 G>C | NS3 (NS3 helicase part) | 6/1063 (0.56%) | 2007 | NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 6220 G>C | NS3 (NS3 helicase part) | 8/1063 (0.75%) | 2008 | NA | silent change: G stays G (protein unchanged); old genomes only (before 2010) |
| 6295 A>C | NS3 (NS3 helicase part) | 14/1063 (1.32%) | 2006, 2007, 2008 | NA | silent change: L stays L (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 6310 G>C | NS3 (NS3 helicase part) | 13/1063 (1.22%) | 2016, 2017 | 1I_E.1 | silent change: L stays L (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 6399 T>C | NS4A | 6/1063 (0.56%) | 2007 | NA | changes the protein: L8 becomes S; rare: just above the 5-genome cut-off; old genomes only (before 2010); same codon also changed in Indonesia |
| 6586 G>C | NS4A | 17/1063 (1.6%) | 2017, 2018 | 1I_E.1 | changes the protein: L70 becomes F; travels with 1 other SNP in the same genomes |
| 6607 T>G | NS4A | 7/1063 (0.66%) | 2007, 2008 | NA | silent change: G stays G (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 6967 A>C | NS4B | 7/1063 (0.66%) | 2007, 2008 | NA | silent change: T stays T (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 7300 T>G | NS4B | 7/1063 (0.66%) | 2018, 2019 | 1I_E.1 | silent change: P stays P (protein unchanged) |
| 7742 A>C | NS5 (NS5 methyltransferase part) | 13/1063 (1.22%) | 2006, 2007, 2008 | NA | silent change: R stays R (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 7775 A>C | NS5 (NS5 methyltransferase part) | 17/1063 (1.6%) | 2008 | NA | silent change: R stays R (protein unchanged); old genomes only (before 2010); same codon also changed in Brazil |
| 7999 C>A | NS5 (NS5 methyltransferase part) | 15/1063 (1.41%) | 2006, 2007, 2008 | 1I_C/NA | silent change: T stays T (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 8158 A>T | NS5 (NS5 methyltransferase part) | 5/1063 (0.47%) | 2006, 2007 | NA | changes the protein: Q195 becomes H; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 8257 G>C | NS5 (NS5 methyltransferase part) | 5/1063 (0.47%) | 2007, 2008 | NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 8383 G>T | NS5 (NS5 linker) | 7/1063 (0.66%) | 2017 | 1I_E.1 | silent change: V stays V (protein unchanged) |
| 8942 A>C | NS5 (NS5 polymerase part) | 12/1063 (1.13%) | 2006, 2007, 2008 | NA | silent change: R stays R (protein unchanged); old genomes only (before 2010); same codon also changed in Brazil |
| 9018 T>A | NS5 (NS5 polymerase part) | 5/1063 (0.47%) | 2014, 2015 | 1I_E.1 | changes the protein: F482 becomes Y; rare: just above the 5-genome cut-off |
| 9527 G>A | NS5 (NS5 polymerase part) | 5/1063 (0.47%) | 2008 | NA | changes the protein: E652 becomes K; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 9605 A>T | NS5 (NS5 polymerase part) | 18/1063 (1.69%) | 2006, 2007 | NA | changes the protein: T678 becomes S; old genomes only (before 2010) |
| 9688 G>T | NS5 (NS5 polymerase part) | 7/1063 (0.66%) | 2014, 2017, 2018 | 1I_E/1I_E.1 | silent change: V stays V (protein unchanged) |
| 10141 C>A | NS5 (NS5 polymerase part) | 10/1063 (0.94%) | 2006, 2007, 2008 | NA | silent change: A stays A (protein unchanged); old genomes only (before 2010) |
| 10180 G>T | NS5 (NS5 polymerase part) | 5/1063 (0.47%) | 2006, 2007 | NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 10248 G>T | NS5 (NS5 polymerase part) | 8/1063 (0.75%) | 2007, 2008 | NA | changes the protein: S892 becomes I; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 10425 A>G | 3' UTR | 6/1063 (0.56%) | 2007 | NA | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 10622 A>G | 3' UTR | 5/1063 (0.47%) | 2007 | NA | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; old genomes only (before 2010) |

### DENV2 - Bangladesh ★ (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2139 G>C | E (E stem/membrane anchor) | 5/67 (7.46%) | 2023 | 2II_F.1.1.2 | changes the protein: M401 becomes I; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 10118 T>G | NS5 (NS5 polymerase part) | 16/67 (23.88%) | 2023, 2025 | 2II_F.1.1/2II_F.1.1.2 | changes the protein: L850 becomes W; recent genomes only (2022 or later) |

### DENV2 - Brazil (107 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 34 T>A | 5' UTR | 12/2463 (0.49%) | 2023, 2024 | 2II_F.1.1.2 | sits in the non-coding 5' UTR (not turned into protein); travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 74 T>A | 5' UTR | 12/2463 (0.49%) | 2024 | 2II_F.1.1.2 | sits in the non-coding 5' UTR (not turned into protein); recent genomes only (2022 or later) |
| 84 G>C | 5' UTR | 6/2463 (0.24%) | 2024 | 2II_F.1.1.2 | sits in the non-coding 5' UTR (not turned into protein); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 261 T>G | C | 17/2463 (0.69%) | 2025, 2026 | 2II_F.1.1.2 | silent change: R stays R (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 421 A>C | C | 17/2463 (0.69%) | 2019, 2020 | 2III_C.1.1 | changes the protein: I109 becomes L |
| 982 T>A | E (E domain I) | 5/2463 (0.2%) | 2024 | 2II_F.1.1.2 | changes the protein: S16 becomes T; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1227 A>T | E (E domain II) | 11/2463 (0.45%) | 2020, 2025, 2026 | 2III_C.1.1/2II_F.1.1.2 | silent change: V stays V (protein unchanged) |
| 1314 A>T | E (E domain II) | 10/2463 (0.41%) | 2026 | 2II_F.1.1.2 | changes the protein: E126 becomes D; recent genomes only (2022 or later) |
| 1317 A>C | E (E domain II) | 5/2463 (0.2%) | 2024 | 2II_F.1.1.2 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 1373 G>A | E (E domain I) | 7/2463 (0.28%) | 2023, 2024, 2025, 2026 | 2II_F.1.1.2/2II_F.1.1.5 | changes the protein: G146 becomes E; recent genomes only (2022 or later) |
| 1406 A>G | E (E domain I) | 6/2463 (0.24%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: K157 becomes R; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 1423 A>G | E (E domain I) | 6/2463 (0.24%) | 2025, 2026 | 2II_F.1.1.2 | changes the protein: K163 becomes E; rare: just above the 5-genome cut-off; recent genomes only (2022 or later); same codon also changed in Peru |
| 1454 C>A | E (E domain I) | 13/2463 (0.53%) | 2023, 2024, 2026 | 2II_F.1.1.2 | changes the protein: A173 becomes E; recent genomes only (2022 or later) |
| 1576 C>A | E (E domain II) | 5/2463 (0.2%) | 2024, 2025 | 2II_F.1.1.2 | changes the protein: L214 becomes I; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1584 G>C | E (E domain II) | 5/2463 (0.2%) | 2019, 2024, 2025 | 2III_C.1.1/2II_F.1.1.2 | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off |
| 1923 C>G | E (E domain III) | 45/2463 (1.83%) | 2024, 2025, 2026 | 2II_F.1.1.2 | changes the protein: D329 becomes E; recent genomes only (2022 or later) |
| 1960 T>G | E (E domain III) | 8/2463 (0.32%) | 2025, 2026 | 2II_F.1.1.2 | changes the protein: L342 becomes V; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 2131 G>A | E (E stem/membrane anchor) | 6/2463 (0.24%) | 2020 | 2III_C.1.1 | changes the protein: G399 becomes S; rare: just above the 5-genome cut-off |
| 2299 A>G | E (E stem/membrane anchor) | 8/2463 (0.32%) | 2026 | 2II_F.1.1.2 | changes the protein: M455 becomes V; recent genomes only (2022 or later) |
| 2317 G>T | E (E stem/membrane anchor) | 5/2463 (0.2%) | 2026 | 2II_F.1.1.5 | changes the protein: V461 becomes F; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 2323 A>G | E (E stem/membrane anchor) | 9/2463 (0.37%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: I463 becomes V; recent genomes only (2022 or later) |
| 2328 A>T | E (E stem/membrane anchor) | 13/2463 (0.53%) | 2009, 2010, 2011 | 2III_C | silent change: T stays T (protein unchanged); travels with 1 other SNP in the same genomes |
| 2409 C>A | E (E stem/membrane anchor) | 5/2463 (0.2%) | 2022, 2024 | 2II_F.1.1.2 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 2419 G>A | E (E stem/membrane anchor) | 16/2463 (0.65%) | 2019, 2022, 2023 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: A495 becomes T |
| 2673 G>T | NS1 | 21/2463 (0.85%) | 2023, 2024, 2025, 2026 | 2II_F.1.1.2 | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 2681 C>A | NS1 | 20/2463 (0.81%) | 2026 | 2II_F.1.1.2 | changes the protein: T87 becomes N; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 2707 A>T | NS1 | 8/2463 (0.32%) | 2019 | 2III_C.1.1 | changes the protein: I96 becomes F |
| 2736 G>C | NS1 | 30/2463 (1.22%) | 2024, 2025, 2026 | 2II_F.1.1.2 | silent change: R stays R (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 2790 G>T | NS1 | 5/2463 (0.2%) | 2024 | 2II_F.1.1.2 | changes the protein: M123 becomes I; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 2877 G>C | NS1 | 6/2463 (0.24%) | 2010, 2023, 2024, 2025 | 2II_F.1.1.2/NA | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off |
| 3055 A>G | NS1 | 9/2463 (0.37%) | 2010, 2021, 2022, 2023, 2024 | 2III_C.1.1/2II_F.1.1.2/NA | changes the protein: I212 becomes V |
| 3257 T>A | NS1 | 5/2463 (0.2%) | 2020, 2021, 2022 | 2III_C.1.1 | changes the protein: F279 becomes Y; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 3345 A>C | NS1 | 5/2463 (0.2%) | 2025 | 2II_F.1.1.2 | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3378 A>T | NS1 | 6/2463 (0.24%) | 2023, 2024, 2026 | 2II_F.1.1.2 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3597 T>A | NS2A | 5/2463 (0.2%) | 2021 | 2III_C.1.1 | changes the protein: F40 becomes L; rare: just above the 5-genome cut-off |
| 3741 A>C | NS2A | 19/2463 (0.77%) | 2026 | 2II_F.1.1.2 | silent change: A stays A (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 3756 G>T | NS2A | 14/2463 (0.57%) | 2020, 2021, 2022 | 2III_C.1.1 | changes the protein: L93 becomes F |
| 3760 A>G | NS2A | 7/2463 (0.28%) | 2020, 2021, 2022 | 2III_C.1.1 | changes the protein: K95 becomes E |
| 3800 T>C | NS2A | 9/2463 (0.37%) | 2020, 2026 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: I108 becomes T |
| 3802 G>T | NS2A | 5/2463 (0.2%) | 2026 | 2II_F.1.1.2 | changes the protein: V109 becomes L; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3803 T>A | NS2A | 9/2463 (0.37%) | 2022, 2023, 2026 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: V109 becomes E; recent genomes only (2022 or later) |
| 3808 C>A | NS2A | 8/2463 (0.32%) | 2022, 2023 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: L111 becomes I; recent genomes only (2022 or later) |
| 3811 T>A | NS2A | 7/2463 (0.28%) | 2022 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: S112 becomes T; recent genomes only (2022 or later) |
| 3815 A>C | NS2A | 5/2463 (0.2%) | 2022 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: Q113 becomes P; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3819 C>G | NS2A | 5/2463 (0.2%) | 2022 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: S114 becomes R; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3820 A>T | NS2A | 5/2463 (0.2%) | 2024, 2025 | 2II_F.1.1.2 | changes the protein: T115 becomes S; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3839 T>A | NS2A | 6/2463 (0.24%) | 2022 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: L121 becomes H; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3990 A>G | NS2A | 5/2463 (0.2%) | 2025 | 2II_F.1.1.2 | changes the protein: I171 becomes M; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4271 G>A | NS2B | 7/2463 (0.28%) | 2024 | 2II_F.1.1.2 | changes the protein: R47 becomes Q; recent genomes only (2022 or later) |
| 4281 T>G | NS2B | 5/2463 (0.2%) | 2024 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: D50 becomes E; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4337 G>T | NS2B | 5/2463 (0.2%) | 2022 | 2III_C.1.1 | changes the protein: G69 becomes V; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4493 G>A | NS2B | 8/2463 (0.32%) | 2023, 2024 | 2II_F.1.1.2 | would cut the NS2B protein short at position 121 (a 'stop' signal) - probably a sequencing/assembly error; recent genomes only (2022 or later) |
| 4560 G>C | NS3 (NS3 protease part) | 12/2463 (0.49%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: M13 becomes I; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 4561 G>C | NS3 (NS3 protease part) | 12/2463 (0.49%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: G14 becomes R; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 4562 G>C | NS3 (NS3 protease part) | 12/2463 (0.49%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: G14 becomes A; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 4568 C>A | NS3 (NS3 protease part) | 12/2463 (0.49%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: A16 becomes D; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 4621 T>G | NS3 (NS3 protease part) | 29/2463 (1.18%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: S34 becomes A; recent genomes only (2022 or later) |
| 4767 C>A | NS3 (NS3 protease part) | 11/2463 (0.45%) | 2025 | 2II_F.1.1.2 | silent change: G stays G (protein unchanged); recent genomes only (2022 or later) |
| 4939 A>C | NS3 (NS3 protease part) | 5/2463 (0.2%) | 2024, 2026 | 2II_F.1.1.2 | changes the protein: I140 becomes L; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 5073 A>C | NS3 (NS3 helicase part) | 5/2463 (0.2%) | 2023 | 2III_C.1.1 | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 5122 A>G | NS3 (NS3 helicase part) | 10/2463 (0.41%) | 2024 | 2II_F.1.1.2 | changes the protein: K201 becomes E; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 5128 T>C | NS3 (NS3 helicase part) | 12/2463 (0.49%) | 2022, 2024 | 2II_F.1.1.2 | changes the protein: Y203 becomes H; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 5337 A>T | NS3 (NS3 helicase part) | 27/2463 (1.1%) | 2024, 2025, 2026 | 2II_F.1.1.2 | silent change: P stays P (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 5364 T>A | NS3 (NS3 helicase part) | 11/2463 (0.45%) | 2024, 2025 | 2II_F.1.1.2 | silent change: I stays I (protein unchanged); recent genomes only (2022 or later) |
| 5851 G>C | NS3 (NS3 helicase part) | 14/2463 (0.57%) | 2024 | 2II_F.1.1.2 | changes the protein: A444 becomes P; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 5852 C>A | NS3 (NS3 helicase part) | 14/2463 (0.57%) | 2024 | 2II_F.1.1.2 | changes the protein: A444 becomes E; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 5856 A>T | NS3 (NS3 helicase part) | 10/2463 (0.41%) | 2019, 2020, 2021, 2023, 2024 | 2III_C.1.1/2II_F.1.1.2 | silent change: G stays G (protein unchanged) |
| 5868 G>C | NS3 (NS3 helicase part) | 18/2463 (0.73%) | 2019...2024 | 2III_C.1.1 | silent change: V stays V (protein unchanged); same codon also changed in Senegal |
| 5929 G>A | NS3 (NS3 helicase part) | 5/2463 (0.2%) | 2019, 2024 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: D470 becomes N; rare: just above the 5-genome cut-off |
| 6034 A>G | NS3 (NS3 helicase part) | 6/2463 (0.24%) | 2010, 2020 | 2III_C/2III_C.1.1 | changes the protein: I505 becomes V; rare: just above the 5-genome cut-off |
| 6067 G>A | NS3 (NS3 helicase part) | 6/2463 (0.24%) | 2019, 2020, 2021, 2024 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: V516 becomes M; rare: just above the 5-genome cut-off |
| 6194 C>A | NS3 (NS3 helicase part) | 6/2463 (0.24%) | 2023, 2024 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: A558 becomes E; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 6283 A>C | NS3 (NS3 helicase part) | 6/2463 (0.24%) | 2025, 2026 | 2II_F.1.1.2 | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 6369 A>C | NS3 (NS3 helicase part) | 5/2463 (0.2%) | 2010 | 2III_C | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off |
| 6411 G>T | NS4A | 37/2463 (1.5%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: R12 becomes S; recent genomes only (2022 or later) |
| 6463 G>A | NS4A | 22/2463 (0.89%) | 2023, 2024, 2025 | 2II_F.1.1.2 | changes the protein: V30 becomes M; recent genomes only (2022 or later) |
| 6501 C>A | NS4A | 6/2463 (0.24%) | 1999, 2000, 2001, 2002 | 2III_B/NA | changes the protein: N42 becomes K; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 6502 C>T | NS4A | 7/2463 (0.28%) | 2018, 2019 | 2III_C | changes the protein: H43 becomes Y |
| 6871 G>A | NS4B | 14/2463 (0.57%) | 2009, 2010, 2011 | 2III_C | changes the protein: G16 becomes R; travels with 1 other SNP in the same genomes |
| 7153 G>T | NS4B | 5/2463 (0.2%) | 2025 | 2II_F.1.1.2 | changes the protein: A110 becomes S; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 7357 G>A | NS4B | 8/2463 (0.32%) | 2025, 2026 | 2II_F.1.1.2 | changes the protein: V178 becomes M; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 7359 G>T | NS4B | 5/2463 (0.2%) | 2020, 2021, 2022 | 2III_C.1.1 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 7360 A>T | NS4B | 5/2463 (0.2%) | 2024 | 2II_F.1.1.2 | changes the protein: T179 becomes S; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 7516 G>C | NS4B | 8/2463 (0.32%) | 2019 | 2III_C.1.1 | changes the protein: A231 becomes P |
| 8230 G>C | NS5 (NS5 methyltransferase part) | 8/2463 (0.32%) | 2023 | 2II_F.1.1.2 | changes the protein: V221 becomes L; recent genomes only (2022 or later) |
| 8277 A>T | NS5 (NS5 methyltransferase part) | 25/2463 (1.02%) | 2019, 2020 | 2III_C.1.1 | silent change: S stays S (protein unchanged) |
| 8426 A>T | NS5 (NS5 linker) | 7/2463 (0.28%) | 2016, 2019, 2022 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: Q286 becomes L |
| 8747 T>C | NS5 (NS5 polymerase part) | 5/2463 (0.2%) | 2020, 2023, 2024 | 2III_C.1.1 | changes the protein: M393 becomes T; rare: just above the 5-genome cut-off |
| 8858 G>T | NS5 (NS5 polymerase part) | 27/2463 (1.1%) | 2023, 2024, 2025, 2026 | 2II_F.1.1.2 | changes the protein: R430 becomes M; recent genomes only (2022 or later) |
| 8859 G>T | NS5 (NS5 polymerase part) | 5/2463 (0.2%) | 2007, 2008, 2010, 2011 | 2III_C | changes the protein: R430 becomes S; rare: just above the 5-genome cut-off |
| 9144 A>T | NS5 (NS5 polymerase part) | 20/2463 (0.81%) | 2025, 2026 | 2II_F.1.1.2 | changes the protein: K525 becomes N; recent genomes only (2022 or later) |
| 9304 C>T | NS5 (NS5 polymerase part) | 8/2463 (0.32%) | 2020, 2021, 2022 | 2III_C.1.1 | changes the protein: R579 becomes C |
| 9318 A>T | NS5 (NS5 polymerase part) | 18/2463 (0.73%) | 2026 | 2II_F.1.1.2 | silent change: P stays P (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 9452 T>A | NS5 (NS5 polymerase part) | 15/2463 (0.61%) | 2022, 2023, 2024, 2025 | 2II_F.1.1.2 | changes the protein: V628 becomes D; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9454 T>G | NS5 (NS5 polymerase part) | 7/2463 (0.28%) | 2023, 2024, 2025 | 2II_F.1.1.2 | changes the protein: F629 becomes V; recent genomes only (2022 or later) |
| 9455 T>A | NS5 (NS5 polymerase part) | 16/2463 (0.65%) | 2022, 2023, 2024, 2025 | 2II_F.1.1.2 | changes the protein: F629 becomes Y; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9456 T>A | NS5 (NS5 polymerase part) | 20/2463 (0.81%) | 2024 | 2II_F.1.1.2 | changes the protein: F629 becomes L; recent genomes only (2022 or later) |
| 9462 C>A | NS5 (NS5 polymerase part) | 12/2463 (0.49%) | 2023 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: S631 becomes R; recent genomes only (2022 or later) |
| 9473 T>C | NS5 (NS5 polymerase part) | 17/2463 (0.69%) | 2022, 2023 | 2III_C.1.1/2II_F.1.1.2 | changes the protein: L635 becomes P; recent genomes only (2022 or later) |
| 9476 C>G | NS5 (NS5 polymerase part) | 5/2463 (0.2%) | 2022, 2023 | 2II_F.1.1.2 | changes the protein: T636 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 9485 A>G | NS5 (NS5 polymerase part) | 9/2463 (0.37%) | 2024, 2025 | 2II_F.1.1.2 | changes the protein: E639 becomes G; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9488 A>G | NS5 (NS5 polymerase part) | 9/2463 (0.37%) | 2024, 2025 | 2II_F.1.1.2 | changes the protein: E640 becomes G; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9500 A>T | NS5 (NS5 polymerase part) | 5/2463 (0.2%) | 2024 | 2II_F.1.1.2 | changes the protein: Q644 becomes L; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9725 A>T | NS5 (NS5 polymerase part) | 101/2463 (4.1%) | 2019, 2020, 2021, 2022, 2023 | 2III_C.1.1 | changes the protein: K719 becomes I |
| 9726 A>T | NS5 (NS5 polymerase part) | 15/2463 (0.61%) | 2020, 2021, 2022 | 2III_C.1.1 | changes the protein: K719 becomes N |
| 10301 G>T | 3' UTR | 5/2463 (0.2%) | 2025, 2026 | 2II_F.1.1.2 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 10396 C>T | 3' UTR | 5/2463 (0.2%) | 2024, 2025 | 2II_F.1.1.2 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV2 - Cambodia (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 603 T>G | prM (pr part) | 7/119 (5.88%) | 2007, 2008 | NA | silent change: L stays L (protein unchanged); old genomes only (before 2010) |
| 3288 G>T | NS1 | 54/119 (45.38%) | 2021, 2022 | 2II_F.1.1.4 | changes the protein: E289 becomes D; dominant: most genomes from this country carry it |

### DENV2 - Central African Republic (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 3444 A>T | NS1 | 56/56 (100.0%) | 2024 | 2II_F.1.1 | changes the protein: K341 becomes N; dominant: most genomes from this country carry it; recent genomes only (2022 or later) |

### DENV2 - China (37 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 771 G>A | prM (pr part) | 5/569 (0.88%) | 2018 | NA | changes the protein: M20 becomes I; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 774 A>T | prM (pr part) | 6/569 (1.05%) | 2018 | 2V_A.1/NA | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 783 G>C | prM (pr part) | 6/569 (1.05%) | 2024 | 2II_F.1.1 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1063 T>A | E (E domain I) | 5/569 (0.88%) | 2024 | 2II_F.1.1 | changes the protein: F43 becomes I; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1138 A>C | E (E domain II) | 9/569 (1.58%) | 2016, 2017 | 2II_F.1.1/NA | changes the protein: T68 becomes P |
| 1456 G>A | E (E domain I) | 8/569 (1.41%) | 2015 | NA | changes the protein: E174 becomes K |
| 1730 C>T | E (E domain II) | 5/569 (0.88%) | 2017, 2025 | 2II_F.1.1/2II_F.1.3/NA | changes the protein: T265 becomes I; rare: just above the 5-genome cut-off |
| 1799 G>C | E (E domain I) | 7/569 (1.23%) | 2015, 2017 | 2II_D.3/2II_E.2/2II_F.1.1/NA | changes the protein: R288 becomes T |
| 1800 A>T | E (E domain I) | 5/569 (0.88%) | 2015, 2017 | 2II_D.3/2II_E.2/2II_F.1.1/NA | changes the protein: R288 becomes S; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 1802 T>A | E (E domain I) | 5/569 (0.88%) | 2015, 2017 | 2II_D.3/2II_E.2/2II_F.1.1/NA | changes the protein: M289 becomes K; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 2358 A>T | E (E stem/membrane anchor) | 5/569 (0.88%) | 2014, 2019 | 2II_F.2.1 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 2436 T>G | NS1 | 11/569 (1.93%) | 2015 | 2II_A.1.1.1 | silent change: V stays V (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 2440 A>T | NS1 | 11/569 (1.93%) | 2015 | 2II_A.1.1.1 | changes the protein: S7 becomes C; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 2495 T>C | NS1 | 9/569 (1.58%) | 2015 | 2II_A.1.1.1 | changes the protein: V25 becomes A; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 2898 C>G | NS1 | 5/569 (0.88%) | 2018 | 2II_F.1.1 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off |
| 2994 C>A | NS1 | 5/569 (0.88%) | 2014, 2019 | 2II_F.2.1 | changes the protein: N191 becomes K; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 4804 G>T | NS3 (NS3 protease part) | 5/569 (0.88%) | 2015, 2016, 2017 | 2II_A.1.1.1/2II_F.1.1/2V_A.1 | changes the protein: V95 becomes F; rare: just above the 5-genome cut-off |
| 5699 A>C | NS3 (NS3 helicase part) | 6/569 (1.05%) | 2018 | NA | changes the protein: E393 becomes A; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 5701 T>G | NS3 (NS3 helicase part) | 6/569 (1.05%) | 2018 | NA | changes the protein: Y394 becomes D; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 5811 A>T | NS3 (NS3 helicase part) | 9/569 (1.58%) | 2016, 2017 | 2II_F.1.1/NA | changes the protein: K430 becomes N |
| 7477 G>T | NS4B | 8/569 (1.41%) | 2017 | 2II_F.1.1/NA | changes the protein: A218 becomes S |
| 8128 A>G | NS5 (NS5 methyltransferase part) | 38/569 (6.68%) | 2023 | 2II_F.1.1.3 | changes the protein: M187 becomes V; recent genomes only (2022 or later) |
| 8337 T>G | NS5 (NS5 methyltransferase part) | 7/569 (1.23%) | 2018 | 2II_A.2.1/NA | silent change: V stays V (protein unchanged) |
| 8493 C>A | NS5 (NS5 linker) | 5/569 (0.88%) | 2018 | NA | changes the protein: S308 becomes R; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 8908 T>G | NS5 (NS5 polymerase part) | 5/569 (0.88%) | 2015 | 2II_A.1.1.1 | changes the protein: C447 becomes G; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint) |
| 8913 A>T | NS5 (NS5 polymerase part) | 5/569 (0.88%) | 2015 | 2II_A.1.1.1 | changes the protein: E448 becomes D; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint) |
| 8914 A>G | NS5 (NS5 polymerase part) | 5/569 (0.88%) | 2015 | 2II_A.1.1.1 | changes the protein: T449 becomes A; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint) |
| 8921 T>C | NS5 (NS5 polymerase part) | 7/569 (1.23%) | 2015 | 2II_A.1.1.1 | changes the protein: V451 becomes A; travels with 7 other SNPs in the same genomes (one lineage's fingerprint) |
| 8923 T>G | NS5 (NS5 polymerase part) | 7/569 (1.23%) | 2015 | 2II_A.1.1.1 | changes the protein: Y452 becomes D; travels with 7 other SNPs in the same genomes (one lineage's fingerprint) |
| 8925 C>G | NS5 (NS5 polymerase part) | 6/569 (1.05%) | 2015 | 2II_A.1.1.1 | would cut the NS5 protein short at position 452 (a 'stop' signal) - probably a sequencing/assembly error; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint) |
| 8927 A>C | NS5 (NS5 polymerase part) | 6/569 (1.05%) | 2015 | 2II_A.1.1.1 | changes the protein: N453 becomes T; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint) |
| 8931 G>C | NS5 (NS5 polymerase part) | 6/569 (1.05%) | 2015 | 2II_A.1.1.1 | changes the protein: M454 becomes I; rare: just above the 5-genome cut-off; travels with 7 other SNPs in the same genomes (one lineage's fingerprint) |
| 9090 G>C | NS5 (NS5 polymerase part) | 8/569 (1.41%) | 2017 | 2II_A.1.1.1/NA | silent change: V stays V (protein unchanged) |
| 9149 G>A | NS5 (NS5 polymerase part) | 5/569 (0.88%) | 2015 | NA | changes the protein: G527 becomes E; rare: just above the 5-genome cut-off |
| 9775 G>T | NS5 (NS5 polymerase part) | 5/569 (0.88%) | 2018 | NA | changes the protein: G736 becomes C; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Costa Rica |
| 10614 A>G | 3' UTR | 8/569 (1.41%) | 2015 | NA | sits in the non-coding 3' UTR (not turned into protein) |
| 10671 T>C | 3' UTR | 14/569 (2.46%) | 2017 | 2II_F.1.1/NA | sits in the non-coding 3' UTR (not turned into protein) |

### DENV2 - Colombia (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2953 T>G | NS1 | 9/139 (6.47%) | 2014, 2015, 2016 | 2III_D.3/NA | changes the protein: F178 becomes V; travels with 1 other SNP in the same genomes; same codon also changed in Indonesia |
| 4006 G>C | NS2A | 6/139 (4.32%) | 2022, 2023 | 2II_F.1.1.2 | changes the protein: V177 becomes L; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 9190 A>C | NS5 (NS5 polymerase part) | 10/139 (7.19%) | 2000, 2014, 2015, 2016 | 2III_D.3/NA | silent change: R stays R (protein unchanged); travels with 1 other SNP in the same genomes |

### DENV2 - Costa Rica (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 4246 A>G | NS2B | 30/58 (51.72%) | 2023, 2024 | 2III_D.1.2 | changes the protein: T39 becomes A; dominant: most genomes from this country carry it; recent genomes only (2022 or later) |
| 4619 A>T | NS3 (NS3 protease part) | 14/58 (24.14%) | 2023, 2024 | 2III_D.1.2 | changes the protein: Y33 becomes F; recent genomes only (2022 or later) |
| 5862 G>A | NS3 (NS3 helicase part) | 16/58 (27.59%) | 2023, 2024 | 2III_D.1.2 | changes the protein: M447 becomes I; dominant: most genomes from this country carry it; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |
| 9777 C>A | NS5 (NS5 polymerase part) | 19/58 (32.76%) | 2023, 2024 | 2III_D.1.2 | silent change: G stays G (protein unchanged); dominant: most genomes from this country carry it; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later); same codon also changed in China |
| 9856 A>T | NS5 (NS5 polymerase part) | 19/58 (32.76%) | 2023, 2024 | 2III_D.1.2 | changes the protein: S763 becomes C; dominant: most genomes from this country carry it; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); recent genomes only (2022 or later) |

### DENV2 - Cuba (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 5160 A>T | NS3 (NS3 helicase part) | 6/8 (75.0%) | NA | NA | changes the protein: K213 becomes N; rare: just above the 5-genome cut-off |

### DENV2 - Ecuador (6 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 4359 A>G | NS2B | 16/232 (6.9%) | 2014, 2015 | 2III_D.3/NA | changes the protein: I76 becomes M; travels with 1 other SNP in the same genomes |
| 5234 T>A | NS3 (NS3 helicase part) | 27/232 (11.64%) | 2024, 2025 | 2II_F.1.1.2 | changes the protein: L238 becomes H; recent genomes only (2022 or later) |
| 5520 A>C | NS3 (NS3 helicase part) | 5/232 (2.16%) | 2023, 2024 | 2III_D.2 | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 5899 A>T | NS3 (NS3 helicase part) | 9/232 (3.88%) | 2024, 2025 | 2II_F.1.1.2 | would cut the NS3 protein short at position 460 (a 'stop' signal) - probably a sequencing/assembly error; recent genomes only (2022 or later) |
| 8073 A>T | NS5 (NS5 methyltransferase part) | 11/232 (4.74%) | 2021, 2023, 2024 | 2III_D.2/2II_F.1.1.2 | silent change: V stays V (protein unchanged) |
| 8187 G>T | NS5 (NS5 methyltransferase part) | 16/232 (6.9%) | 2014, 2015 | 2III_D.3/NA | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes; same codon also changed in Senegal |

### DENV2 - India ★ (4 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 3768 C>G | NS2A | 6/106 (5.66%) | 2016, 2017, 2018, 2021 | 2II_A.2.1 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 6882 A>T | NS4B | 6/106 (5.66%) | 2016, 2017, 2018, 2021 | 2II_A.2.1 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 10091 A>G | NS5 (NS5 polymerase part) | 5/106 (4.72%) | 2023 | 2II_F.1.1 | changes the protein: K841 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 10522 T>G | 3' UTR | 6/106 (5.66%) | 2014, 2021 | 2II_A/NA | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off |

### DENV2 - Indonesia (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2954 T>A | NS1 | 5/69 (7.25%) | 2007, 2008 | 2II_D.3 | changes the protein: F178 becomes Y; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010); same codon also changed in Colombia |
| 8052 A>T | NS5 (NS5 methyltransferase part) | 5/69 (7.25%) | 2007, 2008 | 2II_D.3 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |

### DENV2 - Laos (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 10497 T>A | 3' UTR | 5/93 (5.38%) | 2019 | 2II_F.1.1 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off |

### DENV2 - Malaysia (72 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 171 T>G | C | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 336 T>G | C | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 406 A>C | C | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: M104 becomes L; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 420 G>T | C | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 489 A>C | prM (pr part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: Q17 becomes H; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 915 A>T | prM (pr part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 951 A>T | E (E domain I) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 1164 A>T | E (E domain II) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 1404 A>C | E (E domain I) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 1449 A>C | E (E domain I) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 1464 A>T | E (E domain I) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2244 C>G | E (E stem/membrane anchor) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2377 T>A | E (E stem/membrane anchor) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: L481 becomes M; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2502 A>C | NS1 | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2660 C>A | NS1 | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | would cut the NS1 protein short at position 80 (a 'stop' signal) - probably a sequencing/assembly error; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2772 A>C | NS1 | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2928 A>C | NS1 | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3129 G>C | NS1 | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3195 A>C | NS1 | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3244 A>T | NS1 | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: M275 becomes L; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3437 A>G | NS1 | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: K339 becomes R; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3486 G>T | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3573 A>T | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3615 G>C | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3789 T>G | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3913 G>T | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: A146 becomes S; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3987 A>T | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 4089 A>C | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 4108 C>T | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: L211 becomes F; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 4127 A>C | NS2A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: K217 becomes T; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 4164 C>G | NS2B | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 4548 A>T | NS3 (NS3 protease part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 4632 A>T | NS3 (NS3 protease part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 4845 C>G | NS3 (NS3 protease part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5001 A>T | NS3 (NS3 protease part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 5112 G>T | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5184 G>C | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: L221 becomes F; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5224 C>T | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: L235 becomes F; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5238 A>T | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5421 C>A | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5547 T>G | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5712 T>G | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5754 A>T | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5796 C>G | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5940 A>C | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 6006 A>C | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 6084 C>G | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 6279 G>C | NS3 (NS3 helicase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 6403 A>G | NS4A | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: M10 becomes V; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 6899 G>C | NS4B | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: S25 becomes T; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 6960 A>C | NS4B | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 7156 C>T | NS4B | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: L111 becomes F; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 7212 A>C | NS4B | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 7263 T>G | NS4B | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 7620 G>T | NS5 (NS5 methyltransferase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: L17 becomes F; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 7731 T>G | NS5 (NS5 methyltransferase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 7746 A>C | NS5 (NS5 methyltransferase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8061 C>G | NS5 (NS5 methyltransferase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8109 A>G | NS5 (NS5 methyltransferase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: I180 becomes M; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8124 A>C | NS5 (NS5 methyltransferase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8262 A>C | NS5 (NS5 methyltransferase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8394 T>A | NS5 (NS5 linker) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: D275 becomes E; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8412 A>C | NS5 (NS5 linker) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 8583 G>C | NS5 (NS5 polymerase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8718 A>C | NS5 (NS5 polymerase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: K383 becomes N; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 8771 G>C | NS5 (NS5 polymerase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: R401 becomes T; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 8877 C>G | NS5 (NS5 polymerase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: D436 becomes E; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 9246 A>T | NS5 (NS5 polymerase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 9478 A>T | NS5 (NS5 polymerase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: I637 becomes F; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Senegal |
| 9597 C>G | NS5 (NS5 polymerase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | changes the protein: S676 becomes R; rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 9939 A>C | NS5 (NS5 polymerase part) | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 10361 A>C | 3' UTR | 5/28 (17.86%) | 2008, 2024 | 2VI/NA | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; travels with 71 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |

### DENV2 - Mali (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 4953 A>T | NS3 (NS3 protease part) | 27/32 (84.38%) | 2024 | 2II_F.1.1 | silent change: G stays G (protein unchanged); dominant: most genomes from this country carry it; recent genomes only (2022 or later) |

### DENV2 - Mexico (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 199 C>G | C | 13/61 (21.31%) | 2022 | 2III_D.1.2 | changes the protein: L35 becomes V; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 10281 A>T | 3' UTR | 5/61 (8.2%) | 2022, 2023 | 2III_D.1.2 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 10352 G>C | 3' UTR | 13/61 (21.31%) | 2022 | 2III_D.1.2 | sits in the non-coding 3' UTR (not turned into protein); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |

### DENV2 - New Caledonia (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 8435 A>C | NS5 (NS5 linker) | 29/38 (76.32%) | 2018, 2019, 2020 | 2II_C.1 | changes the protein: E289 becomes A; dominant: most genomes from this country carry it |

### DENV2 - Nicaragua (6 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 86 G>T | 5' UTR | 9/241 (3.73%) | 2018 | 2III_D.1.2 | sits in the non-coding 5' UTR (not turned into protein); travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 88 A>T | 5' UTR | 9/241 (3.73%) | 2018 | 2III_D.1.2 | sits in the non-coding 5' UTR (not turned into protein); travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 90 A>C | 5' UTR | 9/241 (3.73%) | 2018 | 2III_D.1.2 | sits in the non-coding 5' UTR (not turned into protein); travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 96 G>A | 5' UTR | 9/241 (3.73%) | 2018 | 2III_D.1.2 | sits in the non-coding 5' UTR (not turned into protein); travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 2940 A>T | NS1 | 6/241 (2.49%) | 2007, 2009 | NA | changes the protein: E173 becomes D; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 5254 C>A | NS3 (NS3 helicase part) | 51/241 (21.16%) | 2004, 2005, 2006, 2007, 2009 | 2III_D.1.3/NA | changes the protein: P245 becomes T; old genomes only (before 2010) |

### DENV2 - Pakistan ★ (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 8868 G>C | NS5 (NS5 polymerase part) | 5/44 (11.36%) | 2024 | 2II_F.1.1 | changes the protein: E433 becomes D; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV2 - Peru (7 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 916 G>T | prM (pr part) | 8/179 (4.47%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: A69 becomes S; recent genomes only (2022 or later) |
| 1424 A>G | E (E domain I) | 5/179 (2.79%) | 2023 | 2II_F.1.1.2 | changes the protein: K163 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later); same codon also changed in Brazil |
| 1911 A>T | E (E domain III) | 5/179 (2.79%) | 2023 | 2II_F.1.1.2 | changes the protein: Q325 becomes H; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3619 A>T | NS2A | 9/179 (5.03%) | 2023, 2024 | 2II_F.1.1.2 | changes the protein: M48 becomes L; recent genomes only (2022 or later) |
| 5085 G>T | NS3 (NS3 helicase part) | 6/179 (3.35%) | 2023 | 2II_F.1.1.2 | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 6031 A>C | NS3 (NS3 helicase part) | 10/179 (5.59%) | 2019, 2021, 2023 | 2II_F.1.1.2 | changes the protein: I504 becomes L |
| 7815 T>A | NS5 (NS5 methyltransferase part) | 5/179 (2.79%) | 2022, 2023 | 2II_F.1.1.2 | would cut the NS5 protein short at position 82 (a 'stop' signal) - probably a sequencing/assembly error; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV2 - Philippines (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 4929 A>G | NS3 (NS3 protease part) | 8/56 (14.29%) | 2015, 2018 | 2II_C | silent change: G stays G (protein unchanged) |
| 5109 A>C | NS3 (NS3 helicase part) | 12/56 (21.43%) | 2015, 2018, 2019 | 2II_C/2II_C.1 | silent change: G stays G (protein unchanged) |
| 10297 G>C | 3' UTR | 6/56 (10.71%) | 2018 | 2II_C | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off |

### DENV2 - Puerto Rico (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1920 G>C | E (E domain III) | 12/72 (16.67%) | 2023, 2024 | 2III_C.1.2 | silent change: G stays G (protein unchanged); recent genomes only (2022 or later) |

### DENV2 - Réunion (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 952 A>T | E (E domain I) | 20/814 (2.46%) | 2024 | 2II_F.1.1.3 | changes the protein: M6 becomes L; recent genomes only (2022 or later) |
| 2668 G>C | NS1 | 11/814 (1.35%) | 2024 | 2II_F.1.1.6 | changes the protein: E83 becomes Q; recent genomes only (2022 or later) |
| 3681 A>T | NS2A | 46/814 (5.65%) | 2024 | 2II_F.1.1.6 | silent change: I stays I (protein unchanged); recent genomes only (2022 or later) |
| 6225 G>T | NS3 (NS3 helicase part) | 13/814 (1.6%) | 2024 | 2II_F.1.1.6 | changes the protein: K568 becomes N; recent genomes only (2022 or later) |
| 8869 C>A | NS5 (NS5 polymerase part) | 16/814 (1.97%) | 2024 | 2II_F.1.1.3/2II_F.1.1.6 | changes the protein: L434 becomes M; recent genomes only (2022 or later) |

### DENV2 - Saudi Arabia (10 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1494 T>G | E (E domain I) | 7/796 (0.88%) | 2024 | 2II_F.1.1 | silent change: S stays S (protein unchanged); recent genomes only (2022 or later) |
| 1699 T>C | E (E domain II) | 5/796 (0.63%) | 2024 | 2II_F.1.1 | changes the protein: S255 becomes P; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3504 A>T | NS2A | 5/796 (0.63%) | 2024 | 2II_F.1.1 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 3581 T>C | NS2A | 5/796 (0.63%) | 2024 | 2II_F.1.1 | changes the protein: L35 becomes P; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4554 A>C | NS3 (NS3 protease part) | 37/796 (4.65%) | 2024 | 2II_F.1.1 | silent change: P stays P (protein unchanged); recent genomes only (2022 or later) |
| 5585 A>G | NS3 (NS3 helicase part) | 64/796 (8.04%) | 2023, 2024 | 2II_F.1.1 | changes the protein: K355 becomes R; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 6013 A>G | NS3 (NS3 helicase part) | 64/796 (8.04%) | 2023, 2024 | 2II_F.1.1 | changes the protein: I498 becomes V; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 7149 A>C | NS4B | 7/796 (0.88%) | 2024 | 2II_F.1.1 | silent change: T stays T (protein unchanged); recent genomes only (2022 or later) |
| 9907 T>A | NS5 (NS5 polymerase part) | 28/796 (3.52%) | 2024 | 2II_F.1.1 | changes the protein: C780 becomes S; recent genomes only (2022 or later) |
| 10324 A>G | 3' UTR | 6/796 (0.75%) | 2024 | 2II_F.1.1 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV2 - Senegal (52 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 408 G>C | C | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: M104 becomes I; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 420 G>C | C | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 487 C>A | prM (pr part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: Q17 becomes K; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 682 A>T | prM (pr part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: T82 becomes S; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 684 C>G | prM (pr part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 843 G>T | prM (pr part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: M44 becomes I; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 909 A>T | prM (pr part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: L66 becomes F; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 951 A>C | E (E domain I) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 1236 A>C | E (E domain II) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 1242 A>T | E (E domain II) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 1449 A>T | E (E domain I) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 1676 A>G | E (E domain II) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: K247 becomes R; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 1775 C>T | E (E domain I) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: T280 becomes I; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2271 A>C | E (E stem/membrane anchor) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2370 A>C | E (E stem/membrane anchor) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2697 C>G | NS1 | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: D92 becomes E; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 2968 C>T | NS1 | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: L183 becomes F; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3039 C>G | NS1 | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3255 T>G | NS1 | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: D278 becomes E; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3678 C>G | NS2A | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: D67 becomes E; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3700 C>T | NS2A | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: L75 becomes F; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3781 A>T | NS2A | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: M102 becomes L; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 3987 A>C | NS2A | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 4110 C>G | NS2A | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 4127 A>T | NS2A | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: K217 becomes I; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 4335 A>C | NS2B | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 4653 A>T | NS3 (NS3 protease part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5001 A>C | NS3 (NS3 protease part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 5670 A>T | NS3 (NS3 helicase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5841 G>C | NS3 (NS3 helicase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 5868 G>T | NS3 (NS3 helicase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Brazil |
| 6006 A>T | NS3 (NS3 helicase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 6279 G>T | NS3 (NS3 helicase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 6472 A>T | NS4A | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: T33 becomes S; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 6624 G>C | NS4A | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 6885 C>G | NS4B | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 6899 G>T | NS4B | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: S25 becomes I; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 6921 A>C | NS4B | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8043 A>C | NS5 (NS5 methyltransferase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8187 G>C | NS5 (NS5 methyltransferase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Ecuador |
| 8412 A>T | NS5 (NS5 linker) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 8718 A>T | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: K383 becomes N; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 8768 C>G | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: T400 becomes R; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8769 A>T | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8772 A>T | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: R401 becomes S; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 8844 T>G | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 8877 C>A | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: D436 becomes E; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |
| 8901 A>C | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: E444 becomes D; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 9006 T>A | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 9348 A>T | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 9384 C>G | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage |
| 9478 A>C | NS5 (NS5 polymerase part) | 5/18 (27.78%) | 1990, 1999, 2023 | 2VI/NA | changes the protein: I637 becomes L; rare: just above the 5-genome cut-off; travels with 51 other SNPs in the same genomes (one lineage's fingerprint); marker of the sylvatic (forest-cycle) lineage; same codon also changed in Malaysia |

### DENV2 - Singapore (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 34 T>C | 5' UTR | 13/192 (6.77%) | 2011, 2012, 2013 | NA | sits in the non-coding 5' UTR (not turned into protein) |
| 1995 A>C | E (E domain III) | 59/192 (30.73%) | 2011, 2012, 2013 | NA | silent change: T stays T (protein unchanged); dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes |
| 2430 T>G | NS1 | 59/192 (30.73%) | 2011, 2012, 2013 | NA | silent change: G stays G (protein unchanged); dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes |
| 2439 G>C | NS1 | 38/192 (19.79%) | 2011, 2012, 2013 | NA | silent change: V stays V (protein unchanged) |
| 10687 C>T | 3' UTR | 6/192 (3.12%) | 2012, 2013, 2014 | NA | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off |

### DENV2 - Solomon Islands (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2025 C>G | E (E domain III) | 6/6 (100.0%) | 2023, 2024 | 2II_E.2 | changes the protein: S363 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV2 - Somalia (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2904 A>T | NS1 | 6/8 (75.0%) | 2023 | 2II_A.2.2 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV2 - Sri Lanka ★ (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 850 G>T | prM (pr part) | 7/211 (3.32%) | 2018, 2019 | 2II_F.1.1 | changes the protein: A47 becomes S; travels with 1 other SNP in the same genomes |
| 857 T>A | prM (pr part) | 6/211 (2.84%) | 2018, 2019 | 2II_F.1.1 | changes the protein: L49 becomes Q; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 858 G>T | prM (pr part) | 9/211 (4.27%) | 2018, 2019 | 2II_F.1.1 | silent change: L stays L (protein unchanged); SOUTH ASIA |
| 4470 A>C | NS2B | 5/211 (2.37%) | 2017, 2019 | 2II_F.1.1 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off |
| 5424 A>T | NS3 (NS3 helicase part) | 8/211 (3.79%) | 2018 | 2II_F.1.1 | silent change: S stays S (protein unchanged); SOUTH ASIA |

### DENV2 - Thailand (12 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 704 A>T | prM (pr part) | 8/362 (2.21%) | 2010, 2011 | 2V_A.1 | changes the protein: E89 becomes V |
| 765 A>C | prM (pr part) | 5/362 (1.38%) | 2001 | NA | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 1504 G>A | E (E domain I) | 8/362 (2.21%) | 2001 | NA | changes the protein: G190 becomes S; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 2559 C>A | NS1 | 6/362 (1.66%) | 2012 | 2V_A | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off |
| 3671 C>T | NS2A | 8/362 (2.21%) | 2007, 2009, 2010, 2011, 2012 | 2V_A/2V_A.1 | changes the protein: T65 becomes M |
| 4086 A>T | NS2A | 6/362 (1.66%) | 2010, 2012 | 2V_A | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 4697 T>C | NS3 (NS3 protease part) | 12/362 (3.31%) | 2001 | NA | changes the protein: M59 becomes T; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 6164 A>T | NS3 (NS3 helicase part) | 7/362 (1.93%) | 2001 | NA | changes the protein: Y548 becomes F; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 7260 A>C | NS4B | 6/362 (1.66%) | 2012 | 2V_A | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 8031 C>G | NS5 (NS5 methyltransferase part) | 6/362 (1.66%) | 2010, 2012 | 2V_A | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 8580 G>C | NS5 (NS5 polymerase part) | 14/362 (3.87%) | 2001, 2004 | 2V_E/NA | changes the protein: M337 becomes I; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 9266 A>G | NS5 (NS5 polymerase part) | 5/362 (1.38%) | 2012 | 2V_A | changes the protein: E566 becomes G; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |

### DENV2 - United States (9 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1006 G>A | E (E domain I) | 8/320 (2.5%) | 2019, 2022 | 2III_D.1.1 | changes the protein: V24 becomes I; travels with 1 other SNP in the same genomes |
| 2916 C>A | NS1 | 9/320 (2.81%) | 2005, 2006, 2007 | NA | silent change: T stays T (protein unchanged); old genomes only (before 2010) |
| 3525 A>T | NS2A | 88/320 (27.5%) | 1994...2007 | NA | silent change: A stays A (protein unchanged); dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 3691 G>A | NS2A | 11/320 (3.44%) | 1992, 1993, 1994, 1995, 1996 | NA | changes the protein: V72 becomes M; old genomes only (before 2010) |
| 4410 A>T | NS2B | 63/320 (19.69%) | 1996...2007 | NA | changes the protein: Q93 becomes H; old genomes only (before 2010) |
| 6609 A>C | NS4A | 7/320 (2.19%) | 2006, 2007 | NA | silent change: I stays I (protein unchanged); old genomes only (before 2010) |
| 7310 C>A | NS4B | 8/320 (2.5%) | 2019, 2022 | 2III_D.1.1 | changes the protein: P162 becomes Q; travels with 1 other SNP in the same genomes |
| 8541 G>T | NS5 (NS5 polymerase part) | 86/320 (26.88%) | 1994...2007 | NA | silent change: V stays V (protein unchanged); dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 10248 G>T | NS5 (NS5 polymerase part) | 8/320 (2.5%) | 2019, 2022 | 2III_C.2/2III_D.1.1 | changes the protein: E893 becomes D |

### DENV2 - Vietnam (8 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 456 T>A | prM (pr part) | 24/455 (5.27%) | 2001, 2003, 2004, 2005 | 2III_A.1/NA | silent change: R stays R (protein unchanged); old genomes only (before 2010) |
| 555 G>T | prM (pr part) | 33/455 (7.25%) | 1999...2005 | 2III_A.1/NA | changes the protein: M39 becomes I; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 4173 G>T | NS2B | 30/455 (6.59%) | 1999...2005 | 2III_A.1/NA | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 6642 C>A | NS4A | 7/455 (1.54%) | 1999, 2002, 2003, 2004, 2019 | 2II_A.1.1.1/NA | silent change: I stays I (protein unchanged) |
| 7701 C>G | NS5 (NS5 methyltransferase part) | 10/455 (2.2%) | 2019, 2020, 2023 | 2II_F.2.1/NA | silent change: G stays G (protein unchanged) |
| 9392 G>C | NS5 (NS5 polymerase part) | 20/455 (4.4%) | 2019, 2020, 2022, 2023 | 2II_F.1.1 | changes the protein: G608 becomes A |
| 9936 A>T | NS5 (NS5 polymerase part) | 12/455 (2.64%) | 2001, 2002, 2003, 2004, 2006 | NA | silent change: P stays P (protein unchanged); old genomes only (before 2010) |
| 10029 A>T | NS5 (NS5 polymerase part) | 5/455 (1.1%) | 2006, 2018 | 2V_A.1.1/NA | changes the protein: E820 becomes D; rare: just above the 5-genome cut-off |

### DENV3 - Bangladesh ★ (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1123 G>T | E (E domain II) | 8/45 (17.78%) | 2002, NA | NA | silent change: G stays G (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 7738 T>A | NS5 (NS5 methyltransferase part) | 7/45 (15.56%) | 2002, NA | NA | silent change: G stays G (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 8293 G>T | NS5 (NS5 methyltransferase part) | 5/45 (11.11%) | 2021 | 3I_A.2 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off |

### DENV3 - Brazil (14 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 864 A>G | prM (pr part) | 5/523 (0.96%) | 2024, 2025 | 3III_B.3.2 | changes the protein: Y52 becomes C; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 1465 A>G | E (E domain I) | 47/523 (8.99%) | 2025, 2026 | 3III_B.3.2 | silent change: G stays G (protein unchanged); recent genomes only (2022 or later) |
| 3664 T>A | NS2A | 11/523 (2.1%) | 2024, 2025 | 3III_B.3.2 | silent change: S stays S (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3715 A>T | NS2A | 10/523 (1.91%) | 2025, 2026 | 3III_B.3.2 | changes the protein: K82 becomes N; recent genomes only (2022 or later) |
| 3913 A>G | NS2A | 19/523 (3.63%) | 2025, 2026 | 3III_B.3.2 | silent change: A stays A (protein unchanged); recent genomes only (2022 or later) |
| 4507 C>A | NS2B | 17/523 (3.25%) | 2006, 2007 | 3III_C.2.2 | silent change: T stays T (protein unchanged); old genomes only (before 2010) |
| 6179 A>T | NS3 (NS3 helicase part) | 10/523 (1.91%) | 2024, 2025 | 3III_B.3.2 | changes the protein: I556 becomes F; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9794 G>T | NS5 (NS5 polymerase part) | 5/523 (0.96%) | 2006, 2007, 2009 | 3III_C.2 | changes the protein: A744 becomes S; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 9910 A>T | NS5 (NS5 polymerase part) | 6/523 (1.15%) | 2006, 2007, 2009 | 3III_C.2 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 9954 T>C | NS5 (NS5 polymerase part) | 5/523 (0.96%) | 2026 | 3III_B.3.2 | changes the protein: I797 becomes T; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 10020 A>G | NS5 (NS5 polymerase part) | 144/523 (27.53%) | 2024, 2025, 2026 | 3III_B.3.2 | changes the protein: E819 becomes G; dominant: most genomes from this country carry it; recent genomes only (2022 or later) |
| 10129 C>A | NS5 (NS5 polymerase part) | 56/523 (10.71%) | 2024, 2025, 2026 | 3III_B.3.2 | silent change: S stays S (protein unchanged); recent genomes only (2022 or later) |
| 10137 C>G | NS5 (NS5 polymerase part) | 7/523 (1.34%) | 2025, 2026 | 3III_B.3.2 | changes the protein: T858 becomes S; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 10139 T>A | NS5 (NS5 polymerase part) | 6/523 (1.15%) | 2025, 2026 | 3III_B.3.2 | changes the protein: W859 becomes R; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |

### DENV3 - Cambodia (4 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 3505 C>A | NS2A | 7/86 (8.14%) | 2000, 2001, 2002 | 3II_A | silent change: V stays V (protein unchanged); old genomes only (before 2010); same codon also changed in Thailand |
| 8127 C>A | NS5 (NS5 methyltransferase part) | 10/86 (11.63%) | 2007, 2008 | 3II_A.2 | changes the protein: T188 becomes N; old genomes only (before 2010) |
| 8836 T>A | NS5 (NS5 polymerase part) | 15/86 (17.44%) | 2026 | 3I_A | silent change: A stays A (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 10279 G>T | 3' UTR | 15/86 (17.44%) | 2026 | 3I_A | sits in the non-coding 3' UTR (not turned into protein); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |

### DENV3 - China (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 6323 G>A | NS3 (NS3 helicase part) | 5/122 (4.1%) | 2013 | 3II_B | changes the protein: D604 becomes N; rare: just above the 5-genome cut-off |
| 10579 A>T | 3' UTR | 20/122 (16.39%) | 2013, 2014 | 3II_B/NA | sits in the non-coding 3' UTR (not turned into protein) |

### DENV3 - Colombia (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1987 A>C | E (E domain III) | 5/67 (7.46%) | 2014, 2015, 2016 | 3III_C.2 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off |
| 6733 A>T | NS4A | 8/67 (11.94%) | 2024 | 3III_C.1 | silent change: P stays P (protein unchanged); recent genomes only (2022 or later) |

### DENV3 - Cote d'Ivoire (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 10574 G>C | 3' UTR | 9/52 (17.31%) | 2024 | 3III_B.2 | sits in the non-coding 3' UTR (not turned into protein); recent genomes only (2022 or later) |

### DENV3 - Cuba (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1901 G>C | E (E domain III) | 19/92 (20.65%) | 2023 | 3III_B.3.2 | changes the protein: E323 becomes Q; recent genomes only (2022 or later) |
| 9826 G>T | NS5 (NS5 polymerase part) | 7/92 (7.61%) | 2023 | 3III_B.3.2 | silent change: L stays L (protein unchanged); recent genomes only (2022 or later) |

### DENV3 - Ecuador (10 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 742 A>C | prM (pr part) | 5/88 (5.68%) | 2024 | 3III_C.1 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 2593 A>T | NS1 | 41/88 (46.59%) | 2024, 2025, 2026 | 3III_C.1 | silent change: T stays T (protein unchanged); dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 3818 C>T | NS2A | 5/88 (5.68%) | 2024, 2025 | 3III_B.3.2/3III_C.1 | changes the protein: P117 becomes S; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4396 T>A | NS2B | 44/88 (50.0%) | 2022, 2024, 2025, 2026 | 3III_C.1 | silent change: T stays T (protein unchanged); dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later); same codon also changed in Thailand |
| 4909 T>G | NS3 (NS3 protease part) | 6/88 (6.82%) | 2026 | 3III_B.3.2 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 5128 T>A | NS3 (NS3 helicase part) | 7/88 (7.95%) | 2025, 2026 | 3III_C.1 | silent change: L stays L (protein unchanged); recent genomes only (2022 or later) |
| 5506 T>G | NS3 (NS3 helicase part) | 5/88 (5.68%) | 2025 | 3III_C.1 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 6437 A>G | NS4A | 8/88 (9.09%) | 2025, 2026 | 3III_B.3.2 | changes the protein: N23 becomes D; recent genomes only (2022 or later) |
| 6661 G>C | NS4A | 19/88 (21.59%) | 2024, 2025, 2026 | 3III_B.3.2 | changes the protein: M97 becomes I; recent genomes only (2022 or later) |
| 8929 C>G | NS5 (NS5 polymerase part) | 5/88 (5.68%) | 2025, 2026 | 3III_B.3.2/3III_C.1 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV3 - India ★ (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 616 A>T | prM (pr part) | 5/109 (4.59%) | 2024, 2025 | 3III_B.3 | changes the protein: E60 becomes D; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 5689 C>G | NS3 (NS3 helicase part) | 12/109 (11.01%) | 2022, 2024 | 3III_B.3 | changes the protein: D392 becomes E; recent genomes only (2022 or later) |
| 8020 A>C | NS5 (NS5 methyltransferase part) | 6/109 (5.5%) | 2024 | 3III_B.3.1 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV3 - Indonesia (4 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2543 A>T | NS1 | 5/80 (6.25%) | 2022 | 3I_A.1 | changes the protein: T44 becomes S; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 4051 G>T | NS2A | 7/80 (8.75%) | 2007, 2008 | 3I_A | changes the protein: M194 becomes I; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5265 A>C | NS3 (NS3 helicase part) | 7/80 (8.75%) | 2007, 2008 | 3I_A | changes the protein: E251 becomes A; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 7381 A>C | NS4B | 7/80 (8.75%) | 2007, 2008 | 3I_A | silent change: S stays S (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |

### DENV3 - Malaysia (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 4561 A>T | NS3 (NS3 protease part) | 9/22 (40.91%) | 2019, 2020 | 3I_A | silent change: A stays A (protein unchanged); dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes; same codon also changed in Philippines |
| 6794 C>T | 2K | 9/22 (40.91%) | 2019, 2020 | 3I_A | changes the protein: L15 becomes F; dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes |
| 7694 G>A | NS5 (NS5 methyltransferase part) | 5/22 (22.73%) | 2019 | 3I_A | changes the protein: G44 becomes R; rare: just above the 5-genome cut-off |

### DENV3 - Mali (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 3330 A>G | NS1 | 5/28 (17.86%) | 2023 | 3III_B.2 | changes the protein: K306 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV3 - Mexico (4 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 9453 A>G | NS5 (NS5 polymerase part) | 6/46 (13.04%) | 2022, 2023 | 3III_C.2.1 | changes the protein: K630 becomes R; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |
| 9660 G>T | NS5 (NS5 polymerase part) | 5/46 (10.87%) | 2022 | 3III_C.2.1 | changes the protein: G699 becomes V; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9664 G>T | NS5 (NS5 polymerase part) | 5/46 (10.87%) | 2022 | 3III_C.2.1 | changes the protein: W700 becomes C; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 10510 G>T | 3' UTR | 15/46 (32.61%) | 2022, 2023 | 3III_C.2.1 | sits in the non-coding 3' UTR (not turned into protein); dominant: most genomes from this country carry it; recent genomes only (2022 or later) |

### DENV3 - New Caledonia (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1203 A>T | E (E domain II) | 7/45 (15.56%) | 2017 | 3I_A | changes the protein: Y90 becomes F |
| 4174 G>C | NS2B | 20/45 (44.44%) | 2014 | 3I_A | silent change: L stays L (protein unchanged); dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes |
| 10205 G>A | NS5 (NS5 polymerase part) | 19/45 (42.22%) | 2014 | 3I_A | changes the protein: D881 becomes N; dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes |

### DENV3 - Nicaragua (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2739 T>A | NS1 | 11/168 (6.55%) | 2009 | 3III_C.2.1 | changes the protein: M109 becomes K; old genomes only (before 2010) |
| 3104 C>A | NS1 | 8/168 (4.76%) | 2009, 2010, 2011, 2013 | 3III_C.2.1 | changes the protein: L231 becomes I; travels with 1 other SNP in the same genomes |
| 4352 A>G | NS2B | 5/168 (2.98%) | 2009 | 3III_C.2.1 | changes the protein: T77 becomes A; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 8347 T>G | NS5 (NS5 methyltransferase part) | 8/168 (4.76%) | 2009, 2010, 2011, 2013 | 3III_C.2.1 | silent change: T stays T (protein unchanged); travels with 1 other SNP in the same genomes |
| 8628 A>G | NS5 (NS5 polymerase part) | 5/168 (2.98%) | 2009 | 3III_C.2.1 | changes the protein: K355 becomes R; rare: just above the 5-genome cut-off; old genomes only (before 2010) |

### DENV3 - Peru (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1957 A>C | E (E domain III) | 47/97 (48.45%) | 2002...2009 | 3III_C.2 | changes the protein: Q341 becomes H; dominant: most genomes from this country carry it; old genomes only (before 2010) |
| 7063 A>T | NS4B | 9/97 (9.28%) | 2007, 2008 | 3III_C.2 | silent change: G stays G (protein unchanged); old genomes only (before 2010) |

### DENV3 - Philippines (16 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 57 G>A | 5' UTR | 28/182 (15.38%) | 2017, 2018, 2019 | 3I_C | sits in the non-coding 5' UTR (not turned into protein); travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 304 A>C | C | 12/182 (6.59%) | 2017, 2018, 2019, 2020 | 3I_C | silent change: G stays G (protein unchanged) |
| 307 C>A | C | 5/182 (2.75%) | 2018 | 3I_C | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off |
| 1304 C>G | E (E domain II) | 7/182 (3.85%) | 2017, 2018, 2019, 2020 | 3I_C | changes the protein: P124 becomes A; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 3620 A>C | NS2A | 28/182 (15.38%) | 2017, 2018, 2019 | 3I_C | silent change: R stays R (protein unchanged); travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 4075 A>T | NS2A | 27/182 (14.84%) | 2017, 2018, 2019 | 3I_C | silent change: P stays P (protein unchanged); travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 4318 T>A | NS2B | 30/182 (16.48%) | 2017, 2018, 2019 | 3I_C | silent change: A stays A (protein unchanged); travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 4561 A>C | NS3 (NS3 protease part) | 12/182 (6.59%) | 2017, 2018, 2019 | 3I_C | silent change: A stays A (protein unchanged); same codon also changed in Malaysia |
| 6524 A>G | NS4A | 5/182 (2.75%) | 2016, 2018 | 3I_C | changes the protein: M52 becomes V; rare: just above the 5-genome cut-off |
| 6883 T>G | NS4B | 7/182 (3.85%) | 2017, 2018, 2019, 2020 | 3I_C | silent change: V stays V (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 7938 A>G | NS5 (NS5 methyltransferase part) | 5/182 (2.75%) | 2018, 2019 | 3I_C | changes the protein: K125 becomes R; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 8029 A>C | NS5 (NS5 methyltransferase part) | 8/182 (4.4%) | 2018 | 3I_C | silent change: T stays T (protein unchanged) |
| 8368 A>T | NS5 (NS5 linker) | 33/182 (18.13%) | 2015, 2017, 2018, 2019 | 3I_C | silent change: P stays P (protein unchanged); travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 8497 A>C | NS5 (NS5 linker) | 7/182 (3.85%) | 2017, 2018, 2019, 2020 | 3I_C | changes the protein: K311 becomes N; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 9494 A>T | NS5 (NS5 polymerase part) | 5/182 (2.75%) | 2018, 2019 | 3I_C | changes the protein: T644 becomes S; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 10285 G>A | 3' UTR | 11/182 (6.04%) | 2008, 2015, 2016, 2017 | 3I_C | sits in the non-coding 3' UTR (not turned into protein) |

### DENV3 - Puerto Rico (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2527 C>A | NS1 | 6/141 (4.26%) | 1999, 2003, 2005, 2006 | 3III_C.2 | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 8686 G>T | NS5 (NS5 polymerase part) | 6/141 (4.26%) | 2002, 2003, 2004 | 3III_C.1 | changes the protein: E374 becomes D; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 8859 A>T | NS5 (NS5 polymerase part) | 16/141 (11.35%) | 1999...2004 | 3III_C.1 | changes the protein: K432 becomes I; old genomes only (before 2010) |

### DENV3 - Réunion (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 6755 C>A | 2K | 13/25 (52.0%) | 2020 | 3III_B.1 | changes the protein: P2 becomes T; dominant: most genomes from this country carry it |

### DENV3 - Saudi Arabia (4 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2132 T>C | E (E stem/membrane anchor) | 8/28 (28.57%) | 2023 | 3III_B.3 | changes the protein: F400 becomes L; dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 7424 A>T | NS4B | 7/28 (25.0%) | 2023 | 3III_B.3 | changes the protein: T202 becomes S; dominant: most genomes from this country carry it; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 7936 T>A | NS5 (NS5 methyltransferase part) | 21/28 (75.0%) | 2023, 2024 | 3III_B.3 | silent change: V stays V (protein unchanged); dominant: most genomes from this country carry it; recent genomes only (2022 or later) |
| 10695 A>T | 3' UTR | 6/28 (21.43%) | 2023 | 3III_B.3 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV3 - Senegal (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 8275 G>C | NS5 (NS5 methyltransferase part) | 11/12 (91.67%) | 2018 | 3III_B.2 | changes the protein: L237 becomes F; same codon also changed in Thailand |

### DENV3 - Singapore (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 201 G>A | C | 7/61 (11.48%) | 2005 | 3III_A/NA | changes the protein: G36 becomes E; old genomes only (before 2010) |
| 8485 C>G | NS5 (NS5 linker) | 12/61 (19.67%) | 2005 | 3III_A/NA | silent change: S stays S (protein unchanged); old genomes only (before 2010) |

### DENV3 - Somalia (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 5332 A>C | NS3 (NS3 helicase part) | 5/7 (71.43%) | 2023 | 3III_B.2 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9928 T>G | NS5 (NS5 polymerase part) | 5/7 (71.43%) | 2023 | 3III_B.2 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |

### DENV3 - Sri Lanka ★ (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 122 A>C | C | 5/88 (5.68%) | 2018, 2019 | 3I_A.1.1 | changes the protein: K10 becomes Q; rare: just above the 5-genome cut-off |
| 2932 G>T | NS1 | 5/88 (5.68%) | 1989, 1997 | 3III | changes the protein: E173 becomes D; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 8270 A>C | NS5 (NS5 methyltransferase part) | 53/88 (60.23%) | 2017...2023 | 3I_A.1.1/Outgroup | silent change: R stays R (protein unchanged); dominant: most genomes from this country carry it |
| 8319 A>G | NS5 (NS5 methyltransferase part) | 26/88 (29.55%) | 2019, 2020 | 3I_A.1.1/Outgroup | changes the protein: E252 becomes G; dominant: most genomes from this country carry it |
| 9064 A>C | NS5 (NS5 polymerase part) | 5/88 (5.68%) | 1989, 1997 | 3III | changes the protein: E500 becomes D; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |

### DENV3 - Thailand (34 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 454 A>T | prM (pr part) | 106/624 (16.99%) | 1991...2006 | 3II_A/NA | silent change: R stays R (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 480 G>C | prM (pr part) | 106/624 (16.99%) | 1991...2006 | 3II_A/NA | changes the protein: G15 becomes A; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 565 G>T | prM (pr part) | 11/624 (1.76%) | 1998, 2006 | 3II_B | changes the protein: E43 becomes D; old genomes only (before 2010) |
| 650 T>G | prM (pr part) | 5/624 (0.8%) | 2010 | 3II_A.5 | changes the protein: S72 becomes A; rare: just above the 5-genome cut-off |
| 715 G>T | prM (pr part) | 63/624 (10.1%) | 1994...2006 | 3II_A | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 816 C>T | prM (pr part) | 7/624 (1.12%) | 1994, 1995, 1996 | 3II_A | changes the protein: A36 becomes V; old genomes only (before 2010) |
| 1085 A>T | E (E domain I) | 17/624 (2.72%) | 1995...2003 | 3II_A/3II_A.4 | changes the protein: T51 becomes S; old genomes only (before 2010) |
| 1096 G>C | E (E domain II) | 5/624 (0.8%) | 1973, 1995, 1998, 1999, 2003 | 3II/3II_A.4 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 1115 A>T | E (E domain II) | 6/624 (0.96%) | 1994 | 3II/3II_B | changes the protein: I61 becomes F; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 1474 G>T | E (E domain I) | 55/624 (8.81%) | 1996...2006 | 3II_A | silent change: G stays G (protein unchanged); old genomes only (before 2010) |
| 1828 A>G | E (E domain III) | 15/624 (2.4%) | 1994...2005 | 3II_A/3II_B | silent change: A stays A (protein unchanged); old genomes only (before 2010) |
| 2002 G>T | E (E domain III) | 35/624 (5.61%) | 1996...2006 | 3II_A | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 2309 G>T | E (E stem/membrane anchor) | 7/624 (1.12%) | 2010, 2011, 2013, 2015 | 3III_B.1 | changes the protein: V459 becomes F |
| 2912 A>T | NS1 | 6/624 (0.96%) | 1995, 1999, 2003 | 3II_A | changes the protein: I167 becomes L; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 3010 C>A | NS1 | 9/624 (1.44%) | 1994...2002 | 3II_A | silent change: G stays G (protein unchanged); old genomes only (before 2010) |
| 3503 G>C | NS2A | 5/624 (0.8%) | 1994, 1995 | 3II_A | changes the protein: V12 becomes L; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010); same codon also changed in Cambodia |
| 4395 C>G | NS2B | 15/624 (2.4%) | 2005, 2006, 2008, 2009 | 3II_A.3 | changes the protein: T91 becomes S; travels with 1 other SNP in the same genomes; old genomes only (before 2010); same codon also changed in Ecuador |
| 4441 A>C | NS2B | 34/624 (5.45%) | 1996...2006 | 3II_A | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 4525 A>T | NS3 (NS3 protease part) | 75/624 (12.02%) | 1995...2009 | 3II_A/3II_A.3/3II_A.4 | changes the protein: L4 becomes F; old genomes only (before 2010) |
| 5479 A>C | NS3 (NS3 helicase part) | 6/624 (0.96%) | 1997, 2001, 2002, 2003, 2011 | 3II_A/3II_A.5 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off |
| 5482 T>A | NS3 (NS3 helicase part) | 6/624 (0.96%) | 1994, 1996, 2003 | 3II_A | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 5715 A>G | NS3 (NS3 helicase part) | 7/624 (1.12%) | 1988, 1998, 2000, 2002, 2006 | 3II/3II_A | changes the protein: N401 becomes S; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 6062 T>A | NS3 (NS3 helicase part) | 6/624 (0.96%) | 1998, 2000, 2002, 2006 | 3II_A | changes the protein: S517 becomes T; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 6505 G>T | NS4A | 13/624 (2.08%) | 1996...2004 | 3II_A | silent change: V stays V (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 6575 A>C | NS4A | 13/624 (2.08%) | 1996...2004 | 3II_A | changes the protein: M69 becomes L; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 6815 G>A | 2K | 63/624 (10.1%) | 1994...2006 | 3II_A | changes the protein: A22 becomes T; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 7650 A>G | NS5 (NS5 methyltransferase part) | 8/624 (1.28%) | 1994, 1995, 2000, 2001, 2002 | 3II_A | changes the protein: K29 becomes R; old genomes only (before 2010) |
| 8273 T>A | NS5 (NS5 methyltransferase part) | 8/624 (1.28%) | 1998, 2000, 2002, 2003 | 3II_A/3II_A.4 | changes the protein: L237 becomes M; old genomes only (before 2010); same codon also changed in Senegal |
| 8385 A>G | NS5 (NS5 linker) | 33/624 (5.29%) | 2009, 2010, 2011 | 3II_A.5 | changes the protein: D274 becomes G |
| 8398 A>T | NS5 (NS5 linker) | 17/624 (2.72%) | 2005, 2006, 2008, 2009 | 3II_A.3 | changes the protein: E278 becomes D; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 8428 T>G | NS5 (NS5 linker) | 5/624 (0.8%) | 1994, 1995 | 3II_A | changes the protein: N288 becomes K; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 8566 G>C | NS5 (NS5 polymerase part) | 68/624 (10.9%) | 1995...2006 | 3II_A | silent change: V stays V (protein unchanged); old genomes only (before 2010) |
| 8593 A>T | NS5 (NS5 polymerase part) | 9/624 (1.44%) | 2012, 2014, 2016, 2017 | 3III_B.1 | silent change: T stays T (protein unchanged) |
| 9031 A>T | NS5 (NS5 polymerase part) | 19/624 (3.04%) | 1993...2002 | 3II_A/NA | silent change: G stays G (protein unchanged); old genomes only (before 2010) |

### DENV3 - United States (3 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 4659 T>G | NS3 (NS3 protease part) | 24/498 (4.82%) | 2022 | 3III_B.3.2 | changes the protein: M49 becomes R; recent genomes only (2022 or later) |
| 7106 C>A | NS4B | 24/498 (4.82%) | 2023, 2024 | 3III_B.3.2 | changes the protein: L96 becomes M; recent genomes only (2022 or later) |
| 10450 A>T | 3' UTR | 6/498 (1.2%) | 2023, 2024 | 3III_B.3.2 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV3 - Venezuela (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2084 G>T | E (E domain III) | 5/116 (4.31%) | 2007 | 3III_C.1 | changes the protein: A384 becomes S; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 2209 T>G | E (E stem/membrane anchor) | 7/116 (6.03%) | 2003, 2004, 2005 | 3III_C.1 | silent change: G stays G (protein unchanged); old genomes only (before 2010) |

### DENV3 - Vietnam (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 6040 C>A | NS3 (NS3 helicase part) | 9/60 (15.0%) | 2006, 2007 | 3II_A.1 | silent change: L stays L (protein unchanged); old genomes only (before 2010) |
| 7931 A>C | NS5 (NS5 methyltransferase part) | 24/60 (40.0%) | 2006, 2007, 2008, 2010, 2012 | 3II_A.1 | changes the protein: I123 becomes L; dominant: most genomes from this country carry it |

### DENV4 - Brazil (11 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 167 A>C | C | 9/69 (13.04%) | 2010, 2011 | 4II_B/4II_B.1 | silent change: V stays V (protein unchanged) |
| 611 C>G | prM (pr part) | 5/69 (7.25%) | 2010, 2011 | 4II_B/4II_B.1 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off |
| 2606 G>C | NS1 | 6/69 (8.7%) | 2010 | 4II_B.1 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Thailand |
| 3656 G>A | NS2A | 10/69 (14.49%) | 2012 | 4II_B.1.1 | changes the protein: M59 becomes I |
| 4310 G>C | NS2B | 6/69 (8.7%) | 2010 | 4II_B.1 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 4739 C>G | NS3 (NS3 protease part) | 5/69 (7.25%) | 2010, 2015 | 4II_B.1/4II_B.1.1 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off |
| 6449 C>G | NS4A | 5/69 (7.25%) | 2010 | 4II_B.1 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 7166 C>G | NS4B | 5/69 (7.25%) | 2011 | 4II_B.1 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |
| 7916 T>G | NS5 (NS5 methyltransferase part) | 6/69 (8.7%) | 2010 | 4II_B.1 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 8867 T>G | NS5 (NS5 polymerase part) | 6/69 (8.7%) | 2010 | 4II_B.1 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint) |
| 9842 C>G | NS5 (NS5 polymerase part) | 6/69 (8.7%) | 2010, 2011 | 4II_B/4II_B.1 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes |

### DENV4 - China (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 996 T>G | E (E domain I) | 5/57 (8.77%) | 2015 | 4I_A.3 | changes the protein: W20 becomes G; rare: just above the 5-genome cut-off |
| 3646 C>T | NS2A | 11/57 (19.3%) | 2010 | 4II_A.2 | changes the protein: A56 becomes V |

### DENV4 - India ★ (6 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1838 G>T | E (E domain III) | 18/46 (39.13%) | 2017, 2020, 2021 | 4I_B.1 | silent change: T stays T (protein unchanged); dominant: most genomes from this country carry it; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 3240 T>G | NS1 | 8/46 (17.39%) | 2017, 2018, 2021 | 4I_B.1 | changes the protein: L273 becomes V; SOUTH ASIA |
| 3394 T>A | NS1 | 15/46 (32.61%) | 2018, 2020, 2021 | 4I_B.1 | would cut the NS1 protein short at position 324 (a 'stop' signal) - probably a sequencing/assembly error; dominant: most genomes from this country carry it |
| 3653 C>A | NS2A | 18/46 (39.13%) | 2017, 2020, 2021 | 4I_B.1 | silent change: I stays I (protein unchanged); dominant: most genomes from this country carry it; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 3848 T>C | NS2A | 23/46 (50.0%) | 1961...1, NA | 4I_B.1/Outgroup | silent change: I stays I (protein unchanged); dominant: most genomes from this country carry it |
| 5246 T>G | NS3 (NS3 helicase part) | 15/46 (32.61%) | 2021 | 4I_B.1 | silent change: R stays R (protein unchanged); dominant: most genomes from this country carry it; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |

### DENV4 - Indonesia (20 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 2006 T>G | E (E domain III) | 13/117 (11.11%) | 2018, 2020 | 4II_A.1 | silent change: P stays P (protein unchanged); travels with 3 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Thailand |
| 2054 C>A | E (E domain III) | 12/117 (10.26%) | 2019 | 4II_A.1 | silent change: P stays P (protein unchanged); travels with 8 other SNPs in the same genomes (one lineage's fingerprint) |
| 2572 A>C | NS1 | 10/117 (8.55%) | 2019 | 4II_A/4II_A.1 | changes the protein: H50 becomes P |
| 2585 C>A | NS1 | 11/117 (9.4%) | 2018, 2020 | 4II_A.1 | silent change: V stays V (protein unchanged); travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 2805 G>C | NS1 | 8/117 (6.84%) | 2019, 2020 | 4II_A.1 | changes the protein: A128 becomes P |
| 2858 T>C | NS1 | 13/117 (11.11%) | 2019 | 4II_A.1 | silent change: N stays N (protein unchanged); travels with 8 other SNPs in the same genomes (one lineage's fingerprint) |
| 3452 G>T | NS1 | 9/117 (7.69%) | 2019, 2020 | 4II_A.1 | changes the protein: E343 becomes D |
| 3576 A>G | NS2A | 13/117 (11.11%) | 2019 | 4II_A.1 | changes the protein: I33 becomes V; travels with 8 other SNPs in the same genomes (one lineage's fingerprint) |
| 3916 C>T | NS2A | 13/117 (11.11%) | 2018, 2020 | 4II_A.1 | changes the protein: T146 becomes I; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 4020 A>C | NS2A | 5/117 (4.27%) | 2019 | 4II_A.1 | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off |
| 4598 C>A | NS3 (NS3 protease part) | 13/117 (11.11%) | 2019 | 4II_A.1 | silent change: I stays I (protein unchanged); travels with 8 other SNPs in the same genomes (one lineage's fingerprint) |
| 5487 A>G | NS3 (NS3 helicase part) | 7/117 (5.98%) | 2018, 2020 | 4II_A.1 | changes the protein: T322 becomes A |
| 5501 C>A | NS3 (NS3 helicase part) | 13/117 (11.11%) | 2019 | 4II_A.1 | silent change: P stays P (protein unchanged); travels with 8 other SNPs in the same genomes (one lineage's fingerprint) |
| 5649 A>C | NS3 (NS3 helicase part) | 13/117 (11.11%) | 2019 | 4II_A.1 | silent change: R stays R (protein unchanged); travels with 8 other SNPs in the same genomes (one lineage's fingerprint) |
| 6824 A>C | 2K | 16/117 (13.68%) | 2019, 2020 | 4II_A.1 | silent change: A stays A (protein unchanged) |
| 7043 A>T | NS4B | 5/117 (4.27%) | 2019, 2020 | 4II_A.1 | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off |
| 7419 A>C | NS4B | 13/117 (11.11%) | 2019 | 4II_A.1 | changes the protein: I198 becomes L; travels with 8 other SNPs in the same genomes (one lineage's fingerprint) |
| 8792 C>A | NS5 (NS5 polymerase part) | 11/117 (9.4%) | 2018, 2020 | 4II_A.1 | silent change: G stays G (protein unchanged); travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 9715 T>C | NS5 (NS5 polymerase part) | 13/117 (11.11%) | 2019 | 4II_A.1 | changes the protein: F718 becomes S; travels with 8 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Thailand |
| 9800 A>T | NS5 (NS5 polymerase part) | 14/117 (11.97%) | 2010, 2019 | 4II_A.1 | silent change: G stays G (protein unchanged); travels with 8 other SNPs in the same genomes (one lineage's fingerprint) |

### DENV4 - Mexico (1 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 8881 C>G | NS5 (NS5 polymerase part) | 5/16 (31.25%) | 2023 | 4II_B.2 | changes the protein: A440 becomes G; rare: just above the 5-genome cut-off; recent genomes only (2022 or later) |

### DENV4 - Paraguay (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1592 T>C | E (E domain II) | 6/63 (9.52%) | 2019, 2020 | 4II_B.1.1 | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off |
| 3791 A>C | NS2A | 63/63 (100.0%) | 2018, 2019, 2020 | 4II_B.1.1 | silent change: V stays V (protein unchanged); dominant: most genomes from this country carry it |

### DENV4 - Puerto Rico (5 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 201 A>T | C | 5/28 (17.86%) | 1994, 1995 | 4II_B | changes the protein: T34 becomes S; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 2390 A>T | E (E stem/membrane anchor) | 6/28 (21.43%) | 1994, 1995 | 4II_B | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 4922 A>C | NS3 (NS3 protease part) | 5/28 (17.86%) | 1994, 1995 | 4II_B | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5192 C>A | NS3 (NS3 helicase part) | 5/28 (17.86%) | 1994, 1995 | 4II_B | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5351 A>G | NS3 (NS3 helicase part) | 6/28 (21.43%) | 1994, 1995 | 4II_B | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |

### DENV4 - Thailand (118 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 239 G>A | C | 13/591 (2.2%) | 2004, 2006, 2010 | 4I_A.2 | silent change: V stays V (protein unchanged) |
| 322 A>C | C | 13/591 (2.2%) | 1996...2015 | 4III/4I_A.2/4I_A.3 | changes the protein: N74 becomes T; travels with 37 other SNPs in the same genomes (one lineage's fingerprint) |
| 404 G>C | C | 5/591 (0.85%) | 2000, 2001 | 4I_A.2 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 509 C>A | prM (pr part) | 5/591 (0.85%) | 2003, 2004 | 4I_A.3 | silent change: L stays L (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 704 A>T | prM (pr part) | 6/591 (1.02%) | 2010, 2012 | 4I_A.3 | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off |
| 728 A>C | prM (pr part) | 7/591 (1.18%) | 1994, 1995 | 4I_A | silent change: T stays T (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 843 C>T | prM (pr part) | 8/591 (1.35%) | 1994, 2008, 2010, 2015, 2016 | 4I_A/4I_A.2/4I_A.3 | changes the protein: L44 becomes F; same codon also changed in Vietnam |
| 875 G>T | prM (pr part) | 7/591 (1.18%) | 1994, 1995 | 4I_A | silent change: G stays G (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 1127 C>A | E (E domain II) | 5/591 (0.85%) | 1999, 2004, 2006, 2008 | 4I_A.2 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 1292 G>A | E (E domain II) | 5/591 (0.85%) | 1994, 1999, 2016 | 4III/4I_A/4I_A.3 | silent change: K stays K (protein unchanged); rare: just above the 5-genome cut-off |
| 1312 T>C | E (E domain II) | 10/591 (1.69%) | 2007, 2011, 2012 | 4I_A.2 | changes the protein: I125 becomes T |
| 1323 T>A | E (E domain II) | 6/591 (1.02%) | 2015 | 4I_A.3 | changes the protein: L129 becomes M; rare: just above the 5-genome cut-off |
| 1358 T>C | E (E domain I) | 11/591 (1.86%) | 2001, 2004, 2006, 2010, 2024 | 4I_A.2/4I_A.3 | silent change: V stays V (protein unchanged) |
| 1421 A>G | E (E domain I) | 6/591 (1.02%) | 2004, 2005, 2014 | 4I_A.2/4I_A.3 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off |
| 1442 A>G | E (E domain I) | 5/591 (0.85%) | 1998, 1999 | 4I_A | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 1482 A>T | E (E domain I) | 11/591 (1.86%) | 1996...2005 | 4III | changes the protein: T182 becomes S; travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 1624 T>C | E (E domain II) | 6/591 (1.02%) | 1994, 1999, 2001, 2002, 2005 | 4I_A/4I_A.2 | changes the protein: V229 becomes A; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 1667 T>C | E (E domain II) | 6/591 (1.02%) | 1995, 2004, 2016, 2019, 2024 | 4I_A/4I_A.2/4I_A.3 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off |
| 1691 A>G | E (E domain II) | 14/591 (2.37%) | 1999, 2005, 2006, 2007 | 4I_A.2 | silent change: T stays T (protein unchanged); old genomes only (before 2010) |
| 1867 A>G | E (E domain III) | 11/591 (1.86%) | 1996...2005 | 4III | changes the protein: K310 becomes R; travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 2006 T>A | E (E domain III) | 10/591 (1.69%) | 1996...2005 | 4III | silent change: P stays P (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010); same codon also changed in Indonesia |
| 2033 C>T | E (E domain III) | 5/591 (0.85%) | 2002, 2004, 2007, 2008, 2023 | 4I_A.2/4I_A.3 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off |
| 2039 A>C | E (E domain III) | 10/591 (1.69%) | 1996...2005 | 4III | silent change: I stays I (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 2171 A>G | E (E stem/membrane anchor) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: R stays R (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 2255 T>G | E (E stem/membrane anchor) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: V stays V (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 2606 G>T | NS1 | 11/591 (1.86%) | 1996...2005 | 4III | silent change: T stays T (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010); same codon also changed in Brazil |
| 2691 G>T | NS1 | 7/591 (1.18%) | 1994 | 4I_A | changes the protein: A90 becomes S; old genomes only (before 2010) |
| 2699 T>A | NS1 | 5/591 (0.85%) | 1999, 2004, 2006, 2008 | 4I_A.2 | changes the protein: D92 becomes E; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 2749 G>C | NS1 | 6/591 (1.02%) | 2004, 2005, 2006, 2007 | 4I_A.2 | changes the protein: S109 becomes T; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 2837 A>G | NS1 | 5/591 (0.85%) | 1977, 1994, 2000, 2003, 2015 | 4I_A/4I_A.2/4I_A.3 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off |
| 2840 C>A | NS1 | 13/591 (2.2%) | 2015...2024 | 4I_A.3 | changes the protein: D139 becomes E |
| 2920 A>G | NS1 | 11/591 (1.86%) | 1996...2005 | 4III | changes the protein: N166 becomes S; travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 3068 A>G | NS1 | 5/591 (0.85%) | 2004, 2006, 2008 | 4I_A.2 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 3292 A>G | NS1 | 8/591 (1.35%) | 1994, 2006, 2010, 2016 | 4I_A/4I_A.2/4I_A.3 | changes the protein: D290 becomes G |
| 3335 T>A | NS1 | 11/591 (1.86%) | 1996...2005 | 4III | silent change: S stays S (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 3434 C>A | NS1 | 8/591 (1.35%) | 2004, 2006, 2009 | 4I_A.2 | silent change: P stays P (protein unchanged); old genomes only (before 2010) |
| 3463 A>G | NS1 | 5/591 (0.85%) | 1998, 1999 | 4I_A | changes the protein: K347 becomes R; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 3485 G>T | NS2A | 6/591 (1.02%) | 2006, 2010, 2011 | 4I_A.2 | changes the protein: Q2 becomes H; rare: just above the 5-genome cut-off |
| 3489 A>T | NS2A | 11/591 (1.86%) | 1996...2005 | 4III | changes the protein: T4 becomes S; travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 3490 C>T | NS2A | 5/591 (0.85%) | 2011, 2022, 2023 | 4I_A.3 | changes the protein: T4 becomes I; rare: just above the 5-genome cut-off |
| 3659 G>T | NS2A | 5/591 (0.85%) | 2006, 2007 | 4I_A.2 | changes the protein: L60 becomes F; rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 3672 T>C | NS2A | 11/591 (1.86%) | 1996...2005 | 4III | changes the protein: S65 becomes P; travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 3779 A>C | NS2A | 11/591 (1.86%) | 2003, 2005, 2006, 2008 | 4I_A.2 | silent change: T stays T (protein unchanged); travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 3941 A>T | NS2A | 6/591 (1.02%) | 2011, 2013 | 4I_A.3 | silent change: I stays I (protein unchanged); rare: just above the 5-genome cut-off |
| 3947 A>G | NS2A | 15/591 (2.54%) | 1996...2018 | 4III/4I_A.2/4I_A.3 | silent change: S stays S (protein unchanged) |
| 4025 A>T | NS2A | 5/591 (0.85%) | 2002, 2004, 2005 | 4I_A.2 | silent change: T stays T (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 4067 A>C | NS2A | 12/591 (2.03%) | 2014, 2015, 2016, 2018 | 4I_A.3 | silent change: A stays A (protein unchanged) |
| 4097 G>C | NS2A | 9/591 (1.52%) | 1996, 1997, 1998, 1999, 2005 | 4III | silent change: V stays V (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 4127 A>T | NS2A | 5/591 (0.85%) | 1998, 1999 | 4I_A | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 4163 T>G | NS2B | 5/591 (0.85%) | 2006, 2007 | 4I_A.2 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 4289 A>T | NS2B | 11/591 (1.86%) | 1996...2005 | 4III | silent change: S stays S (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 4406 A>G | NS2B | 7/591 (1.18%) | 2002, 2003, 2017, 2018 | 4I_A.1.1/4I_A.2/4I_A.3 | silent change: E stays E (protein unchanged) |
| 4448 A>C | NS2B | 10/591 (1.69%) | 1996...2005 | 4III | silent change: T stays T (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 4521 A>C | NS2B | 11/591 (1.86%) | 1996...2005 | 4III | silent change: R stays R (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 4526 A>T | NS3 (NS3 protease part) | 11/591 (1.86%) | 1999, 2005, 2006, 2007 | 4I_A.2 | silent change: S stays S (protein unchanged); old genomes only (before 2010) |
| 4769 A>G | NS3 (NS3 protease part) | 12/591 (2.03%) | 1996...2005 | 4III/4I_A.2 | silent change: G stays G (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 4781 A>G | NS3 (NS3 protease part) | 11/591 (1.86%) | 1996...2016 | 4III/4I_A.3 | silent change: G stays G (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint) |
| 4805 C>A | NS3 (NS3 protease part) | 5/591 (0.85%) | 2000, 2005, 2006 | 4I_A.2 | changes the protein: D94 becomes E; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 4889 A>T | NS3 (NS3 protease part) | 5/591 (0.85%) | 2001, 2002, 2006, 2007 | 4I_A.2 | changes the protein: E122 becomes D; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 4934 T>A | NS3 (NS3 protease part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: S stays S (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5080 A>G | NS3 (NS3 helicase part) | 10/591 (1.69%) | 2014, 2015 | 4I_A.3 | changes the protein: K186 becomes R |
| 5111 A>G | NS3 (NS3 helicase part) | 15/591 (2.54%) | 1985...2006 | 4III/4I_A/4I_A.2 | silent change: G stays G (protein unchanged); old genomes only (before 2010) |
| 5138 A>T | NS3 (NS3 helicase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: P stays P (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5141 A>C | NS3 (NS3 helicase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: S stays S (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5348 T>A | NS3 (NS3 helicase part) | 7/591 (1.18%) | 1996, 1997, 2001 | 4III | silent change: V stays V (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5483 A>G | NS3 (NS3 helicase part) | 14/591 (2.37%) | 1994...2024 | 4III/4I_A/4I_A.3 | silent change: G stays G (protein unchanged) |
| 5516 A>C | NS3 (NS3 helicase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: P stays P (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5699 A>T | NS3 (NS3 helicase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: T stays T (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 5768 C>G | NS3 (NS3 helicase part) | 5/591 (0.85%) | 2004, 2005, 2006 | 4I_A.2 | silent change: A stays A (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 5776 G>A | NS3 (NS3 helicase part) | 23/591 (3.89%) | 1999, 2000, 2001, 2005, 2006 | 4I_A.2 | changes the protein: R418 becomes K; old genomes only (before 2010) |
| 5921 A>T | NS3 (NS3 helicase part) | 14/591 (2.37%) | 2013, 2014, 2015, 2016 | 4I_A.3 | silent change: A stays A (protein unchanged) |
| 5929 A>C | NS3 (NS3 helicase part) | 7/591 (1.18%) | 2011, 2012 | 4I_A.2 | changes the protein: D469 becomes A; travels with 1 other SNP in the same genomes |
| 6091 T>A | NS3 (NS3 helicase part) | 42/591 (7.11%) | 2002...2024 | 4I_A.2/4I_A.3 | changes the protein: F523 becomes Y; travels with 1 other SNP in the same genomes |
| 6137 G>A | NS3 (NS3 helicase part) | 14/591 (2.37%) | 2006, 2010, 2011, 2012, 2013 | 4I_A.3 | silent change: R stays R (protein unchanged) |
| 6177 T>G | NS3 (NS3 helicase part) | 5/591 (0.85%) | 2006, 2007 | 4I_A.2 | changes the protein: S552 becomes A; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 6185 C>G | NS3 (NS3 helicase part) | 12/591 (2.03%) | 1996...2005 | 4III/4I_A.2 | silent change: G stays G (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 6421 C>T | NS4A | 15/591 (2.54%) | 2001...2016 | 4I_A.2/4I_A.3 | changes the protein: T15 becomes I |
| 6581 C>A | NS4A | 12/591 (2.03%) | 1995...2005 | 4III/4I_A | silent change: I stays I (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 6624 A>G | NS4A | 11/591 (1.86%) | 1996...2005 | 4III | changes the protein: M83 becomes V; travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 6737 A>C | NS4A | 11/591 (1.86%) | 1996...2005 | 4III | silent change: I stays I (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 6795 A>T | 2K | 5/591 (0.85%) | 1998, 1999 | 4I_A | changes the protein: T13 becomes S; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 6807 A>G | 2K | 5/591 (0.85%) | 2004, 2005, 2019, 2020 | 4I_A.2/4I_A.3 | changes the protein: I17 becomes V; rare: just above the 5-genome cut-off |
| 6896 C>A | NS4B | 11/591 (1.86%) | 1996...2005 | 4III | silent change: T stays T (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 6926 A>C | NS4B | 6/591 (1.02%) | 1994, 1995 | 4I_A | silent change: S stays S (protein unchanged); rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 6998 G>C | NS4B | 16/591 (2.71%) | 2002...2012 | 4I_A.2/4I_A.3 | silent change: S stays S (protein unchanged) |
| 7022 T>A | NS4B | 11/591 (1.86%) | 1996...2005 | 4III | silent change: I stays I (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 7079 G>A | NS4B | 7/591 (1.18%) | 1993, 2002, 2006, 2013, 2016 | 4I_A/4I_A.2/4I_A.3 | changes the protein: M84 becomes I |
| 7154 C>A | NS4B | 5/591 (0.85%) | 2015, 2016, 2019, 2024 | 4I_A.3 | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off |
| 7304 A>G | NS4B | 5/591 (0.85%) | 2000, 2002, 2003 | 4I_A.2 | silent change: P stays P (protein unchanged); rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 7580 A>G | NS5 (NS5 methyltransferase part) | 5/591 (0.85%) | 2015, 2017, 2020 | 4I_A.3 | silent change: G stays G (protein unchanged); rare: just above the 5-genome cut-off |
| 7627 G>A | NS5 (NS5 methyltransferase part) | 5/591 (0.85%) | 1998, 1999 | 4I_A | changes the protein: R22 becomes K; rare: just above the 5-genome cut-off; travels with 4 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 7667 A>G | NS5 (NS5 methyltransferase part) | 8/591 (1.35%) | 1996, 1997, 2001, 2005 | 4III | silent change: E stays E (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 7849 A>G | NS5 (NS5 methyltransferase part) | 9/591 (1.52%) | 2000, 2001, 2002, 2008 | 4II_B/4I_A.2 | changes the protein: N96 becomes S; old genomes only (before 2010) |
| 7941 C>T | NS5 (NS5 methyltransferase part) | 7/591 (1.18%) | 2006, 2013, 2014, 2015 | 4I_A.2/4I_A.3 | changes the protein: H127 becomes Y |
| 7952 T>A | NS5 (NS5 methyltransferase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: V stays V (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 8084 A>G | NS5 (NS5 methyltransferase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: S stays S (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 8192 G>T | NS5 (NS5 methyltransferase part) | 9/591 (1.52%) | 2002...2008 | 4I_A.2 | silent change: L stays L (protein unchanged); old genomes only (before 2010) |
| 8342 A>T | NS5 (NS5 methyltransferase part) | 48/591 (8.12%) | 1996...2024 | 4III/4I_A.3 | silent change: A stays A (protein unchanged) |
| 8360 C>A | NS5 (NS5 linker) | 7/591 (1.18%) | 2011, 2012 | 4I_A.2 | silent change: S stays S (protein unchanged); travels with 1 other SNP in the same genomes |
| 8367 A>G | NS5 (NS5 linker) | 5/591 (0.85%) | 2006, 2013, 2016 | 4I_A.2/4I_A.3 | changes the protein: T269 becomes A; rare: just above the 5-genome cut-off |
| 8420 A>C | NS5 (NS5 linker) | 6/591 (1.02%) | 2004, 2005, 2006, 2008 | 4I_A.2 | changes the protein: E286 becomes D; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 8680 T>C | NS5 (NS5 polymerase part) | 8/591 (1.35%) | 2000, 2001 | 4I_A.2 | changes the protein: V373 becomes A; old genomes only (before 2010) |
| 8687 C>A | NS5 (NS5 polymerase part) | 38/591 (6.43%) | 2022, 2023, 2024 | 4I_A.3 | silent change: T stays T (protein unchanged); travels with 1 other SNP in the same genomes; recent genomes only (2022 or later) |
| 9092 A>G | NS5 (NS5 polymerase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: E stays E (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 9122 G>A | NS5 (NS5 polymerase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: E stays E (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 9140 T>C | NS5 (NS5 polymerase part) | 14/591 (2.37%) | 1996...2018 | 4III/4I_A.1.1/4I_A.2 | silent change: D stays D (protein unchanged) |
| 9152 G>T | NS5 (NS5 polymerase part) | 12/591 (2.03%) | 2003, 2005, 2006, 2008 | 4I_A.2 | changes the protein: M530 becomes I; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 9167 A>G | NS5 (NS5 polymerase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: T stays T (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 9191 T>A | NS5 (NS5 polymerase part) | 12/591 (2.03%) | 2006, 2007, 2011, 2012, 2013 | 4I_A.2 | silent change: T stays T (protein unchanged) |
| 9395 A>G | NS5 (NS5 polymerase part) | 7/591 (1.18%) | 2001, 2004, 2006, 2007, 2009 | 4III/4I_A.2 | silent change: T stays T (protein unchanged); old genomes only (before 2010) |
| 9507 A>G | NS5 (NS5 polymerase part) | 7/591 (1.18%) | 2000, 2002, 2004, 2016 | 4I_A.2/4I_A.3 | changes the protein: K649 becomes E |
| 9513 T>A | NS5 (NS5 polymerase part) | 5/591 (0.85%) | 1999, 2004, 2006, 2008 | 4I_A.2 | changes the protein: C651 becomes S; rare: just above the 5-genome cut-off; travels with 2 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 9524 C>A | NS5 (NS5 polymerase part) | 6/591 (1.02%) | 2005, 2006, 2008 | 4I_A.2 | changes the protein: D654 becomes E; rare: just above the 5-genome cut-off; old genomes only (before 2010) |
| 9683 T>A | NS5 (NS5 polymerase part) | 14/591 (2.37%) | 1999, 2000, 2001 | 4I_A.2 | silent change: V stays V (protein unchanged); old genomes only (before 2010) |
| 9716 T>A | NS5 (NS5 polymerase part) | 5/591 (0.85%) | 2010, 2012, 2013 | 4I_A.3 | changes the protein: F718 becomes L; rare: just above the 5-genome cut-off; same codon also changed in Indonesia |
| 10019 A>T | NS5 (NS5 polymerase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: I stays I (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 10112 C>G | NS5 (NS5 polymerase part) | 11/591 (1.86%) | 1996...2005 | 4III | silent change: S stays S (protein unchanged); travels with 37 other SNPs in the same genomes (one lineage's fingerprint); old genomes only (before 2010) |
| 10454 A>G | 3' UTR | 5/591 (0.85%) | 2011, 2012 | 4I_A.3 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off |

### DENV4 - Trinidad and Tobago (7 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 4071 A>C | NS2A | 8/8 (100.0%) | 2012, 2013, 2014 | 4II_B | changes the protein: I198 becomes L; travels with 6 other SNPs in the same genomes (one lineage's fingerprint) |
| 6675 A>G | NS4A | 8/8 (100.0%) | 2012, 2013, 2014 | 4II_B | changes the protein: I100 becomes V; travels with 6 other SNPs in the same genomes (one lineage's fingerprint) |
| 6843 A>G | NS4B | 8/8 (100.0%) | 2012, 2013, 2014 | 4II_B | changes the protein: I6 becomes V; travels with 6 other SNPs in the same genomes (one lineage's fingerprint) |
| 7124 G>T | NS4B | 8/8 (100.0%) | 2012, 2013, 2014 | 4II_B | silent change: V stays V (protein unchanged); travels with 6 other SNPs in the same genomes (one lineage's fingerprint) |
| 7838 G>T | NS5 (NS5 methyltransferase part) | 8/8 (100.0%) | 2012, 2013, 2014 | 4II_B | silent change: A stays A (protein unchanged); travels with 6 other SNPs in the same genomes (one lineage's fingerprint) |
| 9311 C>A | NS5 (NS5 polymerase part) | 8/8 (100.0%) | 2012, 2013, 2014 | 4II_B | silent change: P stays P (protein unchanged); travels with 6 other SNPs in the same genomes (one lineage's fingerprint) |
| 9753 A>G | NS5 (NS5 polymerase part) | 8/8 (100.0%) | 2012, 2013, 2014 | 4II_B | changes the protein: N731 becomes D; travels with 6 other SNPs in the same genomes (one lineage's fingerprint) |

### DENV4 - Venezuela (2 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 1220 A>G | E (E domain II) | 6/47 (12.77%) | 1998, 1999, 2000 | 4II_B | silent change: R stays R (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |
| 8840 G>T | NS5 (NS5 polymerase part) | 6/47 (12.77%) | 1998, 1999, 2000 | 4II_B | silent change: V stays V (protein unchanged); rare: just above the 5-genome cut-off; travels with 1 other SNP in the same genomes; old genomes only (before 2010) |

### DENV4 - Vietnam (16 SNPs)

| Position | Gene (part) | Seen in | Years | Lineage | In plain words |
|---|---|---|---|---|---|
| 234 A>G | C | 13/108 (12.04%) | 2017, 2018, 2019 | 4I_A.1.2 | changes the protein: M45 becomes V; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 293 T>A | C | 15/108 (13.89%) | 2017, 2018, 2019 | 4I_A.1.1/4I_A.1.2 | silent change: I stays I (protein unchanged) |
| 443 T>A | prM (pr part) | 6/108 (5.56%) | 2013, 2014 | 4I_A.1/4I_A.1.2 | changes the protein: F1 becomes L; rare: just above the 5-genome cut-off |
| 843 C>G | prM (pr part) | 6/108 (5.56%) | 2018 | 4I_A.1.1 | changes the protein: L44 becomes V; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint); same codon also changed in Thailand |
| 2747 G>T | NS1 | 16/108 (14.81%) | 2017, 2018, 2019 | 4I_A.1.1/4I_A.1.2 | silent change: V stays V (protein unchanged); travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 2861 A>C | NS1 | 6/108 (5.56%) | 2014, 2015, 2019 | 4I_A.1.2 | changes the protein: E146 becomes D; rare: just above the 5-genome cut-off |
| 3057 A>C | NS1 | 7/108 (6.48%) | 2018, 2019 | 4I_A.1.1 | changes the protein: I212 becomes L; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 5926 A>C | NS3 (NS3 helicase part) | 41/108 (37.96%) | 2018, 2019 | 4I_A.1.1 | changes the protein: E468 becomes A; dominant: most genomes from this country carry it |
| 6609 A>C | NS4A | 5/108 (4.63%) | 2018 | 4I_A.1.1 | changes the protein: I78 becomes L; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 7980 G>C | NS5 (NS5 methyltransferase part) | 5/108 (4.63%) | 2018 | 4I_A.1.1 | changes the protein: V140 becomes L; rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 10243 C>A | NS5 (NS5 polymerase part) | 13/108 (12.04%) | 2017, 2018, 2019 | 4I_A.1.2 | would cut the NS5 protein short at position 894 (a 'stop' signal) - probably a sequencing/assembly error; travels with 2 other SNPs in the same genomes (one lineage's fingerprint) |
| 10447 A>C | 3' UTR | 6/108 (5.56%) | 2018 | 4I_A.1.1 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off |
| 10464 A>C | 3' UTR | 6/108 (5.56%) | 2018 | 4I_A.1.1 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 10467 G>T | 3' UTR | 6/108 (5.56%) | 2018 | 4I_A.1.1 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 10472 C>G | 3' UTR | 6/108 (5.56%) | 2018 | 4I_A.1.1 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |
| 10475 G>C | 3' UTR | 6/108 (5.56%) | 2018 | 4I_A.1.1 | sits in the non-coding 3' UTR (not turned into protein); rare: just above the 5-genome cut-off; travels with 3 other SNPs in the same genomes (one lineage's fingerprint) |

## Limits of this analysis

- Gene boundaries and domains use the RefSeq annotation and standard domain ranges for E, NS3 and NS5 (approximate; numbered per each serotype's own reference).
- 'Unique' only means not reported elsewhere in these 38 countries at 5+ genomes; under-sampled countries can hide shared SNPs.
- Hotspot, enrichment and clone statistics used simple binomial/permutation tests without multiple-testing correction; treat borderline p-values as leads.
- Biological reasons given for clustering are hypotheses; no literature or raw-read checks were done.
