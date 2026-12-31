---
title: Quali numeri primi sono somma di due quadrati
source: content/T1-elementary-number-theory/06-sums-of-squares/01-sqs-two-primes.md
source_hash: "a85eb8bf"
translator: agent
reviewed_by: ""
---

Un numero $n$ è una **somma di due quadrati** se $n = x^2 + y^2$ per alcuni interi $x$ e $y$. Lo zero è ammesso, quindi ogni quadrato lo è. Poiché $(-x)^2 = x^2$, puoi prendere $x, y \geq 0$ quando ti chiedi se $n$ è una somma di questo tipo.

## L'affermazione di Fermat

In una lettera a Mersenne del 25 dicembre 1640, Fermat affermò che ogni primo $p \equiv 1 \pmod 4$ è una somma di due quadrati in un solo modo [@weil1984]. Non fornì una dimostrazione. Eulero trovò la prima, dopo anni di lavoro, intorno al 1749. I primi $p \equiv 3 \pmod 4$ non sono mai somme di due quadrati, per un breve ragionamento modulo 4. Un quadrato è $0$ o $1$ modulo 4, quindi $x^2 + y^2$ è $0$, $1$ o $2$ modulo 4, e mai $3$. La @fig:sqs-two-squares-primes mostra la distinzione per $p < 200$.

::: figure fig:sqs-two-squares-primes {fig=t1-sqs-two-squares-primes width=0.85}
I primi $p = x^2 + y^2 < 200$ come punti $(x, y)$ con $x \geq y \geq 1$, sulla retta $y = x$ o al di sotto, e all'interno della circonferenza di raggio $\sqrt{200}$. Sono 2 (arancione) e i 21 primi $p \equiv 1 \pmod 4$. I 24 primi $p \equiv 3 \pmod 4$ minori di 200 non hanno nessun punto.
:::

## Il lemma di Thue

La dimostrazione seguente trova $x$ e $y$ con il principio dei cassetti. Il suo passo principale funziona per ogni primo e ogni moltiplicatore $a$.

::: theorem thm:sqs-thue (Lemma di Thue)
Sia $p$ un primo e sia $a$ un intero con $p \nmid a$. Allora esistono interi $x$ e $y$ tali che
$$
a x \equiv y \pmod p, \qquad 0 < |x| < \sqrt p, \qquad 0 < |y| < \sqrt p .
$$
:::

::: proof
Sia $m = \lfloor \sqrt p \rfloor$. Un primo non è un quadrato, quindi $m < \sqrt p < m + 1$. Considera le $(m + 1)^2$ coppie $(u, v)$ con $0 \leq u, v \leq m$, e il resto di $a u - v$ modulo $p$ per ogni coppia. Ci sono $(m + 1)^2 > p$ coppie e solo $p$ resti. Per il principio dei cassetti (@cor:card-pigeonhole), due coppie diverse $(u_1, v_1)$ e $(u_2, v_2)$ danno lo stesso resto. Sia $x = u_1 - u_2$ e $y = v_1 - v_2$. Allora $a x \equiv y \pmod p$, e $|x|, |y| \leq m < \sqrt p$. Se $x = 0$, allora $p \mid y$ con $|y| < p$, quindi $y = 0$, e le due coppie sono uguali. Se $y = 0$, allora $p \mid a x$, quindi $p \mid x$ per il lemma di Euclide, e di nuovo $x = 0$ e $y = 0$. Quindi $x \neq 0$ e $y \neq 0$.
:::

Questo è il **lemma di Thue**, dal nome del matematico norvegese Axel Thue. La @fig:sqs-thue-box mostra la griglia di coppie per $p = 13$ e $a = 5$.

::: figure fig:sqs-thue-box {fig=t1-sqs-thue-box width=0.6}
Le 16 coppie $(u, v)$ con $0 \leq u, v \leq 3$ per $p = 13$ e $a = 5$, ognuna etichettata con $5u - v \bmod 13$. Ci sono solo 13 resti, quindi due coppie hanno lo stesso resto. Le coppie $(0, 0)$ e $(3, 2)$ danno tutte e due 0, quindi $x = 3$, $y = 2$ e $5 \cdot 3 \equiv 2 \pmod{13}$.
:::

## Il teorema

::: theorem thm:sqs-two-squares-prime (Primi che sono somma di due quadrati)
Un primo dispari $p$ è una somma di due quadrati se e solo se $p \equiv 1 \pmod 4$. Anche il primo $2 = 1^2 + 1^2$ lo è.
:::

::: proof
Se $p \equiv 3 \pmod 4$, non è una somma di due quadrati, per il ragionamento modulo 4. Sia $p \equiv 1 \pmod 4$. Allora $-1$ è un quadrato modulo $p$ (@sec:qres-minus-one-two), quindi esiste un $a$ con $a^2 \equiv -1 \pmod p$, e $p \nmid a$. Il lemma di Thue dà $x$ e $y$ con $a x \equiv y \pmod p$ e $0 < |x|, |y| < \sqrt p$. Allora
$$
x^2 + y^2 \equiv x^2 + a^2 x^2 = (1 + a^2) x^2 \equiv 0 \pmod p ,
$$
mentre $0 < x^2 + y^2 < 2p$. L'unico multiplo di $p$ in questo intervallo è $p$, quindi $p = x^2 + y^2$.
:::

Questo risultato è il **teorema dei due quadrati**, o teorema dei due quadrati di Fermat. Per $p = 13$, prendi $a = 5$, poiché $5^2 = 25 \equiv -1$. La griglia della @fig:sqs-thue-box dà $x = 3$, $y = 2$, e infatti $13 = 3^2 + 2^2$.

La dimostrazione trova $x$ e $y$ con una ricerca su circa $p$ coppie, il che è lento per $p$ grandi. La @sec:sqs-gaussian dà un metodo veloce. Vale anche l'unicità affermata da Fermat: a meno di ordine e segni, $p = x^2 + y^2$ in un solo modo (@exr:sqs-uniqueness).

::: check chk:sqs-two-primes
1. Scrivi 29, 37 e 41 come somma di due quadrati.
2. Esegui la dimostrazione per $p = 17$ con $a = 4$: trova $x, y$ con $4x \equiv y \pmod{17}$ e $0 < |x|, |y| < \sqrt{17}$.
3. Dove la dimostrazione non funziona per $p \equiv 3 \pmod 4$?
:::
