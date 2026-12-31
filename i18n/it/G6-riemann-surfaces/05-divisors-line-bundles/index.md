---
title: Divisori e fibrati in rette
source: content/G6-riemann-surfaces/05-divisors-line-bundles/index.md
source_hash: "a9abb7aa"
translator: agent
reviewed_by: ""
---

Un polinomio è determinato a meno di un fattore costante dai suoi zeri e dalle loro molteplicità. Lo stesso vale per una funzione meromorfa su una superficie di Riemann compatta, se si elencano anche i poli. Questo elenco di punti con coefficienti interi è il divisore della funzione. La @fig:divl-opening lo mostra per le due funzioni $x$ e $y$ su una superficie di genere $2$. Non ogni elenco con tanti zeri quanti poli appartiene a una funzione. Questo capitolo studia quali elenchi vengono da una funzione, quante funzioni hanno al più i poli assegnati, e come queste funzioni mandano la superficie nello spazio proiettivo.

::: figure fig:divl-opening {fig=g6-divl-opening width=1}
La superficie $y^2 = x^5 - 1$. Il mezzo giro attorno all'asse tratteggiato è l'applicazione $(x, y) \mapsto (x, -y)$. Fissa sei punti: il punto $\infty$ e i cinque punti $Q_0, \dots, Q_4$ con $y = 0$. (a) La funzione $x$ ha zeri semplici in $P_+$ davanti e $P_-$ dietro (punto vuoto), e un polo doppio in $\infty$. (b) La funzione $y$ ha zeri semplici nei cinque punti $Q_k$ e un polo di ordine $5$ in $\infty$. Il numero in $\infty$ è l'ordine lì.
:::

La Sezione 5.1 raccoglie esempi. La Sezione 5.2 definisce i divisori, il loro grado e le loro classi, e determina le classi sulla sfera e su un toro. La Sezione 5.3 studia lo spazio vettoriale $L(D)$ delle funzioni con poli limitati da $D$. Le Sezioni 5.4 e 5.5 danno un secondo punto di vista: un divisore è il divisore di una sezione di un fibrato in rette, e il grado del fibrato è un integrale di curvatura. La Sezione 5.6 usa una base di $L(D)$ come coordinate omogenee e disegna la superficie nello spazio proiettivo. La Sezione 5.7 è un collegamento ai fasci.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il divisore di una funzione o di un differenziale, su $\mathbb{P}^1$, su un toro e su $y^2 = h(x)$, a mano e con il pacchetto Go `divisors`;
- decidere quando due divisori su $\mathbb{P}^1$ o su $\mathbb{C}/\Lambda$ sono linearmente equivalenti;
- trovare una base di $L(D)$ in questi esempi, e limitare $\dim L(D)$ con il grado di $D$ su ogni superficie compatta;
- scrivere le funzioni di transizione del fibrato in rette $O(D)$, e passare dalle sue sezioni alle funzioni in $L(D)$;
- calcolare il grado di un fibrato in rette a partire da una metrica hermitiana;
- trovare i punti base di un sistema lineare e la sua applicazione nello spazio proiettivo, e dimostrare che $(\wp : \wp' : 1)$ è un embedding di un toro come curva cubica.

## Prerequisiti

Dal Capitolo 1 servono gli ordini delle funzioni meromorfe (@eq:rsurf-order), il teorema d'identità (@prop:rsurf-identity), il @thm:rsurf-compact-constant, le funzioni razionali su $\mathbb{P}^1$ (@prop:rsurf-sphere-functions), le curve piane proiettive (@thm:rsurf-projective-curve) e la superficie $y^2 = x^5 - 1$ con l'@eq:rsurf-second-chart. Dal Capitolo 2 serve il grado di un'applicazione olomorfa (@thm:brc-degree, @cor:brc-simple-pole). Dal Capitolo 3 servono i differenziali e i loro ordini (@def:sdf-meromorphic-differential, @def:sdf-order, @prop:sdf-quotient), il loro grado (@thm:sdf-degree), gli operatori $\partial$ e $\bar{\partial}$ (@def:sdf-dolbeault) e i residui (@def:sdf-residue). Dal Capitolo 4 serve un teorema: una superficie di Riemann compatta ammette una funzione meromorfa non costante (@thm:hodg-functions-exist). Da N5 servono la funzione $\wp$, la sua equazione differenziale (@thm:ell-differential-equation) e i teoremi sugli zeri e sui poli di una funzione ellittica (@thm:ell-zeros-poles, @thm:ell-abel). Da G4 servono i fibrati vettoriali e le funzioni di transizione (@def:vbd-vector-bundle, @def:vbd-transition, @thm:vbd-cocycle) e il teorema di Stokes (@thm:stk-stokes).
