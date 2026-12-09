---
title: Supplementary Material
numbering:
  figure:
    enumerator: S%s
---

```{raw:typst}
#set heading(numbering: none)
#counter(figure.where(kind: "figure")).update(0)
#set figure(numbering: "S1")
```

# Supplementary Material

:::{figure} figures/supplementary-figure-1.png
:label: fig-s1
:alt: Diagram titled Average Distance Correlation Calculation. MDS coordinates of random states 48 and 49 each go through pairwise_distances to a distance matrix; the two matrices feed a Pearson correlation (corr = pearsonr(matrix1.flatten(), matrix2.flatten())), whose values, such as corr(RS48, RS49) = 0.92, are averaged as the sum of all correlations over the number of pairs.
:::

:::{figure} figures/supplementary-figure-2.png
:label: fig-s2
:alt: Three stacked line plots titled Training Progress, train and validation total loss, position loss and action loss against epoch from 0 to 1500, with large spikes near epochs 200 and 400 and low, flat values after about epoch 800.
:::
