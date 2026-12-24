---
title: "Successioni con lo stesso fattore"
source: content/S20-sequences-and-series/04-geometric-sequences/01-gsq-same-factor.md
source_hash: "ec78802d"
translator: agent
reviewed_by: ""
---

Guarda queste quattro successioni e i rapporti tra termini vicini, cioè ogni termine diviso per quello che lo precede.

| successione | rapporti |
|---|---|
| $3, 6, 12, 24, 48, \dots$ | $2, 2, 2, 2, \dots$ |
| $81, 27, 9, 3, 1, \dots$ | $\frac13, \frac13, \frac13, \frac13, \dots$ |
| $5, -10, 20, -40, \dots$ | $-2, -2, -2, \dots$ |
| $1, 2, 3, 4, 5, \dots$ | $2, \frac32, \frac43, \frac54, \dots$ |

Nelle prime tre successioni, ogni termine è il termine precedente moltiplicato per un numero fisso: per 2, per $\frac13$, per $-2$. L'ultima riga ha un passo fisso, non un fattore fisso. La @fig:gsq-factors mostra le prime due righe.

::: figure fig:gsq-factors {fig=s20-gsq-factors width=0.85}
Due successioni con un fattore fisso. (a) $3, 6, 12, 24, 48$: ogni freccia moltiplica per 2. (b) $81, 27, 9, 3, 1$: ogni freccia moltiplica per $\frac13$. Le barre mostrano quanto è grande ogni termine.
:::

## La definizione

::: definition def:gsq-sequence (Progressione geometrica)
Una successione $a_1, a_2, a_3, \dots$ è una **progressione geometrica** se $a_1 \ne 0$ ed esiste un numero $r \ne 0$ tale che
$$ a_{n+1} = r \cdot a_n \quad \text{per ogni } n \ge 1. $$
Il numero $r$ è la **ragione** della progressione.
:::

Chiediamo che $a_1 \ne 0$ e $r \ne 0$ affinché nessun termine sia 0. Allora possiamo dividere per un qualsiasi termine, e $r = \frac{a_{n+1}}{a_n}$ per ogni $n$.

Una progressione geometrica è determinata dal suo primo termine $a_1$ e dalla sua ragione $r$. In S18 una ragione positiva si chiamava [[growth-factor|fattore di crescita]]. Qui la ragione può anche essere negativa, e allora i segni dei termini cambiano a ogni passo.

Nel Capitolo 2 abbiamo verificato le progressioni aritmetiche con le differenze. La verifica per una progressione geometrica usa i quozienti.

::: proposition prop:gsq-ratio-test (Il criterio del rapporto)
Una successione di numeri diversi da 0 è geometrica esattamente quando il quoziente $\frac{a_{n+1}}{a_n}$ è lo stesso numero per ogni $n \ge 1$. Questo numero è la ragione.
:::

::: proof
Se la successione è geometrica con ragione $r$, allora $a_{n+1} = r a_n$, e dividendo per $a_n \ne 0$ si ottiene $\frac{a_{n+1}}{a_n} = r$ per ogni $n$. Viceversa, se $\frac{a_{n+1}}{a_n} = r$ per ogni $n$, allora $a_{n+1} = r a_n$ per ogni $n$. Qui $a_1 \ne 0$ per ipotesi, e $r = \frac{a_2}{a_1} \ne 0$ perché $a_2 \ne 0$.
:::

Come nel Capitolo 2, la verifica su pochi termini può solo mostrare che una successione non è geometrica. Per dimostrare che lo è, calcoliamo $\frac{a_{n+1}}{a_n}$ con la lettera $n$.

::: example ex:gsq-tests (Tre verifiche)
Quali di queste successioni sono geometriche?

(a) $a_n = 5 \cdot 3^n$. (b) $a_n = (-1)^n \cdot 4$. (c) $a_n = n \cdot 2^n$.

(a) $\frac{a_{n+1}}{a_n} = \frac{5 \cdot 3^{n+1}}{5 \cdot 3^n} = 3$. È geometrica con $r = 3$ e $a_1 = 15$.

(b) $\frac{a_{n+1}}{a_n} = \frac{(-1)^{n+1} \cdot 4}{(-1)^n \cdot 4} = -1$. La successione $-4, 4, -4, 4, \dots$ è geometrica con $r = -1$.

(c) $\frac{a_{n+1}}{a_n} = \frac{(n + 1) 2^{n+1}}{n \cdot 2^n} = \frac{2(n + 1)}{n}$. Dipende da $n$: vale 4 per $n = 1$ e 3 per $n = 2$. Quindi la successione $2, 8, 24, 64, \dots$ non è geometrica.
:::

::: pitfall pit:gsq-ratio-order (Dividi per il termine precedente)
La ragione è $\frac{a_{n+1}}{a_n}$, il termine successivo sul precedente. Per $81, 27, 9, \dots$ la ragione è $\frac{27}{81} = \frac13$, non 3. Se dividi al contrario, la formula della prossima sezione dà $81, 243, 729, \dots$, una successione che cresce invece di una che decresce.
:::

## Quadrati dentro quadrati

La @fig:gsq-nested mostra un quadrato di lato 1. Unendo i punti medi dei suoi lati si ottiene un quadrato più piccolo. Poi si ripete l'operazione dentro il nuovo quadrato, e così via.

::: figure fig:gsq-nested {fig=s20-gsq-nested width=0.42}
Quadrati dentro quadrati. Ogni quadrato unisce i punti medi dei lati del quadrato precedente. Le aree sono $1, \frac12, \frac14, \frac18, \frac1{16}$.
:::

::: example ex:gsq-nested (Le aree dei quadrati)
Dimostra che le aree dei quadrati formano una progressione geometrica.

In un quadrato di lato $s$, il nuovo lato è l'ipotenusa di un triangolo rettangolo di cateti $\frac{s}{2}$ e $\frac{s}{2}$. La sua lunghezza è $\sqrt{\frac{s^2}{4} + \frac{s^2}{4}} = \frac{s}{\sqrt2}$. Quindi i lati formano una progressione geometrica con ragione $\frac{1}{\sqrt2}$, e le aree $1, \frac12, \frac14, \dots$ una con ragione $\left(\frac{1}{\sqrt2}\right)^2 = \frac12$.
:::

## Nuove progressioni da quelle vecchie

Nel Capitolo 2 abbiamo visto che le somme di progressioni aritmetiche sono aritmetiche. Per le progressioni geometriche, i prodotti prendono il posto delle somme.

::: proposition prop:gsq-combine (Prodotti, quozienti e multipli)
Sia $a_n$ una progressione geometrica con ragione $r$, e sia $b_n$ una progressione geometrica con ragione $s$. Sia $c \ne 0$ un numero. Allora $a_n b_n$ è geometrica con ragione $rs$, $\frac{a_n}{b_n}$ è geometrica con ragione $\frac{r}{s}$, e $c \, a_n$ è geometrica con ragione $r$.
:::

::: proof
Nessun termine di $a_n$ o $b_n$ è 0, quindi nessun termine delle nuove successioni è 0. Per ogni $n$,
$$ \frac{a_{n+1} b_{n+1}}{a_n b_n} = \frac{a_{n+1}}{a_n} \cdot \frac{b_{n+1}}{b_n} = rs, \qquad \frac{a_{n+1} / b_{n+1}}{a_n / b_n} = \frac{a_{n+1}}{a_n} \cdot \frac{b_n}{b_{n+1}} = \frac{r}{s}, $$
e $\frac{c \, a_{n+1}}{c \, a_n} = r$. Per la @prop:gsq-ratio-test, le tre successioni sono geometriche.
:::

Una somma di due progressioni geometriche di solito non è geometrica. Le successioni $1, 2, 4, 8, \dots$ e $1, 3, 9, 27, \dots$ danno somma $2, 5, 13, 35, \dots$, con rapporti $\frac52$ e $\frac{13}{5}$, che sono diversi.

La successione costante $7, 7, 7, \dots$ è aritmetica con ragione 0 e geometrica con ragione 1. Non esistono altri esempi.

::: proposition prop:gsq-both (Aritmetica e geometrica)
Una successione che è sia aritmetica sia geometrica è costante.
:::

::: proof
Sia $d$ la ragione della successione come progressione aritmetica e $r$ la sua ragione come progressione geometrica. I suoi primi tre termini sono $a$, $a + d$, $a + 2d$, e anche $a$, $ar$, $ar^2$. Quindi $a + d = ar$ e $a + 2d = ar^2$. Allora $(a + d)^2 = a^2 r^2 = a \cdot ar^2 = a(a + 2d)$. Sviluppiamo: $a^2 + 2ad + d^2 = a^2 + 2ad$, quindi $d^2 = 0$ e $d = 0$. Una progressione aritmetica con ragione 0 è costante.
:::

::: check chk:gsq-same-factor
1. Quali di queste sono geometriche? Scrivi $r$ quando esiste. (a) $2, 10, 50, 250, \dots$ con $a_n = 2 \cdot 5^{n-1}$; (b) $1, 4, 9, 16, \dots$ con $a_n = n^2$; (c) $a_n = \frac{3}{(-4)^n}$.
2. Scrivi i primi cinque termini della progressione geometrica con $a_1 = 48$ e $r = -\frac12$.
3. Una successione inizia con $2, 4, 8$. Il termine successivo deve essere 16? Scrivi un'altra regola che inizi con questi tre termini.
4. Usa la @prop:gsq-combine: se $a_n$ è geometrica con ragione 3, qual è la ragione di $a_n^2$? E di $\frac{1}{a_n}$?
:::
