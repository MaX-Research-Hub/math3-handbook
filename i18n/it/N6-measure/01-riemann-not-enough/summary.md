---
title: Riepilogo
source: content/N6-measure/01-riemann-not-enough/summary.md
source_hash: "4a1582f4"
translator: agent
reviewed_by: ""
---

- L'integrale di Riemann non regge i limiti. I limiti monotoni (@thm:riem-limit-not-integrable), le successioni di Cauchy rispetto a $d_1$ (@thm:riem-not-complete) e le derivate limitate (@rem:riem-volterra) possono non avere integrale di Riemann.
- Gli insiemi numerabili hanno misura nulla (@prop:riem-rationals-null, @alg:riem-rationals). L'integrale di Riesz di N3 integra i limiti, ma non assegna una grandezza agli insiemi e funziona solo su intervalli.
- Le somme di Lebesgue tagliano a fette l'immagine: $\sum y_{k-1} |E_k|$ con $E_k = \{y_{k-1} \le f < y_k\}$ (@def:riem-lebesgue-sum, @alg:riem-lebesgue-sum). Stringono l'integrale di una funzione a gradini (@prop:riem-slicing-step) e si riorganizzano in strati (@eq:riem-layer-cake).
- Per una funzione continua $f$ gli insiemi $\{f > t\}$ sono unioni numerabili di intervalli aperti (@prop:riem-level-sets-open); per i limiti possono essere pessimi quanto $\mathbb{Q} \cap [0, 1]$ (@eq:riem-union-of-slices).
- Una lunghezza deve estendere la lunghezza degli intervalli, essere invariante per traslazioni ed essere numerabilmente additiva (@def:riem-translation-invariant). Queste regole rendono nulli gli insiemi numerabili e rendono continue le lunghezze lungo unioni crescenti (@prop:riem-wish-consequences).
- Un insieme di Vitali (@def:riem-vitali-set) mostra che nessuna lunghezza soddisfa le tre regole su tutti i sottoinsiemi (@thm:riem-vitali).
- Gli insiemi paradossali, come il gruppo libero (@def:riem-paradoxical) e la palla in $\mathbb{R}^3$ secondo Banach e Tarski (@thm:riem-banach-tarski), non hanno una grandezza invariante finitamente additiva (@prop:riem-paradox-no-measure, @cor:riem-no-volume-on-all-sets).
- Il volume misura solo gli insiemi di una σ-algebra, e la sua linea principale si conclude con il teorema di differenziazione di Lebesgue (@rem:riem-milestone).
