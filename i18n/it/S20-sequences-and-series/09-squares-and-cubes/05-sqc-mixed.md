---
title: "Nuove somme da somme vecchie"
source: content/S20-sequences-and-series/09-squares-and-cubes/05-sqc-mixed.md
source_hash: "d9fa7986"
translator: agent
reviewed_by: ""
---

Ora conosciamo tre somme: $T_n = \sum k$, $P_n = \sum k^2$ e $C_n = \sum k^3$. Con le regole del Capitolo 6, queste danno la somma di qualsiasi termine che sia un polinomio in $k$ di grado minore o uguale a 3. Sviluppa il termine, spezza la somma e sostituisci le formule.

## Prodotti di vicini

::: proposition prop:sqc-neighbours (Prodotti di vicini)
Per ogni numero intero $n \ge 1$,
$$ 1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1) = \frac{n(n + 1)(n + 2)}{3}. $$
:::

::: proof
Poiché $k(k + 1) = k^2 + k$, la @prop:sig-add dà
$$ \sum_{k=1}^{n} k(k + 1) = P_n + T_n = \frac{n(n + 1)(2n + 1)}{6} + \frac{3n(n + 1)}{6} = \frac{n(n + 1)(2n + 4)}{6} = \frac{n(n + 1)(n + 2)}{3}. $$
:::

La formula è facile da ricordare. La somma dei prodotti di due vicini è il prodotto di tre vicini diviso per 3. Allo stesso modo, la somma $1 + 2 + \dots + n$ dei numeri singoli è il prodotto di due vicini, $n(n + 1)$, diviso per 2. L'@exr:sqc-three-neighbours tratta il caso successivo.

::: example ex:sqc-odd-squares (I quadrati dispari)
Calcola $1^2 + 3^2 + 5^2 + \dots + (2n - 1)^2$. Sviluppa $(2k - 1)^2 = 4k^2 - 4k + 1$. Per le regole,
$$ \sum_{k=1}^{n} (2k - 1)^2 = 4P_n - 4T_n + n = \frac{2n(n + 1)(2n + 1)}{3} - 2n(n + 1) + n. $$
Raccogliamo il fattore $\frac{n}{3}$: la parentesi è $2(n + 1)(2n + 1) - 6(n + 1) + 3 = 4n^2 - 1$. Quindi la somma è $\frac{n(2n - 1)(2n + 1)}{3}$. Per $n = 3$: $1 + 9 + 25 = 35 = \frac{3 \cdot 5 \cdot 7}{3}$.
:::

C'è un secondo modo. I quadrati dispari fino a $(2n - 1)^2$ sono tutti i quadrati fino a $(2n)^2$ tranne i quadrati pari, e i quadrati pari sono $(2k)^2 = 4k^2$. Quindi la somma è $P_{2n} - 4P_n$. Per $n = 3$: $P_6 - 4P_3 = 91 - 56 = 35$.

## Pile a base triangolare

Anche le palle di cannone e le arance possono formare una pila i cui strati sono triangoli. Lo strato superiore è una palla. Lo strato sotto è un triangolo di 3 palle, poi 6, poi 10. Lo strato numero $k$ è un triangolo di $T_k$ palle (@fig:sqc-tetra). La pila ha la forma di un tetraedro, una piramide con quattro facce triangolari.

::: figure fig:sqc-tetra {fig=s20-sqc-tetra width=0.6}
I quattro strati di una pila triangolare a 4 strati, visti dall'alto. Contengono 1, 3, 6 e 10 palle, quindi la pila contiene 20 palle.
:::

::: definition def:sqc-tetrahedral (Numero tetraedrico)
Per un numero intero $n \ge 1$, l'$n$-esimo **numero tetraedrico** è
$$ \mathrm{Te}_n = T_1 + T_2 + \dots + T_n = \sum_{k=1}^{n} \frac{k(k + 1)}{2}. $$
È il numero di palle in una pila di $n$ strati in cui lo strato numero $k$ è un triangolo di $T_k$ palle.
:::

I primi numeri tetraedrici sono 1, 4, 10, 20, 35, 56. Ognuno è una somma di [[triangle-number|numeri triangolari]].

::: proposition prop:sqc-tetrahedral (I numeri tetraedrici)
Per ogni numero intero $n \ge 1$, $\mathrm{Te}_n = \frac{n(n + 1)(n + 2)}{6}$.
:::

::: proof
Ogni termine è metà di un prodotto di vicini, $T_k = \frac12 k(k + 1)$. Per la @prop:sig-factor e la @prop:sqc-neighbours, $\mathrm{Te}_n = \frac12 \cdot \frac{n(n + 1)(n + 2)}{3}$.
:::

::: example ex:sqc-tetra-pile (Una pila di 12 strati)
Ana costruisce una pila triangolare di arance con 12 strati. Lo strato inferiore contiene $T_{12} = 78$ arance, e la pila contiene $\mathrm{Te}_{12} = \frac{12 \cdot 13 \cdot 14}{6} = 364$ arance. Una piramide quadrata di 12 strati ne contiene $P_{12} = 650$.
:::

## Pile quadrate da pile triangolari

Uno strato quadrato di $k$ per $k$ palle si divide lungo una diagonale in un triangolo di $T_k$ palle e un triangolo di $T_{k-1}$ palle, come nella @fig:sqc-split-layers. È la @prop:gau-neighbours: $k^2 = T_k + T_{k-1}$, con $T_0 = 0$.

::: figure fig:sqc-split-layers {fig=s20-sqc-split-layers width=0.6}
Gli strati quadrati di 1, 4, 9 e 16 palle. Le palle scure sulla diagonale e sotto formano un triangolo di $T_k$ palle, e le palle chiare formano un triangolo di $T_{k-1}$ palle.
:::

::: proposition prop:sqc-two-piles (Una piramide quadrata da due pile triangolari)
Per ogni numero intero $n \ge 2$, $P_n = \mathrm{Te}_n + \mathrm{Te}_{n-1}$.
:::

::: proof
Per la @prop:gau-neighbours, $P_n = \sum_{k=1}^{n} \left(T_k + T_{k-1}\right) = \sum_{k=1}^{n} T_k + \sum_{k=1}^{n} T_{k-1}$. La prima somma è $\mathrm{Te}_n$. Nella seconda somma il termine per $k = 1$ è $T_0 = 0$, e gli altri termini sono $T_1, \dots, T_{n-1}$, quindi è $\mathrm{Te}_{n-1}$.
:::

Quindi una piramide quadrata di palle è composta da due pile triangolari, una con uno strato in meno dell'altra. Per esempio, $P_4 = 30 = 20 + 10 = \mathrm{Te}_4 + \mathrm{Te}_3$. Le formule lo confermano, perché per la @prop:sqc-tetrahedral
$$ \frac{n(n + 1)(n + 2)}{6} + \frac{(n - 1)n(n + 1)}{6} = \frac{n(n + 1)\left((n + 2) + (n - 1)\right)}{6} = \frac{n(n + 1)(2n + 1)}{6}. $$

::: check chk:sqc-mixed
1. Calcola $1 \cdot 2 + 2 \cdot 3 + \dots + 10 \cdot 11$.
2. Calcola $\mathrm{Te}_{10}$ e verifica che $\mathrm{Te}_{10} - \mathrm{Te}_9 = T_{10}$.
3. Calcola $\sum_{k=1}^{10} (k^2 - 2k)$.
4. Una piramide quadrata ha 9 strati. Quante palle contiene? Scrivi il numero come somma di due numeri tetraedrici.
:::
