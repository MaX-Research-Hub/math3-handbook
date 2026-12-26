---
title: Linearizzazione e teorema di Hartman-Grobman
source: content/N10-dynamical-systems/02-hartman-grobman/index.md
source_hash: "32270c4d"
translator: agent
reviewed_by: ""
---

Hénon voleva un'applicazione del piano che facesse quello che fa il flusso delle equazioni di Lorenz, e che si potesse iterare milioni di volte su un computer [@henon1976]. Trovò $H(x, y) = (1 - a x^2 + y, \, b x)$. Con $a = 1.4$ e $b = 0.3$ le sue orbite riempiono un insieme strano e ripiegato, l'argomento dei Capitoli 9 e 10. Vicino a ciascuno dei suoi due punti fissi, però, l'applicazione è docile. Nella @fig:hgr-opening le orbite di $H$ vicino al suo punto fisso $p_+$ e le orbite della sua derivata $DH(p_+)$ seguono lo stesso schema, le prime lungo curve e le seconde lungo rette. Perché un'applicazione non lineare dovrebbe copiare la sua parte lineare?

::: figure fig:hgr-opening {fig=n10-hgr-opening panels=2 width=1.0}
L'applicazione di Hénon $H(x, y) = (1 - 1.4 x^2 + y, \, 0.3 x)$ vicino al suo punto fisso $p_+ = (0.6314, 0.1894)$, con gli autovalori $-1.9237$ e $0.1559$; i due riquadri sono disegnati rispetto a $p_+$, con gli assi coordinati che passano per $p_+$. (a) Orbite di $H$ da quattro punti vicini a $p_+$, con le curve stabile e instabile di $p_+$. (b) Orbite dell'applicazione lineare $DH(p_+)$ dagli stessi quattro punti, con le sue direzioni proprie. Ogni orbita entra lungo la direzione stabile ripida ed esce lungo quella instabile, meno ripida, e i suoi punti si alternano tra i due lati della retta stabile, poiché l'autovalore instabile è negativo.
:::

Questo capitolo risponde alla domanda. Un punto fisso è iperbolico quando la derivata non ha autovalori di modulo $1$, e il teorema di Hartman-Grobman dice che vicino a un punto di questo tipo l'applicazione è topologicamente coniugata alla sua derivata. N4 enuncia la versione per i flussi e la usa per leggere i ritratti di fase dei sistemi non lineari; qui dimostriamo il teorema, prima per le applicazioni, poi per i flussi con l'applicazione al tempo uno. La dimostrazione trova la coniugazione come punto fisso di una contrazione su uno spazio di funzioni limitate, e la stessa iterazione la calcola. Poi ci chiediamo quanto è liscia la coniugazione, e questo porta alle risonanze tra gli autovalori. Le ultime due sezioni trattano le orbite periodiche iperboliche, con i moltiplicatori di Floquet, e il caso unidimensionale, in cui Koenigs diede la coniugazione come un limite.

## Obiettivi

Dopo questo capitolo potrai:

- classificare un'applicazione lineare di $\mathbb{R}^n$ con i moduli dei suoi autovalori, decomporre $\mathbb{R}^n$ nei suoi sottospazi stabile e instabile e costruire una norma adattata;
- stabilire se un punto fisso di un'applicazione, un equilibrio di un flusso o un'orbita periodica è iperbolico, e mettere in relazione i tre casi con l'applicazione al tempo uno e l'applicazione di Poincaré;
- dimostrare il teorema di Hartman-Grobman per le applicazioni con una contrazione su funzioni limitate, e calcolare la coniugazione dalla sua serie;
- dedurre il teorema per i flussi dalla versione per le applicazioni;
- spiegare perché la coniugazione può non essere liscia, e trovare le risonanze che impediscono una linearizzazione di classe $C^2$;
- calcolare i moltiplicatori di Floquet di un'orbita periodica in $\mathbb{R}^3$;
- dimostrare il teorema di Koenigs per un punto fisso attrattivo di un'applicazione della retta, e calcolare la funzione di Koenigs.

## Prerequisiti

Dalla @sec:orb-systems e dal resto del Capitolo 1 ti servono le orbite, i punti fissi attrattivi e l'applicazione di Poincaré. Da N4 ti servono la linearizzazione dei flussi (@thm:lzn-hartman-grobman, @lem:lzn-adapted), la disuguaglianza di Grönwall (@thm:dep-gronwall), la matrice di monodromia (@def:lvar-monodromy) e il moltiplicatore di un ciclo piano (@eq:pbt-multiplier). Da A2 ti servono gli autospazi generalizzati (@def:jor-generalized-eigenspace) e il raggio spettrale (@thm:man-gelfand). Da N3 ti servono il teorema del punto fisso di Banach (@thm:cmap-banach), lo spazio di Banach delle funzioni continue limitate (@thm:nsp-ck-banach) e la disuguaglianza del valor medio (@thm:bder-mean-value).
