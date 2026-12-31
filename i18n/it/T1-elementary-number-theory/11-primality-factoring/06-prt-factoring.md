---
title: La fattorizzazione
source: content/T1-elementary-number-theory/11-primality-factoring/06-prt-factoring.md
source_hash: "d6e29d46"
translator: agent
reviewed_by: ""
---

Un test di Miller-Rabin fallito dimostra che $n$ è composto ma raramente dà un fattore. Trovare i fattori è un problema diverso e molto più difficile. La divisione per tentativi trova un fattore primo $p$ dopo circa $p$ divisioni, quindi è il passo giusto per fattori piccoli. Questa sezione presenta tre metodi che fanno meglio per fattori speciali o di media grandezza, e l'idea alla base dei metodi che detengono i record.

## Il metodo di Fermat

::: proposition prop:prt-fermat-factor (Fattori e differenze di quadrati)
Sia $n$ dispari.

1. Le fattorizzazioni $n = ab$ con $a \geq b \geq 1$ sono in corrispondenza biunivoca con i modi di scrivere $n = x^2 - y^2$ con $x > y \geq 0$, con $x = (a + b)/2$ e $y = (a - b)/2$.
2. Sia $b$ il più grande divisore di $n$ con $b \leq \sqrt n$, e sia $a = n/b$. Il minimo $x \geq \sqrt n$ tale che $x^2 - n$ sia un quadrato è $x = (a + b)/2$, e $x - \sqrt n = (\sqrt a - \sqrt b)^2/2$.
:::

::: proof
1. Poiché $a$ e $b$ sono dispari, $x$ e $y$ sono interi, e $x^2 - y^2 = ab$. Viceversa $n = x^2 - y^2 = (x + y)(x - y)$ dà $a = x + y$ e $b = x - y$.
2. Per la parte 1, gli $x$ in questione sono i numeri $(b' + n/b')/2$ per i divisori $b' \leq \sqrt n$, e $b' + n/b'$ decresce al crescere di $b'$ fino a $\sqrt n$. Il minimo è $(a + b)/2$, e $(a + b)/2 - \sqrt n = (a + b)/2 - \sqrt{ab} = (\sqrt a - \sqrt b)^2/2$.
:::

::: algorithm alg:prt-fermat-factor (Metodo di Fermat)
1. dato un $n \geq 3$ dispari, sia $x = \lceil \sqrt n \rceil$
2. finché $x^2 - n$ non è un quadrato, sostituisci $x$ con $x + 1$
3. sia $y = \sqrt{x^2 - n}$, e restituisci $x - y$ e $x + y$
:::

Per $n = 8051$, $\lceil \sqrt n \rceil = 90$ e $90^2 - 8051 = 49 = 7^2$, quindi $8051 = 83 \cdot 97$ al primo passo. Questo è il **metodo di Fermat**. Poiché $(\sqrt a - \sqrt b)^2 = (a - b)^2/(\sqrt a + \sqrt b)^2 \leq (a - b)^2/(4\sqrt n)$, riesce subito quando $a - b < 2 n^{1/4}$. Perciò i due primi di una chiave RSA non devono essere vicini.

## Il metodo p - 1 di Pollard

Un numero è **liscio**, o $B$-liscio, se tutti i suoi fattori primi sono al più $B$. Molti numeri sono lisci per un $B$ modesto, e il **metodo p - 1 di Pollard** del 1974 sfrutta un fattore primo $p$ di $n$ per cui $p - 1$ è liscio [@pollard1974].

::: proposition prop:prt-pollard-p-1 (Metodo p - 1 di Pollard)
Sia $B \geq 2$ e $L = \operatorname{lcm}(1, 2, \dots, B)$. Sia $p$ un fattore primo di $n$ tale che ogni potenza di primo che divide $p - 1$ sia al più $B$, e sia $p \nmid a$. Allora $p \mid \gcd(a^L - 1, n)$.
:::

::: proof
Ogni potenza di primo $q^e$ che divide esattamente $p - 1$ è al più $B$, quindi divide $L$. Perciò $p - 1 \mid L$, e $a^L \equiv 1 \pmod p$ per il @thm:fermat-little.
:::

::: algorithm alg:prt-pollard-p-1 (Metodo p - 1 di Pollard)
1. dato $n$ e un limite $B$, sia $x = 3$
2. per ogni primo $q \leq B$: sia $q^e$ la più grande potenza di $q$ con $q^e \leq B$, e sostituisci $x$ con $x^{q^e} \bmod n$
3. sia $g = \gcd(x - 1, n)$; restituisci $g$ se $1 < g < n$, altrimenti «fallimento»
:::

Il ciclo calcola $x = 3^L \bmod n$. Per $F_5 = 4294967297 = 641 \cdot 6700417$, il primo $641$ ha $640 = 2^7 \cdot 5$, mentre $6700416 = 2^7 \cdot 3 \cdot 17449$. Con $B = 128$ il metodo restituisce 641, e con $B = 100$ fallisce, poiché $2^7 > 100$. Il metodo fallisce quando ogni $p - 1$ ha un fattore primo grande, come per i primi sicuri $p = 2q + 1$ con $q$ primo.

## Il metodo rho di Pollard

Il **metodo rho di Pollard** del 1975 itera $x \mapsto x^2 + c$ modulo $n$, partendo da $x_0 = 2$ [@pollard1975]. Modulo un fattore primo sconosciuto $p$ di $n$, la sequenza prende al più $p$ valori, quindi deve ripetersi, e da lì in poi è periodica. Il suo disegno ricorda la lettera greca rho, con una coda e un ciclo. Se $x_i \equiv x_j \pmod p$ ma $x_i \neq x_j$, allora $\gcd(x_i - x_j, n)$ è un fattore proprio di $n$.

::: proposition prop:prt-rho-birthday (La stima del compleanno e il ciclo di Floyd)
1. Scegli $k$ valori da un insieme di $p$ elementi, in modo indipendente e uniforme. La probabilità che siano tutti distinti è al più $e^{-k(k-1)/(2p)}$.
2. Sia $x_{i+1} = f(x_i)$ in un insieme finito, e sia $x_t$ il primo termine che si ripete, con $x_{t+c} = x_t$ per il minimo $c \geq 1$. Allora $x_i = x_{2i}$ per qualche $i$ con $1 \leq i \leq t + c$.
:::

::: proof
1. Il $j$-esimo valore è diverso dai $j - 1$ che lo precedono con probabilità $1 - (j - 1)/p \leq e^{-(j-1)/p}$. Moltiplica per $j = 2, \dots, k$ e somma $1 + 2 + \dots + (k - 1) = k(k - 1)/2$.
2. Da $x_t$ in poi la successione ha periodo $c$, quindi $x_i = x_{2i}$ quando $i \geq t$ e $c \mid i$. Il più piccolo multiplo $i$ di $c$ con $i \geq \max(t, 1)$ soddisfa $i \leq t + c$.
:::

Perciò, se l'applicazione si comporta come una casuale, una ripetizione modulo $p$ appare dopo circa $\sqrt{2p}$ passi, con probabilità $1 - e^{-1}$. Per il fattore primo minimo $p \leq \sqrt n$ il metodo richiede circa $n^{1/4}$ passi, contro $\sqrt n$ della divisione per tentativi. L'idea di Floyd nella parte 2 confronta $x_i$ con $x_{2i}$ e memorizza solo due numeri.

::: algorithm alg:prt-pollard-rho (Metodo rho di Pollard)
1. dati un $n$ composto e $c$, sia $x = y = 2$ e $g = 1$
2. finché $g = 1$: sostituisci $x$ con $f(x)$ e $y$ con $f(f(y))$, dove $f(z) = (z^2 + c) \bmod n$, e poni $g = \gcd(|x - y|, n)$
3. restituisci $g$ se $g < n$, altrimenti «fallimento», e prova un altro $c$
:::

```go file=examples/T1/factor/factor.go region=pollard-rho
// Rho runs Pollard's rho method on a composite n with 4 <= n < 2^63, with
// the map x -> x^2 + c (mod n). Floyd's method moves x one step and y two
// steps at a time, until gcd(x - y, n) > 1. It returns that gcd and whether
// it is a proper factor; if not, try another c.
func Rho(n, c uint64) (uint64, bool) {
    f := func(x uint64) uint64 { return (modarith.MulMod(x, x, n) + c) % n }
    x, y, d := uint64(2), uint64(2), uint64(1)
    for d == 1 {
        x = f(x)
        y = f(f(y))
        d = gcd(max(x, y)-min(x, y), n)
    }
    return d, d != n
}
```

Per $n = 8051$ e $c = 1$ le coppie $(x_i, x_{2i})$ sono $(5, 26)$, $(26, 7474)$ e $(677, 871)$. I primi due MCD sono 1, e $\gcd(677 - 871, 8051) = \gcd(194, 8051) = 97$. La @fig:prt-rho mostra la sequenza modulo i due fattori primi.

::: figure fig:prt-rho {fig=t1-prt-rho width=0.9}
La sequenza $x_{i+1} = x_i^2 + 1$ da $x_0 = 2$, modulo i due fattori primi di $8051 = 83 \cdot 97$. Modulo 83 ha la coda $2, 5, 26, 13$ e il ciclo $4, 17, 41, 22, 70$. Modulo 97 ha la coda $2$ e il ciclo $5, 26, 95$, quindi $x_3 \equiv x_6 \pmod{97}$, e il metodo di Floyd trova 97 per $i = 3$.
:::

## I crivelli

I metodi più veloci cercano $x^2 \equiv y^2 \pmod n$ con $x \not\equiv \pm y$. Allora $n$ divide $(x - y)(x + y)$ ma nessuno dei due fattori, e $\gcd(x - y, n)$ è un fattore proprio. Per $n = 1649$, $41^2 \equiv 32$ e $43^2 \equiv 200$, e nessuno dei due è un quadrato, ma $32 \cdot 200 = 80^2$. Quindi $(41 \cdot 43)^2 \equiv 80^2$, e $41 \cdot 43 \equiv 114$ dà $\gcd(114 - 80, 1649) = 17$ [@pomerance1996]. Il crivello quadratico raccoglie molti $x$ vicini a $\sqrt{kn}$ per cui $x^2 \bmod n$ è liscio, e trova un loro prodotto che è un quadrato con l'algebra lineare modulo 2 sugli esponenti. Il crivello del campo di numeri fa lo stesso in un anello di interi algebrici.

La @fig:prt-factoring-records mostra i numeri della sfida di RSA Laboratories e l'anno in cui furono fattorizzati. RSA-250, con 250 cifre, è stato fattorizzato con il crivello del campo di numeri nel febbraio 2020 da Boudot, Gaudry, Guillevic, Heninger, Thomé e Zimmermann [@boudot2020].

::: figure fig:prt-factoring-records {fig=t1-prt-factoring-records width=0.85}
I numeri della sfida RSA secondo l'anno in cui sono stati fattorizzati, da RSA-100 nel 1991 a RSA-250 nel 2020. Una linea a gradini unisce i record per numero di cifre. Gli altri numeri sono disegnati più chiari.
:::

::: check chk:prt-factoring
1. Fattorizza 5959 col metodo di Fermat. Quanti valori di $x$ prova?
2. Spiega perché l'@alg:prt-pollard-p-1 con $B = 10$ restituisce 61 per $n = 4087 = 61 \cdot 67$.
3. Continua la sequenza della @fig:prt-rho modulo 83, e trova il minimo $i \geq 1$ con $x_i \equiv x_{2i} \pmod{83}$.
:::
