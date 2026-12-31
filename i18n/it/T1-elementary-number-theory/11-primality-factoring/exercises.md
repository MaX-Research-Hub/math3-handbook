---
title: Esercizi
source: content/T1-elementary-number-theory/11-primality-factoring/exercises.md
source_hash: "6750846b"
translator: agent
reviewed_by: ""
---

::: exercise exr:prt-fermat-91 {level=1}
Esegui il test di Fermat su $n = 91$ con le basi 2 e 3, calcolando modulo 7 e modulo 13. Quale base dimostra che 91 è composto? 91 è uno pseudoprimo rispetto all'altra base?
:::

::: exercise exr:prt-fermat-6077 {level=1}
Scomponi $6077$ con il metodo di Fermat. Elenca i valori di $x$ che l'@alg:prt-fermat-factor prova.
:::

::: exercise exr:prt-561-direct {level=1}
Senza usare il criterio di Korselt, dimostra che $a^{560} \equiv 1 \pmod{561}$ per ogni $a$ coprimo con 561, lavorando modulo 3, 11 e 17.
:::

::: exercise exr:prt-carmichael-small {level=2}
Dimostra che $1105$ e $1729$ sono numeri di Carmichael. Per 1729, trova la base minima $a \geq 2$ per cui il test di Miller-Rabin lo smaschera.
:::

::: exercise exr:prt-carmichael-shape {level=2}
Usa il @thm:prt-korselt per dimostrare che un numero di Carmichael è dispari e ha almeno tre fattori primi. Per la seconda parte, supponi che $n = pq$ con $p < q$ e considera $n - 1$ modulo $q - 1$.
:::

::: exercise exr:prt-chain-2047 {level=2}
Calcola la catena dell'@alg:prt-miller-rabin per $n = 2047$ e $a = 3$. 2047 è uno pseudoprimo rispetto alla base 3? È uno pseudoprimo forte?
:::

::: exercise exr:prt-pepin-small {level=2}
Dimostra a mano che $F_3 = 257$ è primo con la @prop:prt-pepin, elencando $3^{2^k} \bmod 257$ per $k = 0, \dots, 7$. Poi fai lo stesso per $F_4 = 65537$ con un computer.
:::

::: exercise exr:prt-chain-prime {level=2}
Sia $n$ un primo dispari, $n - 1 = 2^s d$ con $d$ dispari, e $1 \leq a \leq n - 1$. Dimostra che $a^d \equiv 1$, oppure che $a^{2^r d} \equiv -1$ per qualche $r < s$. Deduci che un primo non è mai uno pseudoprimo forte.
:::

::: exercise exr:prt-chernick {level=3}
Sia $k \geq 1$ tale che $6k + 1$, $12k + 1$ e $18k + 1$ siano tutti primi. Dimostra che il loro prodotto è un numero di Carmichael. Trova i primi due valori di $k$ con questa proprietà.
:::

::: exercise exr:prt-ll-converse {level=3}
Dimostra l'altra metà del @thm:prt-lucas-lehmer: se $M = M_p$ è primo, allora $M \mid s_{p-2}$. Usa l'anello $X$ della sua dimostrazione con $q = M$, e dimostra nell'ordine che $\left(\frac{3}{M}\right) = -1$, che $(a + b\sqrt 3)^M = a - b\sqrt 3$ in $X$, che $\omega = (1 + \sqrt 3)^2/2$, e che $\omega^{(M+1)/2} = -1$.
:::

::: exercise exr:prt-order-factor {level=3}
Sia $n = pq$ con primi dispari $p \neq q$, e sia $k$ un multiplo di $\lambda_C(n)$, come $ed - 1$ per una chiave RSA. Scrivi $k = 2^s t$ con $t$ dispari. Dimostra che per ogni elemento invertibile $a$ la catena $a^t, a^{2t}, \dots, a^{2^s t}$ termina in 1. Dimostra inoltre che per almeno metà degli elementi invertibili il termine che precede il primo 1 è una radice quadrata di 1 diversa da $\pm 1$. Concludi che il segreto $d$ rivela i fattori di $n$, e prova a farlo per la chiave dell'@ex:pc-rsa-small.
:::

::: exercise exr:prt-miller-source {level=4 source=miller1976}
Leggi l'articolo di Miller. Quale test propone, e in che modo l'ipotesi di Riemann generalizzata dà una stima della base minima che smaschera un numero composto?
:::

::: exercise exr:prt-rabin-source {level=4 source=rabin1980}
Leggi l'articolo di Rabin. Come stima la frazione di bugiardi, e che cosa dice sull'uso di scelte casuali negli algoritmi?
:::

::: exercise exr:prt-aks-source {level=4 source=agrawal2004}
Leggi l'articolo di Agrawal, Kayal e Saxena. Enuncia l'identità che il loro test verifica, e spiega perché vale per $n$ primo e non vale per $n$ composto.
:::

::: exercise exr:prt-carmichael-source {level=4 source=alford1994}
Leggi l'articolo di Alford, Granville e Pomerance. Come costruiscono molti numeri di Carmichael a partire da primi $p$ tali che $p - 1$ divida un numero fisso $L$?
:::

::: exercise exr:prt-rsa250-source {level=4 source=boudot2020}
Leggi il rapporto su RSA-240 e RSA-250. Quali passaggi del crivello del campo di numeri hanno richiesto più tempo, e quanto tempo di calcolo ha richiesto ogni fattorizzazione?
:::

::: exercise exr:prt-compute-test {level=2 compute=true}
Con il pacchetto Go `primality`, testa i numeri $10^{100} + 1, \dots, 10^{100} + 1000$ con `ProbablyPrime` e confronta i risultati con `big.ProbablyPrime` della libreria standard. Quanti primi ci sono, e quanti ne prevedeva il teorema dei numeri primi?
:::

::: exercise exr:prt-compute-rho {level=2 compute=true}
Scomponi $2^{59} - 1$ con `Rho` del pacchetto `factor`. Poi riscrivi `Rho` con `math/big` e scomponi $2^{67} - 1$. Quanti passi richiede ogni fattorizzazione, e come si confronta con la radice quadrata del fattore minore?
:::
