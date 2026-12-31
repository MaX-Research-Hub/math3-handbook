---
title: Spazi tangenti e liscezza
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/index.md
source_hash: "1956511a"
translator: agent
reviewed_by: ""
---

Una superficie liscia nello spazio ha un piano tangente in ogni punto. Il cono $xz = y^2$ ne ha uno in ogni punto tranne che nel vertice. Infinite rette del cono si incontrano lì, e le loro direzioni generano tutto lo spazio (@fig:tspc-opening). In analisi spiegheremmo questo con derivate e limiti. Ma il nostro campo $k$ può essere la chiusura algebrica di $\mathbb{F}_2$, dove niente ha un limite. Che cos'è allora un piano tangente, e come si trovano i punti che non ne hanno nessuno?

::: figure fig:tspc-opening {fig=g7-tspc-opening width=0.62}
Il cono $xz = y^2$ con il suo piano tangente in un punto $p$. Il piano contiene tutta la retta del cono passante per $p$. Nel vertice $o$ nessun piano va bene.
:::

La risposta è l'algebra lineare. Ogni polinomio ha una parte lineare in ogni punto, e non serve alcun limite per trovarla. Le parti lineari delle equazioni di una varietà $X$ in $p$ definiscono uno spazio vettoriale $T_pX$. La sua dimensione non è mai minore della dimensione di $X$ in $p$. I punti in cui i due numeri coincidono sono i punti lisci. In A7 abbiamo fatto l'algebra di questo confronto nell'anello locale del punto. Qui diventa geometria.

Il conteggio porta al risultato principale del capitolo, il teorema di Bertini: un iperpiano generale incontra una varietà proiettiva liscia in una varietà liscia. La dimostrazione funziona in ogni caratteristica. Un secondo teorema di questo tipo, sulle fibre generali di un'applicazione, vale solo in caratteristica $0$. Vedremo in quale punto non funziona nelle altre.

## Obiettivi

Dopo questo capitolo potrai:

- determinare lo spazio tangente di una varietà in un punto a partire dalle sue equazioni, e spiegare perché non dipende dalle coordinate;
- calcolare il differenziale di un morfismo;
- trovare i punti singolari di una varietà in ogni caratteristica;
- usare parametri locali, serie formali e intersezioni trasversali in un punto liscio;
- dimostrare che una sezione iperpiana generale, e un'ipersuperficie generale, sono lisce;
- trovare la duale di una conica, e dire quando le fibre generali di un'applicazione sono lisce.

## Prerequisiti

Da questo libro servono i primi quattro capitoli.

- Capitolo 1: anelli delle coordinate, pullback, prodotti.
- Capitolo 2: spazio proiettivo, ideali omogenei, chiusure proiettive, quadriche.
- Capitolo 3: varietà quasi-proiettive, morfismi, l'immagine chiusa di una varietà proiettiva, l'anello locale di un punto.
- Capitolo 4: dimensione, intersezioni, la dimensione delle fibre, l'ipersuperficie birazionale a una varietà.

Da A7 servono il Capitolo 11, con lo [[zariski-cotangent-space|spazio cotangente]] $\mathfrak{m}/\mathfrak{m}^2$, gli [[regular-local-ring|anelli locali regolari]] e il [[jacobian-criterion|criterio jacobiano]]. Da A2 serve lo [[dual-space|spazio duale]]. Le dimostrazioni usano inoltre basi di trascendenza (A5), il lemma di Nakayama (A6), e da A7 la localizzazione, le estensioni intere e il teorema dell'intersezione di Krull.
