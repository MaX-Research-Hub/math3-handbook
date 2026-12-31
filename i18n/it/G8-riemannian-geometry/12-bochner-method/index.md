---
title: "Il metodo di Bochner: forme armoniche e campi di Killing"
source: content/G8-riemannian-geometry/12-bochner-method/index.md
source_hash: "690e6d68"
translator: agent
reviewed_by: ""
---

In questo capitolo $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$, quindi la sfera unitaria ha curvatura $+1$. Sul toro piatto la forma $dx$ è chiusa e ha lunghezza $1$ in ogni punto. Su una superficie di genere $2$ ogni $1$-forma ha uno zero, in ogni metrica (@fig:boch-opening).

::: figure fig:boch-opening {fig=g8-boch-opening width=1.0}
Curve di livello di $1$-forme armoniche $\omega$: $\omega(v) = 0$ per ogni vettore tangente $v$ a una curva. (a) La forma $2 \, dx + dy$ sul toro piatto. I lati opposti del quadrato sono incollati. (b) Una superficie di genere $2$ in $\mathbb{R}^3$, vista dall'alto. La metà inferiore è l'immagine speculare. Vicino al punto di intersezione le curve formano una sella: lì $\omega = 0$. Il secondo zero sta sotto.
:::

Le forme armoniche sono le forme chiuse minime nella loro classe. Il metodo di Bochner calcola la derivata seconda della loro lunghezza. La risposta contiene la curvatura di Ricci. Se $\operatorname{Ric} \ge 0$ su una varietà compatta, allora ogni $1$-forma armonica ha lunghezza costante e ce ne sono al più $n$ linearmente indipendenti. Quindi la curvatura limita il primo numero di Betti, che appartiene alla topologia. Lo stesso metodo tratta i campi di Killing per $\operatorname{Ric} \le 0$ e dà una minorazione per il primo autovalore dell'operatore di Laplace.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare $\delta\omega$ e $\Delta_H\omega$ e stabilire se una forma è armonica;
- dimostrare che una classe di forme chiuse contiene al più una forma armonica e che questa è la minima;
- ricavare la formula di Weitzenböck e la formula di Bochner;
- limitare $b_1$ per $\operatorname{Ric} \ge 0$ e usare questo limite per escludere metriche di questo tipo;
- dimostrare che il gruppo delle isometrie di una varietà compatta con $\operatorname{Ric} < 0$ è finito;
- dimostrare la disuguaglianza di Lichnerowicz e il caso di uguaglianza;
- calcolare primi autovalori e forme armoniche con un programma.

## Prerequisiti

Capitolo 2: la divergenza (@prop:lcc-divergence), l'[[riemannian-hessian|hessiana]] e l'equazione di Killing (@prop:lcc-killing). Capitolo 4: la [[ricci-curvature|curvatura di Ricci]] e l'operatore di [[curvature-operator|curvatura]]. Capitolo 5: i [[jacobi-field|campi di Jacobi]]. Capitolo 6: il gruppo delle isometrie (@prop:hori-isometry-compact). Capitolo 10: il teorema di Killing e Hopf (@thm:scc-killing-hopf). G4: la [[exterior-derivative-on-manifold|derivata esterna]] e la [[de-rham-cohomology|coomologia di de Rham]]. A2: l'[[hodge-star|stella di Hodge]].
