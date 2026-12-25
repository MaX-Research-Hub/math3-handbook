---
title: "Dipendenza dai dati iniziali e disuguaglianza di Grönwall"
source: content/N4-ordinary-differential-equations/04-dependence/index.md
source_hash: "dbcf6b24"
translator: agent
reviewed_by: ""
---

Una misura di uno stato iniziale non è mai esatta. Prima di fidarci di una soluzione, vogliamo sapere che cosa le succede quando il valore iniziale si sposta un po'. La @fig:dep-opening mostra la risposta per le equazioni di Lorenz, un sistema di tre equazioni che viene da un modello di convezione. Due soluzioni partono da punti distanti $10^{-8}$. Vicino al tempo $18$ i loro grafici si separano.

::: figure fig:dep-opening {fig=n4-dep-opening width=0.9}
Le prime coordinate $x(t)$ di due soluzioni delle equazioni di Lorenz @eq:dep-lorenz, a partire da due condizioni iniziali distanti $10^{-8}$, per $0 \le t \le 30$. Fino a circa $t = 15$ le due curve coincidono. La linea tratteggiata segna l'istante $18.2$, in cui la distanza tra le due soluzioni in $\mathbb{R}^3$ raggiunge per la prima volta il valore $1$. Dopo, le due curve vanno ciascuna per conto proprio.
:::

I teoremi di questo capitolo dicono che la figura non è una contraddizione. Su ogni intervallo di tempo limitato la soluzione dipende continuamente dal suo valore iniziale, e in modo liscio quando il secondo membro è liscio. Lo strumento è la disuguaglianza di Grönwall, che N1 ha usato per l'unicità. Limita la rapidità con cui una piccola differenza può crescere, con un fattore $e^{L t}$, ma non dice che la differenza resti piccola a lungo.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare e dimostrare la disuguaglianza di Grönwall con coefficiente variabile, e usarla per limitare la differenza di due soluzioni;
- dimostrare che il dominio del flusso è aperto e che il flusso è continuo;
- scrivere l'equazione variazionale lungo una soluzione e risolverla in alcuni esempi;
- dimostrare che il flusso di un campo di classe $C^1$ è di classe $C^1$, e calcolare la derivata rispetto a un parametro;
- calcolare il determinante della derivata di un flusso con la formula di Liouville, e stabilire se un flusso conserva l'area;
- dimostrare che un metodo a un passo di ordine $p$ ha un errore globale di ordine $h^p$, e misurarne l'ordine con un programma;
- spiegare come un risolutore stima il proprio errore e sceglie i passi, e usare un risolutore di questo tipo;
- spiegare la dipendenza sensibile dalle condizioni iniziali, e che cosa significa per un calcolo lungo.

## Prerequisiti

Da N1, Capitolo 17 servono la disuguaglianza di Grönwall e i metodi di Eulero e di Heun (@thm:gronwall, @alg:euler-method, @alg:heun-method). Da N2 servono la matrice jacobiana, la regola della catena, la disuguaglianza del valor medio, le derivate parziali continue, la divergenza e il cambio di variabili negli integrali (@def:jacobian-matrix, @thm:chain-rule-rn, @cor:chain-convex-lipschitz, @thm:c1-implies-differentiable, @def:divergence-plane, @thm:change-of-variables). Da N3 serve la dipendenza continua dai dati nella sua prima forma (@thm:cmap-dependence) e la derivata di un'applicazione tra spazi normati (@def:bder-frechet). Da A1 servono il determinante e la traccia. Il Capitolo 1 ha dato il metodo di Runge-Kutta classico (@alg:foe-rk4), il Capitolo 2 l'esponenziale di una matrice, e il Capitolo 3 la soluzione massimale, il flusso e il teorema che una soluzione massimale lascia ogni insieme compatto (@def:exu-flow, @thm:exu-blowup).
