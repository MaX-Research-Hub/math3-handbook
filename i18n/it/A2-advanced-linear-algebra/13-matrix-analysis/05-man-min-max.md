---
title: Autovalori di matrici hermitiane
source: content/A2-advanced-linear-algebra/13-matrix-analysis/05-man-min-max.md
source_hash: "df9e1d75"
translator: agent
reviewed_by: ""
---

Per una matrice hermitiana le risposte dell'ultima sezione diventano precise. Gli autovalori sono reali per il @thm:cip-self-adjoint-real, quindi possiamo ordinarli, e scriviamo $\lambda_1(A) \ge \lambda_2(A) \ge \dots \ge \lambda_n(A)$. Lo strumento è il quoziente di Rayleigh di A1, ora con il prodotto scalare complesso:
$$ R_A(x) = \frac{\langle x, Ax \rangle}{\langle x, x \rangle}, \qquad x \ne 0 . $$
Per il @thm:spec-complex, $A$ ha una base ortonormale di autovettori $u_1, \dots, u_n$ con $A u_i = \lambda_i u_i$. Scriviamo $x = \sum_i c_i u_i$. Allora
$$ R_A(x) = \frac{\sum_i \lambda_i |c_i|^2}{\sum_i |c_i|^2} , $$ {#eq:man-rayleigh-average}
una media pesata degli autovalori. Questo dà $\lambda_n \le R_A(x) \le \lambda_1$, come nel @thm:rayleigh. Il teorema successivo trova ogni $\lambda_k$ nello stesso modo.

::: theorem thm:man-courant-fischer (Courant e Fischer) {lean="none: Mathlib has the largest and the smallest eigenvalue as extremes of the Rayleigh quotient, but not the min-max formula for each eigenvalue"}
Sia $A$ una matrice hermitiana $n \times n$ e $1 \le k \le n$. Allora
$$ \lambda_k(A) = \max_{\dim S = k} \; \min_{x \in S, \, x \ne 0} R_A(x) = \min_{\dim S = n - k + 1} \; \max_{x \in S, \, x \ne 0} R_A(x) , $$ {#eq:man-courant-fischer}
dove $S$ varia tra i sottospazi di $\mathbb{C}^n$ della dimensione data.
:::

::: proof
Sia $S$ di dimensione $k$, e sia $T$ il sottospazio generato da $u_k, \dots, u_n$, di dimensione $n - k + 1$. Poiché $k + (n - k + 1) > n$, i due sottospazi si intersecano in un vettore $x \ne 0$. Per questo $x$ solo $\lambda_k, \dots, \lambda_n$ hanno peso nell'@eq:man-rayleigh-average, quindi $R_A(x) \le \lambda_k$. Quindi il minimo su ogni $S$ è al massimo $\lambda_k$. Per $S$ uguale al sottospazio generato da $u_1, \dots, u_k$, ogni $x \in S$ ha $R_A(x) \ge \lambda_k$, quindi il massimo è $\lambda_k$. La seconda forma segue nello stesso modo, oppure dalla prima forma per $-A$, poiché $\lambda_k(-A) = -\lambda_{n - k + 1}(A)$.
:::

Il teorema descrive $\lambda_k$ senza gli autovettori, e così confronta gli autovalori di matrici diverse. Il primo risultato è la disuguaglianza di H. Weyl del 1912 [@weyl1912].

::: corollary cor:man-weyl (Weyl) {lean="none: the proof needs the Courant-Fischer formula, which Mathlib does not have"}
Siano $A$ ed $E$ matrici hermitiane $n \times n$. Per ogni $k$,
$$ \lambda_k(A) + \lambda_n(E) \le \lambda_k(A + E) \le \lambda_k(A) + \lambda_1(E) . $$
Quindi $|\lambda_k(A + E) - \lambda_k(A)| \le \lVert E \rVert_2$.
:::

::: proof
Per ogni $x \ne 0$, $R_{A + E}(x) = R_A(x) + R_E(x)$ e $\lambda_n(E) \le R_E(x) \le \lambda_1(E)$. Sostituiamo questi limiti nella prima forma dell'@eq:man-courant-fischer. Per l'ultimo enunciato, $\lVert E \rVert_2$ è il più grande $|\lambda_i(E)|$, poiché $E$ è normale.
:::

Quindi gli autovalori di una matrice hermitiana si spostano al massimo della grandezza della variazione, e il $k$-esimo autovalore si sposta nel $k$-esimo autovalore. Questa è la forma hermitiana di Bauer e Fike con un accoppiamento degli autovalori. A1 ha dimostrato una disuguaglianza analoga per i valori singolari nel @lem:weyl-singular, e l'@exr:man-weyl-general dà la forma generale per gli autovalori.

Il secondo risultato confronta $A$ con una sottomatrice principale, cioè ciò che resta dopo aver cancellato alcune righe e le stesse colonne.

::: corollary cor:man-interlacing (Interlacciamento di Cauchy) {lean="none: the proof needs the Courant-Fischer formula, which Mathlib does not have"}
Sia $A$ una matrice hermitiana $n \times n$, e sia $B$ la matrice $(n - 1) \times (n - 1)$ che resta dopo aver cancellato la riga $i$ e la colonna $i$. Allora
$$ \lambda_1(A) \ge \lambda_1(B) \ge \lambda_2(A) \ge \lambda_2(B) \ge \dots \ge \lambda_{n - 1}(B) \ge \lambda_n(A) . $$
:::

::: proof
Sia $W$ il sottospazio degli $x \in \mathbb{C}^n$ con $x_i = 0$. Cancelliamo la componente $i$ di uno di questi $x$ per ottenere $y \in \mathbb{C}^{n - 1}$. Allora $R_B(y) = R_A(x)$. Quindi $\lambda_k(B)$ è il max-min dell'@eq:man-courant-fischer sui sottospazi di $W$ di dimensione $k$. Il massimo su tutti i sottospazi di dimensione $k$ è maggiore o uguale, quindi $\lambda_k(B) \le \lambda_k(A)$. La forma min-max di $\lambda_k(B)$ prende i sottospazi di $W$ di dimensione $(n - 1) - k + 1 = n - k$. Su tutti i sottospazi di $\mathbb{C}^n$ di dimensione $n - k$ il min-max è $\lambda_{k + 1}(A)$, quindi $\lambda_k(B) \ge \lambda_{k + 1}(A)$.
:::

Applichiamo il corollario più volte. Gli autovalori delle sottomatrici principali di guida $A_1, A_2, \dots, A_n = A$ formano allora lo schema della @fig:man-interlacing, in cui ogni riga riempie i vuoti della riga superiore. Il metodo di Lanczos del Capitolo 14 incontra questo schema durante l'esecuzione.

::: figure fig:man-interlacing {fig=a2-man-interlacing width=0.95}
Gli autovalori delle sottomatrici principali di guida $A_k$, di ordine $k$, di una matrice simmetrica $A$ di dimensione $5 \times 5$, una riga per ogni $k$. Ogni autovalore di $A_{k-1}$ è compreso tra due autovalori consecutivi di $A_k$ (linee tratteggiate). L'autovalore massimo cresce da $a_{11} = 2$ a $5.79$, e il minimo scende da $2$ a $-0.69$.
:::

::: check chk:man-min-max
1. Una matrice hermitiana $3 \times 3$ ha autovalori $5$, $2$ e $-1$. Che cosa puoi dire degli autovalori di una sottomatrice principale $2 \times 2$?
2. Ogni elemento di una matrice reale simmetrica $E$ ha modulo al massimo $0.01$, ed $E$ è $10 \times 10$. Limita la variazione di ogni autovalore di una matrice simmetrica $A$ quando si aggiunge $E$.
3. Dimostra che $a_{ii} \le \lambda_1(A)$ per ogni elemento diagonale di una matrice hermitiana $A$.
:::
