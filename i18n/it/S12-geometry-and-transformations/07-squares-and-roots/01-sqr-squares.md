---
title: I quadrati
source: content/S12-geometry-and-transformations/07-squares-and-roots/01-sqr-squares.md
source_hash: "d40648b5"
translator: agent
reviewed_by: ""
---

Il quadrato di un numero $x$ è $x^2 = x \cdot x$, la potenza di $x$ con esponente 2. Il nome viene dalla geometria. Un quadrato di lato $s$ ha area $s \cdot s = s^2$. La @fig:sqr-area mostra i quadrati di lato da 1 a 5, divisi in quadratini. Un quadrato di lato 4 ha 4 righe di 4 quadratini, quindi la sua area è $4^2 = 16$.

::: figure fig:sqr-area {fig=s12-sqr-area width=0.85}
I quadrati di lato 1, 2, 3, 4 e 5. Un quadrato di lato $n$ ha $n$ righe di $n$ quadratini, quindi la sua area è $n^2$.
:::

I quadrati dei numeri interi sono i quadrati perfetti $0, 1, 4, 9, 16, 25, 36$ e così via. Li usi in ogni sezione di questo capitolo, quindi è utile conoscerli. La tabella dà i quadrati da $11^2$ a $20^2$.

| $n$ | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $n^2$ | 121 | 144 | 169 | 196 | 225 | 256 | 289 | 324 | 361 | 400 |

Due fatti allungano la tabella senza fatica. Primo, $(10n)^2 = 100\, n^2$, quindi $30^2 = 900$ e $120^2 = 14\,400$. Secondo, $\left(\frac{n}{10}\right)^2 = \frac{n^2}{100}$, quindi $1.3^2 = 1.69$ e $0.7^2 = 0.49$. Se un numero ha uno zero in più, il suo quadrato ne ha due in più.

## Quadrati di numeri negativi

Anche un numero negativo ha un quadrato. Per la regola dei segni, il prodotto di due numeri negativi è positivo, quindi $(-3)^2 = (-3) \cdot (-3) = 9$. Attenzione alle parentesi: $-3^2$ significa $-(3^2) = -9$, perché la potenza viene prima del segno meno.

::: proposition prop:sqr-square-nonneg (Nessun quadrato è negativo)
Per ogni numero $x$, $x^2 \ge 0$. Inoltre $x^2 = 0$ solo per $x = 0$.
:::

::: proof
Se $x > 0$, allora $x \cdot x$ è un prodotto di due numeri positivi, quindi è positivo. Se $x < 0$, allora $x \cdot x$ è un prodotto di due numeri negativi, quindi è positivo anch'esso. Se $x = 0$, allora $x^2 = 0 \cdot 0 = 0$.
:::

Un numero e il suo opposto hanno lo stesso quadrato, perché $(-x)^2 = (-x) \cdot (-x) = x \cdot x = x^2$. La @fig:sqr-negative mostra l'elevamento al quadrato come frecce da una retta dei numeri all'altra. Le frecce da $-3$ e da $3$ arrivano allo stesso punto, 9.

::: figure fig:sqr-negative {fig=s12-sqr-negative width=0.85}
Ogni numero $x$ sulla retta superiore va al suo quadrato $x^2$ sulla retta inferiore. Le frecce da $-3$ e $3$ arrivano a 9, e le frecce da $-2$ e $2$ arrivano a 4. Nessuna freccia arriva a sinistra di 0.
:::

## Quadrati di frazioni e decimali

Per elevare al quadrato una frazione, eleva al quadrato numeratore e denominatore: $\left(\frac{p}{q}\right)^2 = \frac{p}{q} \cdot \frac{p}{q} = \frac{p^2}{q^2}$. La @fig:sqr-fraction lo mostra con le aree. In (a), un quadrato unitario è diviso in 3 righe di 3 parti uguali. Il quadrato di lato $\frac{2}{3}$ copre 2 righe di 2 parti, cioè 4 delle 9 parti. Quindi $\left(\frac{2}{3}\right)^2 = \frac{4}{9}$.

::: figure fig:sqr-fraction {fig=s12-sqr-fraction width=0.7}
(a) Il quadrato di lato $\frac{2}{3}$ copre 4 delle 9 parti del quadrato unitario. (b) Il quadrato di lato $0.3$ copre 9 delle 100 parti del quadrato unitario.
:::

Un decimale è una frazione con denominatore 10, 100 o 1000. Nella @fig:sqr-fraction (b), il lato è $0.3 = \frac{3}{10}$, quindi l'area è $\frac{9}{100} = 0.09$. Il quadrato ha il doppio delle cifre decimali del numero.

::: example ex:sqr-squares (Quadrati di frazioni e decimali)
$$
\left(\frac{3}{4}\right)^2 = \frac{9}{16}, \qquad \left(-\frac{5}{2}\right)^2 = \frac{25}{4}, \qquad 0.4^2 = 0.16, \qquad 1.2^2 = 1.44, \qquad 0.05^2 = 0.0025.
$$
:::

::: pitfall pit:sqr-decimal (Il quadrato di 0.3 non è 0.9)
Spesso si scrive $0.3^2 = 0.9$. Ma $0.9$ è $3 \cdot 0.3$, non $0.3 \cdot 0.3$. La @fig:sqr-fraction (b) mostra che il quadrato di lato $0.3$ copre solo 9 parti piccole su 100. Per un numero tra 0 e 1, il quadrato è più piccolo del numero.
:::

L'ultima frase del riquadro è vera per ogni numero $x$ con $0 < x < 1$. Moltiplica entrambi i membri di $x < 1$ per il numero positivo $x$. Ottieni $x \cdot x < x \cdot 1$, cioè $x^2 < x$. Per $x > 1$, lo stesso passo dà $x^2 > x$.

## Un numero più grande ha un quadrato più grande

Per i numeri che sono 0 o positivi, l'ordine dei quadrati è l'ordine dei numeri. Questo fatto è alla base dell'intero capitolo.

::: proposition prop:sqr-order (I quadrati conservano l'ordine)
Sia $0 \le x < y$. Allora $x^2 < y^2$.
:::

La @fig:sqr-bigger mostra il motivo. Il quadrato di lato $y$ contiene il quadrato di lato $x$, e avanza una striscia. La striscia ha area maggiore di 0. La dimostrazione dice la stessa cosa con i numeri.

::: figure fig:sqr-bigger {fig=s12-sqr-bigger width=0.4}
Il quadrato di lato $y$ è il quadrato di lato $x$ più una striscia, quindi $y^2$ è più grande di $x^2$.
:::

::: proof
Moltiplichiamo entrambi i membri di $x < y$ per il numero $x \ge 0$. Otteniamo $x \cdot x \le x \cdot y$. Il segno è $\le$ e non $<$, perché $x$ può essere 0. Inoltre $y > 0$, perché $y > x \ge 0$. Moltiplichiamo entrambi i membri di $x < y$ per $y$. Otteniamo $x \cdot y < y \cdot y$. Mettiamo insieme i due risultati:
$$
x^2 = x \cdot x \le x \cdot y < y \cdot y = y^2.
$$
Quindi $x^2 < y^2$.
:::

La condizione $0 \le x$ è necessaria. Per $x = -5$ e $y = 2$, si ha $x < y$, ma $x^2 = 25$ è più grande di $y^2 = 4$.

::: check chk:sqr-squares
1. Calcola $(-6)^2$, $-6^2$, $\left(\frac{2}{5}\right)^2$ e $0.6^2$.
2. Quali due numeri hanno quadrato 64?
3. $0.1^2$ è maggiore o minore di $0.1$? Spiega senza calcolatrice.
4. Senza calcolare, di' qual è più grande: $3.9^2$ o $4.1^2$. Quale risultato di questa sezione hai usato?
:::
