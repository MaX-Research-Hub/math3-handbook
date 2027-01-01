---
title: "Metodi lineari a più passi e teorema di equivalenza di Dahlquist"
source: content/C1-numerical-analysis/11-multistep-methods/index.md
source_hash: "c92016dd"
translator: agent
reviewed_by: ""
---

Il metodo esplicito a 2 passi
$$ y_{n + 2} + 4 y_{n + 1} - 5 y_n = h (4 f_{n + 1} + 2 f_n) $$
ha ordine 3, uno in più del metodo di Adams-Bashforth di ordine 2, e costa lo stesso, una valutazione di $f$ per passo. Esegui entrambi su $y' = y$, $y(0) = 1$ fino a $t = 1$, con il valore iniziale $y_1$ ottenuto da un passo di Runge-Kutta. La @fig:lmm-opening mostra gli errori. Con $h = 0.025$ il metodo del secondo ordine ha errore $6.8 \cdot 10^{-4}$ in $t = 1$. Il metodo del terzo ordine ha errori $2.8$, $1.6 \cdot 10^{6}$ e $9.3 \cdot 10^{18}$ per $h = 0.1$, $0.05$ e $0.025$. Il suo errore cresce quando si riduce il passo.

::: figure fig:lmm-opening {fig=c1-lmm-opening width=0.8}
L'errore su $[0, 1]$ per $y' = y$, $y(0) = 1$ del metodo esplicito a 2 passi di ordine 3 qui sopra con $h = 0.1$, $0.05$ e $0.025$ (in colore), e del metodo di Adams-Bashforth di ordine 2 con $h = 0.025$ (in nero). La scala è logaritmica. Ogni dimezzamento del passo peggiora il metodo di ordine 3; in $t = 1$ il suo errore raggiunge $9.3 \cdot 10^{18}$.
:::

Un metodo a più passi calcola il valore successivo a partire da diversi valori precedenti. Questo risparmia valutazioni di $f$, ma il metodo diventa ora una ricorrenza di ordine $k$, e una ricorrenza può avere soluzioni che crescono. Il metodo di ordine 3 qui sopra ha una soluzione di questo tipo, le potenze di $-5$, e ogni errore di arrotondamento e ogni errore locale ne avvia una copia. Quindi un piccolo errore locale non basta. Il metodo deve anche essere zero-stabile: le radici di un polinomio costruito dai suoi coefficienti devono stare nel disco unitario chiuso. Dahlquist dimostrò nel 1956 che la consistenza e la zero-stabilità insieme sono equivalenti alla convergenza, e che la zero-stabilità limita l'ordine. Questi due teoremi sono al centro del capitolo.

Costruiamo prima i metodi di Adams per interpolazione e li accoppiamo come predittore e correttore. Studiamo poi il metodo lineare a più passi generale: il suo ordine in funzione dei coefficienti, le formule di differenziazione all'indietro, la consistenza, le soluzioni delle equazioni alle differenze lineari e la zero-stabilità. Dimostriamo il teorema di equivalenza nella sua forma completa e la barriera d'ordine per $k$ piccolo. Il capitolo si conclude con il problema di Keplero, dove i metodi di Adams competono con la coppia di Runge-Kutta del Capitolo 10.

I programmi sono in `examples/C1/multistep/`, e i programmi delle figure in `figs/C1/`. Il Capitolo 12 continua con i problemi rigidi, dove le formule di differenziazione all'indietro di questo capitolo sono i metodi preferiti.

## Obiettivi

Dopo questo capitolo potrai:

- ricavare i coefficienti delle formule di Adams-Bashforth, Adams-Moulton e di differenziazione all'indietro da un polinomio interpolatore;
- eseguire una coppia predittore-correttore e stimarne l'errore locale con il criterio di Milne;
- calcolare l'ordine e la costante d'errore di un metodo lineare a più passi a partire dai suoi coefficienti;
- verificare la consistenza e la condizione sulle radici a partire dai due polinomi caratteristici;
- risolvere un'equazione alle differenze lineari a coefficienti costanti, anche con radici ripetute;
- dimostrare che un metodo lineare a più passi converge se e solo se è consistente e zero-stabile, e che il suo errore globale ha grandezza $h^{p}$;
- enunciare la prima barriera di Dahlquist e dimostrarla per $k \le 2$;
- stabilire quando un codice a più passi batte un codice di Runge-Kutta.

## Prerequisiti

Dal Capitolo 10 ti servono i [[initial-value-problem|problemi di Cauchy]] nella forma @eq:osm-ivp con la [[lipschitz-condition|condizione di Lipschitz]], l'[[local-truncation-error|errore di troncamento locale]], l'[[order-of-a-method|ordine]] e la [[consistent-method|consistenza]] dei metodi a un passo (@sec:osm-one-step), il [[discrete-gronwall-lemma|lemma di Grönwall discreto]] (@lem:osm-discrete-gronwall), il [[classical-runge-kutta-method|metodo di Runge-Kutta classico]] e la coppia di Dormand-Prince (@sec:osm-step-control). Ti servono anche il [[implicit-euler-method|metodo di Eulero implicito]] e il [[trapezoidal-method|metodo dei trapezi]] con la loro soluzione per iterazione di punto fisso e con il metodo di Newton (@sec:osm-implicit). Dal Capitolo 3 ti serve l'interpolazione polinomiale nella [[lagrange-basis|forma di Lagrange]] (@eq:itp-lagrange) e il suo errore (@thm:itp-error). Da A2 ti serve la [[companion-matrix|matrice compagna]] (@def:rcf-companion) e la [[jordan-form|forma di Jordan]] (@thm:jor-existence). Da N1 ti serve il teorema di Taylor e la [[uniform-continuity|continuità uniforme]].
