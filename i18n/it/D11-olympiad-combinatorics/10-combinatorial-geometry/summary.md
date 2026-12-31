---
title: Riepilogo
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/summary.md
source_hash: "dd3f6a87"
translator: agent
reviewed_by: ""
---

- Un punto di un insieme finito in posizione generale è un vertice dell'inviluppo convesso esattamente quando non appartiene a nessun triangolo formato da altri tre punti (@prop:cgeo-corner). Quindi per decidere la posizione convessa bastano i gruppi di quattro punti (@cor:cgeo-four). La catena monotona calcola l'inviluppo dopo un ordinamento, usando il segno di un prodotto vettoriale (@alg:cgeo-hull).
- $n$ rette in posizione generale determinano $2n$ regioni illimitate e $\binom{n-1}{2}$ regioni limitate (@prop:cgeo-bounded). Per $n$ punti rossi e $n + 1$ punti blu, $n$ rette separano i colori, e punti su una circonferenza mostrano che $n - 1$ rette non bastano; questo risolve il problema dell'IMO 2013 (@prop:cgeo-colombian).
- Una retta che ruota attorno a un punto cambia di uno alla volta il suo conteggio a sinistra. Un cambio di perno mantiene il conteggio (@lem:cgeo-swap), quindi un mulino a vento iniziato con $\lfloor (n-1)/2 \rfloor$ punti a sinistra usa ogni punto come perno infinite volte, e questo risolve il problema dell'IMO 2011 (@prop:cgeo-windmill). Una passeggiata sui punti ordinati per angolo trova una retta passante per un punto rosso e uno blu che dimezza entrambi i colori (@prop:cgeo-red-blue).
- Ogni poligono ha una diagonale (@lem:cgeo-diagonal), e ogni triangolazione di un poligono con $n$ vertici ha $n - 3$ diagonali e $n - 2$ triangoli (@thm:cgeo-triangulation). Tre colori sui vertici dicono dove mettere $\lfloor n/3 \rfloor$ guardie in ogni galleria, e il pettine ne richiede altrettante (@thm:cgeo-art-gallery). In una suddivisione di un $2m$-gono regolare al più $m$ triangoli sono isosceli con due lati buoni, e questo dà 1003 nel problema dell'IMO 2006 (@prop:cgeo-isosceles).
- Un segmento tra punti a coordinate intere contiene $\gcd(a, b) + 1$ punti a coordinate intere (@lem:cgeo-segment). L'area di un poligono a vertici interi è $I + B/2 - 1$, poiché entrambi i membri si sommano quando il poligono viene tagliato e coincidono per rettangoli e triangoli rettangoli (@thm:cgeo-pick). Un punto a coordinate intere è visibile dall'origine esattamente quando le sue coordinate sono coprime (@prop:cgeo-visible).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $I$ | il numero di punti a coordinate intere interni a un poligono a vertici interi | @sec:cgeo-lattice |
| $B$ | il numero di punti a coordinate intere sul bordo di un poligono a vertici interi | @sec:cgeo-lattice |
