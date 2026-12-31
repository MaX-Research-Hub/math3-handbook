---
title: "Test dei ranghi e di permutazione"
source: content/P2-statistics/08-rank-permutation-tests/index.md
source_hash: "6f325f91"
translator: agent
reviewed_by: ""
---

Sara ha 8 piante di fagiolo. Ne sceglie 4 a caso per provare un nuovo fertilizzante. Dopo tre settimane le altezze in centimetri sono 31, 32, 30, 28 per le piante trattate e 24, 22, 25, 29 per le altre. Le piante trattate sono più alte in media di 5.25 cm. La causa è il fertilizzante, oppure il gruppo trattato ha solo avuto per caso le piante più grandi?

Un test $t$ risponderebbe con un modello: due campioni normali con varianze uguali. Otto valori non possono confermare un modello così. La scelta casuale di Sara dà una risposta diversa. Se il fertilizzante non avesse nessun effetto, ogni pianta sarebbe cresciuta fino alla stessa altezza in tutti e due i gruppi, e il suo sorteggio ha reso ognuna delle $\binom{8}{4} = 70$ suddivisioni delle 8 altezze ugualmente probabile. La @fig:perm-opening calcola la differenza tra le medie per ogni suddivisione. Solo 2 delle 70 suddivisioni danno una differenza di 5.25 o maggiore, quindi la probabilità di una suddivisione così estrema come la sua è $\frac{2}{70} = 0.029$. Nessuna legge normale è entrata in questo calcolo.

::: figure fig:perm-opening {fig=p2-perm-opening width=0.82}
(a) Le 8 altezze di Sara, con le piante trattate piene e le altre vuote. (b) Le differenze delle medie per tutte le 70 suddivisioni delle 8 altezze in due gruppi di 4, come istogramma. Le due suddivisioni a 5.25 o maggiore, quella osservata e un'altra, sono scure.
:::

Questo capitolo costruisce test di questo tipo. Il loro livello vale per ogni legge continua e serve una sola ipotesi: una simmetria dei dati sotto l'ipotesi. Il capitolo inizia con le variabili interscambiabili e la legge uniforme dei loro ranghi. Presenta poi i classici test dei ranghi, il test dei segni, il test dei ranghi con segno e il test della somma dei ranghi, con le loro leggi esatte sotto l'ipotesi nulla e i loro stimatori. Il test di permutazione mantiene i valori dei dati, e dimostriamo che le sue versioni esatta e Monte Carlo hanno il loro livello. Vengono poi i test per più gruppi e per l'indipendenza, il test di Kolmogorov-Smirnov per una legge intera, e una misura di quanto questi test costano quando i dati sono normali.

## Obiettivi

Dopo questo capitolo potrai:

- spiegare l'interscambiabilità e dimostrare che i ranghi di un campione continuo i.i.d. sono uniformi;
- eseguire il test dei segni, il test dei ranghi con segno e il test della somma dei ranghi, con le loro leggi esatte sotto l'ipotesi nulla e approssimazioni normali, e calcolare gli intervalli corrispondenti e la stima di Hodges-Lehmann;
- eseguire test di permutazione esatti e Monte Carlo e dimostrare che hanno il loro livello;
- usare il test di Kruskal-Wallis, le correlazioni tra ranghi di Spearman e Kendall, e il test di Kolmogorov-Smirnov;
- confrontare test con l'efficienza relativa asintotica e la potenza simulata;
- calcolare leggi esatte sotto l'ipotesi nulla mediante programmazione dinamica in Go.

## Prerequisiti

Da P1 ti servono le leggi binomiale e ipergeometrica (@def:binomial, @def:hypergeometric, @prop:normal-approximation-binomial), le funzioni generatrici (@def:pgf, @thm:pgf-sum-independent), la funzione quantile (@def:quantile-function), le stime Monte Carlo (@def:monte-carlo-estimator, @thm:monte-carlo-error) e la distanza di Kolmogorov-Smirnov (@prop:sim-ks-free). Dal Capitolo 1 servono le statistiche d'ordine, la funzione di ripartizione empirica e il teorema di Glivenko-Cantelli (@def:desc-order-statistics, @def:desc-ecdf, @thm:desc-glivenko-cantelli). Dal Capitolo 2 serve il teorema di Slutsky (@thm:sdist-slutsky), dal Capitolo 5 la copertura e l'intervallo di Welch (@def:cint-coverage, @prop:cint-welch), e dal Capitolo 9 il bootstrap parametrico e il livello di un test Monte Carlo (@def:boot-parametric, @prop:boot-test-level). Dal Capitolo 6 serve il linguaggio dei test: ipotesi, statistiche del test, valori p, livello e potenza (@def:hyt-hypotheses, @def:hyt-test, @def:hyt-p-value, @def:hyt-size, @def:hyt-power-function), i test randomizzati (@def:hyt-randomized) e i test $t$ (@prop:hyt-t-test, @prop:hyt-two-sample).
