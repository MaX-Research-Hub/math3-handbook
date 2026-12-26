---
title: Riepilogo
source: content/N6-measure/02-sigma-algebras/summary.md
source_hash: "43ee04c5"
translator: agent
reviewed_by: ""
---

- Un'algebra di insiemi contiene $X$ e i complementari dei suoi elementi e le unioni di due elementi; una σ-algebra contiene anche le unioni numerabili (@def:salg-algebra, @def:salg-sigma-algebra). L'insieme delle parti, le unioni delle celle di una partizione e gli insiemi numerabili e conumerabili sono σ-algebre (@ex:salg-examples). Le unioni finite di intervalli $(a, b]$ formano un'algebra che non è una σ-algebra (@prop:salg-intervals-algebra).
- La σ-algebra $\sigma(\mathcal{C})$ generata da una famiglia è l'intersezione di tutte le σ-algebre che la contengono (@def:salg-generated). Per una famiglia finita è formata dalle $2^k$ unioni dei suoi $k$ atomi (@prop:salg-atoms, @alg:salg-generate).
- Gli insiemi aperti generano gli insiemi di Borel $\mathcal{B}(X)$ (@def:salg-borel). Su $\mathbb{R}$ gli intervalli aperti li generano, così come gli intervalli $(a, b]$, le semirette $(-\infty, x]$ e gli insiemi chiusi (@prop:salg-borel-generators). Su $\mathbb{R}^n$ le scatole diadiche li generano (@prop:salg-dyadic).
- Una misura è una funzione numerabilmente additiva $\mu : \mathcal{A} \to [0, \infty]$ con $\mu(\emptyset) = 0$ (@def:salg-measure). Esempi sono la misura di conteggio, la misura di Dirac $\delta_a$ e le somme di masse puntuali (@ex:salg-measure-examples).
- Una misura è monotona e numerabilmente subadditiva (@prop:salg-subadditive). È continua lungo successioni crescenti, e lungo successioni decrescenti quando un insieme ha misura finita (@thm:salg-continuity); gli insiemi $\{n, n + 1, \dots\}$ mostrano che questa condizione è necessaria.
- Una misura è completa quando i sottoinsiemi degli insiemi di misura nulla sono misurabili (@def:salg-null-set, @def:salg-complete). Ogni misura ammette un completamento, la più piccola misura completa che la estende (@thm:salg-completion).
- Un π-sistema contiene l'intersezione di due suoi elementi, un sistema di Dynkin contiene i complementari e le unioni disgiunte numerabili (@def:salg-pi-system, @def:salg-dynkin). Un sistema di Dynkin che contiene un π-sistema contiene la σ-algebra che esso genera (@thm:salg-pi-lambda, @alg:salg-classify).
- Due misure finite con la stessa massa totale che coincidono su un π-sistema coincidono sulla σ-algebra che esso genera (@thm:salg-uniqueness), e lo stesso vale per le misure σ-finite (@prop:salg-sigma-finite-uniqueness). Una misura di Borel su $\mathbb{R}$ finita sugli intervalli limitati è determinata dai suoi valori sugli intervalli $(a, b]$ (@cor:salg-line).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mu(.)$ | la misura di un insieme rispetto a una misura | @sec:salg-measures |
| $\sigma(.)$ | la σ-algebra generata da una famiglia di insiemi | @sec:salg-generated |
| $\mathcal{B}(.)$ | la σ-algebra degli insiemi di Borel di uno spazio topologico | @sec:salg-generated |
| $\delta_{.}$ | la misura di Dirac in un punto | @sec:salg-measures |
