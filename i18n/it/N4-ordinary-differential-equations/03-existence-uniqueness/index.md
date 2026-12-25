---
title: "Esistenza e unicità: il teorema di Picard-Lindelöf"
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/index.md
source_hash: "f521f36f"
translator: agent
reviewed_by: ""
---

L'equazione $y' = y^2$ sembra innocua. Il suo membro di destra è un polinomio, definito e regolare su tutto il piano. Eppure la sua soluzione con $y(0) = 1$ è $1/(1 - t)$, e tende all'infinito per $t = 1$. La soluzione con $y(0) = 2$ tende all'infinito per $t = \tfrac12$, e quella con $y(0) = 4$ per $t = \tfrac14$. La @fig:exu-opening mostra le tre. Un'equazione regolare può avere soluzioni che vivono solo per un tempo finito, e il tempo dipende dal dato iniziale.

::: figure fig:exu-opening {fig=n4-exu-opening width=0.75}
Le soluzioni $y = c/(1 - ct)$ di $y' = y^2$ con $y(0) = c$ per $c = 1, 2, 4$, e i loro asintoti verticali $t = 1$, $\tfrac12$ e $\tfrac14$ (tratteggiati). Ogni soluzione esiste su $(-\infty, 1/c)$ e tende all'infinito per $t \to 1/c$. A sinistra tutte e tre tendono a $0$.
:::

N1 e N3 hanno dimostrato che un problema di Cauchy ha esattamente una soluzione su un intervallo breve quando il membro di destra soddisfa una condizione di Lipschitz. In questo capitolo ci chiediamo per quanto tempo vive la soluzione. Incolliamo le soluzioni locali in un'unica soluzione massimale e dimostriamo che una soluzione massimale termina solo abbandonando ogni insieme compatto: tende all'infinito o al bordo del dominio. Mostriamo che cosa succede senza la condizione di Lipschitz, quando una soluzione esiste ancora ma forse non è unica, e dimostriamo la condizione più forte di Osgood per l'unicità.

Per un sistema che non dipende dal tempo, le soluzioni massimali definiscono un flusso: una famiglia di applicazioni che spostano ogni punto lungo la sua soluzione. Il flusso, le sue orbite e i suoi insiemi invarianti sono il linguaggio delle Parti III e IV di questo volume, sulla stabilità e sul piano. Il capitolo si chiude con due strumenti per le orbite: un cambio di velocità, che lascia invariate le orbite, e un primo integrale, una funzione costante su ciascuna di esse.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere un sistema $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ su un insieme aperto come equazione integrale, e verificare che il suo membro di destra sia localmente lipschitziano;
- enunciare e dimostrare il teorema di Picard e Lindelöf per i sistemi, e dimostrare che due soluzioni che coincidono in un istante coincidono ovunque esistano entrambe;
- dimostrare che ogni problema di Cauchy ha esattamente una soluzione massimale, su un intervallo aperto;
- dimostrare che una soluzione massimale abbandona ogni insieme compatto, e usare questo fatto per stabilire il esplosione o l'esistenza globale;
- trovare le molte soluzioni di un'equazione che non è lipschitziana, e dimostrare l'unicità sotto la condizione di Osgood;
- definire il flusso di un sistema autonomo, dimostrare $\varphi_t \circ \varphi_s = \varphi_{t + s}$ e calcolare l'applicazione al tempo $t$ con un programma;
- cambiare il tempo di un sistema senza cambiarne le orbite, e trovare le orbite come insiemi di livello di un primo integrale.

## Prerequisiti

Da N1, Capitolo 17 ti servono la forma integrale di un problema di Cauchy, la condizione di Lipschitz, il teorema di Picard e Lindelöf e la disuguaglianza di Grönwall (@lem:ode-integral-equation, @def:lipschitz, @thm:picard-lindelof, @thm:gronwall). Da N2 ti servono la regola della catena, la disuguaglianza del valor medio su un insieme convesso e le linee di flusso (@thm:chain-rule-rn, @cor:chain-convex-lipschitz, @def:flow-line). Da N3 ti servono gli insiemi compatti e le applicazioni continue su di essi (@thm:cpt-heine-borel, @thm:mcont-extreme-value, @cor:mcont-nearest-point), il teorema di Picard e Lindelöf tramite contrazioni (@thm:cmap-picard-lindelof, @thm:cmap-picard-local) e il teorema di Peano (@thm:asc-peano). Il Capitolo 1 ha dato le equazioni autonome, le barriere e l'esempio guida $y' = y^2 - t$. Il Capitolo 2 ha dato il flusso $e^{tA}$ di un sistema lineare.
