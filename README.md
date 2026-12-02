# Lactase Persistence and Milk Consumption

**Do countries where more adults can digest lactose also consume more milk?**

Yes, and strongly. Across 83 countries, lactase persistence (LP) and milk supply per person have a correlation of **r = 0.66** (p < 0.001). LP alone explains about **44%** of the variation between countries.

![Lactase persistence vs. milk consumption](figures/lp_vs_milk.png)

*Originally a class project for UW B BIO 340: Introduction to Bioinformatics (Winter 2025). Rebuilt and corrected in December 2026. See [Revisiting this project](#revisiting-this-project).*

## Data

| Source | What it contains |
|---|---|
| [Anguita-Ruiz et al. (2020)](https://doi.org/10.3390/nu12092689), via the LactasePersistence_Interactive_WorldMaps repo | 508 population studies: country, group, number tested (N), and share who digest lactose |
| [FAOSTAT Food Balances (2010–)](https://www.fao.org/faostat/en/#data/FBS) | *Milk - Excluding Butter*, food supply quantity in kg per person per year, 2010–2022 |

## Method

1. **Clean the LP data.** The raw file uses semicolons, decimal commas (`0,24`), and mixed-case country names (`DENMARK` / `Denmark`). Five studies with no sample size were dropped and are listed in the notebook.
2. **Weight by sample size.** A country with several studies gets one LP value, with larger studies counting more:
   weighted LP = Σ(N × frequency) / Σ N
3. **Average milk supply** per person per country across 2010–2022.
4. **Map country names** between sources (e.g. "United States" → "United States of America"), then merge. Row counts are compared before and after, and every unmatched country is listed.
5. **Correlate** (Pearson and Spearman), plot with a regression line, and label the biggest outliers.
6. **Sensitivity check:** re-run using only countries with at least 100 people tested.

## Results

| Measure | Value |
|---|---|
| Countries analyzed | 83 |
| Pearson r | 0.66 (p < 0.001) |
| Spearman ρ | 0.69 (p < 0.001) |
| Countries with N ≥ 100 only (61) | r = 0.59 (p < 0.001) |

**Outliers suggest genetics isn't the whole story.** Oman, Uzbekistan, and Italy have far more milk supply than their LP would predict. One possible reason is fermented and aged dairy (yogurt, cheese), which contains less lactose. Niger, Rwanda, and Tanzania have far less than predicted, which may reflect income and access. It may also reflect LP estimates based on small samples from specific groups. These are just hypotheses, not things this analysis tests.

## Revisiting this project

The original code was lost, so I rebuilt the analysis from the raw data. Rebuilding it showed two errors in the original:

| Issue | What happened | Fix |
|---|---|---|
| **Totals instead of per person** | The "per capita" column held national totals averaged over 13 years, so the original was really measuring country size (India and the US ranked highest). | Used FAO's per-capita supply (kg/person/year) directly. |
| **Silent merge losses** | Name differences between sources ("United States" vs. "United States of America") dropped 15 of 86 countries, including the US, UK, Netherlands, and Russia. | Added a name mapping, plus a check comparing row counts before and after the merge. Only 3 countries are now excluded, each for a documented reason. |

The original reported r ≈ 0.11 to 0.42. With both fixes, the relationship is **r = 0.66**, much stronger than the original found.

**Takeaway:** a join that runs without errors can still be wrong. I now check row counts before and after every merge and list what failed to match.

## Limitations

- **Correlation, not causation.** Income, climate, and dairy farming history also shape milk consumption.
- **Food supply is not intake.** FAO supply includes waste and milk used in processed foods.
- **Uneven LP samples.** Some countries rest on a single small study of one group.
- **Different time periods.** The LP studies span decades; the milk data covers 2010–2022.

## Repository

```
data/raw/      original downloads, unchanged
data/clean/    merged_lp_milk.csv (final analysis table)
figures/       lp_vs_milk.png
report/        original 2025 class paper (contains the errors described above)
lactase_milk_analysis.ipynb   full analysis, with explanations
```

**Run it:** `pip install pandas numpy scipy matplotlib jupyter`, then open the notebook and run all cells.

**Presentation:** [Original class presentation (6 min)](VIDEO_LINK_HERE)

## References

- Anguita-Ruiz, A., Aguilera, C. M., & Gil, Á. (2020). Genetics of lactose intolerance: An updated review and online interactive world maps of phenotype and genotype frequencies. *Nutrients*, 12(9), 2689.
- Itan, Y., et al. (2010). A worldwide correlation of lactase persistence phenotype and genotypes. *BMC Evolutionary Biology*, 10, 36.
- Gerbault, P., et al. (2011). Evolution of lactase persistence: An example of human niche construction. *Phil. Trans. R. Soc. B*, 366(1566), 863–877.
- FAO. FAOSTAT Food Balances (2010–). Accessed December 2026.
