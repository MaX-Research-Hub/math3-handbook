---
title: Valore atteso
source: content/P1-probability/04-expectation/index.md
source_hash: "de4689eb"
translator: agent
reviewed_by: ""
---

Qualcuno ti propone un gioco. Lanci un dado equilibrato e ricevi tanti euro quanti ne indica il dado. Quanto dovresti pagare per giocare una volta? Se giochi molte volte, ogni faccia esce circa una volta su sei. Così in 600 lanci vinci circa $100 \cdot (1 + 2 + 3 + 4 + 5 + 6) = 2100$ euro, cioè 3.5 euro per ogni lancio. Un prezzo di 3.5 euro è equo: nessuna delle due parti vince a lungo andare. Christiaan Huygens calcolò prezzi equi di questo tipo nel 1657, nel primo libro stampato sulla probabilità [@huygens1657].

Il numero 3.5 è il valore atteso della vincita. È una media ponderata dei valori possibili, con le probabilità come pesi. La @fig:exp-balance lo mostra come punto di equilibrio. Metti un peso $p(x)$ a ogni valore $x$ su una barra leggera. La barra sta in equilibrio su un appoggio messo nel valore atteso, e in nessun altro punto.

::: figure fig:exp-balance {fig=p1-expectation-balance width=1}
La media come punto di equilibrio. (a) Un dado equilibrato: sei pesi uguali si equilibrano in 3.5. (b) Un dado truccato con i pesi 0.05, 0.05, 0.1, 0.1, 0.2, 0.5 sulle facce da 1 a 6 si equilibra in 4.85. Il triangolo indica l'appoggio.
:::

Il dado ha sei valori e la media è una somma finita. La maggior parte delle quantità aleatorie che ci interessano non è così semplice. Il numero di lanci fino alla prima testa può essere qualunque numero intero, quindi il suo valore atteso è una serie. Il tempo di attesa per un autobus ha una densità, quindi il suo valore atteso è un integrale. Alcune quantità aleatorie non hanno affatto valore atteso: la serie o l'integrale diverge. Un gioco del 1738, il gioco di San Pietroburgo, ha valore atteso infinito, e lasciò perplessi i migliori matematici del suo tempo [@bernoulli1738].

Questo capitolo definisce il valore atteso nei due casi che sappiamo calcolare: come somma per variabili aleatorie discrete e come integrale per variabili aleatorie con densità. Presenta la definizione generale, che vale per tutte le variabili aleatorie, e dimostra che coincide con le prime due. Poi dimostra le regole che rendono i valori attesi utili. Il valore atteso è lineare, e il valore atteso di $g(X)$ si può calcolare dalla distribuzione di $X$. La varianza misura la dispersione attorno alla media. Le disuguaglianze di Markov e di Chebyshev trasformano una media e una varianza in maggiorazioni per le probabilità. La disuguaglianza di Jensen confronta $g(\mathbb{E}[X])$ con $\mathbb{E}[g(X)]$ per una funzione convessa $g$. Alla fine, la formula della coda calcola un valore atteso dalla funzione di ripartizione, e spiega il gioco di San Pietroburgo.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il valore atteso di una variabile aleatoria discreta come somma, e stabilire se esiste per convergenza assoluta;
- calcolare il valore atteso di una variabile aleatoria con densità come integrale, e dimostrare che la legge di Cauchy non ha media;
- spiegare la definizione generale di valore atteso per approssimazione dal basso, e che cosa significa «integrabile»;
- usare la linearità e la legge dello statistico inconsapevole, anche con le indicatrici;
- calcolare varianze, deviazioni standard e momenti, e usare $\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$;
- dimostrare e usare le disuguaglianze di Markov, di Chebyshev e di Jensen;
- calcolare valori attesi di variabili non negative dalle loro code, e spiegare il gioco di San Pietroburgo.

## Prerequisiti

Dal Capitolo 3 ti servono le variabili aleatorie, le loro distribuzioni, le funzioni di ripartizione, le funzioni di massa e le densità (@def:random-variable, @def:distribution-function, @def:pmf, @def:density). Dal Capitolo 1 ti servono gli assiomi e la continuità della probabilità (@thm:continuity-of-probability). Da N1 ti servono le serie e la convergenza assoluta (@def:absolute-convergence, @prop:ser-rearrange-absolute), l'integrale di Riemann e gli integrali impropri (N1, Capitoli 10-12), e le funzioni convesse (@def:convex-function).
