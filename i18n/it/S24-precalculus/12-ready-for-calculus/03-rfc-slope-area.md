---
title: "Pendenza e area, fianco a fianco"
source: content/S24-precalculus/12-ready-for-calculus/03-rfc-slope-area.md
source_hash: "89dd1756"
translator: agent
reviewed_by: ""
---

L'analisi comincia con due domande su una curva. Quanto è ripida in un punto? Quanta area c'è sotto? Per una curva entrambe le risposte richiedono un limite. In questa sezione diamo entrambe le risposte per $y = 2^x$, e vediamo che ciascuna delle due operazioni annulla l'altra.

## La pendenza di 2 alla x in 0

Il grafico di $y = 2^x$ passa per $(0, 1)$. Una retta per $(0, 1)$ e un secondo punto $(h, 2^h)$ del grafico è una *retta secante*, e la sua pendenza è
$$ s(h) = \frac{2^h - 1}{h}, \qquad h \ne 0. $$
Al diminuire di $h$, la secante ruota verso la retta che tocca la curva in $(0, 1)$. La @fig:rfc-secants mostra tre secanti e i valori di $s(h)$.

| $h$ | 1 | 0.5 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|---|
| $s(h)$ | 1 | 0.8284 | 0.7177 | 0.69556 | 0.69339 |
| $s(-h)$ | 0.5 | 0.5858 | 0.6697 | 0.69075 | 0.69291 |

Le due righe si avvicinano da due parti a uno stesso numero. È $0.693\,1\ldots$, e S18 lo ha incontrato come $\ln 2 = 0.693\,147\ldots$

::: figure fig:rfc-secants {fig=s24-rfc-secants width=1}
(a) La curva $y = 2^x$ con le secanti da $(0, 1)$ per $h = 1$, $h = \frac12$ e $h = -1$. La retta tratteggiata per $(0, 1)$ ha pendenza $\ln 2$. (b) La pendenza della secante $s(h)$ per $-1 \le h \le 1$. Non è definita in $h = 0$, dove si trova il punto vuoto all'altezza $\ln 2$.
:::

::: proposition prop:rfc-secant (Le pendenze delle secanti di 2 alla x)
Per $0 < h \le 1$,
$$ s(-h) < \ln 2 < s(h) \qquad\text{e}\qquad s(h) - s(-h) < h. $$
Quindi sia $s(h)$ sia $s(-h)$ distano da $\ln 2$ meno di $h$, e $s(h)$ tende a $\ln 2$ quando $h$ tende a 0 da qualsiasi lato.
:::

::: proof
Scriviamo $2^h = e^{h \ln 2}$ e poniamo $y = h \ln 2 > 0$. Per il @lem:rfc-exp-line, $e^y > 1 + y$, quindi $2^h - 1 > h \ln 2$ e $s(h) > \ln 2$. Con $-y$ al posto di $y$, $e^{-y} > 1 - y$, quindi $1 - 2^{-h} < h \ln 2$ e $s(-h) = \frac{1 - 2^{-h}}{h} < \ln 2$.

Poi, $1 - 2^{-h} = 2^{-h}(2^h - 1)$, quindi $s(-h) = 2^{-h} s(h)$, e
$$ s(h) - s(-h) = s(h)\left(1 - 2^{-h}\right) = h \, s(h) \, s(-h) = h \cdot 2^h s(-h)^2. $$
Poiché $2^h \le 2$ e $s(-h) < \ln 2$, l'ultimo fattore è minore di $2(\ln 2)^2 = 0.96 < 1$. Quindi $s(h) - s(-h) < h$. Il numero $\ln 2$ sta tra $s(-h)$ e $s(h)$, che quindi ne distano entrambi meno di $h$.
:::

Il numero $\ln 2$ è la *pendenza della curva* $y = 2^x$ in $(0, 1)$. La @sec:sec-shrinking precisa questo nome per una curva qualsiasi: la [[slope-of-curve|pendenza di una curva]] in un punto è il numero a cui tendono le pendenze delle secanti. La retta $y = 1 + x \ln 2$ per $(0, 1)$ con questa pendenza è la tangente, la retta tratteggiata della @fig:rfc-secants.

Per $y = b^x$ la stessa dimostrazione dà la pendenza $\ln b$ in $(0, 1)$. Quindi $y = e^x$ è l'unica curva $y = b^x$ che attraversa l'asse $y$ con pendenza esattamente 1.

::: pitfall pit:rfc-tiny-h (Non porre h uguale a 0 e non rendere h troppo piccolo)
In $h = 0$ la pendenza della secante è $\frac{0}{0}$, che non ha valore. La pendenza della curva è ciò a cui tendono le pendenze delle secanti. La calcolatrice nasconde un'altra trappola: conserva circa 16 cifre, e per $h$ molto piccolo $2^h - 1$ le perde quasi tutte. In doppia precisione, $h = 10^{-12}$ dà $0.69322$, $h = 10^{-15}$ dà $0.66613$ e $h = 10^{-16}$ dà $0$.
:::

## L'area sotto 2 alla x

Ora la seconda domanda: qual è l'area sotto $y = 2^x$ sull'intervallo $[0, 1]$? Dividiamo $[0, 1]$ in $n$ strisce di larghezza $\frac1n$. Poiché la curva cresce, il rettangolo con l'altezza all'estremo sinistro di una striscia sta sotto la curva, mentre quello con l'altezza all'estremo destro la copre. Sommando si ottengono la *somma sinistra* $L_n$ e la *somma destra* $R_n$:
$$ L_n = \frac1n \sum_{k=0}^{n-1} 2^{k/n}, \qquad R_n = \frac1n \sum_{k=1}^{n} 2^{k/n}. $$
L'area $A$ sta tra le due. La @fig:rfc-rectangles mostra il caso $n = 4$.

::: figure fig:rfc-rectangles {fig=s24-rfc-rectangles width=1}
Quattro strisce sotto $y = 2^x$ su $[0, 1]$. (a) I rettangoli con le altezze sinistre stanno sotto la curva, con area totale $L_4 = 1.321$. (b) I rettangoli con le altezze destre coprono la regione, con area totale $R_4 = 1.571$.
:::

| $n$ | 4 | 10 | 100 | 1000 |
|---|---|---|---|---|
| $L_n$ | 1.3213 | 1.3933 | 1.4377 | 1.44220 |
| $R_n$ | 1.5713 | 1.4933 | 1.4477 | 1.44320 |

La differenza $R_n - L_n$ è $\frac{2 - 1}{n} = \frac1n$, poiché le due somme hanno in comune tutti i termini tranne uno ciascuna. I termini formano una [[geometric-sequence|successione geometrica]], e la sua somma ci dice qual è il limite.

::: proposition prop:rfc-area (L'area sotto 2 alla x)
Le somme sinistra e destra soddisfano $L_n = \frac{1}{s(1/n)}$ e $R_n = \frac{1}{s(-1/n)}$, ed entrambe tendono a $\frac{1}{\ln 2} = 1.4427\ldots$ Quindi l'area sotto $y = 2^x$ sull'intervallo $[0, 1]$ è $\frac{1}{\ln 2}$.
:::

::: proof
I termini di $L_n$ formano una successione geometrica con primo termine 1 e ragione $q = 2^{1/n}$, e $q^n = 2$. La loro somma è $\frac{q^n - 1}{q - 1} = \frac{1}{2^{1/n} - 1}$, quindi
$$ L_n = \frac{1}{n\left(2^{1/n} - 1\right)} = \frac{1}{s(1/n)}. $$
Ogni termine di $R_n$ è $q$ volte un termine di $L_n$, quindi $R_n = 2^{1/n} L_n$. Nella dimostrazione della @prop:rfc-secant abbiamo visto che $s(-h) = 2^{-h} s(h)$, quindi $R_n = \frac{1}{s(-1/n)}$. Per la @prop:rfc-secant, sia $s(1/n)$ sia $s(-1/n)$ tendono a $\ln 2$, quindi, per le regole sui limiti (@thm:sql-rules), entrambe le somme tendono a $\frac{1}{\ln 2}$. L'area sta tra $L_n$ e $R_n$ per ogni $n$, quindi è uguale a questo limite.
:::

Quindi l'area è il reciproco della pendenza in 0. Dipende dal fatto che $2 - 1 = 1$: per $3^x$ l'area è $\frac{2}{\ln 3}$. Ecco invece il legame che vale per ogni curva.

## Ogni operazione annulla l'altra

La dimostrazione della @prop:rfc-area funziona su $[0, x]$ per ogni $x > 0$. Con $n$ strisce di larghezza $\frac{x}{n}$, la somma sinistra è $\frac{x}{n} \cdot \frac{2^x - 1}{2^{x/n} - 1} = \frac{2^x - 1}{s(x/n)}$, che tende a $\frac{2^x - 1}{\ln 2}$. Quindi l'area sotto $y = 2^t$ da $t = 0$ a $t = x$ è
$$ A(x) = \frac{2^x - 1}{\ln 2}. $$
È una nuova funzione di $x$, la *funzione area*. Qual è la sua pendenza? La pendenza della secante di $A$ in $x$ è
$$ \frac{A(x + h) - A(x)}{h} = \frac{2^x \left(2^h - 1\right)}{h \ln 2} = 2^x \cdot \frac{s(h)}{\ln 2}, $$
che tende a $2^x$ quando $h$ tende a 0. La pendenza della funzione area in $x$ è l'altezza della curva in $x$. La @fig:rfc-strip mostra perché vale per ogni curva crescente, non solo per $2^x$.

::: figure fig:rfc-strip {fig=s24-rfc-strip width=0.65}
L'area $A(x)$ sotto una curva crescente fino a $x$, e la striscia sottile $A(x + h) - A(x)$ da $x$ a $x + h$. La striscia sta tra un rettangolo di altezza $f(x)$ e uno di altezza $f(x + h)$, indicati dalle linee tratteggiate.
:::

::: proposition prop:rfc-strip (La pendenza dell'area è l'altezza)
Sia $f$ continua e crescente, e sia $A(x)$ l'area sotto $y = f(t)$ da un punto fisso a $x$. Per $h > 0$,
$$ f(x) \le \frac{A(x + h) - A(x)}{h} \le f(x + h). $$
Quindi le pendenze delle secanti di $A$ in $x$ tendono a $f(x)$ quando $h$ tende a 0.
:::

::: proof
La differenza $A(x + h) - A(x)$ è l'area della striscia sotto la curva da $x$ a $x + h$. Poiché $f$ cresce, la striscia contiene il rettangolo di larghezza $h$ e altezza $f(x)$ e sta dentro il rettangolo di larghezza $h$ e altezza $f(x + h)$. Dividiamo le tre aree per $h$. Quando $h$ tende a 0, $x + h$ tende a $x$ e $f(x + h)$ tende a $f(x)$ per continuità, quindi il teorema del confronto (@thm:sql-squeeze) dà il limite. Per $h < 0$ lo stesso ragionamento funziona con i ruoli di $x$ e $x + h$ scambiati.
:::

Il Capitolo 10 racconta la stessa storia per altre curve nel @thm:are-slope-height: prendere l'area e poi la pendenza restituisce la curva. N1 chiama la pendenza *derivata* e l'area *integrale*, e dimostra questo legame, il teorema fondamentale dell'analisi, per ogni funzione continua. Grazie a questo legame, un'area si ottiene da una funzione che ha per pendenza la curva, come nell'@exr:rfc-area-x2.

::: check chk:rfc-slope-area
1. Calcola la pendenza della secante $\frac{3^h - 1}{h}$ per $h = 0.01$ e confrontala con $\ln 3$.
2. Calcola $L_2$ e $R_2$ per l'area sotto $2^x$ su $[0, 1]$.
3. Perché una calcolatrice dà una pendenza peggiore in $h = 10^{-15}$ che in $h = 10^{-3}$?
4. L'area sotto $y = 2x$ da 0 a $x$ è $A(x) = x^2$. Qual è la pendenza di $A$ in $x = 3$, e come si confronta con l'altezza di $y = 2x$ in quel punto?
:::
