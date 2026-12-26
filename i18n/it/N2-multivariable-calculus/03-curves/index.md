---
title: Curve
source: content/N2-multivariable-calculus/03-curves/index.md
source_hash: "c34b7c6e"
translator: agent
reviewed_by: ""
---

Un satellite si muove lungo la propria orbita, una penna scorre su una pagina e una particella in un campo si muove nello spazio. A ogni istante $t$ il punto mobile occupa una posizione $\boldsymbol{\gamma}(t)$ in $\mathbb{R}^2$ o $\mathbb{R}^3$. L'applicazione $t \mapsto \boldsymbol{\gamma}(t)$ è una curva e la sua derivata è la velocità del punto. Dalla velocità si ottiene la lunghezza del percorso, e dalla variazione della direzione si ottiene quanto il percorso si curva. La @fig:cur-curve-velocity mostra una curva con la sua velocità in alcuni istanti.

::: figure fig:cur-curve-velocity {fig=n2-curve-velocity width=0.7}
La curva $\boldsymbol{\gamma}(t) = (t^2, t^3 - t)$ per $-1.4 \le t \le 1.4$, con la sua velocità $\boldsymbol{\gamma}'(t) = (2t, 3t^2 - 1)$ disegnata come freccia in cinque istanti. La curva passa per il punto $(1, 0)$ due volte, a $t = -1$ e a $t = 1$, con due velocità diverse.
:::

Questo capitolo riguarda le funzioni di una variabile a valori in $\mathbb{R}^n$. La maggior parte del lavoro si fa coordinata per coordinata con l'analisi di N1, e la norma del Capitolo 1 ricompone le coordinate. Definiamo la lunghezza di una curva come l'estremo superiore delle lunghezze dei poligoni inscritti in essa. Per una curva a derivata continua, dimostriamo che la lunghezza è l'integrale della velocità scalare. Misuriamo poi la curvatura di una curva e la torsione di una curva nello spazio. L'ultima sezione chiude un cerchio con N1. Il parametro $t$ del punto $(\cos t, \sin t)$ è la lunghezza dell'arco da $(1, 0)$, quindi il numero $\pi$ di N1 è metà della lunghezza della circonferenza unitaria.

## Obiettivi

Dopo questo capitolo sai:

- calcolare la velocità, la velocità scalare e la retta tangente di una curva parametrizzata, e stabilire se è regolare;
- calcolare la lunghezza di una curva con l'integrale della sua velocità scalare, e spiegare perché la definizione tramite poligoni inscritti dà questo integrale;
- parametrizzare una curva regolare per lunghezza d'arco;
- calcolare la curvatura di curve piane e spaziali, la circonferenza osculatrice, il triedro di Frenet e la torsione.

## Prerequisiti

Da N1 servono la derivata e la regola della catena (@def:derivative, @thm:chain-rule), la derivata della funzione inversa (@thm:inverse-derivative), l'integrale di Riemann e le sue somme (@def:riemann-integral, @thm:riemann-sums-converge), e il teorema fondamentale del calcolo (@thm:ftc-first, @thm:ftc-second). L'ultima sezione usa il seno, il coseno e il numero $\pi$ di N1 (@def:sin, @def:cos, @def:pi).

Da A1 serve il prodotto vettoriale (@def:cross-product). Dal Capitolo 1 servono la norma e la disuguaglianza di Cauchy-Schwarz (@def:euclidean-norm, @eq:rn-cauchy-schwarz), e dal Capitolo 2 la continuità uniforme delle funzioni continue su un intervallo chiuso (@thm:uniform-continuity-rn).
