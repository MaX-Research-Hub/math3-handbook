---
title: "Successioni con lo stesso passo"
source: content/S20-sequences-and-series/02-arithmetic-sequences/01-ari-same-step.md
source_hash: "545dff46"
translator: agent
reviewed_by: ""
---

Guarda queste quattro successioni e le differenze tra i termini vicini.

| successione | differenze |
|---|---|
| $3, 7, 11, 15, 19, \dots$ | $4, 4, 4, 4, \dots$ |
| $50, 45, 40, 35, \dots$ | $-5, -5, -5, \dots$ |
| $6, 6, 6, 6, \dots$ | $0, 0, 0, \dots$ |
| $1, 4, 9, 16, \dots$ | $3, 5, 7, \dots$ |

Nelle prime tre successioni, ogni termine è il termine precedente più un numero fisso: più 4, più $-5$, più 0. I quadrati nell'ultima riga non hanno questa proprietà. Le loro differenze crescono, come mostra la @fig:ari-hops.

::: figure fig:ari-hops {fig=s20-ari-hops width=0.95}
Due successioni come salti su una retta dei numeri. (a) La successione $3, 7, 11, 15, 19$ si muove sempre con lo stesso salto di 4. (b) I quadrati $1, 4, 9, 16$ si muovono con salti di 3, 5 e 7.
:::

## La definizione

::: definition def:ari-sequence (Progressione aritmetica)
Una successione $a_1, a_2, a_3, \dots$ è una **progressione aritmetica** se esiste un numero $d$ tale che
$$ a_{n+1} = a_n + d \quad \text{per ogni } n \ge 1. $$
Il numero $d$ è la **ragione** della progressione.
:::

In S8 hai chiamato «aggiungi $d$» una [[step-rule|regola di passo]]. Una progressione aritmetica è una successione con la regola di passo «aggiungi $d$», dove $d$ è lo stesso a ogni passo. È determinata da due numeri: il primo termine $a_1$, che indica da dove si parte, e la ragione $d$, che indica come ci si muove. La ragione è $d = a_{n+1} - a_n$ per ogni $n$, quindi può essere positiva, negativa o 0.

Nel linguaggio del Capitolo 1, una successione è aritmetica esattamente quando la sua successione delle differenze è costante. Abbiamo così un criterio: calcola le differenze e verifica che siano tutte uguali. La verifica su pochi termini può solo mostrare che una successione non è aritmetica. Per dimostrare che lo è, bisogna conoscere una regola valida per tutti i termini.

::: example ex:ari-tests (Quattro verifiche)
Quali di queste successioni sono aritmetiche?

(a) $2, 5, 8, 11, 14, \dots$ con $a_n = 3n - 1$. (b) $\frac12, \frac56, \frac76, \frac32, \dots$ con $a_n = \frac{2n + 1}{6}$. (c) $1, 2, 4, 8, \dots$ con $a_n = 2^{n-1}$. (d) $10, 7.5, 5, 2.5, \dots$ con $a_n = 12.5 - 2.5n$.

(a) $a_{n+1} - a_n = 3(n + 1) - 1 - (3n - 1) = 3$ per ogni $n$. È aritmetica con $d = 3$.

(b) $a_{n+1} - a_n = \frac{2n + 3}{6} - \frac{2n + 1}{6} = \frac26 = \frac13$. È aritmetica con $d = \frac13$.

(c) Le differenze sono $1, 2, 4, \dots$, quindi $a_2 - a_1 = 1$ e $a_3 - a_2 = 2$. Due differenze non sono uguali, quindi la successione non è aritmetica. È una progressione geometrica, l'argomento del Capitolo 4.

(d) $a_{n+1} - a_n = -2.5$. È aritmetica con $d = -2.5$.
:::

In (a), (b) e (d) non abbiamo confrontato poche differenze. Abbiamo calcolato $a_{n+1} - a_n$ con la lettera $n$, quindi il risultato vale per ogni $n$.

::: pitfall pit:ari-few-terms (Poche differenze uguali non dimostrano niente)
La successione $a_n = n + (n - 1)(n - 2)(n - 3)(n - 4)$ inizia con $1, 2, 3, 4$, con le differenze $1, 1, 1$. Ma $a_5 = 5 + 4 \cdot 3 \cdot 2 \cdot 1 = 29$. Il Capitolo 1 ha mostrato che un inizio finito può proseguire in molti modi. «La successione è aritmetica» è un'affermazione su tutti i suoi termini. Una tabella di termini non può dimostrarlo, ma una formula per $a_{n+1} - a_n$ sì.
:::

## Schemi con lo stesso passo

Molti schemi crescenti di S8 sono progressioni aritmetiche. La @fig:ari-houses mostra file di case fatte con fiammiferi.

::: figure fig:ari-houses {fig=s20-ari-houses width=1}
File di 1, 2, 3 e 4 case fatte con fiammiferi. I vicini condividono un muro, quindi ogni nuova casa aggiunge 5 fiammiferi: un pavimento, un soffitto, un muro e due fiammiferi per il tetto.
:::

::: example ex:ari-houses (Case di fiammiferi)
Quanti fiammiferi servono per una fila di $n$ case?

La prima casa richiede 6 fiammiferi: 4 per il quadrato e 2 per il tetto. Ogni nuova casa condivide un muro con la casa precedente, quindi aggiunge $6 - 1 = 5$ fiammiferi. I numeri $6, 11, 16, 21, \dots$ formano una progressione aritmetica con $a_1 = 6$ e $d = 5$. Nella sezione successiva dimostriamo che il suo $n$-esimo termine è $5n + 1$. Una fila di 40 case richiede 201 fiammiferi.
:::

Nuove progressioni aritmetiche si ottengono da quelle vecchie sommando e moltiplicando per un numero.

::: proposition prop:ari-combine (Somme e multipli)
Sia $a_1, a_2, \dots$ una progressione aritmetica con ragione $d$, e sia $b_1, b_2, \dots$ una progressione aritmetica con ragione $e$. Sia $c$ un numero. Allora la successione $a_n + b_n$ è aritmetica con ragione $d + e$, e la successione $c \, a_n$ è aritmetica con ragione $cd$.
:::

::: proof
Per ogni $n \ge 1$,
$$ (a_{n+1} + b_{n+1}) - (a_n + b_n) = (a_{n+1} - a_n) + (b_{n+1} - b_n) = d + e, $$
e $c \, a_{n+1} - c \, a_n = c(a_{n+1} - a_n) = cd$. Entrambe le differenze sono uguali per ogni $n$.
:::

Per esempio, i numeri interi $1, 2, 3, \dots$ formano una progressione aritmetica con $d = 1$. Moltiplicati per 2 danno i numeri pari $2, 4, 6, \dots$, e i numeri dispari $1, 3, 5, \dots$ sono i numeri pari più la successione costante $-1, -1, -1, \dots$. I numeri che lasciano resto 2 nella divisione per 5 sono $2, 7, 12, 17, \dots$, con $d = 5$.

::: check chk:ari-same-step
1. Quali di queste sono progressioni aritmetiche? Scrivi $d$ quando esiste. (a) $9, 13, 17, 21, \dots$ con $a_n = 4n + 5$; (b) $1, -1, 1, -1, \dots$ con $a_n = (-1)^{n+1}$; (c) $0.2, 0.5, 0.8, 1.1, \dots$ con $a_n = 0.3n - 0.1$.
2. Scrivi i primi cinque termini della progressione aritmetica con $a_1 = 4$ e $d = -3$.
3. Una successione inizia con $5, 10, 15$. Il suo termine successivo deve essere 20? Spiega.
4. Usa la @prop:ari-combine: se $a_n$ è aritmetica con $d = 3$, qual è la ragione di $5 - 2a_n$?
:::
