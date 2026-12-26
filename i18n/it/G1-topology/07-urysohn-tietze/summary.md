---
title: Riepilogo
source: content/G1-topology/07-urysohn-tietze/summary.md
source_hash: "5664805c"
translator: agent
reviewed_by: ""
---

- In uno spazio metrico gli insiemi $\{ g < r \}$ della funzione $d(x, A)/(d(x, A) + d(x, B))$ sono insiemi aperti uno dentro l'altro. Ogni famiglia di insiemi aperti con $\overline{U_r} \subseteq U_s$ per $r < s$, indicizzata da un insieme denso di $[0, 1]$, definisce una funzione continua (@lem:ury-family).
- Lemma di Urysohn: due insiemi chiusi disgiunti di uno spazio normale hanno una funzione continua $X \to [0, 1]$ che vale $0$ su uno e $1$ sull'altro (@thm:ury-urysohn). La dimostrazione sceglie insiemi aperti per i razionali diadici usando la normalità. Uno spazio $T_1$ che ha queste funzioni è normale (@prop:ury-converse).
- Su una griglia di pixel la costruzione diadica diventa un programma, fino a una profondità fissata dalla distanza tra gli insiemi (@alg:ury-dyadic).
- Teorema di Tietze: una funzione continua da un insieme chiuso di uno spazio normale a $[-1, 1]$ si prolunga a tutto lo spazio, sempre con valori in $[-1, 1]$ (@thm:ury-tietze). La dimostrazione somma funzioni di Urysohn, con maggiorazioni che ogni volta si moltiplicano per $\tfrac23$. Anche le funzioni a valori in $\mathbb{R}$ e in $(-1, 1)$ si prolungano (@thm:ury-tietze-unbounded).
- Il supporto di una funzione è la chiusura dell'insieme dove la funzione non è $0$ (@def:ury-support). Un ricoprimento aperto finito di uno spazio normale si può restringere (@lem:ury-shrinking), e ha una partizione dell'unità subordinata (@def:ury-partition-of-unity, @thm:ury-partition).
- Una varietà topologica è uno spazio di Hausdorff con base numerabile, con carte su insiemi aperti di $\mathbb{R}^n$ (@def:ury-manifold). Una varietà compatta si immerge in qualche $\mathbb{R}^N$ (@thm:ury-manifold-embedding).
- Uno spazio completamente regolare separa i punti dagli insiemi chiusi con funzioni (@def:ury-completely-regular). La normalità implica la completa regolarità, che implica la regolarità, e la completa regolarità passa ai sottospazi e ai prodotti (@prop:ury-hierarchy). Gli spazi completamente regolari sono i sottospazi dei cubi $[0, 1]^J$ (@thm:ury-cube-embedding).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{supp} f$ | il supporto di una funzione $f$ | @sec:ury-partitions |
