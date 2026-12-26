---
title: Polinomi irriducibili
source: content/A5-galois-theory/05-finite-fields/06-ffld-irreducible.md
source_hash: "6f8b01c5"
translator: agent
reviewed_by: ""
---

A4 ha dimostrato che $x^{p^n} - x$ è il prodotto dei polinomi irriducibili monici su $\mathbb{F}_p$ il cui grado divide $n$ (@prop:irrt-frobenius-product), e li ha contati. Ora che abbiamo il campo $\mathbb{F}_{p^n}$, per la formula del prodotto bastano poche righe. La stessa idea fornisce un criterio rapido di irriducibilità.

## I fattori di $x^{p^n} - x$

::: theorem thm:ffld-factor-xq (Scomposizione di $x^{p^n} - x$)
Sia $p$ un primo e $n \geq 1$. In $\mathbb{F}_p[x]$,
$$ x^{p^n} - x = \prod g , $$
dove $g$ varia tra i polinomi irriducibili monici su $\mathbb{F}_p$ il cui grado divide $n$, ciascuno preso una volta.
:::

::: proof
Per la @prop:ffld-roots-xq, $x^{p^n} - x$ è il prodotto dei $x - a$ al variare di $a \in \mathbb{F}_{p^n}$. Raggruppiamo i fattori secondo il polinomio minimo di $a$ su $\mathbb{F}_p$. Per la @prop:ffld-conjugates il prodotto di ogni gruppo è un polinomio monico irriducibile $g$ il cui grado divide $n$, e i gruppi sono disgiunti. Quindi $x^{p^n} - x$ è un prodotto di tali $g$ distinti.

Viceversa, sia $g$ monico irriducibile di grado $d$ che divide $n$. Allora $\mathbb{F}_p[x]/(g)$ è un campo con $p^d$ elementi. La classe di $x$ vi soddisfa $x^{p^d} = x$, quindi $g$ divide $x^{p^d} - x$. Inoltre $x^{p^d} - x$ divide $x^{p^n} - x$, come nella dimostrazione del @thm:ffld-subfields. Quindi $g$ compare nel prodotto.
:::

::: lean thm:ffld-factor-xq
:::

Confrontando i gradi si ottiene la formula di Gauss $\sum_{d \mid n} d\,N_p(d) = p^n$ del @thm:irrt-count, dove $N_p(d)$ è il numero dei polinomi irriducibili monici di grado $d$. L'inversione di Möbius la risolve:
$$ N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d)\, p^{n/d} . $$
Qui $\mu$ è la funzione di Möbius: $\mu(d) = 0$ quando $d$ ha un fattore quadrato diverso da 1, e $\mu(d) = (-1)^k$ quando $d$ è un prodotto di $k$ primi distinti. Per $p = 2$ e $n = 10$ i divisori con $\mu(d) \neq 0$ sono 1, 2, 5 e 10, quindi $N_2(10) = (2^{10} - 2^5 - 2^2 + 2)/10 = 99$. Per $p = 3$ e $n = 5$, $N_3(5) = (3^5 - 3)/5 = 48$. Il termine direttore $p^n/n$ domina, e la @fig:ffld-irreducible-count mostra quanto rapidamente gli altri termini svaniscono.

::: figure fig:ffld-irreducible-count {fig=a5-ffld-irreducible-count width=0.95}
Il numero $N_2(n)$ dei polinomi irriducibili monici di grado $n$ su $\mathbb{F}_2$, per $n = 1, \dots, 20$. A sinistra: $\log_2 N_2(n)$ come punti, rispetto alla curva $\log_2(2^n/n)$. A destra: il rapporto $nN_2(n)/2^n$, che vale $1/2$ per $n = 2$ e tende a 1. Per esempio $N_2(10) = 99$ e $N_2(20) = 52377$.
:::

Circa un polinomio monico di grado $n$ su $n$ è irriducibile. Quindi una ricerca casuale di un polinomio irriducibile di grado $n$ richiede circa $n$ tentativi, a patto di avere un criterio rapido per ogni tentativo.

## Su un campo più grande

Il teorema vale con qualsiasi campo finito al posto di $\mathbb{F}_p$, con la stessa dimostrazione. Su $\mathbb{F}_{p^m}$, il polinomio $x^{p^{mk}} - x$ è il prodotto dei polinomi irriducibili monici su $\mathbb{F}_{p^m}$ il cui grado divide $k$.

::: example ex:ffld-x16-over-f4 (I fattori di $x^{16} - x$ sul campo con quattro elementi)
Su $\mathbb{F}_2$, $x^{16} - x$ ha i sei fattori della @fig:ffld-xq-factor. Su $\mathbb{F}_4$ è il prodotto dei polinomi irriducibili monici di grado 1 e 2 su $\mathbb{F}_4$. Ce ne sono 4 di grado 1 e $(16 - 4)/2 = 6$ di grado 2, con $4 + 12 = 16$. Ogni fattore di quarto grado su $\mathbb{F}_2$ si scompone in due polinomi di secondo grado su $\mathbb{F}_4$. Per esempio $x^4 + x + 1 = (x^2 + x + \alpha)(x^2 + x + \alpha + 1)$, dove $\alpha^2 = \alpha + 1$ in $\mathbb{F}_4$.
:::

## Il criterio di Rabin

Un polinomio $f$ di grado $n$ è irriducibile esattamente quando non ha fattori di grado compreso tra 1 e $n/2$. Provare a dividere per tutti questi fattori richiede tempo esponenziale. Il teorema offre un metodo migliore: i fattori di $f$ di grado che divide $k$ sono i fattori di $\gcd(f, x^{p^k} - x)$. Inoltre calcolare $x^{p^k}$ modulo $f$ costa $k$ elevamenti alla potenza $p$, ciascuno con poche moltiplicazioni modulo $f$.

::: proposition prop:ffld-rabin (Criterio di Rabin)
Sia $f \in \mathbb{F}_p[x]$ monico di grado $n \geq 1$. Allora $f$ è irriducibile esattamente quando

1. $f$ divide $x^{p^n} - x$, e
2. $\gcd(f, x^{p^{n/\ell}} - x) = 1$ per ogni primo $\ell$ che divide $n$.
:::

::: proof
Sia $f$ irriducibile. La condizione 1 vale per il @thm:ffld-factor-xq. Per la condizione 2, il massimo comune divisore divide $f$, quindi è 1 oppure $f$. Se fosse $f$, allora $f$ dividerebbe $x^{p^{n/\ell}} - x$, e per il teorema $n$ dividerebbe $n/\ell$. Questo è impossibile.

Viceversa, supponiamo valide le condizioni 1 e 2. Per la condizione 1 e per il teorema, $f$ è un prodotto di polinomi irriducibili distinti i cui gradi dividono $n$. Se uno di essi, $g$, avesse grado $d < n$, allora $n/d > 1$ avrebbe un fattore primo $\ell$, e $d$ dividerebbe $n/\ell$. Quindi $g$ dividerebbe sia $x^{p^{n/\ell}} - x$ sia $f$, contro la condizione 2. Dunque ogni fattore ha grado $n$ e $f$ è irriducibile.
:::

::: lean prop:ffld-rabin
:::

::: algorithm alg:ffld-rabin (Criterio di irriducibilità di Rabin)
1. $h \gets x^{p^n} \bmod f$, con $n$ elevamenti alla potenza $p$ modulo $f$
2. se $h \neq x$: restituisci riducibile
3. per ogni primo $\ell$ che divide $n$:
4. | $h \gets x^{p^{n/\ell}} \bmod f$
5. | se $\gcd(f, h - x) \neq 1$: restituisci riducibile
6. restituisci irriducibile
:::

```go file=examples/A5/gf/gf.go region=rabin
if !frobPow(f, n).Sub(x).Mod(f).IsZero() {
    return false // f does not divide x^(p^n) - x
}
for _, l := range PrimeFactors(n) {
    h := frobPow(f, n/l).Sub(x) // x^(p^(n/l)) - x, modulo f
    if fpoly.GCD(f, h).Deg() > 0 {
        return false // f has a factor of degree dividing n/l
    }
}
return true
```

Entrambe le condizioni sono necessarie. Il polinomio $x^4 + x = x(x + 1)(x^2 + x + 1)$ su $\mathbb{F}_2$ divide $x^{16} - x$, quindi supera la condizione 1, ma $\gcd(x^4 + x, x^4 - x) = x^4 + x$. Il polinomio $x^4 + 1 = (x + 1)^4$ non soddisfa la condizione 1: modulo $f$ si ha $x^4 = 1$, quindi $x^{16} = 1 \neq x$.

::: example ex:ffld-rabin-quartic (Il criterio di Rabin su un polinomio di quarto grado)
Sia $f = x^4 + x^3 + x^2 + x + 1$ su $\mathbb{F}_2$, quindi $n = 4$ e l'unico primo è $\ell = 2$. Poiché $x^5 = 1$ modulo $f$, si ha $x^{16} = x$, e la condizione 1 vale. Inoltre $x^4 = x^3 + x^2 + x + 1$ modulo $f$, quindi $h - x = x^3 + x^2 + 1$. L'algoritmo di Euclide dà resti $x^2 + 1$, poi $x$, poi $1$, quindi il massimo comune divisore è 1. Dunque $f$ è irriducibile.
:::

Il pacchetto `gf` applica il criterio a ogni polinomio monico di grado al più 8 su $\mathbb{F}_2$ e lo confronta con quello di A4. Trova i 99 polinomi irriducibili di grado 10 su $\mathbb{F}_2$ e i 48 di grado 5 su $\mathbb{F}_3$.

::: check chk:ffld-irreducible
1. Calcola $N_2(6)$ e $N_3(4)$ con la formula di Möbius.
2. Quali fattori di $x^{64} - x$ su $\mathbb{F}_2$ hanno grado 3? Quanti fattori ci sono di ogni grado?
3. Perché al criterio di Rabin bastano i primi $\ell$ che dividono $n$, e non serve ogni divisore proprio di $n$?
:::
