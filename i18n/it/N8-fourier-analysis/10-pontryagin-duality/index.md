---
title: "Gruppi abeliani localmente compatti e dualità di Pontryagin"
source: content/N8-fourier-analysis/10-pontryagin-duality/index.md
source_hash: "292a0fd1"
translator: agent
reviewed_by: ""
---

Finora il volume ha usato quattro trasformate di Fourier: sulla circonferenza, su $\mathbb{Z}$, sulla retta e sul gruppo finito $\mathbb{Z}/N\mathbb{Z}$. La @fig:pont-opening mostra i quattro gruppi, ciascuno con una delle sue onde. Ogni onda trasforma una somma nel gruppo in un prodotto di numeri complessi.

::: figure fig:pont-opening {fig=n8-pont-opening width=0.95}
La parte reale di un'onda su ciascuno dei quattro gruppi. In alto a sinistra: $\cos 2\pi x \xi$ su $\mathbb{R}$ con $\xi = \frac34$. In alto a destra: $\cos 3\theta$ sulla circonferenza, per $-\pi \le \theta \le \pi$. In basso a sinistra: $\cos n\theta$ su $\mathbb{Z}$ con $\theta = \frac{\pi}{5}$. In basso a destra: $\cos \frac{2\pi jk}{8}$ su $\mathbb{Z}/8\mathbb{Z}$ con $k = 3$.
:::

Questo capitolo tratta i quattro insieme. L'ambiente è un gruppo $G$ con una topologia in cui ogni punto ha un intorno compatto, e la misura invariante di N6, *Misura*, prende il posto di $dx$. Le onde di $G$ formano un secondo gruppo dello stesso tipo, il suo duale, sul quale sono definite le trasformate delle funzioni su $G$. La dualità dice che il duale del duale è di nuovo $G$. Così le quattro trasformate vengono a coppie: la circonferenza con $\mathbb{Z}$, la retta con se stessa e $\mathbb{Z}/N\mathbb{Z}$ con se stesso.

## Obiettivi

Dopo questo capitolo potrai:

- riconoscere i gruppi abeliani localmente compatti e calcolare con le loro misure di Haar;
- determinare i caratteri della retta, della circonferenza, dei numeri interi, dei gruppi finiti e dei loro prodotti;
- spiegare la trasformata di Fourier su un gruppo di questo tipo come trasformata di Gelfand di $L^1(G)$;
- stabilire se una funzione è definita positiva e dimostrare il teorema di Bochner su $\mathbb{R}^n$;
- normalizzare la misura del gruppo duale in modo che valgano la formula di inversione e il teorema di Plancherel;
- dimostrare la dualità di Pontryagin per prodotti di $\mathbb{R}^n$, la circonferenza, $\mathbb{Z}$ e gruppi finiti, ed enunciarla in generale.

## Prerequisiti

Da G1 ti servono i gruppi topologici (@def:spq-topological-group), gli spazi localmente compatti (@def:tcpt-locally-compact) e la topologia compatto-aperta (@def:fsp-compact-open). Da N6 ti servono il teorema di Riesz (@thm:rmk-riesz) e la misura di Haar (@def:rmk-haar, @thm:rmk-haar). Da N7 ti servono il teorema di Banach-Alaoglu (@thm:wtop-alaoglu) e le algebre di Banach (@def:gelf-banach-algebra).

Da questo volume ti servono i teoremi di inversione e di Plancherel (@thm:fser-absolute-convergence, @thm:ltwo-riesz-fischer, @thm:ftr-inversion, @thm:plch-plancherel) e il teorema di Herglotz (@thm:ltwo-herglotz). Quello che usiamo del Capitolo 9 lo ricordiamo.
