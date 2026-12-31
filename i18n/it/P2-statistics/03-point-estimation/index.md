---
title: "Stima puntuale: distorsione, varianza e consistenza"
source: content/P2-statistics/03-point-estimation/index.md
source_hash: "371443dc"
translator: agent
reviewed_by: ""
---

Ana lancia una moneta truccata 10 volte e ottiene 3 teste. Qual è la sua migliore stima della probabilità $p$ di ottenere testa? La frazione $\frac{3}{10}$ è la prima risposta. La regola di Laplace aggiunge una testa e una croce e dà $\frac{4}{12}$. Una terza regola dà $\frac{3 + \sqrt{10}/2}{10 + \sqrt{10}} \approx 0.348$. Ogni regola è una funzione dei dati e ognuna commette errori, perché i dati sono casuali. La @fig:pest-opening mostra l'errore quadratico medio di ogni regola in funzione del valore vero di $p$. La frazione è migliore quando $p$ è vicino a 0 o a 1. La terza regola è migliore quando $p$ è vicino a $\frac12$. Nessuna regola è la migliore per ogni $p$.

::: figure fig:pest-opening {fig=p2-pest-opening width=1}
Gli errori quadratici medi di tre stimatori di $p$ a partire da $X$ teste su $n = 10$ lanci, in funzione del valore vero di $p$. L'asse verticale mostra 100 volte l'errore. Le curve si incontrano: ogni stimatore è il migliore per alcuni valori di $p$.
:::

Questo capitolo rende precisa la domanda «quanto è buono uno stimatore?». Inizia con i modelli statistici: una famiglia di leggi, una per ogni valore di un parametro. Uno stimatore è una funzione dei dati che usiamo per stimare il parametro. Il suo errore quadratico medio è la sua distorsione al quadrato più la sua varianza. Uno stimatore consistente converge al valore vero al crescere del campione, e il metodo dei momenti dà questi stimatori in molti modelli.

La seconda metà del capitolo chiede quali parti dei dati siano rilevanti. Una statistica sufficiente conserva tutte le informazioni sul parametro, e il teorema di fattorizzazione ne trova una. Il teorema di Rao e Blackwell migliora uno stimatore condizionandolo rispetto a una statistica sufficiente, e il teorema di Lehmann e Scheffé mostra quando il risultato è il miglior stimatore non distorto.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere un modello statistico per uno schema di campionamento e decidere se è identificabile;
- calcolare la distorsione, la varianza e l'errore quadratico medio di uno stimatore, e confrontare $S^2$ con la varianza con divisore $n$;
- dimostrare che uno stimatore è consistente dal suo errore quadratico medio o dalla legge dei grandi numeri;
- trovare stimatori con il metodo dei momenti e dimostrare che sono consistenti;
- trovare una statistica sufficiente con il teorema di fattorizzazione e scrivere un modello come famiglia esponenziale;
- migliorare uno stimatore non distorto con il teorema di Rao e Blackwell e trovare uno stimatore non distorto a varianza minima con una statistica sufficiente completa;
- stimare la distorsione, la varianza e l'errore quadratico medio di uno stimatore per simulazione, in Go.

## Prerequisiti

Da P1, Capitolo 4 servono il valore atteso e la varianza (@thm:linearity-expectation, @prop:variance-formula), la disuguaglianza di Chebyshev (@thm:chebyshev-inequality) e la disuguaglianza di Jensen (@thm:jensen). Da P1, Capitoli 5 e 6 servono le leggi classiche (@def:bernoulli, @def:poisson, @def:hypergeometric, @def:normal-law, @def:exponential-law, @def:uniform-law, @def:gamma-law, @thm:gamma-mean-variance). Da P1, Capitolo 7 servono l'indipendenza e la varianza di una somma (@def:independent-random-variables, @thm:variance-of-sum). Da P1, Capitolo 8 servono il valore atteso condizionato, la regola della torre e la formula della varianza condizionata (@def:conditional-expectation, @thm:tower-rule, @thm:total-variance). Da P1, Capitoli da 9 a 11 servono la funzione generatrice dei momenti (@thm:mgf-moments), le leggi dei grandi numeri (@thm:weak-law, @thm:strong-law) e la stima di Berry-Esseen (@prop:berry-esseen). Dal Capitolo 1 servono i campioni i.i.d. e la varianza campionaria $S^2$ (@def:desc-iid-sample, @def:desc-sample-variance), e dal Capitolo 2 l'idea di statistica e di distribuzione campionaria.
