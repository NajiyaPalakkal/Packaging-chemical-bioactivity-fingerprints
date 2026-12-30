# Bioactivity fingerprints of food-packaging chemicals

Which biological pathways do common food-packaging chemicals affect in public screening data, and which chemicals share a pathway (and so are candidates to be assessed together as a mixture)?

## Question
For 12 chemicals used in food packaging, how often are they active in public cell-based assays for 12 biological pathways, and which chemicals are active on the same pathway?

## Data
- Source: PubChem BioAssay results, downloaded through the PubChem PUG REST "assay summary" service for each chemical's CID. Data retrieved on 30 December 2026 (PubChem content changes over time).
- 32,163 test results in total for 12 chemicals.

| Chemical | CAS | PubChem CID |
|---|---|---|
| Bisphenol A | 80-05-7 | 6623 |
| Bisphenol S | 80-09-1 | 6626 |
| Bisphenol F | 620-92-8 | 12111 |
| DEHP | 117-81-7 | 8343 |
| Butyl benzyl phthalate (BBP) | 85-68-7 | 2347 |
| Dibutyl phthalate (DnBP) | 84-74-2 | 3026 |
| Diethyl phthalate (DEP) | 84-66-2 | 6781 |
| Diisobutyl phthalate (DiBP) | 84-69-5 | 6782 |
| Bis(2-ethylhexyl) adipate (DEHA) | 103-23-1 | 7641 |
| BHT (2,6-di-tert-butyl-4-methylphenol) | 128-37-0 | 31404 |
| Benzophenone | 119-61-9 | 3102 |
| Acetyl tributyl citrate (ATBC) | 77-90-7 | 6505 |

## Method
1. Results for all 12 chemicals were downloaded and combined (`packaging_bioactivity_fingerprints.ipynb`).
2. Twelve pathways were selected by searching assay names for keywords: estrogen receptor, androgen receptor, glucocorticoid receptor, thyroid, PPAR gamma, aryl hydrocarbon receptor, oxidative stress (antioxidant responsive element), p53, mitochondrial membrane potential, heat shock, NF-kB and aromatase.
3. Only results with a clear outcome (Active or Inactive) were used; Inconclusive and Unspecified were excluded.
4. For each chemical and pathway, the score is the percentage of clear results that were Active.
5. A chemical was counted as active on a pathway if its score was 30% or higher (an arbitrary threshold).

## Results

![Heatmap of pathway activity](pathway_heatmap.png)

![Clustered heatmap](pathway_clustermap.png)

- Estrogen receptor is the only pathway where several chemicals pass the threshold: BBP (40%), Bisphenol A (77%), Bisphenol F (39%), Bisphenol S (54%) and DnBP (31%).
- Mitochondrial membrane potential: Bisphenol A (73%) and Bisphenol F (57%).
- Bisphenol A also passes the threshold for androgen receptor (43%) and heat shock (35%).
- BHT passes it for aromatase (38%) and oxidative stress (67%).
- DEP, DEHA, benzophenone and ATBC are close to zero on almost all pathways.

**Interpretation:** the estrogen receptor pathway is shared by five of the twelve chemicals, so this group is a candidate for combined (mixture) assessment rather than chemical-by-chemical assessment. Other pathways are contribute mostly by a single chemical. The estrogen receptor group was stable for Bisphenol A, Bisphenol S and BBP across thresholds of 20 to 40%; Bisphenol F and DnBP are borderline members.

## Limitations
- Assays were selected by keywords in assay names, not by confirmed data source or assay design, so some included assays may not measure the pathway as intended. The data are not restricted to Tox21.
- Agonist and antagonist assays are combined. Activity in antagonist assays can result from cytotoxicity rather than pathway-specific effects.
- Results include repeated samples and multiple versions of the same assay, so percentages are rough scores, not independent measurements.
- Bisphenol A has far more test results (5,223) than other chemicals (for example Bisphenol F, 873), which affects comparisons.
- Aromatase (5 different tests) and oxidative stress (3 different tests) rest on very few assays. Five of the 144 chemical-pathway cells are based on fewer than 5 results.
- The 30% threshold is arbitrary. It was tested at 20% and 40%: Bisphenol A, Bisphenol S and BBP were estrogen-receptor active at all three thresholds, while Bisphenol F (39%) and DnBP (31%) were included only at 30% or below. Mitochondrial membrane potential was consistently flagged for Bisphenol A and Bisphenol F.
- Percent active shows how often a chemical was active, not how potent it is, and no exposure information is used. This is not a risk assessment.
- Only 12 chemicals were chosen; they are not an exhaustive list of food-packaging chemicals.

## How to reproduce
Open `packaging_bioactivity_fingerprints.ipynb` in Google Colab and run all cells. Results may differ slightly if PubChem has been updated.

## Author
Najiya P · linkedin.com/in/najiyapalakkal
