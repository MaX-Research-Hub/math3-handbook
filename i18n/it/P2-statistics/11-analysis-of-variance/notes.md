---
title: Note
source: content/P2-statistics/11-analysis-of-variance/notes.md
source_hash: "ecb8d331"
translator: agent
reviewed_by: ""
---

## Storia

Ronald Fisher introdusse la parola varianza nel 1918, in un articolo sull'eredità dei caratteri che suddivide una varianza in parti dovute a cause diverse [@fisher1918; @miller2026v]. La prima tabella di un'analisi della varianza apparve in una nota di Fisher nell'articolo di Student del 1923 sui test di varietà di cereali [@miller2026v]. Il libro di Fisher del 1925 fece conoscere il metodo. Il suo Capitolo VII riguarda le correlazioni intraclasse, come nell'@ex:anova-seed-lots, e l'analisi della varianza. Descrive «la separazione della varianza attribuibile a un gruppo di cause, dalla varianza attribuibile ad altri gruppi», e dà una tabella di $z = \frac12\ln F$ [@fisher1925].

George Snedecor fece le tavole del rapporto stesso tra i quadrati medi nel 1934 e lo chiamò $F$ in onore di Fisher [@snedecor1934; @miller2026f]. Il nome breve ANOVA si trova in un articolo di John Tukey del 1949 [@miller2026v]. Nello stesso articolo Tukey propose di confrontare le singole medie dopo il test $F$ con le differenze tra le medie ordinate [@tukey1949]. Henry Scheffé diede il suo metodo per tutti i contrasti nel 1953 e lo confrontò con quello di Tukey [@scheffe1953]. I principi di Fisher di replicazione, randomizzazione e controllo locale vengono dal suo lavoro sulle prove in campo a Rothamsted e dal suo libro del 1935 sul disegno degli esperimenti [@fisher1935; @krishnan1997].

## Dove porta questo capitolo

Il Capitolo 12 sviluppa il modello lineare normale in generale: le leggi non centrali, il teorema di Cochran e il test $F$ per qualsiasi ipotesi lineare, con il test $F$ a una via come corollario. Effetti casuali e componenti di varianza, modelli misti e misure ripetute estendono l'analisi della varianza in P7 e nei volumi successivi, da P15 a P18. Nell'apprendimento automatico, lo stesso confronto tra modelli annidati serve a scegliere tra modelli, e la suddivisione di una varianza in parti misura quanto ogni ingresso spiega.

## Letture consigliate

Il libro di Fisher del 1925 presenta il metodo come lo insegnò per la prima volta, con gli esempi svolti dell'epoca [@fisher1925]. L'articolo di Scheffé del 1953 è un'esposizione breve e chiara dei tre metodi di confronto multiplo [@scheffe1953]. Il libro di Fisher del 1935 sul disegno degli esperimenti spiega a partire dalle basi i blocchi randomizzati e il quadrato latino, con le motivazioni della randomizzazione e l'analisi di ogni disegno [@fisher1935]. La breve rassegna di Krishnan sul lavoro di Fisher elenca questi disegni, con la loro analisi della varianza, tra i suoi contributi [@krishnan1997].

## Lean

Il @thm:anova-decomposition è un'identità di somma finita: dopo la sostituzione $Y_{ij} - \overline{Y} = (\overline{Y}_{i\cdot} - \overline{Y}) + (Y_{ij} - \overline{Y}_{i\cdot})$, il termine misto si annulla per `Finset.sum_sub_distrib` e `Finset.mul_sum`. Le dimostrazioni con proiezioni del @thm:anova-f-null e del @thm:anova-two-way-decomposition usano proiezioni ortogonali su sottospazi, `Submodule.orthogonalProjection` in Mathlib, e la legge di un vettore normale proiettato, che Mathlib non possiede. Il @thm:anova-scheffe si basa sulla disuguaglianza di Cauchy-Schwarz, `inner_mul_le_norm_mul_norm`. Un modulo Lean `Math3/P2/Ch11Anova.lean` dimostrerebbe questi quattro risultati.
