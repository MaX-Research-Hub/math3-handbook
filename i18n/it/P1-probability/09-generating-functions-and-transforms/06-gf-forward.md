---
title: Uno sguardo in avanti
source: content/P1-probability/09-generating-functions-and-transforms/06-gf-forward.md
source_hash: "55ca40eb"
translator: agent
reviewed_by: ""
---

La fgm limita anche le code di una legge. Sia $t > 0$. L'evento $\{X \ge a\}$ coincide con l'evento $\{e^{tX} \ge e^{ta}\}$, e il @thm:markov-inequality applicato alla variabile positiva $e^{tX}$ dà
$$ \mathbb{P}(X \ge a) \le e^{-ta} M_X(t) , \qquad t > 0 . $$
La maggiorazione vale per ogni $t > 0$, quindi possiamo scegliere il $t$ che la rende minima. Questa è la maggiorazione di Chernoff, e il Capitolo 10 la studia.

::: example ex:gf-chernoff (Esempio: una coda di una legge binomiale)
Sia $X \sim \operatorname{Bin}(100, \frac12)$, il numero di teste in 100 lanci di una moneta equilibrata, e prendi $a = 75$. Qui $M_X(t) = \big( \frac{1 + e^t}{2} \big)^{100}$. La derivata di $\log\big( e^{-75 t} M_X(t) \big)$ è nulla dove $e^t = 3$, e questo $t$ dà la maggiorazione $2^{100} / 3^{75} \approx 2.08 \times 10^{-6}$. Per confronto, il @thm:chebyshev-inequality dà $\mathbb{P}(|X - 50| \ge 25) \le 25 / 25^2 = 0.04$, mentre il valore esatto di $\mathbb{P}(X \ge 75)$ è circa $2.82 \times 10^{-7}$.
:::

La maggiorazione di Chebyshev usa solo la varianza e decresce come $1/a^2$. La maggiorazione di Chernoff usa tutti i momenti attraverso la fgm e, per la legge binomiale, decresce esponenzialmente in $a$.

La fgm ha un difetto: può essere infinita, come per la legge di Cauchy. Il Capitolo 6 di P3 sostituisce il numero reale $t$ con il numero immaginario $it$ e studia $\mathbb{E}[e^{itX}]$, la funzione caratteristica. Poiché $|e^{itx}| = 1$, è finita per ogni legge, determina la legge e trasforma le somme di variabili indipendenti in prodotti. Il Capitolo 11 usa le fgm per dimostrare il teorema del limite centrale per le leggi che hanno una fgm vicino a 0, e P3 usa le funzioni caratteristiche per dimostrarlo per tutte le leggi a varianza finita.

::: check chk:gf-forward
1. Sia $X \sim \operatorname{Poisson}(1)$. Usa la maggiorazione con $t = \log 4$ per dimostrare che $\mathbb{P}(X \ge 4) \le e^3 / 256 \approx 0.078$.
2. Perché la maggiorazione di Chernoff non si può usare per la legge di Cauchy?
:::
