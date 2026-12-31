---
title: Incollare frazioni con un programma
source: content/G13-schemes/02-spectrum-of-a-ring/08-aff-computing.md
source_hash: "39d0db90"
translator: agent
reviewed_by: ""
---

## Un elemento da molte frazioni

La dimostrazione del @thm:aff-exact è un algoritmo. Richiede un anello in cui si possa calcolare, decidere se un elemento è $0$ e scrivere $1$ come combinazione di elementi dati. Gli anelli $R$ e $R/(m)$ sono di questo tipo se $R$ è $\mathbb{Z}$ o $\mathbb{F}_p[x]$, poiché l'algoritmo euclideo fornisce la combinazione.

::: algorithm alg:aff-glue (Un elemento da frazioni concordi)
Input: $A = R/(m)$ come sopra, e $a_i, f_i \in A$ per $i = 1, \dots, n$. Output: l'elemento $b \in A$ con $b = a_i/f_i$ in $A_{f_i}$ per ogni $i$, oppure l'indicazione che due frazioni differiscono su un'intersezione, oppure che gli insiemi $D(f_i)$ non ricoprono $\operatorname{Spec} A$.

1. Trova il più piccolo $N \ge 0$ tale che $(f_if_j)^N(a_if_j - a_jf_i) = 0$ in $A$ per ogni $i, j$. Se non esiste, due frazioni sono diverse.
2. Trova $c_1, \dots, c_n$ con $c_1f_1^{N + 1} + \dots + c_nf_n^{N + 1} = 1$ in $A$. Se non esistono, gli insiemi non ricoprono.
3. Restituisci $b = \sum_i c_ia_if_i^N$.
:::

Questa è l'@eq:aff-glued con $r = 1$. Nel passo 1 la ricerca è finita. Per $m = 0$ l'anello è un dominio, quindi $N \le 1$ basta, e $N = 1$ è necessario solo se qualche $f_i$ è $0$. Per $m \ne 0$ sia $e$ l'esponente massimo nella fattorizzazione di $m$. Per ogni potenza prima $q^s$ in $m$, l'elemento $f^e$ è $0$ modulo $q^s$ se $q$ divide $f$, ed è un'unità in caso contrario. Quindi se qualche potenza di $f$ annulla un elemento di $A$, allora $f^e$ lo annulla, e $N \le e$ basta. Il programma non fattorizza $m$. Si ferma a un limite fisso `limit`, che è $1$ per $m = 0$ e $62$ per $m \ne 0$. Abbiamo $e \le 62$ per interi minori di $2^{63}$ e per polinomi di grado al più $62$. Nel programma $d$ è il massimo comun divisore di $m$ e delle potenze $f_i^{N + 1}$.

```go file=examples/G13/spec/spec.go region=glue
for N = 0; !A.agree(a, f, N); N++ { // (f_i f_j)^N (a_i f_j - a_j f_i) = 0 for all i, j
    if N == limit {
        return b, N, ErrAgree
    }
}
d, c := m, make([]E, len(f)) // d = c_0 f_0^(N+1) + ... in A
for i := range f {
    var s, t E
    d, s, t = Gcd(R, d, A.pow(f[i], N+1))
    for j := range i {
        c[j] = A.mul(s, c[j])
    }
    c[i] = A.mod(t)
}
if R.IsZero(d) {
    return b, N, ErrCover
}
u, r := R.DivMod(R.Const(1), d)
if !R.IsZero(r) {
    return b, N, ErrCover // d is not a unit
}
b = R.Const(0)
for i := range f { // b is the sum of the c_i a_i f_i^N
    b = A.mod(R.Add(b, A.mul(A.mul(u, c[i]), A.mul(a[i], A.pow(f[i], N)))))
}
return b, N, nil
```

::: example ex:aff-glue-z12 (Incollamento su due punti)
Su $\operatorname{Spec}\mathbb{Z}/12$ prendi $1/2$ su $D(2)$ e $1/3$ su $D(3)$. L'intersezione è $D(6) = \varnothing$, quindi le frazioni concordano lì. Ma $a_1f_2 - a_2f_1 = 3 - 2 = 1$ non è $0$ in $\mathbb{Z}/12$. È annullato da $6^2 = 0$ ma non da $6$, quindi $N = 2$. Una relazione per le terze potenze è $2 \cdot 2^3 + 7 \cdot 3^3 = 205 = 1$. Quindi
$$ b = 2 \cdot 1 \cdot 2^2 + 7 \cdot 1 \cdot 3^2 = 71 = 11 . $$
Verifica: $11 \cdot 2 = 22 = 1$ in $\mathbb{Z}/3 = A_2$, e $11 \cdot 3 = 33 = 1$ in $\mathbb{Z}/4 = A_3$. Su uno spettro finito discreto l'incollamento è il teorema cinese dei resti.
:::

## I punti di una curva nelle fibre

Il secondo programma trova i punti di $V(I) \subseteq \operatorname{Spec}\mathbb{Z}[x]$ sopra un primo $p$. A7 faceva questo per un singolo polinomio, mediante divisione tentata (@alg:prsp-fibre-zx). Con più polinomi intersechiamo delle curve.

::: algorithm alg:aff-arithmetic-plane (Punti di una curva su $\mathbb{Z}$)
Input: polinomi $F_1, \dots, F_n \in \mathbb{Z}[x]$ e un primo $p$. Output: i punti $(p, g)$ di $V(F_1, \dots, F_n)$ sopra $p$, ciascuno con il suo grado $\deg g$ e la sua molteplicità, oppure l'indicazione che l'intera fibra appartiene a questo insieme.

1. Calcola il massimo comun divisore $h$ di $\bar F_1, \dots, \bar F_n$ in $\mathbb{F}_p[x]$. Se $h = 0$, l'intera fibra appartiene all'insieme.
2. Fattorizza $h$. Ogni fattore irriducibile $\bar g$ dà un punto, e il suo esponente in $h$ è la molteplicità.
:::

```go file=examples/G13/spec/spec.go region=fibre
R := Poly{p}
var h []int // a generator of the image of I in F_p[x]
for _, f := range eqs {
    h, _, _ = Gcd(R, h, R.Reduce(f))
}
factors, ok := zx.FibreZx(h, p) // the irreducible factors of h, by trial division
var out []Point
for _, g := range factors {
    out = append(out, Point{P: p, G: g.G, Deg: g.G.Deg(), Mult: g.Mult})
}
return out, ok
```

Per $x^2 + 1$ e i primi fino a $29$ l'output ha tre forme.

| $p$ | punti di $V(x^2 + 1)$ sopra $p$ | grado | molteplicità |
| --- | --- | --- | --- |
| $2$ | uno: $(2, x + 1)$ | $1$ | $2$ |
| $5$, $13$, $17$, $29$ | due, per $p = 13$: $(13, x + 5)$ e $(13, x + 8)$ | $1$ | $1$ |
| $3$, $7$, $11$, $19$, $23$ | uno: $(p, x^2 + 1)$ | $2$ | $1$ |

Per ogni $p < 100$ la somma di grado per molteplicità è $2$, come afferma la @prop:aff-fibre-degree, e i casi sono quelli che i primi gaussiani forniscono nella @sec:aff-fibres.

Con $x^2 + 1$ e $2x - 1$ insieme, il programma trova il punto $(5, x - 3)$ e nessun punto sopra un altro $p < 200$. Questo è coerente con l'anello $\mathbb{Z}/5$ nella @sec:aff-nilpotents. Per $x^2 + 1$ e $x - 7$ trova punti sopra $2$ e $5$, entrambi con molteplicità $1$. Qui l'anello è $\mathbb{Z}[x]/(x^2 + 1, x - 7) = \mathbb{Z}/50$, poiché $7^2 + 1 = 50$. La spiga nel punto sopra $5$ è $\mathbb{Z}/25$. Quindi lì le curve si toccano, e il programma non lo vede: l'ispessimento avviene nella direzione di $\mathbb{Z}$ e non nella direzione della fibra.

::: check chk:aff-computing
1. Su $\operatorname{Spec}\mathbb{Z}/6$ incolla $1/2$ su $D(2)$ e $1/3$ su $D(3)$. Quale $N$ usa l'algoritmo?
2. Perché l'@alg:aff-glue rifiuta $a_1/4$ e $a_2/6$ su $\operatorname{Spec}\mathbb{Z}$, anche quando sono uguali?
3. Trova i punti di $V(x^2 - 2)$ sopra $2$, $3$ e $7$, con grado e molteplicità.
4. Trova l'anello dell'intersezione di $x^2 + 1 = 0$ con $x = 3$. Sopra quali primi le curve si incontrano?
:::
