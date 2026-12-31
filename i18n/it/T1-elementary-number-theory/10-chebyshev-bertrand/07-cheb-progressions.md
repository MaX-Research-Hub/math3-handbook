---
title: I primi nelle progressioni
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/07-cheb-progressions.md
source_hash: "aedaa8ea"
translator: agent
reviewed_by: ""
---

La dimostrazione di Euclide si adatta ad alcune progressioni. F1 trova infiniti primi $\equiv 3 \pmod 4$ (@exr:pc-4k3), e la @prop:qres-primes-4k1 trova infiniti primi $\equiv 1 \pmod 4$. Questa sezione trova infiniti primi $\equiv 1 \pmod n$ per ogni $n$, usando i polinomi le cui radici sono le radici dell'unità.

## I polinomi ciclotomici

Un numero complesso $\zeta$ con $\zeta^n = 1$ è una radice $n$-esima dell'unità. È primitiva se $\zeta^d \neq 1$ per $0 < d < n$. Le radici $n$-esime primitive dell'unità sono i numeri $e^{2\pi i k/n}$ con $1 \leq k \leq n$ e $\gcd(k, n) = 1$, quindi ce ne sono $\varphi(n)$.

::: definition def:cheb-cyclotomic (Polinomio ciclotomico)
Per $n \geq 1$, il **polinomio ciclotomico** $n$-esimo è
$$
\Phi_n(x) = \prod_{\zeta} (x - \zeta) ,
$$
dove $\zeta$ varia tra le radici $n$-esime primitive dell'unità.
:::

Quindi $\Phi_1(x) = x - 1$, $\Phi_2(x) = x + 1$ e $\Phi_4(x) = x^2 + 1$. Per un primo $p$, $\Phi_p(x) = 1 + x + \cdots + x^{p - 1}$, il polinomio della @sec:rcp-gauss-sums. Ogni radice $n$-esima dell'unità è una radice $d$-esima primitiva dell'unità per esattamente un divisore $d$ di $n$, il suo ordine. Raggruppando le $n$ radici di $x^n - 1$ per ordine si ottiene
$$
x^n - 1 = \prod_{d \mid n} \Phi_d(x) ,
$$
la relazione che la @sec:arf-mobius ha usato per descrivere $\Phi_n$. Questa relazione mostra per induzione su $n$ che $\Phi_n$ ha coefficienti interi. Infatti $\Phi_n$ è $x^n - 1$ diviso per il prodotto dei $\Phi_d$ con $d \mid n$, $d < n$. Quel prodotto ha coefficienti interi e coefficiente direttore 1, e la divisione per un polinomio di questo tipo resta negli interi. La funzione Go divide in questo modo:

```go file=examples/T1/primes/primes.go region=cyclotomic
// Cyclotomic returns the coefficients c[0], ..., c[phi(n)] of Phi_n(x),
// lowest degree first. It divides x^n - 1 by Phi_d(x) for every proper
// divisor d of n. Each Phi_d is monic with integer coefficients, so the
// long division stays in the integers.
func Cyclotomic(n int) []int64 {
    num := make([]int64, n+1)
    num[0], num[n] = -1, 1
    for d := 1; d < n; d++ {
        if n%d == 0 {
            num = divide(num, Cyclotomic(d))
        }
    }
    return num
}

// divide returns a / b for a monic b that divides a exactly.
func divide(a, b []int64) []int64 {
    r := append([]int64(nil), a...)
    q := make([]int64, len(a)-len(b)+1)
    for i := len(q) - 1; i >= 0; i-- {
        c := r[i+len(b)-1]
        q[i] = c
        for j, bj := range b {
            r[i+j] -= c * bj
        }
    }
    return q
}
```

Per esempio $\Phi_{12}(x) = x^4 - x^2 + 1$. I coefficienti di $\Phi_n$ sono $0$ e $\pm 1$ per ogni $n < 105$, ma $\Phi_{105}$ ha il coefficiente $-2$ in $x^7$ e in $x^{41}$. Inoltre $\Phi_n(0) = 1$ per $n \geq 2$, poiché i termini noti in $x^n - 1 = \prod_{d \mid n} \Phi_d(x)$ moltiplicati danno $-1$, e $\Phi_1(0) = -1$.

## I divisori primi dei valori

I valori di $\Phi_n$ negli interi hanno fattori primi speciali.

::: proposition prop:cheb-cyclotomic-divisors (Divisori primi dei valori ciclotomici)
Siano $n \geq 1$ e $a$ interi, e sia $q$ un primo con $q \mid \Phi_n(a)$ e $q \nmid n$. Allora $a$ ha ordine $n$ modulo $q$, e $q \equiv 1 \pmod n$.
:::

::: proof
Tutti i polinomi in questa dimostrazione hanno coefficienti interi, letti modulo $q$. Poiché $\Phi_n(a)$ divide $a^n - 1$, si ha $a^n \equiv 1 \pmod q$ e $q \nmid a$. Sia $d$ l'ordine di $a$ modulo $q$ (@def:ord-order). Per la @prop:ord-divides, $d \mid n$.

Supponi $d < n$. Allora $q$ divide $a^d - 1 = \prod_{e \mid d} \Phi_e(a)$, quindi $q \mid \Phi_e(a)$ per qualche $e \mid d$. Ora $e$ e $n$ sono divisori distinti di $n$, quindi $\Phi_e(x)\Phi_n(x)$ divide $x^n - 1$. Tutti e due i fattori si annullano in $a$ modulo $q$, quindi ognuno ha il fattore $x - a$ modulo $q$, e
$$
x^n - 1 \equiv (x - a)^2 g(x) \pmod q
$$
per un polinomio $g$. Deriva: $n x^{n - 1} \equiv (x - a)\bigl(2g(x) + (x - a)g'(x)\bigr)$. In $x = a$ questo dà $n a^{n - 1} \equiv 0 \pmod q$. Ma $q \nmid n$ e $q \nmid a$, una contraddizione.

Quindi $d = n$. Per il piccolo teorema di Fermat $a^{q - 1} \equiv 1$, quindi $n \mid q - 1$.
:::

Per esempio $\Phi_{12}(2) = 13$ e $\Phi_{12}(10) = 9901$, e tutti e due sono primi e $\equiv 1 \pmod{12}$.

::: theorem thm:cheb-primes-one-mod-n (Primi congruenti a 1)
Per ogni $n \geq 1$ ci sono infiniti primi $p \equiv 1 \pmod n$.
:::

::: proof
Siano $p_1, \dots, p_r$ un elenco finito qualsiasi di primi $\equiv 1 \pmod n$, anche vuoto. Bisogna trovarne un altro. Sia $P = n p_1 \cdots p_r$. Per ogni intero $k$, $\Phi_n(kP) \equiv \Phi_n(0) = \pm 1 \pmod P$. Poiché $\Phi_n$ ha coefficiente direttore 1 e grado $\varphi(n) \geq 1$, $|\Phi_n(kP)| > 1$ per qualche $k$. Sia $q$ un fattore primo di $\Phi_n(kP)$. Allora $q \nmid P$, quindi $q \nmid n$ e $q$ non è nell'elenco. Per la @prop:cheb-cyclotomic-divisors, $q \equiv 1 \pmod n$.
:::

Con $n = 8 q_1 \cdots q_r$ questo dà i primi di cui aveva bisogno la @sec:qres-sums.

## Il teorema di Dirichlet

Per altre classi i metodi elementari danno solo casi speciali. Il teorema generale richiede analisi.

::: theorem thm:cheb-dirichlet (Teorema di Dirichlet)
Siano $n \geq 1$ e $a$ interi con $\gcd(a, n) = 1$. Allora ci sono infiniti primi $p \equiv a \pmod n$.
:::

Questo è il **teorema di Dirichlet** sui primi in progressioni, dimostrato nel 1837 con i caratteri del gruppo $(\mathbb{Z}/n\mathbb{Z})^\times$ e la serie $\sum \chi(m) m^{-s}$ [@dirichlet1837]. Qui non è dimostrato: la dimostrazione è in T3. De la Vallée Poussin dimostrò nel 1896 l'enunciato più forte che le $\varphi(n)$ classi si dividono i primi in parti uguali: il numero di primi $p \leq x$ con $p \equiv a \pmod n$, diviso per $\pi(x)$, tende a $1/\varphi(n)$ [@vallee1896]. La @fig:cheb-progressions mostra le quattro classi modulo 10 sotto 1000.

::: figure fig:cheb-progressions {fig=t1-cheb-progressions width=0.7}
I primi sotto 1000 nelle quattro classi $1$, $3$, $7$ e $9$ modulo 10. I conteggi sono 40, 42, 46 e 38, vicini alla loro media $41.5$ (tratteggiata). I primi 2 e 5 non appartengono a nessuna classe.
:::

Le classi 3 e 7, che non sono quadrati modulo 10, sono leggermente in vantaggio. Chebyshev notò nel 1853 che i primi $\equiv 3 \pmod 4$ sono in vantaggio allo stesso modo sui primi $\equiv 1 \pmod 4$ per la maggior parte degli $x$. Questa preferenza non contraddice il teorema, poiché il vantaggio è piccolo rispetto ai conteggi.

Una progressione in un altro senso è un elenco di primi con differenza costante, come $5, 11, 17, 23, 29$. Nel 2004 Green e Tao dimostrarono che i primi contengono questi elenchi di ogni lunghezza finita [@greentao2008].

::: check chk:cheb-progressions
1. Calcola $\Phi_3$, $\Phi_6$ e $\Phi_8$, e verifica che i loro gradi siano $\varphi(3)$, $\varphi(6)$ e $\varphi(8)$.
2. Scomponi $\Phi_6(2) = 3$ e $\Phi_6(5) = 21$. Quale fattore primo non è $\equiv 1 \pmod 6$, e perché questo è possibile?
3. Esegui la dimostrazione del @thm:cheb-primes-one-mod-n con $n = 4$ e l'elenco vuoto. Quale primo dà $k = 1$?
:::
