---
title: Una conica
source: content/G7-algebraic-varieties/02-projective-varieties/01-pvar-opening.md
source_hash: "9e8827c8"
translator: agent
reviewed_by: ""
---

## Tre piani e un cono

Consideriamo prima i numeri reali, così possiamo disegnare. Il cono $K$ di equazione $x^2 + y^2 = z^2$ è unione di rette per l'origine $0$: se $(x, y, z)$ soddisfa l'equazione, la soddisfa anche $(\lambda x, \lambda y, \lambda z)$ per ogni $\lambda$. Taglialo con tre piani.

- Il piano $z = 1$ dà la circonferenza $x^2 + y^2 = 1$.
- Il piano $y = 1$ dà l'iperbole $z^2 - x^2 = 1$.
- Il piano $z = y + 1$ è parallelo alla retta di $K$ per $(0, 1, 1)$. Lì $x^2 = z^2 - y^2 = (z - y)(z + y) = 2y + 1$, che è una parabola nelle coordinate $x$ e $y$.

Ora unisci ogni punto di una curva a $0$. Si ottiene una retta del cono.

::: proposition prop:pvar-three-views (Tre punti di vista su un cono) {lean="none: the bijections from the circle, the parabola and the hyperbola onto the lines of the real cone are a computation in R^3 that Mathlib does not state"}
Sia $\mathcal{L}$ l'insieme delle rette per $0$ sul cono reale $x^2 + y^2 = z^2$.

1. Unire un punto a $0$ è una biiezione dalla circonferenza a $\mathcal{L}$.
2. È una biiezione dalla parabola a $\mathcal{L}$ privata di una retta, la retta per $(0, 1, 1)$.
3. È una biiezione dall'iperbole a $\mathcal{L}$ privata di due rette, quelle per $(1, 0, 1)$ e $(-1, 0, 1)$.
:::

::: proof
Sia $E$ uno dei tre piani, di equazione $\ell(x, y, z) = 1$, dove $\ell$ è la forma lineare $z$, $z - y$ oppure $y$. Una retta per $0$ e $v \ne 0$ incontra $E$ nei punti $\lambda v$ con $\lambda\ell(v) = 1$. Ce n'è uno quando $\ell(v) \ne 0$, e non ce n'è nessuno quando $\ell(v) = 0$. Dobbiamo quindi trovare le rette di $K$ con $\ell = 0$. Se $z = 0$, allora $x^2 + y^2 = 0$, quindi $x = y = 0$ e non c'è nessuna retta di questo tipo. Se $z = y$, allora $x^2 = 0$, e la retta è quella per $(0, 1, 1)$. Se $y = 0$, allora $x^2 = z^2$, il che dà le rette per $(1, 0, 1)$ e $(-1, 0, 1)$.
:::

Possiamo anche scrivere l'applicazione dalla parabola alla circonferenza. Il punto della parabola con prima coordinata $x$ ha $y = (x^2 - 1)/2$ e $z = y + 1 = (x^2 + 1)/2$. Dividi per $z$ per raggiungere il piano $z = 1$:
$$ x \longmapsto \left( \frac{2x}{x^2 + 1}, \, \frac{x^2 - 1}{x^2 + 1} \right) . $$ {#eq:pvar-circle}
Quando $x$ cresce senza limite in una delle due direzioni, questo punto tende a $(0, 1)$, il punto mancante. I due rami della parabola sono i suoi due lati.

## Rette parallele che si incontrano

La stessa idea aiuta anche con le rette. Due rette distinte in un piano si incontrano in un punto, a meno che non siano parallele. Poni il piano all'altezza $z = 1$ nello spazio e unisci ogni retta a $0$. Una retta diventa un piano passante per $0$, e due piani distinti per $0$ si incontrano sempre in una retta (@fig:pvar-parallel).

::: figure fig:pvar-parallel {fig=g7-pvar-parallel width=0.75}
Le rette $y = 0$ e $y = 1$ nel piano $z = 1$, e i piani che le uniscono a $0$. I due piani si incontrano nella retta tratteggiata, che è orizzontale e non incontra il piano $z = 1$. Questa retta tratteggiata è il punto all'infinito comune delle due rette parallele.
:::

::: example ex:pvar-parallel (Dove si incontrano le rette parallele)
Le rette $y = mx + b$ e $y = mx + c$ con $b \ne c$ generano i piani $y = mx + bz$ e $y = mx + cz$ per $0$. Sottrai: $(b - c)z = 0$, quindi $z = 0$ e $y = mx$. I piani si incontrano nella retta per $(1, m, 0)$. Dipende dalla pendenza $m$ e non da $b$ e $c$. Quindi tutte le rette con la stessa pendenza hanno in comune un punto all'infinito, e rette con pendenze diverse hanno punti all'infinito diversi.
:::

Una retta orizzontale per $0$ è un punto che il piano $z = 1$ non mostra. Se aggiungiamo questi punti al piano, due rette distinte si incontrano sempre in esattamente un punto. La parabola e l'iperbole si chiudono e diventano la stessa curva della circonferenza.

Un disegno reale nasconde dei punti. Il cono $K$ non ha alcuna retta reale con $z = 0$, ma su $\mathbb{C}$ ne ha due, le rette per $(1, i, 0)$ e $(1, -i, 0)$. Quindi su $\mathbb{C}$ la circonferenza e l'iperbole perdono due punti, e la parabola ne perde uno. Il numero di punti mancanti è il numero di zeri di un'equazione di secondo grado, e la parabola è il caso di uno zero doppio.

::: check chk:pvar-opening
1. Quale punto della circonferenza unitaria dà l'@eq:pvar-circle per $x = 0$ e quale per $x = 1$?
2. Trova il punto all'infinito della retta $2x + 3y = 5$, come retta per $0$ nello spazio.
3. Quale piano $\ell = 1$ della @prop:pvar-three-views dà la circonferenza unitaria, e quali rette del cono non incontra su $\mathbb{C}$?
:::
