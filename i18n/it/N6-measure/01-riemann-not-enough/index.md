---
title: "Perché l'integrale di Riemann non basta"
source: content/N6-measure/01-riemann-not-enough/index.md
source_hash: "1cb0772f"
translator: agent
reviewed_by: ""
---

Ci sono due modi per sommare l'area sotto un grafico. La @fig:riem-opening mostra entrambi per la stessa funzione su $[0, 1]$. Riemann spezza il dominio in tratti corti e mette una barra sopra ogni tratto. Lebesgue spezza l'immagine in strati sottili e per ogni strato si chiede quanto è grande l'insieme dei $x$ dove il grafico raggiunge lo strato. Nel riquadro di destra l'insieme dove $0.6 \le f < 0.8$ è già un'unione di tre intervalli, e per una funzione meno docile può essere un insieme che nessun elenco di intervalli descrive. Per sommare gli strati dobbiamo conoscere la grandezza di insiemi di questo tipo. Questo volume costruisce quella nozione di grandezza e l'integrale che ne deriva.

::: figure fig:riem-opening {fig=n6-riem-opening width=0.95}
La funzione $f(x) = \frac12 + \frac14 \sin 2\pi x + 0.17 \sin(6\pi x + \frac12)$ su $[0, 1]$. A sinistra: Riemann spezza il dominio in dieci tratti e mette sopra ognuno una barra alta quanto $f$ all'estremo sinistro. A destra: Lebesgue taglia l'immagine nei livelli $0.2$, $0.4$, $0.6$ e $0.8$. In ogni strato i rettangoli in ombra stanno sopra l'insieme dove $f$ raggiunge la cima dello strato. I segni spessi sull'asse sono l'insieme $\{0.6 \le f < 0.8\}$, tre intervalli.
:::

L'integrale di Riemann di N1 è debole nei limiti. N3 ha risolto i limiti su un intervallo, ma misura solo intervalli.

Questo capitolo parte dai limiti che l'integrale di Riemann perde (@sec:riem-limits, @sec:riem-n3). Il taglio dell'immagine (@sec:riem-slicing) porta a un elenco di desideri per una lunghezza di tutti i sottoinsiemi di $\mathbb{R}$ (@sec:riem-length), che l'insieme di Vitali (@sec:riem-vitali) e il paradosso di Banach e Tarski (@sec:riem-paradoxes) dimostrano irrealizzabili. La via d'uscita è misurare solo alcuni insiemi, e la @sec:riem-plan traccia il percorso verso il teorema di differenziazione di Lebesgue.

## Obiettivi

Dopo questo capitolo potrai:

- dare limiti di funzioni integrabili secondo Riemann che non sono integrabili secondo Riemann;
- dimostrare che un insieme numerabile di reali ha misura nulla;
- calcolare una somma di Lebesgue dalla grandezza degli insiemi di livello;
- esporre l'elenco di desideri per una lunghezza su tutti i sottoinsiemi di $\mathbb{R}$;
- costruire un insieme di Vitali e dimostrare che nessuna lunghezza soddisfa l'elenco di desideri su tutti i sottoinsiemi;
- enunciare il paradosso di Banach-Tarski e identificare il gruppo libero che lo sottende.

## Prerequisiti

Da N1 servono l'integrale di Riemann (@def:riemann-integrable, @thm:riemann-criterion), la funzione di Dirichlet (@prop:ri-dirichlet) e l'integrale di un limite uniforme (@thm:uniform-limit-integral). Da N3 servono gli insiemi di misura nulla (@def:leb-measure-zero, @prop:leb-countable-union, @thm:leb-interval-not-null), il criterio di Lebesgue (@thm:leb-criterion), l'insieme di Cantor «grasso» (@prop:leb-fat-cantor), la distanza $d_1$ e la sua incompletezza (@eq:leb-d1, @prop:leb-l1-not-complete), e l'integrale di Riesz (@def:leb-integral). Da F1 servono gli insiemi numerabili (@def:countable, @thm:rationals-countable) e le classi di equivalenza, e da F3 l'assioma di scelta (@def:zfc-choice).
