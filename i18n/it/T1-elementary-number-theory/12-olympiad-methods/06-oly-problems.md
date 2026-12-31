---
title: Una raccolta di problemi
source: content/T1-elementary-number-theory/12-olympiad-methods/06-oly-problems.md
source_hash: "92d71deb"
translator: agent
reviewed_by: ""
---

Questa sezione risolve nove problemi delle Olimpiadi Internazionali di Matematica (IMO). Con il Problema 6 dell'IMO 1988 della @sec:oly-vieta e il Problema 3 dell'IMO 1990 e il Problema 5 dell'IMO 2007 degli esercizi, i problemi diventano dodici. La @fig:oly-method-map mostra quali metodi servono in ognuno. Prova ogni problema prima di leggere la soluzione.

::: figure fig:oly-method-map {fig=t1-oly-method-map width=0.9}
I dodici problemi delle olimpiadi del capitolo (righe) e i metodi usati nelle loro soluzioni in questo libro (colonne). Gli ordini sono il metodo più usato, in cinque problemi. Dieci dei dodici problemi richiedono due metodi o più.
:::

::: example ex:oly-imo1964 (IMO 1964, Problema 1)
Trova tutti gli interi positivi $n$ tali che $7 \mid 2^n - 1$, e dimostra che $7 \nmid 2^n + 1$ per ogni $n$ [@imo1964].

L'ordine di 2 modulo 7 è 3, quindi $7 \mid 2^n - 1$ esattamente quando $3 \mid n$ (@prop:ord-divides). Le potenze $2^n$ modulo 7 sono $1, 2, 4$, che si ripetono, e nessuna di esse è $-1$.
:::

::: example ex:oly-imo1978 (IMO 1978, Problema 1)
Le ultime tre cifre di $1978^m$ e $1978^n$ sono uguali, con $1 \leq m < n$. Trova $m$ e $n$ con $m + n$ più piccolo possibile [@imo1978].

Serve $1000 \mid 1978^m (1978^k - 1)$ con $k = n - m$. Il secondo fattore è dispari, quindi $8 \mid 1978^m$, cioè $m \geq 3$. Inoltre $125 \mid 1978^k - 1$. Modulo 5, $1978 \equiv 3$ ha ordine 4, quindi $4 \mid k$. Per il @thm:oly-lte, $v_5(1978^{4j} - 1) = v_5(1978^4 - 1) + v_5(j) = 1 + v_5(j)$. Quindi $25 \mid j$ e $100 \mid k$. Il valore minimo di $m + n = 2m + k$ è $6 + 100$, con $m = 3$ e $n = 103$.
:::

::: example ex:oly-imo1981 (IMO 1981, Problema 3)
Trova il massimo di $m^3 + n^3$ per interi $m, n \in \{1, 2, \dots, 1981\}$ con $(n^2 - mn - m^2)^2 = 1$ [@imo1981].

Se $n < m$, allora $|n^2 - mn - m^2| \geq m^2 > 1$, e da $m = n$ segue $m = n = 1$. Per $n > m$, l'applicazione $(m, n) \mapsto (n - m, m)$ cambia il segno di $n^2 - mn - m^2$ e rende la coppia più piccola. Quindi ogni soluzione scende a $(1, 1)$, e le soluzioni sono le coppie di numeri di Fibonacci consecutivi. La più grande con $n \leq 1981$ è $(987, 1597)$, e il massimo è $987^3 + 1597^3 = 5034507976$.
:::

::: example ex:oly-imo1986 (IMO 1986, Problema 1)
Sia $d$ un intero positivo diverso da 2, 5 e 13. Dimostra che $ab - 1$ non è un quadrato per alcuni $a, b$ distinti in $\{2, 5, 13, d\}$ [@imo1986].

Supponi che $2d - 1$, $5d - 1$ e $13d - 1$ siano tutti quadrati. Il quadrato dispari $2d - 1$ è $1 \pmod 8$, quindi $d$ è dispari. Allora $5d - 1$ e $13d - 1$ sono quadrati pari $4u^2$ e $4w^2$. La loro differenza $8d$ dà $w^2 - u^2 = 2d \equiv 2 \pmod 4$. Ma una differenza di due quadrati non è mai $2 \pmod 4$.
:::

::: example ex:oly-imo1999 (IMO 1999, Problema 4)
Trova tutte le coppie $(n, p)$ con $p$ primo, $1 \leq n \leq 2p$ e $n^{p-1} \mid (p - 1)^n + 1$ [@imo1999].

Le coppie $(1, p)$ funzionano. Per $p = 2$ funziona anche $n = 2$. Sia $p$ dispari e $n > 1$. Allora $(p - 1)^n + 1$ è dispari, quindi $n$ è dispari. Sia $q$ il più piccolo fattore primo di $n$. L'ordine di $p - 1$ modulo $q$ divide $2n$ e $q - 1$, quindi divide $\gcd(2n, q - 1) = 2$. Allora $(p - 1)^n \equiv p - 1$, quindi $p \equiv 0 \pmod q$ e $q = p$. Quindi $p \mid n$, e $n = p$ poiché $n \leq 2p$ è dispari. Per il @thm:oly-lte, $v_p((p - 1)^p + 1) = 2$, quindi $p - 1 \leq 2$. La risposta è $(1, p)$, $(2, 2)$ e $(3, 3)$.
:::

::: example ex:oly-imo2000 (IMO 2000, Problema 5)
Esiste un $N$ con esattamente 2000 fattori primi distinti tale che $N \mid 2^N + 1$ [@imo2000]?

Sì. Per il @thm:oly-lte, $v_3(2^{3^k} + 1) = 1 + k$, quindi $n = 9$ soddisfa $n \mid 2^n + 1$. Sia $n \geq 9$ dispari con $n \mid 2^n + 1$. Per il @thm:oly-zsigmondy, $2^{2n} - 1$ ha un divisore primo primitivo $p$. Non divide $2^n - 1$, quindi $p \mid 2^n + 1$, e $p \equiv 1 \pmod{2n}$, quindi $p \nmid n$. Sia $n$ sia $p$ dividono $2^n + 1$, che divide $2^{np} + 1$. Quindi $np$ ha un fattore primo in più, e $np \mid 2^{np} + 1$. Parti da $9$ e ripeti 1999 volte. Il primo passo dà $p = 19$ e $171 \mid 2^{171} + 1$.
:::

::: example ex:oly-imo2003 (IMO 2003, Problema 6)
Dimostra che per ogni primo $p$ esiste un primo $q$ tale che $q \nmid n^p - p$ per ogni intero $n$ [@imo2003].

Il numero $S = 1 + p + \dots + p^{p-1} = (p^p - 1)/(p - 1)$ è $1 + p \pmod{p^2}$. Quindi c'è un fattore primo $q$ di $S$ con $q \not\equiv 1 \pmod{p^2}$. Supponi $n^p \equiv p \pmod q$. Allora $n^{p^2} \equiv p^p \equiv 1 \pmod q$, e $n^{q-1} \equiv 1$ per il teorema di Fermat. L'ordine di $n$ divide $\gcd(p^2, q - 1)$, che divide $p$. Quindi $p \equiv n^p \equiv 1 \pmod q$, e allora $S \equiv p \equiv 1 \pmod q$, una contraddizione.
:::

::: example ex:oly-imo2005 (IMO 2005, Problema 4)
Trova tutti gli interi positivi coprimi con ogni termine di $a_n = 2^n + 3^n + 6^n - 1$, $n \geq 1$ [@imo2005].

Solo 1. Il termine $a_2 = 48$ è divisibile per 2 e 3. Per un primo $p \geq 5$, il teorema di Fermat dà
$$
6 a_{p-2} = 3 \cdot 2^{p-1} + 2 \cdot 3^{p-1} + 6^{p-1} - 6 \equiv 3 + 2 + 1 - 6 = 0 \pmod p ,
$$
quindi $p \mid a_{p-2}$. Ogni primo divide qualche termine.
:::

::: example ex:oly-imo2006 (IMO 2006, Problema 4)
Trova tutte le coppie di interi $(x, y)$ con $1 + 2^x + 2^{2x+1} = y^2$ [@imo2006].

Per $x < 0$ il primo membro non è un quadrato intero, e $x = 0$ dà $y = \pm 2$. I casi $x = 1, 2$ danno 11 e 37. Sia $x \geq 3$ e $y > 0$. Allora $(y - 1)(y + 1) = 2^x(1 + 2^{x+1})$, e uno dei fattori pari è $2 \pmod 4$. Quindi $y = 2^{x-1} m + \epsilon$ con $m$ dispari e $\epsilon = \pm 1$. Sostituisci e dividi per $2^x$:
$$
1 - \epsilon m = 2^{x-2} (m^2 - 8) .
$$
Per $\epsilon = 1$ i due membri hanno segni opposti. Per $\epsilon = -1$, $1 + m \geq 2(m^2 - 8)$ dà $m = 3$, quindi $x = 4$ e $y = 23$. La risposta è $(0, \pm 2)$ e $(4, \pm 23)$.
:::
