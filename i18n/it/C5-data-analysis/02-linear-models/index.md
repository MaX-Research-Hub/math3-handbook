---
title: Modelli lineari in pratica
source: content/C5-data-analysis/02-linear-models/index.md
source_hash: "bdd09a02"
translator: agent
reviewed_by: ""
---

Quante miglia per gallone perde un'automobile per ogni migliaio di libbre di peso aggiuntivo? La @fig:linm-opening rappresenta la percorrenza di 392 automobili in funzione del loro peso, con la retta dei minimi quadrati. La retta dice 7.6 miglia per gallone. Ma i punti si curvano, le automobili provengono da tre regioni, alcune si trovano lontane dalla retta e la dispersione varia con il peso. In questo capitolo si adattano modelli lineari che tengono conto di ciascuno di questi fatti.

::: figure fig:linm-opening {fig=c5-linm-opening width=0.85}
La percorrenza delle 392 automobili complete di Auto MPG in funzione del peso. La retta dei minimi quadrati $\hat y = 46.22 - 7.65\, x$, con $x$ il peso in 1000 libbre, scende da circa 34.0 miglia al gallone a 1600 libbre a circa 7.2 a 5100 libbre. La nuvola si piega: è ripida per le auto leggere e più piatta per le auto pesanti.
:::

P2 Capitolo 10 ha dato la teoria del modello lineare. Questo capitolo riguarda la pratica, su una tabella reale: calcolo stabile, curve e categorie, diagnostiche e adattamenti che resistono ai valori anomali o seguono un quantile. I programmi sono in `examples/C5/linmodel`.

## Obiettivi

Dopo questo capitolo potrai:

- adattare un modello lineare con QR di Householder e dimostrare come la centratura cambia il numero di condizionamento;
- adattare polinomi e spline di regressione, stimare il condizionamento di una matrice del disegno di Vandermonde e calcolare B-spline;
- codificare un predittore categorico e le sue interazioni, e spiegare perché un modello con interazioni conserva gli effetti principali;
- leggere grafici dei residui, valori di leva e distanze di Cook, e trasformare la risposta;
- dimostrare che un punto anomalo può compromettere i minimi quadrati, e adattare un M-stimatore di Huber con IRLS dimostrando che ogni passo riduce la funzione obiettivo;
- dimostrare che un quantile campionario minimizza la perdita quantilica, e adattare una regressione quantilica con il metodo del simplesso.

## Prerequisiti

Da P2 Capitolo 10: il [[linear-regression-model|modello di regressione lineare]], la [[design-matrix|matrice del disegno]] e le [[indicator-regressor|indicatrici]] (@def:ols-design-matrix), lo [[least-squares-estimator|stimatore dei minimi quadrati]] (@thm:ols-estimator-formula), la [[hat-matrix|matrice cappello]] (@prop:ols-hat-properties), gli [[hat-value|valori di leva]] e la [[cooks-distance|distanza di Cook]] (@def:ols-hat-value, @def:ols-cooks-distance). Da P2 Capitolo 12: il test F (@thm:nlm-f-test) e i [[weighted-least-squares|minimi quadrati pesati]] (@def:nlm-gls). Da P2 Capitolo 1: la [[median|mediana]], il [[sample-quantile|quantile campionario]] e la [[median-absolute-deviation|deviazione mediana assoluta]] (@def:desc-sample-quantile, @def:desc-mad). Da A1: le [[normal-equations|equazioni normali]], i minimi quadrati con QR e il [[condition-number|numero di condizionamento]] (@thm:normal-equations, @thm:least-squares-qr, @def:condition-number). Da C3 Capitolo 4: QR di Householder e la sua stabilità all'indietro (@thm:qrl-ls-backward-stable). Da C1 Capitolo 3: la [[vandermonde-matrix|matrice di Vandermonde]] e le [[cubic-spline|spline cubiche]] (@def:itp-vandermonde, @def:itp-spline). Da C4: le [[convex-function|funzioni convesse]] e i [[subgradient|sottogradienti]] (Capitolo 2), il [[linear-program|programma lineare]], il suo duale e il [[simplex-method|metodo del simplesso]] (Capitolo 5, @def:lpsx-dual, @thm:lpsx-duality, @alg:lpsx-revised). Dal Capitolo 1: i dati Auto MPG e il rango di una codifica one-hot (@prop:dmx-one-hot-rank).
