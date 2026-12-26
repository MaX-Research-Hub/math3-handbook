---
title: Varietà stabili e instabili
source: content/N10-dynamical-systems/03-stable-manifolds/index.md
source_hash: "0f6973d5"
translator: agent
reviewed_by: ""
---

L'applicazione di Hénon $H(x, y) = (1 - 1.4 x^2 + y, \, 0.3 x)$ ha un punto di sella in $p_+ = (0.6314, 0.1894)$. Il Capitolo 2 ha mostrato che vicino a $p_+$ l'applicazione è coniugata alla sua derivata, quindi i punti che tendono a $p_+$ formano una curva che passa per $p_+$. Segui quella curva e la curva dei punti che tendono a $p_+$ all'indietro, lontano da $p_+$, come nella @fig:stm-opening. Le due curve sono lisce, si ripiegano e si intersecano. Ogni intersezione è un punto la cui orbita tende a $p_+$ sia in avanti sia all'indietro, e vicino a un punto di questo tipo la dinamica è complicata quanto il lancio di una moneta.

::: figure fig:stm-opening {fig=n10-stm-opening panels=2 width=1.0}
L'applicazione di Hénon con $a = 1.4$, $b = 0.3$ e il suo punto di sella $p_+$. (a) La varietà instabile di $p_+$ (in colore), calcolata con l'@alg:stm-unstable, con $400$ punti dell'attrattore (in grigio); la varietà corre lungo l'attrattore. (b) Un pezzo della varietà stabile di $p_+$ (tratteggiata) e la varietà instabile, vicino a $p_+$. Si intersecano in modo trasversale, in punti omoclinici.
:::

Questo capitolo dimostra che le due curve sono varietà, in qualsiasi dimensione e per applicazioni e flussi. N4 ha dimostrato il teorema della varietà stabile per una sella di un flusso nel piano, con una contrazione sulle soluzioni limitate, e ha enunciato il caso generale. Qui lo dimostriamo due volte. La trasformazione del grafico di Hadamard spinge in avanti un grafico e mostra che le immagini convergono; dà la varietà instabile e un algoritmo che la disegna. Il metodo di Perron risolve un'equazione integrale per le orbite che restano vicino al punto fisso; dà direttamente la varietà stabile di un flusso. Dimostriamo poi che le varietà sono lisce quanto l'applicazione, estendiamo il teorema alle orbite periodiche e studiamo che cosa accade quando una varietà stabile e una instabile si incontrano. La funzione di Melnikov rileva questi incontri in un sistema perturbato. L'ultima sezione tratta la varietà centrale, che trasporta la dinamica nelle direzioni che non sono né dilatate né contratte.

## Obiettivi

Dopo questo capitolo potrai:

- determinare gli insiemi stabile e instabile di un punto fisso di un'applicazione semplice e verificare che sono invarianti;
- dimostrare il teorema della varietà instabile per le applicazioni con coni invarianti e la trasformazione del grafico, e il teorema della varietà stabile per i flussi con il metodo di Perron;
- dimostrare che le varietà locali sono di classe $C^1$ e tangenti agli autospazi;
- calcolare una varietà instabile di un'applicazione del piano con un segmento fondamentale, come nell'@alg:stm-unstable;
- descrivere le varietà stabile e instabile di un'orbita periodica iperbolica, e stabilire se sono annuli o nastri di Möbius;
- definire punti omoclinici ed eteroclinici, e spiegare perché da un punto omoclinico trasversale ne nascono infiniti;
- calcolare la funzione di Melnikov di una perturbazione periodica di un sistema hamiltoniano piano e usare i suoi zeri per prevedere punti omoclinici trasversali;
- calcolare una varietà centrale con serie di potenze e usarla per stabilire la stabilità di un equilibrio non iperbolico.

## Prerequisiti

Dal Capitolo 2 ti servono i punti fissi iperbolici (@def:hgr-hyperbolic-fixed-point), la norma adattata (@thm:hgr-adapted-norm), il taglio (@prop:hgr-cutoff), l'applicazione al tempo uno (@prop:hgr-time-one) e i moltiplicatori di Floquet di un'orbita periodica (@prop:hgr-cycle-multipliers). Da N4 ti servono l'insieme stabile e il teorema della varietà stabile nel piano (@def:lzn-stable-set, @thm:lzn-stable-manifold, @prop:lzn-planar-saddle), la disuguaglianza di Grönwall (@thm:dep-gronwall), la dipendenza derivabile dalle condizioni iniziali (@thm:dep-differentiable) e la formula di Liouville (@thm:dep-liouville). Da N3 ti servono il teorema delle contrazioni (@thm:cmap-banach), lo spazio di Banach delle funzioni continue limitate (@thm:nsp-ck-banach) e il teorema della funzione inversa (@thm:bder-inverse-function).
