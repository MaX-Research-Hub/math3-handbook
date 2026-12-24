---
title: "I grafici di $y = x^2$ e $y = ax^2$"
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/01-par-basic.md
source_hash: "28d242eb"
translator: agent
reviewed_by: ""
---

Una regola che assegna un numero $y$ a ogni numero $x$ è una funzione. La regola $y = 2x + 1$ è una funzione il cui grafico è una retta. In questo capitolo la regola contiene un quadrato.

::: definition def:par-quadratic-function (Funzione quadratica)
Una **funzione quadratica** è una regola $f(x) = ax^2 + bx + c$ con numeri $a$, $b$, $c$ e $a \ne 0$. Il suo grafico è l'insieme di tutti i punti $(x, y)$ con $y = ax^2 + bx + c$.
:::

Le funzioni $f(x) = x^2$, $f(x) = -3x^2 + 1$ e $f(x) = \frac{1}{2}x^2 - x + 4$ sono quadratiche. La funzione $f(x) = 5x - 2$ non è quadratica, perché $a = 0$. La funzione $f(x) = x^3$ non è quadratica neppure lei. Scriviamo $f(2)$ per il valore in $x = 2$: per $f(x) = x^2 - x$, $f(2) = 4 - 2 = 2$.

## Il grafico di $y = x^2$

Cominciamo dal caso più semplice. Una tabella dà alcuni punti.

| $x$ | $-3$ | $-2$ | $-1$ | $-\frac{1}{2}$ | $0$ | $\frac{1}{2}$ | $1$ | $2$ | $3$ |
|---|---|---|---|---|---|---|---|---|---|
| $y = x^2$ | 9 | 4 | 1 | $\frac{1}{4}$ | 0 | $\frac{1}{4}$ | 1 | 4 | 9 |

Tracciamo i punti e li uniamo con una curva liscia (@fig:par-table). Vicino a $x = 0$ i valori di $x^2$ sono piccoli: $0.1^2 = 0.01$ e $0.01^2 = 0.0001$. Perciò la curva è piatta in fondo. Non ha uno spigolo vivo come la lettera V.

::: figure fig:par-table {fig=s15-par-table width=0.7}
I punti della tabella e il grafico di $y = x^2$ che li attraversa. Il grafico è simmetrico rispetto all'asse $y$ e il suo punto più basso è l'origine. I segmenti tratteggiati uniscono i punti $(-2, 4)$ e $(2, 4)$, e $(-1, 1)$ e $(1, 1)$.
:::

La tabella mostra tre fatti. Li dimostriamo per ogni $x$, non solo per i punti della tabella.

::: proposition prop:par-square-graph (Il grafico di $y = x^2$)
1. Per ogni $x$, $x^2 \ge 0$, e $x^2 = 0$ solo per $x = 0$. Perciò $(0, 0)$ è il punto più basso del grafico.
2. Se $(x, y)$ sta sul grafico, allora anche $(-x, y)$ sta sul grafico. Perciò il grafico è la propria immagine simmetrica rispetto all'asse $y$.
3. Se $0 \le u < v$, allora $u^2 < v^2$. Perciò a destra dell'asse $y$ il grafico sale, e a sinistra scende.
:::

::: proof
1. Un quadrato non è mai negativo, e un prodotto di due numeri diversi da 0 non è 0.

2. Se $y = x^2$, allora $(-x)^2 = x^2 = y$. Perciò il punto $(-x, y)$ soddisfa l'equazione.

3. Abbiamo $v^2 - u^2 = (v - u)(v + u)$ per la differenza di quadrati (Capitolo 4). Qui $v - u > 0$ e $v + u > 0$, perché $v > u \ge 0$. Perciò il prodotto è positivo e $v^2 > u^2$. Per il punto 2, i valori a sinistra dell'asse $y$ sono le immagini simmetriche di quelli a destra, quindi lì il grafico scende al crescere di $x$.
:::

Il punto 3 dice anche che il grafico non torna mai piatto. I valori crescono sempre più in fretta: da $x = 1$ a $x = 2$ il valore cresce di 3, da $x = 2$ a $x = 3$ di 5, e da $x = 3$ a $x = 4$ di 7.

## Parabola, vertice e asse

::: definition def:par-parabola (Parabola)
Il grafico di una funzione quadratica è una **parabola**.
:::

::: definition def:par-vertex (Vertice e asse)
Il punto più basso o più alto di una parabola è il suo **vertice**. La retta verticale per il vertice è l'**asse di simmetria** della parabola.
:::

Per $y = x^2$ il vertice è $(0, 0)$ e l'asse di simmetria è l'asse $y$, la retta $x = 0$. La Sezione 3 mostra che ogni parabola ha un vertice e che ogni parabola è la propria immagine simmetrica rispetto al suo asse di simmetria.

La parola *parabola* è greca. I geometri greci scoprirono la curva come sezione di un cono, e Apollonio di Perga, intorno al 200 a.C., le diede il nome che usiamo ancora [@heath1921].

## Il grafico di $y = ax^2$

Ora moltiplichiamo per un numero $a \ne 0$. Ogni valore di $x^2$ viene moltiplicato per $a$:

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
|---|---|---|---|---|---|
| $y = x^2$ | 4 | 1 | 0 | 1 | 4 |
| $y = 2x^2$ | 8 | 2 | 0 | 2 | 8 |
| $y = \frac{1}{2}x^2$ | 2 | $\frac{1}{2}$ | 0 | $\frac{1}{2}$ | 2 |
| $y = -x^2$ | $-4$ | $-1$ | 0 | $-1$ | $-4$ |

Il grafico di $y = 2x^2$ è alto il doppio di $y = x^2$ per ogni $x$, quindi sembra più stretto. Il grafico di $y = \frac{1}{2}x^2$ è alto la metà, quindi sembra più largo. Il grafico di $y = -x^2$ è l'immagine simmetrica di $y = x^2$ rispetto all'asse $x$: ha la concavità rivolta verso il basso (@fig:par-family).

::: figure fig:par-family {fig=s15-par-family width=0.8}
I grafici di $y = \frac{1}{2}x^2$, $y = x^2$, $y = 2x^2$ e $y = -x^2$. Tutti hanno il vertice $(0, 0)$ e l'asse $x = 0$. Con $a$ positivo, un $a$ più grande dà un grafico più stretto. Il grafico di $y = -x^2$ è l'immagine simmetrica di $y = x^2$ rispetto all'asse $x$.
:::

::: proposition prop:par-ax2 (Il grafico di $y = ax^2$)
Sia $a \ne 0$. Il grafico di $y = ax^2$ ha vertice $(0, 0)$ e asse di simmetria $x = 0$.

1. Se $a > 0$, la parabola ha la concavità rivolta verso l'alto: $(0, 0)$ è il suo punto più basso.
2. Se $a < 0$, la parabola ha la concavità rivolta verso il basso: $(0, 0)$ è il suo punto più alto.
3. Se $0 < a < a'$, allora $ax^2 < a'x^2$ per ogni $x \ne 0$: il grafico di $y = a'x^2$ sta sopra quello di $y = ax^2$, tranne nel vertice.
:::

::: proof
Per ogni $x$, $(-x)^2 = x^2$, quindi $a(-x)^2 = ax^2$, e il grafico è simmetrico rispetto a $x = 0$.

1. Se $a > 0$ e $x \ne 0$, allora $ax^2 > 0$, perché $x^2 > 0$. In $x = 0$ il valore è 0. Perciò 0 è il valore minimo, assunto solo in $x = 0$.

2. Se $a < 0$ e $x \ne 0$, allora $ax^2 < 0$. Perciò 0 è il valore massimo, assunto solo in $x = 0$.

3. Per $x \ne 0$, $a'x^2 - ax^2 = (a' - a)x^2$. Entrambi i fattori sono positivi, quindi la differenza è positiva.
:::

Perciò il segno di $a$ dice da che parte è rivolta la concavità, e la grandezza di $a$ dice quanto è larga la parabola. Per $a < 0$ vale lo stesso con $\lvert a \rvert$: il grafico di $y = -2x^2$ è l'immagine simmetrica di $y = 2x^2$, ed è più stretto di $y = -x^2$.

::: pitfall pit:par-minus-square
Il grafico di $y = -x^2$ non è il grafico di $y = (-x)^2$. Il primo significa $-(x^2)$: in $x = 3$ il suo valore è $-9$. Il secondo è $(-x)^2 = x^2$: in $x = 3$ il suo valore è $9$. Il grafico di $y = (-x)^2$ è il grafico di $y = x^2$.
:::

::: pitfall pit:par-not-semicircle
Una parabola non è una semicirconferenza. Una semicirconferenza è verticale alle due estremità, mentre una parabola sale all'infinito e non diventa mai verticale. Lontano dal vertice, i due rami di $y = x^2$ sono ripidi ma pur sempre curvi.
:::

::: check chk:par-basic
1. Quali funzioni sono quadratiche? Indica $a$, $b$ e $c$ per quelle che lo sono. (a) $f(x) = 3 - x^2$ (b) $f(x) = (x + 1)^2 - x^2$ (c) $f(x) = x(2x - 5)$.
2. Costruisci una tabella di $y = -\frac{1}{2}x^2$ per $x = -4, -2, 0, 2, 4$. La parabola ha la concavità rivolta verso l'alto o verso il basso?
3. Ordina dal grafico più stretto al massimo largo: $y = 3x^2$, $y = \frac{1}{3}x^2$, $y = -x^2$.
4. Il punto $(-5, 50)$ sta sul grafico di $y = 2x^2$? Quale altro punto con ordinata 50 ci sta?
:::
