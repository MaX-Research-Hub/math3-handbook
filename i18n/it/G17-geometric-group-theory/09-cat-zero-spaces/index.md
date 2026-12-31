---
title: "Spazi CAT(0) e gruppi che agiscono su di essi"
source: content/G17-geometric-group-theory/09-cat-zero-spaces/index.md
source_hash: "7346a00e"
translator: agent
reviewed_by: ""
---

Prendi un triangolo con lati uguali e vai da un vertice al punto medio del lato opposto. Su una sfera questo percorso è più lungo che in un triangolo piano con gli stessi lati. In un albero è più corto (@fig:catz-opening).

::: figure fig:catz-opening {fig=g17-catz-opening width=1.0}
Tre triangoli con lati uguali (in alto) e il triangolo nel piano con gli stessi lati (in basso). La linea colorata porta al punto medio $m$ di un lato. In un albero con lati $2$ la sua lunghezza è $1$ invece di $1.732$ e sulla sfera unitaria con lati $\frac\pi2$ è $1.571$ invece di $1.360$.
:::

In questo capitolo uno spazio è *CAT(0)* se nessun suo triangolo è più spesso del triangolo piano con gli stessi lati. Questa condizione usa solo le distanze, quindi ha senso per gli alberi e per i complessi formati da poligoni. Un gruppo che agisce su uno spazio di questo tipo eredita proprietà forti: i sottogruppi finiti fissano punti, gli elementi di ordine infinito si muovono lungo rette e gli elementi che commutano danno piani piatti.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire per esempi se uno spazio è CAT(0), con una sola disuguaglianza per i punti medi;
- trovare il centro di un insieme limitato e usarlo per trovare punti fissi;
- verificare se un complesso di triangoli o quadrati è CAT(0) con le lunghezze dei lacci nei suoi link;
- descrivere come un'isometria sposta i punti di uno spazio CAT(0);
- trovare sottospazi piatti a partire da elementi che commutano;
- dimostrare che un gruppo non agisce geometricamente su nessuno spazio CAT(0).

## Prerequisiti

Dal Capitolo 1 servono gli spazi geodetici (@def:wmet-geodesic-space), le metriche delle parole e i gruppi di Heisenberg e di Baumslag-Solitar (@prop:wmet-heisenberg-centre, @prop:wmet-bs-normal). Dal Capitolo 2 servono le azioni geometriche (@def:qiso-geometric-action), il lemma di Švarc-Milnor (@thm:qiso-svarc-milnor) e il teorema del coseno del piano iperbolico (@prop:qiso-hyperbolic). La Sezione 9.4 usa i rivestimenti (@thm:covr-universal) e la Sezione 9.7 i gruppi abeliani finitamente generati (@thm:fab-structure).

Tutti gli spazi sono non vuoti. Una *geodetica* è un'applicazione isometrica $c \colon [0, L] \to X$, e $[x, y]$ è una geodetica da $x$ a $y$, oppure la sua immagine. Il punto di $[x, y]$ a distanza $t\,d(x, y)$ da $x$ è il punto *alla frazione* $t$, e $t = \frac12$ dà il punto medio. Una *retta geodetica* è un'applicazione isometrica $c \colon \mathbb{R} \to X$. $E^n$ è $\mathbb{R}^n$ con la distanza usuale, e $|v|$ è la lunghezza di un vettore. $B(x, r)$ è una palla chiusa. Tutte le azioni di gruppo sono azioni per isometrie.
