---
title: Biforcazioni di equilibri e orbite periodiche
source: content/N10-dynamical-systems/05-bifurcations/index.md
source_hash: "392f9624"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha mostrato che un punto fisso iperbolico sopravvive a ogni piccola perturbazione dell'applicazione. In una famiglia di applicazioni $f_\mu$ il parametro $\mu$ può però portare un punto fisso a non essere più iperbolico, e lì il ritratto può cambiare. Per un punto fisso di un'applicazione del piano ci sono tre modi di perdere l'iperbolicità. Un moltiplicatore reale raggiunge $1$, un moltiplicatore reale raggiunge $-1$, oppure una coppia di moltiplicatori complessi raggiunge la circonferenza unitaria. Per un equilibrio di un flusso un autovalore raggiunge $0$, oppure una coppia raggiunge l'asse immaginario. La @fig:bif-opening mostra quattro dei diagrammi di biforcazione che ne risultano.

::: figure fig:bif-opening {fig=n10-bif-opening panels=4 width=1.0}
Quattro diagrammi di biforcazione, con il parametro $\mu$ in orizzontale e lo stato $x$ in verticale; i rami attrattivi sono continui (in colore) e quelli repulsivi sono tratteggiati. (a) La piega di $x' = \mu - x^2$. (b) La biforcazione transcritica di $x' = \mu x - x^2$. (c) Il forcone di $x' = \mu x - x^3$. (d) Il flip dell'applicazione logistica $x \mapsto \mu x(1 - x)$ in $\mu = 3$: il punto fisso $1 - 1/\mu$ e i due punti del nuovo ciclo di periodo $2$.
:::

Ciascuna di queste biforcazioni ha un criterio in termini di poche derivate nel punto critico, e una famiglia modello alla quale ogni famiglia che soddisfa il criterio è equivalente in un intorno di quel punto. Questo capitolo dimostra i criteri. Inizia con le biforcazioni di una variabile reale: la piega, dove un moltiplicatore attraversa $1$, e la biforcazione transcritica. Poi un cambio di variabile elimina i termini di Taylor che non contano, e quello che resta è la forma normale. Nella forma normale la biforcazione di Hopf di N4 ha una dimostrazione breve, con un segno che decide da quale parte del parametro critico sta l'orbita periodica. Il flip, con un moltiplicatore $-1$, raddoppia il periodo, e dimostriamo il primo flip dell'applicazione logistica. Una coppia di moltiplicatori complessi sulla circonferenza unitaria dà una curva chiusa invariante, la biforcazione di Neimark-Sacker. L'ultima sezione si allontana dal punto fisso: le orbite periodiche possono nascere o scomparire anche in un'orbita omoclinica o su una circonferenza invariante.

## Obiettivi

Dopo questo capitolo potrai:

- decidere dalle derivate in un punto se una famiglia ha lì una piega, una transcritica, un flip o una biforcazione di Hopf, e da quale parte stanno i nuovi punti o le nuove orbite;
- dimostrare il teorema sella-nodo per le applicazioni e il teorema del flip, e calcolare i moltiplicatori dei nuovi punti fissi e cicli;
- eliminare i termini non risonanti di uno sviluppo di Taylor con un cambio di variabile, e dire quali sono le forme normali delle biforcazioni;
- calcolare il primo coefficiente di Ljapunov di un sistema nel piano, a mano e con l'@alg:bif-lyapunov-coefficient, e prevedere l'ampiezza e la stabilità dell'orbita periodica di una biforcazione di Hopf;
- seguire un ramo di punti fissi con l'@alg:bif-continuation, e trovarne le pieghe e i flip;
- riconoscere una biforcazione di Neimark-Sacker e le biforcazioni globali in un'orbita omoclinica e su una circonferenza invariante.

## Prerequisiti

Da N4 ti servono le biforcazioni della retta delle fasi (@def:foe-bifurcation, @prop:foe-saddle-node, @eq:foe-pitchfork) e il teorema della biforcazione di Hopf come è enunciato lì (@thm:lzn-hopf). Dal Capitolo 1 ti servono i moltiplicatori dei cicli (@prop:orb-cycle-derivative) e l'applicazione di Poincaré (@thm:orb-poincare-map). Dal Capitolo 2 ti servono i punti fissi iperbolici (@def:hgr-hyperbolic-fixed-point), le risonanze (@def:hgr-resonance) e il teorema di Hartman-Grobman (@thm:hgr-hartman-grobman). Dal Capitolo 3 ti serve la varietà centrale (@thm:stm-center-manifold), e dal Capitolo 4 la persistenza dei punti fissi iperbolici (@thm:sst-persistence). Da N3 ti serve il teorema della funzione implicita (@thm:bder-implicit-function).
