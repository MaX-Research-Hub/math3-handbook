---
title: Esercizi
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/exercises.md
source_hash: "1d6e1120"
translator: agent
reviewed_by: ""
---

::: exercise exr:minp-divide {level=1}
1. Dividi $x^5 - 3x^3 + x + 2$ per $x^2 - 1$ su $\mathbb{Q}$.
2. Trova $\gcd(x^4 + x^3 + 2x^2 + x + 1, \; x^3 - 1)$ su $\mathbb{Q}$ con l'algoritmo di Euclide, e i polinomi $s$ e $t$ tali che $s a + t b = \gcd(a, b)$.
3. Dividi $x^3 + x + 1$ per $x + 1$ su $\mathbb{F}_2$.
:::

::: exercise exr:minp-small-matrices {level=1}
Trova il polinomio minimo di ciascuna matrice e confrontalo con il polinomio caratteristico.
$$ \begin{bmatrix} 3 & 0 \\ 0 & 3 \end{bmatrix}, \quad \begin{bmatrix} 3 & 1 \\ 0 & 3 \end{bmatrix}, \quad \begin{bmatrix} 1 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}. $$
:::

::: exercise exr:minp-inverse {level=1}
Sia $A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \end{bmatrix}$. Trova $\chi_A$ e usa il teorema di Cayley-Hamilton per scrivere $A^{-1}$ come polinomio in $A$. Calcola $A^{-1}$ in questo modo e verifica il risultato.
:::

::: exercise exr:minp-irreducible {level=1}
1. Quali tra $x^2 + 1$, $x^2 + x + 1$, $x^3 + x + 1$ e $x^4 + 1$ sono irriducibili su $\mathbb{F}_2$?
2. Dimostra che ogni polinomio reale di grado $2$ privo di radici reali è irriducibile su $\mathbb{R}$, e che ogni polinomio reale di grado almeno $3$ non lo è. Usa le radici complesse, che vengono a coppie coniugate.
:::

::: exercise exr:minp-special {level=2}
1. Sia $P$ una proiezione con $P \neq 0$ e $P \neq I$. Dimostra che $m_P = x^2 - x$.
2. Sia $N$ nilpotente su uno spazio di dimensione $n$, con $N^{n-1} \neq 0$. Dimostra che $m_N = x^n$.
3. Sia $C$ la matrice compagna del polinomio monico $p = x^n + a_{n-1} x^{n-1} + \dots + a_0$: la matrice $n \times n$ con uni immediatamente sotto la diagonale, ultima colonna $(-a_0, -a_1, \dots, -a_{n-1})$ e zeri altrove. Dimostra che $C^k e_1 = e_{k+1}$ per $k < n$, e che $m_{C, e_1} = p$. Concludi che $m_C = \chi_C = p$.
:::

::: exercise exr:minp-power {level=2}
Sia $A = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$ e $B = \begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}$. Trova $A^{100}$ e $B^{100}$ dividendo $x^{100}$ per il polinomio minimo.
:::

::: exercise exr:minp-invertible {level=2}
Dimostra che $T$ è invertibile esattamente quando il termine noto di $m_T$ non è $0$, e che in tal caso $T^{-1}$ è un polinomio in $T$ di grado minore di $\deg m_T$. Dimostra che un operatore che commuta con $T$ commuta anche con $T^{-1}$.
:::

::: exercise exr:minp-same-factors {level=2}
1. Dimostra che matrici simili hanno lo stesso polinomio minimo.
2. Trova due matrici nilpotenti $4 \times 4$ con lo stesso polinomio minimo $x^2$ e lo stesso polinomio caratteristico $x^4$ che non sono simili.
3. Dimostra che ogni fattore irriducibile di $\chi_T$ divide $m_T$. Per $F = \mathbb{C}$ ciò segue dalle radici. In generale, procedi per induzione su $\dim V$: prendi il sottospazio invariante $W$ generato da una successione di Krylov e usa la parte 3 dell'@exr:minp-special con la forma a blocchi triangolari del Capitolo 4.
:::

::: exercise exr:minp-krylov-compute {level=2 compute=true}
Sia $A = \begin{bmatrix} 1 & 1 & 0 & 0 \\ -1 & 3 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 1 & 0 & 0 & 2 \end{bmatrix}$.

1. Usa l'@alg:minp-krylov, oppure la funzione `MinPoly` di `examples/A2/minpoly`, per trovare $m_A$. Confrontalo con `CharPoly`.
2. Trova $m_{A, v}$ per $v = e_1$, $e_3$ e $e_4$, e verifica che il loro minimo comune multiplo sia $m_A$.
3. La matrice $A$ è diagonalizzabile? Usa la @prop:minp-squarefree.
:::

::: exercise exr:minp-lean {level=2 lean=true}
In Lean con Mathlib, il teorema di Cayley-Hamilton per una matrice quadrata $M$ su un anello commutativo è `Matrix.aeval_self_charpoly M`, che afferma che `aeval M M.charpoly = 0`. Usalo per dimostrare che ogni matrice $A$ di dimensione $2 \times 2$ su $\mathbb{Q}$ soddisfa $A^2 - (\operatorname{tr} A) A + (\det A) I = 0$. Il lemma `Matrix.charpoly_fin_two` fornisce il polinomio caratteristico di una matrice $2 \times 2$.
:::

::: lean exr:minp-lean
:::

::: exercise exr:minp-derivative {level=2}
1. Trova il polinomio minimo della derivata $D$ su $\mathcal{P}_n$ su $\mathbb{R}$, e quello dell'applicazione $p(x) \mapsto p(x + 1)$ su $\mathcal{P}_n$.
2. Su $\mathbb{F}_p$, trova il polinomio minimo di $D$ su $\mathcal{P}_n$ per $n \geq p$. Nota che $D x^p = 0$.
:::

::: exercise exr:minp-primary-proof {level=3}
Sia $T$ un operatore su $V$ con $m_T = fg$, dove $f$ e $g$ sono coprimi e monici. Fornisci una dimostrazione che non usi il @thm:minp-primary-decomposition dei fatti seguenti: $V = \ker f(T) \oplus \ker g(T)$, $\ker f(T) = \operatorname{im} g(T)$, e il polinomio minimo di $T$ ristretto a $\ker f(T)$ è $f$.
:::

::: exercise exr:minp-block-lcm {level=3}
Sia $A = \begin{bmatrix} B & 0 \\ 0 & C \end{bmatrix}$ con blocchi quadrati $B$ e $C$. Dimostra che $m_A$ è il minimo comune multiplo di $m_B$ e $m_C$. Per una matrice a blocchi triangolari $A = \begin{bmatrix} B & X \\ 0 & C \end{bmatrix}$, dimostra che $m_A$ divide $m_B m_C$, e dai un esempio in cui non è il minimo comune multiplo.
:::

::: exercise exr:minp-roots-of-unity {level=3}
1. Sia $A$ una matrice complessa con $A^k = I$ per un certo $k \geq 1$. Dimostra che $A$ è diagonalizzabile e che i suoi autovalori sono radici $k$-esime dell'unità.
2. Trova una matrice reale $2 \times 2$ con $A^3 = I$ che non è diagonalizzabile su $\mathbb{R}$.
3. Trova una matrice su $\mathbb{F}_3$ con $A^3 = I$ che non è diagonalizzabile su nessun campo che contiene $\mathbb{F}_3$.
:::

::: exercise exr:minp-field-extension {level=3}
Sia $A$ una matrice a coefficienti razionali. Dimostra che il suo polinomio minimo su $\mathbb{Q}$ coincide con il suo polinomio minimo su $\mathbb{C}$. Usa la successione di Krylov, oppure il sistema lineare che i coefficienti di $m_A$ soddisfano.
:::

::: exercise exr:minp-semisimple-real {level=3}
1. Dimostra che una matrice quadrata reale è semisemplice esattamente quando è diagonalizzabile su $\mathbb{C}$.
2. Dimostra che un operatore semisemplice su $\mathbb{R}$ ammette un complemento invariante per ogni sottospazio invariante. Parti dal caso in cui $m_T$ è irriducibile.
:::

::: exercise exr:minp-ch-ring {level=4 source=lang2002}
Sia $R$ un anello commutativo e $A$ una matrice $n \times n$ su $R$. Dimostra che $\chi_A(A) = 0$, dove $\chi_A = \det(xI - A)$ è calcolato in $R[x]$. Verifica che la dimostrazione del @thm:minp-cayley-hamilton usa solo le proprietà di un anello commutativo, e applicala a matrici a coefficienti interi e a matrici di polinomi.
:::

::: exercise exr:minp-nilpotent-count {level=4 source=fine1958}
Sia $q$ un primo e $\mathbb{F}_q$ il campo con $q$ elementi. Fine e Herstein dimostrarono che il numero di matrici nilpotenti $n \times n$ su $\mathbb{F}_q$ è $q^{n^2 - n}$.

1. Verifica la formula per $n = 2$ elencando le matrici nilpotenti $2 \times 2$ su $\mathbb{F}_2$, e per $n = 2$ e un qualsiasi $q$ contando le matrici con traccia e determinante $0$.
2. Spiega perché la probabilità che una matrice $n \times n$ casuale su $\mathbb{F}_q$ sia nilpotente è $q^{-n}$. Un programma verifica il caso $n = 3$ su $\mathbb{F}_2$ in meno di un secondo e trova $64$ matrici di questo tipo.
:::
