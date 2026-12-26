---
title: Esercizi
source: content/A6-modules/13-central-simple-algebras/exercises.md
source_hash: "3f287994"
translator: agent
reviewed_by: ""
---

::: exercise exr:csa-arith {level=1}
Lavora in $(2, -3)_{\mathbb{Q}}$.

1. Calcola $(1 + i)(j + ij)$ e $(j + ij)(1 + i)$.
2. Calcola $N(1 + i)$, $N(j + ij)$ e le norme dei due prodotti, e verifica che $N(xy) = N(x)N(y)$.
3. Trova l'inverso di $1 + j$.
:::

::: exercise exr:csa-square-minus-one {level=1}
1. Trova tutti gli $x \in \mathbb{H}$ tali che $x^2 = -1$.
2. Il polinomio $t^2 + 1$ ha al più due radici in un campo. Perché il punto 1 non contraddice questo fatto?
:::

::: exercise exr:csa-which-division {level=1}
Stabilisci quali tra $(-1, 2)_{\mathbb{Q}}$, $(-1, -3)_{\mathbb{Q}}$ e $(3, -3)_{\mathbb{Q}}$ sono anelli a divisione. Per ciascuno che non lo è, trova un elemento non nullo di norma $0$.
:::

::: exercise exr:csa-compose-rotations {level=2}
Sia $r_1$ la rotazione di $\pi/2$ attorno a $i$, e $r_2$ la rotazione di $\pi/2$ attorno a $j$, come nella @prop:csa-rotations. Trova l'asse e l'angolo di $r_2 \circ r_1$ con un prodotto di due quaternioni. Verifica la risposta con le matrici $3 \times 3$ di $r_1$ e $r_2$.
:::

::: exercise exr:csa-iso-rules {level=2}
Siano $a, b, c \in k$ non nulli, con $1 + 1 \neq 0$ in $k$. Dimostra i seguenti isomorfismi con il @lem:csa-quaternion-maps.

1. $(a, b)_k \cong (b, a)_k$.
2. $(a, b)_k \cong (a, -ab)_k$.
3. $(a, b)_k \cong (ac^2, b)_k$.
4. $(a, 1 - a)_k \cong M_2(k)$ per $a \neq 1$.
:::

::: exercise exr:csa-det-norm {level=2}
Sia $\varphi : (-1, -1)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$ l'isomorfismo dato dall'@eq:csa-fp-matrices.

1. Dimostra che $\det \varphi(x) = N(x)$ per ogni $x$.
2. Deduci che $(-1, -1)_{\mathbb{F}_3}$ ha esattamente $33$ elementi di norma $0$.
:::

::: exercise exr:csa-real-quaternions {level=2}
Siano $a, b \in \mathbb{R}$ non nulli. Dimostra che $(a, b)_{\mathbb{R}} \cong \mathbb{H}$ quando $a < 0$ e $b < 0$, e che $(a, b)_{\mathbb{R}} \cong M_2(\mathbb{R})$ altrimenti.
:::

::: exercise exr:csa-conjugate-fields {level=2}
Siano
$$ A = \begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix}, \qquad B = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix} $$
in $M_2(\mathbb{Q})$. Il quadrato di entrambe è $2$, quindi $\sqrt 2 \mapsto A$ e $\sqrt 2 \mapsto B$ sono due applicazioni $\mathbb{Q}(\sqrt 2) \to M_2(\mathbb{Q})$. Trova una matrice invertibile $U$ tale che $UAU^{-1} = B$, come promette il @thm:csa-skolem-noether. (Suggerimento: confronta le basi $e_1, Ae_1$ e $e_1, Be_1$ di $\mathbb{Q}^2$.)
:::

::: exercise exr:csa-no-embedding {level=2}
1. Sia $B \subseteq M_4(k)$ l'insieme delle matrici $\begin{bmatrix} X & 0 \\ 0 & X \end{bmatrix}$ con $X \in M_2(k)$. Trova $C_{M_4(k)}(B)$ e verifica il @thm:csa-double-centralizer.
2. Dimostra che $M_2(k)$ non è isomorfo a nessuna sottoalgebra di $M_3(k)$.
3. Dimostra che $\mathbb{H}$ non è isomorfo a nessuna sottoalgebra di $M_2(\mathbb{R})$, e che invece lo è a una sottoalgebra di $M_4(\mathbb{R})$.
:::

::: exercise exr:csa-simple-needed {level=2}
1. Siano $f, g : k \times k \to M_2(k)$ date da $f(x, y) = \operatorname{diag}(x, y)$ e $g(x, y) = x \cdot 1$. Dimostra che entrambe sono omomorfismi di algebre e che nessun elemento invertibile $u$ soddisfa $g = ufu^{-1}$. Quale ipotesi del @thm:csa-skolem-noether non è verificata?
2. Sia $B = \{ \operatorname{diag}(x, x, y) \}$ in $M_3(k)$. Trova $C_{M_3(k)}(B)$ e dimostra che la formula sulle dimensioni del @thm:csa-double-centralizer non vale.
:::

::: exercise exr:csa-quadratic-subfields {level=2}
1. Sia $c \in \mathbb{Q}$ un numero che non è un quadrato. Dimostra che $\mathbb{Q}(\sqrt c)$ è isomorfo a un sottocampo $K$ di $M_2(\mathbb{Q})$ con $C(K) = K$. Deduci che $M_2(\mathbb{Q})$ ha sottocampi di grado $2$ non isomorfi tra loro.
2. Dimostra che $\mathbb{Q}(\sqrt c)$ è isomorfo a un sottocampo di $(-1, -1)_{\mathbb{Q}}$ solo se $c < 0$, e trova questi sottocampi per $c = -1, -2, -3$.
:::

::: exercise exr:csa-count-zeros {level=3}
Sia $p$ un primo dispari. Dimostra che $x^2 + y^2 + 1 = 0$ ha $p - 1$ soluzioni in $\mathbb{F}_p^2$ quando $p \equiv 1 \pmod 4$, e $p + 1$ soluzioni quando $p \equiv 3 \pmod 4$. (Suggerimento: nel primo caso $-1 = s^2$, e $x^2 + y^2 = (x + sy)(x - sy)$. Nel secondo caso, prendi una soluzione e traccia le rette per essa.)
:::

::: exercise exr:csa-degree-two {level=3}
Sia $1 + 1 \neq 0$ in $k$, e sia $A$ centrale semplice su $k$ di dimensione $4$. Dimostra che $A \cong (a, b)_k$ per opportuni $a, b$. (Suggerimento: se $A$ è un anello a divisione, prendi $x \notin k$, completa il quadrato nel suo polinomio minimo per ottenere $i$ con $i^2 = a$, e applica il @thm:csa-skolem-noether a $i \mapsto -i$.)
:::

::: exercise exr:csa-tensor-quaternions {level=3}
Sia $A = (a, b)_k$ con base $1, i, j, ij$, e $A' = (a, b')_k$ con base $1, i', j', i'j'$.

1. Dimostra che $i \otimes 1$ e $j \otimes j'$ generano una sottoalgebra $B \cong (a, bb')_k$ di $A \otimes A'$.
2. Dimostra che $1 \otimes j'$ e $i \otimes i'$ generano una sottoalgebra $B' \cong M_2(k)$ che commuta con $B$.
3. Deduci che $A \otimes A' \cong (a, bb')_k \otimes M_2(k)$, quindi $[(a, b)_k][(a, b')_k] = [(a, bb')_k]$ in $\operatorname{Br}(k)$.
:::

::: exercise exr:csa-brauer1929 {level=4 source=brauer1929}
Questo è un risultato dell'articolo di Brauer del 1929. Sia $D$ un'algebra a divisione centrale su $k$ di grado $n$, e sia $K \supseteq k$ un campo con $[K : k] = m$ finito che spezza $D$.

1. L'isomorfismo $D \otimes K \cong M_n(K)$ rende $V = K^n$ un $D$-modulo sinistro. Dimostra che $V$ è un $D$-modulo libero, e deduci che $n$ divide $m$.
2. Sia $m = n$. Dimostra che $V \cong D$ come $D$-moduli sinistri. Usa l'azione di $K$ su $V$ e $\operatorname{End}_D(D) \cong D^{\mathrm{op}}$ per dimostrare che $K$ è isomorfo a un sottocampo massimale di $D$.
:::

::: exercise exr:csa-cartan-brauer-hua {level=4}
Sia $D$ un anello a divisione, e sia $K \subseteq D$ un sottoanello a divisione tale che $uKu^{-1} \subseteq K$ per ogni elemento invertibile $u$ di $D$.

1. Siano $a \in K$ e $b \notin K$. Poni $a_1 = bab^{-1}$ e $a_2 = (1 + b)a(1 + b)^{-1}$. Dimostra che $a - a_2 = (a_2 - a_1)b$, e deduci che $ab = ba$.
2. Deduci che $K = D$ oppure $K$ è contenuto nel centro di $D$.
3. Trova i sottoanelli a divisione di $\mathbb{H}$ con questa proprietà.
:::

::: exercise exr:csa-compute-split {level=2 compute=true}
Per ogni primo dispari $p < 50$, trova lo zero $(x, y)$ di $x^2 + y^2 + 1$ in $\mathbb{F}_p^2$ con il valore di $x$ più piccolo, e per tale $x$ il valore di $y$ più piccolo. Scrivi la matrice $J$ dell'@eq:csa-fp-matrices, e verifica con un programma, come `Split` in `examples/A6/quaternion`, che $i \mapsto I$, $j \mapsto J$ è moltiplicativa. Per quali $p$ è $x = 0$, e perché?
:::

::: exercise exr:csa-lean {level=2 lean=true}
In Mathlib, l'istanza `littleWedderburn` stabilisce che un anello a divisione finito è un campo. Dimostra che due elementi di un anello a divisione finito commutano.

```lean
example (D : Type*) [DivisionRing D] [Finite D] (a b : D) : a * b = b * a := by
  sorry
```
:::
