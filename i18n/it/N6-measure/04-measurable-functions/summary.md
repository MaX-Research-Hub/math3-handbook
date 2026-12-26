---
title: Riepilogo
source: content/N6-measure/04-measurable-functions/summary.md
source_hash: "0186ebe1"
translator: agent
reviewed_by: ""
---

- Un'applicazione misurabile riporta insiemi misurabili a insiemi misurabili (@def:mfn-measurable). Per una funzione reale basta verificare gli insiemi $\{f > t\}$ (@prop:mfn-test-sets). Le funzioni continue e monotone sono misurabili secondo Borel (@prop:mfn-continuous-borel), e le composizioni di applicazioni misurabili sono misurabili (@prop:mfn-composition).
- Sulla retta reale estesa $\overline{\mathbb{R}}$ (@def:mfn-extended-reals), somme, prodotti, massimi e quozienti di funzioni misurabili sono misurabili (@thm:mfn-operations), così come l'estremo superiore, l'estremo inferiore, il limite superiore, il limite inferiore e il limite puntuale di una successione (@thm:mfn-limits).
- Una funzione semplice ha una forma standard $\sum a_i \mathbf{1}_{A_i}$ con valori distinti e insiemi disgiunti (@def:mfn-simple). Ogni funzione misurabile $f \ge 0$ è il limite crescente delle scale $\varphi_n = s_n \circ f$, uniformemente dove $f$ è limitata (@thm:mfn-simple-approx, @alg:mfn-staircase).
- Per una misura completa, una modifica su un insieme di misura nulla e un limite quasi ovunque conservano la misurabilità di una funzione (@prop:mfn-ae-change). Ogni funzione misurabile secondo Lebesgue è uguale quasi ovunque a una funzione misurabile secondo Borel (@prop:mfn-borel-version).
- Su uno spazio di misura finita, la convergenza quasi ovunque è quasi uniforme (@thm:mfn-egorov, @alg:mfn-egorov). Il gradino mobile mostra che la finitezza della misura è necessaria.
- Una funzione misurabile secondo Lebesgue su $\mathbb{R}$ è continua su un insieme chiuso il cui complementare ha misura piccola, e vi coincide con una funzione continua su $\mathbb{R}$ (@thm:mfn-lusin).
- Un'applicazione misurabile $T$ trasporta una misura $\mu$ nella misura immagine $T_*\mu(B) = \mu(T^{-1}(B))$ (@def:mfn-image, @prop:mfn-image-measure). L'applicazione quadrato trasporta la misura di Lebesgue su $[0, 1]$ in una misura di densità $\frac{1}{2\sqrt y}$, e l'applicazione quantile la trasporta in una qualunque legge su $\mathbb{R}$. La funzione di distribuzione $\lambda_f(t) = \mu\{|f| > t\}$ è decrescente e continua a destra (@prop:mfn-distribution-function).
- Una variabile casuale è una funzione misurabile, e la sua legge è la sua misura immagine (@sec:mfn-link-p1).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{\mathbb{R}}$ | la retta reale estesa $[-\infty, \infty]$ | @sec:mfn-operations |
| $T_*\mu$ | la misura immagine di $\mu$ tramite un'applicazione misurabile $T$ | @sec:mfn-image |
