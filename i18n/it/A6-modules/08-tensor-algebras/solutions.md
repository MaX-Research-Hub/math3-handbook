---
title: Soluzioni
source: content/A6-modules/08-tensor-algebras/solutions.md
source_hash: "8f16b3a1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:talg-tensor-algebra
1. $(x + y)^2 = xx + xy + yx + yy$, e $(x + y)^3$ è la somma di tutte le $8$ parole di lunghezza $3$.
2. $T^3(\mathbb{Z}^3)$ ha rango $3^3 = 27$. La somma ha rango $1 + 3 + 9 + 27 = 40$.
3. $F(yxy) = E_{21}E_{12}E_{21} = E_{22}E_{21} = E_{21}$, e $F((xy)^5) = E_{11}^5 = E_{11}$.
:::

::: answer chk:talg-symmetric
1. Rango $4$: $x^3, x^2y, xy^2, y^3$. Rango $10$: $x^3, y^3, z^3$, i sei del tipo $x^2y$, e $xyz$.
2. $(x + y)^3 = x^3 + 3x^2y + 3xy^2 + y^3$. Le $8$ parole si suddividono in classi di $1, 3, 3, 1$ parole.
3. Come nell'@ex:talg-sym-z2, $\mathbb{Z}/3$ è ciclico, quindi ogni $x \otimes y - y \otimes x$ è $0$. L'ideale $I$ generato da questi elementi è $0$, e $S(\mathbb{Z}/3) \cong \mathbb{Z}[x]/(3x)$.
:::

::: answer chk:talg-exterior
1. $(e_1 + e_3) \wedge (e_2 - e_1) = e_{12} - e_{23} + e_{13}$, poiché $e_3 \wedge e_2 = -e_{23}$ e $e_3 \wedge e_1 = -e_{13}$. Inoltre $e_{13} \wedge e_2 = -e_{123}$, con la sola coppia $(3, 2)$.
2. $\binom{4}{2} = 6$. La parte pari ha rango $1 + 6 + 1 = 8$.
3. $\mathbb{Z}/6$ è generato da un solo elemento, quindi $\Lambda^2(\mathbb{Z}/6) = 0$.
:::

::: answer chk:talg-determinants
1. Il primo determinante è $-5 = 1$, quindi l'inversa è l'aggiunta $\begin{bmatrix} 1 & 4 \\ 3 & 1 \end{bmatrix}$. Il secondo determinante è $3$, che non è un elemento invertibile.
2. $\chi_A(x) = \det \begin{bmatrix} x & -1 \\ -t & x \end{bmatrix} = x^2 - t$, e $A^2 = tI$.
3. $f(e_{i+1}) = e_i$, quindi $f$ è suriettiva, e $f(e_1) = 0$. Il modulo non è finitamente generato.
:::

::: answer chk:talg-fitting
1. $\operatorname{Fitt}_0 = (60)$, $\operatorname{Fitt}_1 = (2)$ e $\operatorname{Fitt}_2 = \mathbb{Z}$. Quindi $d_1 = 2$, $d_2 = 30$, e il gruppo è $\mathbb{Z}/2 \oplus \mathbb{Z}/30$.
2. $\mathbb{Z}^2$: $0$, $0$, $\mathbb{Z}$. $\mathbb{Z} \oplus \mathbb{Z}/5$, con la colonna $(0, 5)$: $0$, $(5)$, $\mathbb{Z}$.
3. $R/(x^2)$: $(x^2)$ e $R$. $R/(x) \oplus R/(x)$: $(x^2)$, $(x)$ e $R$. Gli ideali $\operatorname{Fitt}_0$ coincidono, ma gli annullatori $(x^2)$ e $(x)$ no.
:::

::: answer chk:talg-clifford
1. $e_{12} e_{23} = e_1 e_2 e_2 e_3 = -e_{13}$. Per $e_{123}^2$, si ha $N = 3$ e il prodotto degli $a_i$ è $-1$, quindi $e_{123}^2 = 1$.
2. $(1 + e_1)^2 = 1 + 2e_1 + e_1^2 = 2(1 + e_1)$. Non è un elemento invertibile, poiché $(1 + e_1)(1 - e_1) = 1 - e_1^2 = 0$.
3. $q(e_1) = q(e_2) = 0$ e $B_q(e_1, e_2) = q(1, 1) = 1$. Quindi $e_1^2 = e_2^2 = 0$ e $e_1 e_2 + e_2 e_1 = 1$.
:::

## Esercizi

::: solution exr:talg-dimensions
1. $8$, $4$ e $0$.
2. $\binom{n+1}{2} + \binom{n}{2} = \frac{n(n+1) + n(n-1)}{2} = n^2$.
:::

::: solution exr:talg-wedge
$(e_1 + e_2) \wedge (e_1 - e_2) = -e_1 \wedge e_2 + e_2 \wedge e_1 = -2e_{12}$. Inoltre $(e_1 + 2e_2) \wedge (3e_1 + 4e_2) = 4e_{12} + 6e_2 \wedge e_1 = -2e_{12}$. Entrambi i coefficienti sono i determinanti delle matrici delle coordinate.
:::

::: solution exr:talg-fitting-z4
$\mathbb{Z}/4$ ha la matrice $(4)$, quindi $\operatorname{Fitt}_0 = (4)$ e $\operatorname{Fitt}_1 = \mathbb{Z}$. $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ dà $(4)$, $(2)$ e $\mathbb{Z}$. $\mathbb{Z}$ dà $0$ e $\mathbb{Z}$. $\operatorname{Fitt}_1$ distingue i primi due.
:::

::: solution exr:talg-wedge-z2z2
1. $\Lambda^2(M)$ è generato dagli $e_i \wedge e_j$. Qui $e_1 \wedge e_1 = e_2 \wedge e_2 = 0$ e $e_2 \wedge e_1 = -e_1 \wedge e_2$. Un prodotto di tre generatori ripete uno di essi, quindi è $0$.
2. Cambiare $a$ di $2$ cambia $ad - bc$ di $2d$, quindi l'applicazione è ben definita modulo $2$, e allo stesso modo per $b$, $c$ e $d$. È bilineare, e il suo valore su $(x, x)$ è $0$. Quindi induce un'applicazione lineare $L: \Lambda^2(M) \to \mathbb{Z}/2$ con $L(e_1 \wedge e_2) = 1$. Inoltre $2(e_1 \wedge e_2) = (2e_1) \wedge e_2 = 0$. Quindi $\Lambda^2(M) \cong \mathbb{Z}/2$.
3. Ancora $e_1 \wedge e_2$ genera, e $4(e_1 \wedge e_2) = 6(e_1 \wedge e_2) = 0$, quindi $2(e_1 \wedge e_2) = 0$. L'applicazione $ad - bc$ modulo $2$ è ben definita, poiché $4$ e $6$ sono pari. Manda $e_1 \wedge e_2$ in $1$.
:::

::: solution exr:talg-sym-sum
Le inclusioni danno $S(M), S(N) \to S(M \oplus N)$ (per il @thm:talg-polynomials), e il @thm:tnsm-algebra dà $\Phi(a \otimes b) = ab$. Viceversa, $(x, y) \mapsto x \otimes 1 + 1 \otimes y$ si estende a $\Psi$. Entrambe le composizioni fissano i generatori. Per $M = N = R$ si ritrova l'@ex:tnsm-polynomials.
:::

::: solution exr:talg-det-z6
1. Questa è la matrice dell'@ex:talg-adjugate-zt con $t = 1$. Quindi $\det A = 2$ e $\operatorname{adj}(A) = \begin{bmatrix} 1 & 5 & 1 \\ 1 & 1 & 5 \\ 5 & 1 & 1 \end{bmatrix}$ modulo $6$. Poiché $2$ non è un elemento invertibile di $\mathbb{Z}/6$, $A$ non è invertibile (per la @prop:talg-det-unit).
2. $A \cdot 3\operatorname{adj}(A) = 6I = 0$. La prima colonna di $3\operatorname{adj}(A)$ è $v = (3, 3, 3)$, e $Av = (6, 6, 6) = 0$.
3. Su $\mathbb{Z}/5$ e su $\mathbb{Z}/9$, $2$ è un elemento invertibile, quindi $A$ è invertibile in entrambi i casi.
:::

::: solution exr:talg-clifford-split
1. $T(\mathbb{R}) = \mathbb{R}[x]$, e $J_q$ è generato dagli elementi $a^2x^2 - a^2$, quindi $J_q = (x^2 - 1)$.
2. $f(a) = (a, -a)$ soddisfa $f(a)^2 = q(a) \cdot 1$, quindi si estende a $\Phi$, che è suriettiva tra spazi di dimensione $2$. Gli idempotenti sono $(1 \pm e)/2$.
:::

::: solution exr:talg-presented-symmetric
Sia $\pi: R^n \to M$ che manda $e_i$ nel generatore $i$. Per il @thm:talg-polynomials, $\pi$ induce $R[x_1, \dots, x_n] \to S(M)$, che annulla ogni $\ell_j$, quindi induce $\Phi: R[x]/J \to S(M)$. Viceversa, $\pi(v) \mapsto \sum_i v_i x_i + J$ è ben definita, quindi si estende a $\Psi$. Entrambe le composizioni fissano i generatori. Per $\mathbb{Z}/2$ si ottiene $\mathbb{Z}[x]/(2x)$. Per $\mathbb{Z} \oplus \mathbb{Z}/3$, con la colonna $(0, 3)$, si ottiene $\mathbb{Z}[x_1, x_2]/(3x_2)$.
:::

::: solution exr:talg-fitting-generators
1. Sia $2a + xb = 0$. Allora $x$ divide $2a$, e $x$ è primo nel dominio a fattorizzazione unica $\mathbb{Z}[x]$, quindi $a = xg$. Allora $b = -2g$, e $(a, b) = -g(-x, 2)$.
2. Con la colonna $(-x, 2)$: $0$, $(2, x)$ e $R$. Poiché $R/(2, x) \cong \mathbb{Z}/2$, $\operatorname{Fitt}_1(I) \neq R$, e $I$ richiede due generatori.
3. $R/I$ ha un generatore e la matrice $\begin{bmatrix} 2 & x \end{bmatrix}$. Quindi $\operatorname{Fitt}_0 = (2, x)$ e $\operatorname{Fitt}_1 = R$.
:::

::: solution exr:talg-cayley-hamilton-two
1. $A^2 = \begin{bmatrix} a^2 + bc & ab + bd \\ ca + dc & cb + d^2 \end{bmatrix}$ e $(a + d)A = \begin{bmatrix} a^2 + ad & ab + bd \\ ac + cd & ad + d^2 \end{bmatrix}$. La differenza è $(bc - ad)I$.
2. Da $\chi_A(A) = 0$, $A(A^{n-1} + c_{n-1}A^{n-2} + \dots + c_1 I) = -c_0 I$. Qui $c_0 = \chi_A(0) = \det(-A) = (-1)^n \det A$ è un elemento invertibile. Quindi $A^{-1} = -c_0^{-1}(A^{n-1} + c_{n-1}A^{n-2} + \dots + c_1 I)$.
:::

::: solution exr:talg-even-clifford
1. Per l'@eq:talg-blade, $e_S e_T$ è un multiplo di $e_{S \triangle T}$, e $|S \triangle T| = |S| + |T| - 2|S \cap T|$. Esistono $2^{n-1}$ sottoinsiemi pari, poiché $(1 + 1)^n + (1 - 1)^n$ è il doppio di tale numero.
2. La base è $1, e_{12}$, con $e_{12}^2 = -1$. Quindi $a + b e_{12} \mapsto a + bi$ è un isomorfismo su $\mathbb{C}$.
:::

::: solution exr:talg-compute
1. La tabella ha $e_S e_T = \pm e_{S \triangle T}$ in ogni casella, con il segno dato dall'@eq:talg-blade, dove ogni $a_i = -1$.
2. Il programma conferma che $e_S w = w e_S$ per tutti gli $8$ blade, che $w^2 = 1$, e che $u^2 = (1 + 2w + w^2)/4 = u$. `TestCliffordThree` verifica questi fatti.
3. Gli elementi danno $\operatorname{Fitt}_1 = (2)$. I minori sono $-8$, $48$ e $32$, quindi $\operatorname{Fitt}_0 = (8)$. Quindi $d_1 = 2$, $d_2 = 4$, e il gruppo è $\mathbb{Z}/2 \oplus \mathbb{Z}/4$.
:::

::: solution exr:talg-lean
Applichiamo `ι_sq_zero` a $u + v$ e sviluppiamo il quadrato. Due dei quattro termini sono quadrati, quindi si annullano. Il resto dà $uv + vu = 0$.

```lean
example (u v : Fin 3 → ℚ) :
    ExteriorAlgebra.ι ℚ u * ExteriorAlgebra.ι ℚ v =
      -(ExteriorAlgebra.ι ℚ v * ExteriorAlgebra.ι ℚ u) := by
  have h := ExteriorAlgebra.ι_sq_zero (R := ℚ) (u + v)
  rw [map_add, add_mul, mul_add, mul_add, ExteriorAlgebra.ι_sq_zero,
    ExteriorAlgebra.ι_sq_zero, zero_add, add_zero] at h
  exact eq_neg_of_add_eq_zero_left h
```
:::

::: solution exr:talg-annihilator-power
1. La seconda inclusione è la @prop:talg-fitting-annihilator. Per $a_i \in \operatorname{Ann}(M)$, le colonne di $\operatorname{diag}(a_1, \dots, a_n)$ sono relazioni, quindi $a_1 \cdots a_n \in \operatorname{Fitt}_0(M)$.
2. $\operatorname{Ann}(M) = (2)$, $\operatorname{Ann}(M)^2 = (4)$ e $\operatorname{Fitt}_0(M) = (4)$. La prima inclusione è un'uguaglianza, la seconda no.
3. Un ideale primo che contiene $\operatorname{Ann}(M)^n$ contiene $\operatorname{Ann}(M)$. Usiamo il punto 1.
:::

::: solution exr:talg-block-det
Per trasferimento: su $\mathbb{Q}$ con $\det A \neq 0$,
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \begin{bmatrix} A & 0 \\ 0 & I \end{bmatrix} \begin{bmatrix} I & A^{-1}B \\ 0 & D \end{bmatrix} , $$
e la regola del prodotto (per il @thm:det-product) si applica. Lo sviluppo lungo le ultime colonne del primo fattore dà $\det A$, e lo sviluppo lungo le prime colonne del secondo dà $\det D$. Quindi $g = \det \begin{bmatrix} X & Y \\ 0 & Z \end{bmatrix} - \det X \det Z$, un polinomio nelle variabili che sono elementi delle matrici, si annulla in ogni punto intero con $\det X \neq 0$. Allora $g \cdot \det X$ si annulla in tutti i punti interi, quindi è $0$. L'anello dei polinomi è un dominio, quindi $g = 0$.

Per l'@eq:talg-det-top: per la matrice a blocchi $N$, $Ne_1 \wedge \dots \wedge Ne_p = \det A \, e_{1 \dots p}$. Per $j > p$, $Ne_j$ è una colonna di $D$ nelle ultime $s$ posizioni più un vettore nel sottospazio generato da $e_1, \dots, e_p$, che si annulla nel prodotto esterno con $e_{1 \dots p}$. Ciò che resta è $\det A \det D\, e_{1 \dots p+s}$.
:::

::: solution exr:talg-wedge-rank
Per il @thm:talg-exterior-basis, $\Lambda^n(R^m)$ è libero di rango $\binom{m}{n}$, che è $0$ per $n > m$ e $1$ per $n = m$.

1. Un isomorfismo $R^m \to R^n$ dà $\Lambda^n(R^m) \cong \Lambda^n(R^n) \cong R \neq 0$. Quindi $n \leq m$, e per simmetria $m \leq n$.
2. Sia $g$ suriettiva. Ogni $y_1 \wedge \dots \wedge y_n$ è $\Lambda^n(g)(x_1 \wedge \dots \wedge x_n)$ per opportuni $x_i$ con $g(x_i) = y_i$, quindi $\Lambda^n(g)$ è suriettiva su $\Lambda^n(R^n) \cong R \neq 0$. Quindi $\Lambda^n(R^m) \neq 0$, e $m \geq n$.
:::

::: solution exr:talg-clifford1878
1. Un generatore $e_i$ attraversa gli altri due fattori di $e_{123}$, quindi $e_i w = w e_i$, e $w$ è centrale. Per l'@eq:talg-blade, $w^2 = (-1)^3(-1)^3 = 1$. Quindi $u_\pm^2 = (1 \pm 2w + 1)/4 = u_\pm$, $u_+ + u_- = 1$ e $u_+ u_- = (1 - w^2)/4 = 0$.
2. $i^2 = e_{23}^2 = -1$, $j^2 = e_{13}^2 = -1$ e $k^2 = -1$. Inoltre $ij = e_2 e_3 e_3 e_1 = -e_2 e_1 = e_{12} = k$, quindi $ijk = k^2 = -1$. Queste regole danno l'@eq:rng-hamilton-rules. Quindi $a + bi + cj + dk \mapsto a + be_{23} + ce_3e_1 + de_{12}$ è un omomorfismo $\mathbb{H} \to C^0$. È biiettivo, poiché $1, e_{23}, e_{13}, e_{12}$ è una base di $C^0$.
3. Poiché $u_\pm$ sono idempotenti centrali con $u_+ + u_- = 1$, l'applicazione è un isomorfismo di algebre. I blade dispari sono $\pm$ i blade pari moltiplicati per $w$, e $wu_\pm = \pm u_\pm$, quindi $x \mapsto xu_\pm$ manda $C^0$ su $Cu_\pm$. Le dimensioni sono al più $4$ e la loro somma è $8$, quindi $C^0 \cong Cu_\pm$ e $C \cong \mathbb{H} \times \mathbb{H}$.
:::

::: solution exr:talg-fitting1936
1. Con i generatori $(1, 0)$ e $(0, 1)$, una relazione è $(0, b)$ con $b \in (x, y)$. Quindi le relazioni sono generate da $(0, x)$ e $(0, y)$. Il minore $2 \times 2$ è $0$, quindi $\operatorname{Fitt}_0 = 0$, $\operatorname{Fitt}_1 = (x, y)$ e $\operatorname{Fitt}_2 = R$.
2. Questi sono gli ideali dell'@ex:talg-fitting-xy. In $R \oplus R/(x, y)$, l'elemento $(0, 1) \neq 0$ soddisfa $x \cdot (0, 1) = 0$. Nell'ideale $(x, y)$ del dominio $R$, $x$ non annulla nessun elemento tranne $0$. Quindi i moduli non sono isomorfi.
3. Per il @thm:snf-structure, $M \cong R/(d_1) \oplus \dots \oplus R/(d_n)$ con $d_1 \mid \dots \mid d_n$, dove è ammesso $d_i = 1$ e $d_i = 0$. Usiamo lo stesso $n$ per entrambi i moduli, con eventuali $d_i = 1$ aggiuntivi. Per l'@eq:talg-fitting-pid gli ideali determinano i prodotti $d_1 \cdots d_r$ a meno di elementi invertibili. I $d_i$ nulli vengono per ultimi, quindi il loro numero è $n$ meno il più grande $r$ tale che $d_1 \cdots d_r \neq 0$. I $d_r$ non nulli sono quozienti di questi prodotti.
:::
