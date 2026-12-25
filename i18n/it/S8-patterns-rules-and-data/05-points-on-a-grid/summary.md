---
title: Riepilogo
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/summary.md
source_hash: "def0fc7b"
translator: agent
reviewed_by: ""
---

- All'inizio del capitolo Ben ha trovato il tesoro di Kim con due numeri: 4 lungo la staccionata e 3 verso l'alto. Il tesoro si trova nel punto $(4, 3)$.
- L'origine è l'angolo dove si incontrano le due linee dei numeri di una griglia. È il punto $(0, 0)$.
- Un punto ha due coordinate. La prima ti dice di quanto andare in orizzontale dall'origine, la seconda ti dice di quanto andare in verticale. Prima in orizzontale, poi in verticale.
- L'ordine conta: $(1, 4)$ e $(4, 1)$ sono punti diversi. Ogni punto ha esattamente una coppia (@prop:pog-one-pair).
- Due punti con la stessa seconda coordinata stanno su una linea orizzontale, e la distanza tra loro è la differenza delle prime coordinate (@prop:pog-length).
- Per spostare un punto $a$ a destra e $b$ in alto, aggiungi $a$ alla prima coordinata e $b$ alla seconda (@prop:pog-slide). Per spostare una figura, sposta ogni vertice.
- Le coordinate possono essere numeri decimali, come $(2.5, 1)$, per punti tra le linee.
