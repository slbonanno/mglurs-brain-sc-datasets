# All figures (every pair and scatter version), 2026-11-19

Co-expression of selected metabotropic glutamate receptor pairs in the Allen Brain Cell Atlas whole mouse brain (WMB; adult mouse, 10x 3' RNA-seq, about 4 million cells; log2(CPM+1)). Back to the [short page](README.md). Underlying tables for every figure are in [`data/`](data/).

**How to read the figures**

- **Scatter (left panel):** one point per neuronal subclass (>= 200 cells) at its mean log2(CPM+1) for each receptor, pooled over the cells and regions named in the title; point size = cells, color = class. Grey bands mark the top quartile of subclass means for each receptor; the overlap is the "double-high" zone. This shows average level per subclass, not whether the two receptors are in the same cell.
- **Single-cell panel (right):** for the same subclasses, the % of individual cells with both receptors at or above log2(CPM+1) 7. This is the co-expression measurement; the dashed line marks the 10% pass rule used in the all-pairs analysis.
- **Dot plot:** subclass x region units with >= 500 cells; a filled dot means >= 10% of the unit's cells (and >= 25 cells) co-express; color = % co-expressing, size = cells.

**Contents**

- [Grm2 + Grm4](#grm2--grm4)
- [Grm2 + Grm7](#grm2--grm7)
- [Grm3 + Grm4](#grm3--grm4)
- [Grm4 + Grm7](#grm4--grm7)
- [Grm4 + Grm8](#grm4--grm8)
- [Note on the single-cell cutoff](#note-on-the-single-cell-cutoff)

## Grm2 + Grm4

### Scatter, striatum only (STRd + STRv)

Subclass means of Grm2 and Grm4 computed within the dorsal and ventral striatum only (neurons); quartile bands are across those subclasses; all subclasses labeled; right panel = % of striatal cells co-expressing.

<img src="figures/Grm2_Grm4_scatter_striatum.png" width="950">

### Scatter, all regions pooled (all subclasses)

Subclass means over all 29 regions (as in the main README Grm2/Grm4 scatter); double-high subclasses labeled; right panel = % of their cells co-expressing.

<img src="figures/Grm2_Grm4_scatter_allregions_all.png" width="950">

### Scatter, all regions pooled (double-high subclasses only)

Same data as above, restricted to subclasses in the double-high zone, all labeled.

<img src="figures/Grm2_Grm4_scatter_allregions_doublehigh.png" width="950">

### Dot plot, striatum only

Percent of cells with both Grm2 and Grm4 >= 7 in each striatal subclass in the dorsal and ventral striatum.

<img src="figures/Grm2_Grm4_dotplot_striatum.png" width="700">

### Dot plot, all regions

Same measurement for every subclass x region unit; rows = top 25 subclasses by best unit.

<img src="figures/Grm2_Grm4_dotplot_allregions.png" width="1000">

## Grm2 + Grm7

### Scatter, striatum only (STRd + STRv)

Subclass means of Grm2 and Grm7 computed within the dorsal and ventral striatum only (neurons); quartile bands are across those subclasses; all subclasses labeled; right panel = % of striatal cells co-expressing.

<img src="figures/Grm2_Grm7_scatter_striatum.png" width="950">

### Scatter, all regions pooled (all subclasses)

Subclass means over all 29 regions (as in the main README Grm2/Grm4 scatter); double-high subclasses labeled; right panel = % of their cells co-expressing.

<img src="figures/Grm2_Grm7_scatter_allregions_all.png" width="950">

### Scatter, all regions pooled (double-high subclasses only)

Same data as above, restricted to subclasses in the double-high zone, all labeled.

<img src="figures/Grm2_Grm7_scatter_allregions_doublehigh.png" width="950">

### Dot plot, striatum only

Percent of cells with both Grm2 and Grm7 >= 7 in each striatal subclass in the dorsal and ventral striatum.

<img src="figures/Grm2_Grm7_dotplot_striatum.png" width="700">

### Dot plot, all regions

Same measurement for every subclass x region unit; rows = top 25 subclasses by best unit.

<img src="figures/Grm2_Grm7_dotplot_allregions.png" width="1000">

## Grm3 + Grm4

### Scatter, striatum only (STRd + STRv)

Subclass means of Grm3 and Grm4 computed within the dorsal and ventral striatum only (neurons); quartile bands are across those subclasses; all subclasses labeled; right panel = % of striatal cells co-expressing.

<img src="figures/Grm3_Grm4_scatter_striatum.png" width="950">

### Scatter, all regions pooled (all subclasses)

Subclass means over all 29 regions (as in the main README Grm2/Grm4 scatter); double-high subclasses labeled; right panel = % of their cells co-expressing.

<img src="figures/Grm3_Grm4_scatter_allregions_all.png" width="950">

### Scatter, all regions pooled (double-high subclasses only)

Same data as above, restricted to subclasses in the double-high zone, all labeled.

<img src="figures/Grm3_Grm4_scatter_allregions_doublehigh.png" width="950">

### Dot plot, striatum only

Percent of cells with both Grm3 and Grm4 >= 7 in each striatal subclass in the dorsal and ventral striatum.

<img src="figures/Grm3_Grm4_dotplot_striatum.png" width="700">

### Dot plot, all regions

Same measurement for every subclass x region unit; rows = top 25 subclasses by best unit.

<img src="figures/Grm3_Grm4_dotplot_allregions.png" width="1000">

## Grm4 + Grm7

### Scatter, striatum only (STRd + STRv)

Subclass means of Grm4 and Grm7 computed within the dorsal and ventral striatum only (neurons); quartile bands are across those subclasses; all subclasses labeled; right panel = % of striatal cells co-expressing.

<img src="figures/Grm4_Grm7_scatter_striatum.png" width="950">

### Scatter, all regions pooled (all subclasses)

Subclass means over all 29 regions (as in the main README Grm2/Grm4 scatter); double-high subclasses labeled; right panel = % of their cells co-expressing.

<img src="figures/Grm4_Grm7_scatter_allregions_all.png" width="950">

### Scatter, all regions pooled (double-high subclasses only)

Same data as above, restricted to subclasses in the double-high zone, all labeled.

<img src="figures/Grm4_Grm7_scatter_allregions_doublehigh.png" width="950">

### Dot plot, striatum only

Percent of cells with both Grm4 and Grm7 >= 7 in each striatal subclass in the dorsal and ventral striatum.

<img src="figures/Grm4_Grm7_dotplot_striatum.png" width="700">

### Dot plot, all regions

Same measurement for every subclass x region unit; rows = top 25 subclasses by best unit.

<img src="figures/Grm4_Grm7_dotplot_allregions.png" width="1000">

## Grm4 + Grm8

### Scatter, striatum only (STRd + STRv)

Subclass means of Grm4 and Grm8 computed within the dorsal and ventral striatum only (neurons); quartile bands are across those subclasses; all subclasses labeled; right panel = % of striatal cells co-expressing.

<img src="figures/Grm4_Grm8_scatter_striatum.png" width="950">

### Scatter, all regions pooled (all subclasses)

Subclass means over all 29 regions (as in the main README Grm2/Grm4 scatter); double-high subclasses labeled; right panel = % of their cells co-expressing.

<img src="figures/Grm4_Grm8_scatter_allregions_all.png" width="950">

### Scatter, all regions pooled (double-high subclasses only)

Same data as above, restricted to subclasses in the double-high zone, all labeled.

<img src="figures/Grm4_Grm8_scatter_allregions_doublehigh.png" width="950">

### Dot plot, striatum only

Percent of cells with both Grm4 and Grm8 >= 7 in each striatal subclass in the dorsal and ventral striatum.

<img src="figures/Grm4_Grm8_dotplot_striatum.png" width="700">

### Dot plot, all regions

Same measurement for every subclass x region unit; rows = top 25 subclasses by best unit.

<img src="figures/Grm4_Grm8_dotplot_allregions.png" width="1000">

## Note on the single-cell cutoff

Single-cell panels and dot plots use one shared cutoff of log2(CPM+1) >= 7 for both receptors. The alternative is the per-receptor thresholds from the main README Grm2/Grm4 panels (Grm2 >= 6.2, Grm4 >= 6.4, the median of neurons with detected expression), which set each receptor's bar from its own distribution; they are slightly lower than 7, so they would give somewhat higher % co-expressing for Grm2+Grm4 and are not defined for the other pairs.
