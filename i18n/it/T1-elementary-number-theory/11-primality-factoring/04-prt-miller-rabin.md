---
title: Il test di Miller-Rabin
source: content/T1-elementary-number-theory/11-primality-factoring/04-prt-miller-rabin.md
source_hash: "376b3511"
translator: agent
reviewed_by: ""
---

Modulo un primo $p$, le uniche radici quadrate di 1 sono $\pm 1$, poiché $p \mid (x - 1)(x + 1)$ impone $p \mid x - 1$ oppure $p \mid x + 1$. Il test di Miller-Rabin cerca un'altra radice quadrata di 1 tra le potenze che il test di Fermat calcola comunque.

Sia $n$ dispari e scrivi $n - 1 = 2^s d$ con $d$ dispari. Per una base $a$, ogni termine della catena
$$
a^d, \ a^{2d}, \ a^{4d}, \ \dots, \ a^{2^s d} = a^{n-1} \pmod n
$$
è il quadrato del termine precedente. Se $n$ è primo, la catena termina in 1 per il teorema di Fermat, e si ha $a^d \equiv 1$ oppure il termine che precede il primo 1 è $-1$ (@exr:prt-chain-prime).

::: definition def:prt-strong-pseudoprime (Pseudoprimo forte)
Sia $n$ dispari e composto, con $n - 1 = 2^s d$ e $d$ dispari, e sia $1 \leq a \leq n - 1$. Allora $n$ è uno **pseudoprimo forte** rispetto alla base $a$, e $a$ è un bugiardo forte per $n$, se $a^d \equiv 1 \pmod n$ oppure $a^{2^r d} \equiv -1 \pmod n$ per qualche $r$ con $0 \leq r < s$.
:::

Il **test di Miller-Rabin** verifica questa condizione per basi casuali.

::: algorithm alg:prt-miller-rabin (Il test di Miller-Rabin)
1. dati $n \geq 5$ dispari e un numero $t$ di giri
2. scrivi $n - 1 = 2^s d$ con $d$ dispari
3. ripeti $t$ volte
4. | scegli un $a$ casuale con $2 \leq a \leq n - 2$ e poni $x = a^d \bmod n$
5. | se $x = 1$ oppure $x = n - 1$, passa al giro successivo
6. | ripeti $s - 1$ volte: sostituisci $x$ con $x^2 \bmod n$ e se $x = n - 1$, passa al giro successivo
7. | restituisci "composto"
8. restituisci "probabilmente primo"
:::

Quando il test risponde "composto", la catena ha raggiunto 1 senza passare per $-1$, oppure non ha mai raggiunto 1. Nel primo caso è stato trovato un $x$ con $x^2 \equiv 1$ e $x \not\equiv \pm 1$, quindi $\gcd(x - 1, n)$ è un fattore proprio di $n$, come per 561 nella @fig:prt-opening. La versione Go che segue usa basi fisse, spiegate alla fine della sezione.

```go file=examples/T1/primality/primality.go region=miller-rabin
// Strong reports whether the odd n >= 3 passes the Miller-Rabin test to the
// base a, with 1 <= a < n. Write n - 1 = 2^s d with d odd. Then n passes
// when a^d ≡ 1 or a^(2^r d) ≡ -1 (mod n) for some r < s.
func Strong(n, a uint64) bool {
    d, s := n-1, 0
    for d%2 == 0 {
        d /= 2
        s++
    }
    x := modarith.PowMod(a, d, n)
    if x == 1 || x == n-1 {
        return true
    }
    for r := 1; r < s; r++ {
        x = modarith.MulMod(x, x, n)
        if x == n-1 {
            return true
        }
        if x == 1 {
            return false // a square root of 1 that is not ±1
        }
    }
    return false
}

// bases are the first twelve primes. No composite n < 3.18 × 10^23 passes
// the test to all twelve, so they decide every n < 2^64.
var bases = []uint64{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}

// IsPrime reports whether n is prime, for every n < 2^64.
func IsPrime(n uint64) bool {
    if n < 2 {
        return false
    }
    for _, p := range bases {
        if n%p == 0 {
            return n == p
        }
    }
    for _, a := range bases {
        if !Strong(n, a) {
            return false
        }
    }
    return true
}
```

Il più piccolo pseudoprimo forte rispetto alla base 2 è $2047 = 23 \cdot 89$. Qui $2046 = 2 \cdot 1023$ e $2^{11} = 2048 \equiv 1$, quindi $2^{1023} = (2^{11})^{93} \equiv 1 \pmod{2047}$. La base 3 lo smaschera.

## Quante volte il test sbaglia

Il ragionamento della @sec:prt-fermat dà una stima dei bugiardi quando si sa che un elemento invertibile non è un bugiardo. Per i bugiardi forti, un elemento di questo tipo esiste sempre.

::: lemma lem:prt-half (Metà delle basi smaschera un numero composto)
Sia $n$ dispari e composto. Allora al più $\varphi(n)/2$ degli elementi invertibili modulo $n$ sono bugiardi forti. Se $n = p^e$ con $e \geq 2$, allora lo sono al più $p - 1$, e $p - 1 \leq (n - 1)/4$.
:::

::: proof
Sia $n = p^e$ con $e \geq 2$. Un bugiardo forte $a$ soddisfa $a^{n-1} \equiv 1$. Scrivi $a \equiv g^i$ per una radice primitiva $g$ modulo $p^e$ (@thm:ord-which-n), il cui ordine è $\varphi = p^{e-1}(p - 1)$. Allora $a^{n-1} \equiv 1$ esattamente quando $\varphi \mid i(n - 1)$, e questo accade per $\gcd(n - 1, \varphi)$ valori di $i$ con $0 \leq i < \varphi$. Poiché $p \nmid n - 1$, questo è $\gcd(n - 1, p - 1) \leq p - 1$. Inoltre $4(p - 1) \leq (p - 1)(p + 1) \leq n - 1$.

Altrimenti $n = n_1 n_2$ con $n_1, n_2 \geq 3$ coprimi. Poiché $(-1)^d = -1$, qualche elemento invertibile $b$ soddisfa $b^{2^j d} \equiv -1$ per un certo $j < s$; scegli $j$ il più grande possibile e poni $m = 2^j d$. Ogni bugiardo forte $a$ ha $a^m \equiv \pm 1$: o $a^d \equiv 1$, oppure $a^{2^r d} \equiv -1$ con $r \leq j$, e allora $a^m$ è una potenza di $-1$. Per il @thm:zn-crt-map esiste $c$ tale che $c \equiv b \pmod{n_1}$ e $c \equiv 1 \pmod{n_2}$. Allora $c^m \equiv -1 \pmod{n_1}$ e $c^m \equiv 1 \pmod{n_2}$, quindi $c^m \not\equiv \pm 1 \pmod n$. Se $a^m \equiv \pm 1$, allora $(ac)^m \equiv \pm c^m \not\equiv \pm 1$. Quindi $a \mapsto ac$ manda gli elementi invertibili con $a^m \equiv \pm 1$ in elementi invertibili tutti diversi e senza questa proprietà, e quindi al massimo la metà degli elementi invertibili la possiede.
:::

In realtà si può dire di più. Rabin e Monier dimostrarono nel 1980, in modo indipendente, che i bugiardi forti sono al più un quarto [@rabin1980; @monier1980]. La dimostrazione conta le soluzioni di $x^{2^r d} \equiv -1$ modulo ogni potenza di primo di $n$ con radici primitive, ed è in [@crandall2005].

::: theorem thm:prt-miller-rabin (Rabin e Monier)
Un $n$ composto dispari ha al più $(n - 1)/4$ bugiardi forti.
:::

L'uguaglianza vale per $n = 9$, i cui bugiardi forti sono 1 e 8. La @fig:prt-liars mostra che la maggior parte dei numeri composti ne ha molti meno. Quindi $t$ giri dell'@alg:prt-miller-rabin rispondono "probabilmente primo" per un composto $n$ con probabilità al più $4^{-t}$. Il numero di Carmichael 561 ha 10 bugiardi forti, contro 80 bugiardi di Eulero e 320 bugiardi di Fermat.

::: figure fig:prt-liars {fig=t1-prt-liars width=0.85}
La quota di bugiardi forti tra le basi $1 \leq a \leq n - 1$, per i composti dispari $n < 2000$. Nessuna quota supera $1/4$, che $n = 9$ raggiunge. La successiva più grande è $5/21$, per $1891 = 31 \cdot 61$. Tre quarti dei numeri hanno una quota inferiore a $1/100$. I numeri di Carmichael 561, 1105 e 1729 sono segnalati.
:::

## Basi fisse

Per $n$ sotto un limite noto, poche basi fisse decidono la primalità. Nessun composto $n < 2047$ è uno pseudoprimo forte rispetto alla base 2, e nessun composto $n < 341550071728321$ lo è rispetto a tutte le sette basi prime fino a 17 [@jaeschke1993]. Sorenson e Webster dimostrarono nel 2017 che le dodici basi prime fino a 37 decidono ogni $n < 3.18 \times 10^{23}$, e le tredici fino a 41 ogni $n < 3.31 \times 10^{24}$ [@sorenson2017]. Quindi la funzione `IsPrime` vista sopra è una dimostrazione di primalità per ogni $n < 2^{64}$.

Miller dimostrò nel 1976 che, se vale l'ipotesi di Riemann generalizzata, le basi fino a una costante per $(\log n)^2$ decidono la primalità [@miller1976]. Rabin trasformò il test nell'algoritmo casuale visto sopra, che non richiede nessuna ipotesi ma non dà una dimostrazione [@rabin1980].

::: check chk:prt-miller-rabin
1. Calcola la catena per $n = 1105$ e $a = 2$, e usala per trovare un fattore proprio di 1105.
2. Verifica che 1 e 8 siano i bugiardi forti per 9.
3. Quanti giri dell'@alg:prt-miller-rabin servono per portare la probabilità di una risposta errata sotto $2^{-128}$?
:::
