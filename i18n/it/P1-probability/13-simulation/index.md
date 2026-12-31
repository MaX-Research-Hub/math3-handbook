---
title: Simulazione
source: content/P1-probability/13-simulation/index.md
source_hash: "9aa5953d"
translator: agent
reviewed_by: ""
---

Scegli a caso 1000 punti nel quadrato unitario e conta i punti nel quarto di disco $x^2 + y^2 < 1$. La frazione stima l'area $\frac\pi4$. Nella @fig:darts, 799 dei 1000 punti cadono all'interno e la stima di $\pi$ è $3.196$. Questo è il metodo di Monte Carlo. Richiede una cosa che i teoremi danno per scontata: una lunga successione di numeri uniformi indipendenti e, a partire da questi, campioni di altre leggi.

::: figure fig:darts {fig=p1-darts width=1}
(a) 1000 punti casuali nel quadrato unitario; 799 cadono dentro il quarto di disco. (b) La stima $4 k_n / n$ di $\pi$ dopo $n$ punti, dove $k_n$ conta i punti interni. La banda $\pi \pm 1.96 \sqrt{\pi (4 - \pi) / n}$ del teorema del limite centrale si stringe come $1 / \sqrt n$ e la linea tratteggiata è $\pi$.
:::

Questo capitolo genera numeri casuali su un computer, li trasforma in campioni di altre leggi e assegna barre d'errore alle stime di Monte Carlo ottenute. Ogni metodo ha un'implementazione in Go in `examples/P1/sampling` con un test, e i test danno i numeri citati nel testo.

## Obiettivi

Dopo questo capitolo potrai:

- spiegare che cos'è un generatore pseudocasuale, trovare il periodo di un piccolo generatore congruenziale lineare e usare i generatori di Go con semi fissi;
- campionare una legge sulla retta con la trasformazione inversa e dimostrare che il metodo è corretto;
- campionare una legge finita con la ricerca in una tabella o con il metodo dell'alias e costruire una tabella dell'alias;
- progettare un campionatore per rifiuto, trovare la costante migliore e dimostrare che la sua uscita ha la legge giusta;
- generare campioni normali con la trasformazione di Box-Muller e il metodo polare, e coppie normali correlate a partire da questi;
- calcolare una stima di Monte Carlo con un intervallo di confidenza, scegliere la dimensione del campione e ridurre la varianza con coppie antitetiche e variabili di controllo;
- eseguire l'algoritmo di Metropolis, dimostrare che la sua legge bersaglio è stazionaria e dare barre d'errore oneste con le medie a blocchi;
- verificare un campionatore con la statistica chi-quadrato e la distanza di Kolmogorov-Smirnov, leggere un grafico quantile-quantile e riconoscere un cattivo generatore.

## Prerequisiti

Dal Capitolo 3 servono le funzioni di ripartizione, le densità e la funzione quantile (@def:distribution-function, @def:density, @def:quantile-function, @thm:quantile-transform). Dal Capitolo 4 servono valore atteso e varianza (@thm:linearity-expectation, @def:variance). Dal Capitolo 5 servono le leggi binomiale e geometrica (@thm:binomial-mean-variance, @def:geometric). Dal Capitolo 6 servono le leggi uniforme, esponenziale, normale e beta e la legge chi-quadrato (@def:uniform-law, @def:exponential-law, @def:normal-law, @def:beta-law, @def:cl-chi-squared). Dal Capitolo 7 servono l'indipendenza e la legge normale bivariata (@def:independent-random-variables, @def:bivariate-normal).

Dal Capitolo 10 serve la legge forte (@thm:strong-law) e dal Capitolo 11 il teorema del limite centrale e gli intervalli di confidenza (@thm:clt, @def:confidence-interval). La @sec:sim-metropolis usa il teorema di convergenza e il teorema ergodico per le catene di Markov, e il bilancio dettagliato, del Capitolo 12 (@thm:markov-convergence, @thm:markov-ergodic, @prop:detailed-balance-stationary). Solo la @sec:sim-normal usa il cambio di variabili nel piano del Capitolo 7 (@thm:jd-change-of-variables). La sua dimostrazione si basa su N2, Capitolo 11, e la sezione ricorda l'enunciato del teorema.
