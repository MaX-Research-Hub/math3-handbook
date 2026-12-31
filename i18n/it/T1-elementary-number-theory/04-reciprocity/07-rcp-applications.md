---
title: Applicazioni
source: content/T1-elementary-number-theory/04-reciprocity/07-rcp-applications.md
source_hash: "dfcbf27b"
translator: agent
reviewed_by: ""
---

Molte domande sui numeri primi chiedono quali primi dividono i valori di un polinomio. Per i polinomi di secondo grado, la reciprocità risponde con una congruenza.

## Divisori primi dei polinomi di secondo grado

::: proposition prop:rcp-primes-n2-plus-1 (Divisori primi di n² + 1, n² − 2 e n² + n + 1)
Sia $p$ un primo dispari.

1. $p$ divide $n^2 + 1$ per qualche intero $n$ esattamente quando $p \equiv 1 \pmod 4$.
2. $p$ divide $n^2 - 2$ per qualche $n$ esattamente quando $p \equiv \pm 1 \pmod 8$.
3. $p$ divide $n^2 + n + 1$ per qualche $n$ esattamente quando $p = 3$ oppure $p \equiv 1 \pmod 3$.
:::

::: proof
Le parti 1 e 2 riformulano il @thm:qres-supplements: $p \mid n^2 - a$ per qualche $n$ esattamente quando $\left(\frac{a}{p}\right) \neq -1$. Per la parte 3, $3 \mid 1^2 + 1 + 1$. Per $p > 3$, $4(n^2 + n + 1) = (2n + 1)^2 + 3$, e $2n + 1$ percorre tutte le classi modulo $p$ quando $n$ le percorre. Quindi $p$ divide un valore esattamente quando $\left(\frac{-3}{p}\right) = 1$. Per la forma breve della legge, $\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$, che vale 1 esattamente quando $p \equiv 1 \pmod 3$.
:::

Quindi i numeri $n^2 + n + 1$, che sono $3, 7, 13, 21, 31, 43, 57, 73, 91, \dots$, hanno solo il fattore primo 3 e i primi $\equiv 1 \pmod 3$: $21 = 3 \cdot 7$, $57 = 3 \cdot 19$, $91 = 7 \cdot 13$. Il ragionamento di Euclide dà allora infiniti primi $\equiv 1 \pmod 3$: un fattore primo di $(3P)^2 + 3P + 1$, con $P$ prodotto di questi primi noti, è un primo nuovo.

Per la @sec:rcp-statement, lo stesso vale per ogni $x^2 - a$: che $p \nmid 2a$ divida un valore dipende solo da $p$ modulo $4|a|$. Per un polinomio di grado 3 o superiore in generale non esiste una regola di questo tipo. Per esempio, nessuna condizione di congruenza su $p$ stabilisce se $x^3 \equiv 2 \pmod p$ ha tre radici. Gauss trovò che per $p \equiv 1 \pmod 3$ questo succede esattamente quando $p = a^2 + 27 b^2$. Questioni di questo tipo conducono alla teoria dei campi di classi.

## Primi della forma x² + 3y²

Fermat affermò che i primi dispari della forma $x^2 + y^2$ sono quelli $\equiv 1 \pmod 4$, e il Capitolo 6 lo dimostra. Fece affermazioni analoghe per $x^2 + 2y^2$ e $x^2 + 3y^2$. Per il secondo, un primo $p$ è della forma $x^2 + 3y^2$ esattamente quando $p = 3$ oppure $p \equiv 1 \pmod 3$. Una metà segue dalla legge.

Sia $p = x^2 + 3y^2$ con $p \neq 3$. Se $p \mid y$, allora $p \mid x$, e $p^2$ dividerebbe $x^2 + 3y^2 = p$, il che è falso. Quindi $y$ è invertibile modulo $p$, e $(x y^{-1})^2 \equiv -3$. Perciò $\left(\frac{-3}{p}\right) = 1$, e $p \equiv 1 \pmod 3$ per la parte 3 sopra. Per il viceversa, una radice quadrata di $-3$ modulo $p$ e il lemma di Thue danno $x^2 + 3y^2 = p$ con il metodo del Capitolo 6. Per esempio, $7 = 2^2 + 3$, $13 = 1 + 3 \cdot 2^2$, $19 = 4^2 + 3$ e $31 = 2^2 + 3 \cdot 3^2$.

## Test di Pépin

I numeri di Fermat $F_m = 2^{2^m} + 1$ sono $3, 5, 17, 257, 65537$ per $m = 0, \dots, 4$, tutti primi, e Fermat credeva che lo fossero tutti. Eulero trovò $F_5 = 641 \cdot 6700417$. Pépin nel 1877 diede un test con una sola potenza [@pepin1877].

Sia $m \geq 1$ e supponi che $F = F_m$ sia primo. Allora $F \equiv 1 \pmod 4$, e $F \equiv 2 \pmod 3$, poiché $2^{2^m} = 4^{2^{m-1}} \equiv 1 \pmod 3$. Per la legge, $\left(\frac{3}{F}\right) = \left(\frac{F}{3}\right) = \left(\frac{2}{3}\right) = -1$, e il criterio di Eulero dà
$$
3^{(F-1)/2} \equiv -1 \pmod F.
$$
Il Capitolo 11 dimostra il viceversa: se questa congruenza vale, allora $F$ è primo. Perciò una sola potenza, $2^m - 1$ elevamenti al quadrato di 3 modulo $F$, stabilisce se $F_m$ è primo. Selfridge e Hurwitz usarono il test per dimostrare che $F_{14}$ è composto all'inizio degli anni Sessanta del Novecento, e un fattore fu trovato solo nel 2010. Il test è ancora usato per i numeri di Fermat che non hanno un fattore noto.

::: check chk:rcp-applications
1. Quali primi dispari minori di 40 dividono qualche valore di $n^2 + n + 1$?
2. Scrivi 37 e 43 nella forma $x^2 + 3y^2$.
3. Verifica la congruenza di Pépin per $F_1 = 5$ e $F_2 = 17$.
:::
