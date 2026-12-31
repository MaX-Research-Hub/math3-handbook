---
title: Al calcolatore
source: content/G17-geometric-group-theory/04-hyperbolic-groups/09-hypg-computing.md
source_hash: "96758c0e"
translator: agent
reviewed_by: ""
---

La funzione seguente esegue l'@alg:hypg-dehn-algorithm con le due pile della Sezione 4.4 e un relatore $r$. Una lettera maiuscola rappresenta un inverso. La tabella è la parola $rr$ e il suo inverso.

```go file=examples/G17/hyperbolic/dehn.go region=dehn
// Dehn accorcia la parola w con il relatore r e conta le sostituzioni. Sostituisce una parte u con almeno run
// lettere se uv è una coniugato ciclico di r o del suo inverso. L'inverso della lettera s è s^0x20.
func Dehn(w, r string, run int) (string, int) {
    table := r + r + "|" + Inverse(r+r)
    left, right := []byte{}, []byte{} // le teste di entrambi i mucchi sono in fondo
    for i := len(w) - 1; i >= 0; i-- {
        right = append(right, w[i])
    }
    count := 0
    for len(right) > 0 {
        s := right[len(right)-1]
        right = right[:len(right)-1]
        if n := len(left); n > 0 && left[n-1] == s^0x20 {
            left = left[:n-1]
            continue
        }
        left = append(left, s)
        for k := min(len(r), len(left)); k >= run; k-- {
            cut := len(left) - k
            i := strings.Index(table, string(left[cut:]))
            if i < 0 {
                continue
            }
            for _, x := range []byte(table[i+k : i+len(r)]) {
                right = append(right, x^0x20)
            }
            left = left[:cut]
            count++
            break
        }
    }
    return string(left), count
}
```

Per il gruppo di superficie il relatore $r$ è `abABcdCD` e `run` è $5$. Un test genera $1000$ prodotti casuali di coniugati di $r$ e $r^{-1}$, e ognuno diventa vuoto. Per il @lem:hypg-surface-dehn questo vale anche con `run` $= 6$, e il test lo conferma.

::: algorithm alg:hypg-four-points (La costante della condizione sui quattro punti)
In ingresso: le distanze tra i punti di uno spazio metrico finito. In uscita: il minimo $\eta$ nell'@eq:hypg-four-sums.

1. Per ogni insieme di quattro punti calcola le tre somme di distanze per i tre modi di formare due coppie.
2. Sottrai la seconda somma più grande dalla più grande.
3. Restituisci la metà della differenza massima trovata nel passo 2.
:::

```go file=examples/G17/hyperbolic/fourpoints.go region=fourpoints
// FourPoints restituisce la costante minima nella condizione con quattro punti per la tabella di distanze d.
func FourPoints(d [][]int) float64 {
    worst := 0
    for x := range d {
        for y := range x {
            for z := range y {
                for t := range z {
                    a, b, c := d[x][y]+d[z][t], d[x][z]+d[y][t], d[x][t]+d[y][z]
                    a, b = max(a, b), min(a, b)
                    a, b = max(a, c), max(b, min(a, c))
                    worst = max(worst, a-b)
                }
            }
        }
    }
    return float64(worst) / 2
}
```

Il tempo cresce come la quarta potenza del numero di punti. Alcuni valori:

| Spazio | Punti | Minimo $\eta$ |
| --- | --- | --- |
| un albero casuale | $40$ | $0$ |
| la griglia di $n \times n$ punti, $n = 2, \dots, 7$ | $n^2$ | $n - 1$ |
| un ciclo di $12$ e di $24$ lati | $12$, $24$ | $3$, $6$ |
| le palle $B(1)$ e $B(2)$ nel gruppo dell'ottagono | $9$, $65$ | $0$, $0$ |
| la palla $B(3)$ nel gruppo dell'ottagono | $457$ | $2$ |

Il gruppo dell'ottagono è $\Gamma$ del @thm:qiso-octagon con gli otto accoppiamenti di lati $t_k$ come generatori. Per le griglie la costante cresce con il diametro, come deve essere per l'@ex:hypg-lattice. Una parte finita di un gruppo dà solo una minorazione per l'$\eta$ dell'intero gruppo. I relatori hanno $8$ lettere, quindi $B(2)$ ha ancora le distanze di un albero, mentre $B(3)$ no.

::: check chk:hypg-computing
1. Quanti insiemi di quattro punti controlla il programma per i $65$ punti di $B(2)$?
2. Il programma restituisce $\eta = 1$ per la griglia di $2 \times 2$ punti. Quali quattro punti la danno?
3. Che cosa restituisce la funzione `Dehn` per la parola `acAC` e `run` $= 5$? Che cosa ci dice questo su $a$ e $c$?
:::
