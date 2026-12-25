---
title: "Equilibri e linearizzazione"
source: content/N4-ordinary-differential-equations/09-linearization/index.md
source_hash: "7f5cced9"
translator: agent
reviewed_by: ""
---

Un pendolo con attrito ha due posizioni di riposo: appeso verso il basso, oppure in equilibrio, esattamente in verticale verso l'alto. Intorno al primo, ogni moto oscilla con ampiezza sempre minore fino a fermarsi. Intorno al secondo, quasi ogni moto si allontana, e solo un insieme sottile di moti sale esattamente fino in cima. La @fig:lzn-opening mostra entrambe le situazioni nel piano delle fasi, accanto ai sistemi lineari del Capitolo 2 che la derivata del campo dà in ogni posizione di riposo. Vicino a ciascuna di queste le due immagini coincidono. In questo capitolo rendiamo precisa questa coincidenza e troviamo dove viene meno.

::: figure fig:lzn-opening {fig=n4-lzn-opening width=1.0}
Il pendolo smorzato $x_1' = x_2$, $x_2' = -\sin x_1 - x_2/2$. A sinistra: orbite nella finestra $|x_1| \le 4.4$, $|x_2| \le 2.6$. Gli equilibri $(0, 0)$ e $(\pm 2\pi, 0)$ attraggono le orbite vicine. Per i punti di sella $(\pm\pi, 0)$ (cerchi vuoti) passano le curve dei punti che tendono alla sella (linea continua) e dei punti che ne provengono (linea tratteggiata). Al centro: il sistema lineare in $(0, 0)$, un fuoco stabile. A destra: il sistema lineare in $(\pi, 0)$, una sella con le sue due rette degli autovettori.
:::

I sistemi lineari del Capitolo 2 si risolvono con l'esponenziale $e^{tA}$, e i loro ritratti di fase rientrano in pochi tipi. Un sistema non lineare $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ si risolve di rado, ma in un equilibrio $\mathbf{p}$ la matrice jacobiana $A = D\mathbf{f}(\mathbf{p})$ dà un sistema lineare, la linearizzazione. La derivata del flusso in $\mathbf{p}$ è $e^{tA}$. Se tutti gli autovalori di $A$ hanno parte reale negativa, allora $\mathbf{p}$ attrae ogni soluzione vicina con rapidità esponenziale. Lo dimostriamo con una norma adattata ad $A$. Se nessun autovalore sta sull'asse immaginario, l'equilibrio è iperbolico. Il teorema di Hartman e Grobman afferma allora che intorno a $\mathbf{p}$ il flusso è il flusso lineare visto attraverso un cambiamento continuo di coordinate. Il teorema della varietà stabile afferma che i punti che tendono a una sella formano una curva o una superficie liscia, tangente agli autovettori stabili. Lo dimostriamo per una sella piana con una contrazione, e un programma la calcola. Quando un autovalore sta sull'asse immaginario, la linearizzazione non decide: un centro lineare può diventare una spirale in un verso o nell'altro. Dove un equilibrio perde la sua iperbolicità mentre varia un parametro, il ritratto può cambiare. Due di questi cambiamenti sono la biforcazione sella-nodo e quella di Hopf, nella quale nasce un'orbita periodica.

## Obiettivi

Dopo questo capitolo saprai:

- trovare gli equilibri di un sistema piano, calcolare la matrice jacobiana in ciascuno e classificare la linearizzazione;
- dimostrare che la derivata del flusso in un equilibrio è $e^{tA}$;
- dimostrare che un equilibrio i cui autovalori hanno tutti parte reale negativa attrae le soluzioni vicine con rapidità esponenziale, con un prodotto interno adattato;
- enunciare il teorema di Hartman e Grobman, dimostrarlo in dimensione uno e dire che cosa una coniugazione topologica conserva e che cosa perde;
- enunciare il teorema della varietà stabile, dimostrarlo per una sella piana con una contrazione sulle funzioni e calcolare numericamente le varietà stabile e instabile;
- dare esempi in cui la linearizzazione non decide il comportamento;
- riconoscere una biforcazione sella-nodo e una di Hopf in una famiglia di sistemi piani.

## Prerequisiti

Dal Capitolo 1 servono gli equilibri e il criterio della derivata (@def:foe-equilibrium, @prop:foe-sign-test) e le biforcazioni (@def:foe-bifurcation, @prop:foe-saddle-node). Dal Capitolo 2 servono la soluzione $e^{tA}$ di un sistema lineare (@thm:lsys-exp-solution) e la classificazione dei sistemi piani (@thm:lsys-classification). Dal Capitolo 3 servono il flusso (@def:exu-flow) e il fatto che una soluzione che resta in un insieme compatto esiste per ogni tempo (@thm:exu-blowup). Dal Capitolo 4 servono l'equazione variazionale (@def:dep-variational) e la derivata del flusso (@thm:dep-differentiable). Da N2 serve la matrice jacobiana (@def:jacobian-matrix, @thm:jacobian-represents-derivative), e da N3 serve il teorema del punto fisso di Banach (@thm:cmap-banach). Da A2 servono il teorema di Schur (@thm:spec-schur) e la norma vicino al raggio spettrale (@lem:man-norm-near-rho).
