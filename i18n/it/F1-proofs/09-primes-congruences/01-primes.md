---
title: Numeri primi e lemma di Euclide
source: content/F1-proofs/09-primes-congruences/01-primes.md
source_hash: "2fbfd142"
translator: agent
reviewed_by: ""
---

Prendi 12 gettoni e disponili in un rettangolo. Puoi farlo in diversi modi: una riga di 12, due righe di 6 oppure tre righe di 4. Ora prendi 7 gettoni. L'unico rettangolo possibile è una riga di 7. Un numero come 7, che non permette di formare un rettangolo con due o più righe di due o più gettoni, è un numero primo.

## Numeri primi

::: definition def:prime (Numeri primi)
Un numero naturale $p$ è **primo** se $p \geq 2$ e gli unici divisori positivi di $p$ sono 1 e $p$. Un numero naturale $n \geq 2$ che non è primo è **composto**.
:::

Quindi $n \geq 2$ è composto esattamente quando $n = ab$ per numeri naturali $a$ e $b$ con $1 < a < n$ e $1 < b < n$. Se $n$ ha un divisore positivo $a$ diverso da 1 e da $n$, allora $n = ab$, e anche $b = n / a$ sta strettamente tra 1 e $n$.

::: example ex:pc-small-primes (Piccoli numeri primi)
- I numeri primi minori di 30 sono 2, 3, 5, 7, 11, 13, 17, 19, 23 e 29.
- 2 è l'unico numero primo pari: ogni numero pari $n > 2$ ha il divisore 2 con $1 < 2 < n$.
- $91 = 7 \cdot 13$ è composto, anche se a prima vista sembra primo.
- 1 non è né primo né composto. La definizione richiede $p \geq 2$.
:::

Come fai a verificare se un numero come 97 è primo? Potresti provare ogni divisore da 2 a 96. La proposizione seguente mostra che puoi fermarti molto prima.

::: proposition prop:pc-trial-division (Divisione per tentativi)
Se $n \geq 2$ è composto, allora $n$ ha un divisore primo $p$ con $p^2 \leq n$.
:::

::: proof
Scriviamo $n = ab$ con $1 < a \leq b < n$. Allora $a^2 \leq ab = n$. Il numero $a \geq 2$ ha un divisore primo $p$ (@ex:ind-prime-divisor), e $p \leq a$, quindi $p^2 \leq a^2 \leq n$. Poiché $p \mid a$ e $a \mid n$, si ha anche $p \mid n$.
:::

::: lean prop:pc-trial-division
:::

Per 97, i primi con $p^2 \leq 97$ sono 2, 3, 5 e 7, poiché $11^2 = 121$. Nessuno di essi divide 97, quindi 97 è primo. Per 91, il criterio trova $7 \mid 91$ alla quarta prova.

## Il crivello di Eratostene

Per elencare tutti i numeri primi fino a $n$, è più veloce cancellare i numeri composti che verificare ogni numero singolarmente. Questo è il **crivello di Eratostene**, che hai incontrato all'inizio del capitolo.

::: algorithm alg:sieve (Il crivello di Eratostene)
1. dato $n \geq 2$
2. scrivi i numeri $2, 3, \dots, n$, nessuno cancellato
3. per $p = 2, 3, \dots, n$
4. | se $p$ non è cancellato, allora $p$ è primo; cancella $p^2, p^2 + p, p^2 + 2p, \dots$ fino a $n$
5. restituisci i numeri non cancellati
:::

Perché si comincia a cancellare da $p^2$? Un multiplo più piccolo $kp$ con $2 \leq k < p$ ha un fattore primo minore di $p$, quindi un passo precedente lo ha già cancellato. Per lo stesso motivo, i passi con $p^2 > n$ non cancellano nulla. Per $n = 100$ il lavoro termina dopo $p = 7$, come mostra la @fig:sieve-100. L'algoritmo è corretto. Un numero viene cancellato solo quando è un multiplo $kp$ con $k \geq 2$, quindi è composto. Ogni numero composto $n$ viene cancellato nel passo del suo fattore primo minore. In Go:

```go file=examples/F1/sieve/sieve.go region=sieve
// Primes returns the primes p with 2 <= p <= n, in increasing order.
func Primes(n int) []int {
    crossed := make([]bool, n+1)
    var primes []int
    for p := 2; p <= n; p++ {
        if crossed[p] {
            continue
        }
        primes = append(primes, p)
        for m := p * p; m <= n; m += p {
            crossed[m] = true
        }
    }
    return primes
}
```

Lo stesso pacchetto scompone un numero con la divisione per tentativi:

```go file=examples/F1/sieve/sieve.go region=factor
// Factor returns the prime factors of n >= 2, in increasing order and with
// repeats: Factor(360) is [2 2 2 3 3 5]. It tries the divisors d with
// d*d <= n, since a number with no such divisor is prime.
func Factor(n int) []int {
    var fs []int
    for d := 2; d*d <= n; d++ {
        for n%d == 0 {
            fs = append(fs, d)
            n /= d
        }
    }
    if n > 1 {
        fs = append(fs, n)
    }
    return fs
}
```

## Il lemma di Euclide

Ecco la proprietà dei numeri primi su cui si fonda il resto del capitolo. Considera un numero che non è primo. Il numero 6 divide $4 \cdot 9 = 36$, ma 6 non divide né 4 né 9: il fattore 2 di 6 sta in 4, e il fattore 3 sta in 9. Un numero primo non si può spezzare così.

::: theorem thm:euclid-lemma (Lemma di Euclide)
Sia $p$ un numero primo e siano $a$ e $b$ interi. Se $p \mid ab$, allora $p \mid a$ oppure $p \mid b$.
:::

::: proof
Supponiamo che $p \mid ab$ e $p \nmid a$. Il numero $\gcd(p, a)$ è un divisore positivo di $p$, quindi è 1 oppure $p$. Non è $p$, perché $p \nmid a$. Quindi $\gcd(p, a) = 1$, e il @lem:div-coprime-divides dà $p \mid b$.
:::

Questo è il **lemma di Euclide**, la Proposizione 30 del Libro VII degli *Elementi*. La dimostrazione è breve perché l'identità di Bézout ha già fatto il lavoro nel Capitolo 8. Un esempio: $7 \mid 8 \cdot 35$, e 7 divide 35. Il lemma afferma che uno dei due fattori deve essere un multiplo di 7, ed effettivamente lo è.

Il lemma di Euclide caratterizza i numeri primi: un numero $n \geq 2$ che non è primo non lo soddisfa. Scrivi $n = ab$ con $1 < a, b < n$. Allora $n \mid ab$, ma $n \nmid a$ e $n \nmid b$, poiché $0 < a, b < n$. Questo è l'esempio di 6, 4 e 9 in generale.

Il lemma si estende a prodotti con più di due fattori.

::: corollary cor:pc-euclid-many (Numeri primi e prodotti lunghi)
Sia $p$ un numero primo. Se $p \mid a_1 a_2 \cdots a_k$, allora $p \mid a_i$ per un certo $i$. In particolare, se $p$ divide un prodotto di numeri primi $q_1 q_2 \cdots q_k$, allora $p = q_i$ per un certo $i$.
:::

::: proof
Per induzione su $k$. Per $k = 1$ non c'è nulla da dimostrare. Sia $k \geq 1$ e supponiamo che $p \mid (a_1 \cdots a_k) a_{k+1}$. Per il @thm:euclid-lemma, $p \mid a_1 \cdots a_k$ oppure $p \mid a_{k+1}$. Nel primo caso l'ipotesi induttiva fornisce un $i \leq k$ con $p \mid a_i$. Per la seconda parte, $p \mid q_i$ con $q_i$ primo, e $p \geq 2$, quindi $p = q_i$.
:::

::: pitfall pit:pc-one-not-prime
Attenzione: non contare 1 come numero primo. Non è una scelta arbitraria. Se 1 fosse primo, allora $6 = 2 \cdot 3 = 1 \cdot 2 \cdot 3 = 1 \cdot 1 \cdot 2 \cdot 3$ sarebbe tre scomposizioni prime diverse, e l'unicità della @sec:unique-factorization non varrebbe più. Nota inoltre che i numeri primi in questo libro sono positivi. Il numero $-7$ ha la proprietà del lemma di Euclide, ma noi lo chiamiamo l'opposto di un numero primo.
:::

::: check chk:pc-primes
1. Quali tra 51, 53, 57 e 59 sono primi?
2. Quali numeri primi devi provare per dimostrare che 199 è primo?
3. Trova interi $a$ e $b$ tali che $10 \mid ab$, $10 \nmid a$ e $10 \nmid b$. Perché ciò non contraddice il @thm:euclid-lemma?
4. Sia $p$ primo. Dimostra che se $p \mid a^2$, allora $p \mid a$.
:::
