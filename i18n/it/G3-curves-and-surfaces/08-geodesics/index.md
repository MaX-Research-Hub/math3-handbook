---
title: "Geodetiche"
source: content/G3-curves-and-surfaces/08-geodesics/index.md
source_hash: "85805326"
translator: agent
reviewed_by: ""
---

Su un piano le rette sono i cammini più brevi, e un'automobile con il volante dritto ne segue una. Su una superficie curva non esistono rette, ma la seconda descrizione ha ancora senso. Se l'accelerazione di una curva non ha una parte lungo la superficie, la curva non sterza dal punto di vista della superficie. Una curva così è una geodetica. Le circonferenze massime di una sfera sono geodetiche, e lo sono anche le eliche di un cilindro. La @fig:geo-opening mostra geodetiche di un toro, tutte dallo stesso punto.

::: figure fig:geo-opening {fig=g3-geo-opening width=1.0}
Dodici geodetiche del toro con $A = 2$ e $R = 0.8$, di lunghezza $4.5$, dal punto $\mathbf{p} = \mathbf{x}(0, 0.6)$ in direzioni a distanza angolare uguale. Alcune passano sopra il tubo, altre attorno all'esterno e altre attraverso il foro. Il computer le ha trovate dalle equazioni delle geodetiche, come nella @sec:geo-numeric.
:::

La parte tangente della derivata di un campo vettoriale lungo una curva è la derivata covariante. La sua formula usa solo i simboli di Christoffel del Capitolo 7, quindi è intrinseca. Con questa derivata trasportiamo un vettore tangente lungo una curva senza farlo ruotare, e scopriamo che un vettore trasportato lungo una curva chiusa può tornare diverso da come è partito. Le geodetiche sono le curve la cui velocità viene trasportata in questo modo. Per ogni punto passa esattamente una geodetica in ogni direzione, e su una superficie di rotazione la relazione di Clairaut dà un integrale primo delle loro equazioni. Le geodetiche uscenti da un punto danno l'applicazione esponenziale e le coordinate polari geodetiche, in cui $E = 1$ e $F = 0$. Con queste coordinate dimostriamo che le geodetiche sono i cammini più brevi tra punti vicini. La curvatura gaussiana misura di quanto una piccola circonferenza geodetica è più corta di una circonferenza del piano, e una superficie con $K = 0$ è localmente isometrica al piano.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la derivata covariante di un campo tangente lungo una curva con i simboli di Christoffel, e trasportare un vettore lungo una curva;
- scomporre la curvatura di una curva su una superficie in curvatura geodetica e curvatura normale, e calcolare la curvatura geodetica con la formula di Liouville;
- scrivere le equazioni delle geodetiche in una carta, dimostrare che le geodetiche esistono e sono uniche, e trovare le geodetiche del piano, della sfera e del cilindro;
- usare la relazione di Clairaut per descrivere le geodetiche di una superficie di rotazione;
- definire l'applicazione esponenziale e le coordinate polari geodetiche, e dimostrare il lemma di Gauss;
- dimostrare che le geodetiche sono localmente i cammini più brevi, e che i cammini più brevi sono geodetiche;
- mettere in relazione la curvatura gaussiana con la lunghezza delle piccole circonferenze geodetiche e con l'area dei loro dischi, e dimostrare che $K = 0$ rende una superficie localmente isometrica al piano;
- calcolare geodetiche, trovare con il metodo di tiro una geodetica tra due punti, e trasportare vettori con il metodo di Runge-Kutta.

## Che cosa ti serve

Ti servono la prima forma fondamentale, le lunghezze delle curve e le isometrie locali (@def:ffm-first-fundamental-form, @def:ffm-length, @thm:ffm-isometry-criterion) del Capitolo 4, e la curvatura normale (@def:gmap-normal-curvature) del Capitolo 5. Dal Capitolo 7 ti servono i simboli di Christoffel (@def:egr-christoffel, @prop:egr-christoffel-formulas), la curvatura in coordinate ortogonali (@thm:egr-orthogonal) e le superfici astratte (@def:egr-abstract-metric). Dal Capitolo 1 ti serve il teorema di Picard-Lindelöf per i sistemi (@thm:scv-picard-lindelof) e per i sistemi lineari (@thm:scv-linear-ode), e dal Capitolo 3 il teorema della funzione inversa sulle superfici (@thm:rsf-inverse-function). Da N2 ti servono le [[surface-of-revolution|superfici di rotazione]], la [[arc-length|lunghezza d'arco]] e il [[frenet-frame|triedro di Frenet]], e da N1 il [[newton-method|metodo di Newton]].
