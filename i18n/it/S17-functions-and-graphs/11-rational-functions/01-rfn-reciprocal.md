---
title: "Funzioni razionali e il reciproco"
source: content/S17-functions-and-graphs/11-rational-functions/01-rfn-reciprocal.md
source_hash: "812337d7"
translator: agent
reviewed_by: ""
---

Un quoziente di due polinomi in generale non è un polinomio. I quozienti danno una nuova famiglia di funzioni, come le frazioni $\frac{m}{n}$ danno numeri nuovi oltre agli interi.

## Funzioni razionali

::: definition def:rfn-rational (Funzione razionale)
Una funzione $f$ è una funzione razionale quando esistono polinomi $p$ e $q$, con $q$ non il polinomio nullo, tali che
$$ f(x) = \frac{p(x)}{q(x)} $$
per ogni $x$ nel dominio di $f$. Se il problema non indica altro, il dominio è il dominio naturale, tutti gli $x$ reali con $q(x) \ne 0$.
:::

Quindi le **funzioni razionali** sono le frazioni algebriche del Capitolo 7, lette come funzioni. Ogni polinomio $p$ è una funzione razionale, con $q = 1$. La concentrazione $\frac{30t}{t + 20}$, la funzione $\frac{x}{x^2 + 1}$ del Capitolo 1 e $\frac{x^3 - 1}{x^2 - 4}$ sono funzioni razionali. La funzione $\frac{1}{\sqrt{x}}$ non lo è, e nemmeno $|x|$, anche se non dimostriamo qui questi due fatti.

Per il @thm:rft-at-most-n, il denominatore $q$ ha al massimo $n$ radici, dove $n$ è il suo grado. Quindi il dominio naturale di una funzione razionale è tutta la retta, tranne al massimo $n$ numeri.

::: example ex:rfn-domain (Domini naturali)
(a) $\frac{2x - 1}{x^2 - 5x + 6}$: il denominatore è $(x - 2)(x - 3)$, quindi il dominio è l'insieme di tutti gli $x$ reali tranne 2 e 3.

(b) $\frac{x}{x^2 + 1}$: il denominatore è maggiore o uguale a 1, quindi il dominio è $\mathbb{R}$.

(c) $\frac{x^2 - 1}{x - 1}$: il dominio è tutti gli $x \ne 1$. Per questi $x$ il valore è $x + 1$, ma la funzione non è il polinomio $x + 1$, poiché non ha valore in 1. La Sezione 2 chiama questo punto mancante un buco.
:::

## La funzione reciproca

La funzione razionale più semplice che non è un polinomio è il reciproco $f(x) = \frac1x$, con dominio $x \ne 0$.

::: proposition prop:rfn-reciprocal (La funzione reciproca)
Sia $f(x) = \frac1x$ per $x \ne 0$.

1. $f$ è dispari, e $f(f(x)) = x$ per ogni $x \ne 0$.
2. $f$ è decrescente su $(0, \infty)$ e decrescente su $(-\infty, 0)$.
3. L'immagine di $f$ è l'insieme di tutti gli $y \ne 0$.
4. Per ogni $M > 0$: se $0 < |x| < \frac1M$, allora $|f(x)| > M$, e se $|x| > M$, allora $|f(x)| < \frac1M$.
:::

::: proof
1. $f(-x) = \frac{1}{-x} = -\frac1x = -f(x)$, e $f(f(x)) = \frac{1}{1/x} = x$.

2. Sia $0 < a < b$. Allora $f(a) - f(b) = \frac1a - \frac1b = \frac{b - a}{ab} > 0$, poiché $b - a > 0$ e $ab > 0$. Quindi $f(a) > f(b)$. Per $a < b < 0$ vale lo stesso calcolo, perché anche qui $ab > 0$.

3. Il valore $\frac1x$ non è mai 0, poiché $x \cdot \frac1x = 1$. Per $y \ne 0$, il numero $x = \frac1y$ soddisfa $f(x) = y$.

4. Se $0 < |x| < \frac1M$, allora $|f(x)| = \frac{1}{|x|} > M$. Se $|x| > M$, allora $|f(x)| = \frac{1}{|x|} < \frac1M$.
:::

La parte 1 dice che $f$ è l'inversa di sé stessa (@prop:finv-self), quindi il grafico è simmetrico rispetto alla retta $y = x$. La parte 4 è il fatto principale. Vicino a 0 i valori sono grandi in modulo, e lontano da 0 sono piccoli. Il grafico sale lungo l'asse $y$ positivo, scende lungo l'asse $y$ negativo e si avvicina all'asse $x$ a entrambi gli estremi. Non incontra nessuno dei due assi. La curva è un'iperbole, e le sue due parti sono i suoi rami.

La funzione $g(x) = \frac{1}{x^2}$ si comporta allo stesso modo vicino a 0 e lontano da 0, con una differenza. È pari e positiva, quindi entrambi i rami stanno sopra l'asse $x$. La @fig:rfn-reciprocal mostra i due grafici.

::: figure fig:rfn-reciprocal {fig=s17-rfn-reciprocal width=1}
(a) Il grafico di $y = \frac1x$. Ha un ramo nel primo quadrante del piano e uno nel terzo, e la retta tratteggiata $y = x$ è un asse di simmetria. (b) Il grafico di $y = \frac{1}{x^2}$. Entrambi i rami stanno sopra l'asse $x$, e il grafico è simmetrico rispetto all'asse $y$.
:::

## Iperbole traslate

Nel Capitolo 2 abbiamo scritto $\frac{x + 1}{x - 2} = 1 + \frac{3}{x - 2}$ (@ex:tr-fraction-moved). Il suo grafico è il grafico di $\frac1x$ dilatato di 3, traslato di 2 a destra e di 1 in alto. Lo stesso vale per ogni quoziente di due polinomi di primo grado.

::: proposition prop:rfn-moebius (Un quoziente di polinomi di primo grado)
Sia $f(x) = \frac{ax + b}{cx + d}$ con $c \ne 0$, e sia $D = ad - bc$. Allora per ogni $x \ne -\frac{d}{c}$,
$$ f(x) = \frac{a}{c} - \frac{D}{c^2} \cdot \frac{1}{x + \frac{d}{c}}. $$
Se $D \ne 0$, il grafico di $f$ è il grafico di $\frac1x$, dilatato del fattore $\frac{|D|}{c^2}$, ribaltato rispetto all'asse $x$ quando $D > 0$, e traslato in modo che il suo centro sia il punto $\left(-\frac dc, \frac ac\right)$. Se $D = 0$, allora $f$ ha il valore costante $\frac ac$ sul suo dominio.
:::

::: proof
Dividiamo $ax + b$ per $cx + d$. Il quoziente è il numero $\frac ac$, e
$$ ax + b = \frac ac (cx + d) + b - \frac{ad}{c} = \frac ac (cx + d) - \frac{D}{c}. $$
Dividiamo per $cx + d = c\left(x + \frac dc\right)$:
$$ f(x) = \frac ac - \frac{D}{c} \cdot \frac{1}{c\left(x + \frac dc\right)} = \frac ac - \frac{D}{c^2} \cdot \frac{1}{x + \frac dc}. $$
Questa espressione è $A \cdot \frac{1}{x - h} + k$ con $A = -\frac{D}{c^2}$, $h = -\frac dc$ e $k = \frac ac$, e il @thm:tr-combined dà le traslazioni. Se $D = 0$, il secondo termine è 0.
:::

Il centro $\left(-\frac dc, \frac ac\right)$ è il punto in cui le due rette $x = -\frac dc$ e $y = \frac ac$ si incontrano. Per il @thm:eo-centre il grafico è simmetrico rispetto a questo punto, poiché $\frac{A}{t}$ è dispari in $t$. Il grafico si avvicina a entrambe le rette, come mostra la @fig:rfn-moved.

::: figure fig:rfn-moved {fig=s17-rfn-moved width=0.6}
Il grafico di $y = \frac{3x - 1}{x - 2} = 3 + \frac{5}{x - 2}$. È il grafico di $\frac1x$ dilatato di 5 e traslato in modo che il suo centro sia $(2, 3)$. Le rette tratteggiate $x = 2$ e $y = 3$ si intersecano nel centro.
:::

::: example ex:rfn-moebius (Tre quozienti di polinomi di primo grado)
(a) $\frac{3x - 1}{x - 2}$: qui $3x - 1 = 3(x - 2) + 5$, quindi il valore è $3 + \frac{5}{x - 2}$. Il centro è $(2, 3)$, e i rami si trovano in alto a destra e in basso a sinistra del centro, come per $\frac1x$.

(b) $\frac{x}{1 - x}$: qui $x = -(1 - x) + 1$, quindi il valore è $-1 + \frac{1}{1 - x} = -1 - \frac{1}{x - 1}$. Il centro è $(1, -1)$, e il segno meno ribalta i rami: si trovano in alto a sinistra e in basso a destra del centro.

(c) $\frac{2x + 4}{x + 2}$: qui $D = 2 \cdot 2 - 4 \cdot 1 = 0$, e infatti $2x + 4 = 2(x + 2)$. La funzione ha valore 2 per ogni $x \ne -2$. Il suo grafico è la retta $y = 2$ priva del punto $(-2, 2)$.
:::

La proposizione dà anche l'immagine. Se $D \ne 0$, il termine $\frac{1}{x + d/c}$ prende tutti i valori tranne 0 (@prop:rfn-reciprocal), quindi $f$ prende tutti i valori tranne $\frac ac$. Questa è l'immagine che abbiamo trovato nell'@ex:dom-range-fraction per $\frac{x + 1}{x - 2}$.

::: pitfall pit:rfn-decreasing (Decrescente su ogni ramo)
La funzione $\frac1x$ decresce su $(-\infty, 0)$ e su $(0, \infty)$. È sbagliato dire «$\frac1x$ è decrescente» senza specificare gli intervalli, e poi concludere da $-1 < 2$ che $\frac{1}{-1} > \frac12$. Per confrontare due valori, prima controlla che i due numeri stiano sullo stesso ramo.
:::

::: check chk:rfn-reciprocal
1. Trova il dominio naturale di $\frac{x + 3}{x^2 - 9}$, di $\frac{1}{x^2 + 2x + 2}$ e di $\frac{x^2}{x^3 - x}$.
2. Scrivi $\frac{2x + 5}{x + 1}$ nella forma $k + \frac{A}{x - h}$. Indica il centro del suo grafico e l'immagine.
3. Per quali valori di $x$ si ha $\frac{1}{x^2} > 100$? Per quali valori di $x$ si ha $\frac{1}{x^2} < 0.01$?
:::
