---
title: Il principio delle contrazioni e i suoi usi
source: content/N3-real-analysis/08-contractions/index.md
source_hash: "60a9647f"
translator: agent
reviewed_by: ""
---

Molte equazioni dell'analisi hanno la forma $x = f(x)$, dove l'incognita $x$ è un numero, un vettore, una funzione o un insieme. Una soluzione è un punto fisso di $f$. Se $f$ avvicina i punti di un fattore fisso, un metodo semplice trova la soluzione: parti da un punto qualsiasi e applica $f$ più e più volte. Nella @fig:cmap-opening le iterate del coseno su $[0, 1]$ descrivono una spirale e convergono all'unico punto in cui il grafico incontra la diagonale.

::: figure fig:cmap-opening {fig=n3-cmap-opening width=0.6}
Le iterate $x_{n+1} = \cos x_n$ a partire da $x_0 = 0$. Un passo verticale va da $x_n$ al grafico, e un passo orizzontale torna alla diagonale, nel punto $x_{n+1}$. I passi si riducono di un fattore al più $\sin 1 \approx 0.84$, e la spirale si chiude sul punto fisso $p \approx 0.739$.
:::

N1 ha dimostrato questo metodo su un intervallo chiuso. La dimostrazione usava solo la distanza e la completezza della retta, quindi funziona in ogni spazio metrico completo. Questo è il principio delle contrazioni di Banach. Il capitolo lo dimostra con due stime dell'errore e poi lo applica negli spazi completi dei capitoli precedenti.

In uno spazio di Banach di operatori il principio dà la serie di Neumann, che inverte $I - T$ quando $T$ è piccolo, e in $\mathbb{R}^n$ dà l'iterazione di Jacobi per sistemi lineari. In $C[a, b]$ risolve le equazioni integrali e con esse il problema di Cauchy $y' = f(t, y)$, $y(a) = y_0$. Una norma pesata rende l'operatore integrale una contrazione su tutto l'intervallo, quindi la soluzione esiste ovunque $f$ sia lipschitziana rispetto a $y$. Le stesse stime mostrano che la soluzione dipende continuamente dai dati.

L'ultima applicazione riguarda gli insiemi. Gli insiemi compatti non vuoti di uno spazio completo formano uno spazio completo, con la distanza di Hausdorff. Una famiglia finita di contrazioni agisce su questo spazio come una sola contrazione, e il suo punto fisso è un frattale come l'insieme di Cantor, il triangolo di Sierpiński o una felce. Il capitolo si conclude con punti fissi che derivano dalla compattezza e dalla connessione, e non da una contrazione.

## Obiettivi

Dopo questo capitolo saprai:

- verificare che un'applicazione è una contrazione e trovare il suo punto fisso per iterazione, con una stima a priori o a posteriori dell'errore;
- invertire $I - T$ con la serie di Neumann e risolvere un sistema lineare a dominanza diagonale con l'iterazione di Jacobi;
- risolvere equazioni integrali di Fredholm e di Volterra per iterazione;
- dimostrare il teorema di Picard-Lindelöf su un intervallo intero con una norma pesata e stimare l'effetto di una variazione dei dati;
- calcolare distanze di Hausdorff e trovare l'attrattore di un sistema di funzioni iterate;
- disegnare un attrattore con un programma, con il gioco del caos e per iterazione di insiemi.

## Prerequisiti

Dal Capitolo 3 servono gli spazi completi e i passi geometrici di una successione di Cauchy (@def:cmpl-complete, @prop:cmpl-geometric-steps, @thm:cmpl-closed-subspace). Dai Capitoli 4 e 5 servono gli insiemi compatti, la totale limitatezza e le applicazioni lipschitziane (@def:cpt-compact, @cor:cpt-closed-totally-bounded, @thm:mcont-compact-image, @def:mcont-lipschitz). Dal Capitolo 7 servono gli spazi di Banach, lo spazio $L(V)$ e gli operatori integrali (@def:nsp-banach-space, @thm:nsp-ck-banach, @thm:nsp-absolute-series, @thm:nsp-bounded-continuous, @sec:nsp-operators). Da N1 servono i punti fissi su un intervallo, la regola dei trapezi e il problema di Cauchy con la disuguaglianza di Grönwall (@thm:contraction-fixed-point, @thm:trapezoidal-error, @thm:picard-lindelof, @thm:gronwall).
