---
title: Soluzioni
source: content/A2-advanced-linear-algebra/07-rational-form/solutions.md
source_hash: "52ef5af6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rcf-module
$A^2 = 0$, quindi $(x^2 + 3x + 5) \cdot (a, b) = (3A + 5I)(a, b) = (5a + 3b, 5b)$. I polinomi che annullano ogni vettore sono i multipli di $m_A = x^2$. I sottomoduli sono i sottospazi invarianti (@prop:rcf-dictionary): $\{0\}$, la retta di $e_1$ e $\mathbb{Q}^2$. Una retta invariante è un autospazio, e l'unico autospazio è $\ker A$.
:::

::: answer chk:rcf-cyclic
1. $C = \begin{bmatrix} 0 & 0 & -5 \\ 1 & 0 & 2 \\ 0 & 1 & 0 \end{bmatrix}$. La riga $1$ più $x$ volte la riga $2$ più $x^2$ volte la riga $3$ di $xI - C$ dà $(0, 0, x^3 - 2x + 5)$. Il minore delle righe $2, 3$ e delle colonne $1, 2$ è $\det \begin{bmatrix} -1 & x \\ 0 & -1 \end{bmatrix} = 1$, quindi $\chi_C = x^3 - 2x + 5$.
2. No: $e_1$ è un autovettore, quindi $Z(e_1)$ è una retta. Nessun vettore è ciclico, perché $m_A = (x - 1)(x - 2)$ ha grado $2$, quindi $\dim Z(v) = \deg m_{A,v} \leq 2$ per ogni $v$.
:::

::: answer chk:rcf-smith
Per $\operatorname{diag}(x, x + 1)$: $D_1 = \gcd(x, x + 1) = 1$ e $D_2 = x(x + 1)$, quindi la forma di Smith è $\operatorname{diag}(1, x^2 + x)$. Per $\operatorname{diag}(x - 1, x - 1)$: $D_1 = x - 1$ e $D_2 = (x - 1)^2$, quindi la matrice è già in forma di Smith.
:::

::: answer chk:rcf-invariant-factors
Il prodotto dei tre è $\chi_A$, quindi $d_3 = (x - 3)^3 (x^2 + 1)^2 / \big((x - 3) \cdot (x - 3)(x^2 + 1)\big) = (x - 3)(x^2 + 1)$. I gradi hanno somma $1 + 3 + 3 = 7$, e $m_A = d_3 = (x - 3)(x^2 + 1)$.
:::

::: answer chk:rcf-rational-form
$xI - A = \operatorname{diag}(x - 1, x - 1, x - 2)$ dà $D_1 = 1$, $D_2 = x - 1$ e $D_3 = (x - 1)^2 (x - 2)$. I fattori invarianti sono $x - 1$ e $(x - 1)(x - 2) = x^2 - 3x + 2$, e la forma canonica razionale è $[1] \oplus \begin{bmatrix} 0 & -2 \\ 1 & 3 \end{bmatrix}$. Non è ciclica, poiché ha due fattori invarianti.
:::

::: answer chk:rcf-elementary-divisors
Gli esponenti di $x$ sono $2, 2, 1$, e $x - 1$ e $x^2 - 2$ compaiono una volta. Quindi $d_3 = x^2 (x - 1)(x^2 - 2)$, $d_2 = x^2$ e $d_1 = x$, e la dimensione è $5 + 2 + 1 = 8$. Su $\mathbb{R}$, $x^2 - 2 = (x - \sqrt{2})(x + \sqrt{2})$, e la forma di Jordan è $J_1(0) \oplus J_2(0) \oplus J_2(0) \oplus J_1(1) \oplus J_1(\sqrt{2}) \oplus J_1(-\sqrt{2})$.
:::

::: answer chk:rcf-field
1. Sì. Sono simili su $\mathbb{C}$, quindi sono simili su $\mathbb{Q}$ per il @thm:rcf-field-independent.
2. Su $\mathbb{R}$, sì: $\chi = x^2 - 2$ ha le due radici reali $\pm\sqrt{2}$, quindi la matrice è diagonalizzabile su $\mathbb{R}$. Su $\mathbb{Q}$, no: una matrice diagonale su $\mathbb{Q}$ ha autovalori razionali, e $\pm\sqrt{2}$ non sono razionali.
:::

## Esercizi

::: solution exr:rcf-companion
$C(x^2 - 3x + 2) = \begin{bmatrix} 0 & -2 \\ 1 & 3 \end{bmatrix}$, con traccia $3$ e determinante $2$. $C(x^3 + 1) = \begin{bmatrix} 0 & 0 & -1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$. Poiché $(x - 1)^3 = x^3 - 3x^2 + 3x - 1$, $C((x - 1)^3) = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & -3 \\ 0 & 1 & 3 \end{bmatrix}$. In ogni caso l'operazione per righe nella dimostrazione del @thm:rcf-cyclic-companion dà $\chi$.
:::

::: solution exr:rcf-three-by-three
1. $xI - 2I = (x - 2) I$ ha $D_j = (x - 2)^j$. I fattori invarianti sono $x - 2$ tre volte, e la forma è $2I$ stessa.
2. La matrice $P$ manda $e_1 \to e_2 \to e_3 \to e_1$, quindi $e_1$ è un vettore ciclico con $m_{P, e_1} = x^3 - 1$. L'unico fattore invariante è $x^3 - 1$, e $C(x^3 - 1) = P$.
3. $m = \chi = (x - 1)^2 (x - 2) = x^3 - 4x^2 + 5x - 2$, quindi c'è un solo fattore invariante, e la forma è $\begin{bmatrix} 0 & 0 & 2 \\ 1 & 0 & -5 \\ 0 & 1 & 4 \end{bmatrix}$.
:::

::: solution exr:rcf-cyclic-vector
$Ae_1 = e_1$, quindi $Z(e_1)$ è una retta. Per $v = (0, 1, 1)$: $Av = (1, 1, 2)$ e $A^2 v = (2, 1, 4)$. La matrice $S$ con queste tre colonne ha $\det S = -1$, quindi formano una base e $v$ è ciclico. Per il @thm:rcf-cyclic-companion, $S^{-1} A S = C(x^3 - 4x^2 + 5x - 2)$.
:::

::: solution exr:rcf-smith-forms
1. Il pivot $x$ divide gli altri elementi. Sottrai $x^2$ volte la riga $1$ dalla riga $2$, e $x$ volte la colonna $1$ dalla colonna $2$. Si ottiene $\operatorname{diag}(x, x^5 - x^4)$, e $x$ divide $x^4(x - 1)$. Come verifica, $D_1 = x$ e $D_2 = x^6 - x^5$.
2. $D_1 = 1$. Il minore delle righe $1, 2$ e delle colonne $2, 3$ è $\det \begin{bmatrix} 1 & 0 \\ x & 1 \end{bmatrix} = 1$, quindi $D_2 = 1$. Lo sviluppo lungo la riga $1$ dà $D_3 = x \cdot x^2 - 1 \cdot (0 - 1) = x^3 + 1$. La forma di Smith è $\operatorname{diag}(1, 1, x^3 + 1)$.
:::

::: solution exr:rcf-similar-pairs
Tutte e quattro hanno $\chi = (x - 1)^2$. $B = I$ ha i fattori invarianti $x - 1, x - 1$. $A$, $C$ e $D$ non sono scalari, quindi $m = (x - 1)^2 = \chi$, e ciascuna ha l'unico fattore invariante $(x - 1)^2$. Quindi $A$, $C$ e $D$ sono simili tra loro, e nessuna di esse è simile a $B$.
:::

::: solution exr:rcf-dictionary
1. Esiste $v \neq 0$ in $V_T$ tale che $(x - \lambda) \cdot v = 0$.
2. $V_T$ è la somma diretta dei sottomoduli $W_1$ e $W_2$.
3. Una certa potenza $x^k$ annulla ogni elemento di $V_T$.
4. $S$ è un omomorfismo di moduli $V_T \to V_T$ (parte 2 della @prop:rcf-dictionary).
:::

::: solution exr:rcf-min-char
La dimensione è $1 + 2 + 3 = 6$. $\chi_A = (x + 1)^3 (x - 2)^3$ e $m_A = (x + 1)(x - 2)^2$. I divisori elementari sono $x + 1$ tre volte, $x - 2$ e $(x - 2)^2$. La forma di Jordan è $J_1(-1) \oplus J_1(-1) \oplus J_1(-1) \oplus J_1(2) \oplus J_2(2)$.
:::

::: solution exr:rcf-count-classes
1. Due. Poiché $x^2 + 1$ è irriducibile su $\mathbb{Q}$, le liste sono il singolo polinomio $(x^2 + 1)^2$, con forma $C(x^4 + 2x^2 + 1)$ (la matrice $B$ dell'apertura del capitolo), e $x^2 + 1, x^2 + 1$, con forma $C(x^2 + 1) \oplus C(x^2 + 1)$ (la matrice $A$).
2. Quattro. I divisori elementari per $x$ sono $x^2$ oppure $x, x$, e per $x - 1$ sono $(x - 1)^2$ oppure $x - 1, x - 1$. Le quattro liste di fattori invarianti sono $x^2 (x - 1)^2$; $x$ e $x(x - 1)^2$; $x - 1$ e $x^2 (x - 1)$; e $x(x - 1)$ due volte.
:::

::: solution exr:rcf-compute-similar
1. Tutte e tre hanno $\chi = x^4 - 2x^3 - x^2 + 4x - 2 = (x - 1)^2 (x^2 - 2)$.
2. $A$ e $B$ hanno i fattori invarianti $x - 1$ e $x^3 - x^2 - 2x + 2 = (x - 1)(x^2 - 2)$. $C$ ha l'unico fattore invariante $\chi$, quindi è ciclica. Quindi $A \sim B$, e $C$ non è simile a nessuna delle due.
3. $x^2 - 2$ non ha radice razionale, quindi $\chi$ non si spezza su $\mathbb{Q}$. Su $\mathbb{R}$ le stesse coppie sono simili, per il @thm:rcf-field-independent. Le forme di Jordan su $\mathbb{R}$ sono $\operatorname{diag}(1, 1, \sqrt{2}, -\sqrt{2})$ per $A$ e $B$, e $J_2(1) \oplus \operatorname{diag}(\sqrt{2}, -\sqrt{2})$ per $C$.
:::

::: solution exr:rcf-lean
Riscrivi con la formula $\chi_M = x^2 - (\operatorname{tr} M) x + \det M$ per una matrice $2 \times 2$, quindi calcola la traccia e il determinante:

```lean
open Polynomial Matrix

example (a₀ a₁ : ℚ) :
    (!![0, -a₀; 1, -a₁] : Matrix (Fin 2) (Fin 2) ℚ).charpoly = X ^ 2 + C a₁ * X + C a₀ := by
  rw [Matrix.charpoly_fin_two]
  simp [Matrix.trace_fin_two, Matrix.det_fin_two]
```

La traccia è $-a_1$ e il determinante è $0 \cdot (-a_1) - (-a_0) \cdot 1 = a_0$.
:::

::: hint exr:rcf-transpose
$xI - A^{\mathsf T} = (xI - A)^{\mathsf T}$. Se $P(xI - A)Q = D$ è diagonale, prendi la trasposta. La trasposta di una matrice elementare è elementare, e $D^{\mathsf T} = D$.
:::

::: hint exr:rcf-f2-classes
Conta le liste di fattori invarianti su $\mathbb{F}_2$ i cui gradi hanno somma $3$. Un fattore di grado $3$: $8$ polinomi monici. Un fattore $d_1$ di grado $1$ che divide $d_2$ di grado $2$: $2 \cdot 2 = 4$. Tre fattori uguali di grado $1$: $2$.
:::

::: hint exr:rcf-commutant
Sia $v$ un vettore ciclico. Allora $Sv = p(T)v$ per un certo $p$. Dimostra che $S T^k v = p(T) T^k v$ per ogni $k$. Per la seconda parte, prendi $T = I$ su $F^2$.
:::

::: hint exr:rcf-max-vector
Scomponi $m_T = q_1^{e_1} \cdots q_r^{e_r}$. Poiché $(m_T / q_j)(T) \neq 0$, qualche $u_j$ soddisfa $(m_T / q_j)(T) u_j \neq 0$. Dimostra che $w_j = (m_T / q_j^{e_j})(T) u_j$ ha $m_{T, w_j} = q_j^{e_j}$. Poi dimostra che $w = w_1 + \dots + w_r$ ha $m_{T,w} = m_T$, usando il @lem:minp-coprime-kernels.
:::

::: hint exr:rcf-cancellation
Per il @thm:rcf-elementary-form, i divisori elementari di una matrice a blocchi diagonali sono quelli dei blocchi, messi insieme. Togli quelli di $C$ da entrambe le liste.
:::

::: hint exr:rcf-frobenius
Dopo le due divisioni, $(xI - B)(P_1 - Q_1)(xI - A) = (xI - B)R - S(xI - A)$. Il membro di destra ha grado al massimo $1$ in $x$. Quindi $P_1 = Q_1$, e i coefficienti di $x$ e di $1$ danno $R = S$ e $BS = SA$. Per un polinomio matriciale $W(x) = \sum_k W_k x^k$, poni $W_\ell(B) = \sum_k B^k W_k$; allora $S = P_\ell(B)$. Fai lo stesso per $P(x)^{-1}$, con $A$ e $B$ scambiati, per ottenere $S'$. Prendi il valore in $B$ di $I = P(x) P(x)^{-1}$, e usa $B^k S = S A^k$, per ottenere $S S' = I$.
:::

::: hint exr:rcf-smith-integers
1. Sottrai $3$ volte la riga $1$ dalla riga $2$, poi $2$ volte la colonna $1$ dalla colonna $2$, e cambia un segno: $\operatorname{diag}(2, 4)$. I MCD sono $D_1 = 2$ e $D_2 = |\det M| = 8$.
2. Se $PMQ = D$ con $P$ e $Q$ invertibili su $\mathbb{Z}$, allora $v \mapsto Pv$ manda $M \mathbb{Z}^2$ su $D \mathbb{Z}^2 = 2\mathbb{Z} \oplus 4\mathbb{Z}$, come nella dimostrazione del @thm:rcf-rational-form.
:::
