---
title: Il prodotto scalare e l'angolo tra due vettori
source: content/S23-vectors-and-complex-numbers/03-dot-product/index.md
source_hash: "d451748a"
translator: agent
reviewed_by: ""
---

Un bambino tira una slitta su neve piana. La corda è inclinata, quindi tira la slitta un po' verso l'alto (@fig:dot-opening). Solo una parte della trazione spinge la slitta in avanti. La parte verticale tira la slitta verso l'alto, ma la slitta non si alza e quella parte non compie lavoro. Quanta parte della trazione conta?

::: figure fig:dot-opening {fig=s23-dot-opening width=0.7}
La trazione $\mathbf{F}$ lungo la corda e lo spostamento $\mathbf{d}$ della slitta. Solo la parte di $\mathbf{F}$ lungo $\mathbf{d}$ spinge la slitta in avanti.
:::

Per rispondere, abbiamo bisogno di un modo per misurare quanto un vettore è orientato lungo un altro. Questo capitolo lo costruisce: un prodotto tra due vettori il cui risultato è un numero. Si chiama prodotto scalare. Con il prodotto scalare calcoliamo l'angolo tra due vettori a partire dalle loro componenti, verifichiamo gli angoli retti e scomponiamo un vettore in una parte lungo una retta e una parte perpendicolare.

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare il prodotto scalare di due vettori a partire dalle loro componenti e usare le sue regole;
2. trovare l'angolo tra due vettori e verificare se due vettori sono perpendicolari;
3. calcolare la proiezione di un vettore su un altro e scomporre un vettore in una parte lungo una direzione e una parte perpendicolare;
4. dimostrare fatti di geometria, come l'angolo inscritto in una semicirconferenza, con il prodotto scalare;
5. riconoscere quali espressioni con prodotti scalari sono numeri, quali sono vettori e quali non hanno senso.

## Che cosa ti serve

Ti servono i Capitoli 1 e 2: vettori in componenti, modulo e regole di somme e multipli. Dai volumi precedenti ti servono il coseno di un angolo fino a $180^\circ$ e il teorema del coseno $c^2 = a^2 + b^2 - 2ab\cos\gamma$ per un triangolo.

::: note {for=teachers}
Il prodotto scalare è definito in componenti nella Sezione 1, con il lavoro come motivazione, e il suo significato geometrico è dimostrato nella Sezione 3 a partire dal teorema del coseno. Alcuni libri seguono il percorso inverso. La difficoltà abituale è che il prodotto scalare viene preso come un vettore, sia come la coppia $(u_1 v_1, u_2 v_2)$ sia in espressioni come $\mathbf{u} \cdot \mathbf{v} \cdot \mathbf{w}$. Il @pit:dot-is-a-number e l'@exr:dot-number-or-vector affrontano il problema, e la classe dovrebbe dire ad alta voce «un numero» ogni volta che appare un prodotto scalare. Una seconda difficoltà è l'angolo in un triangolo: entrambe le frecce devono partire dal vertice (@pit:dot-tails). La Sezione 4 prepara la distanza da un punto a una retta nel Capitolo 4.
:::
