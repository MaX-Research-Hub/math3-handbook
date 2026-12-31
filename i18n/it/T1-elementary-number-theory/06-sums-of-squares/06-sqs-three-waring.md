---
title: Tre quadrati e il problema di Waring
source: content/T1-elementary-number-theory/06-sums-of-squares/06-sqs-three-waring.md
source_hash: "99b6df70"
translator: agent
reviewed_by: ""
---

Tra due e quattro quadrati si trova il caso più difficile. Qui l'ostacolo è facile da dimostrare, mentre il viceversa è difficile.

::: proposition prop:sqs-three-squares-obstruction (Numeri che non sono somma di tre quadrati)
Se $n = 4^a (8b + 7)$ con interi $a, b \geq 0$, allora $n$ non è somma di tre quadrati.
:::

::: proof
Per induzione su $a$. Un quadrato è $0$, $1$ oppure $4$ modulo 8, quindi una somma di tre quadrati è uno tra $0, 1, 2, 3, 4, 5, 6$ modulo 8, e mai 7. Questo dimostra il caso $a = 0$. Sia $a \geq 1$ e supponi $n = x^2 + y^2 + z^2$. Allora $4 \mid n$. Un quadrato è $0$ o $1$ modulo 4, quindi tutti e tre i quadrati sono $0$ modulo 4, e $x, y, z$ sono pari. Allora $n/4 = (x/2)^2 + (y/2)^2 + (z/2)^2$ con $n/4 = 4^{a-1}(8b + 7)$, il che contraddice l'ipotesi induttiva.
:::

Il viceversa è il **teorema dei tre quadrati**. Legendre lo enunciò nel 1798 con una dimostrazione incompleta [@legendre1798], e Gauss diede una dimostrazione completa nel 1801 con la sua teoria delle forme quadratiche [@gauss1801]. Qui è enunciato senza dimostrazione.

::: proposition prop:sqs-three-squares (Legendre e Gauss)
Un intero positivo è somma di tre quadrati se e solo se non ha la forma $4^a (8b + 7)$.
:::

La @fig:sqs-four-squares mostra quanti quadrati servono per ogni $n \leq 100$.

::: figure fig:sqs-four-squares {fig=t1-sqs-four-squares width=0.95}
Il numero minimo di quadrati la cui somma è $n$, per $1 \leq n \leq 100$. Dieci numeri ne richiedono uno, 33 ne richiedono due, 42 ne richiedono tre e 15 ne richiedono quattro. I 15 che ne richiedono quattro (arancione) sono esattamente gli $n = 4^a(8b + 7)$: $7, 15, 23, 28, 31, \dots, 95$.
:::

## Il problema di Waring

Nel 1770 Edward Waring enunciò, senza dimostrazione, che ogni intero positivo è somma di 4 quadrati, di 9 cubi e di 19 quarte potenze, e così via [@hardy2008]. Per $k \geq 2$ sia $g(k)$ il minimo $s$ tale che ogni intero positivo sia somma di $s$ potenze $k$-esime non negative. Chiedersi se $g(k)$ è finito per ogni $k$ è il **problema di Waring**. Hilbert rispose nel 1909: $g(k)$ è finito per ogni $k$ [@hilbert1909]. La sua dimostrazione mostra che un $s$ adatto esiste, ma dà una stima molto larga.

Il numero 7 mostra che $g(2) \geq 4$, quindi il teorema di Lagrange dà $g(2) = 4$. Anche le altre congetture di Waring sono giuste: $g(3) = 9$ e $g(4) = 19$. Il valore per i cubi fu stabilito entro il 1912, e quello per le quarte potenze solo nel 1986 [@hardy2008]. Il numero 23 mostra che $g(3) \geq 9$: i soli cubi minori di 23 sono 1 e 8, e $23 = 2 \cdot 8 + 7 \cdot 1$ usa almeno nove di essi. La @fig:sqs-waring mostra il conteggio per $n < 250$.

::: figure fig:sqs-waring {fig=t1-sqs-waring width=0.95}
Il numero minimo di cubi positivi la cui somma è $n$, per $1 \leq n \leq 249$. Soltanto 23 e $239 = 2 \cdot 64 + 4 \cdot 27 + 3 \cdot 1$ ne richiedono nove (arancione).
:::

In effetti 23 e 239 sono gli unici numeri che richiedono nove cubi [@hardy2008]. Quindi $g(3) = 9$ dipende da due piccole eccezioni, mentre i numeri grandi richiedono meno cubi. Il minimo $s$ che basta per tutti gli $n$ grandi è detto $G(k)$. Il teorema di Lagrange e la @prop:sqs-three-squares-obstruction danno $G(2) = 4$, poiché $4^a \cdot 7$ può essere grande quanto vuoi. Per i cubi si sa soltanto che $4 \leq G(3) \leq 7$.
