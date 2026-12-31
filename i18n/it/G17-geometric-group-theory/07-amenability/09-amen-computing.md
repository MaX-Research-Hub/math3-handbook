---
title: Al calcolatore
source: content/G17-geometric-group-theory/07-amenability/09-amen-computing.md
source_hash: "b82aae05"
translator: agent
reviewed_by: ""
---

I tre numeri $h(G, S)$, $\|A\|$ e $p_{2n}(1)$ appartengono a un grafo infinito. Un calcolatore può trattarne pezzi finiti. Da quale parte della verità ci danno una stima?

::: proposition prop:amen-finite-bounds (Stime da pezzi finiti)
1. Sia $\lambda_R$ il valore massimo di $\langle Af, f \rangle$ per le funzioni $f$ con $\|f\| = 1$ che sono $0$ fuori dalla palla $B(R)$. Allora $\lambda_R$ cresce con $R$ e $\lambda_R \to \|A\|$.
2. Le radici $p_{2n}(1)^{1/2n}$ crescono con $n$ e il loro limite è $\|A\|$.
3. Ogni insieme finito non vuoto $F$ dà $h(G, S) \leq |\partial F| / |F|$ e $\|A\| \geq 1 - |\partial F| / (|S| \, |F|)$.
:::

::: proof
*1.* Una palla più grande ammette più funzioni. Ogni $f$ con supporto finito è $0$ fuori da qualche palla, e $|\langle Af, f \rangle| \leq \langle A|f|, |f| \rangle$. Queste $f$ bastano per la norma, come abbiamo visto nella Sezione 7.6. *2.* Nella dimostrazione del @thm:amen-return $p_{2n}(1)^{1/2n}$ è la media geometrica dei primi $n$ quozienti, e i quozienti crescono. *3.* Questa è la definizione di $h$ e dell'@eq:amen-indicator.
:::

Quindi tutti e tre i metodi danno una minorazione per $\|A\|$. Se un gruppo è amenabile, possono mostrare che $\|A\|$ è vicino a $1$. Non dimostrano mai che un gruppo non è amenabile. Per questo serve un ragionamento che riguardi tutto il gruppo, come un'applicazione nel @thm:amen-two-to-one.

::: algorithm alg:amen-returns (Conteggio esatto dei ritorni)
In ingresso: una forma normale per gli elementi, i generatori $S$ e $n$. In uscita: il numero $c_{2k}$ delle parole di lunghezza $2k$ con valore $1$, per $k \leq n$.

1. Parti dalla funzione $w_0 = \delta_1$. Conta le parole di lunghezza $0$ secondo il loro valore.
2. Per $k = 1, \dots, n$ calcola $w_k(y) = \sum_{s \in S} w_{k-1}(ys^{-1})$ e $c_{2k} = \sum_x w_k(x)^2$.
:::

Il Passo 2 è corretto, poiché una parola di lunghezza $2k$ con valore $1$ è una parola con valore $x$ seguita da una parola con valore $x^{-1}$, e i due tipi sono in ugual numero. Quindi per i ritorni fino a $2n$ basta la palla $B(n)$.

```go file=examples/G17/amenable/amenable.go region=returns
// Returns fornisce, per k = 0, ..., n, il numero di parole di lunghezza 2k sui
// generatori il cui prodotto è 1. Richiede len(gens)^n < 2^64. La lista gens
// contiene l'inverso di ciascuno dei suoi elementi.
func Returns[E comparable](one E, gens []E, mul func(g, s E) E, n int) []*big.Int {
    words := map[E]uint64{one: 1} // il numero di parole di lunghezza k che terminano in x
    counts := []*big.Int{big.NewInt(1)}
    for k := 1; k <= n; k++ {
        next := map[E]uint64{}
        for x, c := range words {
            for _, s := range gens {
                next[mul(x, s)] += c
            }
        }
        words = next
        sum, sq := new(big.Int), new(big.Int)
        for _, c := range words {
            sq.SetUint64(c)
            sum.Add(sum, sq.Mul(sq, sq))
        }
        counts = append(counts, sum)
    }
    return counts
}
```

::: algorithm alg:amen-ratio (Rapporto minimo in una famiglia)
In ingresso: insiemi finiti non vuoti $F_1, \dots, F_m$ e i generatori. In uscita: un $i$ per cui $|\partial F_i| / |F_i|$ è minimo, con il rapporto come frazione.

1. Per ogni $i$ conta le coppie $(x, s)$ con $x \in F_i$ e $xs \notin F_i$, come nell'@eq:amen-count.
2. Confronta le frazioni in modo esatto.
:::

```go file=examples/G17/amenable/amenable.go region=ratio
// Boundary counts the edges of the Cayley graph that leave the finite set f.
func Boundary[E comparable](f map[E]bool, gens []E, mul func(g, s E) E) int {
    edges := 0
    for x := range f {
        for _, s := range gens {
            if !f[mul(x, s)] {
                edges++
            }
        }
    }
    return edges
}

// Least restituisce l'indice di un insieme con il rapporto tra bordo e dimensione più piccolo
// in una famiglia di insiemi finiti non vuoti, e tale rapporto come frazione.
func Least[E comparable](sets []map[E]bool, gens []E, mul func(g, s E) E) (int, *big.Rat) {
    best, least := -1, new(big.Rat)
    for i, f := range sets {
        r := big.NewRat(int64(Boundary(f, gens, mul)), int64(len(f)))
        if best < 0 || r.Cmp(least) < 0 {
            best, least = i, r
        }
    }
    return best, least
}
```

Per gli insiemi $F_1, \dots, F_{10}$ dell'@ex:amen-lamplighter il programma restituisce l'ultimo e il rapporto $\frac15$. Nel gruppo di Heisenberg prendi la scatola degli elementi $(p, q, r) = z^ry^qx^p$ con $0 \leq p, q < n$ e $0 \leq r < n^2$. I generatori $x^{\pm 1}$ cambiano $p$, e $2n^3$ lati escono dalla scatola in queste direzioni. Il generatore $y$ cambia $q$ in $q + 1$ e $r$ in $r + p$. Fa uscire dalla scatola gli $n^3$ elementi con $q = n - 1$, e altri $(n - 1) \sum_p p = \frac12n(n - 1)^2$. Con $y^{-1}$ ne contiamo altrettanti dalla parte opposta della scatola. In tutto
$$ \frac{|\partial F|}{|F|} = \frac{4n^3 + n(n - 1)^2}{n^4} < \frac5n . $$ {#eq:amen-heisenberg}
Per $n = 10$ ci sono $4810$ lati per $10000$ elementi. La tabella seguente riporta le radici calcolate con l'@alg:amen-returns e le stime $\lambda_R$ da un'iterazione $f \mapsto \frac12(f + Af)$ sulla palla.

| Minorazione per $\lVert A \rVert$ | $\mathbb{Z}^2$ | Heisenberg | $L_2$ | $F_2$ |
| --- | --- | --- | --- | --- |
| radice di $p_{10}(1)$ | 0.7555 | 0.6793 | 0.7565 | 0.6726 |
| radice di $p_{20}(1)$ | 0.8406 | 0.7672 | 0.8218 | 0.7336 |
| radice di $p_{40}(1)$ | 0.9014 | 0.8460 | 0.8741 | 0.7798 |
| $\lambda_5$ | | 0.8623 | | 0.7958 |
| $\lambda_{10}$ | | 0.9604 | | 0.8404 |
| $\lVert A \rVert$ | 1 | 1 | 1 | 0.8660 |

A parità di raggio la palla dà una stima migliore delle radici, poiché $f$ è la migliore per quella palla. Dopo $40$ passi la radice per il gruppo di Heisenberg è ancora sotto $\frac{\sqrt3}{2}$, quindi questo numero non esclude nemmeno la norma del gruppo libero. La stima $\lambda_{10}$ la esclude.

::: pitfall
Le relazioni di un gruppo possono essere lunghe. Per i primi tre conteggi dei ritorni il gruppo di Heisenberg dà $4$, $28$ e $232$, come $F_2$, poiché la sua relazione più breve che non è conseguenza di $ss^{-1} = 1$ ha lunghezza $8$. Palle piccole non decidono se un gruppo è amenabile.
:::

::: check chk:amen-computing
1. Quale stima per $h$ nel gruppo di Heisenberg dà $\lambda_{10} = 0.9604$ con il @thm:amen-cheeger? La scatola con $n = 10$ è migliore?
2. Calcola a mano $c_2$ e $c_4$ per $\mathbb{Z}$ con l'@alg:amen-returns.
3. Un programma trova $p_{2n}(1)^{1/2n} = 0.97$ per un gruppo. Il gruppo può non essere amenabile?
:::
