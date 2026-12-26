---
title: Valutazione di un operatore
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/02-minp-evaluation.md
source_hash: "3896752f"
translator: agent
reviewed_by: ""
---

D'ora in poi, $V$ è uno spazio vettoriale su $F$ di dimensione finita $n \geq 1$, e $T$ è un operatore su $V$. Possiamo sommare operatori, moltiplicarli per scalari e comporli. Quindi possiamo inserire $T$ in un polinomio.

::: definition def:minp-evaluation (Polinomio di un operatore)
Sia $p(x) = a_0 + a_1 x + \dots + a_m x^m$ un polinomio su $F$. L'operatore
$$ p(T) = a_0 I + a_1 T + a_2 T^2 + \dots + a_m T^m $$
è il **polinomio dell'operatore** $T$ dato da $p$. Qui $T^k$ è $T$ composto con sé stesso $k$ volte, e $T^0 = I$. Per una matrice $A$ di dimensione $n \times n$, la matrice $p(A)$ è definita nello stesso modo.
:::

::: lean def:minp-evaluation
:::

Il termine costante diventa $a_0 I$, non $a_0$. Per $p(x) = x^2 - 5x - 2$ e la matrice $A$ della pagina iniziale, $p(A) = A^2 - 5A - 2I = 0$. Se $[T]$ è la matrice di $T$ in una base, allora $p(T)$ ha matrice $p([T])$, perché somme, multipli scalari e prodotti di operatori corrispondono alle stesse operazioni sulle loro matrici.

::: proposition prop:minp-evaluation (La valutazione conserva somme e prodotti)
Per polinomi $p$ e $q$ su $F$ e uno scalare $c$:
$$ (p + q)(T) = p(T) + q(T), \qquad (cp)(T) = c\,p(T), \qquad (pq)(T) = p(T)\,q(T). $$
In particolare, $p(T)$ e $q(T)$ commutano.
:::

::: proof
Le prime due regole valgono perché i coefficienti di $p + q$ e $cp$ sono $a_i + b_i$ e $c a_i$. Per il prodotto, entrambi i membri sono lineari in $p$ e in $q$ per le prime due regole. Basta quindi verificare il caso $p = x^i$ e $q = x^j$, dove entrambi i membri sono $T^{i+j}$. Poiché $pq = qp$, si ha $p(T) q(T) = (pq)(T) = (qp)(T) = q(T) p(T)$.
:::

::: lean prop:minp-evaluation
:::

La proposizione ci permette di scomporre. Per esempio $T^2 - 5T + 6I = (T - 2I)(T - 3I) = (T - 3I)(T - 2I)$, come per i numeri. Ma in generale gli operatori non commutano: $p(S, T)$ per due operatori $S$ e $T$ non soddisfa queste regole. La dimostrazione usa solo potenze di un unico operatore, e questi commutano.

::: corollary cor:minp-kernel-invariant (Nuclei di polinomi in T)
Per ogni polinomio $p$, i sottospazi $\ker p(T)$ e $\operatorname{im} p(T)$ sono invarianti per $T$ e per ogni operatore che commuta con $T$.
:::

::: proof
Se $ST = TS$, allora $S$ commuta con ogni potenza di $T$, quindi con $p(T)$. Per il Capitolo 4 (@prop:inv-commuting-eigenspaces), un operatore lascia invarianti il nucleo e l'immagine di ogni operatore con cui commuta.
:::

::: lean cor:minp-kernel-invariant
:::

L'autospazio $E_\lambda = \ker(T - \lambda I)$ è il caso $p = x - \lambda$. La maggior parte dei sottospazi invarianti in questa parte del libro sono nuclei di polinomi in $T$.

## Autovettori e polinomi

Su un autovettore, un polinomio in $T$ agisce come un numero.

::: proposition prop:minp-eigen-poly (Polinomi su autovettori)
Se $Tv = \lambda v$, allora $p(T)v = p(\lambda) v$ per ogni polinomio $p$.
:::

::: proof
Per induzione, $T^k v = \lambda^k v$: $T^{k+1} v = T(\lambda^k v) = \lambda^k Tv = \lambda^{k+1} v$. Allora $p(T)v = \sum a_k T^k v = \sum a_k \lambda^k v = p(\lambda) v$.
:::

::: lean prop:minp-eigen-poly
:::

Quindi se $T$ ha una base di autovettori $v_1, \dots, v_n$ con autovalori $\lambda_1, \dots, \lambda_n$, allora $p(T)$ ha gli stessi autovettori, con autovalori $p(\lambda_1), \dots, p(\lambda_n)$ (@fig:minp-functional-calculus). In forma matriciale, $A = SDS^{-1}$ con $D$ diagonale dà
$$ p(A) = S\,p(D)\,S^{-1}, \qquad p(D) = \operatorname{diag}(p(\lambda_1), \dots, p(\lambda_n)). $$
La prima identità vale per ogni $S$ invertibile e ogni $D$, perché $(SDS^{-1})^k = SD^kS^{-1}$.

::: figure fig:minp-functional-calculus {fig=a2-minp-functional-calculus width=0.9}
La matrice $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ha autovettori $(1, 1)$ e $(1, -1)$, con autovalori $3$ e $1$. Per $p(x) = x^2 - 3x + 1$, la matrice $p(A)$ ha gli stessi autovettori, con autovalori $p(3) = 1$ e $p(1) = -1$. A sinistra: una circonferenza e la sua immagine tramite $A$. A destra: la stessa circonferenza e la sua immagine tramite $p(A)$.
:::

Lo stesso vale per una matrice triangolare. Gli elementi diagonali di un prodotto di matrici triangolari superiori sono i prodotti degli elementi diagonali. Quindi se $A$ è triangolare superiore con diagonale $\lambda_1, \dots, \lambda_n$, allora $p(A)$ è triangolare superiore con diagonale $p(\lambda_1), \dots, p(\lambda_n)$. Con la forma triangolare del Capitolo 4 (@thm:inv-triangularization), si ottiene il risultato seguente.

::: proposition prop:minp-spectral-mapping (Autovalori di p(T)) {lean="none: Mathlib has the spectral mapping theorem for polynomials over an algebraically closed field, but not the characteristic polynomial of p(T)"}
Supponiamo che il polinomio caratteristico di $T$ si spezzi, cioè $\chi_T = (x - \lambda_1) \cdots (x - \lambda_n)$. Allora il polinomio caratteristico di $p(T)$ è $(x - p(\lambda_1)) \cdots (x - p(\lambda_n))$. In particolare, gli autovalori di $p(T)$ sono i numeri $p(\lambda)$ al variare degli autovalori $\lambda$ di $T$.
:::

::: proof
Scegliamo una base in cui $T$ ha matrice triangolare superiore $A$ con diagonale $\lambda_1, \dots, \lambda_n$. Allora $p(A)$ è triangolare superiore con diagonale $p(\lambda_1), \dots, p(\lambda_n)$, e il polinomio caratteristico di una matrice triangolare è il prodotto dei fattori $x - a_{ii}$.
:::

::: example ex:minp-nilpotent-shift (La derivazione e lo shift)
1. Sia $D$ la derivazione sullo spazio $\mathcal{P}_{n-1}$ dei polinomi di grado al massimo $n - 1$. Ogni derivazione abbassa il grado, quindi $D^n = 0$ ma $D^{n-1} x^{n-1} = (n-1)!$, che non è $0$ su $\mathbb{Q}$, $\mathbb{R}$ o $\mathbb{C}$. Quindi $p(D) = 0$ per $p = x^n$, e per nessun polinomio $x^k$ con $k < n$.
2. Sia $N$ lo shift su $F^n$, con $Ne_1 = 0$ e $Ne_j = e_{j-1}$ per $j \geq 2$. La sua matrice ha uni subito sopra la diagonale. Allora $N^k e_j = e_{j-k}$ per $j > k$ e $N^k e_j = 0$ altrimenti. Quindi $N^n = 0$ e $N^{n-1} e_n = e_1 \neq 0$.
:::

::: check chk:minp-evaluation
Sia $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$ e $p(x) = x^2 - 3x$. Calcola $p(A)$ in due modi: da $A^2$, e come $A(A - 3I)$.
:::
