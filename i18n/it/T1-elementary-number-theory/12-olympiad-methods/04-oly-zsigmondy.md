---
title: Il teorema di Zsigmondy
source: content/T1-elementary-number-theory/12-olympiad-methods/04-oly-zsigmondy.md
source_hash: "478fc3fc"
translator: agent
reviewed_by: ""
---

I numeri $2^n - 1$ per $n = 1, 2, 3, \dots$ sono $1, 3, 7, 15, 31, 63, 127, 255, \dots$, e quasi ognuno porta un primo che nei precedenti non c'era: 3, 7, 5, 31, poi niente di nuovo in $63 = 3^2 \cdot 7$, poi 127 e 17.

::: definition def:oly-primitive-divisor (Divisore primo primitivo)
Siano $a > b \geq 1$ interi coprimi e $n \geq 1$. Un primo $p$ è un **divisore primo primitivo** di $a^n - b^n$ se $p \mid a^n - b^n$ e $p \nmid a^k - b^k$ per $1 \leq k < n$.
:::

Per $b = 1$ questo significa che $a$ ha ordine $n$ modulo $p$. Allora $n \mid p - 1$, quindi $p \equiv 1 \pmod n$ e $p > n$.

::: theorem thm:oly-zsigmondy (Teorema di Zsigmondy)
Siano $a > b \geq 1$ interi coprimi e $n \geq 2$. Allora $a^n - b^n$ ha un divisore primo primitivo, eccetto in due casi: $n = 2$ con $a + b$ potenza di 2, e $a = 2$, $b = 1$, $n = 6$.
:::

Bang dimostrò il caso $b = 1$ nel 1886 [@bang1886], e Zsigmondy il caso generale nel 1892 [@zsigmondy1892]. Il risultato è spesso chiamato **teorema di Zsigmondy**. Il caso $n = 2$ è un'eccezione perché $a^2 - b^2 = (a - b)(a + b)$, e quando $a + b$ è una potenza di 2 ogni fattore primo divide già $a - b$. Per esempio $3^2 - 1 = 8$. Il caso $2^6 - 1$ è quello nell'elenco qui sopra. La @fig:oly-zsigmondy mostra i divisori primi primitivi di $2^n - 1$ per $n \leq 24$.

::: figure fig:oly-zsigmondy {fig=t1-oly-zsigmondy width=0.85}
I divisori primi primitivi $p$ di $2^n - 1$ per $2 \leq n \leq 24$, rappresentati come $\log_{10} p$. Ogni $n$ ne ha almeno uno tranne $n = 6$. Tutti stanno sopra la curva tratteggiata $p = n + 1$, poiché $p \equiv 1 \pmod n$. Per $n = 11$ sono 23 e 89, e per $n = 23$ sono 47 e 178481.
:::

## Una dimostrazione per $a \geq 3$

Il caso $b = 1$ e $a \geq 3$ si dimostra con i polinomi ciclotomici della @def:cheb-cyclotomic. I divisori primi primitivi di $a^n - 1$ dividono $\Phi_n(a)$. Infatti $x^n - 1$ è il prodotto dei $\Phi_k(x)$ per i divisori $k$ di $n$. Per un divisore proprio $k$ il numero $\Phi_k(a)$ divide $a^k - 1$, che non è divisibile per un divisore primo primitivo. Per la @prop:cheb-cyclotomic-divisors, un fattore primo $q$ di $\Phi_n(a)$ con $q \nmid n$ è primitivo. Gli altri fattori primi sono pochi.

::: proposition prop:oly-zsigmondy-weak (I fattori primi di $\Phi_n(a)$ che non sono primitivi)
Siano $a \geq 2$ e $n \geq 3$, e sia $q$ un fattore primo di $\Phi_n(a)$ che non è un divisore primo primitivo di $a^n - 1$. Allora $q$ è il fattore primo massimo di $n$, e $q^2 \nmid \Phi_n(a)$. Se $a \geq 3$, allora $a^n - 1$ ha un divisore primo primitivo.
:::

::: proof
Sia $d$ l'ordine di $a$ modulo $q$. Allora $d \mid n$ e $d < n$, e $q \mid n$ per la @prop:cheb-cyclotomic-divisors. Scrivi $n = dm$ con $m > 1$. Per un fattore primo $r$ di $m$, ogni divisore di $n/r$ è un divisore proprio di $n$, quindi $\Phi_n(x)(x^{n/r} - 1)$ divide $x^n - 1$. Quindi $q$ divide
$$
Q_r = \frac{a^n - 1}{a^{n/r} - 1} .
$$
Se $q$ è dispari, applica il @thm:oly-lte a $A = a^d$ e $1$. Ottieni $v_q(Q_r) = v_q(m) - v_q(m/r)$, che vale 1 se $r = q$ e 0 altrimenti. Quindi ogni fattore primo di $m$ è $q$, e $n = d q^j$. Poiché $d \mid q - 1$, tutti i fattori primi di $d$ sono minori di $q$, quindi $q$ è il fattore primo massimo di $n$. Inoltre $v_q(\Phi_n(a)) \leq v_q(Q_q) = 1$.

Se $q = 2$, allora $a$ è dispari e $d = 1$. Per un primo dispari $r$, $Q_r$ è una somma di $r$ potenze dispari di $a$, quindi è dispari, così $m$ e $n$ sono potenze di 2. Allora $n \geq 4$ e $\Phi_n(a) = a^{n/2} + 1 \equiv 2 \pmod 4$, poiché $a^{n/2}$ è un quadrato dispari.

Ora sia $a \geq 3$, e sia $P$ il fattore primo massimo di $n$. Se $a^n - 1$ non avesse un divisore primo primitivo, allora per la prima parte $\Phi_n(a)$ dividerebbe $P$. Ma ogni radice $n$-esima primitiva dell'unità $\zeta \neq 1$ soddisfa $|a - \zeta| > a - 1 \geq 2$, quindi $|\Phi_n(a)| > 2^{\varphi(n)}$. Poiché $P \mid n$, si ha $\varphi(n) \geq P - 1$, e $2^{P-1} \geq P$. Quindi $|\Phi_n(a)| > P$, una contraddizione.
:::

Per $a = 2$ la disuguaglianza $|\Phi_n(2)| > 1$ è troppo debole, e infatti $\Phi_6(2) = 3$ è il fattore primo massimo di 6. La dimostrazione completa stima $\Phi_n(2)$ in modo più accurato [@zsigmondy1892].

## Usare il teorema

Trova tutti gli $n \geq 1$ e $k \geq 1$ tali che $2^n - 1 = 3^k$. Il primo 3 divide $2^2 - 1$, quindi è primitivo solo per $n = 2$. Per $n \geq 3$ con $n \neq 6$, il numero $2^n - 1$ ha un divisore primo primitivo, che non è 3. Per $n = 6$, $63$ non è una potenza di 3, e $n = 1$ dà $1$. Quindi $n = 2$, $k = 1$ è l'unica soluzione.

L'@alg:oly-zsigmondy trova i divisori primi primitivi senza fattorizzare completamente $a^n - b^n$.

::: algorithm alg:oly-zsigmondy (Divisori primi primitivi)
1. dati $a > b \geq 1$ coprimi e $n \geq 1$; sia $m = a^n - b^n$
2. per ogni divisore proprio $k$ di $n$
3. | finché $g = \gcd(m, a^k - b^k) > 1$, sostituisci $m$ con $m/g$
4. restituisci i fattori primi di $m$
:::

```go file=examples/T1/olympiad/olympiad.go region=zsigmondy
// Primitive returns the primitive prime divisors of a^n - b^n for
// a > b >= 1 with gcd(a, b) = 1: the primes that divide a^n - b^n and no
// a^k - b^k with 1 <= k < n. It divides out the common factors with
// a^k - b^k for every proper divisor k of n; what is left has only
// primitive prime factors, which it finds with factor.Factor. The part left
// must be below 2^63.
func Primitive(a, b int64, n int) []uint64 {
    m := diff(a, b, n)
    g := new(big.Int)
    for k := 1; k < n; k++ {
        if n%k != 0 {
            continue
        }
        d := diff(a, b, k)
        for g.GCD(nil, nil, m, d).Cmp(big.NewInt(1)) != 0 {
            m.Quo(m, g)
        }
    }
    if !m.IsUint64() || m.Uint64() >= 1<<63 {
        panic("olympiad: primitive part too large")
    }
    ps := factor.Factor(m.Uint64())
    return slices.Compact(ps)
}
```

Il test lo esegue per tutti gli $1 \leq b < a \leq 10$ coprimi e tutti gli $n \geq 2$ con $a^n - b^n < 2^{62}$. Trova le eccezioni $2^6 - 1$, $3^2 - 1$, $5^2 - 3^2$, $7^2 - 1$ e $9^2 - 7^2$, tutte di uno dei due tipi del @thm:oly-zsigmondy.

::: check chk:oly-zsigmondy
1. Trova i divisori primi primitivi di $2^{10} - 1$ e di $3^4 - 1$.
2. Perché 2 non è mai un divisore primo primitivo di $a^n - 1$ per $n \geq 2$?
3. Dimostra che $5^2 - 3^2$ non ha un divisore primo primitivo.
:::
