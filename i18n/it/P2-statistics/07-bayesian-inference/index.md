---
title: "Inferenza bayesiana con leggi a priori coniugate"
source: content/P2-statistics/07-bayesian-inference/index.md
source_hash: "7496a330"
translator: agent
reviewed_by: ""
---

Minh pianta 20 semi di una nuova varietà e 14 germogliano. Che cosa sa ora sul tasso di germinazione $p$? Il Capitolo 4 dà un solo numero, $\hat p = 0.7$, e il Capitolo 5 dà un intervallo con una copertura dichiarata. Questo capitolo tratta $p$ stesso come incerto e gli assegna una legge. Prima dell'esperimento, ciò che Minh pensa di $p$ è una densità, la legge a priori. Dopo l'esperimento, la regola di Bayes la trasforma in una nuova densità, la legge a posteriori. La @fig:conj-opening mostra le due densità e la verosimiglianza che le collega.

::: figure fig:conj-opening {fig=p2-conj-opening width=0.8}
Il tasso di germinazione dopo 14 semi su 20. La legge a priori $\operatorname{Beta}(2, 2)$ (tratteggiata) è ampia e centrata in $\frac12$. La verosimiglianza $p^{14}(1-p)^6$, normalizzata ad area 1 (punteggiata), ha un picco nello stimatore di massima verosimiglianza 0.7. La legge a posteriori $\operatorname{Beta}(16, 8)$ (linea continua) sta tra le altre due ed è più stretta di tutte e due.
:::

La legge a posteriori è una risposta completa: dà la probabilità di qualsiasi affermazione su $p$, per esempio $P(p > 0.5 \mid \text{dati}) = 0.953$. Per quasi tutte le leggi a priori la legge a posteriori non ha una forma chiusa. Per alcune coppie di modello e legge a priori, la legge a posteriori appartiene alla stessa famiglia della legge a priori e l'aggiornamento cambia soltanto i parametri. Queste coppie coniugate sono l'oggetto del capitolo. Forniscono risposte esatte con matita e carta e mostrano il comportamento generale dell'inferenza bayesiana che i volumi successivi calcolano per simulazione.

Le prime tre sezioni trovano leggi a posteriori: la regola di Bayes per un parametro, la coppia beta-binomiale, e le coppie gamma, normale e delle famiglie esponenziali. Le tre sezioni successive le usano: sintesi e intervalli di credibilità, stimatori di Bayes da una funzione di perdita, e previsioni di nuovi dati. Le ultime tre sezioni discutono la scelta della legge a priori, il modello normale con due parametri incogniti, e il comportamento per campioni grandi, dove la legge a posteriori dimentica quella a priori e i fattori di Bayes confrontano modelli.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare una legge a posteriori da una legge a priori e una verosimiglianza, su una griglia o in forma chiusa;
- aggiornare le leggi a priori coniugate beta, gamma e normale, e spiegare la media a posteriori come media pesata;
- trovare la legge a priori coniugata di una famiglia esponenziale;
- calcolare intervalli a code uguali e intervalli della massima densità a posteriori, e spiegare in che modo differiscono dagli intervalli di confidenza;
- ricavare stimatori di Bayes per la perdita quadratica e assoluta;
- calcolare probabilità predittive a posteriori;
- scegliere tra leggi a priori piatte, informative e di Jeffreys, e verificare se una legge a priori impropria dà una legge a posteriori propria;
- dimostrare che la legge a posteriori si concentra sul valore vero, e calcolare un fattore di Bayes.

## Prerequisiti

Da P1 ti servono la regola di Bayes (@thm:bayes), la legge delle probabilità totali (@thm:total-probability), le densità condizionate (@def:conditional-density), la regola della torre (@thm:tower-rule) e la disuguaglianza di Chebyshev (@thm:chebyshev-inequality). Ti servono anche le leggi binomiale, di Poisson e normale (@def:binomial, @def:poisson, @def:normal-law) e le leggi gamma e beta (@def:gamma-law, @def:beta-law, @prop:cl-beta-function). Dal Capitolo 2 ti servono la legge $t$ (@def:sdist-t) e le leggi di un campione normale (@thm:sdist-normal-sample). Dal Capitolo 3 ti servono le famiglie esponenziali (@def:pest-exponential-family), la sufficienza (@thm:pest-factorization) e la distorsione (@def:pest-bias). Dal Capitolo 4 ti servono la verosimiglianza (@def:mle-likelihood) e l'informazione di Fisher (@def:mle-fisher-information). Dal Capitolo 5 ti serve l'intervallo $t$ (@thm:cint-t-interval) e la copertura (@def:cint-coverage).
