---
title: Esercizi
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/exercises.md
source_hash: "6b8783ba"
translator: agent
reviewed_by: ""
---

::: exercise exr:inv-direct-test {level=1}
Decidi se ogni somma è diretta. Se non lo è, trova un vettore non nullo che si spezza in due modi.

1. Le rette di $\mathbb{R}^3$ per $(1, 0, 0)$, $(0, 1, 0)$ e $(1, 1, 1)$.
2. In $\mathbb{R}^4$, il sottospazio $U$ dei vettori con $x_1 = x_2$ e il sottospazio $W = \operatorname{span}((1, 0, 0, 0), (0, 0, 1, 1))$.
3. In $\mathcal{P}_2$, le rette per $1$, per $x$ e per $1 + x + x^2$.
4. Nello spazio delle matrici reali $2 \times 2$, le matrici simmetriche e le matrici con $A^{\mathsf T} = -A$.
:::

::: exercise exr:inv-projection-along {level=1}
1. Trova la matrice della proiezione di $\mathbb{R}^2$ sulla retta per $(1, 2)$ lungo la retta per $(1, -1)$. Verifica che $P^2 = P$.
2. Trova la matrice della proiezione di $\mathbb{R}^3$ sul piano $x + y + z = 0$ lungo la retta per $(1, 0, 0)$.
:::

::: exercise exr:inv-diagonal-invariant {level=1}
Sia $D = \operatorname{diag}(1, 2, 3)$ che agisce su $\mathbb{R}^3$.

1. Dimostra che il sottospazio generato da ogni sottoinsieme di $\{e_1, e_2, e_3\}$ è invariante rispetto a $D$. Quanti sono questi sottospazi?
2. Trova tutte le rette invarianti di $D$.
3. Il piano $x = y$ è invariante rispetto a $D$?
4. Usa il @lem:inv-restriction-diagonalizable per dimostrare che $D$ non ha altri sottospazi invarianti oltre quelli del punto 1.
:::

::: exercise exr:inv-check-invariant {level=1}
Sia $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$. Quali di questi sottospazi sono invarianti rispetto ad $A$: $\operatorname{span}(e_1)$, $\operatorname{span}(e_2)$, $\operatorname{span}(e_1, e_2)$, $\operatorname{span}(e_3)$, $\operatorname{span}(e_1 + e_3)$? Per ciascuno di quelli invarianti, trova la matrice della restrizione.
:::

::: exercise exr:inv-rotation {level=2}
Sia $R$ la rotazione di $\mathbb{R}^3$ attorno all'asse $z$, chiamato $L$, di un angolo $\theta$ con $0 < \theta < \pi$.

1. Dimostra che l'unico autovalore reale di $R$ è $1$, con autospazio $L$.
2. Dimostra che gli unici sottospazi invarianti di $R$ sono $\{0\}$, $L$, il piano $L^\perp$ e $\mathbb{R}^3$. Per un piano $U \neq L^\perp$, considera $U \cap L^\perp$.
3. Che cosa cambia quando $\theta = \pi$?
:::

::: exercise exr:inv-derivative {level=2}
Sia $D$ la derivazione su $\mathcal{P}_n$. Dimostra che i sottospazi invarianti di $D$ sono $\{0\}$ e $\mathcal{P}_0, \mathcal{P}_1, \dots, \mathcal{P}_n$. Parti da un polinomio di grado massimo in un sottospazio invariante $U$.
:::

::: exercise exr:inv-shift {level=2}
Sia $L$ l'operatore di shift a sinistra $L(a_0, a_1, a_2, \dots) = (a_1, a_2, a_3, \dots)$ sullo spazio delle successioni reali.

1. Dimostra che ogni numero reale $\lambda$ è un autovalore di $L$, e trova i suoi autovettori.
2. Dimostra che le successioni con $a_{k+2} = a_{k+1} + a_k$ per ogni $k$ formano un sottospazio invariante $U$ di dimensione $2$.
3. Trova la matrice di $L|_U$ nella base $f = (1, 0, 1, 1, 2, \dots)$, $g = (0, 1, 1, 2, 3, \dots)$, e i suoi autovalori.
:::

::: exercise exr:inv-quotient-matrix {level=2}
1. Sia $A = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 6 & 7 \end{bmatrix}$ e $U = \operatorname{span}(e_1)$. Trova la matrice di $A/U$ nella base $e_2 + U$, $e_3 + U$, e scomponi in fattori il polinomio caratteristico di $A$.
2. Sia $A = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$ e $U = \operatorname{span}((1, 1, 1))$. Dimostra che $U$ è invariante, trova la matrice di $A/U$ nella base $e_2 + U$, $e_3 + U$, e trova gli autovalori di $A$.
:::

::: exercise exr:inv-projection-eigen {level=2}
Sia $P$ una proiezione su uno spazio $V$ di dimensione $n$.

1. Dimostra che ogni autovalore di $P$ è $0$ oppure $1$.
2. Dimostra che $P$ è diagonalizzabile, con matrice diagonale $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$.
3. Su $\mathbb{R}$, dimostra che la traccia di $P$ è uguale al suo rango.
:::

::: exercise exr:inv-compute-oblique {level=2 compute=true}
Siano $U = \operatorname{span}((1, 0, 1, 0), (0, 1, 0, 1))$ e $W = \operatorname{span}((1, 1, 0, 0), (0, 0, 1, -1))$ in $\mathbb{R}^4$.

1. Usa l'@alg:inv-oblique-projection, oppure la funzione `Oblique` di `examples/A2/proj`, per trovare la proiezione $P$ su $U$ lungo $W$. Verifica che $P^2 = P$, che $P$ è $0$ su $W$ e che la traccia di $P$ è $2$.
2. $P$ è una proiezione ortogonale?
3. Sostituisci il secondo vettore di $W$ con $(0, 0, 1, 1)$. Che cosa riporta l'algoritmo e perché?
:::

::: exercise exr:inv-lean-kernel {level=2 lean=true}
Siano $S$ e $T$ operatori su $V$ con $ST = TS$. Dimostra che $\ker T$ e $\operatorname{im} T$ sono invarianti rispetto a $S$. Dai un esempio di operatori $S$ e $T$ su $\mathbb{R}^2$ che non commutano e per i quali $\ker T$ non è invariante rispetto a $S$.
:::

::: lean exr:inv-lean-kernel
:::

::: exercise exr:inv-projection-family {level=3}
Siano $P_1, \dots, P_k$ operatori su $V$ con $P_i P_j = 0$ per $i \neq j$ e $P_1 + \dots + P_k = I$. Dimostra che ogni $P_j$ è una proiezione, che $V = \operatorname{im} P_1 \oplus \dots \oplus \operatorname{im} P_k$, e che $P_j$ è la proiezione su $\operatorname{im} P_j$ lungo la somma delle altre immagini. Questo è il viceversa della @prop:inv-projection-family, e per $k = 2$ è il @thm:inv-projection-correspondence.
:::

::: exercise exr:inv-real-odd {level=3}
1. Dimostra che ogni operatore su uno spazio reale di dimensione dispari ha un autovettore.
2. Sia $A = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$. Trova un autovettore complesso per l'autovalore $\omega = e^{2\pi i/3}$, e usa la dimostrazione della @prop:inv-real-invariant per trovare un piano invariante di $A$. Quale piano è?
:::

::: exercise exr:inv-quotient-diagonalizable {level=3}
Sia $T$ diagonalizzabile su uno spazio di dimensione finita $V$, e sia $U$ invariante rispetto a $T$.

1. Dimostra che $U$ ammette un complemento $W$ che è anch'esso invariante rispetto a $T$.
2. Dimostra che $T/U$ è diagonalizzabile.
3. Mostra con un esempio che entrambe le affermazioni non valgono per un operatore triangolarizzabile ma non diagonalizzabile.
:::

::: exercise exr:inv-triangularize-3 {level=3}
Sia $A = \begin{bmatrix} 1 & 1 & 0 \\ -1 & 3 & 0 \\ 1 & -1 & 2 \end{bmatrix}$. Dimostra che $2$ è l'unico autovalore, trova il suo autospazio, e dimostra che $A$ non è diagonalizzabile. Poi trova una $Q$ invertibile tale che $Q^{-1} A Q$ sia triangolare superiore.
:::

::: exercise exr:inv-commuting-projections {level=3}
Siano $P$ e $Q$ proiezioni su $V$ con $PQ = QP$. Dimostra che $PQ$ è una proiezione con immagine $\operatorname{im} P \cap \operatorname{im} Q$ e nucleo $\ker P + \ker Q$. Mostra con un esempio in $\mathbb{R}^2$ che $PQ$ può non essere una proiezione quando $PQ \neq QP$.
:::

::: exercise exr:inv-common-eigenvector-family {level=4 source=axler2024}
Sia $\mathcal{F}$ un insieme di operatori su uno spazio complesso $V \neq \{0\}$ di dimensione finita, eventualmente infinito come insieme, con $ST = TS$ per ogni $S, T$ in $\mathcal{F}$. Dimostra che tutti gli operatori di $\mathcal{F}$ hanno un autovettore comune. Deduci che esiste una base di $V$ che li triangolarizza tutti contemporaneamente.
:::

::: exercise exr:inv-nilpotent-chain {level=4 source=roman2008}
Sia $S$ lo shift dell'@ex:inv-shift su $F^n$, e sia $V_j$ il sottospazio dei vettori le cui prime $n - j$ componenti sono $0$, quindi $\dim V_j = j$. Dimostra che $V_0, V_1, \dots, V_n$ sono gli unici sottospazi invarianti di $S$. Quindi i sottospazi invarianti formano una catena, e due qualsiasi sono contenuti uno nell'altro. Dimostra che l'operatore $\operatorname{diag}(0, 0, 1)$ su $F^3$ ha due sottospazi invarianti nessuno dei quali contiene l'altro.
:::
