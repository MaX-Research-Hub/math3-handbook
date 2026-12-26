---
title: La forma canonica razionale
source: content/A4-rings/10-canonical-forms/03-canf-rational.md
source_hash: "e69bd5ab"
translator: agent
reviewed_by: ""
---

Applichiamo ora il teorema di struttura del Capitolo 9 a $V_A$. L'anello $F[x]$ è un dominio a ideali principali e $V_A$ è finitamente generato, quindi si applica il @thm:snf-structure. La forma canonica razionale di A2 è quello che dice il teorema nella base che il teorema stesso suggerisce.

::: definition def:canf-rational-form (La forma razionale di una matrice)
Sia $A$ una matrice $n \times n$ su $F$ con fattori invarianti $d_1 \mid d_2 \mid \dots \mid d_s$, gli elementi diagonali monici di grado almeno $1$ nella forma normale di Smith di $xI - A$. La matrice
$$ R(A) = C(d_1) \oplus C(d_2) \oplus \dots \oplus C(d_s) $$
è la [[rational-canonical-form|forma canonica razionale]] di $A$. Qui $C(d)$ è la matrice compagna di A2 (@def:rcf-companion), con degli $1$ sotto la diagonale e $-a_0, \dots, -a_{k-1}$ nell'ultima colonna per $d = x^k + a_{k-1}x^{k-1} + \dots + a_0$.
:::

::: lean def:canf-rational-form
:::

Il primo passo è una base di un addendo ciclico.

::: lemma lem:canf-companion-basis (Un modulo ciclico e la sua matrice compagna)
Sia $d = x^k + a_{k-1}x^{k-1} + \dots + a_0$ un polinomio monico di grado $k \geq 1$ e sia $\bar f$ la classe di $f$ in $F[x]/(d)$. Le classi $\bar 1, \bar x, \dots, \bar x^{k-1}$ formano una base di $F[x]/(d)$ su $F$. In questa base, la moltiplicazione per $x$ ha matrice $C(d)$.
:::

::: proof
Ogni $f$ ha un resto $r$ di grado minore di $k$ nella divisione per $d$, e $\bar f = \bar r$, quindi le classi generano. Se $c_0 \bar 1 + \dots + c_{k-1}\bar x^{k-1} = 0$, allora $d$ divide un polinomio di grado minore di $k$, quindi il polinomio è $0$ e tutti i $c_i = 0$. La moltiplicazione per $x$ manda $\bar x^{i}$ in $\bar x^{i+1}$ per $i < k - 1$: questi sono gli $1$ sotto la diagonale. Inoltre manda $\bar x^{k-1}$ in $\bar x^k = -a_0 \bar 1 - \dots - a_{k-1}\bar x^{k-1}$, l'ultima colonna.
:::

::: lean lem:canf-companion-basis
:::

::: theorem thm:canf-rational (La forma canonica razionale)
Sia $A$ una matrice $n \times n$ su un campo $F$ con fattori invarianti $d_1 \mid \dots \mid d_s$. Allora
$$ V_A \cong F[x]/(d_1) \oplus \dots \oplus F[x]/(d_s) $$
come $F[x]$-moduli, e $A$ è simile a $R(A)$. Se $A$ è simile a $C(e_1) \oplus \dots \oplus C(e_t)$ con $e_i$ monici di grado almeno $1$ e $e_1 \mid \dots \mid e_t$, allora $t = s$ ed $e_i = d_i$ per ogni $i$.
:::

::: proof
Per il @thm:canf-presentation, $xI - A$ presenta $V_A$. La sua forma normale di Smith $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ presenta anch'essa $V_A$ (@prop:modh-change-presentation). Quindi
$$ V_A \cong \big(F[x]/(1)\big)^{n - s} \oplus F[x]/(d_1) \oplus \dots \oplus F[x]/(d_s) , $$
e $F[x]/(1) = 0$. Mettiamo insieme le basi del @lem:canf-companion-basis per i vari addendi. Si ottiene una base di $V_A$ su $F$, e $x$ vi agisce tramite $R(A)$. Ora $x$ agisce su $V_A$ come $A$, quindi $A$ e $R(A)$ sono matrici di un operatore in due basi, e sono simili.

Quanto all'unicità, sia $A$ simile a $B = C(e_1) \oplus \dots \oplus C(e_t)$. Allora $V_A \cong V_B$ (@prop:modh-operator-presentation, oppure direttamente: $S$ con $B = S^{-1}AS$ dà l'isomorfismo $v \mapsto Sv$ da $V_B$ a $V_A$). Per il @lem:canf-companion-basis, $V_B \cong F[x]/(e_1) \oplus \dots \oplus F[x]/(e_t)$. Gli $e_i$ non sono elementi invertibili, poiché il loro grado è almeno $1$. Quindi entrambe gli elenchi sono fattori invarianti di un modulo, e il @thm:snf-uniqueness dà $t = s$ ed $e_i = d_i$, poiché entrambe gli elenchi sono monici.
:::

È il @thm:rcf-rational-form di A2. L'esistenza è la dimostrazione di A2, ora nel linguaggio dei moduli. L'unicità è nuova. A2 la ricavava dai minori di $xI - A$, una proprietà delle matrici. Qui deriva dal @thm:snf-uniqueness, una proprietà del modulo $V_A$, e nessuna matrice entra in gioco. Lo stesso ragionamento con il @thm:snf-elementary al posto del @thm:snf-structure dà la forma dei divisori elementari di A2 (@thm:rcf-elementary-form): $A$ è simile alla somma diretta delle $C(q)$, una per ogni suo divisore elementare $q$.

::: example ex:canf-rational (Due forme a blocchi di una stessa matrice)
Sia $B = I_2 \oplus \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ su $\mathbb{Q}$, di dimensione $4$. Allora $xI - B$ è $\operatorname{diag}(x - 1, x - 1)$ accanto a un blocco $2 \times 2$ di determinante $x^2 + 1$ con un elemento invertibile. Quindi $xI - B$ è equivalente a $\operatorname{diag}(1, x - 1, x - 1, x^2 + 1)$. Questa diagonale non è in forma normale di Smith, poiché $x - 1$ non divide $x^2 + 1$. Per la @prop:snf-crt-split,
$$ V_B \cong \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/(x^2 + 1) \cong \mathbb{Q}[x]/(x - 1) \oplus \mathbb{Q}[x]/\big((x - 1)(x^2 + 1)\big) . $$
Quindi i divisori elementari sono $x - 1$, $x - 1$, $x^2 + 1$, e i fattori invarianti sono $d_1 = x - 1$ e $d_2 = (x - 1)(x^2 + 1) = x^3 - x^2 + x - 1$. La @fig:canf-companion-blocks mostra le due forme:
$$ R(B) = \begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 1 & 0 & -1 \\ 0 & 0 & 1 & 1 \end{pmatrix} , \qquad C(x - 1) \oplus C(x - 1) \oplus C(x^2 + 1) = B . $$
:::

::: figure fig:canf-companion-blocks {fig=a4-canf-companion-blocks width=0.9}
Le due forme a blocchi della matrice $B$ dell'@ex:canf-rational. A sinistra: la forma canonica razionale $C(x - 1) \oplus C(x^3 - x^2 + x - 1)$, un blocco per ogni fattore invariante. A destra: la forma dei divisori elementari $C(x - 1) \oplus C(x - 1) \oplus C(x^2 + 1)$, un blocco per ogni divisore elementare.
:::

La dimostrazione è anche un metodo. Calcoliamo la forma normale di Smith di $xI - A$ su $F[x]$ con l'@alg:snf-smith, teniamo gli elementi diagonali di grado almeno $1$ e scriviamo le loro matrici compagne.

::: algorithm alg:canf-rational (La forma canonica razionale)
Ingressi: una matrice $A$, di dimensioni $n \times n$, su $\mathbb{Q}$. Output: i fattori invarianti $d_1 \mid \dots \mid d_s$ di $A$ e la matrice $R(A)$.

1. forma la matrice $xI - A$ su $\mathbb{Q}[x]$
2. trova la sua forma normale di Smith $\operatorname{diag}(e_1, \dots, e_n)$ con l'@alg:snf-smith, con $e_i$ monici
3. siano $d_1, \dots, d_s$ gli $e_i$ di grado almeno $1$, in ordine
4. per ogni $i$, scrivi $C(d_i)$
5. restituisci $d_1, \dots, d_s$ e $C(d_1) \oplus \dots \oplus C(d_s)$
:::

Il pacchetto `examples/A4/canonical` segue l'algoritmo. Chiama `smith.Smith` con l'anello `smith.QX` del Capitolo 9 per il passo 2. I suoi test prendono matrici casuali $A$ e matrici invertibili casuali $S$, e verificano che $SAS^{-1}$ abbia gli stessi fattori invarianti di $A$, che il loro prodotto sia $\det(xI - A)$ e che $A$ sia simile a $R(A)$.

```go file=examples/A4/canonical/canonical.go region=rational
// InvariantFactors returns the invariant factors d_1 | d_2 | ... | d_s of a:
// the monic diagonal entries of degree at least 1 of the Smith normal form
// of x I - a over Q[x].
func InvariantFactors(a Matrix) []smith.Poly {
    var ds []smith.Poly
    for _, d := range smith.Smith[smith.Poly](smith.QX{}, CharMatrix(a)).Diagonal() {
        if d.Deg() >= 1 {
            ds = append(ds, d)
        }
    }
    return ds
}

// Companion returns the companion matrix of a monic polynomial p of degree
// d >= 1: ones below the diagonal and -a_0, ..., -a_{d-1} in the last column.
func Companion(p smith.Poly) Matrix {
    d := p.Deg()
    c := Zero(d)
    for i := 1; i < d; i++ {
        c[i][i-1].SetInt64(1)
    }
    for i := range d {
        c[i][d-1].Neg(p[i])
    }
    return c
}

// BlockDiagonal returns the block diagonal matrix with the given blocks.
func BlockDiagonal(blocks []Matrix) Matrix {
    n := 0
    for _, b := range blocks {
        n += len(b)
    }
    m := Zero(n)
    at := 0
    for _, b := range blocks {
        for i := range b {
            for j := range b {
                m[at+i][at+j].Set(b[i][j])
            }
        }
        at += len(b)
    }
    return m
}

// Rational returns the rational canonical form of a, the block diagonal
// matrix C(d_1) + ... + C(d_s) of the companion matrices of its invariant
// factors.
func Rational(a Matrix) Matrix {
    var blocks []Matrix
    for _, d := range InvariantFactors(a) {
        blocks = append(blocks, Companion(d))
    }
    return BlockDiagonal(blocks)
}
```

::: check chk:canf-rational
1. Scrivi $R(A)$ per una matrice $A$, di dimensioni $5 \times 5$, con fattori invarianti $x - 2$, $x - 2$ e $(x - 2)(x^2 + 3)$.
2. Una matrice $A$ soddisfa $R(A) = A$. Che cosa puoi dire di $A$?
3. Quali matrici $2 \times 2$ su $F$ hanno due fattori invarianti?
:::
