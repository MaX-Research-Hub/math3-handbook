---
title: Operatori che commutano
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/06-inv-commuting.md
source_hash: "132f8158"
translator: agent
reviewed_by: ""
---

Due operatori $S$ e $T$ su $V$ commutano quando $ST = TS$. I polinomi in un operatore commutano e, nella meccanica quantistica, due grandezze possono essere misurate contemporaneamente esattamente quando i loro operatori commutano. Questa sezione mostra che gli operatori che commutano condividono sottospazi invarianti e poi condividono autovettori e basi triangolari.

::: proposition prop:inv-commuting-eigenspaces (Operatori che commutano preservano i sottospazi l'uno dell'altro)
Sia $ST = TS$. Allora $\ker S$, $\operatorname{im} S$ e ogni autospazio di $S$ sono invarianti rispetto a $T$.
:::

::: proof
Se $Su = 0$, allora $S(Tu) = T(Su) = T0 = 0$, quindi $Tu$ sta in $\ker S$. Se $v = Sx$, allora $Tv = TSx = S(Tx)$ sta in $\operatorname{im} S$. L'autospazio di $S$ relativo a $\lambda$ è $\ker(S - \lambda I)$ e $S - \lambda I$ commuta con $T$. Quindi la prima parte si applica a esso.
:::

::: lean prop:inv-commuting-eigenspaces
:::

La @fig:inv-commuting-eigenspaces mostra un esempio: un autospazio di $A$ che è un piano, portato in sé stesso da una matrice $B$ con $AB = BA$.

::: figure fig:inv-commuting-eigenspaces {fig=a2-inv-commuting-eigenspaces width=0.6}
$A = \operatorname{diag}(1, 1, 2)$ ha l'autospazio $E$, il piano $z = 0$, relativo all'autovalore $1$. Una matrice $B$ che commuta con $A$ manda ogni vettore $u$ di $E$ in un vettore $Bu$ di $E$. Qui $B$ ruota il piano di $60^\circ$ e dilata l'asse $z$ del fattore $\tfrac{3}{2}$.
:::

::: proposition prop:inv-common-eigenvector (Un autovettore comune) {lean="none: Mathlib has the joint generalized eigenspaces of commuting operators, but not a common eigenvector of two commuting operators with split characteristic polynomials"}
Sia $V \neq \{0\}$ di dimensione finita su $F$ e siano $S$ e $T$ operatori che commutano su $V$ i cui polinomi caratteristici si spezzano su $F$. Allora $S$ e $T$ hanno un autovettore comune. Su $\mathbb{C}$ ciò vale per ogni coppia di operatori che commutano.
:::

::: proof
Il polinomio caratteristico di $S$ ha una radice $\lambda$ in $F$, quindi l'autospazio $E$ di $S$ relativo a $\lambda$ non è $\{0\}$. Per la @prop:inv-commuting-eigenspaces esso è invariante rispetto a $T$. Per il @cor:inv-charpoly-factors il polinomio caratteristico di $T|_E$ divide quello di $T$, quindi si spezza, e $T|_E$ ha un autovettore $v$ in $E$. Allora $Tv = \mu v$ e $Sv = \lambda v$ perché $v$ sta in $E$.
:::

::: proposition prop:inv-simultaneous-triangular (Triangolarizzazione simultanea) {lean="none: the statement uses triangularizable operators, which Mathlib does not have"}
Siano $S$ e $T$ operatori che commutano su uno spazio $V$ con $1 \leq \dim V < \infty$ e i cui polinomi caratteristici si spezzano su $F$. Allora esiste una base di $V$ che dà sia a $S$ sia a $T$ matrici triangolari superiori.
:::

::: proof
Segui la dimostrazione del @thm:inv-triangularization, con un autovettore comune $v_1$ preso dalla @prop:inv-common-eigenvector. La retta $U = \operatorname{span}(v_1)$ è invariante rispetto a entrambi. Gli operatori quoziente commutano, perché $(S/U)(T/U)(v + U) = STv + U = TSv + U = (T/U)(S/U)(v + U)$. I loro polinomi caratteristici si spezzano, per il @cor:inv-charpoly-factors. Quindi per induzione esiste una base $c_2, \dots, c_n$ di $V/U$ che triangolarizza entrambi. Solleviamola a $v_2, \dots, v_n$ come in quella dimostrazione.
:::

Per gli operatori diagonalizzabili possiamo dire di più. Per prima cosa, la restrizione mantiene la diagonalizzabilità.

::: lemma lem:inv-restriction-diagonalizable (Restrizioni di operatori diagonalizzabili) {lean="none: Mathlib has the restriction of a semisimple operator, but no diagonalizable operators in the sense of a basis of eigenvectors"}
Sia $T$ diagonalizzabile su uno spazio $V$ di dimensione finita e sia $U$ invariante rispetto a $T$. Allora $T|_U$ è diagonalizzabile.
:::

::: proof
Siano $\mu_1, \dots, \mu_r$ gli autovalori distinti di $T$, con autospazi $E_1, \dots, E_r$, per cui $V = E_1 \oplus \dots \oplus E_r$ per l'@ex:inv-eigenspace-sum. Prendiamo $u$ in $U$ e scriviamo $u = x_1 + \dots + x_r$ con $x_l$ in $E_l$. Fissiamo $i$ e applichiamo il prodotto degli operatori $T - \mu_l I$ su tutti i $l \neq i$. Questo prodotto manda $x_l$ in $0$ per $l \neq i$ e manda $x_i$ in $c_i x_i$, dove $c_i$ è il prodotto dei numeri $\mu_i - \mu_l$ al variare di $l \neq i$. Quindi l'immagine di $u$ è $c_i x_i$. Il sottospazio $U$ è invariante rispetto a ogni $T - \mu_l I$ per la @prop:inv-sum-intersection, quindi anche rispetto al loro prodotto, e $c_i x_i$ sta in $U$. Poiché $c_i \neq 0$, $x_i$ sta in $U$. Quindi $U = (U \cap E_1) + \dots + (U \cap E_r)$ e questa somma è diretta per il criterio 2 del @thm:inv-direct-sum-many. Una base di ogni $U \cap E_l$ è formata da autovettori, e l'unione di queste basi forma una base di $U$ costituita da autovettori di $T|_U$.
:::

::: theorem thm:inv-simultaneous-diagonal (Diagonalizzazione simultanea) {lean="none: Mathlib has no diagonalizable operators in the sense of a basis of eigenvectors, so no common basis of eigenvectors of two of them"}
Siano $S$ e $T$ operatori diagonalizzabili su uno spazio $V$ di dimensione finita. Esiste una base di $V$ costituita da autovettori sia di $S$ sia di $T$ esattamente quando $ST = TS$.
:::

::: proof
Se una base dà a entrambi matrici diagonali, queste matrici commutano, quindi $ST = TS$. Ora supponi $ST = TS$ e sia $V = E_1 \oplus \dots \oplus E_r$ la decomposizione negli autospazi di $S$. Ogni $E_l$ è invariante rispetto a $T$ per la @prop:inv-commuting-eigenspaces. Per il @lem:inv-restriction-diagonalizable, $E_l$ ha una base di autovettori di $T$. Ognuno di essi è anche un autovettore di $S$, perché appartiene a $E_l$. Per il criterio 5 del @thm:inv-direct-sum-many, l'unione di queste basi forma una base di $V$.
:::

::: example ex:inv-commuting-pair (Due matrici che commutano)
Sia $S = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ e $T = \begin{bmatrix} a & b \\ b & a \end{bmatrix}$. Entrambi i prodotti $ST$ e $TS$ valgono $\begin{bmatrix} b & a \\ a & b \end{bmatrix}$. Gli autovettori $(1, 1)$ e $(1, -1)$ di $S$, con autovalori $1$ e $-1$, sono anche autovettori di $T$, con autovalori $a + b$ e $a - b$.
:::

::: pitfall pit:inv-not-every-eigenvector (Un autovettore comune, non ogni autovettore)
Se $ST = TS$, un autovettore di $S$ non è necessariamente un autovettore di $T$. L'identità $I$ commuta con ogni $T$ e ogni vettore non nullo è un autovettore di $I$. Le proposizioni danno un autovettore comune, oppure una base comune, non di più. Nella dimostrazione del @thm:inv-simultaneous-diagonal bisogna scegliere con cura la base all'interno di ogni autospazio di $S$.
:::

I risultati si estendono a qualsiasi famiglia di operatori che commutano a coppie (@exr:inv-common-eigenvector-family). Il Capitolo 9 introduce un prodotto scalare e rende la base comune ortonormale.

::: check chk:inv-commuting
Quali matrici $T$ di dimensione $2 \times 2$ commutano con $S = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$? Usa la @prop:inv-commuting-eigenspaces.
:::
