---
title: La formula di Legendre
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/02-cheb-legendre-formula.md
source_hash: "f654f27b"
translator: agent
reviewed_by: ""
---

Le stime di questo capitolo vengono dalle scomposizioni in fattori primi di $n!$ e dei coefficienti binomiali. Serve un nome per l'esponente di un primo.

::: definition def:cheb-valuation (La valutazione $p$-adica)
Sia $p$ un primo e $n$ un intero non nullo. La **valutazione $p$-adica** $v_p(n)$ è il più grande intero $k \geq 0$ tale che $p^k \mid n$.
:::

Quindi $v_2(24) = 3$ e $v_3(24) = 1$, e $v_p(n) = 0$ quando $p \nmid n$. Per il teorema fondamentale dell'aritmetica (@thm:fundamental-theorem-arithmetic), $n = \pm \prod_p p^{v_p(n)}$, e $v_p(mn) = v_p(m) + v_p(n)$. Inoltre $m \mid n$ se e solo se $v_p(m) \leq v_p(n)$ per ogni primo $p$.

## L'esponente di un primo in un fattoriale

Quanti fattori 2 contiene $30!$? Tra i numeri fino a 30 ci sono 15 multipli di 2, e ognuno ne dà uno. Di questi, 7 sono multipli di 4 e danno un secondo fattore, 3 sono multipli di 8 e danno un terzo, e 1 è multiplo di 16 e dà un quarto. Quindi $v_2(30!) = 15 + 7 + 3 + 1 = 26$. La @fig:cheb-legendre-formula mostra il conteggio.

::: figure fig:cheb-legendre-formula {fig=t1-cheb-legendre-formula width=0.85}
Ogni numero $m \leq 30$ porta una pila di $v_2(m)$ quadratini. Le righe contengono $15$, $7$, $3$ e $1$ quadratini, cioè quanti sono i multipli di $2$, $4$, $8$ e $16$, quindi $v_2(30!) = 26$.
:::

Per un primo $p$ e un intero $n \geq 0$, sia $s_p(n)$ la somma delle cifre di $n$ in base $p$ (@prop:base-representation-unique). Per esempio $30 = 11110_2$, quindi $s_2(30) = 4$.

::: theorem thm:cheb-legendre-formula (La formula di Legendre)
Sia $p$ un primo e $n \geq 1$. Allora
$$
v_p(n!) = \sum_{k \geq 1} \left\lfloor \frac{n}{p^k} \right\rfloor = \frac{n - s_p(n)}{p - 1} .
$$
:::

::: proof
Conta le coppie $(m, k)$ con $1 \leq m \leq n$, $k \geq 1$ e $p^k \mid m$. Per $m$ fissato ce ne sono $v_p(m)$, quindi il numero di coppie è $\sum_{m \leq n} v_p(m) = v_p(n!)$. Per $k$ fissato ce ne sono $\lfloor n/p^k \rfloor$, una per ogni multiplo di $p^k$ fino a $n$. Questo dimostra la prima uguaglianza. La somma è finita, poiché i suoi termini si annullano per $p^k > n$.

Per la seconda, scrivi $n = \sum_{i=0}^{r} a_i p^i$ con cifre $0 \leq a_i < p$. Allora $\lfloor n/p^k \rfloor = \sum_{i \geq k} a_i p^{i - k}$, poiché le cifre prima della posizione $k$ danno in tutto meno di $p^k$. Sommando per $k \geq 1$,
$$
\sum_{k \geq 1} \left\lfloor \frac{n}{p^k} \right\rfloor = \sum_{i=1}^{r} a_i (p^{i-1} + \cdots + p + 1) = \sum_{i=0}^{r} a_i \frac{p^i - 1}{p - 1} = \frac{n - s_p(n)}{p - 1} .
$$
:::

Il teorema è la **formula di Legendre**, dalla seconda edizione del suo Essai [@legendre1808]. Verifica: $(30 - 4)/(2 - 1) = 26$. Un numero termina con tanti zeri quanti sono il minore tra $v_2$ e $v_5$. Poiché $v_5(100!) = 20 + 4 = 24$, il numero $100!$ termina con 24 zeri. La seconda forma dà la stima $v_p(n!) < n/(p - 1)$. La funzione Go calcola la seconda forma:

```go file=examples/T1/primes/primes.go region=legendre
// FactorialExponent returns v_p(n!), the exponent of the prime p in n!, by
// Legendre's formula in the form (n - s_p(n)) / (p - 1), where s_p(n) is the
// sum of the digits of n in base p.
func FactorialExponent(n, p int) int {
    s := 0
    for m := n; m > 0; m /= p {
        s += m % p
    }
    return (n - s) / (p - 1)
}
```

## Il teorema di Kummer

L'esponente di $p$ in un coefficiente binomiale si ottiene per differenza. Poiché $\binom{m + n}{m} = (m + n)!/(m!\, n!)$, la formula di Legendre dà
$$
v_p \binom{m + n}{m} = \frac{s_p(m) + s_p(n) - s_p(m + n)}{p - 1} .
$$
Somma $m$ e $n$ in base $p$ in colonna, come hai imparato a scuola. Se in una posizione la somma delle cifre è almeno $p$, scrivi quella somma meno $p$ e riporti 1 nella posizione successiva. Quindi ogni riporto abbassa la somma totale delle cifre di $p - 1$. Questo dimostra l'enunciato successivo.

::: proposition prop:cheb-kummer (Il teorema di Kummer)
Sia $p$ un primo e $m, n \geq 0$. Allora $v_p \binom{m + n}{m}$ è il numero di riporti nell'addizione di $m$ e $n$ in base $p$.
:::

Questo è il **teorema di Kummer**, dal suo articolo del 1852 sulle leggi di reciprocità [@kummer1852]. Per esempio $\binom{30}{10}$: in base 2, $10 = 01010_2$ e $20 = 10100_2$ si sommano senza riporti, quindi $\binom{30}{10}$ è dispari. D'altra parte $10 + 10 = 20$ in base 3 è $101_3 + 101_3 = 202_3$, senza riporti, quindi $3 \nmid \binom{20}{10}$.

Un coefficiente binomiale $\binom{n}{k}$ è dispari quando $k$ e $n - k$ si sommano senza riporti in base 2. Questo accade quando ogni cifra binaria 1 di $k$ si trova dove $n$ ha un 1. La @fig:cheb-kummer mostra il risultato: il triangolo di Pascal modulo 2 è un triangolo di triangoli.

::: figure fig:cheb-kummer {fig=t1-cheb-kummer width=0.7}
Le righe $n = 0, \dots, 31$ del triangolo di Pascal, con gli elementi dispari colorati. Per il teorema di Kummer, $\binom{n}{k}$ è dispari esattamente quando le cifre binarie di $k$ sono tra quelle di $n$.
:::

::: check chk:cheb-legendre-formula
1. Calcola $v_3(100!)$ con tutte e due le forme della formula di Legendre.
2. Con quanti zeri termina $1000!$?
3. Usa il teorema di Kummer per trovare $v_2\binom{32}{16}$ e $v_3\binom{18}{9}$.
:::
