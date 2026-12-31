---
title: Esercizi
source: content/T1-elementary-number-theory/12-olympiad-methods/exercises.md
source_hash: "5e689a7c"
translator: agent
reviewed_by: ""
---

::: exercise exr:oly-valuations {level=1}
Usa il @thm:oly-lte e il @thm:oly-lte-two per trovare $v_3(10^{27} - 1)$, $v_7(2^{42} - 1)$ e $v_2(5^{1024} - 1)$.
:::

::: exercise exr:oly-power-residues {level=1}
Elenca i cubi modulo 13 e le quarte potenze modulo 5. Quale modulo di questo elenco mostra che $x^4 + y^4 = 5z + 3$ non ha soluzioni intere?
:::

::: exercise exr:oly-order-13 {level=1}
Dimostra che $13 \nmid 3^n + 1$ per ogni $n \geq 1$. Trova tutti gli $n$ tali che $13 \mid 2^n + 1$.
:::

::: exercise exr:oly-markov-descend {level=1}
Parti dalla terna di Markov $(13, 34, 1325)$ e applica il salto di Viète all'elemento più grande fino a raggiungere $(1, 1, 1)$. Elenca le terne lungo il percorso.
:::

::: exercise exr:oly-2n-3n {level=2}
Trova tutti gli $n \geq 1$ tali che $2^n \mid 3^n - 1$.
:::

::: exercise exr:oly-n2n1 {level=2}
Dimostra che ogni fattore primo di $n^2 + n + 1$ è 3 oppure è $\equiv 1 \pmod 3$. Deduci che ci sono infiniti primi $\equiv 1 \pmod 3$.
:::

::: exercise exr:oly-n-divides-2n-plus-2 {level=2}
Verifica che $n = 6$ e $n = 66$ soddisfano $n \mid 2^n + 2$. Poi dimostra che nessun $n > 1$ dispari lo soddisfa. Per la seconda parte, poni $s = v_2(n - 1)$ e confronta $v_2$ dell'ordine di 2 modulo ogni fattore primo di $n$ con $s$.
:::

::: exercise exr:oly-2n-plus-1 {level=2}
Usa il @thm:oly-zsigmondy per trovare tutti gli $n, k \geq 1$ tali che $2^n + 1 = 3^k$.
:::

::: exercise exr:oly-fifth-powers {level=2}
Dimostra che $y^2 = x^5 - 4$ non ha soluzioni intere. Scegli il modulo con la regola della @sec:oly-moduli.
:::

::: exercise exr:oly-vieta-fib {level=2}
Trova tutti gli interi positivi $x, y$ tali che $x^2 + y^2 + 1 = 3xy$. Dimostra che sono termini consecutivi di $F_1, F_3, F_5, \dots$, e che $5y^2 - 4$ è allora un quadrato.
:::

::: exercise exr:oly-vieta-k4 {level=2}
Elenca le coppie $x \geq y \geq 0$ con $x^2 + y^2 = 4(xy + 1)$ e $x \leq 2000$. Dimostra che formano una sola catena, e dai la coppia successiva dopo $(x, y)$.
:::

::: exercise exr:oly-markov-primes {level=2}
Sia $(x, y, z)$ una terna di Markov. Dimostra che gli elementi sono a due a due coprimi, e che ogni fattore primo dispari di $z$ è $\equiv 1 \pmod 4$.
:::

::: exercise exr:oly-lte-two {level=3}
Dimostra il caso pari del @thm:oly-lte-two. Scrivi $n = 2^s m$ con $m$ dispari, e scomponi $a^n - b^n$ come $a^m - b^m$ moltiplicato per $s$ fattori $a^{2^j m} + b^{2^j m}$.
:::

::: exercise exr:oly-imo1990 {level=3}
Completa il Problema 3 dell'IMO 1990 [@imo1990]: trova tutti gli $n > 1$ tali che $n^2 \mid 2^n + 1$. Usa la @sec:oly-orders per $p = 3$, poi il @thm:oly-lte per $v_3(n)$, poi di nuovo il ragionamento sull'ordine per il fattore primo minore di $n/3^k$.
:::

::: exercise exr:oly-imo2007 {level=3}
Siano $a$ e $b$ interi positivi tali che $4ab - 1 \mid (4a^2 - 1)^2$. Dimostra che $a = b$ [@imo2007]. Prima dimostra che $4ab - 1 \mid (a - b)^2$, poi applica il salto di Viète.
:::

::: exercise exr:oly-pq {level=3}
Trova tutti i primi $p, q$ tali che $pq \mid 2^p + 2^q$.
:::

::: exercise exr:oly-zsigmondy-source {level=4 source=zsigmondy1892}
Dimostra il @thm:oly-zsigmondy per $b = 1$ e $a = 2$. Per la @prop:oly-zsigmondy-weak, basta dimostrare che $\Phi_n(2) > P$ per $n \geq 7$, dove $P$ è il fattore primo più grande di $n$. Usa $\Phi_n(2) = \prod_{d \mid n} (2^d - 1)^{\mu(n/d)}$.
:::

::: exercise exr:oly-markov-source {level=4 source=markov1880}
Markov dimostrò che le costanti nel teorema di Hurwitz (@prop:cfr-hurwitz) che seguono $\sqrt 5$ sono $\sqrt{9m^2 - 4}/m$ per i numeri di Markov $m$ [@aigner2013]. Per $m = 2$, dimostra che ogni frazione $p/q$ soddisfa $|\sqrt 2 - p/q| > 1/((\sqrt 8 + \epsilon) q^2)$ quando $q$ è grande, per ogni $\epsilon > 0$. Dimostra che queste costanti crescono verso 3.
:::

::: exercise exr:oly-booker-source {level=4 source=booker2019}
Booker trovò $33$ come somma di tre cubi $x^3 + y^3 + z^3$ con una ricerca su $z$ e sui divisori $d$ di $33 - z^3$. Spiega perché $d = x + y$ divide $33 - z^3$, e come si ricavano $x$ e $y$ da $d$ e $z$ con un'equazione di secondo grado.
:::

::: exercise exr:oly-compute-primitive {level=2 compute=true}
Usa la funzione Go dell'@alg:oly-zsigmondy per elencare i divisori primi primitivi di $2^n - 1$ per $n \leq 60$. Per quali $n$ ce n'è esattamente uno? Verifica che ognuno sia $\equiv 1 \pmod n$, e che sia $\equiv 1 \pmod{2n}$ quando $n$ è dispari.
:::
