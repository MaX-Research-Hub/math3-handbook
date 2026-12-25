---
title: Geometria sferica
source: content/G2-classical-geometry/07-spherical-geometry/index.md
source_hash: "9f17d429"
translator: agent
reviewed_by: ""
---

Cammina dal polo nord verso sud fino all'equatore, e gira a sinistra di un angolo retto. Percorri un quarto dell'equatore, gira di nuovo a sinistra e torna al polo. Il tuo percorso è il triangolo della @fig:sph-opening. Ha tre angoli retti, quindi la somma dei suoi angoli è $3\pi/2$.

::: figure fig:sph-opening {fig=g2-sph-opening width=0.5}
Il triangolo dell'ottante, con i vertici sui tre assi positivi. Ciascun angolo è $\pi/2$, e la sua area è $4\pi/8 = \pi/2$, la somma degli angoli meno $\pi$.
:::

Gli astronomi hanno usato la geometria della sfera per duemila anni. In questo capitolo la trattiamo come una geometria con punti, rette, distanze e moti. Le sue rette sono le circonferenze massime, e due qualsiasi di essi si incontrano, quindi la sfera non ha parallele.

Tutti gli strumenti provengono dall'algebra lineare in $\mathbb{R}^3$. La distanza di due punti è l'angolo fra essi, e i moti sono le matrici ortogonali. L'area di un triangolo è la somma dei suoi angoli meno $\pi$, quindi due triangoli con gli stessi angoli hanno la stessa grandezza.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la distanza di due punti della sfera, e la circonferenza massima per essi;
- descrivere ogni isometria della sfera come matrice ortogonale e come prodotto di al massimo tre riflessioni;
- risolvere un triangolo sferico con i teoremi del coseno e dei seni, e usare il triangolo polare;
- dimostrare il teorema di Girard sull'area di un triangolo, e usarlo per dimostrare la formula di Eulero $V - E + F = 2$;
- calcolare la proiezione stereografica, e dimostrare che manda circonferenze in circonferenze o rette e conserva gli angoli;
- spiegare perché il piano ellittico non ha parallele e perché non è un piano di Hilbert;
- risolvere triangoli sulla Terra al computer.

## Prerequisiti

Da A1 ti servono il [[inner-product|prodotto interno]] di $\mathbb{R}^3$, il [[cross-product|prodotto vettoriale]], il [[determinant|determinante]] e le [[orthogonal-matrix|matrici ortogonali]]. Una riflessione rispetto a un piano passante per $0$ è una [[householder-reflection|riflessione di Householder]]. Dal Capitolo 1 ti servono l'assioma di Playfair (@def:hax-playfair) e i piani di Hilbert (@def:hax-hilbert-plane).
