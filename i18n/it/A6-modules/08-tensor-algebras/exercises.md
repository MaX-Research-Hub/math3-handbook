---
title: Esercizi
source: content/A6-modules/08-tensor-algebras/exercises.md
source_hash: "fd66b477"
translator: agent
reviewed_by: ""
---

::: exercise exr:talg-dimensions {level=1}
Sia $k$ un campo.

1. Trova le dimensioni di $T^3(k^2)$, $S^3(k^2)$ e $\Lambda^3(k^2)$.
2. Per $V = k^n$, dimostra che $\dim S^2(V) + \dim \Lambda^2(V) = \dim T^2(V)$.
:::

::: exercise exr:talg-wedge {level=1}
In $\Lambda(\mathbb{Z}^2)$, calcola $(e_1 + e_2) \wedge (e_1 - e_2)$ e $(e_1 + 2e_2) \wedge (3e_1 + 4e_2)$. Confronta i coefficienti con i determinanti.
:::

::: exercise exr:talg-fitting-z4 {level=1}
Trova gli ideali di Fitting dei gruppi $\mathbb{Z}/4$, $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ e $\mathbb{Z}$ su $\mathbb{Z}$. Quale ideale distingue i primi due?
:::

::: exercise exr:talg-wedge-z2z2 {level=2}
Sia $M = \mathbb{Z}/2 \oplus \mathbb{Z}/2$ su $\mathbb{Z}$, con generatori $e_1$ ed $e_2$.

1. Dimostra che $\Lambda^2(M)$ è generato da $e_1 \wedge e_2$, e che $\Lambda^k(M) = 0$ per $k \geq 3$.
2. Usa l'applicazione $((a, b), (c, d)) \mapsto ad - bc$ modulo $2$ per dimostrare che $\Lambda^2(M) \cong \mathbb{Z}/2$.
3. Dimostra nello stesso modo che $\Lambda^2(\mathbb{Z}/4 \oplus \mathbb{Z}/6) \cong \mathbb{Z}/2$.
:::

::: exercise exr:talg-sym-sum {level=2}
Siano $M$ e $N$ moduli. Usa la proprietà universale del @thm:talg-polynomials e il punto 3 del @thm:tnsm-algebra per dimostrare che $S(M) \otimes S(N) \cong S(M \oplus N)$ come algebre. Che cosa si ottiene per $M = N = R$?
:::

::: exercise exr:talg-det-z6 {level=2}
Sia $A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 1 \\ 1 & 0 & 1 \end{bmatrix}$ su $\mathbb{Z}/6$.

1. Trova $\det A$ e $\operatorname{adj}(A)$. $A$ è invertibile?
2. Usa l'@eq:talg-adjugate per trovare $v \neq 0$ in $(\mathbb{Z}/6)^3$ con $Av = 0$.
3. $A$ è invertibile su $\mathbb{Z}/5$? Su $\mathbb{Z}/9$?
:::

::: exercise exr:talg-clifford-split {level=2}
1. Dimostra che $\operatorname{Cl}(\mathbb{R}, x^2) \cong \mathbb{R}[x]/(x^2 - 1)$.
2. Dimostra che $e \mapsto (1, -1)$ induce un isomorfismo $\operatorname{Cl}(\mathbb{R}, x^2) \cong \mathbb{R} \times \mathbb{R}$. Trova i due idempotenti $u \neq 0, 1$ con $u^2 = u$.
:::

::: exercise exr:talg-presented-symmetric {level=2}
Sia $M$ un modulo con matrice di presentazione $A = (a_{ij})$ con $n$ righe e $k$ colonne. Sia $J$ l'ideale di $R[x_1, \dots, x_n]$ generato dalle $k$ forme lineari $\ell_j = \sum_i a_{ij} x_i$. Dimostra che $S(M) \cong R[x_1, \dots, x_n]/J$. Usa questo risultato per trovare di nuovo $S(\mathbb{Z}/2)$, e $S(\mathbb{Z} \oplus \mathbb{Z}/3)$.
:::

::: exercise exr:talg-fitting-generators {level=2}
Sia $R = \mathbb{Z}[x]$ e $I = (2, x)$, visto come $R$-modulo con generatori $2$ e $x$.

1. Dimostra che le relazioni sono i multipli di $(-x, 2)$.
2. Trova gli ideali di Fitting di $I$, e deduci che $I$ non è principale.
3. Trova gli ideali di Fitting di $R/I \cong \mathbb{Z}/2$ come $R$-modulo.
:::

::: exercise exr:talg-cayley-hamilton-two {level=2}
1. Per $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ su un anello commutativo, verifica direttamente che $A^2 - (a + d)A + (ad - bc)I = 0$.
2. Sia $A$ una matrice $n \times n$ con $\det A$ invertibile. Usa il @thm:talg-cayley-hamilton per scrivere $A^{-1}$ come polinomio in $A$.
:::

::: exercise exr:talg-even-clifford {level=2}
Siano $e_1, \dots, e_n$ una base ortogonale di $(V, q)$, con $n \geq 1$. La parte pari $\operatorname{Cl}^0(V, q)$ è il sottospazio generato dagli $e_S$ con $|S|$ pari.

1. Dimostra che $\operatorname{Cl}^0(V, q)$ è una sottoalgebra di dimensione $2^{n-1}$.
2. Dimostra che $\operatorname{Cl}^0(\mathbb{R}^2, -x^2 - y^2) \cong \mathbb{C}$.
:::

::: exercise exr:talg-compute {level=2 compute=true}
Usa `Mul` e `Fitting` di `examples/A6/algebras`, oppure un programma tuo che segua l'@alg:talg-clifford e l'@alg:talg-fitting.

1. Stampa la tabella $8 \times 8$ dei prodotti $e_S e_T$ in $\operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$.
2. Sia $w = e_{123}$. Verifica che $w$ commuta con ogni $e_S$, che $w^2 = 1$, e che $u = (1 + w)/2$ soddisfa $u^2 = u$.
3. Trova gli ideali di Fitting del gruppo con matrice di presentazione $\begin{bmatrix} 6 & 4 & 0 \\ 2 & 0 & 8 \end{bmatrix}$, e scrivi il gruppo in forma di Smith.
:::

::: exercise exr:talg-lean {level=2 lean=true}
In Mathlib, `ExteriorAlgebra.ι R` è l'applicazione $M \to \Lambda(M)$, e `ExteriorAlgebra.ι_sq_zero` afferma che `ι R m * ι R m = 0`. Dimostra l'@eq:talg-anticommute per $M = \mathbb{Q}^3$. Sviluppa il quadrato di $u + v$ come nel testo.

```lean
example (u v : Fin 3 → ℚ) :
    ExteriorAlgebra.ι ℚ u * ExteriorAlgebra.ι ℚ v =
      -(ExteriorAlgebra.ι ℚ v * ExteriorAlgebra.ι ℚ u) := by
  sorry
```
:::

::: exercise exr:talg-annihilator-power {level=3}
Sia $M$ un modulo generato da $n$ elementi.

1. Dimostra che $\operatorname{Ann}(M)^n \subseteq \operatorname{Fitt}_0(M) \subseteq \operatorname{Ann}(M)$.
2. Verifica entrambe le inclusioni per $M = \mathbb{Z}/2 \oplus \mathbb{Z}/2$, con $n = 2$. Quale delle due è un'uguaglianza?
3. Deduci che $\operatorname{Fitt}_0(M)$ e $\operatorname{Ann}(M)$ sono contenuti negli stessi ideali primi di $R$.
:::

::: exercise exr:talg-block-det {level=3}
Sia $A$ una matrice $p \times p$, $B$ una matrice $p \times s$ e $D$ una matrice $s \times s$ su un anello commutativo. Dimostra che
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \det D $$
in due modi: per trasferimento da $\mathbb{Q}$, come nella dimostrazione della @prop:talg-adjugate, e per l'@eq:talg-det-top.
:::

::: exercise exr:talg-wedge-rank {level=3}
Sia $R \neq 0$ un anello commutativo.

1. Usa $\Lambda^n$ e il @thm:talg-exterior-basis per dimostrare che $R^m \cong R^n$ implica $m = n$. Confronta con il @cor:lmod-ibn-commutative.
2. Sia $R^m \to R^n$ un'applicazione lineare suriettiva. Dimostra che $\Lambda^n$ di questa applicazione è suriettiva, e deduci che $m \geq n$.
:::

::: exercise exr:talg-clifford1878 {level=4 source=clifford1878}
Clifford determinò la struttura delle algebre di $-x_1^2 - \dots - x_n^2$ [@clifford1878]. Sia $C = \operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$ e $w = e_{123}$.

1. Dimostra che $w$ è centrale e $w^2 = 1$, e che $u_\pm = (1 \pm w)/2$ sono idempotenti centrali con $u_+ + u_- = 1$ e $u_+ u_- = 0$.
2. Dimostra che $i = e_{23}$, $j = e_3 e_1$ e $k = e_{12}$ soddisfano l'@eq:rng-hamilton-rules, quindi la parte pari $C^0$ è isomorfa a $\mathbb{H}$.
3. Dimostra che $x \mapsto (xu_+, xu_-)$ induce $C \cong Cu_+ \times Cu_-$, e che $Cu_\pm \cong \mathbb{H}$. Quindi $C \cong \mathbb{H} \times \mathbb{H}$.
:::

::: exercise exr:talg-fitting1936 {level=4 source=fitting1936}
Gli invarianti di Fitting determinano un modulo su un dominio a ideali principali, ma non su anelli più grandi [@fitting1936]. Sia $R = k[x, y]$ per un campo $k$.

1. Dimostra che $R \oplus R/(x, y)$ ha matrice di presentazione $\begin{bmatrix} 0 & 0 \\ x & y \end{bmatrix}$, e trova i suoi ideali di Fitting.
2. Confronta con l'ideale $(x, y)$ dell'@ex:talg-fitting-xy, e dimostra che i due moduli non sono isomorfi.
3. Su un dominio a ideali principali, dimostra che due moduli finitamente generati con gli stessi ideali di Fitting sono isomorfi.
:::
