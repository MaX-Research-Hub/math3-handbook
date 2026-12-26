---
title: Sistemi hamiltoniani e applicazioni che conservano l'area
source: content/N10-dynamical-systems/12-area-preserving/index.md
source_hash: "f0975802"
translator: agent
reviewed_by: ""
---

Un rotore che gira senza attrito e riceve un colpo a ogni istante intero è il sistema meccanico più semplice il cui moto non è regolare. Se $\theta$ è il suo angolo e $r$ la sua velocità dopo un colpo, un periodo manda $(\theta, r)$ in $(\theta + r + K \sin\theta, \ r + K \sin\theta)$, dove $K$ misura l'intensità dei colpi. La @fig:apm-opening mostra le orbite di questa applicazione per $K = 0.97$.

::: figure fig:apm-opening {fig=n10-apm-opening panels=1 width=1.0}
L'applicazione $(\theta, r) \mapsto (\theta + r + K\sin\theta, \ r + K\sin\theta)$ con $K = 0.97$ sul quadrato $[0, 2\pi)^2$, con le due coordinate modulo $2\pi$. Delle $30$ orbite di $800$ passi che partono dalle rette $\theta = 0$ e $\theta = \pi$, le $18$ regolari sono scure. Formano anelli chiusi attorno a $(\pi, 0)$, catene di isole e poche curve che attraversano il quadrato. Le celle chiare sono quelle visitate da un'orbita di $10^5$ passi da $(0.001, 0.001)$. La curva in colore è un'orbita periodica di tipo $377/610$ che passa per $\theta = \pi$, vicina a una curva lungo la quale l'applicazione ruota i punti di $(\sqrt5 - 1)/2$ giri.
:::

Nella figura ci sono tre tipi di orbite. Alcune riempiono curve chiuse che compiono un giro attorno al quadrato, e lungo la curva l'applicazione sposta i punti come una rotazione della circonferenza. Altre riempiono piccoli anelli in catene di isole. Le altre vagano in un mare in cui nessuna curva le trattiene. Nessun disco di punti iniziali si stringe attorno a un punto fisso, poiché l'applicazione conserva l'area, come ogni applicazione che viene da un sistema meccanico senza attrito. Questo capitolo spiega perché applicazioni di questo tipo conservano l'area, che cosa vieta questa proprietà e che cosa permette.

Dopo le matrici simplettiche e la ricorrenza, il capitolo tratta le applicazioni a torsione e le loro curve invarianti, poi i biliardi, e alla fine torna al mare caotico.

## Obiettivi

Dopo questo capitolo potrai:

- spiegare perché le applicazioni al tempo $t$ e le applicazioni di Poincaré di un sistema hamiltoniano conservano l'area, e dimostrarlo per una sezione di un sistema con due gradi di libertà;
- verificare se una matrice è simplettica, accoppiare i suoi autovalori e classificare un punto fisso di un'applicazione che conserva l'area con la sua traccia;
- dimostrare il teorema di ricorrenza di Poincaré con il contenuto di Jordan, e dedurne che un'applicazione che conserva l'area non ha punti fissi attrattivi;
- scrivere un'applicazione a torsione con una funzione generatrice, trovare le sue orbite periodiche come punti critici di una somma e calcolare il residuo di Greene;
- enunciare il teorema di Poincaré-Birkhoff e il teorema di Kolmogorov, Arnold e Moser, con la condizione diofantea;
- calcolare l'applicazione del biliardo di un tavolo convesso, dimostrare che conserva l'area, trovare le sue orbite di periodo $2$ e trovare le caustiche dell'ellisse.

## Prerequisiti

N4, Capitolo 4, dà la formula di Liouville e i flussi che conservano il volume (@thm:dep-liouville, @prop:dep-volume), e N4, Capitolo 10, i sistemi hamiltoniani (@def:lyap-hamiltonian). N2, Capitoli 10 e 11, dà il contenuto di Jordan e il cambio di variabili (@def:jordan-measurable, @prop:volume-additive, @thm:change-of-variables). A2, Capitolo 10, dà le forme alternanti e le basi simplettiche (@thm:form-symplectic-basis). Da questo libro servono le applicazioni di Poincaré (@thm:orb-poincare-map), i punti fissi iperbolici (@def:hgr-hyperbolic-fixed-point), i punti omoclinici e il teorema di Melnikov (@def:stm-homoclinic-point, @thm:stm-melnikov), i numeri di rotazione (@def:rotn-rotation-number) e il teorema di Smale e Birkhoff (@thm:hors-smale-birkhoff).
