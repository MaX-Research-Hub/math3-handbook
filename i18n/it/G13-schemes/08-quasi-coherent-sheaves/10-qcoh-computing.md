---
title: Ranghi calcolati con il calcolatore
source: content/G13-schemes/08-quasi-coherent-sheaves/10-qcoh-computing.md
source_hash: "5d723f2d"
translator: agent
reviewed_by: ""
---

## Il rango da una matrice

Sia $A$ un anello e $M$ un $A$-modulo di presentazione finita, il conucleo di una matrice $\Phi$ con $n$ righe e $m$ colonne. Così $A^m \to A^n \to M \to 0$ è esatta. Il prodotto tensoriale con $\kappa(x)$ è right esatto. Sia $\Phi(x)$ la matrice dei valori delle entrate in $x$. Allora
$$ \operatorname{rk}_x \widetilde{M} = n - \operatorname{rank}\Phi(x) . $$ {#eq:qcoh-rank-matrix}
Una matrice su un campo ha rango minore di $s$ esattamente quando tutti i suoi minori di dimensione $s$ sono $0$. Così l'insieme con $\operatorname{rk}_x\widetilde{M} \ge r$ è il chiuso dove tutti i minori di $\Phi$ di dimensione $n - r + 1$ si annullano. Questo è di nuovo il @thm:qcoh-semicontinuous, ora con le equazioni. L'ideale di questi minori è l'ideale di Fitting di A7 (@prop:lclz-fitting-generators), e non dipende dalla matrice. Gli *strati*, gli insiemi con $\operatorname{rk}_x\widetilde{M} = r$, sono localmente chiusi.

::: algorithm alg:qcoh-rank (Ranghi nei punti razionali)
*Input:* un primo $p$ e una matrice $\Phi$ su $\mathbb{F}_p[x, y]$ con $n$ righe. *Output:* per ogni $r$ i punti di $\mathbb{F}_p^2$ dove il conucleo di $\Phi$ ha rango $r$.

1. Per ciascuno dei $p^2$ punti $v$ calcola la matrice $\Phi(v)$ su $\mathbb{F}_p$.
2. Trova il suo rango con la riduzione per righe e inserisci $v$ nella lista associata al numero $n - \operatorname{rank}\Phi(v)$.
:::

*Perché è corretto.* Questo è l'@eq:qcoh-rank-matrix, dato che il campo residuo di un punto razionale è $\mathbb{F}_p$.

```go file=examples/G13/modules/modules.go region=rank
// Strata returns for each r the points (x, y) of the plane over F_p where the cokernel of phi has the rank r.
func Strata(phi [][]Poly, p int) [][][2]int {
    n := len(phi)
    out := make([][][2]int, n+1)
    for x := range p {
        for y := range p {
            var a [][]int
            for _, row := range phi {
                var v []int
                for _, f := range row {
                    v = append(v, f.value([3]int{x, y}, p))
                }
                a = append(a, v)
            }
            r := n - Rank(a, p)
            out[r] = append(out[r], [2]int{x, y})
        }
    }
    return out
}
```

Per la matrice dell'@eq:qcoh-opening-presentation il programma trova il rango $2$ in un punto e il rango $1$ negli altri $p^2 - 1$ punti.

::: example ex:qcoh-strata (Una matrice circostante)
Sia $M$ il conucleo di
$$ \Phi = \begin{pmatrix} x & y & 1 \\ y & 1 & x \\ 1 & x & y \end{pmatrix}, \qquad \det\Phi = -(x + y + 1)(x^2 + y^2 + 1 - xy - x - y) . $$
Il supporto di $M$ è la curva $\det\Phi = 0$. I minori di ordine $2$ indicano dove il rango è almeno $2$: tra essi ci sono $x - y^2$ e $y - x^2$, a meno di segno. Quindi un tale punto soddisfa $x = y^2$ e $y = x^2$, e anche $xy - 1$ è un minore. Questo dà $x^3 = 1$ e $y = x^2$. Viceversa, in un tale punto le tre righe sono multipli di $(1, x, x^2)$, quindi il rango di $M$ è $2$ lì.

Su $\mathbb{F}_5$ l'unica soluzione di $x^3 = 1$ è $1$. La @fig:qcoh-strata mostra il risultato del programma: il rango è $0$ in $19$ punti, $1$ in $5$ punti e $2$ in $(1, 1)$. Su $\mathbb{F}_7$ le soluzioni sono $1$, $2$ e $4$, e ci sono tre punti con rango $2$.
:::

::: figure fig:qcoh-strata {fig=g13-qcoh-strata width=0.8}
Il rango del conucleo della matrice $\Phi$ dell'@ex:qcoh-strata nei $25$ punti del piano su $\mathbb{F}_5$. I cinque punti con rango $1$ stanno sulla retta $x + y + 1 = 0$. Il punto $(1, 1)$ ha rango $2$.
:::

La figura nasconde una parte del supporto. Il secondo fattore di $\det\Phi$ è il prodotto delle due rette $x + \omega y + \omega^2 = 0$ per le radici $\omega \in \mathbb{F}_{25}$ di $\omega^2 + \omega + 1 = 0$. Si incontrano in $(1, 1)$, e questo è il loro unico punto su $\mathbb{F}_5$. Quindi il punto $(1, 1)$ non è isolato nel supporto.

## Le dimensioni di un modulo graduato

Per un modulo graduato di tipo finito su $S = k[x_0, \dots, x_n]$ ogni componente omogenea $M_d$ è uno spazio vettoriale di dimensione finita. Sia $M$ il conucleo di $\Phi : \bigoplus_j S(-b_j) \to \bigoplus_i S(-a_i)$, come nel @cor:qcoh-graded-presentation.

::: algorithm alg:qcoh-degree (La dimensione in un grado)
*Input:* un campo $k$, i gradi $a_i$ e $b_j$, la matrice $\Phi$ con entrate $\Phi_{ij} \in S_{b_j - a_i}$, e $d \in \mathbb{Z}$. *Output:* $\dim_k M_d$.

1. Elenca le coppie $(i, e)$ formate da un indice $i$ e un monomio $e$ di grado $d - a_i$. Costituiscono una base di $\bigoplus_i S(-a_i)_d$.
2. Per ogni $j$ e ogni monomio $e$ di grado $d - b_j$ scrivi il vettore $(e\,\Phi_{ij})_i$ in questa base.
3. Restituisci il numero di coppie del passo 1 meno il rango dei vettori del passo 2.
:::

*Perché è corretto.* La componente di grado $d$ di una successione esatta di moduli graduati è esatta. Quindi $M_d$ è il conucleo dell'applicazione lineare $\Phi_d$, e i vettori del passo 2 sono le immagini di una base. La funzione `Dim` in `examples/G13/modules/` è questo algoritmo su $\mathbb{F}_p$ per $n \le 2$.

Per l'ideale $I = (x_1, x_2)$ di un punto del piano, $\dim I_d = \binom{d + 2}{2} - 1$ per $d \ge 1$, poiché $S/I = k[x_0]$. Nella presentazione $S(-2) \to S(-1)^2 \to I \to 0$, come nell'@eq:qcoh-koszul, la prima applicazione è iniettiva, poiché $S$ è un dominio. Quindi ottieni $2\binom{d + 1}{2} - \binom{d}{2}$, lo stesso numero. Il programma trova $0, 2, 5, 9, 14, 20, 27$ per $d = 0, \dots, 6$.

::: check chk:qcoh-computing
1. Trova gli strati del conucleo della matrice $\begin{pmatrix} x & 0 \\ 0 & y \end{pmatrix}$ su $k[x, y]$, e il numero dei loro punti su $\mathbb{F}_p$.
2. Sia $\Phi$ una matrice con $n$ righe e $m < n$ colonne. Qual è il rango minimo possibile del conucleo in un punto?
3. Sia $M = S/(x_0^2, x_1)$ su $\mathbb{P}^1$. Calcola $\dim M_d$ per ogni $d$ con l'@alg:qcoh-degree o a mano. Quale è il fascio $\widetilde{M}$?
4. Il conucleo di $\Phi$ ha rango $1$ in tutti i punti di $\mathbb{F}_p^2$. Ne segue che il suo fascio è localmente libero sul piano?
:::
