---
title: Algebre di quaternioni
source: content/A6-modules/13-central-simple-algebras/01-csa-quaternions.md
source_hash: "fa904c8e"
translator: agent
reviewed_by: ""
---

In questo capitolo $k$ è un campo, e un'algebra è un'algebra su $k$ (@def:tnsm-algebra) di dimensione finita, salvo diversa indicazione. Questa sezione costruisce un'algebra simile ai quaternioni di Hamilton $\mathbb{H}$ (@sec:rng-examples) per ogni coppia di elementi non nulli $a, b \in k$.

## L'algebra (a, b)

In questa sezione $1 + 1 \neq 0$ in $k$. A4 scrive $k$ per il prodotto di Hamilton $ij$. Qui $k$ è il campo, quindi per quel prodotto scriviamo $ij$.

::: definition def:csa-quaternion-algebra (Algebra di quaternioni)
Siano $a, b \in k$ non nulli e sia $q(x, y) = ax^2 + by^2$ su $k^2$. L'**algebra di quaternioni** $(a, b)_k$ è l'algebra di Clifford $\operatorname{Cl}(k^2, q)$ (@def:talg-clifford-algebra). Scriviamo $i$ e $j$ per le immagini dei vettori di base $e_1$ ed $e_2$ di $k^2$.
:::

::: lean def:csa-quaternion-algebra
:::

Qui $B_q(e_1, e_2) = q(1, 1) - q(1, 0) - q(0, 1) = 0$, quindi $e_1, e_2$ è una base ortogonale. Per il @thm:talg-clifford-dimension, i quattro elementi $1, i, j, ij$ formano una base di $(a, b)_k$, e l'@eq:talg-clifford-rule dà
$$ i^2 = a, \qquad j^2 = b, \qquad ji = -ij . $$ {#eq:csa-quaternion-rules}
Per esempio, $(ij)^2 = ijij = -i^2j^2 = -ab$ e $(ij)i = -i^2 j = -aj$. La @fig:csa-quaternion-table elenca tutti questi prodotti.

::: figure fig:csa-quaternion-table {fig=a6-csa-quaternion-table width=0.72}
La tabella di moltiplicazione di $(a, b)_k$ nella base $1, i, j, ij$. L'elemento alla riga $x$ e colonna $y$ è il prodotto $xy$. Fuori dalla diagonale, due tra $i$, $j$, $ij$ anticommutano. La diagonale contiene i quadrati $a$, $b$ e $-ab$.
:::

Per $k = \mathbb{R}$ e $a = b = -1$ le regole sono quelle di Hamilton @eq:rng-hamilton-rules, e $(-1, -1)_{\mathbb{R}} \cong \mathbb{H}$ per la @prop:talg-clifford-quaternions. La proprietà di un'algebra di Clifford dopo la @def:talg-clifford-algebra dà le applicazioni che partono da $(a, b)_k$.

::: lemma lem:csa-quaternion-maps (Applicazioni che partono da un'algebra di quaternioni)
Sia $B$ un'algebra e siano $u, w \in B$ con $u^2 = a$, $w^2 = b$ e $wu = -uw$. Esiste esattamente un omomorfismo di algebre $\varphi : (a, b)_k \to B$ con $\varphi(i) = u$ e $\varphi(j) = w$.
:::

::: proof
Sia $f : k^2 \to B$ l'applicazione lineare con $f(e_1) = u$ e $f(e_2) = w$. Allora $f(x, y)^2 = x^2u^2 + xy(uw + wu) + y^2w^2 = ax^2 + by^2 = q(x, y)$. Quindi $f$ si estende a un unico omomorfismo $\operatorname{Cl}(k^2, q) \to B$.
:::

::: lean lem:csa-quaternion-maps
:::

## La norma

Per $x = x_0 + x_1 i + x_2 j + x_3 ij$, il coniugato è $\bar x = x_0 - x_1 i - x_2 j - x_3 ij$, e la **norma di un quaternione** $x$ è $N(x) = x \bar x$. Scriviamo $x = x_0 + v$ con $v = x_1 i + x_2 j + x_3 ij$. Allora $\bar x = x_0 - v$ e $x \bar x = x_0^2 - v^2 = \bar x x$. In $v^2$ i termini misti si cancellano, poiché due vettori di base distinti tra $i$, $j$, $ij$ anticommutano. Quindi
$$ N(x) = x\bar x = \bar x x = x_0^2 - a x_1^2 - b x_2^2 + ab x_3^2 . $$ {#eq:csa-norm}
Come funzione delle coordinate, $N$ è una forma quadratica su $k^4$, la forma norma di $(a, b)_k$.

::: proposition prop:csa-quaternion-norm (La norma di un quaternione) {lean="none: this library has stated only part 1, on products, not the units and the division ring"}
Siano $x, y \in (a, b)_k$.

1. $\overline{xy} = \bar y \bar x$ e $N(xy) = N(x)N(y)$.
2. L'elemento $x$ è invertibile esattamente quando $N(x) \neq 0$, e allora $x^{-1} = N(x)^{-1} \bar x$.
3. L'algebra $(a, b)_k$ è un anello a divisione esattamente quando $N(x) = 0$ solo per $x = 0$.
:::

::: proof
1. Entrambi i membri di $\overline{xy} = \bar y \bar x$ sono bilineari in $x$ e $y$, quindi basta verificare l'uguaglianza sui vettori di base. Se $x$ o $y$ è $1$, entrambi i membri coincidono. Siano $x, y \in \{i, j, ij\}$, così che $\bar x = -x$ e $\bar y = -y$. Se $x = y$, allora $x^2 \in k$ e $\overline{x^2} = x^2 = \bar x \bar x$. Se $x \neq y$, allora $xy = -yx$ è un multiplo del terzo vettore di base, quindi $\overline{xy} = -xy = yx = \bar y \bar x$. Ora $N(xy) = xy\bar y \bar x = x N(y) \bar x = N(x)N(y)$, poiché $N(y) \in k$ commuta con $x$.
2. Se $N(x) \neq 0$, allora $x \cdot N(x)^{-1}\bar x = 1 = N(x)^{-1}\bar x \cdot x$ per l'@eq:csa-norm. Se $xy = 1$, allora $N(x)N(y) = N(1) = 1$ per il punto 1, quindi $N(x) \neq 0$.
3. Segue dal punto 2.
:::

::: example ex:csa-hamilton (Inversi nei quaternioni)
In $\mathbb{H} = (-1, -1)_{\mathbb{R}}$ la norma è $x_0^2 + x_1^2 + x_2^2 + x_3^2$, come nell'@eq:rng-quaternion-norm. È $0$ solo per $x = 0$, quindi $\mathbb{H}$ è un anello a divisione. Per $x = 1 + i + j$ si ottiene $N(x) = 3$ e
$$ (1 + i + j)^{-1} = \tfrac{1}{3}(1 - i - j) . $$
La stessa norma mostra che $(-1, -1)_{\mathbb{Q}}$ è un anello a divisione.
:::

Per $(1, 1)_{\mathbb{R}}$ la norma è $x_0^2 - x_1^2 - x_2^2 + x_3^2$, e $N(1 + i) = 0$. Quindi $1 + i$ non è un elemento invertibile, e $(1 + i)(1 - i) = 1 - i^2 = 0$. La @fig:csa-norm confronta le due forme norma sui quaternioni puri $x_1 i + x_2 j + x_3 ij$.

::: figure fig:csa-norm {fig=a6-csa-norm width=0.9}
La norma sui quaternioni puri $v = x_1 i + x_2 j + x_3 ij$. A sinistra: in $(-1, -1)_{\mathbb{R}}$, $N(v) = x_1^2 + x_2^2 + x_3^2$, e gli elementi con $N(v) = 1$ formano la sfera unitaria. A destra: in $(1, 1)_{\mathbb{R}}$, $N(v) = x_3^2 - x_1^2 - x_2^2$, e gli elementi con $N(v) = 0$ formano un cono. Ogni punto non nullo del cono è un divisore dello zero.
:::

## Un anello a divisione o un anello di matrici

::: proposition prop:csa-quaternion-simple (Due tipi di algebra di quaternioni) {lean="none: the center, the simplicity and the split test need a case analysis on the standard basis, a long computation that is not in Lean yet"}
Il centro di $(a, b)_k$ è $k$, e $(a, b)_k$ è un anello semplice. È un anello a divisione oppure è isomorfo a $M_2(k)$. È isomorfo a $M_2(k)$ esattamente quando $N(x) = 0$ per un certo $x \neq 0$.
:::

::: proof
Sia $x = x_0 + x_1 i + x_2 j + x_3 ij$. Dalla tabella, $ix - xi = 2x_2\, ij + 2ax_3\, j$ e $jx - xj = -2x_1\, ij - 2bx_3\, i$. Poiché $2 \neq 0$, $a \neq 0$ e $b \neq 0$, un elemento del centro ha $x_1 = x_2 = x_3 = 0$. Quindi il centro è $k$.

Per la semplicità seguiamo la dimostrazione per $\mathbb{H}_p$ nella @sec:artw-wedderburn, con $a, b$ generali. Sia $J$ un ideale e $0 \neq x \in J$. Il coniugio per $i$ e poi per $j$ dà $4x_0 \in J$. Gli elementi $xi$, $xj$ e $x\,ij$ hanno i coefficienti $ax_1$, $bx_2$ e $-abx_3$ in $1$, quindi anche $4ax_1, 4bx_2, 4abx_3 \in J$. Uno di questi è non nullo, quindi $J$ contiene un elemento invertibile e $J = (a, b)_k$.

Quindi $(a, b)_k$ è semplice di dimensione $4$, con $k$ nel suo centro. Per il conteggio nella @sec:artw-wedderburn è un anello a divisione oppure $M_2(k)$. Un anello a divisione ha $N(x) \neq 0$ per ogni $x \neq 0$, per la @prop:csa-quaternion-norm. In $M_2(k)$ la matrice $E_{11} \neq 0$ non è un elemento invertibile. Quindi nel caso $(a, b)_k \cong M_2(k)$, l'elemento $x$ che va in $E_{11}$ non è un elemento invertibile, e $N(x) = 0$.
:::

::: example ex:csa-one-b (L'algebra $(1, b)_k$ è un anello di matrici)
In $M_2(k)$ sia
$$ I = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad J = \begin{bmatrix} 0 & b \\ 1 & 0 \end{bmatrix}, \qquad IJ = \begin{bmatrix} 0 & b \\ -1 & 0 \end{bmatrix} = -JI . $$
Allora $I^2 = 1$ e $J^2 = b$, quindi il @lem:csa-quaternion-maps fornisce $\varphi : (1, b)_k \to M_2(k)$ con $\varphi(i) = I$ e $\varphi(j) = J$. L'immagine contiene $E_{11} = \frac{1}{2}(1 + I)$, $E_{22} = \frac{1}{2}(1 - I)$, $E_{12} = \frac{1}{2b}(J + IJ)$ e $E_{21} = \frac{1}{2}(J - IJ)$. Dunque $\varphi$ è suriettiva, ed è un isomorfismo poiché entrambi i membri hanno dimensione $4$. L'elemento $1 + i$ ha norma $1 - 1 = 0$, e $\varphi(1 + i) = 2E_{11}$.
:::

## I quaternioni modulo un primo

Sia $p$ un primo dispari. La @sec:artw-wedderburn ha mostrato che $\mathbb{H}_p = (-1, -1)_{\mathbb{F}_p}$ è $M_2(\mathbb{F}_p)$, a partire da un divisore dello zero. Uno zero di $x^2 + y^2 + 1$ in $\mathbb{F}_p$ fornisce matrici esplicite, e la @sec:csa-little-wedderburn mostra con un conteggio che uno zero di questo tipo esiste per ogni $p$. Per questi $x, y$ l'elemento $x + yi + j$ ha norma $0$ per l'@eq:csa-norm. Poniamo
$$ I = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}, \qquad J = \begin{bmatrix} x & y \\ y & -x \end{bmatrix}, \qquad IJ = \begin{bmatrix} -y & x \\ x & y \end{bmatrix} = -JI . $$ {#eq:csa-fp-matrices}
Allora $I^2 = -1$ e $J^2 = (x^2 + y^2) \cdot 1 = -1$. Quindi il @lem:csa-quaternion-maps dà $\varphi : (-1, -1)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$, iniettiva per la @prop:csa-quaternion-simple, e un isomorfismo poiché entrambi i membri hanno dimensione $4$.

Per $p = 3$ prendiamo $x = y = 1$; per $p = 5$ prendiamo $x = 0$, $y = 2$; per $p = 7$ prendiamo $x = 2$, $y = 3$. Questo dà
$$ J_3 = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}, \qquad J_5 = \begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix}, \qquad J_7 = \begin{bmatrix} 2 & 3 \\ 3 & 5 \end{bmatrix} . $$
La @fig:csa-norm-mod-p contrassegna tutti gli zeri di $x^2 + y^2 + 1$ per questi tre primi. Ce ne sono $p - 1$ quando $p \equiv 1 \pmod 4$ e $p + 1$ quando $p \equiv 3 \pmod 4$; l'@exr:csa-count-zeros chiede una dimostrazione.

::: figure fig:csa-norm-mod-p {fig=a6-csa-norm-mod-p width=0.95}
I punti $(x, y)$ di $\mathbb{F}_p^2$ con $x^2 + y^2 + 1 = 0$, per $p = 3$, $5$ e $7$. Ce ne sono $4$, $4$ e $8$ rispettivamente. Ognuno dà lo zero $x + yi + j$ della forma norma di $(-1, -1)_{\mathbb{F}_p}$, e le matrici @eq:csa-fp-matrices. Il punto cerchiato è quello usato nel testo.
:::

## Calcoli in un'algebra di quaternioni

::: algorithm alg:csa-quaternion (Aritmetica in un'algebra di quaternioni)
Ingressi: $a, b \in k$ non nulli con $1 + 1 \neq 0$, e $x, y \in (a, b)_k$, dati con le loro coordinate nella base $1, i, j, ij$. Uscita: $xy$, $N(x)$, e $x^{-1}$ quando $N(x) \neq 0$.

1. poni $xy =  \sum_{s, t} x_s y_t\, e_s e_t$, dove $e_0, \dots, e_3$ è la base $1, i, j, ij$ e ogni $e_s e_t$ si legge dalla @fig:csa-quaternion-table
2. poni $N(x) =  x_0^2 - ax_1^2 - bx_2^2 + abx_3^2$, e verifica $x\bar x = N(x)$ con il passo 1
3. se $N(x) = 0$, fermati: $x$ non è un elemento invertibile; altrimenti poni $x^{-1} = N(x)^{-1}\bar x$, verifica $xx^{-1} = x^{-1}x = 1$ e restituisci i risultati
:::

::: lean alg:csa-quaternion
:::

I passi 2 e 3 sono la @prop:csa-quaternion-norm. Le funzioni `Mul`, `Norm` e `Inv` di `examples/A6/quaternion` la seguono su $\mathbb{Q}$ e su $\mathbb{F}_p$. Il prodotto, raccolto per coordinate, è

```go file=examples/A6/quaternion/quaternion.go region=mul
ab := m(a, b)
c0 := f.Add(f.Add(m(x[0], y[0]), m(a, m(x[1], y[1]))),
    f.Sub(m(b, m(x[2], y[2])), m(ab, m(x[3], y[3]))))
c1 := f.Add(f.Add(m(x[0], y[1]), m(x[1], y[0])),
    m(b, f.Sub(m(x[3], y[2]), m(x[2], y[3]))))
c2 := f.Add(f.Add(m(x[0], y[2]), m(x[2], y[0])),
    m(a, f.Sub(m(x[1], y[3]), m(x[3], y[1]))))
c3 := f.Add(f.Add(m(x[0], y[3]), m(x[3], y[0])),
    f.Sub(m(x[1], y[2]), m(x[2], y[1])))
return Q[E]{c0, c1, c2, c3}
```

e l'inverso, dopo che $N(x)$ è stato calcolato e invertito, è

```go file=examples/A6/quaternion/quaternion.go region=inv
c := h.Conj(x)
var y Q[E]
for t := range 4 {
    y[t] = h.F.Mul(c[t], ninv)
}
one := h.Elem(1, 0, 0, 0)
if !h.Equal(h.Mul(x, y), one) || !h.Equal(h.Mul(y, x), one) {
    return Q[E]{}, errors.New("quaternion: the inverse does not check")
}
```

::: check chk:csa-quaternions
1. In $(2, 3)_{\mathbb{Q}}$, trova $(i + j)^2$ e $N(1 + i + j)$.
2. Trova l'inverso di $2 + ij$ in $\mathbb{H}$.
3. $(-1, 1)_{\mathbb{Q}}$ è un anello a divisione?
:::
