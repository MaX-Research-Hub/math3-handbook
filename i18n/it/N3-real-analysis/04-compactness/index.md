---
title: Compattezza
source: content/N3-real-analysis/04-compactness/index.md
source_hash: "781def0e"
translator: agent
reviewed_by: ""
---

In N1, una funzione continua su un intervallo chiuso e limitato $[a, b]$ ammette un valore massimo ed è uniformemente continua. Entrambe le dimostrazioni prendono una successione in $[a, b]$ ed estraggono una sottosuccessione convergente, per il teorema di Bolzano-Weierstrass (@thm:bolzano-weierstrass). Su un intervallo aperto, o su tutto $\mathbb{R}$, entrambi i risultati non valgono. Dunque l'intervallo $[a, b]$ possiede una proprietà che $(a, b)$ e $\mathbb{R}$ non hanno, e questo capitolo la definisce e la studia in ogni spazio metrico.

::: figure fig:cpt-opening {fig=n3-cpt-opening width=1}
Un ricoprimento aperto di $[0, 1]$: ogni punto $x$ di $[0, 1]$ riceve un intervallo aperto che lo contiene, più largo verso destra, e un campione di tali intervalli è disegnato in grigio. Dodici degli intervalli, disegnati a colori, si sovrappongono e coprono già $[0, 1]$.
:::

La proprietà ha tre forme. Un insieme è compatto quando ogni famiglia di insiemi aperti che lo copre ammette una sottofamiglia finita che ancora lo copre, come nella @fig:cpt-opening. È sequenzialmente compatto quando ogni successione in esso ammette una sottosuccessione che converge a un suo punto. È totalmente limitato quando per ogni $\varepsilon > 0$ un numero finito di palle di raggio $\varepsilon$ lo copre. Il teorema principale del capitolo afferma che compattezza, compattezza sequenziale e completezza più totale limitatezza significano la stessa cosa in uno spazio metrico.

In $\mathbb{R}^m$ gli insiemi compatti sono gli insiemi chiusi e limitati. Questo è il teorema di Heine-Borel, e il capitolo lo dimostra due volte. Negli spazi di successioni e di funzioni gli insiemi chiusi e limitati non sono sempre compatti: i versori di $\ell^2$ formano una successione limitata priva di sottosuccessione convergente. Un insieme di successioni i cui termini sono piccoli in coda, come il cubo di Hilbert, può invece essere compatto. La compattezza si conserva per prodotti finiti e numerabili. Il capitolo si conclude con l'insieme di Cantor, un sottoinsieme compatto di $[0, 1]$ che è non numerabile e non contiene alcun intervallo.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un insieme è compatto a partire dai ricoprimenti aperti, dalle successioni o dalle $\varepsilon$-reti finite;
- dimostrare che un insieme compatto è chiuso e limitato, e fornire insiemi chiusi e limitati che non sono compatti;
- trovare un numero di Lebesgue di un ricoprimento aperto di un insieme compatto e usarlo per passare dalle successioni ai ricoprimenti;
- dimostrare il teorema di Heine-Borel, e mostrare che la palla unitaria chiusa di $\ell^2$ non è compatta;
- usare la proprietà dell'intersezione finita, e dimostrare che prodotti numerabili di spazi metrici compatti sono compatti;
- descrivere i punti dell'insieme di Cantor tramite le loro cifre ternarie, e dimostrare che l'insieme è compatto, perfetto e non numerabile.

## Prerequisiti

Dal Capitolo 1 servono gli spazi metrici, le palle, gli insiemi limitati, il diametro, gli spazi di successioni e le metriche prodotto (@def:ms-metric-space, @def:ms-ball, @def:ms-bounded, @def:ms-diameter, @def:ms-sequence-spaces, @def:ms-product-metric). Dal Capitolo 2 servono gli insiemi aperti e chiusi, i limiti, i punti isolati, l'interno e gli spazi separabili (@def:mtop-open-set, @def:mtop-closed-set, @def:mtop-limit, @thm:mtop-closed-sequential, @def:mtop-isolated-point, @def:mtop-interior, @def:mtop-separable). Dal Capitolo 3 servono le successioni di Cauchy, gli spazi completi e gli insiemi chiusi incapsulati (@def:cmpl-cauchy, @prop:cmpl-cauchy-bounded, @def:cmpl-complete, @thm:cmpl-closed-subspace, @thm:cmpl-cantor-intersection). Da N1 servono le sottosuccessioni e il teorema di Bolzano-Weierstrass (@def:subsequence, @thm:bolzano-weierstrass). Da F1 servono gli insiemi numerabili e non numerabili e il ragionamento diagonale (@def:countable, @def:uncountable, @thm:cantor-diagonal).
