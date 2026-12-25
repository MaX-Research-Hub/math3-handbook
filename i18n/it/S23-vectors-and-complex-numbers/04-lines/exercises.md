---
title: Esercizi
source: content/S23-vectors-and-complex-numbers/04-lines/exercises.md
source_hash: "9f87997a"
translator: agent
reviewed_by: ""
---

::: exercise exr:line-points-on {level=1}
La retta $\ell$ ha equazione vettoriale $\mathbf{r} = (2, -1) + t(3, 2)$.

(a) Trova i punti di $\ell$ corrispondenti a $t = 0$, $t = 1$ e $t = -2$.

(b) Il punto $(8, 3)$ appartiene a $\ell$? Il punto $(5, 2)$ appartiene a $\ell$?
:::

::: exercise exr:line-through-two {level=1}
Siano $A = (1, 4)$ e $B = (3, -2)$. Scrivi un'equazione vettoriale e le equazioni parametriche della retta $AB$. Quale valore di $t$ dà il punto medio di $AB$? Quale punto corrisponde a $t = 2$?
:::

::: exercise exr:line-normal-read {level=1}
Per la retta $2x - 5y = 7$, determina un vettore normale, un vettore direzione e un punto. Scrivi poi un'equazione vettoriale della retta.
:::

::: exercise exr:line-to-normal-form {level=1}
Scrivi ciascuna retta nella forma $n_1 x + n_2 y = c$.

(a) $\mathbf{r} = (1, 2) + t(3, -1)$

(b) $\mathbf{r} = (0, -2) + t(1, 4)$
:::

::: exercise exr:line-parallel-perp {level=1}
Sono date quattro rette: $\ell_1$ è $\mathbf{r} = (0, 1) + t(2, 3)$, $\ell_2$ è $3x - 2y = 5$, $\ell_3$ è $\mathbf{r} = (4, 0) + t(-3, 2)$ e $\ell_4$ è $2x + 3y = 1$. Quali coppie sono parallele e quali sono perpendicolari?
:::

::: exercise exr:line-distance-compute {level=1}
(a) Calcola la distanza dal punto $(1, 2)$ alla retta $5x - 12y = 6$.

(b) Calcola la distanza dall'origine alla retta $x + y = 4$.
:::

::: exercise exr:line-meet-compute {level=2}
Trova il punto d'incontro delle rette $\mathbf{r} = (1, 0) + t(1, 2)$ e $\mathbf{r} = (0, 5) + s(1, -1)$ e verifica che appartenga a entrambe.
:::

::: exercise exr:line-same-or-not {level=2}
Sia $\ell$ la retta $\mathbf{r} = (1, 1) + t(2, -1)$. Per ciascuna retta stabilisci se coincide con $\ell$, se è parallela a $\ell$ e distinta, o se incontra $\ell$ in un punto.

(a) $\mathbf{r} = (5, -1) + s(-4, 2)$

(b) $\mathbf{r} = (3, 1) + s(-4, 2)$

(c) $\mathbf{r} = (3, 1) + s(1, 1)$
:::

::: exercise exr:line-angle-compute {level=2}
Dimostra che l'angolo tra due rette è l'angolo tra i loro vettori normali, preso al massimo di $90^\circ$. Trova poi l'angolo tra le rette $x - 2y = 3$ e $3x + y = 1$.
:::

::: exercise exr:line-ship-speed {level=2}
Una nave lascia il punto $(2, -1)$ alle 12:00 e ogni ora si sposta del vettore $(3, 4)$, in km.

(a) Dove si trova la nave alle 14:30?

(b) Qual è la sua velocità, in km/h?

(c) La costa è la retta $y = 11$. Quando e dove la nave la raggiunge?

(d) Scrivi un'equazione vettoriale della rotta in cui il parametro sia la distanza percorsa, in km.
:::

::: exercise exr:line-foot-compute {level=2}
Trova il piede della perpendicolare da $P = (5, 0)$ alla retta $\mathbf{r} = (0, 1) + t(1, 1)$. Calcola la distanza da $P$ alla retta in due modi: con il piede e con il @thm:distance-point-line.
:::

::: exercise exr:line-parallel-distance {level=2}
(a) Calcola la distanza tra le rette parallele $3x + 4y = 2$ e $3x + 4y = 17$, cioè la distanza da un punto di una retta all'altra.

(b) Dimostra che la distanza tra le rette $n_1 x + n_2 y = c_1$ e $n_1 x + n_2 y = c_2$ è $|c_1 - c_2| / \lVert \mathbf{n} \rVert$.
:::

::: exercise exr:line-reflect {level=2}
L'immagine simmetrica $P'$ di un punto $P$ rispetto a una retta è il punto con lo stesso piede $F$ e tale che $\overrightarrow{FP'} = -\overrightarrow{FP}$. Trova l'immagine simmetrica di $P = (5, 0)$ rispetto alla retta $x - y = -1$.
:::

::: exercise exr:line-two-ships {level=3}
Due navi si muovono con velocità costante. Al tempo $t$, in ore dopo mezzogiorno, la nave 1 si trova in $(0, 0) + t(3, 1)$ e la nave 2 in $(6, -2) + t(1, 3)$, in km.

(a) Le rotte si intersecano? Se sì, dove?

(b) Le navi si incontrano?

(c) Quando le navi sono più vicine tra loro e a quale distanza minima?
:::

::: exercise exr:line-bisectors {level=3}
Trova tutti i punti che hanno la stessa distanza dalla retta $3x + 4y = 12$ e dall'asse $x$. Dimostra che formano due rette e che queste due rette sono perpendicolari.
:::

::: exercise exr:line-triangle-area {level=3}
(a) Calcola l'area del triangolo di vertici $A = (1, 1)$, $B = (5, 2)$ e $C = (2, 6)$, come semiprodotto della base $AB$ per la distanza da $C$ alla retta $AB$.

(b) Dimostra che un triangolo con $\overrightarrow{AB} = (u_1, u_2)$ e $\overrightarrow{AC} = (v_1, v_2)$ ha area $\tfrac{1}{2}|u_1 v_2 - u_2 v_1|$.
:::

::: exercise exr:line-sides {level=3}
Due punti $P$ e $Q$ che non stanno su una retta $\ell$ si dicono dalla stessa parte di $\ell$ quando il segmento $PQ$ non incontra $\ell$. Sia $\ell$ la retta $\mathbf{n} \cdot \mathbf{r} = c$. Dimostra che $P$ e $Q$ si trovano dalla stessa parte di $\ell$ se e solo se i numeri $\mathbf{n} \cdot \mathbf{p} - c$ e $\mathbf{n} \cdot \mathbf{q} - c$ hanno lo stesso segno.
:::

::: exercise exr:line-perp-bisector {level=3}
Siano $A$ e $B$ due punti distinti. Dimostra che i punti $P$ tali che $PA = PB$ formano la retta
$$ 2(\mathbf{b} - \mathbf{a}) \cdot \mathbf{r} = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2, $$
che passa per il punto medio di $AB$ ed è perpendicolare ad $AB$. Trova questa retta per $A = (1, 2)$ e $B = (5, 4)$.
:::

::: exercise exr:bisectors-meet {level=4 source=coxeter1967}
Dimostra che gli assi dei tre lati di un triangolo $ABC$ passano per un punto $M$ e che la circonferenza di centro $M$ passante per $A$ passa anche per $B$ e $C$. Trova $M$ per $A = (0, 0)$, $B = (4, 0)$ e $C = (0, 2)$.
:::

## Parliamone

1. Una retta può essere data mediante un'equazione vettoriale o mediante un'equazione $n_1 x + n_2 y = c$. Per quali esercizi di questo capitolo è più adatta ciascuna forma? Fate un elenco in coppia.
2. Spiega a un amico, con un disegno e senza formule, perché i numeri 3 e 4 in $3x + 4y = 12$ danno una direzione che attraversa la retta e non la segue.
3. Due navi le cui rotte si incrociano non per forza si incontrano. Che cosa deve calcolare chi sta al radar per segnalare il pericolo di collisione, e perché il punto d'incontro delle due rotte non basta?
4. Progetto: sulla mappa di una città, scegli una strada rettilinea e una casa vicina. Sovrapponi una griglia alla mappa, scrivi la strada come equazione vettoriale e calcola la distanza minima dalla casa alla strada. Misurala sulla mappa e confronta.
