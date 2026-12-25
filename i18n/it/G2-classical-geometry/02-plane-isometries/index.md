---
title: Isometrie del piano
source: content/G2-classical-geometry/02-plane-isometries/index.md
source_hash: "1d3c0251"
translator: agent
reviewed_by: ""
---

Disegna un triangolo su un foglio di carta e sposta una sua copia in un altro punto del foglio. La copia può scorrere, ruotare o ribaltarsi, ma i suoi lati e i suoi angoli non cambiano. La @fig:hax-opening del Capitolo 1 ha usato questi movimenti senza dirlo: Euclide dimostra i suoi criteri di congruenza sovrapponendo un triangolo all'altro. Questo capitolo studia i movimenti stessi. La @fig:ipl-opening mostra un triangolo e quattro sue immagini.

::: figure fig:ipl-opening {fig=g2-ipl-opening width=0.95}
Un triangolo $T$ e le sue immagini mediante quattro tipi di isometria del piano. Una traslazione lo fa scorrere, una rotazione lo gira attorno a un punto $P$, e una riflessione lo ribalta rispetto a una retta $\ell$. Una glissoriflessione lo ribalta rispetto a $\ell$ e lo trasla lungo $\ell$. Il quinto tipo, l'identità, lo lascia dov'è. Il punto contrassegna un vertice e la sua immagine. In (c) e (d) l'immagine ha l'orientamento opposto.
:::

Un'isometria del piano è un'applicazione che conserva la distanza tra due punti qualsiasi. Dimostriamo che ogni isometria è prodotto di al massimo tre riflessioni rispetto a rette. Questo è il primo caso del teorema che chiude il libro, dove lo stesso enunciato vale sulla sfera e nel piano iperbolico. Con le coordinate, un'isometria è un'applicazione $x \mapsto Ax + b$ con una matrice ortogonale $A$. Le isometrie formano un gruppo, il gruppo euclideo $E(2)$, e dalle due forme determiniamo i suoi cinque tipi di elementi, le sue classi di coniugio e i suoi sottogruppi finiti. I sottogruppi finiti sono ciclici o diedrali, quindi il gruppo di simmetria di un motivo limitato è uno dei gruppi di A3. Il capitolo poi ammette un cambiamento di scala, con le similitudini, e si chiude con un programma che determina il tipo di un'isometria e le sue riflessioni.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che un'isometria del piano è determinata dalle immagini di tre punti non allineati;
- scrivere ogni isometria del piano come prodotto di al massimo tre riflessioni;
- scrivere un'isometria come $x \mapsto Ax + b$, e stabilire da $A$ e $b$ se è una traslazione, una rotazione, una riflessione o una glissoriflessione;
- calcolare prodotti e coniugati di rotazioni, riflessioni e traslazioni;
- dimostrare che ogni gruppo finito di isometrie del piano è ciclico o diedrale;
- determinare il punto fisso di una similitudine, e scrivere le similitudini con i numeri complessi.

## Prerequisiti

Da A1 ti servono il [[dot-product|prodotto scalare]], le [[orthogonal-matrix|matrici ortogonali]] e il [[determinant|determinante]] di una matrice $2 \times 2$. Da A3 ti servono gruppi e sottogruppi, i [[dihedral-group|gruppi diedrali]] (@def:grp-dihedral), le [[conjugacy-class|classi di coniugio]] e il [[semidirect-product|prodotto semidiretto]] (@def:sdp-semidirect). Dalla geometria della scuola ti servono traslazioni, ribaltamenti e rotazioni, e i numeri complessi nella forma $re^{i\theta}$. Il Capitolo 1 non è necessario: qui il piano è $\mathbb{R}^2$ con la solita distanza.
