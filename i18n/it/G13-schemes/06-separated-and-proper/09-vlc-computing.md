---
title: Trovare un limite con un programma
source: content/G13-schemes/06-separated-and-proper/09-vlc-computing.md
source_hash: "7c873862"
translator: agent
reviewed_by: ""
---

## Un punto su un campo di serie

Il criterio per $\mathbb{P}^n$ dà una regola che un programma può seguire. Sia $k((t))$ il campo delle serie formali di Laurent, il campo delle frazioni di $k[[t]]$. Un punto di $\mathbb{P}^n(k((t)))$ è dato da $n + 1$ serie. Per l'@ex:vlc-projective-space il suo limite in $t = 0$ richiede una divisione, e poi si pone $t = 0$. Per il programma le componenti sono polinomi di Laurent, quindi hanno un numero finito di termini.

::: algorithm alg:vlc-limit (Il limite di un punto in t = 0)
*Input:* polinomi di Laurent $f_0, \dots, f_n$ su $k$, non tutti nulli. *Output:* il limite di $(f_0 : \dots : f_n)$ in $\mathbb{P}^n(k)$ in $t = 0$.

1. Sia $m$ l'esponente più basso con coefficiente non nullo in qualche $f_i$.
2. Prendi il vettore dei coefficienti di $t^m$ in $f_0, \dots, f_n$.
:::

*Perché è corretto.* Il vettore $t^{-m}(f_0, \dots, f_n)$ dà lo stesso punto su $k((t))$. Le sue componenti appartengono a $k[[t]]$ e almeno una ha termine costante non nullo. Quindi è unimodulare e dà il sollevamento su $k[[t]]$. Il limite è il suo valore in $t = 0$.

```go file=examples/G13/limits/limits.go region=limit
// Limit returns the limit at t = 0 of the point (f[0] : ... : f[n]). Not all f[i] are 0.
func Limit(f []Laurent) []*big.Rat {
    m := math.MaxInt
    for _, g := range f {
        for e, c := range g {
            if c.Sign() != 0 {
                m = min(m, e)
            }
        }
    }
    p := make([]*big.Rat, len(f))
    for i, g := range f {
        p[i] = new(big.Rat)
        if c, ok := g[m]; ok {
            p[i].Set(c)
        }
    }
    return p
}
```

::: example ex:vlc-limit (Una curva nel piano)
Il punto $(t : t^2 : t^3)$ ha $m = 1$ e il limite $(1 : 0 : 0)$. Lo vediamo a mano, poiché $(t : t^2 : t^3) = (1 : t : t^2)$. In $t = \infty$ scriviamo $s = 1/t$. Lo stesso punto è $(s^{-1} : s^{-2} : s^{-3})$ con esponente più basso $-3$, e il limite è $(0 : 0 : 1)$.
:::

Se una componente dell'input è una serie con infiniti termini, il programma ha bisogno solo del suo primo termine non nullo. Ma non può sapere da un numero finito di coefficienti nulli che una serie è $0$. Quindi un programma valido per tutte le serie ha bisogno di un limite superiore per l'ordine come parte dell'input.

## Un punto razionale modulo tutti i primi

Per un punto di $\mathbb{P}^n(\mathbb{Q})$ e un primo $p$ la valutazione è $v_p$, e $p$ prende il posto di $t$.

::: algorithm alg:vlc-reduce (La riduzione di un punto razionale)
*Input:* numeri razionali $a_0, \dots, a_n$, non tutti $0$, e un primo $p$. *Output:* la riduzione di $(a_0 : \dots : a_n)$ in $\mathbb{P}^n(\mathbb{F}_p)$.

1. Sia $m$ il minimo tra i numeri $v_p(a_i)$ per $a_i \ne 0$.
2. Se $a_i \ne 0$ e $v_p(a_i) = m$, scrivi $a_i = p^m u/v$ con interi $u$ e $v$ primi tra $p$. La componente $i$ del risultato è $uv^{-1}$ in $\mathbb{F}_p$.
3. Tutte le altre componenti sono $0$.
:::

*Perché è corretto.* Il vettore $p^{-m}(a_0, \dots, a_n)$ è unimodulare su $\mathbb{Z}_{(p)}$, quindi dà il sollevamento. Le componenti con $v_p(a_i) > m$ sono $0$ modulo $p$.

```go file=examples/G13/limits/limits.go region=reduce
// Reduce returns the reduction modulo the prime p of the point (a[0] : ... : a[n]). Not all a[i] are 0.
func Reduce(a []*big.Rat, p *big.Int) []*big.Int {
    m := math.MaxInt
    for _, x := range a {
        if x.Sign() != 0 {
            m = min(m, Order(x, p))
        }
    }
    r := make([]*big.Int, len(a))
    for i, x := range a {
        r[i] = new(big.Int)
        if x.Sign() != 0 && Order(x, p) == m {
            u, v := unit(x.Num(), p), unit(x.Denom(), p)
            r[i].Mul(u, v.ModInverse(v, p)).Mod(r[i], p)
        }
    }
    return r
}
```

::: example ex:vlc-reduce (Un punto, due metodi)
Sia $P = (2/3 : 4/5)$. *Con le valutazioni.* I valori delle componenti in $2$ sono $1$ e $2$. Quindi $m = 1$ e $P$ diventa $(1 : 0)$ modulo $2$. In $3$ i valori sono $-1$ e $0$, e la riduzione è $(1 : 0)$. In $5$ sono $0$ e $-1$, e la riduzione è $(0 : 1)$. In $7$ entrambi sono $0$. Abbiamo $3^{-1} = 5$ e $5^{-1} = 3$ in $\mathbb{F}_7$, quindi le componenti sono $10 = 3$ e $12 = 5$.

*Con un denominatore comune.* Moltiplica per $15$ e dividi per $2$. Questo dà $P = (5 : 6)$, e riduciamo questo vettore modulo ogni primo:

| $p$ | $2$ | $3$ | $5$ | $7$ | $11$ | $13$ |
|---|---|---|---|---|---|---|
| $(5 : 6)$ | $(1 : 0)$ | $(2 : 0)$ | $(0 : 1)$ | $(5 : 6)$ | $(5 : 6)$ | $(5 : 6)$ |
| $u = b/a$ | $0$ | $0$ | $\infty$ | $4$ | $10$ | $9$ |

Modulo $7$ il primo metodo dà $5/3 = 5 \cdot 5 = 4$, lo stesso valore. Questi sono i punti contrassegnati nella @fig:vlc-reduction.
:::

Il secondo metodo tratta tutti i primi insieme, perché $\mathbb{Z}$ è un dominio a ideali principali. In un dominio di Dedekind con ideali non principali potrebbe non esistere un vettore comune che sia unimodulare per tutti i primi. Il primo metodo funziona ancora, un primo alla volta, e la @prop:vlc-dedekind dice che i risultati si combinano.

I test del pacchetto confrontano i metodi su punti casuali. Controllano anche che il limite non dipenda dalle coordinate. Sia $M(t)$ una matrice su $k[t]$ il cui valore $M(0)$ è invertibile, e sia $f$ un vettore di polinomi di Laurent. Allora il limite di $M(t)f$ è $M(0)$ volte il limite di $f$, perché $M(t)$ è un automorfismo di $\mathbb{P}^n$ su $k[[t]]$.

::: check chk:vlc-computing
1. Trova i limiti di $(t + t^2 : 3t : t^{4})$ in $t = 0$ e in $t = \infty$.
2. Riduci $(1/2 : 1/3 : 1/4)$ modulo $2$ e modulo $3$ con entrambi i metodi.
3. Dai una matrice $M(t)$ su $k[t]$ con $\det M \ne 0$ e un punto $f$ tale che il limite di $M(t)f$ non sia $M(0)$ volte il limite di $f$.
4. Sia $A = \mathbb{Z}[\sqrt{-5}]$. Dimostra che nessun vettore in $A^2$ che dà il punto $(2 : 1 + \sqrt{-5})$ è unimodulare.
:::
