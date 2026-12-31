---
title: "Triangolazioni, la caratteristica di Eulero e il teorema di Gauss-Bonnet globale"
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/index.md
source_hash: "ad44ed7f"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha calcolato la curvatura totale $\iint K\,dA$ di due superfici: $4\pi$ per una sfera di qualsiasi raggio, e $0$ per un toro di rotazione di qualsiasi dimensione. Nessuno dei due numeri dipende dalla dimensione o dalla forma, e le maglie dell'ultima sezione di quel capitolo hanno dato gli stessi due numeri fino all'ultima cifra. Questo capitolo spiega perché. Il teorema di Gauss-Bonnet locale del Capitolo 9 vale per una piccola regione in una carta. Tagliamo una superficie compatta in piccoli triangoli, applichiamo il teorema locale a ogni triangolo e sommiamo. Le curvature geodetiche degli spigoli si cancellano, gli angoli nei vertici danno un multiplo di $2\pi$, e quello che resta è un conteggio di vertici, spigoli e triangoli. La @fig:ggb-opening mostra il risultato per tre superfici.

::: figure fig:ggb-opening {fig=g3-ggb-opening width=1.0}
Una sfera, un toro e una superficie con due buchi. Sotto ogni superficie: la sua caratteristica di Eulero $\chi$ e la sua curvatura totale $\iint K\,dA = 2\pi\chi$. Ogni superficie ha un colore dove $K > 0$ e un secondo colore dove $K < 0$, attorno ai buchi. Una superficie con più buchi ha curvatura più negativa.
:::

Il conteggio è la caratteristica di Eulero $\chi = V - E + F$. Eulero scoprì che vale $2$ per ogni poliedro convesso. Il teorema di Gauss-Bonnet dice che $\iint_S K\,dA = 2\pi\chi(S)$ per ogni superficie compatta orientata. Il primo membro è geometria: $K$ cambia da punto a punto quando deformiamo la superficie. Il secondo membro è topologia: è un intero e non cambia. Quindi, quando ammacchiamo una sfera, la curvatura che l'ammaccatura toglie in un punto ricompare in un altro. Lo stesso teorema conta gli zeri di un campo vettoriale su una superficie, con i loro indici, e vale in modo esatto per un poliedro, dove è il teorema di Cartesio sui difetti angolari.

## Obiettivi

Dopo questo capitolo saprai:

- definire regioni regolari e le loro triangolazioni, e triangolare la sfera, il toro e le superfici di genere superiore;
- calcolare la caratteristica di Eulero di una triangolazione, dimostrare che un raffinamento non la cambia, e dimostrare la formula di Eulero per i poliedri convessi;
- enunciare e dimostrare il teorema di Gauss-Bonnet per una regione regolare e per una superficie compatta orientata, e usarlo per calcolare curvature totali;
- concludere che la caratteristica di Eulero non dipende dalla triangolazione, e ricavarne conseguenze sul segno della curvatura e sulle geodetiche chiuse;
- mettere in relazione il genere di una superficie con la sua caratteristica di Eulero, ed enunciare la classificazione delle superfici compatte orientabili;
- calcolare l'indice di uno zero isolato di un campo vettoriale, e dimostrare il teorema di Poincaré-Hopf e il teorema della palla pelosa;
- dimostrare il teorema di Cartesio e il teorema di Gauss-Bonnet discreto, e verificarli al computer su maglie di genere da $0$ a $3$.

## Che cosa ti serve

Ti servono il teorema di Gauss-Bonnet locale (@thm:lgb-gauss-bonnet) con le regioni semplici (@def:lgb-simple-region), i poligoni curvilinei (@def:lgb-curvilinear-polygon) e i loro angoli esterni (@def:lgb-exterior-angle) del Capitolo 9, e il lemma del riferimento (@lem:lgb-frame). Dal Capitolo 8 ti servono la derivata covariante lungo una curva, la curvatura geodetica e le geodetiche. Dal Capitolo 6 ti servono la curvatura gaussiana (@def:gcv-gauss-curvature), e la curvatura totale (@def:gcv-total-curvature) della sfera e del toro (@prop:gcv-torus-total). Ti servono inoltre il punto ellittico di una superficie compatta (@thm:gcv-compact-elliptic) e il difetto angolare di una maglia (@def:gcv-angle-defect). Dal Capitolo 3 ti servono le superfici orientabili (@def:rsf-orientable). Da N2 ti servono il teorema di Green (@thm:green-general) e il numero di avvolgimento di una curva piana (@def:winding-number).
