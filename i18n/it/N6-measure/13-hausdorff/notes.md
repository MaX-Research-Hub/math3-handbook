---
title: Note
source: content/N6-measure/13-hausdorff/notes.md
source_hash: "f45fc1e9"
translator: agent
reviewed_by: ""
---

## Storia

Constantin Carathéodory definì nel 1914 le misure esterne con gli assiomi, diede il suo criterio per gli insiemi misurabili e costruì la misura lineare degli insiemi nello spazio tramite ricoprimenti di diametro piccolo [@caratheodory1914]. Questa misura lineare è $\mathcal{H}^1$.

Felix Hausdorff estese la costruzione nel 1918 a misure di ordine qualsiasi $s > 0$, con potenze del diametro [@hausdorff1918]. Dimostrò che l'insieme di Cantor ha misura positiva e finita di ordine $\log 2/\log 3$, quindi le dimensioni possono non essere numeri interi.

P. A. P. Moran trovò nel 1946 la dimensione degli insiemi costruiti con pezzi simili che non si sovrappongono molto, come radice di $\sum_i r_i^s = 1$ [@moran1946]. John Hutchinson dimostrò nel 1981 che l'attrattore delle contrazioni esiste ed è unico, e dimostrò il @thm:haus-self-similar con la condizione dell'insieme aperto [@hutchinson1981].

## Dove porta

La disuguaglianza isodiametrica e un teorema di ricoprimento del tipo dimostrato nel Capitolo 10 danno la costante esatta $\kappa_n = 2^n/\alpha_n$ [@mattila1995, Capitolo 4]. La teoria geometrica della misura studia curve e superfici in $\mathbb{R}^n$ con $\mathcal{H}^1$ e $\mathcal{H}^2$. Gli insiemi di Cantor tornano in N10, nella dinamica simbolica, e le misure invarianti su insiemi di questo tipo in un volume successivo sulla teoria ergodica.

## Altri libri

[@falconer2014, Capitoli 2-4] tratta la dimensione di Hausdorff e la dimensione di box-counting senza costante, come qui, e il principio della distribuzione di massa. [@falconer2014, Capitolo 9] dimostra il @thm:haus-self-similar. [@mattila1995, Capitolo 4] usa la misura normalizzata e dimostra la disuguaglianza isodiametrica. [@folland1999, Capitolo 11] e [@steinshakarchi2005, Capitolo 7] sono testi standard che trattano la misura di Hausdorff e gli insiemi autosimili.

In Mathlib, la misura di Hausdorff è `MeasureTheory.Measure.hausdorffMeasure`, scritta `μH[d]`, senza costante [@mathlib2026]. È costruita con `MeasureTheory.OuterMeasure.mkMetric`, una misura esterna metrica nel senso di `MeasureTheory.OuterMeasure.IsMetric`, e `MeasureTheory.OuterMeasure.IsMetric.borel_le_caratheodory` è il @thm:haus-metric-borel. Il teorema `MeasureTheory.hausdorffMeasure_pi_real` afferma che $\mathcal{H}^n$ è la misura di Lebesgue sul tipo `ι → ℝ`, la cui distanza è $d_\infty$, quindi in quel caso la costante è $1$. Su $\mathbb{R}^n$ con la distanza euclidea resta la costante $2^n/\alpha_n$. Il teorema `MeasureTheory.hausdorffMeasure_real` è la parte (1) della @prop:haus-lebesgue-line. La dimensione è `dimH`, e `hausdorffMeasure_of_lt_dimH` e `hausdorffMeasure_of_dimH_lt` danno il @thm:haus-jump da una parte e dall'altra della dimensione. Per la @prop:haus-countable-stability si hanno `dimH_iUnion`, `Set.Countable.dimH_zero` e `LipschitzOnWith.dimH_image_le`, e `Real.dimH_of_nonempty_interior` dà la dimensione degli insiemi aperti. Mathlib non ha né gli insiemi autosimili né la dimensione di box-counting.
