---
title: "Quasi-isometrie e lemma di Švarc-Milnor"
source: content/G17-geometric-group-theory/02-quasi-isometries/index.md
source_hash: "500452d4"
translator: agent
reviewed_by: ""
---

Guarda i punti di $\mathbb{Z}^2$ da distanze sempre più grandi. Da vicino vedi punti singoli con spazi tra loro. Da lontano gli spazi sono troppo piccoli per essere visti, e l'immagine è un quadrato pieno (@fig:qiso-opening). Una metrica delle parole si comporta allo stesso modo: un nuovo insieme di generatori cambia le piccole distanze, ma la forma alle grandi distanze resta invariata. Questo capitolo rende precisa questa idea.

::: figure fig:qiso-opening {fig=g17-qiso-opening width=1.0}
I punti di $\mathbb{Z}^2$ nei quadrati $[-3, 3]^2$, $[-9, 9]^2$ e $[-27, 27]^2$, disegnati alla stessa grandezza, con punti della stessa grandezza.
:::

Una quasi-isometria conserva le distanze a meno di un fattore e di un errore. Il teorema principale afferma che un gruppo è quasi-isometrico a ogni spazio su cui agisce bene.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare con costanti esplicite che un'applicazione è una quasi-isometria, oppure che non lo è;
- verificare le ipotesi del lemma di Švarc-Milnor e usarlo per il gruppo fondamentale di uno spazio compatto;
- costruire gli ottagoni che ricoprono il piano iperbolico, e il gruppo di superficie che li muove;
- dimostrare che due gruppi non sono quasi-isometrici, mediante una proprietà conservata dalle quasi-isometrie;
- calcolare il cono asintotico di $\mathbb{Z}^n$.

## Prerequisiti

Dal Capitolo 1 servono le metriche delle parole (@def:wmet-word-metric), gli spazi geodetici (@def:wmet-geodesic-space), i gruppi commensurabili (@def:wmet-commensurable) e le funzioni di Dehn (@def:wmet-dehn-function). Da A3 servono i grafi di Cayley e le presentazioni (@def:cos-cayley-graph, @def:pres-presentation), e da G5 servono i rivestimenti (@def:covr-covering, @thm:covr-deck-group) e i gruppi di superficie (@prop:svk-surfaces). La Sezione 2.4 usa il piano iperbolico di G3 (@def:ccs-hyperbolic-plane), e la Sezione 2.7 usa gli ultrafiltri (@def:club-ultrafilter).

Tutti gli spazi metrici di questo capitolo sono non vuoti. $B(x, r)$ è la palla chiusa di raggio $r$ centrata in $x$. Un gruppo finitamente generato $G$ ha una metrica delle parole $d(g, h) = |g^{-1}h|$. Il grafo di Cayley $\mathrm{Cay}(G, S)$ ha lati di lunghezza $1$, e $G$ vi agisce a sinistra per isometrie.
