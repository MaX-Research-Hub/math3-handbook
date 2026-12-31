---
title: La funzione phi di Eulero
source: content/D1-discrete-mathematics/05-inclusion-exclusion/05-euler-totient.md
source_hash: "826e0999"
translator: agent
reviewed_by: ""
---

Quali tra le frazioni $m/12$ con $1 \le m \le 12$ sono già ridotte ai minimi termini? Quelle con $\gcd(m, 12) = 1$: i numeratori 1, 5, 7 e 11. Il numero di tali $m$ è una funzione fondamentale della teoria dei numeri, e il principio di inclusione-esclusione fornisce una formula per essa.

## La funzione

F1, Capitolo 9, definisce [[euler-phi|la funzione phi di Eulero]] (@def:euler-phi): per un intero $n \ge 1$, $\varphi(n)$ è il numero di interi $m$ con $1 \le m \le n$ e $\gcd(m, n) = 1$. Si chiama anche funzione totiente di Eulero. Quindi $\varphi(n)$ conta i numeri in $[n]$ che sono [[coprime|coprimi]] con $n$. Vale $\varphi(1) = 1$, e $\varphi(p) = p - 1$ per un [[prime|primo]] $p$. I primi valori sono riportati di seguito.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\varphi(n)$ | 1 | 1 | 2 | 2 | 4 | 2 | 6 | 4 | 6 | 4 | 10 | 4 |

F1, Capitolo 9, calcola $\varphi$ con il teorema cinese dei resti: $\varphi(mn) = \varphi(m) \varphi(n)$ quando $\gcd(m, n) = 1$ (@prop:pc-phi-multiplicative). Il principio di inclusione-esclusione fornisce una formula direttamente dai primi di $n$.

## La formula del prodotto

Serve un fatto: se $d \ge 2$, allora qualche primo divide $d$. Infatti il più piccolo divisore $q \ge 2$ di $d$ è un primo, poiché un divisore di $q$ compreso tra 2 e $q - 1$ sarebbe un divisore più piccolo di $d$.

::: theorem thm:totient-formula (La formula del prodotto)
Sia $n \ge 1$, e siano $p_1, \dots, p_r$ i primi distinti che dividono $n$. Allora
$$ \varphi(n) = n \prod_{i=1}^{r} \left( 1 - \frac{1}{p_i} \right) . $$ {#eq:ie-totient}
:::

::: proof
Sia $U = [n]$, e sia $A_i$ l'insieme dei multipli di $p_i$ in $[n]$. Prima di tutto, $m \in [n]$ è coprimo con $n$ esattamente quando non appartiene a nessuno degli $A_i$. Se $p_i \mid m$, allora $p_i$ è un divisore comune di $m$ e $n$ maggiore di 1, quindi $\gcd(m, n) \ne 1$. Se $\gcd(m, n) = d \ge 2$, qualche primo $p$ divide $d$, quindi $p$ divide $n$ ed è uno dei $p_i$, e divide $m$.

Poi, per $J \subseteq [r]$ sia $d_J = \prod_{i \in J} p_i$, con $d_\varnothing = 1$. Un intero divisibile per ogni $p_i$ con $i \in J$ è divisibile per $d_J$, applicando più volte il @cor:div-coprime-product, poiché primi distinti sono coprimi. Quindi $A_J$ è l'insieme dei multipli di $d_J$ in $[n]$. Poiché $d_J$ divide $n$, ce ne sono esattamente $n / d_J$. Per il @thm:inclusion-exclusion,
$$ \varphi(n) = \sum_{J \subseteq [r]} (-1)^{\lvert J \rvert} \frac{n}{d_J} = n \sum_{J \subseteq [r]} \prod_{i \in J} \left( -\frac{1}{p_i} \right) = n \prod_{i=1}^{r} \left( 1 - \frac{1}{p_i} \right) . $$
L'ultimo passo sviluppa il prodotto: ogni termine dello sviluppo sceglie, da ciascun fattore $1 - 1/p_i$, o l'1 oppure $-1/p_i$, e l'insieme $J$ registra i fattori in cui si sceglie $-1/p_i$.
:::

::: lean thm:totient-formula
:::

Per $n = 30 = 2 \cdot 3 \cdot 5$ la formula dà $\varphi(30) = 30 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 8$. La @fig:ie-totient-sieve mostra lo stesso conteggio come un crivello: cancella i multipli di ogni fattore primo e conta ciò che resta.

::: figure fig:ie-totient-sieve {fig=d1-totient-sieve width=0.85}
I numeri da 1 a 30 con i multipli di 2, 3 e 5 cancellati, ogni primo con il proprio tratto. Gli otto numeri rimasti, ombreggiati, sono i numeri coprimi con 30, quindi $\varphi(30) = 8$. Un numero con due o tre tratti è cancellato più di una volta: ecco perché serve il principio di inclusione-esclusione per contare i numeri cancellati.
:::

::: example ex:ie-totient-values (Potenze di primi e altri casi)
Se $n = p^a$ con $p$ primo e $a \ge 1$, l'unico fattore primo è $p$, e $\varphi(p^a) = p^a (1 - 1/p) = p^a - p^{a-1}$, come dà il conteggio diretto di F1, Capitolo 9. Quindi $\varphi(8) = 4$ e $\varphi(81) = 54$. Per $n = 100 = 2^2 \cdot 5^2$, $\varphi(100) = 100 \cdot \frac12 \cdot \frac45 = 40$.
:::

La formula dipende solo dall'insieme dei fattori primi e da $n$, non dagli esponenti. Fornisce una seconda dimostrazione della @prop:pc-phi-multiplicative: quando $\gcd(m, n) = 1$, i primi di $mn$ sono quelli di $m$ insieme a quelli di $n$, senza primi in comune. L'@exr:ie-totient-product chiede i dettagli.

## Crivelli

Il crivello di Eratostene di F1, Capitolo 9 (@alg:sieve) elenca i primi fino a $n$: si tiene ogni numero non ancora cancellato e si cancellano i suoi multipli maggiori. La stessa idea calcola $\varphi(m)$ per tutti gli $m \le n$ in una volta, senza fattorizzare ciascun $m$. Si parte da $\varphi(m) = m$ e si moltiplica per $1 - 1/p$ una volta per ogni primo $p$ che divide $m$.

::: algorithm alg:totient-sieve (Il crivello per $\varphi$)
In ingresso: un intero $n \ge 1$. In uscita: $\varphi(m)$ per $1 \le m \le n$.

1. Per ogni $m \le n$ poni $t(m) = m$.
2. Per $p = 2, 3, \dots, n$: se $t(p) = p$, allora per ogni multiplo $m$ di $p$ con $m \le n$, sostituisci $t(m)$ con $t(m) - t(m)/p$.
3. Restituisci $t$.
:::

::: lean alg:totient-sieve
:::

Perché è corretto? Subito prima di trattare $p$, si ha $t(m) = m \prod (1 - 1/q)$ sui primi $q < p$ che dividono $m$, quindi $t(p) = p$ esattamente quando nessun primo minore di $p$ divide $p$, cioè quando $p$ è primo. Quando un primo $p$ divide $m$, il numero $t(m)$ è ancora divisibile per $p$: è uguale a $(m / \prod q) \prod (q - 1)$, e $p$ divide $m / \prod q$. Quindi $t(m) - t(m)/p = t(m) (1 - 1/p)$ è un intero, e i passaggi restano esatti. Alla fine ogni fattore primo di $m$ è stato usato una volta, e $t(m) = \varphi(m)$ per l'@eq:ie-totient.

```go file=examples/D1/sieve/sieve.go region=totient
phi := make([]int, n+1)
for m := range phi {
    phi[m] = m
}
for p := 2; p <= n; p++ {
    if phi[p] != p {
        continue // p is not prime: a prime below p has already changed phi[p]
    }
    for m := p; m <= n; m += p {
        phi[m] -= phi[m] / p // multiply phi[m] by (1 - 1/p), exactly
    }
}
return phi
```

I test verificano il crivello confrontandolo con un conteggio degli $m$ con $\gcd(m, n) = 1$ per ogni $n \le 2000$. L'esempio del pacchetto stampa i valori per $n \le 12$, come nella tabella qui sopra:

```text
[1 1 2 2 4 2 6 4 6 4 10 4]
```

::: check chk:ie-totient
1. Calcola $\varphi(36)$, $\varphi(49)$ e $\varphi(210)$.
2. Dimostra che $\varphi(n) \le n - 2$ quando $n \ge 3$ non è primo.
3. Quante tra le frazioni $m/60$ con $1 \le m \le 60$ sono ridotte ai minimi termini?
:::
