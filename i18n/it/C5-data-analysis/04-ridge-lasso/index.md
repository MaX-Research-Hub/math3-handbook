---
title: Regressione ridge e lasso
source: content/C5-data-analysis/04-ridge-lasso/index.md
source_hash: "923f2a43"
translator: agent
reviewed_by: ""
---

I minimi quadrati sui vini rossi del Capitolo 1 usano tutte le undici misure e alcuni dei loro coefficienti non sono distinguibili da 0 (@fig:rgl-opening). Due stimatori accettano una piccola distorsione in cambio di una varianza minore. La regressione ridge aggiunge la penalità $\lambda \lVert b \rVert^2$ e riduce l'adattamento lungo le direzioni principali. Il lasso aggiunge $\lambda \lVert b \rVert_1$ e pone alcuni coefficienti esattamente a 0, così sceglie anche le misure.

::: figure fig:rgl-opening {fig=c5-rgl-opening width=0.85}
Minimi quadrati sui 1199 vini di addestramento standardizzati della @sec:rgl-opening. Ogni riga è una misura: il punto è il rispettivo coefficiente e la barra si estende di due errori standard per parte. Le righe sono ordinate per coefficiente.
:::

Il capitolo adatta entrambi ai vini e verifica ogni previsione su 400 vini che nessun adattamento vede. Calcola il lasso con discesa per coordinate e il suo percorso completo con regressione all'angolo minimo. Una simulazione mostra poi quando il lasso individua i veri coefficienti non nulli e l'ultima sezione dimostra una stima del suo errore.

I programmi sono in `examples/C5/shrink/`.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare una regressione ridge con la decomposizione ai valori singolari e calcolare i suoi gradi di libertà effettivi;
- interpretare la regressione ridge come una moda a posteriori e come un problema ai minimi quadrati in una palla;
- enunciare e usare le condizioni di ottimalità del lasso e risolverlo con la discesa per coordinate e le partenze a caldo;
- dimostrare che il percorso del lasso è lineare a tratti e calcolarlo con regressione all'angolo minimo;
- confrontare regressione ridge, lasso e minimi quadrati su dati di prova e dire che cosa il confronto non mostra;
- dimostrare il tasso lento del lasso ed enunciare quando recupera il supporto vero.

## Prerequisiti

Da P2 ti servono la [[multicollinearity|multicollinearità]] di una matrice del disegno, il [[variance-inflation-factor|fattore di inflazione della varianza]] (@prop:ols-vif), la [[ridge-regression|regressione ridge]] (@def:ols-ridge, @prop:ols-ridge-svd, @thm:ols-ridge-mse), la [[hat-matrix|matrice cappello]] e la [[prior-distribution|legge a priori]] e la [[posterior-distribution|a posteriori]] di un modello bayesiano. Da A1 ti servono i [[least-squares-solution|minimi quadrati]], i [[singular-value|valori singolari]], la [[trace|traccia]] e le matrici [[positive-definite|definite positive]]. Da C3 ti serve la [[tikhonov-regularization|regolarizzazione di Tikhonov]] come filtro (@thm:svdc-filter). Da C4 ti servono i [[subgradient|sottogradienti]] e il [[subdifferential|sottodifferenziale]] (@def:cvxf-subgradient, @prop:cvxf-optimality-subgradient, @prop:cvxf-subdifferential-rules), la [[soft-thresholding|soglia morbida]] (@def:prox-soft-thresholding, @prop:prox-soft-thresholding), il [[lasso|lasso]] e il metodo del gradiente prossimale (@def:prox-lasso, @alg:prox-ista) e la [[coordinate-descent|discesa per coordinate]] (@alg:gdes-coordinate). Dal Capitolo 1 ti servono i [[standardized-data|dati standardizzati]] (@def:dmx-standardized) e dal Capitolo 3 le [[principal-direction|direzioni principali]] (@def:eym-scores).
