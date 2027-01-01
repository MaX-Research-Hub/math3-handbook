---
title: Selezione del modello e validazione incrociata
source: content/C5-data-analysis/06-model-selection/index.md
source_hash: "b4f5b9cd"
translator: agent
reviewed_by: ""
---

Quale polinomio della potenza prevede meglio la percorrenza di un'automobile? Qui adattiamo polinomi a 50 automobili e misuriamo ogni adattamento sulle altre 342 (@fig:msel-opening). L'errore sulle 50 automobili diminuisce a ogni grado. L'errore sulle nuove automobili è minimo al grado 2 e poi cresce rapidamente.

::: figure fig:msel-opening {fig=c5-msel-opening width=0.85}
L'errore di addestramento e l'errore di prova degli adattamenti polinomiali di grado da 1 a 12 della percorrenza in funzione della potenza, su una scala di potenze di dieci. Gli adattamenti usano 50 automobili di addestramento e vengono misurati sulle altre 342 automobili. L'errore di prova è minimo al grado 2, 19.1, e raggiunge 5268 al grado 8 e $6.6 \cdot 10^{8}$ al grado 12.
:::

Quindi l'adattamento migliore sui dati a disposizione non è il modello migliore. Questo capitolo suddivide l'errore di prova in rumore, distorsione e varianza, e lo stima dai dati di addestramento in tre modi: con una penalità aggiunta all'errore di addestramento, con validazione incrociata e con il bootstrap. Mostra anche come una stima onesta diventa disonesta quando il modello viene scelto prima della stima.

I programmi sono in `examples/C5/selection/`.

## Obiettivi

Dopo questo capitolo potrai:

- distinguere l'errore di addestramento dall'errore di prova e riconoscere il sovradattamento in un grafico di entrambi rispetto alla complessità;
- dimostrare la decomposizione distorsione-varianza dell'errore di prova in un punto e calcolare i suoi termini per i lisciatori lineari e per i primi vicini;
- dimostrare che l'ottimismo dell'errore di addestramento è una somma di covarianze e usare il $C_p$ di Mallows, l'AIC e il BIC;
- calcolare la validazione incrociata a k blocchi, la scorciatoia leave-one-out per i minimi quadrati penalizzati e la validazione incrociata generalizzata;
- scegliere un peso con validazione incrociata con la regola di un errore standard e mantenere ogni scelta all'interno dei blocchi;
- stimare un errore di previsione con il bootstrap e spiegare perché la stima bootstrap semplice è troppo piccola.

## Prerequisiti

Da P2 ti servono l'[[mean-squared-error|errore quadratico medio]] e la sua decomposizione in varianza e distorsione al quadrato (@thm:pest-bias-variance). Ti serve anche l'[[maximum-likelihood-estimator|stimatore di massima verosimiglianza]] (@def:mle-mle), la sua legge asintotica (@thm:mle-asymptotic-normal) e la [[kullback-leibler-divergence|divergenza di Kullback-Leibler]] (@def:mle-kl). P2 fornisce anche la [[hat-matrix|matrice cappello]], la [[cross-validation|validazione incrociata]] leave-one-out e la sua scorciatoia (@def:ols-loocv, @thm:ols-loocv-shortcut), la [[ridge-regression|regressione ridge]] (@def:ols-ridge) e il [[bootstrap-sample|campione bootstrap]] (@def:boot-bootstrap-law). Da A1 ti serve la [[trace|traccia]]. Dal Capitolo 2 ti servono le automobili e l'[[basis-expansion|espansione in base]] polinomiale (@def:linm-basis-expansion, @sec:linm-basis). Dal Capitolo 4 ti servono i vini, i [[effective-degrees-of-freedom|gradi di libertà effettivi]] (@def:rgl-effective-df, @thm:rgl-effective-df) e il percorso del [[lasso|lasso]] (@alg:rgl-lasso-cd).
