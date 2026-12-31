---
title: Superfici regolari come sottovarietà
source: content/G4-manifolds/03-submersions-immersions/08-sie-link-g3.md
source_hash: "9cc56aec"
translator: agent
reviewed_by: ""
---

G3 ha studiato le superfici in $\mathbb{R}^3$ con parametrizzazioni e ha dimostrato che i grafici e gli insiemi di livello regolari sono superfici. Questa sezione mostra che le sue superfici sono le sottovarietà regolari di dimensione $2$ di $\mathbb{R}^3$ e che i suoi due teoremi principali sono casi dei teoremi di questo capitolo.

## Le superfici regolari sono sottovarietà regolari {#sec:sie-link-g3-surfaces link=G3}

Sia $S \subseteq \mathbb{R}^3$ una [[regular-surface|superficie regolare]] (@def:rsf-regular-surface). Per la @prop:smf-regular-surface, è una $2$-varietà liscia le cui carte sono le inverse $\mathbf{x}^{-1}$ delle sue [[surface-parametrization|parametrizzazioni]]. Nella carta $\mathbf{x}^{-1}$ e nella carta identità di $\mathbb{R}^3$, l'inclusione $\iota$ ha rappresentante locale $\mathbf{x}$. Il suo differenziale è iniettiva per la condizione 3 della definizione, quindi $\iota$ è un'immersione. Per la condizione 2, $\mathbf{x}$ è un omeomorfismo sull'insieme aperto $V \cap S$ di $S$ con la topologia di sottospazio, quindi la topologia della varietà $S$ è quella di sottospazio. Quindi $\iota$ è un embedding liscio e $S$ è una sottovarietà regolare di $\mathbb{R}^3$ di dimensione $2$.

Viceversa, sia $S$ una sottovarietà regolare di $\mathbb{R}^3$ di dimensione $2$ e sia $(V, \varphi)$ una carta adattata. L'applicazione $\mathbf{x}(u, v) = \varphi^{-1}(u, v, 0)$, sull'insieme aperto di $(u, v)$ con $(u, v, 0) \in \varphi(V)$, è liscia, è un omeomorfismo su $V \cap S$ e il suo differenziale è iniettiva, perché $\varphi^{-1}$ è un diffeomorfismo. Quindi $\mathbf{x}$ è una parametrizzazione nel senso di G3 e $S$ è una superficie regolare. Le due nozioni coincidono e, per l'unicità nel @thm:sie-slice-chart, coincidono anche le strutture lisce.

I teoremi di G3 seguono ora da questo capitolo.

- Il @thm:rsf-level-set è il @thm:sie-regular-level-set per una funzione $F \colon W \to \mathbb{R}$ su un insieme aperto $W \subseteq \mathbb{R}^3$, con $m - n = 3 - 1 = 2$. La formula del nucleo @eq:sie-kernel dice che il piano tangente in $\mathbf{p}$ è il piano ortogonale a $\nabla F(\mathbf{p})$.
- Il @thm:rsf-graph è la @prop:sie-graph con $m = 2$ e $n = 1$. La sua carta adattata $(x, y, z) \mapsto (x, y, z - f(x, y))$ appiattisce il grafico.
- La @prop:rsf-local-graph dice che ogni superficie regolare è localmente un grafico su un piano coordinato. Questa è la carta adattata della @prop:sie-graph, letta al contrario. Segue anche dal teorema del rango: la proiezione di $S$ su un piano coordinato su cui $d\mathbf{x}$ ha rango $2$ è un diffeomorfismo locale.
- La @prop:rsf-cone mostra che il cono $x^2 + y^2 = z^2$ non è regolare nel suo vertice. La @sec:sie-level-sets fornisce una seconda dimostrazione, con vettori tangenti: le rette del cono hanno nel vertice velocità che generano $\mathbb{R}^3$.

Che cosa aggiunge il nuovo punto di vista? Prima di tutto, lo spazio ambiente può essere qualsiasi varietà, quindi gli insiemi di livello di applicazioni tra gruppi di matrici e sfere sono coperti dallo stesso teorema. In secondo luogo, in G3 non c'era posto per una superficie che incontra se stessa. Una superficie parametrizzata con differenziale iniettivo, come un'immersione del toro che incontra se stessa lungo una curva, è ora una sottovarietà immersa, oppure un'immersione non iniettiva. In terzo luogo, l'unicità nel @thm:sie-slice-chart mostra che la struttura liscia di una superficie regolare dipende solo dall'insieme, non dalle parametrizzazioni scelte.

::: check chk:sie-link-g3
1. Scrivi la sfera di raggio $2$ come insieme di livello regolare e determina il suo piano tangente in $(0, 0, 2)$.
2. La superficie $z = x^2 - y^2$ è un grafico. Dai una carta adattata che la copra tutta.
:::
