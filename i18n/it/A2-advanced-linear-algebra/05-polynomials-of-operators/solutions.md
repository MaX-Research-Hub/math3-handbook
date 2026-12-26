---
title: Soluzioni
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/solutions.md
source_hash: "454020c5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:minp-polynomials
$x^4 - 1 = (x - 1)(x^3 + x^2 + x + 1) + 0$, quindi l'algoritmo si ferma dopo una sola divisione e il massimo comun divisore è $x^3 + x^2 + x + 1$. Su $\mathbb{F}_2$, $x^3 + x + 1$ vale $1$ sia in $0$ sia in $1$. Ha grado $3$ e nessuna radice, quindi è irriducibile.
:::

::: answer chk:minp-evaluation
$A^2 = \begin{bmatrix} 1 & 3 \\ 0 & 4 \end{bmatrix}$, quindi $A^2 - 3A = \begin{bmatrix} -2 & 0 \\ 0 & -2 \end{bmatrix}$. Inoltre $A(A - 3I) = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix} \begin{bmatrix} -2 & 1 \\ 0 & -1 \end{bmatrix} = \begin{bmatrix} -2 & 0 \\ 0 & -2 \end{bmatrix}$. Gli autovalori $1$ e $2$ di $A$ vanno in $p(1) = p(2) = -2$.
:::

::: answer chk:minp-minimal-polynomial
$P^2 = P$ e $P$ non è scalare, quindi $m_P = x^2 - x$. La matrice $\operatorname{diag}(1, -1, 1)$ è annullata da $(x - 1)(x + 1)$ e non è scalare, quindi il suo polinomio minimo è $x^2 - 1$.
:::

::: answer chk:minp-cayley-hamilton
$\chi_A = x^2 - 3x + 1$, quindi $A^2 - 3A + I = 0$ e $A(3I - A) = I$. Quindi $A^{-1} = 3I - A = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$, e la verifica $AA^{-1} = I$ funziona.
:::

::: answer chk:minp-primary
Bézout: $(x - 1) - (x - 2) = 1$. Per il fattore $x - 1$, prendi $q = x - 2$ e $s = -1$: $E_1 = 2I - A = \begin{bmatrix} 1 & -1 \\ 0 & 0 \end{bmatrix}$, con immagine la retta di $e_1$. Per $x - 2$: $E_2 = A - I = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$, con immagine la retta di $(1, 1)$. Queste sono le rette di autovettori per $1$ e $2$.
:::

::: answer chk:minp-diagonalizable
$\operatorname{diag}(2, 3)$: sì, $m = (x - 2)(x - 3)$. La seconda matrice: no, $m = (x - 2)^2$, poiché non è $2I$. Lo scambio: sì, $m = x^2 - 1 = (x - 1)(x + 1)$. Una matrice con $A^3 = A$: sì, $m$ divide $x(x - 1)(x + 1)$, che ha radici reali distinte.
:::

::: answer chk:minp-jordan-chevalley
$S = 3I$ e $N = A - 3I = \begin{bmatrix} 2 & 4 \\ -1 & -2 \end{bmatrix}$, con $N^2 = 0$. La matrice non è $3I$, quindi $m_A = (x - 3)^2$ e $N \neq 0$.
:::

## Esercizi

::: solution exr:minp-divide
1. $x^5 - 3x^3 + x + 2 = (x^3 - 2x)(x^2 - 1) + (2 - x)$.
2. $a = (x + 1) b + (2x^2 + 2x + 2)$, e $b = \tfrac{1}{2}(x - 1)(2x^2 + 2x + 2)$. Quindi $\gcd(a, b) = x^2 + x + 1$, e $x^2 + x + 1 = \tfrac{1}{2} a - \tfrac{1}{2}(x + 1) b$. Infatti $a = (x^2 + 1)(x^2 + x + 1)$ e $b = (x - 1)(x^2 + x + 1)$.
3. $x^3 + x + 1 = (x^2 + x)(x + 1) + 1$ su $\mathbb{F}_2$. Il resto è il valore $1 + 1 + 1 = 1$ in $x = 1$.
:::

::: solution exr:minp-small-matrices
1. $m = x - 3$, e $\chi = (x - 3)^2$.
2. $m = \chi = (x - 3)^2$.
3. $m = (x - 1)(x - 2)$, e $\chi = (x - 1)^2 (x - 2)$.
4. $m = x^2$, e $\chi = x^3$.
5. La matrice $J$ con tutti gli elementi uguali a $1$ soddisfa $J^2 = 3J$, e non è scalare, quindi $m = x^2 - 3x = x(x - 3)$, e $\chi = x^2 (x - 3)$.
:::

::: solution exr:minp-inverse
$\chi_A = x^3 - 3x^2 + 3x - 3$. Quindi $A(A^2 - 3A + 3I) = 3I$, e
$$ A^{-1} = \tfrac{1}{3}(A^2 - 3A + 3I) = \tfrac{1}{3} \begin{bmatrix} 1 & -2 & 2 \\ 1 & 1 & -1 \\ -1 & 2 & 1 \end{bmatrix}. $$
:::

::: solution exr:minp-irreducible
1. Su $\mathbb{F}_2$: $x^2 + 1 = (x + 1)^2$ non è irriducibile. $x^2 + x + 1$ e $x^3 + x + 1$ non hanno radici e hanno grado al massimo $3$, quindi sono irriducibili. $x^4 + 1 = (x + 1)^4$, poiché l'elevamento al quadrato è additivo in caratteristica $2$.
2. Un polinomio reale di grado $2$ che si fattorizza ha un fattore di grado $1$, e quindi una radice reale. Un polinomio reale $p$ di grado $m \geq 3$ ha una radice complessa $z$. Se $z$ è reale, $x - z$ è un fattore reale di $p$. Altrimenti $\bar{z}$ è anch'essa una radice, e $(x - z)(x - \bar{z}) = x^2 - 2 \operatorname{Re}(z) x + |z|^2$ è un fattore reale di grado $2 < m$.
:::

::: solution exr:minp-special
1. $P^2 - P = 0$, quindi $m_P \mid x(x - 1)$. Se $m_P = x$ allora $P = 0$, e se $m_P = x - 1$ allora $P = I$. Quindi $m_P = x^2 - x$.
2. $m_N = x^j$ per un certo $j \leq n$, per il teorema di Cayley-Hamilton. Poiché $N^{n-1} \neq 0$, si ha $j = n$.
3. Le prime $n - 1$ colonne di $C$ danno $Ce_k = e_{k+1}$ per $k < n$, quindi $C^k e_1 = e_{k+1}$. I vettori $e_1, Ce_1, \dots, C^{n-1} e_1$ sono linearmente indipendenti, quindi $\deg m_{C, e_1} = n$. Inoltre $C^n e_1 = Ce_n = -a_0 e_1 - \dots - a_{n-1} e_n$, quindi $p(C) e_1 = 0$ e $m_{C, e_1} = p$. Ora $p = m_{C, e_1}$ divide $m_C$, che divide $\chi_C$, di grado $n$. Tutti e tre sono monici di grado $n$, quindi coincidono.
:::

::: solution exr:minp-power
$m_A = (x - 2)^2$. Il resto di $x^{100}$ è $r = \alpha + \beta x$ con $r(2) = 2^{100}$ e $r'(2) = 100 \cdot 2^{99}$. Quindi $r = 100 \cdot 2^{99} x - 99 \cdot 2^{100}$, e $A^{100} = \begin{bmatrix} 2^{100} & 100 \cdot 2^{99} \\ 0 & 2^{100} \end{bmatrix}$.

$m_B = \chi_B = x^2 - 3x + 2 = (x - 1)(x - 2)$. Il resto soddisfa $r(1) = 1$ e $r(2) = 2^{100}$, quindi $r = (2^{100} - 1) x - (2^{100} - 2)$, e $B^{100} = (2^{100} - 1) B - (2^{100} - 2) I = \begin{bmatrix} 2 - 2^{100} & 2^{100} - 1 \\ 2 - 2^{101} & 2^{101} - 1 \end{bmatrix}$.
:::

::: solution exr:minp-invertible
Scrivi $m_T = x g(x) + c$ con $c = m_T(0)$. Se $c \neq 0$, allora $T g(T) = -cI$, quindi $T^{-1} = -\tfrac{1}{c} g(T)$, un polinomio di grado $\deg m_T - 1$. Se $c = 0$, allora $m_T = xg$ con $g(T) \neq 0$; prendi $v$ tale che $g(T) v \neq 0$. Allora $T(g(T) v) = 0$, quindi $T$ ha un nucleo non banale. Un operatore che commuta con $T$ commuta con ogni polinomio in $T$, e quindi con $T^{-1}$.
:::

::: solution exr:minp-same-factors
1. $p(S^{-1} A S) = S^{-1} p(A) S$ è $0$ esattamente quando $p(A) = 0$.
2. Sia $N_1$ con i soli elementi non nulli $(N_1)_{12} = (N_1)_{34} = 1$, e $N_2$ con il solo elemento non nullo $(N_2)_{12} = 1$. Entrambe hanno quadrato $0$ e non sono $0$, quindi entrambe hanno $m = x^2$ e $\chi = x^4$. Hanno rango $2$ e $1$, quindi non sono simili.
3. Sia $W$ il sottospazio generato dalla successione di Krylov di un qualche $v \neq 0$. Per la parte 3 dell'@exr:minp-special, nella base $v, Tv, \dots$ la restrizione $T|_W$ ha una matrice compagna, quindi $\chi_{T|_W} = m_{T, v}$. Per il Capitolo 4, $\chi_T = \chi_{T|_W} \chi_{T/W}$. Un fattore irriducibile $p$ di $\chi_T$ divide $m_{T,v}$, che divide $m_T$, oppure divide $\chi_{T/W}$. Allora per induzione sulla dimensione $p$ divide $m_{T/W}$, che divide $m_T$ perché $m_T$ annulla $T/W$.
:::

::: solution exr:minp-krylov-compute
1. $m_A = (x - 2)^3 = x^3 - 6x^2 + 12x - 8$, e $\chi_A = (x - 2)^4$.
2. $m_{A, e_1} = (x - 2)^3$, $m_{A, e_3} = x - 2$ e $m_{A, e_4} = x - 2$, poiché $e_3$ ed $e_4$ sono autovettori. Il minimo comune multiplo è $(x - 2)^3$.
3. No: $\gcd(m_A, m_A') = (x - 2)^2 \neq 1$, quindi $m_A$ ha una radice multipla.
:::

::: solution exr:minp-lean
Mathlib scrive $\chi_M$ come `M.charpoly`, e `Matrix.charpoly_fin_two` lo riscrive come $x^2 - (\operatorname{tr} M) x + \det M$. Riscrivi Cayley-Hamilton con questa espressione e valuta il polinomio in $A$:

```lean
open Matrix Polynomial

example (A : Matrix (Fin 2) (Fin 2) ℚ) :
    A ^ 2 - A.trace • A + A.det • (1 : Matrix (Fin 2) (Fin 2) ℚ) = 0 := by
  have h := aeval_self_charpoly A
  rw [charpoly_fin_two] at h
  simpa [Algebra.smul_def, trace_fin_two, sub_eq_add_neg, add_assoc] using h
```

Per la matrice dell'esempio di apertura, `aeval_self_charpoly !![(1 : ℚ), 2; 3, 4]` è un termine di tipo `aeval A A.charpoly = 0`.
:::

::: solution exr:minp-derivative
1. $D$ abbassa il grado di uno, quindi $D^{n+1} = 0$ e $D^n x^n = n! \neq 0$: $m_D = x^{n+1}$. L'operatore di traslazione $S p(x) = p(x + 1)$ soddisfa $(S - I) p = p(x + 1) - p(x)$, che pure abbassa il grado di uno. Quindi $m_S = (x - 1)^{n+1}$.
2. $D^p x^k = k(k - 1) \cdots (k - p + 1) x^{k - p}$, e un prodotto di $p$ interi consecutivi è divisibile per $p$. Quindi $D^p = 0$ su $\mathbb{F}_p$. Inoltre $D^{p-1} x^{p-1} = (p - 1)! \neq 0$ in $\mathbb{F}_p$. Quindi $m_D = x^p$.
:::

::: hint exr:minp-primary-proof
Usa $sf + tg = 1$ come nel @lem:minp-coprime-kernels. Per $\ker f(T) = \operatorname{im} g(T)$: se $v = g(T) w$, allora $f(T) v = m_T(T) w = 0$; se $f(T) v = 0$, allora $v = g(T) t(T) v$. Per il polinomio minimo, ragiona come nel punto 2 della dimostrazione del @thm:minp-primary-decomposition.
:::

::: hint exr:minp-block-lcm
$p(A)$ è a blocchi diagonali con blocchi $p(B)$ e $p(C)$, quindi $p(A) = 0$ esattamente quando $m_B$ e $m_C$ dividono $p$. Per il caso triangolare, $m_B(A) m_C(A)$ è un prodotto di una matrice con blocco in alto a sinistra nullo e una matrice con blocco in basso a destra nullo, entrambe a blocchi triangolari. Per l'esempio prendi $B = C = [0]$ e $X = [1]$: $m_B = m_C = x$, ma $m_A = x^2$.
:::

::: hint exr:minp-roots-of-unity
1. $m_A$ divide $x^k - 1$, e $\gcd(x^k - 1, k x^{k-1}) = 1$ su $\mathbb{C}$. 2. Una rotazione di $120^\circ$. 3. Su $\mathbb{F}_3$, $x^3 - 1 = (x - 1)^3$; prendi $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, con $A^3 = \begin{bmatrix} 1 & 3 \\ 0 & 1 \end{bmatrix} = I$.
:::

::: hint exr:minp-field-extension
L'algoritmo di Krylov su $I, A, A^2, \dots$ esegue la riduzione per righe, e la prima dipendenza lineare e i suoi coefficienti non dipendono dal fatto che si considerino gli elementi come razionali o complessi. Il rango non cambia quando si ingrandisce il campo.
:::

::: hint exr:minp-semisimple-real
1. Un fattore irriducibile reale di grado $2$ ha due radici coniugate distinte, e fattori irriducibili reali distinti non hanno una radice complessa comune. 2. Se $m_T$ è irriducibile, ogni $v$ non nullo genera con $Tv, T^2 v, \dots$ un sottospazio sul quale $m_{T, v} = m_T$. Costruisci il complemento a partire da tali sottospazi. Nel caso generale, applica questo ragionamento a ogni componente primaria.
:::

::: hint exr:minp-ch-ring
I coefficienti di $B(x) = \operatorname{adj}(xI - A)$ appartengono a $R$, e $M \operatorname{adj} M = \det(M) I$ vale su ogni anello commutativo, poiché entrambi i membri sono gli stessi polinomi negli elementi. La somma telescopica funziona allora allo stesso modo. Lang enuncia il teorema per matrici su un anello commutativo qualsiasi [@lang2002].
:::

::: hint exr:minp-nilpotent-count
1. Una matrice $2 \times 2$ è nilpotente esattamente quando $\operatorname{tr} A = \det A = 0$, per il teorema di Cayley-Hamilton. Con $A = \begin{bmatrix} a & b \\ c & -a \end{bmatrix}$ la condizione è $bc = -a^2$. Per $a = 0$ ci sono $2q - 1$ coppie $(b, c)$; per ciascuno dei $q - 1$ valori $a \neq 0$, $b$ può assumere $q - 1$ valori e $c$ è determinato. Il totale è $2q - 1 + (q - 1)^2 = q^2$. Su $\mathbb{F}_2$ queste sono $0$, $E_{12}$, $E_{21}$ e $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$. 2. Ci sono in totale $q^{n^2}$ matrici.
:::
