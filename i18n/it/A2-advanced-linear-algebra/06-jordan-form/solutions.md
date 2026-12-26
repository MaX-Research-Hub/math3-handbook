---
title: Soluzioni
source: content/A2-advanced-linear-algebra/06-jordan-form/solutions.md
source_hash: "1cae4cd3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:jor-generalized
$A - 5I = E_{12}$ ha rango $1$ e $(A - 5I)^2 = 0$. Quindi $r_0 = 3$, $r_1 = 1$ e $r_2 = 0$. L'autospazio è $\ker (A - 5I)$, il piano generato da $e_1$ ed $e_3$. L'autospazio generalizzato è $\ker (A - 5I)^2 = F^3$.
:::

::: answer chk:jor-decomposition
$\chi_A = (x - 1)^2 (x - 4)$. $(A - I)^2 = \operatorname{diag}(0, 0, 9)$, quindi $G_1$ è il piano generato da $e_1$ ed $e_2$. $A - 4I$ è invertibile su quel piano e annulla $e_3$, quindi $G_4$ è la retta di $e_3$. Quindi $(1, 1, 1) = (1, 1, 0) + (0, 0, 1)$.
:::

::: answer chk:jor-nilpotent
La successione dei ranghi è $6, 3, 1, 0$. Per la @prop:jor-dot-rows le righe del diagramma a punti hanno $6 - 3 = 3$, $3 - 1 = 2$ e $1 - 0 = 1$ punti. Le colonne hanno $3$, $2$ e $1$ punti, quindi le catene hanno lunghezze $3$, $2$ e $1$.
:::

::: answer chk:jor-existence
$J_2(1) \oplus J_1(1) \oplus J_1(-2) \oplus J_1(-2)$. È unica a meno dell'ordine dei blocchi. Per $\lambda = 1$ le dimensioni hanno somma $3$ e la maggiore è $2$, quindi sono $2, 1$. Per $\lambda = -2$ le dimensioni hanno somma $2$ e la maggiore è $1$, quindi sono $1, 1$.
:::

::: answer chk:jor-uniqueness
Sì. Per entrambe le matrici $A - I$ ha rango $1$ e $(A - I)^2 = 0$, quindi entrambe le successioni dei ranghi sono $3, 1, 0$. Sono entrambe simili a $J_2(1) \oplus J_1(1)$ per il @thm:jor-similarity.
:::

::: answer chk:jor-computing
Per la @prop:jor-perturbation ogni autovalore ha valore assoluto $(10^{-8})^{1/4} = 10^{-2}$. La variazione in $N_4$ ha grandezza $10^{-8}$, e gli autovalori si spostano da $0$ di $10^{-2}$, un milione di volte tanto.
:::

::: answer chk:jor-functions
$J_2(\lambda)^{10} = \begin{bmatrix} \lambda^{10} & 10 \lambda^9 \\ 0 & \lambda^{10} \end{bmatrix}$ ed $e^{t J_2(0)} = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$. Il sistema non è stabile, perché l'autovalore $0$ non ha parte reale negativa. Le soluzioni $(x_1(0) + t x_2(0), x_2(0))$ non sono limitate quando $x_2(0) \neq 0$.
:::

## Esercizi

::: solution exr:jor-small
1. $\chi = x^2 - 4x + 4 = (x - 2)^2$ e $A \neq 2I$, quindi la forma di Jordan è $J_2(2)$. Con $N = A - 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$ e $v = e_1$, la catena è $Nv = (-1, -1)$, $v = (1, 0)$. Allora $S = \begin{bmatrix} -1 & 1 \\ -1 & 0 \end{bmatrix}$ dà $S^{-1} A S = J_2(2)$.
2. La matrice è già $J_1(4) \oplus J_1(4)$.
3. $\chi = x^2 - 3x + 2 = (x - 1)(x - 2)$ ha radici distinte, quindi la forma di Jordan è $\operatorname{diag}(1, 2)$.
:::

::: solution exr:jor-three-by-three
1. $A - 2I = E_{12}$ ha rango $1$ e quadrato $0$. La successione dei ranghi $3, 1, 0$ dà $J_2(2) \oplus J_1(2)$.
2. $A - I$ ha rango $2$, $(A - I)^2 = E_{13}$ ha rango $1$, e $(A - I)^3 = 0$. Un blocco: $J_3(1)$.
3. Questa è la matrice compagna di $x^3 - 3x^2 + 3x - 1 = (x - 1)^3$. Le prime due righe di $A - I$ sono indipendenti, e la terza riga è $-1$ volta la prima più $2$ volte la seconda. Quindi $\operatorname{rank}(A - I) = 2$, e c'è un solo blocco: $J_3(1)$.
:::

::: solution exr:jor-chain-basis
Prendi $v = e_3$. Allora $Nv = (1, 1, 0)$ e $N^2 v = (1, 0, 0) \neq 0$. Con $S = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$, $N$ manda la prima colonna in $0$, la seconda nella prima e la terza nella seconda. Cioè $NS = S J_3(0)$.
:::

::: solution exr:jor-rank-data
1. La successione dei ranghi è $8, 5, 2, 0$. Le righe del diagramma a punti hanno $3$, $3$ e $2$ punti, quindi le colonne hanno $3$, $3$ e $2$ punti: $J_3(0) \oplus J_3(0) \oplus J_2(0)$.
2. Una classe è una scelta di una partizione di $4$ per $\lambda = 1$ e una partizione di $2$ per $\lambda = -1$. Ci sono $5 \cdot 2 = 10$ classi.
3. Le partizioni di $4$ con parte massima $2$ sono $2 + 2$ e $2 + 1 + 1$. La partizione di $2$ con parte massima $1$ è $1 + 1$. Quindi ci sono $2$ classi.
:::

::: solution exr:jor-exp
$N = A - 2I = \begin{bmatrix} -1 & 1 \\ -1 & 1 \end{bmatrix}$ ha $N^2 = 0$, e $2I$ commuta con $N$. Quindi $e^{tA} = e^{2t}(I + tN) = e^{2t} \begin{bmatrix} 1 - t & t \\ -t & 1 + t \end{bmatrix}$. La soluzione è la prima colonna: $x(t) = e^{2t} (1 - t, -t)$.
:::

::: solution exr:jor-similar-pairs
1. No. La prima è $J_3(2)$. Per la seconda, $A - 2I$ ha rango $1$, quindi ha due blocchi: $J_2(2) \oplus J_1(2)$.
2. $\chi_{A^{\mathsf{T}}} = \chi_A$, e $(A^{\mathsf{T}} - \lambda I)^k = ((A - \lambda I)^k)^{\mathsf{T}}$ ha lo stesso rango di $(A - \lambda I)^k$. Per il @thm:jor-similarity, $A^{\mathsf{T}}$ è simile ad $A$. In un blocco, la base invertita $e_k, \dots, e_1$ trasforma $J_k(\lambda)$ in $J_k(\lambda)^{\mathsf{T}}$.
:::

::: solution exr:jor-commuting-block
$BJ = JB$ esattamente quando $BN = NB$. Poiché $N e_j = e_{j-1}$, l'elemento $(i, j)$ di $NB$ è $b_{i+1, j}$, e quello di $BN$ è $b_{i, j-1}$, con $b_{n+1, j} = 0$ e $b_{i, 0} = 0$. Quindi $b_{i+1, j} = b_{i, j-1}$: $B$ è costante lungo ogni diagonale. Per $j = 1$ questo dà $b_{i+1, 1} = 0$, quindi le diagonali sotto la diagonale principale sono $0$. Allora $B = c_0 I + c_1 N + \dots + c_{n-1} N^{n-1}$, un polinomio in $N = J - \lambda I$ e quindi in $J$. Ogni polinomio in $J$ commuta con $J$.
:::

::: solution exr:jor-power-limit
Per la @prop:jor-power, $J^m = \begin{bmatrix} 0.9^m & m (0.9)^{m-1} \\ 0 & 0.9^m \end{bmatrix}$, e $m (0.9)^{m-1} \to 0$, quindi $J^m \to 0$. Sia $a_m = m (0.9)^{m-1}$. Allora $a_{m+1} / a_m = 0.9 (m + 1)/m$, che è almeno $1$ esattamente quando $m \leq 9$. Quindi $a_m$ cresce fino a $m = 9$, $a_{10} = a_9$, e poi $a_m$ decresce. Il valore massimo è $a_9 = a_{10} = 9 (0.9)^8 \approx 3.87$.
:::

::: solution exr:jor-compute-structure
1. $\chi_A = x^6 - 6x^4 + 4x^3 + 9x^2 - 12x + 4 = (x - 1)^4 (x + 2)^2$. Le radici razionali sono $1$ e $-2$.
2. Per $\lambda = 1$ la successione dei ranghi è $6, 4, 3, 2, 2$, quindi ci sono $2$ blocchi, $1$ di dimensione almeno $2$, e $1$ di dimensione almeno $3$: dimensioni $3, 1$. Per $\lambda = -2$ è $6, 5, 4, 4$: un blocco di dimensione $2$. La forma di Jordan è $J_3(1) \oplus J_1(1) \oplus J_2(-2)$.
3. $m_A = (x - 1)^3 (x + 2)^2 = x^5 + x^4 - 5x^3 - x^2 + 8x - 4$.
:::

::: solution exr:jor-lean
Dimostra le due parti separatamente. Per $N^3 = 0$, confronta le matrici elemento per elemento. Per $N^2 \neq 0$, supponi $N^2 = 0$ e leggi l'elemento $(0, 2)$, che è $1$:

```lean
open Matrix

def N3 : Matrix (Fin 3) (Fin 3) ℚ := !![0, 1, 0; 0, 0, 1; 0, 0, 0]

example : N3 ^ 3 = 0 ∧ N3 ^ 2 ≠ 0 := by
  refine ⟨?_, ?_⟩
  · ext i j
    fin_cases i <;> fin_cases j <;> simp [N3, pow_succ, Matrix.mul_apply, Fin.sum_univ_three]
  · intro h
    have := congrFun (congrFun h 0) 2
    simp [N3, pow_succ, Matrix.mul_apply, Fin.sum_univ_three] at this
```

Lean conta le righe e le colonne da $0$, quindi l'elemento $(0, 2)$ è l'elemento $(1, 3)$ del libro.
:::

::: solution exr:jor-resonance
Per il @thm:jor-real, $C_2(0, 1)$ ha gli autovalori $i$ e $-i$, ciascuno con un blocco di Jordan di dimensione $2$. Scrivi $x = (u, w)$ con $u, w$ in $\mathbb{R}^2$, e sia $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$. Il sistema è $w' = R w$ e $u' = Ru + w$. Con $w(0) = e_1$ e $u(0) = 0$, la soluzione è $w(t) = (\cos t, \sin t)$ e $u(t) = t (\cos t, \sin t)$. Quindi $|u(t)| = t$, che non è limitato. Nella @fig:jor-real-blocks il fattore $e^{at}$ con $a < 0$ arresta questa crescita. Con $a = 0$ la spirale cresce senza fine.
:::

::: hint exr:jor-nilpotent-partitions
Le classi sono le partizioni di $6$ con parti al massimo $3$, per il @cor:jor-nilpotent-classes. Ce ne sono $7$. Per dimensioni $k_i$, $\operatorname{rank} N = 6 - (\text{numero di blocchi})$ e $\operatorname{rank} N^2 = \sum_i \max(k_i - 2, 0)$. Le coppie sono: $3 + 3$: $(4, 2)$. $3 + 2 + 1$: $(3, 1)$. $3 + 1 + 1 + 1$: $(2, 1)$. $2 + 2 + 2$: $(3, 0)$. $2 + 2 + 1 + 1$: $(2, 0)$. $2 + 1 + 1 + 1 + 1$: $(1, 0)$. $1 + \dots + 1$: $(0, 0)$.
:::

::: hint exr:jor-bounded
Scrivi $A = SJS^{-1}$. Allora $e^{tA} = S e^{tJ} S^{-1}$, e ogni soluzione è limitata esattamente quando $e^{tA}$ è limitata. Per il @thm:jor-exp-block gli elementi di $e^{t J_k(\lambda)}$ sono $t^j e^{\lambda t} / j!$ per $j < k$. Ciascuno è limitato per $t \geq 0$ esattamente quando $\operatorname{Re} \lambda < 0$, oppure $\operatorname{Re} \lambda = 0$ e $k = 1$. Per l'iterazione, usa la @prop:jor-power: la condizione è $|\lambda| \leq 1$, con blocchi di dimensione $1$ quando $|\lambda| = 1$.
:::

::: hint exr:jor-exp-form
$e^{J_k(\lambda)} = e^{\lambda} e^{N}$, e $e^N - I = N U$ con $U = I + N/2! + N^2/3! + \dots$ invertibile e che commuta con $N$. Quindi $(e^N - I)^j$ ha lo stesso rango $k - j$ di $N^j$, e $e^{J_k(\lambda)} - e^{\lambda} I$ ha la successione dei ranghi di un blocco. Per $A = S J S^{-1}$, $e^A = S e^J S^{-1}$ è simile alla somma dei blocchi $J_{k_i}(e^{\lambda_i})$. Due autovalori di $A$ possono avere lo stesso esponenziale, e allora i loro blocchi appartengono a un singolo autovalore di $e^A$.
:::

::: hint exr:jor-cyclic
Per il @thm:jor-existence, l'esponente di $x - \lambda$ in $m_T$ è il blocco più grande per $\lambda$, e in $\chi_T$ è la somma delle dimensioni dei blocchi per $\lambda$. Sono uguali esattamente quando c'è un solo blocco. Il numero di blocchi per $\lambda$ è $\dim \ker(T - \lambda)$.
:::

::: hint exr:jor-square-block
1. $N^2 e_j = e_{j-2}$. I vettori $e_1, e_3, e_5, \dots$ formano una catena per $N^2$, e $e_2, e_4, \dots$ ne formano un'altra. Hanno $\lceil k/2 \rceil$ e $\lfloor k/2 \rfloor$ vettori. 2. $J^2 - \lambda^2 I = N (2\lambda I + N)$, e $2\lambda I + N$ è invertibile e commuta con $N$. Quindi la successione dei ranghi di $J^2 - \lambda^2 I$ è la successione dei ranghi di $N$.
:::

::: hint exr:jor-sqrt-nilpotent
Se $B^2 = N$ con $N$ nilpotente, allora $B$ è nilpotente. Sia $B$ con dimensioni dei blocchi $k_i$. Per l'@exr:jor-square-block, $B^2$ ha i blocchi $\lceil k_i/2 \rceil$ e $\lfloor k_i/2 \rfloor$, una coppia che differisce al massimo di $1$. Viceversa, una coppia di dimensioni $a$ e $a$ oppure $a + 1$ e $a$ è il quadrato di $J_{2a}(0)$ o $J_{2a+1}(0)$. $J_2(0)$ non ha radice quadrata. $J_2(0) \oplus J_1(0)$ è il quadrato di $J_3(0)$. $J_3(0) \oplus J_1(0)$ non ha radice quadrata. Horn e Johnson danno questo criterio e altro [@hornjohnson1991, Sezione 6.4].
:::

::: hint exr:jor-dispute
1. $xI - J_k(\lambda)$ è triangolare superiore con determinante $(x - \lambda)^k$. Elimina la prima colonna e l'ultima riga: il minore è triangolare con $-1$ sulla diagonale, quindi $D_{k-1} = 1$, e $D_j$ divide $D_{j+1}$. 2. Per $J_2(\lambda) \oplus J_1(\lambda)$: $D_1 = 1$, $D_2 = x - \lambda$, $D_3 = (x - \lambda)^3$. Per $\lambda I_3$: $D_j = (x - \lambda)^j$. 3. I minori di $P M Q$ sono somme di prodotti di minori di $P$, $M$ e $Q$ (formula di Cauchy-Binet). Quindi $D_j(M)$ divide $D_j(PMQ)$, e il viceversa vale con $P^{-1}$ e $Q^{-1}$. Questo criterio fu la causa della disputa del 1874 tra Jordan e Kronecker [@brechenmacher2007].
:::
