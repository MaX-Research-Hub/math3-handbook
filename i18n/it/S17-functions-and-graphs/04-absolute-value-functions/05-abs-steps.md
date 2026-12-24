---
title: "Funzioni a gradini e la funzione parte intera"
source: content/S17-functions-and-graphs/04-absolute-value-functions/05-abs-steps.md
source_hash: "cb193766"
translator: agent
reviewed_by: ""
---

Il taxi dell'@ex:dom-fare chiede 10 alla partenza e 2 per ogni chilometro iniziato. Una corsa di 3.2 km conta come 4 chilometri. La regola «arrotonda all'intero superiore» è una funzione definita a tratti con un numero infinito di tratti. In questa sezione le diamo un nome e una formula, insieme alla sua compagna, la regola «arrotonda all'intero inferiore».

## La parte intera di un numero

::: definition def:abs-floor (Parte intera)
La parte intera di un numero reale $x$ è il più grande numero intero minore o uguale a $x$. La scriviamo $\lfloor x \rfloor$.
:::

La funzione $x \mapsto \lfloor x \rfloor$ con dominio $\mathbb{R}$ è la **funzione parte intera**. Per esempio, $\lfloor 3.7 \rfloor = 3$, $\lfloor 5 \rfloor = 5$, $\lfloor \pi \rfloor = 3$ e $\lfloor -3.7 \rfloor = -4$. L'ultimo valore richiede attenzione. Gli interi minori o uguali a $-3.7$ sono $-4$, $-5$, $-6$ e così via, e il più grande di loro è $-4$. La parte intera arrotonda per difetto, verso sinistra sulla retta dei numeri, e non verso 0.

Ogni numero reale ha una parte intera: esistono interi minori o uguali a $x$ e tra questi ce n'è uno più grande di tutti. Qui usiamo questo fatto senza dimostrarlo. N1, Capitolo 1, lo dimostra a partire dagli assiomi dei numeri reali.

::: proposition prop:abs-floor-char (La parte intera tramite disuguaglianze)
Sia $x$ un numero reale e $n$ un intero.

1. $\lfloor x \rfloor = n$ esattamente quando $n \le x < n + 1$.
2. $x - 1 < \lfloor x \rfloor \le x$.
3. Per ogni intero $k$, $k \le x$ esattamente quando $k \le \lfloor x \rfloor$.
:::

::: proof
1. Sia $\lfloor x \rfloor = n$. Allora $n \le x$ per definizione. Il numero intero $n + 1$ è maggiore di $n$, quindi non è minore o uguale a $x$, e quindi $x < n + 1$. Viceversa, supponi $n \le x < n + 1$. Allora $n$ è un numero intero minore o uguale a $x$. Ogni intero $m$ con $m \le x$ soddisfa $m < n + 1$, quindi $m \le n$, poiché non esiste alcun intero strettamente compreso tra $n$ e $n + 1$. Quindi $n$ è il massimo e $\lfloor x \rfloor = n$.
2. La parte 1 con $n = \lfloor x \rfloor$ dà $\lfloor x \rfloor \le x < \lfloor x \rfloor + 1$. La disuguaglianza di destra dà $x - 1 < \lfloor x \rfloor$.
3. Se $k \le x$, allora $k$ è uno degli interi minori o uguali a $x$, quindi $k \le \lfloor x \rfloor$. Se $k \le \lfloor x \rfloor$, allora $k \le x$ per la parte 2.
:::

La parte 1 trasforma le equazioni con la parte intera in disequazioni senza di essa, e la parte 3 conta i numeri interi.

::: example ex:abs-floor-solve (Un'equazione con la parte intera)
Risolvi $\lfloor 2x - 1 \rfloor = 3$.

Per la @prop:abs-floor-char, l'equazione vale esattamente quando $3 \le 2x - 1 < 4$, cioè $4 \le 2x < 5$, ovvero $2 \le x < 2.5$. Quindi l'insieme delle soluzioni è l'intervallo $[2, 2.5)$. Verifica: $x = 2.4$ dà $\lfloor 3.8 \rfloor = 3$, e $x = 2.5$ dà $\lfloor 4 \rfloor = 4$.
:::

::: example ex:abs-floor-count (Contare i multipli)
Quanti dei numeri $1, 2, \dots, 100$ sono multipli di 7?

I multipli sono $7k$ con un intero $k \ge 1$ e $7k \le 100$, cioè $k \le \frac{100}{7}$. Per la parte 3 della @prop:abs-floor-char, questo significa $k \le \left\lfloor \frac{100}{7} \right\rfloor = 14$, poiché $\frac{100}{7} = 14.28\dots$ Quindi $k = 1, 2, \dots, 14$ e ci sono 14 multipli. In generale, tra $1, 2, \dots, N$ ci sono esattamente $\left\lfloor \frac Nd \right\rfloor$ multipli di $d$.
:::

## Gli interi escono dalla parte intera

::: proposition prop:abs-floor-shift (Somma di un intero)
Per ogni numero reale $x$ e ogni intero $m$, $\lfloor x + m \rfloor = \lfloor x \rfloor + m$.
:::

::: proof
Sia $n = \lfloor x \rfloor$. Per la @prop:abs-floor-char, $n \le x < n + 1$. Sommando $m$ si ottiene $n + m \le x + m < (n + m) + 1$. Il numero $n + m$ è intero, quindi la @prop:abs-floor-char dà $\lfloor x + m \rfloor = n + m$.
:::

::: pitfall pit:abs-floor-sum (La parte intera di una somma)
Solo i numeri interi escono dalla parte intera. In generale $\lfloor x + y \rfloor \ne \lfloor x \rfloor + \lfloor y \rfloor$: per $x = y = 0.5$, il membro di sinistra è $\lfloor 1 \rfloor = 1$ e quello destro è $0 + 0 = 0$. Allo stesso modo, in generale $\lfloor -x \rfloor \ne -\lfloor x \rfloor$: $\lfloor -3.7 \rfloor = -4$, ma $-\lfloor 3.7 \rfloor = -3$.
:::

## Funzioni a gradini

Il grafico della funzione parte intera è una scala, come nella @fig:abs-floor. Su ogni intervallo $[n, n + 1)$ il valore è la costante $n$. In ogni intero il grafico salta di 1 verso l'alto. Il punto pieno si trova all'estremo sinistro di ogni gradino, e il punto vuoto all'estremo destro.

::: figure fig:abs-floor {fig=s17-abs-floor width=0.7}
Il grafico di $y = \lfloor x \rfloor$ per $-3 \le x < 3$. Ogni gradino contiene il suo estremo sinistro (punto pieno) e non quello destro (punto vuoto).
:::

::: definition def:abs-step (Funzione a gradini)
Una funzione è una funzione a gradini quando il suo dominio è suddiviso in intervalli non sovrapposti e la funzione è costante su ciascun intervallo.
:::

I grafici delle **funzioni a gradini** sono formati da tratti orizzontali. La funzione parte intera è una di queste, così come il piano telefonico dell'ultima sezione su $0 \le m \le 100$. La tariffa del taxi richiede un «arrotondamento per eccesso». La parte intera superiore $\lceil x \rceil$ di $x$ è il più piccolo numero intero maggiore o uguale a $x$. Quindi $\lceil 3.2 \rceil = 4$, $\lceil 3 \rceil = 3$ e $\lceil -3.2 \rceil = -3$. Nell'@exr:abs-ceiling dimostri che $\lceil x \rceil = -\lfloor -x \rfloor$.

::: example ex:abs-fare-formula (La tariffa del taxi in un'unica formula)
La tariffa per un tragitto di $d$ km, con $d > 0$, è $F(d) = 10 + 2\lceil d \rceil$. Per $d = 3$ si ottiene $10 + 6 = 16$, e per $d = 3.2$ si ottiene $10 + 8 = 18$, come nell'@ex:dom-fare. Su ogni intervallo del tipo $3 < d \le 4$ la tariffa è costante, quindi $F$ è una funzione a gradini. Il suo grafico è il pannello (b) della @fig:abs-opening. Qui i punti pieni si trovano agli estremi destri dei gradini.
:::

## La parte frazionaria

La differenza $x - \lfloor x \rfloor$ è la parte frazionaria di $x$. Per la parte 2 della @prop:abs-floor-char appartiene a $[0, 1)$. Per $x = 3.7$ vale 0.7, mentre per $x = -3.7$ si ha $-3.7 - (-4) = 0.3$. Per la @prop:abs-floor-shift, $(x + 1) - \lfloor x + 1 \rfloor = x - \lfloor x \rfloor$. Quindi la parte frazionaria si ripete a ogni passo di 1 e il suo grafico è una fila di denti uguali, come nella @fig:abs-frac.

::: figure fig:abs-frac {fig=s17-abs-frac width=0.7}
Il grafico della parte frazionaria $y = x - \lfloor x \rfloor$ per $-2 \le x < 3$. Ogni dente sale da un punto pieno a quota 0 a un punto vuoto a quota 1.
:::

La parte intera permette anche di arrotondare all'intero più vicino. Il numero $\left\lfloor x + \frac12 \right\rfloor$ è l'intero più vicino a $x$, con i valori a metà arrotondati per eccesso. Per $x = 2.3$ si ottiene $\lfloor 2.8 \rfloor = 2$, mentre per $x = 2.6$ si ottiene $\lfloor 3.1 \rfloor = 3$.

::: check chk:abs-steps
1. Calcola $\lfloor 7.99 \rfloor$, $\lfloor -0.2 \rfloor$, $\lfloor -6 \rfloor$, $\lceil 7.01 \rceil$ e $\lceil -0.2 \rceil$.
2. Risolvi $\lfloor x \rfloor = -2$ e $\lfloor 3x \rfloor = 4$.
3. Quanti multipli di 6 ci sono tra $1, 2, \dots, 250$?
4. Trova le parti frazionarie di 5.25, $-5.25$ e $\frac{17}{3}$.
:::
