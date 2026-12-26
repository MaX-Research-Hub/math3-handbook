---
title: Radici razionali
source: content/A4-rings/05-polynomial-rings/07-pring-rational-roots.md
source_hash: "9027b0ff"
translator: agent
reviewed_by: ""
---

Il teorema delle radici razionali di S17 dice che una radice razionale $p/q$ ridotta ai minimi termini di un polinomio a coefficienti interi soddisfa $p \mid a_0$ e $q \mid a_n$ (@thm:rrt-rational-root). S17 lo dimostra eliminando i denominatori e usando il lemma di Euclide. Qui lo stesso enunciato segue dal lemma di Gauss e vale su ogni dominio a fattorizzazione unica.

## Il teorema su un dominio a fattorizzazione unica

Come prima, $R$ è un dominio a fattorizzazione unica e $K = \operatorname{Frac} R$. Ogni elemento di $K$ si può scrivere come $a/b$ con $a, b \in R$ e $\gcd(a, b) \sim 1$: prendi una qualsiasi frazione e semplifica per il massimo comune divisore tra numeratore e denominatore.

::: corollary cor:pring-rational-roots (Radici nel campo delle frazioni)
Sia $f = a_0 + a_1 x + \dots + a_n x^n$ in $R[x]$ con $n \geq 1$ e $a_n \neq 0$. Sia $a/b \in K$ una radice di $f$, con $a, b \in R$ e $\gcd(a, b) \sim 1$. Allora $a \mid a_0$ e $b \mid a_n$. In particolare, quando $f$ è monico, ogni radice di $f$ in $K$ appartiene a $R$.
:::

::: proof
Per il teorema del fattore sul campo $K$ (@prop:pring-factor-theorem), $x - a/b$ divide $f$ in $K[x]$, quindi anche $bx - a$. Il polinomio $bx - a$ è primitivo, poiché i suoi coefficienti hanno massimo comune divisore $1$. Per il @lem:pring-divides-primitive, $f = (bx - a) g$ con $g = c_0 + \dots + c_{n-1} x^{n-1}$ in $R[x]$. Confrontiamo i coefficienti di grado massimo e i termini noti: $a_n = b c_{n-1}$ e $a_0 = -a c_0$. Quindi $b \mid a_n$ e $a \mid a_0$. Se $f$ è monico, allora $b \mid 1$, quindi $b$ è un elemento invertibile e $a/b \in R$.
:::

::: lean cor:pring-rational-roots
:::

Per $R = \mathbb{Z}$ questo è il @thm:rrt-rational-root, e il caso monico è il @cor:rrt-monic. La dimostrazione qui non usa disuguaglianze né il lemma di Euclide, solo il lemma di Gauss, quindi funziona anche su $F[t]$.

::: example ex:pring-rational-roots (Radici che non ci sono)
1. Una radice razionale di $x^2 - 2$ sarebbe un numero intero, poiché il polinomio è monico, e dividerebbe $2$. Nessuno tra $\pm 1$, $\pm 2$ è una radice, quindi $\sqrt 2$ è irrazionale. Lo stesso ragionamento mostra che $\sqrt m$ è irrazionale per ogni numero intero positivo $m$ che non è un quadrato perfetto.
2. Sia $R = \mathbb{Q}[t]$ e $f = x^2 - t$ in $R[x]$. Una radice di $f$ in $K = \mathbb{Q}(t)$ sarebbe un polinomio $r(t)$ con $r^2 = t$. Allora $2 \deg r = 1$, il che è impossibile. Quindi $t$ non ha radice quadrata in $\mathbb{Q}(t)$.
:::

## Trovare tutte le radici razionali

Su $\mathbb{Z}$ il teorema fornisce un elenco finito di candidati. Se $a_0 = 0$, allora $0$ è una radice e dividiamo $f$ per la più grande potenza di $x$ che la divide. Dopo questo, $a_0 \neq 0$ e ogni radice razionale è $\pm p/q$ con $p$ divisore positivo di $a_0$ e $q$ divisore positivo di $a_n$.

::: algorithm alg:pring-rational-roots (Tutte le radici razionali di un polinomio a coefficienti interi)
1. se $a_0 = 0$
2. | registra la radice $0$
3. | $f \gets f / x^k$, dove $x^k$ è la più grande potenza di $x$ che divide $f$
4. per ogni divisore positivo $p$ di $a_0$
5. | per ogni divisore positivo $q$ di $a_n$ con $\gcd(p, q) = 1$
6. | | per ogni segno $s$ in $\{1, -1\}$
7. | | | se $f(sp/q) = 0$, registra la radice $sp/q$
8. restituisci le radici registrate in ordine crescente
:::

Ogni radice viene registrata una sola volta, poiché ogni frazione ridotta ai minimi termini compare una sola volta nei passi da 4 a 6. Il numero di valori da provare è al più il doppio del numero di divisori di $a_0$ moltiplicato per il numero di divisori di $a_n$. Il pacchetto trova i divisori per divisioni prove fino alla radice quadrata, il che è veloce per coefficienti piccoli. Per coefficienti grandi il passo difficile è scomporre $a_0$ e $a_n$.

```go file=examples/A4/zpoly/zpoly.go region=roots
// RationalRoots returns the distinct rational roots of f in increasing
// order. By the rational root theorem, a root p/q in lowest terms of a
// polynomial with a_0 != 0 has p | a_0 and q | a_n. A factor x^k of f gives
// the root 0 and is removed first. It panics when f is the zero polynomial.
func RationalRoots(f Poly) []*big.Rat {
    if f.IsZero() {
        panic("zpoly: every number is a root of the zero polynomial")
    }
    var roots []*big.Rat
    k := 0
    for f.c[k].Sign() == 0 {
        k++
    }
    if k > 0 {
        roots = append(roots, new(big.Rat))
        f = Poly{f.c[k:]} // f / x^k
    }
    a0, an := f.c[0], f.Lead()
    g := new(big.Int)
    for _, p := range divisors(a0) {
        for _, q := range divisors(an) {
            if g.GCD(nil, nil, p, q).Cmp(big.NewInt(1)) != 0 {
                continue // p/q is not in lowest terms
            }
            for _, s := range []int64{1, -1} {
                r := new(big.Rat).SetFrac(new(big.Int).Mul(p, big.NewInt(s)), q)
                if f.EvalRat(r).Sign() == 0 {
                    roots = append(roots, r)
                }
            }
        }
    }
    sort.Slice(roots, func(i, j int) bool { return roots[i].Cmp(roots[j]) < 0 })
    return roots
}
```

::: example ex:pring-rational-roots-run (Una ricerca in azione)
Sia $f = 6x^3 - 5x^2 - 2x + 1$. Qui $a_0 = 1$ e $a_3 = 6$, quindi $p = 1$ e $q \in \{1, 2, 3, 6\}$, e ci sono otto candidati $\pm 1, \pm \tfrac12, \pm \tfrac13, \pm \tfrac16$ (@fig:pring-rational-roots). I valori sono
$$ f(1) = 0, \quad f(\tfrac13) = 0, \quad f(-\tfrac12) = 0 , $$
e gli altri cinque valori non sono nulli. Un polinomio di terzo grado ha al più tre radici (@thm:pring-roots), quindi queste sono tutte. Per il teorema del fattore e il lemma di Gauss, i fattori $x - 1$, $3x - 1$ e $2x + 1$ dividono $f$ in $\mathbb{Z}[x]$, e
$$ 6x^3 - 5x^2 - 2x + 1 = (x - 1)(3x - 1)(2x + 1) . $$
I test del pacchetto costruiscono prodotti di fattori di primo grado noti $qx - p$, moltiplicati per $x^2 + 1$, e verificano che la ricerca trovi esattamente le radici $p/q$.
:::

::: figure fig:pring-rational-roots {fig=a4-pring-rational-roots width=0.9}
Gli otto candidati $\pm 1, \pm \tfrac12, \pm \tfrac13, \pm \tfrac16$ per le radici razionali di $6x^3 - 5x^2 - 2x + 1$, su una retta dei numeri sopra il grafico del polinomio. I tre candidati $-\tfrac12$, $\tfrac13$ e $1$ sono radici e sono disegnati pieni. Gli altri cinque sono disegnati vuoti.
:::

::: check chk:pring-rational-roots
1. Elenca i candidati per le radici razionali di $2x^3 + x^2 - 2x - 1$ e trova le radici.
2. Dimostra che $x^3 + x + 1$ non ha radici razionali.
3. Dimostra che $\sqrt[3]{5}$ è irrazionale.
:::
