---
title: "Intervalli di confidenza"
source: content/P2-statistics/05-interval-estimation/index.md
source_hash: "ce667c41"
translator: agent
reviewed_by: ""
---

Nello studio sul sonno di Student, dieci pazienti hanno dormito in media $\bar x = 1.58$ ore in più con il secondo farmaco rispetto al primo (@ex:desc-sleep-data). Il numero 1.58 è una stima puntuale. Altri dieci pazienti darebbero un'altra media, quindi una relazione deve dare un intervallo di valori plausibili. Il metodo di Student dà l'intervallo $[0.70, 2.46]$ ore. È costruito in modo che il 95% degli intervalli che il metodo produce, su tutti i campioni possibili, contenga la media vera. La @fig:cint-hundred-intervals mostra il metodo all'opera su 100 studi simulati.

::: figure fig:cint-hundred-intervals {fig=p2-cint-opening width=1}
Cento intervalli $t$ al 95%, ognuno da un campione normale simulato di dimensione 10 con media $\mu = 1.58$ e deviazione standard $\sigma = 1.23$. La linea verticale è $\mu$. Sei intervalli, in colore, non la contengono; il numero atteso è 5.
:::

P1 ha incontrato il primo intervallo, $\bar X_n \pm 1.96 \frac{S_n}{\sqrt n}$, come applicazione del teorema del limite centrale (@def:confidence-interval). Il suo livello è solo approssimato, e solo per $n$ grandi. Questo capitolo costruisce intervalli con un livello esatto per piccoli campioni normali, a partire dalle leggi del Capitolo 2. Tratta due campioni, una proporzione e qualsiasi modello con una verosimiglianza. Mostra inoltre che un metodo può allontanarsi molto dal livello dichiarato, e come calcolare il livello effettivo.

Il capitolo inizia con il significato del livello come proprietà di un metodo (@sec:cint-meaning). Un pivot trasforma una legge in un intervallo (@sec:cint-pivots), prima per un campione normale e poi per due (@sec:cint-two-samples). Le proporzioni richiedono attenzione, perché i dati sono discreti (@sec:cint-proportion). Per campioni grandi, lo stimatore di massima verosimiglianza del Capitolo 4 dà intervalli in ogni modello regolare, oppure con il suo errore standard (@sec:cint-wald) oppure dalla verosimiglianza stessa (@sec:cint-likelihood). Le ultime due sezioni prevedono un'osservazione nuova, scelgono una dimensione del campione e danno più intervalli contemporaneamente.

## Obiettivi

Dopo questo capitolo potrai:

- spiegare che cosa significa il livello di un intervallo di confidenza e cosa non significa;
- costruire un intervallo da un pivot, e ricavare l'intervallo $t$, l'intervallo per una varianza e l'intervallo per un tasso esponenziale;
- confrontare due medie con l'intervallo combinato, quello di Welch e quello per dati accoppiati, e due varianze con la legge $F$;
- dare gli intervalli di Wald, di Wilson e di Clopper-Pearson per una proporzione, e calcolare la loro copertura esatta in Go;
- costruire intervalli di Wald e intervalli di verosimiglianza dallo stimatore di massima verosimiglianza, e usare una trasformazione che stabilizza la varianza;
- dare un intervallo di previsione, determinare la dimensione del campione per un'ampiezza scelta e dare più intervalli che valgono insieme.

## Prerequisiti

Da P1 ti servono il primo intervallo di confidenza (@def:confidence-interval), le leggi binomiale, di Poisson, normale e beta (@def:binomial, @def:poisson, @def:normal-law, @def:beta-law), la maggiorazione dell'unione (@thm:union-bound), il teorema del limite centrale (@thm:clt) e la convergenza in legge (@def:convergence-in-distribution). Dal Capitolo 1 ti servono i dati sul sonno (@ex:desc-sleep-pairs), la legge di una statistica d'ordine (@prop:desc-order-statistic-cdf) e la disuguaglianza DKW (@thm:desc-dkw). Dal Capitolo 2 ti servono le leggi di un campione normale (@thm:sdist-normal-sample, @cor:sdist-t-normal-sample), le leggi $t$ e $F$ (@def:sdist-t, @def:sdist-f), il teorema di Slutsky (@thm:sdist-slutsky) e il metodo delta (@prop:sdist-delta-method). Dal Capitolo 4 ti servono l'informazione di Fisher e la normalità asintotica dello stimatore di massima verosimiglianza (@def:mle-fisher-information, @thm:mle-asymptotic-normal). I punti $z_\alpha$, $t_{k,\alpha}$, $\chi^2_{k,\alpha}$ e $F_{m,n,\alpha}$ si trovano nelle tavole in fondo al volume (@sec:p2-tables).
