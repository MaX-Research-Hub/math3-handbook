---
title: Calcolo
source: content/G9-differential-topology/10-exotic-spheres/08-exot-computing.md
source_hash: "5287c80a"
translator: agent
reviewed_by: ""
---

Le dimostrazioni sono finite, e quello che resta è aritmetica con interi e frazioni. Lasciamo che un programma lo faccia. Prende i due numeri di una varietà $W$ e restituisce i due numeri del suo bordo. Un secondo programma calcola gli ordini dei gruppi $bP_{4k}$.

## I numeri di un bordo

::: algorithm alg:exot-numbers (I numeri modulo 7 e 28)
Input: gli interi $p = p_1^2[W]$ e $\sigma = \sigma(W)$ di una varietà compatta orientata di dimensione 8 $W$ il cui bordo $\Sigma$ è una sfera di omotopia. Per il fibrato $W_{h,1-h}$ poni $k = 2h - 1$, $p = 4k^2$ e $\sigma = 1$.

1. $\ell$ è il resto di $2p - \sigma$ modulo $7$.
2. Dividi $p - 4\sigma$ per $32$. Se la divisione lascia un resto, fermati: $W$ non è 3-connessa, oppure l'input è sbagliato.
3. Prendi il quoziente modulo $28$.

Output: $\ell(\Sigma)$ e $28\mu(\Sigma)$.
:::

*Perché è corretto.* Il Passo 1 è l'@eq:exot-invariant. Per $W$ 3-connessa il @thm:exot-eells-kuiper afferma che $28\mu = (p - 4\sigma)/32$ è un intero, e i Passi 2 e 3 lo calcolano modulo $28$. Per i fibrati $p$ e $\sigma$ derivano dalla dimostrazione del @thm:exot-seven-spheres. In Go il resto di un numero negativo può essere negativo, quindi la funzione `mod` lo corregge.

```go file=examples/G9/spheres/numbers.go region=numbers
// Bounding holds the two numbers of a compact oriented 8-manifold W whose
// boundary is a homotopy sphere: the square of the first Pontryagin class
// and the signature.
type Bounding struct {
    P1Square, Signature int64
}

// Bundle returns the numbers of the disc bundle with the boundary M(h, 1-h).
func Bundle(h int64) Bounding {
    k := 2*h - 1
    return Bounding{P1Square: 4 * k * k, Signature: 1}
}

// Mod7 returns Milnor's invariant 2 p - s modulo 7.
func (w Bounding) Mod7() int64 {
    return mod(2*w.P1Square-w.Signature, 7)
}

// Mod28 returns (p - 4 s)/32 modulo 28, which is 28 times the number of Eells
// and Kuiper. It returns false if 32 does not divide p - 4 s.
func (w Bounding) Mod28() (int64, bool) {
    d := w.P1Square - 4*w.Signature
    return mod(d/32, 28), d%32 == 0
}

func mod(a, n int64) int64 { return (a%n + n) % n }
```

I numeri sono piccoli, quindi `int64` basta. La funzione successiva esamina tutti gli $h$ con $|h| \leq 100$ e conta i valori. La funzione dopo quella mantiene un solo numero per ogni coppia $m$, $-m$.

```go file=examples/G9/spheres/numbers.go region=classes
// Values returns the set of all Mod28 values of the bundles with |h| <= top
// in increasing order, and how often each value occurs.
func Values(top int64) ([]int64, map[int64]int) {
    count := map[int64]int{}
    for h := -top; h <= top; h++ {
        m, _ := Bundle(h).Mod28()
        count[m]++
    }
    var list []int64
    for m := range count {
        list = append(list, m)
    }
    sort.Slice(list, func(i, j int) bool { return list[i] < list[j] })
    return list, count
}

// WithoutOrientation returns one number for each pair m, -m modulo 28 that
// meets the list: the smaller one of the two.
func WithoutOrientation(list []int64) []int64 {
    seen := map[int64]bool{}
    var out []int64
    for _, m := range list {
        if r := min(m, mod(-m, 28)); !seen[r] {
            seen[r] = true
            out = append(out, r)
        }
    }
    sort.Slice(out, func(i, j int) bool { return out[i] < out[j] })
    return out
}
```

Per i $201$ fibrati si ottengono i seguenti numeri. La terza riga dà il minore $h \geq 1$ con questo valore, e l'ultima riga indica quanti dei $201$ numeri $h$ lo hanno.

| $28\mu$ | 0 | 1 | 3 | 6 | 7 | 8 | 10 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | 0 | 1 | 3 | 6 | 0 | 1 | 3 | 6 |
| minimo $h \geq 1$ | 1 | 2 | 3 | 4 | 14 | 9 | 5 | 18 |
| numero di $h$ | 12 | 14 | 14 | 6 | 16 | 14 | 13 | 8 |

| $28\mu$ | 14 | 15 | 17 | 20 | 21 | 22 | 24 | 27 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | 0 | 1 | 3 | 6 | 0 | 1 | 3 | 6 |
| minimo $h \geq 1$ | 21 | 6 | 10 | 25 | 7 | 13 | 17 | 11 |
| numero di $h$ | 16 | 14 | 14 | 8 | 14 | 16 | 16 | 6 |

Questi sono i $16$ valori dell'@eq:exot-sixteen. La funzione $h(h-1)/2$ modulo $28$ ha periodo $56$, quindi valori di $h$ più grandi non danno nuovi valori. Senza orientazione restano $11$ classi, come nell'@ex:exot-sixteen.

Quindi $12$ dei $201$ fibrati sono la sfera standard $S^7$. Appartengono a $h = -63, -56, -55, -48, -7, 0, 1, 8, 49, 56, 57$ e $64$. Per altri $46$ si ha $\ell = 0$ e $28\mu$ vale $7$, $14$ oppure $21$. Questi sono esotici, e il numero di Milnor non lo vede. I restanti $143$ fibrati hanno $\ell \neq 0$, e il @thm:exot-seven-spheres dimostra che sono esotici. Per essi non serve nessun enunciato oltre ai fatti del @thm:exot-pontryagin-facts.

*Il plumbing.* Il test del programma contiene anche $E_8$. Controlla che il determinante è $1$, che tutti i minori principali sono positivi e che la matrice inversa ha elementi interi. Con $p = 0$ e $\sigma = 8$ l'algoritmo dà $\ell = 6$ e $28\mu = 27$.

## Gli ordini dei gruppi di bordo

L'@eq:exot-bp-order richiede i numeri di Bernoulli. Iniziano con $B_0 = 1$, e per $m \geq 1$
$$ B_m = -\frac{1}{m+1} \sum_{i=0}^{m-1} \binom{m+1}{i} B_i . $$ {#eq:exot-bernoulli}

::: algorithm alg:exot-boundary-orders (L'ordine di $bP_{4k}$)
Input: un intero $K \geq 2$.

1. Poni $B_0 = 1$. Per $m = 1, \dots, 2K$ calcola $B_m$ con l'@eq:exot-bernoulli.
2. Per $k = 2, \dots, K$ scrivi $4|B_{2k}|/k$ come frazione ridotta ai minimi termini. Moltiplica il suo numeratore per $2^{2k-2}(2^{2k-1} - 1)$.

Output: gli ordini di $bP_8, bP_{12}, \dots, bP_{4K}$.
:::

*Perché è corretto.* I numeri di Bernoulli sono definiti da $x/(e^x - 1) = \sum B_m x^m/m!$. Moltiplica questa identità per $e^x - 1 = \sum_{r \geq 1} x^r/r!$ e confronta i coefficienti di $x^{m+1}$ nei due membri. Per $m \geq 1$ ottieni $\sum_{i=0}^{m} \binom{m+1}{i} B_i = 0$. Il termine con $i = m$ è $(m+1)B_m$, e segue l'@eq:exot-bernoulli. Il Passo 2 è l'@eq:exot-bp-order.

Il numeratore richiede frazioni esatte: un numero approssimato non ha numeratore. Il tipo `big.Rat` di Go mantiene ogni frazione nei minimi termini.

```go file=examples/G9/spheres/orders.go region=bernoulli
// Bernoulli returns the numbers B_0, B_1, ..., B_top with B_1 = -1/2. They
// come from the rule that binom(m+1, 0) B_0 + ... + binom(m+1, m) B_m = 0 for
// all m >= 1.
func Bernoulli(top int) []*big.Rat {
    b := []*big.Rat{big.NewRat(1, 1)}
    for m := 1; m <= top; m++ {
        sum := new(big.Rat)
        for i, bi := range b {
            c := new(big.Int).Binomial(int64(m+1), int64(i))
            sum.Add(sum, new(big.Rat).Mul(new(big.Rat).SetInt(c), bi))
        }
        b = append(b, sum.Mul(sum, big.NewRat(-1, int64(m+1))))
    }
    return b
}
```

```go file=examples/G9/spheres/orders.go region=orders
// BoundaryOrder returns the order of the group of homotopy spheres of
// dimension 4k-1 that bound a parallelizable manifold, for k >= 2. The
// argument b2k is the Bernoulli number B_2k.
func BoundaryOrder(k int, b2k *big.Rat) *big.Int {
    c := new(big.Rat).Mul(big.NewRat(4, int64(k)), new(big.Rat).Abs(b2k))
    one := big.NewInt(1)
    order := new(big.Int).Lsh(one, uint(2*k-1))
    order.Sub(order, one)
    order.Lsh(order, uint(2*k-2))
    return order.Mul(order, c.Num())
}

// BoundaryOrders returns the orders for k = 2, ..., top. Entry i belongs to
// k = i + 2, and so to the dimension 4i + 7.
func BoundaryOrders(top int) []*big.Int {
    b := Bernoulli(2 * top)
    var list []*big.Int
    for k := 2; k <= top; k++ {
        list = append(list, BoundaryOrder(k, b[2*k]))
    }
    return list
}
```

| $k$ | dimensione $4k - 1$ | $2^{2k-2}(2^{2k-1} - 1)$ | numeratore di $4\lvert B_{2k} \rvert/k$ | ordine di $bP_{4k}$ |
| --- | --- | --- | --- | --- |
| 2 | 7 | 28 | 1 | 28 |
| 3 | 11 | 496 | 2 | 992 |
| 4 | 15 | 8128 | 1 | 8128 |
| 5 | 19 | 130816 | 2 | 261632 |
| 6 | 23 | 2096128 | 691 | 1448424448 |
| 7 | 27 | 33550336 | 2 | 67100672 |
| 8 | 31 | 536854528 | 3617 | 1941802827776 |
| 9 | 35 | 8589869056 | 87734 | 753623571759104 |
| 10 | 39 | 137438691328 | 174611 | 23998307331473408 |

Le prime quattro righe sono l'@ex:exot-bp-orders. Per $k = 6$ compare il numero primo $691$. È il numeratore di $|B_{12}| = \frac{691}{2730}$. Per $k$ grande l'ordine cresce più in fretta di ogni potenza di un numero fisso, perché lo fanno i numeri di Bernoulli. In dimensione $39$ ci sono già più di $10^{16}$ sfere esotiche.

::: check chk:exot-computing
1. Usa l'@alg:exot-numbers per $M_{5,-4}$. I due risultati sono coerenti tra loro?
2. Dimostra direttamente che $32$ divide $p - 4\sigma$ per tutti i fibrati $W_{h,1-h}$.
3. Un amico dimentica il numeratore nel Passo 2 dell'@alg:exot-boundary-orders. Per quali valori di $k$ nella tabella il risultato è ancora corretto? Che cosa ottiene per $k = 3$?
:::
