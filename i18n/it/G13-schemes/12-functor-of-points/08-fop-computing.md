---
title: Contare con la macchina
source: content/G13-schemes/12-functor-of-points/08-fop-computing.md
source_hash: "c79d8f48"
translator: agent
reviewed_by: ""
---

## Sottispazi

Un sottospazio di $\mathbb{F}_p^n$ è lo spazio delle righe di esattamente una matrice in [[reduced-echelon-form|forma scalare ridotta]] senza righe nulle. Questo fornisce un elenco dei punti di uno spazio di Grassmannian senza ripetizioni.

::: algorithm alg:fop-grassmannian (I punti di uno spazio di Grassmannian)
*Input:* un primo $p$ e $0 \le r \le n$. *Output:* una matrice $r \times n$ per ogni $W \in \operatorname{Gr}(r, n)(\mathbb{F}_p)$, con spazio delle righe $W$.

1. Esamina tutti gli insiemi $j_1 < \dots < j_r$ di colonne. Questi sono i pivot.
2. Metti la matrice identità nelle colonne pivot. L'elemento $(i, j)$ è libero se $j > j_i$ e $j$ non è un pivot. Tutte le altre elementi sono $0$.
3. Esamina tutti i valori degli elementi libere.
:::

*Perché è corretto.* Le matrici nei passi da 1 a 3 sono tutte matrici di rango $r$ in forma scalare ridotta. Ogni sottospazio di dimensione $r$ ha esattamente una di queste matrici. Il programma in `examples/G13/functors/` conta gli elementi libere come le cifre di un numero.

```go file=examples/G13/functors/functors.go region=subspaces
// Subspaces yields one reduced echelon matrix for each subspace of dimension r of F_p^n.
func Subspaces(p, r, n int) iter.Seq[[][]int] {
    return func(yield func([][]int) bool) {
        for _, pivots := range subsets(r, n) {
            m := make([][]int, r)
            var free []*int
            for i, c := range pivots {
                m[i] = make([]int, n)
                m[i][c] = 1
                for j := c + 1; j < n; j++ {
                    if !slices.Contains(pivots, j) {
                        free = append(free, &m[i][j])
                    }
                }
            }
            for more := true; more; more = next(free, p) {
                if !yield(m) {
                    return
                }
            }
        }
    }
}

// next adds 1 to the number with the given digits in base p. It returns false when all digits are 0 again.
func next(digits []*int, p int) bool {
    for _, d := range digits {
        if *d = (*d + 1) % p; *d != 0 {
            return true
        }
    }
    return false
}
```

trova $35$ piani in $\mathbb{F}_2^4$, $130$ in $\mathbb{F}_3^4$ e $806$ in $\mathbb{F}_5^4$. I sei insiemi di pivot dividono $\operatorname{Gr}(2, 4)$ in pezzi con $p^4, p^3, p^2, p^2, p, 1$ punti, quindi il numero è
$$ (p^2 + 1)(p^2 + p + 1) . $$ {#eq:fop-count-gr24}

Che cosa succede su $\mathbb{Z}/p^e$? Gli schemi sono lisci di dimensione relativa $d = r(n - r)$, e in una carta ogni punto modulo $p$ ha $p^{(e - 1)d}$ sollevamenti. Quindi $\operatorname{Gr}(2, 4)$ ha $35 \cdot 2^4 = 560$ punti con valori in $\mathbb{Z}/4$.

## Matrici invertibili

::: algorithm alg:fop-units (I punti del gruppo lineare generale)
*Input:* $n \ge 1$ e $m \ge 2$. *Output:* il numero di elementi di $\operatorname{GL}_n(\mathbb{Z}/m)$.

1. Esamina tutte le $m^{n^2}$ matrici con elementi $0, \dots, m - 1$.
2. Calcola il determinante, e conta la matrice se $\gcd(\det, m) = 1$.
:::

*Perché è corretto.* Una matrice è invertibile esattamente quando il suo determinante è un'unità. Il conteggio può essere confrontato con una formula. Una matrice è invertibile modulo $m$ se è invertibile modulo ogni primo $p$ che divide $m$. Su $\mathbb{F}_p$ scegli le colonne una dopo l'altra, e troviamo $\prod_{i = 0}^{n - 1}(p^n - p^i)$ matrici. Il teorema cinese dei resti dà quindi
$$ |\operatorname{GL}_n(\mathbb{Z}/m)| = m^{n^2}\prod_{p \mid m}\ \prod_{i = 1}^n\bigl(1 - p^{-i}\bigr) . $$ {#eq:fop-count-gl}
Per $n = 2$ e $m = 2, 3, 4$ l'algoritmo e la formula danno $6, 48, 96$. I test li confrontano per tutti i $m \le 12$, e per $n = 3$ e $m \le 4$.

::: check chk:fop-computing
1. Elenca le sette matrici scalari ridotte per $r = 1$, $n = 3$, $p = 2$.
2. Quanti punti ha $\operatorname{Gr}(1, 2)$ su $\mathbb{Z}/9$?
3. Calcola $|\operatorname{GL}_2(\mathbb{Z}/8)|$ con l'@eq:fop-count-gl, e spiega il quoziente per $|\operatorname{GL}_2(\mathbb{Z}/4)|$.
:::
