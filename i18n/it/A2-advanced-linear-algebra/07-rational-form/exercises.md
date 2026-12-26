---
title: Esercizi
source: content/A2-advanced-linear-algebra/07-rational-form/exercises.md
source_hash: "080570b0"
translator: agent
reviewed_by: ""
---

::: exercise exr:rcf-companion {level=1}
Scrivi la matrice compagna di ciascun polinomio e verifica che il suo polinomio caratteristico sia il polinomio: $x^2 - 3x + 2$, $x^3 + 1$ e $(x - 1)^3$.
:::

::: exercise exr:rcf-three-by-three {level=1}
Trova i fattori invarianti e la forma canonica razionale di ciascuna matrice su $\mathbb{Q}$.
$$ \begin{bmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \quad \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}. $$
:::

::: exercise exr:rcf-cyclic-vector {level=1}
Sia $A$ la terza matrice dell'@exr:rcf-three-by-three. Dimostra che $e_1$ non è un vettore ciclico di $A$ e che $v = (0, 1, 1)$ lo è. Trova $S$ tale che $S^{-1} A S = C(\chi_A)$.
:::

::: exercise exr:rcf-smith-forms {level=2}
Trova la forma di Smith di ciascuna matrice su $\mathbb{Q}[x]$, sia tramite l'@alg:rcf-smith sia tramite i MCD dei minori.
$$ \begin{bmatrix} x & x^2 \\ x^3 & x^5 \end{bmatrix}, \qquad \begin{bmatrix} x & 1 & 0 \\ 0 & x & 1 \\ 1 & 0 & x \end{bmatrix}. $$
:::

::: exercise exr:rcf-similar-pairs {level=2}
Quali di queste matrici sono simili su $\mathbb{Q}$?
$$ A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \quad B = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad C = \begin{bmatrix} 2 & 1 \\ -1 & 0 \end{bmatrix}, \quad D = \begin{bmatrix} 0 & -1 \\ 1 & 2 \end{bmatrix}. $$
:::

::: exercise exr:rcf-dictionary {level=2}
Traduci ciascun enunciato su un operatore $T$ su $V$ nel linguaggio del modulo $V_T$.

1. $T$ ha un autovettore con autovalore $\lambda$.
2. $V = W_1 \oplus W_2$, con $W_1$ e $W_2$ invarianti per $T$.
3. $T$ è nilpotente.
4. L'operatore $S$ su $V$ commuta con $T$.
:::

::: exercise exr:rcf-min-char {level=2}
Una matrice $A$ su $\mathbb{Q}$ ha fattori invarianti $x + 1$, $(x + 1)(x - 2)$ e $(x + 1)(x - 2)^2$. Trova la sua dimensione, $\chi_A$, $m_A$, i suoi divisori elementari e la sua forma di Jordan.
:::

::: exercise exr:rcf-count-classes {level=2}
1. Quante classi di similitudine di matrici $4 \times 4$ su $\mathbb{Q}$ hanno $\chi = (x^2 + 1)^2$? Scrivi la forma canonica razionale di ciascuna.
2. Lo stesso per $\chi = x^2 (x - 1)^2$.
:::

::: exercise exr:rcf-compute-similar {level=2 compute=true}
Sia
$$ A = \begin{bmatrix} 0 & -1 & 1 & 1 \\ 0 & 1 & 0 & 0 \\ 0 & -1 & 1 & -1 \\ 1 & 1 & -1 & 0 \end{bmatrix}, \quad B = \begin{bmatrix} -4 & -7 & -5 & 3 \\ 0 & 1 & 0 & 0 \\ 2 & 3 & 3 & -1 \\ -1 & -1 & -1 & 2 \end{bmatrix}, \quad C = \begin{bmatrix} 3 & -2 & -1 & 0 \\ 7 & -4 & 6 & -8 \\ -4 & 2 & -9 & 10 \\ -6 & 3 & -10 & 12 \end{bmatrix}. $$

1. Trova $\chi$ di ciascuna matrice con `CharPoly` in `examples/A2/minpoly`.
2. Trova i fattori invarianti di ciascuna con `InvariantFactors` in `examples/A2/smith` e stabilisci quali coppie sono simili su $\mathbb{Q}$ con `Similar`.
3. Perché nessuna delle tre ha una forma di Jordan su $\mathbb{Q}$? Quali sono simili su $\mathbb{R}$?
:::

::: exercise exr:rcf-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che la matrice compagna di $x^2 + a_1 x + a_0$ ha questo polinomio caratteristico: per `a₀ a₁ : ℚ`, la matrice `!![0, -a₀; 1, -a₁]` ha `charpoly = X ^ 2 + C a₁ * X + C a₀`. Usa la formula per il polinomio caratteristico di una matrice $2 \times 2$.
:::

::: lean exr:rcf-lean
:::

::: exercise exr:rcf-transpose {level=3}
Dimostra che ogni matrice quadrata $A$ su un campo è simile alla sua trasposta $A^{\mathsf T}$.
:::

::: exercise exr:rcf-f2-classes {level=3}
Dimostra che esistono esattamente $14$ classi di similitudine di matrici $3 \times 3$ su $\mathbb{F}_2$.
:::

::: exercise exr:rcf-commutant {level=3}
Sia $T$ ciclico. Dimostra che ogni operatore $S$ con $ST = TS$ è un polinomio in $T$. Trova un operatore $T$ non ciclico per cui ciò non vale.
:::

::: exercise exr:rcf-max-vector {level=3}
Dimostra senza la forma di Smith che ogni $T$ ha un vettore $v$ con $m_{T,v} = m_T$. Deduci direttamente il @cor:rcf-cyclic-test: se $m_T = \chi_T$, allora $T$ è ciclico.
:::

::: exercise exr:rcf-cancellation {level=3}
Siano $A$, $B$ e $C$ matrici quadrate, con $A$ e $B$ della stessa dimensione. Dimostra che se $A \oplus C \sim B \oplus C$, allora $A \sim B$.
:::

::: exercise exr:rcf-frobenius {level=4 source=frobenius1879}
Frobenius dimostrò che $xI - A \approx xI - B$ implica $A \sim B$ usando solo l'algebra delle matrici e senza moduli. Supponi $P(x)(xI - A) = (xI - B)Q(x)$, con $P$ e $Q$ invertibili su $F[x]$. Dividi a sinistra e a destra per le matrici moniche di grado $1$, come in $P(x) = (xI - B)P_1(x) + S$ e $Q(x) = Q_1(x)(xI - A) + R$, con $S$ e $R$ costanti. Dimostra che $S = R$ e $BS = SA$. Poi mostra che $S$ è invertibile, quindi $B = SAS^{-1}$.
:::

::: exercise exr:rcf-smith-integers {level=4 source=smith1861}
L'algoritmo del @thm:rcf-smith-form funziona su $\mathbb{Z}$, con la divisione euclidea tra interi al posto della divisione tra polinomi.

1. Trova la forma di Smith di $M = \begin{bmatrix} 2 & 4 \\ 6 & 8 \end{bmatrix}$ su $\mathbb{Z}$ e verificala con i MCD dei minori.
2. Dimostra che il gruppo $\mathbb{Z}^2 / M\mathbb{Z}^2$ è isomorfo a $\mathbb{Z}/2 \oplus \mathbb{Z}/4$ e che ha $|\det M|$ elementi.
:::
