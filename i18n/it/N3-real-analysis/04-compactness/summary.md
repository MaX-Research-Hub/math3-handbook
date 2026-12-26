---
title: Riepilogo
source: content/N3-real-analysis/04-compactness/summary.md
source_hash: "67756810"
translator: agent
reviewed_by: ""
---

- Un ricoprimento aperto di un insieme è una famiglia di insiemi aperti la cui unione lo contiene, e un insieme è compatto quando ogni ricoprimento aperto ammette un sottoricoprimento finito (@def:cpt-compact). Gli insiemi finiti sono compatti, mentre $(0, 1]$ e $\mathbb{N}$ con la metrica discreta non lo sono. Un insieme compatto è chiuso e limitato (@prop:cpt-closed-bounded), un sottoinsieme chiuso di un insieme compatto è compatto (@prop:cpt-closed-subset) e la compattezza non dipende dallo spazio che circonda l'insieme (@prop:cpt-intrinsic).
- Un insieme è sequenzialmente compatto quando ogni successione in esso ammette una sottosuccessione che converge a un suo punto (@def:cpt-sequentially-compact). I sottoinsiemi chiusi e limitati di $\mathbb{R}^m$ hanno questa proprietà (@prop:cpt-rm-sequential) e ogni spazio sequenzialmente compatto è completo (@prop:cpt-sequential-complete).
- Un insieme è totalmente limitato quando ammette una $\varepsilon$-rete finita per ogni $\varepsilon > 0$ (@def:cpt-totally-bounded). Gli insiemi limitati di $\mathbb{R}^m$ sono totalmente limitati, mentre la palla unitaria chiusa di $\ell^2$ non lo è (@ex:cpt-l2-ball-not-tb). Il metodo goloso l'@alg:cpt-greedy-net determina una $\varepsilon$-rete di un insieme finito con al più $N(A, \varepsilon/2)$ punti (@prop:cpt-greedy-net).
- Ogni ricoprimento aperto di un insieme sequenzialmente compatto ammette un numero di Lebesgue (@thm:cpt-lebesgue-number). Grazie a esso, un insieme di uno spazio metrico è compatto esattamente quando è sequenzialmente compatto, ed esattamente quando è completo e totalmente limitato (@thm:cpt-sequential-equivalence). In uno spazio completo, gli insiemi compatti sono quelli chiusi e totalmente limitati (@cor:cpt-closed-totally-bounded) e ogni spazio compatto è separabile (@prop:cpt-separable).
- Un sottoinsieme di $\mathbb{R}^m$ è compatto esattamente quando è chiuso e limitato (@thm:cpt-heine-borel), con una seconda dimostrazione per bisezione. In $\ell^2$ la palla unitaria chiusa è chiusa, limitata e non compatta (@prop:cpt-l2-ball), mentre il cubo di Hilbert è compatto (@prop:cpt-hilbert-cube) perché le sue code sono piccole contemporaneamente per tutti i suoi punti.
- Uno spazio metrico è compatto esattamente quando ogni famiglia di insiemi chiusi con la proprietà dell'intersezione finita ha intersezione non vuota (@prop:cpt-fip). Dunque insiemi compatti non vuoti incapsulati hanno un punto comune (@cor:cpt-nested-compact). Il prodotto di due spazi compatti è compatto (@prop:cpt-product-two). Il ragionamento diagonale mostra che un prodotto numerabile di spazi compatti con la metrica dell'@eq:cpt-product-metric è compatto (@thm:cpt-countable-product).
- L'insieme di Cantor $C$ è ciò che resta di $[0, 1]$ quando si eliminano di nuovo e di nuovo i terzi aperti centrali (@def:cpt-cantor-set). I suoi punti sono i numeri con cifre ternarie 0 e 2 (@prop:cpt-cantor-digits). È compatto, non ha punti isolati, non contiene alcun intervallo ed è non numerabile (@thm:cpt-cantor-set). La sua dimensione di conteggio delle scatole è $\log 2 / \log 3$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $N(A, \varepsilon)$ | il numero di ricoprimento, la minima dimensione di una $\varepsilon$-rete di $A$ con punti di $A$ | @sec:cpt-totally-bounded |
| $H$ | il cubo di Hilbert, le successioni $x$ con $0 \le x_n \le 1/n$, con la metrica di $\ell^2$ | @sec:cpt-heine-borel |
| $C$ | l'insieme di Cantor, i punti di [0, 1] con cifre ternarie 0 e 2 | @sec:cpt-cantor-set |
