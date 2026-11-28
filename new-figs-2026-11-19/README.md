# New figures, 2026-11-19

Co-expression of metabotropic glutamate receptor pairs in the Allen Brain Cell Atlas whole mouse brain (adult mouse, 10x 3' RNA-seq, about 4 million cells; log2(CPM+1)). Single-cell co-expression = the % of individual cells with both receptors at or above log2(CPM+1) 7. All other versions (every pair, scatters pooled over all regions, dot plots for each pair) are in [all-figures.md](all-figures.md); the data behind each figure are in [`data/`](data/). Back to the [main README](../README.md).

## Grm2 + Grm4 and Grm2 + Grm7

Dot plots, whole brain: % of cells with both receptors in each neuronal subclass x region unit (>= 500 cells; filled dot = >= 10% of cells and >= 25 cells co-expressing; color = % co-expressing, size = cells; * = regions of interest).

### Grm2 + Grm4

<img src="figures/Grm2_Grm4_dotplot_allregions.png" width="1000">

### Grm2 + Grm7

<img src="figures/Grm2_Grm7_dotplot_allregions.png" width="1000">

## Grm3 + Grm4, Grm4 + Grm7 and Grm4 + Grm8 in dorsal and ventral striatum

Scatters: each point is a neuronal subclass (>= 200 cells) at its mean log2(CPM+1) for the two receptors, computed over the dorsal and ventral striatum together; grey = top quartile of subclass means for each receptor, overlap = double-high. This shows average level per subclass, not whether both receptors are in the same cell, so the right panel gives the single-cell % for the same subclasses. Dot plots: the same single-cell measure for each striatal subclass in STRd and STRv.

### Grm3 + Grm4

<img src="figures/Grm3_Grm4_scatter_striatum.png" width="1000">

<img src="figures/Grm3_Grm4_dotplot_striatum.png" width="700">

### Grm4 + Grm7

<img src="figures/Grm4_Grm7_scatter_striatum.png" width="1000">

<img src="figures/Grm4_Grm7_dotplot_striatum.png" width="700">

### Grm4 + Grm8

<img src="figures/Grm4_Grm8_scatter_striatum.png" width="1000">

<img src="figures/Grm4_Grm8_dotplot_striatum.png" width="700">

## Note on the single-cell cutoff

Single-cell panels and dot plots use one shared cutoff of log2(CPM+1) >= 7 for both receptors. The alternative is the per-receptor thresholds from the main README Grm2/Grm4 panels (Grm2 >= 6.2, Grm4 >= 6.4, the median of neurons with detected expression), which set each receptor's bar from its own distribution; they are slightly lower than 7, so they would give somewhat higher % co-expressing for Grm2+Grm4 and are not defined for the other pairs.
