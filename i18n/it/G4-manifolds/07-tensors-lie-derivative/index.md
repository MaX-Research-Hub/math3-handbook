---
title: Tensori, metriche riemanniane e derivata di Lie
source: content/G4-manifolds/07-tensors-lie-derivative/index.md
source_hash: "6b20d8f5"
translator: agent
reviewed_by: ""
---

Una varietà liscia ha vettori tangenti, ma non ha lunghezze. Il toro del Capitolo 1 può essere la superficie di un anello in $\mathbb{R}^3$, oppure il quadrato con i lati opposti incollati, e i due sono diffeomorfi, ma misurano le lunghezze in modo diverso. Per misurare, dobbiamo scegliere un prodotto scalare su ogni spazio tangente, e farlo variare in modo liscio con il punto. Questa scelta è una metrica riemanniana. La @fig:tlie-opening disegna tre metriche con le loro circonferenze unitarie: una piccola circonferenza di un dato raggio intorno a un punto, vista in una carta, è un'ellisse la cui forma dipende dal punto.

::: figure fig:tlie-opening {fig=g4-tlie-opening width=1.0}
Circonferenze di piccolo raggio $\rho = 0.3$ per tre metriche, disegnate in carte. (a) La sfera rotonda nella carta stereografica: le circonferenze crescono allontanandosi dall'origine, poiché la metrica $4(du^2 + dv^2)/(1 + u^2 + v^2)^2$ là è più piccola. (b) Il toro piatto, il quadrato con i lati opposti incollati: tutte le circonferenze sono uguali. (c) Il toro di rotazione con $a = 2$ e $b = 0.75$, negli angoli $(u, v)$: le circonferenze sono vicine a ellissi. Sono più larghe in $u$ sul lato interno del toro, nella fila centrale $v = \pi$, dove $a + b\cos v$ è piccolo.
:::

Un prodotto scalare su $T_pM$ è una forma bilineare, una funzione di due vettori tangenti. Le forme bilineari sugli spazi tangenti sono tensori covarianti, e il capitolo comincia da qui. Un campo di covettori prende un vettore tangente in ogni punto. Il differenziale $df$ di una funzione è il primo esempio. La forma angolare $d\theta$ sul piano privato dell'origine è un campo di covettori che non è il differenziale di alcuna funzione su quell'insieme. I $k$-tensori covarianti prendono $k$ vettori, e formano fibrati vettoriali su $M$, costruiti dal fibrato cotangente come nel Capitolo 6.

Una metrica riemanniana è un campo di $2$-tensori simmetrici e definiti positivi. Con essa misuriamo le lunghezze delle curve, e la lunghezza minima tra due punti è una distanza su $M$. Questa distanza dà di nuovo la topologia di $M$. Ogni varietà ha una metrica, per una partizione dell'unità, quindi ogni varietà è metrizzabile. Una metrica trasforma inoltre il differenziale di una funzione in un campo vettoriale, il suo gradiente.

La seconda metà del capitolo deriva i campi tensoriali lungo un campo vettoriale $X$. Il flusso di $X$ muove un campo tensoriale, e il suo tasso di variazione al tempo $0$ è la derivata di Lie. Sui campi vettoriali è la parentesi di Lie del Capitolo 5. Un campo il cui flusso conserva la metrica è un campo di Killing. Il piano ha tre campi di Killing indipendenti, la sfera rotonda ne ha tre, il toro piatto ne ha due e il toro di rotazione ne ha uno. I campi di Killing rilevano quindi una simmetria che le carte non vedono.

## Obiettivi

Dopo questo capitolo potrai:

- lavorare con campi di covettori, i loro integrali di linea e i loro pullback, e dimostrare che la forma angolare non è il differenziale di una funzione;
- scrivere campi tensoriali covarianti in coordinate, e cambiare le loro componenti da una carta all'altra;
- calcolare le metriche indotte sulle sottovarietà di $\mathbb{R}^N$, come la metrica rotonda di $S^2$ nella carta stereografica e le metriche dei due tori;
- dimostrare che ogni varietà ha una metrica riemanniana, e che la distanza riemanniana induce la topologia della varietà;
- alzare e abbassare indici con una metrica, e calcolare gradienti su varietà riemanniane;
- calcolare derivate di Lie di funzioni, campi vettoriali e campi tensoriali, dal flusso e dalle formule;
- trovare i campi di Killing del piano, della sfera e dei due tori;
- calcolare lunghezze di curve con la regola di Simpson, e derivate di Lie di una metrica con un programma.

## Prerequisiti

Dal Capitolo 2 servono il differenziale, gli spazi cotangenti e il fibrato cotangente (@def:tgt-differential, @def:tgt-cotangent-space, @def:tgt-cotangent-bundle), con le formule @eq:tgt-df-coordinates e @eq:tgt-covector-change. Dal Capitolo 3 servono le sottovarietà regolari (@def:sie-embedded-submanifold) e le immersioni (@def:sie-immersion). Dal Capitolo 4 servono le partizioni dell'unità (@thm:pou-partition-exists). Dal Capitolo 5 servono i campi vettoriali, i flussi, la parentesi di Lie e la derivata di un campo lungo un flusso (@def:vff-vector-field, @thm:vff-fundamental-flows, @def:vff-lie-bracket, @prop:vff-lie-derivative). Dal Capitolo 6 servono i fibrati vettoriali, le sezioni e le costruzioni della @sec:vbd-constructions (@def:vbd-vector-bundle, @def:vbd-section). Da A2 servono le [[bilinear-form|forme bilineari]], gli [[dual-space|spazi duali]] e i [[tensor-product|prodotti tensoriali]] (@def:form-bilinear, @def:tp-tensor-product). Da N2 servono gli [[line-integral|integrali di linea]] e il [[angle-field|campo angolare]] (@def:line-integral-vector, @def:angle-field). Da G1 servono gli [[metrizable-space|spazi metrizzabili]] (@def:metz-metrizable).
