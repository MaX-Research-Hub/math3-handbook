---
title: Il teorema del limite centrale
source: content/P1-probability/11-central-limit-theorem/index.md
source_hash: "b8a787d5"
translator: agent
reviewed_by: ""
---

Lancia un dado. Ogni faccia da 1 a 6 ha probabilità $\frac16$ e l'istogramma della legge è piatto. Lancia due dadi e somma i risultati. La somma 7 è la più probabile e l'istogramma ha forma di tenda. Lancia cinque dadi, poi venti, e l'istogramma assume una forma che non dipende dal dado: la campana della densità normale. La @fig:clt-dice mostra questo dopo un cambio di scala che porta ogni istogramma a media 0 e deviazione standard 1.

::: figure fig:clt-dice {fig=p1-clt-dice width=1}
La legge della somma di $n$ dadi per $n = 1, 2, 5, 20$, standardizzata. Ogni somma possibile $k$ è una barra in $z = \frac{k - 3.5n}{s_n}$, dove $s_n = \sqrt{35n/12}$ è la deviazione standard della somma. L'altezza della barra è $s_n$ volte la probabilità di $k$, così che le barre abbiano area totale 1. La curva è la densità normale standard. La massima differenza tra una barra e la curva è 0.148, 0.033, 0.0125 e 0.0032.
:::

Lo stesso accade per le monete, per i tempi di attesa, per gli errori di misura e per quasi ogni somma di molte piccole parti indipendenti. Il Capitolo 10 ha dimostrato che la media $\frac{S_n}{n}$ di $n$ copie indipendenti di una variabile si stabilizza vicino al valore atteso $\mu$. Quella legge non dice niente sulla grandezza e sulla forma dell'errore. L'errore $S_n - n\mu$ ha deviazione standard $\sigma\sqrt n$, quindi cresce, mentre l'errore della media si riduce come $\frac{\sigma}{\sqrt n}$. Il teorema del limite centrale dà la forma: dopo la divisione per $\sigma\sqrt n$, l'errore ha quasi la legge normale standard, qualunque sia la legge di una singola parte.

Abraham de Moivre scoprì questo risultato per il lancio di monete nel 1733, come approssimazione delle probabilità binomiali, e lo pubblicò in inglese nel 1738 [@demoivre1738]. Pierre-Simon Laplace lo estese nel 1812 a somme di errori con legge qualsiasi [@laplace1812]. Dimostrazioni rigorose secondo l'analisi moderna furono date da Aleksandr Lyapunov nel 1901 [@lyapunov1901] e da Jarl Waldemar Lindeberg nel 1922 [@lindeberg1922]. George Pólya diede al teorema il suo nome nel 1920: è centrale perché gran parte della probabilità e della statistica si fonda su di esso [@polya1920].

Questo capitolo prima enuncia il teorema e precisa il tipo di convergenza. Dimostra il caso di de Moivre e Laplace a partire dalla formula di Stirling. Dimostra poi il teorema per variabili con funzione generatrice dei momenti finita vicino a 0, a partire dal teorema di continuità per queste funzioni. Il teorema generale, che chiede solo la varianza finita, è enunciato, con l'indicazione della sua dimostrazione in Lean. Il capitolo si conclude con le applicazioni (approssimazioni normali, intervalli di confidenza e l'errore di Monte Carlo) e con la velocità della convergenza.

## Obiettivi

Dopo questo capitolo potrai:

- standardizzare una somma ed enunciare il teorema del limite centrale, con le sue condizioni;
- spiegare la convergenza in distribuzione con le funzioni di ripartizione, e perché contano solo i punti di continuità;
- dimostrare il teorema di de Moivre e Laplace dalla formula di Stirling, e simulare una tavola di Galton in Go;
- dimostrare il teorema del limite centrale per variabili con funzione generatrice dei momenti, con uno sviluppo di Taylor;
- approssimare probabilità binomiali e di Poisson con la correzione di continuità, e costruire un intervallo di confidenza per una media;
- stimare l'errore dell'approssimazione normale con la maggiorazione di Berry-Esseen, e sapere quando l'approssimazione è scarsa.

## Prerequisiti

Dal Capitolo 4 servono la formula della varianza e le disuguaglianze di Chebyshev e Jensen (la @prop:variance-formula, il @thm:chebyshev-inequality, il @thm:jensen). Dal Capitolo 5 servono le leggi binomiale, geometrica e di Poisson e il teorema limite di Poisson (la @def:binomial, la @def:geometric, la @def:poisson, il @thm:poisson-limit). Dal Capitolo 10 serve la convergenza in distribuzione (la @def:convergence-in-distribution), la legge debole (il @thm:weak-law) e l'integrazione di Monte Carlo (l'@alg:monte-carlo). Dal Capitolo 6 serve la legge normale e la sua funzione di ripartizione $\Phi$ (la @def:normal-law, la @def:standard-normal-cdf). Dal Capitolo 7 servono l'indipendenza di variabili aleatorie (la @def:independent-random-variables) e la regola secondo cui le varianze di variabili indipendenti si sommano (il @thm:variance-of-sum). Dal Capitolo 9 serve la funzione generatrice dei momenti, le sue derivate in 0 e la regola per le somme (la @def:mgf, il @thm:mgf-moments, il @thm:mgf-sum-independent), e la fgm della legge normale (la @prop:mgf-normal). Da N1 servono la formula di Stirling (il @thm:stirling), il teorema di Taylor con resto di Peano (il @thm:taylor-peano) e il limite $(1 + \frac{x}{n})^n \to e^x$ (la @prop:elem-exp-limit).
