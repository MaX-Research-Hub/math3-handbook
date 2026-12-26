---
title: Soluzioni
source: content/A6-modules/13-central-simple-algebras/solutions.md
source_hash: "605daaca"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:csa-quaternions
1. $(i + j)^2 = i^2 + ij + ji + j^2 = 2 + 3 = 5$, poiché $ji = -ij$. Per l'@eq:csa-norm, $N(1 + i + j) = 1 - 2 - 3 = -4$.
2. $N(2 + ij) = 4 + 1 = 5$, quindi $(2 + ij)^{-1} = \frac{1}{5}(2 - ij)$.
3. No. La norma è $x_0^2 + x_1^2 - x_2^2 - x_3^2$ e $N(1 + j) = 0$. Quindi $(-1, 1)_{\mathbb{Q}} \cong M_2(\mathbb{Q})$ per la @prop:csa-quaternion-simple.
:::

::: answer chk:csa-central-simple
1. No. Il suo centro è $k$, ma le matrici strettamente triangolari superiori formano un ideale, quindi non è semplice.
2. La dimensione è $4 \cdot 4 = 16$. È centrale semplice per il @thm:csa-tensor.
3. $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{H} \cong \mathbb{H} \otimes_{\mathbb{R}} \mathbb{C}$, e il @thm:csa-tensor con $A = \mathbb{H}$ e l'algebra semplice $B = \mathbb{C}$ la rende semplice.
:::

::: answer chk:csa-skolem-noether
1. $u = 1 + ij$. Qui $ui = i + (ij)i = i + j$ e $ju = j + j(ij) = j + i$, quindi $ui = ju$ e $uiu^{-1} = j$. È la rotazione di $\pi/2$ attorno a $ij$.
2. No. Inverte i prodotti: $(E_{12}E_{21})^{\mathsf{T}} = E_{11}$, ma $E_{12}^{\mathsf{T}}E_{21}^{\mathsf{T}} = E_{21}E_{12} = E_{22}$. È un isomorfismo $M_2(k) \to M_2(k)^{\mathrm{op}}$.
3. $j = \cos(\pi/2) + \sin(\pi/2)\, j$, quindi $c_j$ è la rotazione di $\pi$ attorno a $j$. Manda $i \mapsto -i$, $j \mapsto j$ e $ij \mapsto -ij$.
:::

::: answer chk:csa-centralizer
1. Una matrice che commuta con $E_{11}$, $E_{22}$ e $E_{33}$ è diagonale, quindi il centralizzatore è l'algebra stessa. È $\mathbb{Q}^3$, che non è semplice. Qui $3 \cdot 3 = 9$ vale comunque, benché il teorema non si applichi.
2. Grado $3$, per la @prop:csa-maximal-subfield.
3. Per la dimostrazione della @prop:csa-quaternion-simple, $jx - xj = -2x_1\, ij + 2x_3\, i$ per $a = b = -1$. Quindi $C_{\mathbb{H}}(j) = \mathbb{R} + \mathbb{R}j$.
:::

::: answer chk:csa-brauer
1. $[\mathbb{H}]^3 = [\mathbb{H}]$. L'algebra è $M_4(\mathbb{R}) \otimes \mathbb{H} \cong M_4(\mathbb{H})$, di dimensione $64$.
2. Il centro di $\mathbb{C}$ è $\mathbb{C}$, quindi $\mathbb{C}$ non è centrale semplice su $\mathbb{R}$.
3. No. Entrambe hanno dimensione $16$, ma $M_2(\mathbb{H})$ contiene l'algebra a divisione $\mathbb{H}$ e $M_4(\mathbb{R})$ contiene $\mathbb{R}$, e queste sono uniche per il @thm:artw-wedderburn.
:::

::: answer chk:csa-little-wedderburn
1. $\Phi_4(t) = t^2 + 1$, poiché le sue radici sono $\pm\mathrm{i}$. Quindi $\Phi_4(3) = 10$.
2. Qui $q = 3$ e $n = 4$, quindi ogni $d_i = 2$ e l'equazione diventa $80 = 2 + 10m$. Ma $78$ non è un multiplo di $10$.
3. $x = 0$, $y = 1$: $0 - 2 = -2 = 3$ in $\mathbb{F}_5$.
:::

::: answer chk:csa-splitting
1. $\mathbb{Q}(\sqrt{-1})$. È il sottocampo $\mathbb{Q} + \mathbb{Q}i$ di grado $2$, quindi spezza $(-1, -1)_{\mathbb{Q}}$ per la @prop:csa-subfield-splits.
2. Sì. $(2, 3)_{\mathbb{Q}} \otimes \mathbb{R} \cong (2, 3)_{\mathbb{R}}$, e $(\sqrt 2 + i)(\sqrt 2 - i) = 2 - 2 = 0$ lì, quindi è $M_2(\mathbb{R})$.
3. $1 + I + J + IJ = \begin{bmatrix} 1 + \mathrm{i} & 1 + \mathrm{i} \\ -1 + \mathrm{i} & 1 - \mathrm{i} \end{bmatrix}$.
:::

## Esercizi

::: solution exr:csa-arith
1. Con $a = 2$ e $b = -3$: $(1 + i)(j + ij) = j + ij + ij + i(ij) = j + 2ij + 2j = 3j + 2ij$. E $(j + ij)(1 + i) = j + ji + ij + (ij)i = j - ij + ij - 2j = -j$.
2. $N(1 + i) = 1 - 2 = -1$ e $N(j + ij) = 3 - 6 = -3$, con prodotto $3$. Inoltre $N(3j + 2ij) = 27 - 24 = 3$ e $N(-j) = 3$.
3. $N(1 + j) = 1 + 3 = 4$, quindi $(1 + j)^{-1} = \frac{1}{4}(1 - j)$. Verifichiamo: $(1 + j)(1 - j) = 1 - j^2 = 4$.
:::

::: solution exr:csa-square-minus-one
1. Scriviamo $x = x_0 + v$ con $v$ puro. Allora $x^2 = x_0^2 - N(v) + 2x_0v$. Quindi $x^2 = -1$ impone $x_0v = 0$ e $x_0^2 - N(v) = -1$. Se $v = 0$, allora $x_0^2 = -1$, che è impossibile. Quindi $x_0 = 0$ e $N(v) = 1$: le radici sono i quaternioni puri di lunghezza $1$, una sfera intera.
2. La limitazione sul numero di radici usa $t^2 + 1 = (t - x)(t + x)$, che richiede che $x$ commuti con $t$. In $\mathbb{H}$ il valore di un prodotto di due polinomi non è il prodotto dei valori.
:::

::: solution exr:csa-which-division
Usiamo la @prop:csa-quaternion-norm e l'@eq:csa-norm. Per $(-1, 2)_{\mathbb{Q}}$, $N = x_0^2 + x_1^2 - 2x_2^2 - 2x_3^2$, e $N(1 + i + j) = 0$, quindi non è un anello a divisione. Per $(-1, -3)_{\mathbb{Q}}$, $N = x_0^2 + x_1^2 + 3x_2^2 + 3x_3^2 > 0$ per $x \neq 0$, quindi è un anello a divisione. Per $(3, -3)_{\mathbb{Q}}$, $N = x_0^2 - 3x_1^2 + 3x_2^2 - 9x_3^2$, e $N(i + j) = 0$.
:::

::: solution exr:csa-compose-rotations
Per la @prop:csa-rotations, $r_1 = c_{u_1}$ e $r_2 = c_{u_2}$ con $u_1 = \frac{1}{\sqrt 2}(1 + i)$ e $u_2 = \frac{1}{\sqrt 2}(1 + j)$. Allora $r_2 \circ r_1 = c_{u_2u_1}$ e
$$ u_2u_1 = \tfrac{1}{2}(1 + i + j + ji) = \tfrac{1}{2}(1 + i + j - ij) . $$
Quindi $\cos(\theta/2) = \frac{1}{2}$, $\theta = 2\pi/3$, e l'asse è $\frac{1}{\sqrt 3}(i + j - ij)$. Verifichiamo: $r_1$ manda $i, j, ij$ in $i, ij, -j$, e $r_2$ le manda in $-ij, j, i$. Quindi $r_2 r_1$ manda $i \mapsto -ij$, $j \mapsto i$ e $ij \mapsto -j$. Lascia fermo $i + j - ij$, e la sua traccia è $0 = 1 + 2\cos\theta$.
:::

::: solution exr:csa-iso-rules
In ogni caso due elementi $u$, $w$ di $(a, b)_k$ soddisfano le regole dell'altra algebra, quindi il @lem:csa-quaternion-maps dà un omomorfismo in $(a, b)_k$. È iniettivo poiché il dominio è semplice (@prop:csa-quaternion-simple), ed entrambi i membri hanno dimensione $4$.

1. $u = j$, $w = i$: $u^2 = b$, $w^2 = a$, $wu = -uw$.
2. $u = i$, $w = ij$: $w^2 = -ab$ e $i(ij) = aj = -(ij)i$.
3. $u = ci$, $w = j$: $u^2 = ac^2$.
4. $N(1 + i + j) = 1 - a - (1 - a) = 0$, quindi $(a, 1 - a)_k \cong M_2(k)$ per la @prop:csa-quaternion-simple.
:::

::: solution exr:csa-det-norm
1. Con $I$, $J$, $IJ$ dell'@eq:csa-fp-matrices, $\varphi(x)$ è
$$ \begin{bmatrix} x_0 + (x_2x - x_3y) & -x_1 + (x_2y + x_3x) \\ x_1 + (x_2y + x_3x) & x_0 - (x_2x - x_3y) \end{bmatrix} . $$
Il suo determinante è $x_0^2 + x_1^2 - (x_2x - x_3y)^2 - (x_2y + x_3x)^2 = x_0^2 + x_1^2 - (x_2^2 + x_3^2)(x^2 + y^2)$. Poiché $x^2 + y^2 = -1$, questo dà $N(x)$.
2. Quindi gli elementi di norma $0$ corrispondono alle matrici singolari. $M_2(\mathbb{F}_3)$ ha $81$ matrici, e $|\mathrm{GL}_2(\mathbb{F}_3)| = (9 - 1)(9 - 3) = 48$. Quindi $81 - 48 = 33$ elementi hanno norma $0$, contando anche $0$.
:::

::: solution exr:csa-real-quaternions
Se $a > 0$, allora $a = c^2$ e $(a, b)_{\mathbb{R}} \cong (1, b)_{\mathbb{R}} \cong M_2(\mathbb{R})$ per l'@exr:csa-iso-rules e l'@ex:csa-one-b. Se $b > 0$, scambiamo prima $a$ e $b$. Se $a, b < 0$, allora $u = i/\sqrt{-a}$ e $w = j/\sqrt{-b}$ soddisfano $u^2 = w^2 = -1$ e $wu = -uw$. Quindi $(-1, -1)_{\mathbb{R}} \cong (a, b)_{\mathbb{R}}$, e questa è $\mathbb{H}$.
:::

::: solution exr:csa-conjugate-fields
La matrice $U$ deve mandare $e_1 \mapsto e_1$ e $Ae_1 = e_2 \mapsto Be_1 = e_1 + e_2$. Quindi $U = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$. Verifichiamo: $UA = \begin{bmatrix} 1 & 2 \\ 1 & 0 \end{bmatrix} = BU$. Il motivo: $UA^re_1 = B^rUe_1$ per $r = 0, 1$, e $e_1, Ae_1$ è una base.
:::

::: solution exr:csa-no-embedding
1. Una matrice a blocchi $\begin{bmatrix} P & Q \\ R & S \end{bmatrix}$ commuta con $\operatorname{diag}(X, X)$ per ogni $X$ esattamente quando $P, Q, R, S$ commutano con ogni $X$, cioè sono scalari. Quindi $C(B) = \{ \begin{bmatrix} pI & qI \\ rI & sI \end{bmatrix} \} \cong M_2(k)$, e $4 \cdot 4 = 16$. Per il punto 3 del teorema, $M_4(k) \cong M_2(k) \otimes M_2(k)$.
2. $M_2(k)$ è semplice di dimensione $4$. Per il @thm:csa-double-centralizer, $4$ dovrebbe dividere $9$.
3. In $M_2(\mathbb{R})$ il centralizzatore avrebbe dimensione $1$, quindi sarebbe $\mathbb{R}$, e il punto 2 darebbe $\mathbb{H} = C(\mathbb{R}) = M_2(\mathbb{R})$. Questo è falso, poiché $\mathbb{H}$ è un anello a divisione. In $M_4(\mathbb{R}) = \operatorname{End}_{\mathbb{R}}(\mathbb{H})$, le applicazioni $x \mapsto px$ formano una copia di $\mathbb{H}$.
:::

::: solution exr:csa-simple-needed
1. Entrambe le applicazioni conservano somme, prodotti e $1$. Se $g = ufu^{-1}$, allora $1 = g(1, 0) = uE_{11}u^{-1}$, ma il membro di destra ha rango $1$. L'algebra $k \times k$ non è semplice.
2. Una matrice commuta con ogni $\operatorname{diag}(x, x, y)$ esattamente quando commuta con $E_{33}$, cioè quando è a blocchi diagonali con blocchi di dimensioni $2$ e $1$. Quindi $C(B) \cong M_2(k) \times k$ ha dimensione $5$, e $2 \cdot 5 = 10 \neq 9$.
:::

::: solution exr:csa-quadratic-subfields
1. $C_c = \begin{bmatrix} 0 & c \\ 1 & 0 \end{bmatrix}$ ha $C_c^2 = c$, quindi $K = \mathbb{Q} + \mathbb{Q}C_c \cong \mathbb{Q}(\sqrt c)$. Ha grado $2$, quindi $C(K) = K$ per la @prop:csa-maximal-subfield. I campi $\mathbb{Q}(\sqrt 2)$ e $\mathbb{Q}(\sqrt 3)$ non sono isomorfi, poiché $3$ non è un quadrato in $\mathbb{Q}(\sqrt 2)$.
2. L'immagine di $\sqrt c$ è un $x$ con $x^2 = c$ e $x \notin \mathbb{Q}$. Come nell'@exr:csa-square-minus-one, $x$ è puro e $c = x^2 = -N(x) < 0$. Per $c = -1, -2, -3$ prendiamo $x = i$, $i + j$ e $i + j + ij$.
:::

::: solution exr:csa-count-zeros
Sia $p \equiv 1 \pmod 4$, quindi $-1 = s^2$ per un certo $s$. L'applicazione $(x, y) \mapsto (u, v) = (x + sy, x - sy)$ è una biiezione di $\mathbb{F}_p^2$, poiché $2s \neq 0$. L'equazione diventa $uv = -1$, con le $p - 1$ soluzioni $(u, -u^{-1})$.

Sia $p \equiv 3 \pmod 4$. Allora $-1$ non è un quadrato. Prendiamo una soluzione $(x_0, y_0)$, che esiste per la @sec:csa-little-wedderburn; $y_0 \neq 0$, poiché $x_0^2 = -1$ non ha soluzione. La retta $(x_0 + \lambda, y_0 + t\lambda)$ interseca la curva dove $\lambda\bigl((1 + t^2)\lambda + 2(x_0 + ty_0)\bigr) = 0$. Poiché $1 + t^2 \neq 0$, ciascuna delle $p$ pendenze $t$ dà un altro punto, che coincide di nuovo con $(x_0, y_0)$ solo per l'unica pendenza della tangente, con $x_0 + ty_0 = 0$. La retta $x = x_0$ aggiunge $(x_0, -y_0)$. Ogni altro punto appartiene esattamente a una di queste rette, quindi ci sono $1 + (p - 1) + 1 = p + 1$ punti.
:::

::: solution exr:csa-degree-two
Se $A$ non è un anello a divisione, allora $A \cong M_2(k) \cong (1, 1)_k$ per l'@eq:csa-dim-mnd e l'@ex:csa-one-b. Sia $A$ un anello a divisione e $x \notin k$. Allora $k[x]$ è un campo, di grado $2$ per la @prop:csa-maximal-subfield. Il suo polinomio minimo è $t^2 + \beta t + \gamma$, e $i = x + \beta/2$ ha $i^2 = a = \beta^2/4 - \gamma \in k$.

L'applicazione $i \mapsto -i$ è un automorfismo di $K = k(i)$. Per il @thm:csa-skolem-noether esiste un elemento invertibile $j$ con $jij^{-1} = -i$. Allora $j^2$ commuta con $i$, quindi $j^2 \in C(K) = K$, diciamo $j^2 = \alpha + \beta' i$. Inoltre $j^2$ commuta con $j$, mentre $j(\alpha + \beta' i)j^{-1} = \alpha - \beta' i$. Quindi $\beta' = 0$, e $b = j^2 \in k$ è non nullo. Ora il @lem:csa-quaternion-maps fornisce $(a, b)_k \to A$. È iniettivo poiché $(a, b)_k$ è semplice, ed entrambi i membri hanno dimensione $4$.
:::

::: solution exr:csa-tensor-quaternions
1. $(i \otimes 1)^2 = a$, $(j \otimes j')^2 = bb'$, e $(j \otimes j')(i \otimes 1) = ji \otimes j' = -(i \otimes 1)(j \otimes j')$. Quindi il @lem:csa-quaternion-maps fornisce $(a, bb')_k \to A \otimes A'$, iniettivo poiché il dominio è semplice.
2. $(1 \otimes j')^2 = b'$ e $(i \otimes i')^2 = a^2$, e anticommutano. Quindi $B' \cong (b', a^2)_k \cong (b', 1)_k \cong M_2(k)$ per l'@exr:csa-iso-rules e l'@ex:csa-one-b. Entrambi i generatori commutano con $i \otimes 1$. Con $j \otimes j'$: $(1 \otimes j')(j \otimes j') = j \otimes b' = (j \otimes j')(1 \otimes j')$, e $(i \otimes i')(j \otimes j') = ij \otimes i'j' = ji \otimes j'i' = (j \otimes j')(i \otimes i')$.
3. $A \otimes A'$ è centrale semplice di dimensione $16$. Per il @thm:csa-double-centralizer, $C(B)$ ha dimensione $4$. Contiene $B'$, che ha dimensione $4$, quindi $C(B) = B'$. Il punto 3 del teorema dà $A \otimes A' \cong B \otimes B'$.
:::

::: solution exr:csa-brauer1929
1. Ogni modulo su un anello a divisione è libero, come uno spazio vettoriale. Qui $\dim_k V = nm$ e $\dim_k D = n^2$, quindi $V \cong D^r$ con $nm = rn^2$. Dunque $n \mid m$.
2. Ora $r = 1$, quindi $V \cong D$. L'azione di $D$ su $V$ è $K$-lineare, quindi $c \in K$ agisce su $V$ come un'applicazione $D$-lineare, e $c \mapsto (v \mapsto cv)$ è un omomorfismo iniettivo $K \to \operatorname{End}_D(V) \cong \operatorname{End}_D(D) \cong D^{\mathrm{op}}$. La sua immagine è un sottoanello commutativo, quindi è anche un sottocampo di $D$. Ha grado $n$, quindi è massimale per la @prop:csa-maximal-subfield.
:::

::: solution exr:csa-cartan-brauer-hua
1. Gli elementi $a_1$ e $a_2$ appartengono a $K$. Da $(1 + b)a = a_2(1 + b)$ e $ba = a_1b$ si ottiene $a + a_1b = a_2 + a_2b$, quindi $a - a_2 = (a_2 - a_1)b$. Se $a_2 \neq a_1$, allora $b = (a_2 - a_1)^{-1}(a - a_2) \in K$, e questo è falso. Quindi $a_1 = a_2$, e allora $a = a_2 = a_1 = bab^{-1}$.
2. Sia $K \neq D$, prendiamo $c \notin K$, e siano $a, b \in K$. Allora $c \notin K$ e $c + b \notin K$, quindi $a$ commuta con entrambi per il punto 1, e quindi con $b$. Ogni elemento di $D$ sta in $K$ o fuori da $K$, quindi $a$ è centrale.
3. Per il punto 2 sono $\mathbb{H}$ e i sottocampi del centro $\mathbb{R}$, come $\mathbb{Q}$ e $\mathbb{R}$. Per esempio, $\mathbb{R} + \mathbb{R}w$ non è stabile, poiché una rotazione allontana $w$ dalla sua retta.
:::

::: solution exr:csa-compute-split
L'esecuzione di `Split` dà, con $I = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ e $J = \begin{bmatrix} x & y \\ y & -x \end{bmatrix}$:

| $p$ | $3$ | $5$ | $7$ | $11$ | $13$ | $17$ | $19$ | $23$ | $29$ | $31$ | $37$ | $41$ | $43$ | $47$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $x$ | $1$ | $0$ | $2$ | $1$ | $0$ | $0$ | $1$ | $2$ | $0$ | $4$ | $0$ | $0$ | $1$ | $2$ |
| $y$ | $1$ | $2$ | $3$ | $3$ | $5$ | $4$ | $6$ | $8$ | $12$ | $13$ | $6$ | $9$ | $16$ | $18$ |

La verifica riesce per ogni $p$. Il valore $x = 0$ si presenta esattamente per $p \equiv 1 \pmod 4$: allora $y^2 = -1$ ha una soluzione, mentre per $p \equiv 3 \pmod 4$ il numero $-1$ non è un quadrato.
:::

::: solution exr:csa-lean
L'istanza `littleWedderburn` rende `D` un campo, e `mul_comm` si applica.

```lean
example (D : Type*) [DivisionRing D] [Finite D] (a b : D) : a * b = b * a :=
  mul_comm a b
```
:::
