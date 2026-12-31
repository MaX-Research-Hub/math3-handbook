---
title: Riepilogo
source: content/D1-discrete-mathematics/12-matchings/summary.md
source_hash: "2d448107"
translator: agent
reviewed_by: ""
---

- Un accoppiamento è un insieme di archi senza estremi in comune, e un accoppiamento perfetto copre ogni vertice (@def:matching, @def:perfect-matching). Una copertura è un insieme di vertici che tocca ogni arco (@def:vertex-cover). Vale sempre $\nu(G) \le \beta(G)$, quindi un accoppiamento e una copertura della stessa dimensione dimostrano la loro ottimalità a vicenda (@prop:match-weak-duality).
- Teorema di Hall: un grafo bipartito con i lati $X$ e $Y$ ha un accoppiamento che copre $X$ se e solo se $\lvert N(S) \rvert \ge \lvert S \rvert$ per ogni $S \subseteq X$ (@thm:hall). Ogni grafo bipartito $k$-regolare con $k \ge 1$ ha un accoppiamento perfetto, e ogni rettangolo latino si estende a un quadrato latino.
- Teorema di Kőnig: in un grafo bipartito $\nu(G) = \beta(G)$ (@thm:konig). In una tabella di zeri e uni, il numero massimo di uni, mai due sulla stessa riga o colonna, è uguale al numero minimo di righe e colonne che contengono tutti gli uni.
- Un cammino aumentante è un cammino alternato tra due vertici liberi (@def:augmenting-path). Uno scambio lungo questo cammino dà un accoppiamento più grande, e il teorema di Berge afferma che un accoppiamento è massimo se e solo se non ha cammini aumentanti (@thm:berge).
- Per i grafi bipartiti, l'@alg:bipartite-matching cerca un cammino aumentante da ciascun vertice di $X$ a turno e trova un accoppiamento massimo in tempo proporzionale a $n (n + m)$. L'ultima ricerca dà una copertura minima, oppure un insieme che non soddisfa la condizione di Hall.
- Un accoppiamento stabile non ha coppie i cui membri si preferiscono a vicenda ai propri partner (@def:stable-matching). L'algoritmo di Gale e Shapley ne trova uno dopo al più $n^2$ proposte (@alg:gale-shapley, @thm:gale-shapley), ed è il miglior accoppiamento stabile per il lato che propone.
- Teorema di Tutte: un grafo ha un accoppiamento perfetto se e solo se $\operatorname{odd}(G - S) \le \lvert S \rvert$ per ogni insieme $S$ di vertici (@thm:tutte). Quindi ogni grafo 3-regolare senza ponti ha un accoppiamento perfetto (@thm:match-petersen).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\nu(G)$ | la massima dimensione di un accoppiamento di $G$ | @sec:matchings-covers |
| $\beta(G)$ | la minima dimensione di una copertura di $G$ | @sec:matchings-covers |
| $\operatorname{odd}(H)$ | il numero delle componenti di $H$ con un numero dispari di vertici | @sec:tutte-theorem |
