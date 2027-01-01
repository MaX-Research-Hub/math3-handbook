---
title: Classificazione
source: content/C5-data-analysis/05-classification/index.md
source_hash: "ae210eff"
translator: agent
reviewed_by: ""
---

La @fig:clf-opening mostra 569 tumori mammari su due misurazioni dei loro nuclei cellulari. Ogni tumore è maligno o benigno, e le due categorie si sovrappongono. Un classificatore è una regola che assegna la classe di un nuovo tumore a partire dalle sue misurazioni. In questo capitolo costruiamo queste regole e chiediamo con quale frequenza sbagliano.

::: figure fig:clf-opening {fig=c5-clf-opening width=0.95}
I 569 tumori dei dati WDBC in funzione del raggio medio dei nuclei (orizzontale) e dei punti concavi medi del loro profilo (verticale). I punti pieni sono i 212 tumori maligni e i punti vuoti i 357 benigni. La linea tratteggiata è la regola della @sec:clf-opening: un tumore con valore superiore a 0.04846 viene chiamato maligno. Commette 13 errori sui 169 tumori di prova.
:::

La regola migliore possibile, il classificatore di Bayes, richiede la legge dei dati, che noi non conosciamo. Ciascun metodo del capitolo la stima a modo suo. Classi gaussiane producono confini lineari e quadratiche. Il modello logistico adatta direttamente la probabilità di ciascuna classe, con il metodo di Newton. La regola dei primi vicini interroga i punti di addestramento vicini a quello nuovo. In conclusione confrontiamo le quattro regole sugli stessi tumori di prova in base agli errori e alle curve ROC.

I programmi si trovano in `examples/C5/classify/`.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare che il classificatore di Bayes ha il tasso di errore minimo, e spostare la sua soglia in presenza di costi non uniformi;
- adattare l'analisi discriminante lineare e quadratica, e trovare le direzioni discriminanti di Fisher come problema agli autovalori generalizzato;
- adattare un modello di regressione logistica con i minimi quadrati a pesi ricalcolati in modo iterativo, e stabilire quando la stima esiste;
- adattare il modello logistico multinomiale con il metodo di Newton usando l'hessiana della funzione softmax;
- classificare con i k primi vicini, e osservare l'effetto di k e della standardizzazione;
- tracciare una curva ROC, e leggere la sua area come probabilità che un tumore maligno ottenga un punteggio superiore a uno benigno.

## Prerequisiti

Da P1 ti servono la [[conditional-probability|probabilità condizionale]] e la regola di Bayes (@def:conditional-probability, @thm:bayes). Da P2 ti serve la [[multivariate-normal-distribution|normale multivariata]] con la sua densità (@def:sdist-mvn, @prop:sdist-mvn-density), lo [[maximum-likelihood-estimator|stimatore di massima verosimiglianza]] (@def:mle-mle) e lo [[fisher-scoring|scoring di Fisher]] (@alg:mle-newton, @prop:mle-fisher-scoring). Da C4 ti servono il [[newton-method-minimization|metodo di Newton]] con la sua convergenza quadratica (@def:qnwt-newton-step, @thm:qnwt-local-quadratic), la [[logistic-loss|perdita logistica]] (@def:sgd-logistic-loss) e il test dell'[[hessian-matrix|hessiana]] per la convessità (@prop:cvxf-hessian-test). Da A1 ti servono le matrici [[positive-definite|definite positive]] (@def:positive-definite), la [[cholesky-factorization|fattorizzazione di Cholesky]] (@thm:cholesky) e il teorema di Rayleigh (@thm:rayleigh). Da S21 ti servono la [[test-sensitivity|sensibilità]] e la [[test-specificity|specificità]], e da S24 la [[logistic-function|funzione logistica]] (@def:twf-logistic). Da questo volume ti servono i [[standardized-data|dati standardizzati]] e la [[mahalanobis-distance|distanza di Mahalanobis]] del Capitolo 1 (@def:dmx-standardized, @def:dmx-mahalanobis), la sezione sulla [[curse-of-dimensionality|maledizione della dimensionalità]] (@sec:dmx-dimension) e i [[iteratively-reweighted-least-squares|minimi quadrati a pesi ricalcolati in modo iterativo]] del Capitolo 2 (@def:linm-irls).
