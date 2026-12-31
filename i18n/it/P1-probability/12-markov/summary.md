---
title: Riepilogo
source: content/P1-probability/12-markov/summary.md
source_hash: "40829970"
translator: agent
reviewed_by: ""
---

- Una catena di Markov con matrice di transizione $P$ è una successione casuale $X_0, X_1, \dots$ in un insieme numerabile $S$ in cui lo stato successivo, dato tutto il passato, ha legge $P(X_n, \cdot)$ (@def:markov-chain). La probabilità di un cammino è il prodotto della probabilità iniziale e delle probabilità di transizione lungo il cammino (@prop:markov-path).
- Le probabilità a $n$ passi sono somme sui cammini di lunghezza $n$ e soddisfano le equazioni di Chapman-Kolmogorov $P^{m+n}(i, j) = \sum_k P^m(i, k) P^n(k, j)$ (@thm:chapman-kolmogorov). La legge al tempo $n$ è $\mathbb{P}(X_n = j) = \sum_i \mu(i) P^n(i, j)$.
- Gli stati che si raggiungono a vicenda formano classi di comunicazione (@def:communicating-class). Una catena con una sola classe è irriducibile (@def:irreducible-chain). Il periodo di uno stato è il massimo comun divisore dei suoi tempi di ritorno ed è lo stesso per tutti gli stati di una classe (@def:period, @prop:markov-period-class). Una catena finita, irriducibile e aperiodica ha $P^n(i, j) > 0$ per ogni $i, j$ e per ogni $n$ sufficientemente grande (@prop:markov-positive-power).
- Le probabilità di raggiungimento e i tempi medi di raggiungimento soddisfano le equazioni del primo passo, e le probabilità di raggiungimento sono la loro soluzione minima non negativa (@thm:first-step-analysis). Nella rovina del giocatore con $\rho = \frac{q}{p} \ne 1$, la probabilità di rovina da $i$ è $\frac{\rho^i - \rho^N}{1 - \rho^N}$ (@prop:gamblers-ruin).
- Uno stato è ricorrente se la catena vi ritorna con probabilità 1, e questo vale esattamente quando $\sum_n P^n(i, i) = \infty$ (@thm:recurrence-criterion). La ricorrenza è una proprietà di classe. La passeggiata aleatoria semplice su $\mathbb{Z}^d$ è ricorrente per $d \le 2$ e transitoria per $d \ge 3$ (@thm:polya-recurrence).
- Una distribuzione stazionaria $\pi$ soddisfa $\sum_i \pi(i) P(i, j) = \pi(j)$ per ogni $j$ (@def:stationary-distribution). Una catena finita e irriducibile ne ha esattamente una, e $\pi(i) = \frac{1}{\mathbb{E}_i[T_i]}$, il reciproco del tempo medio di ritorno (@thm:stationary-exists-unique).
- Per una catena finita, irriducibile e aperiodica, $d_{TV}(\mu P^n, \pi) \le C \alpha^n$ con $\alpha < 1$, per ogni legge iniziale $\mu$ (@thm:markov-convergence). La dimostrazione fa girare due copie della catena finché non si incontrano, e la disuguaglianza di accoppiamento maggiora la distanza con la probabilità che non si siano ancora incontrate (@lem:coupling-inequality).
- Il teorema ergodico: la frazione dei primi $n$ passi che una catena finita e irriducibile passa in $i$ converge a $\pi(i)$ con probabilità 1, anche per una catena periodica (@thm:markov-ergodic). Se $\pi(i) P(i, j) = \pi(j) P(j, i)$ per ogni $i, j$, allora $\pi$ è stazionaria e la catena è reversibile (@prop:detailed-balance-stationary). La passeggiata aleatoria su un grafo connesso ha $\pi(v) = \frac{\deg v}{2|E|}$, e il PageRank è la legge stazionaria di un navigatore casuale con fattore di smorzamento $0.85$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $P(i, j)$ | la probabilità di transizione $P(i, j)$ di una catena di Markov, la probabilità di un passo dallo stato $i$ allo stato $j$ | @sec:markov-property |
| $P^n(i, j)$ | la probabilità di transizione a $n$ passi $P^n(i, j)$, la probabilità di trovarsi in $j$ dopo $n$ passi da $i$ | @sec:markov-n-step |
| $\pi$ | una distribuzione stazionaria di una catena di Markov, una legge sugli stati con $\sum_i \pi(i) P(i, j) = \pi(j)$ | @sec:markov-stationary |
| $d_{TV}(\mu, \nu)$ | la distanza in variazione totale tra due leggi, la massima differenza delle probabilità di un evento | @sec:markov-convergence |
