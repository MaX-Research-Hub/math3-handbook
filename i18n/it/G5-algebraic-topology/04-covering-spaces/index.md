---
title: Rivestimenti
source: content/G5-algebraic-topology/04-covering-spaces/index.md
source_hash: "beda69d5"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha trovato il gruppo della circonferenza unitaria sollevando ogni laccio a un cammino sulla retta reale. La retta sta sopra la circonferenza come un'elica e, sopra ogni arco breve della circonferenza, è una pila di copie dell'arco (@fig:covr-opening). Questo capitolo studia tutte le applicazioni di questo tipo, le rivestimenti, e scopre che esse costituiscono una seconda rappresentazione del gruppo fondamentale.

::: figure fig:covr-opening {fig=g5-covr-opening width=0.85}
L'elica sopra la circonferenza. L'arco aperto $U$ della circonferenza ha una controimmagine che è una pila di archi disgiunti, ognuno mandato omeomorficamente su $U$. Il laccio $\omega_1$ in $x_0$ si solleva al cammino da $0$ a $1$ sull'elica, e i punti sopra $x_0$ sono gli interi.
:::

I sottogruppi di $\pi_1(X)$ e i rivestimenti di $X$ corrispondono. Un rivestimento dà il sottogruppo dei lacci che si sollevano a lacci, e il numero di fogli è l'indice di questo sottogruppo. Viceversa, per uno spazio non troppo patologico, ogni sottogruppo proviene da un rivestimento, e il sottogruppo banale dà un rivestimento semplicemente connesso, il rivestimento universale.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se un'applicazione è un rivestimento, e sollevare cammini, omotopie e applicazioni attraverso di essa;
- calcolare il sottogruppo di un rivestimento, il suo numero di fogli e il suo gruppo di rivestimento;
- usare il criterio di sollevamento per dimostrare che un'applicazione si solleva, oppure che è nullomotopa;
- trovare il gruppo fondamentale di uno spazio delle orbite $Y / G$ di uno spazio semplicemente connesso, come $\mathbb{R}P^n$, la bottiglia di Klein e gli spazi lenticolari;
- costruire il rivestimento universale a partire da classi di cammini, ed elencare i rivestimenti connessi di uno spazio con le classi di coniugazione dei suoi sottogruppi;
- disegnare i grafi di rivestimento di un bouquet, decidere piegando se una parola appartiene a un sottogruppo di un gruppo libero, e contare i sottogruppi di indice $n$ con il pacchetto Go `covers`.

## Prerequisiti

Dal Capitolo 2 servono il gruppo fondamentale e gli omomorfismi indotti (@def:fgrp-induced), il cambio di punto base (@thm:fgrp-basepoint) e l'invarianza per omotopia (@thm:fgrp-homotopy-invariance). Servono inoltre il [[loop-degree|grado di un laccio]] (@def:fgrp-loop-degree) e il sollevamento di cammini e omotopie per $\mathbb{R} \to S^1$ (@lem:fgrp-unique-lift, @prop:fgrp-homotopy-lifting, @thm:fgrp-circle). Dal Capitolo 3 servono i bouquet e i gruppi dei grafi (@def:svk-bouquet, @thm:svk-graph-free, @cor:svk-graph-rank). Da G1 servono gli [[orbit-space|spazi orbitali]] (@def:spq-orbit-space, @prop:spq-orbit-open) e gli [[locally-path-connected|spazi localmente connessi per archi]] (@def:tcon-locally-path-connected, @thm:tcon-open-path-connected). Da A3 servono le [[group-action|azioni di gruppo]] (@def:act-action, @thm:act-orbit-stabilizer), l'indice di un sottogruppo (@def:cos-index) e i [[normalizer|normalizzatori]]. Servono inoltre i grafi di Schreier con il teorema di Nielsen-Schreier (@prop:pres-schreier-index, @thm:pres-nielsen-schreier).
