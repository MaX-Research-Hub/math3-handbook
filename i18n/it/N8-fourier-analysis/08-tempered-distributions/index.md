---
title: "Distribuzioni temperate e loro trasformate di Fourier"
source: content/N8-fourier-analysis/08-tempered-distributions/index.md
source_hash: "58c7ed0a"
translator: agent
reviewed_by: ""
---

La gaussiana $G_\delta(x) = \delta^{-1/2} e^{-\pi x^2/\delta}$ ha area $1$ per ogni $\delta > 0$. Per $\delta \to 0$ concentra tutta la sua area nel punto $0$. La sua trasformata $e^{-\pi \delta \xi^2}$ intanto si allarga e tende a $1$ in ogni $\xi$ (@fig:tdis-opening). Quindi una massa unitaria in $0$ dovrebbe avere la costante $1$ come trasformata. Una massa unitaria non è una funzione, e la costante $1$ non è integrabile né a quadrato integrabile. Nessuna delle trasformate dei Capitoli 5 e 6 va bene per questi due oggetti.

::: figure fig:tdis-opening {fig=n8-tdis-opening width=0.95}
A sinistra: le gaussiane $G_\delta$ per $\delta = 1, \frac14, \frac1{16}$, con altezze $1, 2, 4$ e area $1$. A destra: le loro trasformate $e^{-\pi \delta \xi^2}$, che si allargano e tendono alla costante $1$.
:::

Questo capitolo dà una trasformata a entrambe. Gli oggetti sono le distribuzioni temperate, i funzionali lineari continui sullo spazio di Schwartz. Comprendono gli spazi $L^p$ per ogni $p$, le misure finite, le funzioni a crescita polinomiale, e tutte le loro derivate. Il traguardo del volume (@thm:tdis-isomorphism) dice che la trasformata di Fourier è una biiezione di questo spazio su se stesso, continua in entrambe le direzioni. Su $L^2$ è l'operatore unitario del teorema di Plancherel.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se una funzione, una misura o una distribuzione è temperata, con una maggiorazione che usa un numero finito di seminorme di Schwartz;
- derivare, moltiplicare, traslare e fare la convoluzione di distribuzioni temperate spostando ogni operazione sulla funzione test;
- calcolare le trasformate dle delta, polinomi, onde, la funzione segno e il valore principale di $\frac1x$;
- dimostrare che la trasformata è un omeomorfismo debole\* dello spazio delle distribuzioni temperate, e indicare quale teorema dà ogni passaggio;
- sviluppare una distribuzione periodica in serie di Fourier, e dimostrare che il pettine di Dirac è la propria trasformata;
- misurare la regolarità con gli spazi di Sobolev $H^s(\mathbb{R}^n)$, e risolvere $u - \Delta u = f$ con una divisione.

## Prerequisiti

Dal Capitolo 5 ti servono lo spazio di Schwartz (@def:ftr-schwartz) con le sue seminorme, il teorema di invarianza (@thm:ftr-schwartz-invariant), la formula di moltiplicazione (@thm:ftr-multiplication) e l'inversione (@thm:ftr-inversion). Dal Capitolo 6 ti servono il teorema di Plancherel (@thm:plch-plancherel) e la trasformata di Hilbert (@def:plch-hilbert). La Sezione 8.6 usa la somma di Poisson (@thm:psum-poisson, @thm:psum-lattice), e la Sezione 8.7 confronta con gli spazi di Sobolev sulla circonferenza (@def:ltwo-sobolev). Da N6 ti servono la convergenza dominata (@thm:mct-dominated), il teorema di Fubini (@thm:fub-fubini), la disuguaglianza di Hölder (@thm:lsp-holder), la regolarizzazione con un mollificatore (@prop:lsp-mollify) e le coordinate polari (@thm:cvar-polar). Da N7 servono la topologia debole\* (@def:wtop-weak-star) e le distribuzioni (@def:lcvx-distribution).

Alcuni esercizi usano inoltre i teoremi di Riesz-Fréchet (@thm:hilb-riesz-frechet) e di Hahn-Banach (@thm:hahn-complex), il duale di $L^1$ (@thm:refl-l1-dual), il teorema d'identità (@thm:cif-identity) e l'integrale di Dirichlet (@prop:res-dirichlet-integral).

N7, *Analisi funzionale*, definisce le distribuzioni su un insieme aperto. Ricordiamo quello che serve, con la sua notazione $\delta_a$ per la delta in $a$ e $\operatorname{pv} \frac1x$ per il valore principale (@prop:lcvx-principal-value). Scrivi $T(\varphi)$ per l'accoppiamento che N7 scrive $\langle T, \varphi \rangle$, poiché $\langle \cdot , \cdot \rangle$ è un prodotto scalare in questo volume. Come prima, $\hat \varphi(\xi) = \int \varphi(x) e^{-2\pi i x \cdot \xi} \, dx$ e $\check \varphi(x) = \hat \varphi(-x)$.
