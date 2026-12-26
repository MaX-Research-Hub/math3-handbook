---
title: Prolungamento analitico, funzione gamma e funzione zeta
source: content/N5-complex-analysis/12-gamma-zeta/index.md
source_hash: "71ebded6"
translator: agent
reviewed_by: ""
---

Una serie di potenze definisce una funzione olomorfa sul suo disco di convergenza, e spesso la serie non dice nulla sulla funzione fuori dal disco. La serie geometrica $\sum z^n$ converge solo per $|z| < 1$, ma la sua somma $\frac{1}{1 - z}$ è olomorfa su $\mathbb{C} \setminus \{1\}$. Il teorema d'identità dice che esiste al più un prolungamento di questo tipo a una data regione. Questo capitolo rende precisa questa idea e la applica a due funzioni della teoria dei numeri e dell'analisi.

La prima funzione è la [[gamma-function|funzione gamma]] di N1. L'integrale di Eulero la definisce solo per $\operatorname{Re} z > 0$, e la relazione $\Gamma(z + 1) = z \Gamma(z)$ la estende a tutto il piano tranne gli interi $0, -1, -2, \dots$. La seconda è la funzione zeta $\zeta(s) = \sum n^{-s}$, che converge solo per $\operatorname{Re} s > 1$. Riemann la prolungò a $\mathbb{C} \setminus \{1\}$ e trovò una simmetria tra $s$ e $1 - s$. Gli zeri della funzione prolungata controllano la distribuzione dei numeri primi. La @fig:gz-opening mostra $|\zeta|$ sulla retta $\operatorname{Re} s = \frac12$, dove stanno tutti gli zeri trovati finora.

::: figure fig:gz-opening {fig=n5-gz-opening width=0.75}
Il modulo $|\zeta(\frac12 + it)|$ per $0 \le t \le 40$. Vale $1.4604$ in $t = 0$ e raggiunge circa $2.94$ vicino a $t = 35.4$. Si annulla in sei punti dell'intervallo: $14.1347$, $21.0220$, $25.0109$, $30.4249$, $32.9351$ e $37.5862$. Questi sono i primi zeri di $\zeta$ nel semipiano superiore.
:::

Le prime tre sezioni trattano il prolungamento lungo cammini, il teorema di monodromia e le serie che non si possono prolungare. Due sezioni trattano la funzione gamma, e le ultime tre trattano la funzione zeta e i numeri primi.

I programmi del capitolo calcolano $\Gamma$ nel piano complesso mediante l'approssimazione di Lanczos, e $\zeta$ mediante una serie alternata accelerata. Con essi localizzano gli zeri della @fig:gz-opening.

## Obiettivi

Dopo questo capitolo potrai:

- definire gli elementi di funzione e il prolungamento lungo un cammino, enunciare il teorema di monodromia, e prolungare $\sqrt z$ e $\log z$ lungo cammini dati;
- dimostrare che una serie con grandi lacune non può essere prolungata oltre la sua circonferenza di convergenza;
- prolungare la funzione gamma a $\mathbb{C}$ privato degli interi $n \le 0$, e determinarne i poli e i residui;
- dimostrare le formule con i prodotti, la formula di riflessione e la formula di duplicazione di $\Gamma$, e calcolare integrali beta;
- dimostrare il prodotto di Eulero di $\zeta$, prolungare $\zeta$ a $\mathbb{C} \setminus \{1\}$, enunciare l'equazione funzionale e calcolare $\zeta(-n)$;
- dimostrare che $\zeta$ non ha zeri sulla retta $\operatorname{Re} s = 1$, ed enunciare il teorema dei numeri primi e l'ipotesi di Riemann.

## Prerequisiti

Da N1 servono la funzione gamma e la costante di Eulero (@def:gamma-function, @prop:gamma-factorial, @cor:euler-constant), gli integrali impropri (@def:improper-integral), l'integrale gaussiano (@thm:gaussian-integral) e la formula di Stirling (@thm:stirling). Da N3 serve il criterio di Weierstrass (@prop:nsp-m-test). Dal Capitolo 2 servono il [[disc-of-convergence|disco di convergenza]] e i rami del logaritmo (@thm:cps-cauchy-hadamard, @def:cps-branch-log, @def:cps-power). Dal Capitolo 3 servono l'omotopia e le regioni semplicemente connesse (@def:cint-homotopy, @thm:cint-simply-connected). Dal Capitolo 4 servono il [[identity-theorem|teorema d'identità]] (@thm:cif-identity), il teorema di Weierstrass sui limiti (@thm:cif-weierstrass) e gli integrali olomorfi (@prop:cif-integral-holomorphic). Dai Capitoli 5 e 6 servono i poli, i numeri di Bernoulli e le somme dei residui (@def:laur-pole, @prop:laur-bernoulli, @prop:res-keyhole, @prop:res-basel).
