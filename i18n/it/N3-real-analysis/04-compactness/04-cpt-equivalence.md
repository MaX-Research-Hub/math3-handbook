---
title: Tre forme di compattezza sono una
source: content/N3-real-analysis/04-compactness/04-cpt-equivalence.md
source_hash: "e88d48a8"
translator: agent
reviewed_by: ""
---

Ora abbiamo tre proprietà di un insieme $K$ di uno spazio metrico: compatto, sequenzialmente compatto, e completo e totalmente limitato. Questa sezione dimostra che sono la stessa cosa. Un altro strumento fa da ponte tra ricoprimenti e successioni: un numero che misura quanto margine lascia un ricoprimento aperto.

::: definition def:cpt-lebesgue-number (Numero di Lebesgue)
Sia $\mathcal{U}$ un ricoprimento aperto di un insieme $K$ di uno spazio metrico. Un numero $\delta > 0$ è un **numero di Lebesgue** di $\mathcal{U}$ quando per ogni $x \in K$ la palla $B(x, \delta)$ sta dentro qualche elemento di $\mathcal{U}$.
:::

::: lean def:cpt-lebesgue-number
:::

Ogni numero positivo più piccolo è di nuovo un numero di Lebesgue. Un ricoprimento può non averne. Il ricoprimento di $(0, 1]$ con gli intervalli $(1/n, 2)$ non ne ha nessuno: la palla $B(x, \delta)$ attorno a un punto $x < \delta$ contiene punti vicini a $0$ e non sta in nessun $U_n$.

::: theorem thm:cpt-lebesgue-number (Lemma del numero di Lebesgue)
Sia $K$ un insieme sequenzialmente compatto di uno spazio metrico $X$. Allora ogni ricoprimento aperto di $K$ ha un numero di Lebesgue.
:::

::: proof
Sia $\mathcal{U}$ un ricoprimento aperto di $K$ senza numero di Lebesgue. Allora per ogni $n$ il numero $1/n$ non funziona, quindi esiste un punto $x_n \in K$ la cui palla $B(x_n, 1/n)$ non sta in nessun elemento di $\mathcal{U}$. Una sottosuccessione $(x_{n_k})$ converge a un punto $x \in K$. Scegliamo un elemento $U$ di $\mathcal{U}$ con $x \in U$ e un $r > 0$ con $B(x, r) \subseteq U$.

Scegliamo $k$ tale che $d(x_{n_k}, x) < r/2$ e $1/n_k < r/2$. Per $y \in B(x_{n_k}, 1/n_k)$, la disuguaglianza triangolare dà $d(y, x) < 1/n_k + r/2 < r$. Quindi $B(x_{n_k}, 1/n_k) \subseteq B(x, r) \subseteq U$, il che contraddice la scelta di $x_{n_k}$.
:::

::: lean thm:cpt-lebesgue-number
:::

La @fig:cpt-lebesgue-number mostra un numero di Lebesgue di un ricoprimento di un rettangolo. Il programma che lo disegna calcola, per ogni punto $x$ di una griglia fitta di $K$, il numero $\max_i (r_i - |x - c_i|)$, dove $U_i$ è il disco di centro $c_i$ e raggio $r_i$. La palla di questo raggio centrata in $x$ sta nel disco migliore. Il minimo di questi numeri su $K$ è il più grande numero di Lebesgue, ed è circa $0.14$.

::: figure fig:cpt-lebesgue-number {fig=n3-cpt-lebesgue-number width=0.75}
Un rettangolo $K$ coperto da quattro dischi aperti $U_1, \dots, U_4$. Il più grande numero di Lebesgue $\delta$ di questo ricoprimento è il valore minimo su $K$ della profondità di un punto dentro il disco che lo contiene meglio. Il cerchio piccolo è la palla $B(x, \delta)$ attorno al punto $x$ dove questa profondità è minima. Sta dentro $U_2$, disegnato in colore, e ne tocca il bordo.
:::

## Il teorema principale

::: theorem thm:cpt-sequential-equivalence (Tre forme di compattezza)
Per un sottoinsieme $K$ di uno spazio metrico $X$, le seguenti proprietà sono equivalenti.

1. $K$ è compatto.
2. $K$ è sequenzialmente compatto.
3. $K$ è completo nella metrica indotta ed è totalmente limitato.
:::

::: proof
*(1) implica (2).* Sia $(x_n)$ una successione in $K$ e supponiamo che nessuna sottosuccessione converga a un punto di $K$. Per il @lem:cpt-cluster, ogni $y \in K$ ha una palla $B(y, r_y)$ che contiene $x_n$ solo per un numero finito di $n$. Queste palle formano un ricoprimento aperto di $K$. Un sottoricoprimento finito di palle $B(y_1, r_1), \dots, B(y_m, r_m)$ contiene $x_n$ solo per un numero finito di $n$ in totale. Ma ogni $x_n$ sta in $K$, quindi in una di queste palle, e gli indici $n$ sono infiniti. Questa è una contraddizione.

*(2) implica (3).* Per la @prop:cpt-sequential-complete, $K$ è completo. Supponiamo che $K$ non sia totalmente limitato. Per la @prop:cpt-net-inside, per qualche $\varepsilon > 0$ nessun insieme finito di punti di $K$ è una $\varepsilon$-rete di $K$. La scelta golosa alla fine della @sec:cpt-totally-bounded dà allora una successione in $K$ i cui termini hanno distanze a due a due almeno $\varepsilon$. Nessuna sottosuccessione è una successione di Cauchy, quindi nessuna sottosuccessione converge. Questa contraddice (2).

*(3) implica (2).* Sia $(x_n)$ una successione in $K$. Un numero finito di palle di raggio $1$ copre $K$, quindi una di esse, $B_1$, contiene $x_n$ per ogni $n$ in un insieme infinito $N_1$ di indici. Un numero finito di palle di raggio $\tfrac12$ copre $K$. Quindi una di esse, $B_2$, contiene $x_n$ per ogni $n$ in un insieme infinito $N_2 \subseteq N_1$. Procedendo così, si trovano palle $B_k$ di raggio $1/k$ e insiemi infiniti $N_1 \supseteq N_2 \supseteq \cdots$ con $x_n \in B_k$ per $n \in N_k$. Scegliamo $n_1 < n_2 < \cdots$ con $n_k \in N_k$. Per $j, k \ge m$, sia $n_j$ che $n_k$ stanno in $N_m$, quindi $x_{n_j}$ e $x_{n_k}$ stanno in $B_m$ e $d(x_{n_j}, x_{n_k}) < 2/m$. Quindi $(x_{n_k})$ è una successione di Cauchy in $K$, e converge in $K$ poiché $K$ è completo.

*(2) implica (1).* Sia $\mathcal{U}$ un ricoprimento aperto di $K$. Per il @thm:cpt-lebesgue-number il ricoprimento ha un numero di Lebesgue $\delta$. Per la parte già dimostrata e per la @prop:cpt-net-inside, $K$ ha una $\delta$-rete finita $\{ s_1, \dots, s_m \}$ di punti di $K$. Ogni palla $B(s_j, \delta)$ sta dentro qualche elemento $U_j$ di $\mathcal{U}$. Poiché le palle coprono $K$, anche $U_1, \dots, U_m$ lo coprono.
:::

::: lean thm:cpt-sequential-equivalence
:::

La dimostrazione che (3) implica (2) è la bisezione di N1 in una nuova forma. Lì, un intervallo veniva dimezzato e si teneva la metà con infiniti termini. Qui, si tiene una palla di raggio $1/k$ con infiniti termini. La completezza di $K$ sostituisce la completezza di $\mathbb{R}$.

In uno spazio completo $X$, un sottoinsieme è completo esattamente quando è chiuso, per il @thm:cmpl-closed-subspace. Questo dà una forma del teorema spesso più facile da verificare.

::: corollary cor:cpt-closed-totally-bounded (Insiemi compatti di uno spazio completo)
In uno spazio metrico completo, un insieme è compatto esattamente quando è chiuso e totalmente limitato.
:::

::: lean cor:cpt-closed-totally-bounded
:::

Quindi in uno spazio completo, «compatto» e «chiuso e limitato» differiscono solo per il divario tra limitato e totalmente limitato. La @sec:cpt-heine-borel usa questo fatto in $\mathbb{R}^m$ e in $\ell^2$.

## Conseguenze

L'equivalenza ci permette di passare liberamente tra ricoprimenti e successioni. Ecco tre conseguenze. Ciascuna è facile con una delle forme e più difficile con le altre.

::: proposition prop:cpt-separable (Gli spazi compatti sono separabili)
Ogni spazio metrico compatto $K$ è separabile.
:::

::: proof
Per il teorema, $K$ è totalmente limitato. Per ogni $n \ge 1$ scegliamo una $(1/n)$-rete finita $S_n$ di punti di $K$, per la @prop:cpt-net-inside. L'unione $D = \bigcup_n S_n$ è numerabile. Ogni palla $B(x, r)$ di $K$ contiene un punto di $S_n$ per $1/n < r$, quindi $D$ è denso in $K$.
:::

::: lean prop:cpt-separable
:::

Quindi uno spazio che non è separabile, come $\ell^\infty$ per il @thm:mtop-linf-not-separable, non è compatto. Una seconda conseguenza è una forma del teorema dell'intersezione di Cantor senza i diametri, dimostrata nella @sec:cpt-products.

La terza conseguenza riguarda le distanze. Un insieme non vuoto e compatto $K$ ha due punti alla distanza $\operatorname{diam} K$. Scegliamo $x_n, y_n \in K$ con $d(x_n, y_n) \to \operatorname{diam} K$, che è finito poiché $K$ è limitato. Passiamo a una sottosuccessione lungo la quale $x_n \to x$, e poi a un'altra sottosuccessione lungo la quale $y_n \to y$. Per la disuguaglianza triangolare, $|d(x_n, y_n) - d(x, y)| \le d(x_n, x) + d(y_n, y)$, quindi $d(x, y) = \operatorname{diam} K$. Allo stesso modo, per un insieme non vuoto e compatto $K$ e un punto $p$ esiste un punto di $K$ più vicino a $p$. Il Capitolo 5 deriva entrambi i fatti da un teorema sulle funzioni continue su insiemi compatti.

::: check chk:cpt-equivalence
1. Quale passaggio della dimostrazione che (1) implica (2) non funziona per la successione $x_n = n$ in $\mathbb{R}$? Trova il ricoprimento aperto che la dimostrazione costruisce.
2. Trova un numero di Lebesgue del ricoprimento di $[0, 1]$ dato dai due intervalli $[0, \tfrac23)$ e $(\tfrac13, 1]$, che sono aperti in $[0, 1]$.
3. Dai uno spazio metrico che è completo e limitato ma non compatto, e uno che è totalmente limitato ma non compatto.
:::
