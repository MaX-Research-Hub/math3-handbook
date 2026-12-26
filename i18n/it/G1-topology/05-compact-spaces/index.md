---
title: Compattezza
source: content/G1-topology/05-compact-spaces/index.md
source_hash: "16af1b73"
translator: agent
reviewed_by: ""
---

In N3 abbiamo definito uno spazio metrico compatto tramite i ricoprimenti: ogni ricoprimento con insiemi aperti ha un sottoricoprimento finito. La definizione usa solo insiemi aperti, quindi ha senso in ogni spazio topologico. La @fig:tcpt-opening mostra la differenza tra $[0, 1]$, dove ogni ricoprimento aperto ha un sottoricoprimento finito, e $(0, 1]$, dove un ricoprimento non ne ha nessuno.

::: figure fig:tcpt-opening {fig=g1-tcpt-opening width=0.9}
In alto: un ricoprimento aperto di $[0, 1]$ con intervalli, e in colore un sottoricoprimento finito. In basso: il ricoprimento di $(0, 1]$ dato dagli intervalli $(1/n, 2]$. Ogni sua parte finita lascia fuori i punti vicini a $0$.
:::

In uno spazio metrico la compattezza ha molte forme: con i ricoprimenti, con le successioni, e con la limitatezza totale e la completezza. In uno spazio topologico queste forme si separano, e quella dei ricoprimenti è la più utile. Lavora insieme a una proprietà di separazione che gli spazi metrici hanno e uno spazio qualsiasi può non avere: due punti distinti stanno in insiemi aperti disgiunti. In questo capitolo studiamo insieme le due proprietà. Gli insiemi compatti di uno spazio di questo tipo sono chiusi, le biiezioni continue da uno spazio compatto sono spesso omeomorfismi, e i prodotti finiti di spazi compatti sono compatti. Poi confrontiamo le altre forme di compattezza, prendendo come esempio principale gli ordinali numerabili. Alla fine rendiamo compatto uno spazio aggiungendo un punto e studiamo le applicazioni in cui la controimmagine di un compatto è compatta.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che uno spazio è compatto tramite i ricoprimenti o tramite gli insiemi chiusi con la proprietà dell'intersezione finita;
- usare i fatti sugli insiemi compatti degli spazi di Hausdorff: sono chiusi, le loro immagini continue sono compatte e una biiezione continua da uno spazio compatto a uno spazio di Hausdorff è un omeomorfismo;
- dimostrare che un prodotto finito di spazi compatti è compatto con il lemma del tubo;
- distinguere la compattezza dalla compattezza per punti di accumulazione, dalla compattezza numerabile e dalla compattezza sequenziale, con un esempio per ogni differenza;
- costruire la compattificazione a un punto di uno spazio di Hausdorff localmente compatto e riconoscerla come una sfera per $\mathbb{R}^n$;
- stabilire se un'applicazione è propria, e usare il fatto che le applicazioni proprie sono chiuse.

## Prerequisiti

Da N3 ti servono i ricoprimenti aperti, gli spazi metrici compatti e la compattezza sequenziale. Ti servono anche la proprietà dell'intersezione finita e il teorema di Heine-Borel (@def:cpt-open-cover, @def:cpt-compact, @def:cpt-sequentially-compact, @def:cpt-fip, @thm:cpt-heine-borel), e i fatti sulle applicazioni continue negli spazi metrici compatti (@thm:mcont-compact-image, @thm:mcont-compact-bijection). Da F3 ti serve il primo ordinale non numerabile $\omega_1$ (@sec:wo-countable). Dai Capitoli da 1 a 3 ti servono gli insiemi chiusi, i punti di accumulazione, la topologia d'ordine, gli omeomorfismi, le applicazioni chiuse, i sottospazi e i prodotti (@def:tsp-closed, @def:tsp-limit-point, @def:tsp-order-topology, @def:tmap-homeomorphism, @def:tmap-closed-map, @def:spq-subspace, @def:spq-product).
