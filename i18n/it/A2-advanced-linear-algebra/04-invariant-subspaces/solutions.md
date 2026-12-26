---
title: Soluzioni
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/solutions.md
source_hash: "e0a95266"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:inv-direct-sums
No. Il vettore $(1, 1, 0)$ sta nella somma delle prime due rette, quindi il criterio 3 non vale per $j = 3$. Anche il criterio 4 non vale: la somma delle tre rette è il piano $z = 0$, di dimensione $2$, non $3$. Due rette qualsiasi si incontrano solo in $0$, come nel @pit:inv-pairwise.
:::

::: answer chk:inv-projections
Sì: $P^2 = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix} = P$. La sua immagine è la retta per $(1, 0)$ e il suo nucleo è la retta per $(1, -1)$, quindi proietta sulla prima retta lungo la seconda. Non è ortogonale, perché $P^{\mathsf T} \neq P$ (@prop:inv-orthogonal-case).
:::

::: answer chk:inv-invariant
$\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}(1, 1) = (3, 3)$, quindi la retta è invariante: $(1, 1)$ è un autovettore. $\begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}(1, 1) = (3, 1)$ non sta sulla retta, quindi la retta non è invariante rispetto alla seconda matrice.
:::

::: answer chk:inv-block-triangular
$Ae_1 = (1, 0, 4)$, $Ae_2 = (2, 3, 5)$ e $Ae_3 = (0, 0, 6)$. Solo $\operatorname{span}(e_1, e_3)$ è invariante. Nella base $e_1, e_3, e_2$ la matrice è $\begin{bmatrix} 1 & 0 & 2 \\ 4 & 6 & 5 \\ 0 & 0 & 3 \end{bmatrix}$. Il blocco $\begin{bmatrix} 1 & 0 \\ 4 & 6 \end{bmatrix}$ ha autovalori $1$ e $6$, e il quoziente ha autovalore $3$. Quindi gli autovalori di $A$ sono $1$, $6$ e $3$.
:::

::: answer chk:inv-triangularization
Il suo polinomio caratteristico è $x^2 + 1$, che non si spezza su $\mathbb{R}$. Quindi non è triangolarizzabile su $\mathbb{R}$, per il @thm:inv-triangularization. Su $\mathbb{C}$ lo è, con $i$ e $-i$ sulla diagonale.
:::

::: answer chk:inv-commuting
Gli autospazi di $S$ sono le rette di $e_1$ ed $e_2$. Se $ST = TS$, entrambe le rette sono invarianti rispetto a $T$, quindi $Te_1$ è un multiplo di $e_1$ e $Te_2$ un multiplo di $e_2$: $T$ è diagonale. Ogni $T$ diagonale commuta con $S$. Quindi la risposta è: le matrici diagonali.
:::

## Esercizi

::: solution exr:inv-direct-test
1. Diretta: i tre vettori sono le colonne di una matrice triangolare con determinante $1$, quindi formano una base (criterio 5).
2. Non diretta: $\dim U + \dim W = 3 + 2 > 4$. L'intersezione è la retta per $(0, 0, 1, 1)$, quindi $(0, 0, 1, 1) = (0, 0, 1, 1) + 0 = 0 + (0, 0, 1, 1)$ si spezza in due modi.
3. Diretta: $1$, $x$ e $1 + x + x^2$ sono linearmente indipendenti, quindi formano una base di $\mathcal{P}_2$.
4. Diretta: una matrice con $A^{\mathsf T} = A$ e $A^{\mathsf T} = -A$ soddisfa $A = -A$, quindi $A = 0$. La somma è tutto lo spazio, perché $A = \tfrac{1}{2}(A + A^{\mathsf T}) + \tfrac{1}{2}(A - A^{\mathsf T})$.
:::

::: solution exr:inv-projection-along
1. $M = \begin{bmatrix} 1 & 1 \\ 2 & -1 \end{bmatrix}$ e $M^{-1} = \tfrac{1}{3}\begin{bmatrix} 1 & 1 \\ 2 & -1 \end{bmatrix}$. Per l'@eq:inv-oblique, $P = \tfrac{1}{3}\begin{bmatrix} 1 & 1 \\ 2 & 2 \end{bmatrix}$. Inoltre $P(1, -1) = 0$, $P(1, 2) = (1, 2)$ e $P^2 = P$.
2. Scrivi $v = p + t(1, 0, 0)$ con $p$ nel piano. La somma delle componenti di $p$ è $0$, quindi $t = v_1 + v_2 + v_3$ e $Pv = (-v_2 - v_3, v_2, v_3)$. Quindi $P = \begin{bmatrix} 0 & -1 & -1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$.
:::

::: solution exr:inv-diagonal-invariant
1. $De_j = d_j e_j$ sta nel sottospazio generato da $e_j$, quindi il sottospazio generato da qualsiasi sottoinsieme è invariante. Ci sono $2^3 = 8$ sottoinsiemi, dall'insieme vuoto (il sottospazio $\{0\}$) all'insieme intero.
2. Una retta invariante è generata da un autovettore (@prop:inv-eigen-line). Gli autovalori $1, 2, 3$ sono distinti, quindi ogni autospazio è una retta, e le rette invarianti sono i tre assi.
3. No: $D(1, 1, 0) = (1, 2, 0)$ non sta nel piano $x = y$.
4. Sia $U$ invariante. La dimostrazione del @lem:inv-restriction-diagonalizable mostra che $U = (U \cap E_1) \oplus (U \cap E_2) \oplus (U \cap E_3)$, dove $E_j$ è l'asse di $e_j$. Ogni $U \cap E_j$ è $\{0\}$ o l'asse, quindi $U$ è il sottospazio generato da un sottoinsieme di $\{e_1, e_2, e_3\}$.
:::

::: solution exr:inv-check-invariant
$Ae_1 = 2e_1$, quindi $\operatorname{span}(e_1)$ è invariante con restrizione $[2]$. $Ae_2 = (1, 2, 0)$ non è un multiplo di $e_2$, quindi $\operatorname{span}(e_2)$ non è invariante. $\operatorname{span}(e_1, e_2)$ è invariante, con restrizione $\begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$. $Ae_3 = 3e_3$, quindi $\operatorname{span}(e_3)$ è invariante con restrizione $[3]$. $A(1, 0, 1) = (2, 0, 3)$ non è un multiplo di $(1, 0, 1)$, quindi $\operatorname{span}(e_1 + e_3)$ non è invariante.
:::

::: solution exr:inv-rotation
1. La matrice di $R$ è a blocchi diagonali, con il blocco rotazione nel piano $xy$ e $1$ sull'asse $z$. Il suo polinomio caratteristico è $(x - 1)(x^2 - 2x\cos\theta + 1)$. Il fattore quadratico ha discriminante $4\cos^2\theta - 4 < 0$, quindi $1$ è l'unico autovalore reale. Il suo autospazio è $L$, poiché $R - I$ ha rango $2$.
2. Per il punto 1 e la @prop:inv-eigen-line, l'unica retta invariante è $L$. Il piano $L^\perp$ è invariante per l'@ex:inv-rotations. Sia $U$ un piano invariante con $U \neq L^\perp$. Due piani diversi per $0$ in $\mathbb{R}^3$ si incontrano in una retta, quindi $U \cap L^\perp$ è una retta, invariante per la @prop:inv-sum-intersection. Allora è $L$, ma $L$ non sta in $L^\perp$. Quindi non esiste un tale $U$.
3. Per $\theta = \pi$, $R = \operatorname{diag}(-1, -1, 1)$. Ogni retta del piano $xy$ è una retta di autovettori per $-1$, quindi ci sono molti più sottospazi invarianti: ogni retta di $L^\perp$, $L$, ogni piano che contiene $L$ e $L^\perp$.
:::

::: solution exr:inv-derivative
Ogni $\mathcal{P}_k$ è invariante per l'@ex:inv-derivative. Sia $U \neq \{0\}$ invariante e sia $p$ un polinomio di $U$ di grado massimo $k$. Allora $p, Dp, \dots, D^k p$ stanno in $U$, con gradi $k, k - 1, \dots, 0$. I polinomi di gradi diversi sono linearmente indipendenti, quindi questi $k + 1$ polinomi formano una base di $\mathcal{P}_k$, e $\mathcal{P}_k \subseteq U$. Ogni polinomio di $U$ ha grado al massimo $k$, quindi $U \subseteq \mathcal{P}_k$. Quindi $U = \mathcal{P}_k$.
:::

::: solution exr:inv-shift
1. $La = \lambda a$ significa $a_{k+1} = \lambda a_k$ per ogni $k$, quindi $a = a_0(1, \lambda, \lambda^2, \dots)$. Ogni $\lambda$ è un autovalore, con le successioni geometriche come autovettori.
2. Se $a$ soddisfa la regola, la soddisfa anche $La$, perché la regola per $La$ in $k$ è la regola per $a$ in $k + 1$. Le somme e i multipli conservano la regola, quindi $U$ è un sottospazio. Una successione di $U$ è determinata da $a_0$ e $a_1$, quindi $a \mapsto (a_0, a_1)$ è un isomorfismo da $U$ a $\mathbb{R}^2$, e $\dim U = 2$.
3. $Lf = (0, 1, 1, 2, \dots) = g$ e $Lg = (1, 1, 2, 3, \dots) = f + g$. Quindi $[L|_U] = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$, con polinomio caratteristico $x^2 - x - 1$ e autovalori $\tfrac{1}{2}(1 \pm \sqrt{5})$.
:::

::: solution exr:inv-quotient-matrix
1. La prima colonna è $e_1$, quindi $U$ è invariante, e per la @prop:inv-quotient-block la matrice di $A/U$ è $\begin{bmatrix} 4 & 5 \\ 6 & 7 \end{bmatrix}$. Per il @cor:inv-charpoly-factors, $\chi_A = (x - 1)(x^2 - 11x - 2)$.
2. $A(1, 1, 1) = (2, 2, 2)$, quindi $U$ è invariante, con autovalore $2$. Nella base $(1, 1, 1), e_2, e_3$: $Ae_2 = (1, 0, 1) = (1, 1, 1) - e_2$ e $Ae_3 = (1, 1, 0) = (1, 1, 1) - e_3$. Quindi la matrice di $A/U$ è $-I$, e gli autovalori di $A$ sono $2$, $-1$ e $-1$.
:::

::: solution exr:inv-projection-eigen
1. Se $Pv = \lambda v$ con $v \neq 0$, allora $\lambda v = Pv = P^2 v = \lambda^2 v$, quindi $\lambda^2 = \lambda$ e $\lambda$ è $0$ o $1$.
2. Per il @thm:inv-projection-correspondence, $V = \operatorname{im} P \oplus \ker P$. Ogni vettore non nullo di $\operatorname{im} P$ è un autovettore per $1$, e ogni vettore non nullo di $\ker P$ è un autovettore per $0$. Una base di $\operatorname{im} P$ seguita da una base di $\ker P$ dà la matrice $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$, con $r = \operatorname{rank} P$ uni.
3. Matrici simili hanno la stessa traccia, e la traccia della matrice diagonale è $r$.
:::

::: solution exr:inv-compute-oblique
1. I quattro vettori sono linearmente indipendenti, e il programma restituisce
$$ P = \frac{1}{2}\begin{bmatrix} 1 & -1 & 1 & 1 \\ -1 & 1 & 1 & 1 \\ 1 & -1 & 1 & 1 \\ -1 & 1 & 1 & 1 \end{bmatrix} . $$
Le colonne di $W$ vanno in $0$, le colonne di $U$ vanno in sé stesse, $P^2 = P$, e la traccia è $2 = \dim U$.
2. No: $p_{14} = \tfrac{1}{2}$ e $p_{41} = -\tfrac{1}{2}$, quindi $P^{\mathsf T} \neq P$.
3. Ora $(1, 0, 1, 0) + (0, 1, 0, 1) = (1, 1, 0, 0) + (0, 0, 1, 1)$, quindi $U \cap W$ contiene $(1, 1, 1, 1)$. La matrice $M$ è singolare, e la funzione restituisce l'errore `ErrNotComplement`.
:::

::: solution exr:inv-lean-kernel
Se $Tu = 0$, allora $T(Su) = S(Tu) = 0$, quindi $Su$ sta in $\ker T$. Se $v = Tx$, allora $Sv = STx = T(Sx)$ sta in $\operatorname{im} T$. Per l'esempio, sia $T = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, con $\ker T = \operatorname{span}(e_2)$, e $S = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$. Allora $Se_2 = e_1$ non sta in $\ker T$. Qui $ST = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix} \neq TS = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$.
:::

::: hint exr:inv-projection-family
Moltiplica $P_1 + \dots + P_k = I$ per $P_j$ per ottenere $P_j^2 = P_j$. Ogni $v$ è $P_1 v + \dots + P_k v$, quindi le immagini generano $V$. Se $v_1 + \dots + v_k = 0$ con $v_i = P_i x_i$, applica $P_j$: tutti i termini tranne $P_j v_j = v_j$ si annullano. Poi usa il criterio 2 del @thm:inv-direct-sum-many.
:::

::: hint exr:inv-real-odd
1. Il polinomio caratteristico ha grado dispari e coefficienti reali, quindi assume valori di entrambi i segni e ammette una radice reale. 2. L'autovettore è $(1, \omega^2, \omega)$. La sua parte reale e la sua parte immaginaria sono $(1, -\tfrac{1}{2}, -\tfrac{1}{2})$ e $(0, -\tfrac{\sqrt{3}}{2}, \tfrac{\sqrt{3}}{2})$. Essi generano il piano $x + y + z = 0$.
:::

::: hint exr:inv-quotient-diagonalizable
1. Per la dimostrazione del @lem:inv-restriction-diagonalizable, $U = (U \cap E_1) \oplus \dots \oplus (U \cap E_r)$. Scegli un complemento $W_l$ di $U \cap E_l$ dentro $E_l$, e sia $W = W_1 \oplus \dots \oplus W_r$. 2. Le classi laterali di una base di autovettori di $W$ formano una base di $V/U$ di autovettori di $T/U$. 3. Usa la matrice $3 \times 3$ con uni appena sopra la diagonale e zeri altrove, con $U = \operatorname{span}(e_1)$.
:::

::: hint exr:inv-triangularize-3
$\chi_A = (x - 2)^3$, e $A - 2I$ ha rango $1$. L'autospazio è il piano $x = y$, generato da $e_3$ e $(1, 1, 0)$. Con $Q = [\,e_3 \;\; (1, 1, 0) \;\; e_1\,]$, ottieni $Q^{-1} A Q = \begin{bmatrix} 2 & 0 & 1 \\ 0 & 2 & -1 \\ 0 & 0 & 2 \end{bmatrix}$.
:::

::: hint exr:inv-commuting-projections
$(PQ)^2 = PQPQ = P^2 Q^2 = PQ$. Per il nucleo, scrivi $v = (v - Qv) + Qv$. Per l'esempio, prendi $P = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ e la proiezione ortogonale $Q$ sulla retta per $(1, 1)$.
:::

::: hint exr:inv-common-eigenvector-family
Gli operatori di $\mathcal{F}$ generano un sottospazio dello spazio di tutti gli operatori, che ha dimensione finita. Prendi una base $T_1, \dots, T_r$ di questo sottospazio generato. Un autovettore comune di $T_1, \dots, T_r$ è un autovettore comune di ogni combinazione. Trovalo per induzione su $r$: un autospazio di $T_1$ è invariante rispetto a $T_2, \dots, T_r$, e questi commutano su di esso. Per la base triangolare, ripeti la dimostrazione della @prop:inv-simultaneous-triangular.
:::

::: hint exr:inv-nilpotent-chain
Sia $U \neq \{0\}$ invariante. Tra i vettori non nulli di $U$, scegli $u$ la cui prima componente non nulla sia in posizione $p$ minima. Allora $u, Su, \dots, S^{n-p} u$ hanno le loro prime componenti non nulle in $p, p + 1, \dots, n$, quindi sono linearmente indipendenti e generano $V_{n-p+1}$. Per la scelta di $p$, $U \subseteq V_{n-p+1}$. Per $\operatorname{diag}(0, 0, 1)$, prendi le rette di $e_1$ ed $e_3$.
:::
