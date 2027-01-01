---
title: "Metodi a un passo per le equazioni differenziali: Eulero e Runge-Kutta"
source: content/C1-numerical-analysis/10-one-step-methods/index.md
source_hash: "49ce940b"
translator: agent
reviewed_by: ""
---

Risolvi $y' = y$, $y(0) = 1$ fino a $t = 1$ con tre metodi e molti passi, e confronta con $e$. La @fig:osm-opening mostra gli errori. Il metodo di Eulero guadagna una cifra quando il passo si riduce di un fattore 10. Il metodo di Heun ne guadagna due e il metodo classico di Runge-Kutta ne guadagna quattro. Ogni passo di Runge-Kutta costa quattro valutazioni del secondo membro e un passo di Eulero ne costa una, quindi la differenza non sta nel costo. Sta nell'ordine del metodo, che è l'argomento di questo capitolo.

::: figure fig:osm-opening {fig=c1-osm-opening width=0.8}
L'errore in $t = 1$ per $y' = y$, $y(0) = 1$ in funzione del passo $h = 2^{-1}, \dots, 2^{-12}$, in scala logaritmica sui due assi: metodo di Eulero, metodo di Heun e metodo classico di Runge-Kutta (RK4). Le rette hanno pendenze 1, 2 e 4. Con $h = 2^{-10}$ gli errori sono $1.3 \cdot 10^{-3}$, $4.3 \cdot 10^{-7}$ e $2.0 \cdot 10^{-14}$.
:::

Il volume N1 ha introdotto i metodi di Eulero e di Heun e ha dimostrato che l'errore del metodo di Eulero è al più una costante per $h$. Qui mettiamo questi metodi in un quadro unico. Un metodo a un passo calcola il valore successivo a partire solo dal valore corrente. Definiamo il suo errore locale e il suo ordine, e dimostriamo una volta per tutte che un metodo di ordine $p$ ha un errore globale di grandezza $h^{p}$. Poi costruiamo metodi di ordine elevato: i metodi di Taylor, che derivano $f$, e i metodi di Runge-Kutta, che valutano $f$ in più punti di ogni passo. I metodi impliciti risolvono un'equazione a ogni passo; servono per i problemi rigidi, l'argomento del Capitolo 12.

I programmi sono in `examples/C1/ode/` e i programmi delle figure in `figs/C1/`. Il Capitolo 11 continua con i metodi a più passi, che usano diversi valori precedenti.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere un problema di Cauchy di ordine qualsiasi come sistema del primo ordine in $\mathbb{R}^{n}$;
- calcolare l'errore di troncamento locale di un metodo a un passo e dimostrare che un metodo di ordine $p$ con una funzione incremento lipschitziana ha errore globale $O(h^{p})$;
- stimare il passo a partire dal quale gli errori di arrotondamento cominciano a dominare;
- scrivere i metodi di Taylor e leggere e usare un tableau di Butcher;
- ricavare le condizioni d'ordine dei metodi di Runge-Kutta fino all'ordine 3 e verificare che il metodo classico ha ordine 4;
- stimare l'errore locale con una coppia incorporata e controllare il passo;
- eseguire un passo del metodo di Eulero implicito o del metodo dei trapezi con il metodo di Newton, e spiegare perché ciò aiuta su un problema rigido;
- confrontare il comportamento dell'energia dei metodi di Eulero, di Runge-Kutta, dei trapezi e di Eulero simplettico su tempi lunghi.

## Prerequisiti

Da N1 servono [[initial-value-problem|i problemi di Cauchy]] (@eq:ode-ivp), la [[lipschitz-condition|condizione di Lipschitz]] (@def:lipschitz), il teorema di Picard e Lindelöf (@thm:picard-lindelof) e la disuguaglianza di Grönwall (@thm:gronwall). Servono anche il [[euler-method|metodo di Eulero]] con la sua stima dell'errore (@prop:euler-method-error) e il metodo di Heun (@alg:heun-method), il teorema di Taylor (@thm:taylor-lagrange), la [[trapezoidal-rule|regola dei trapezi]] e le [[contraction|contrazioni]]. Da N2 serve una [[norm|norma]] su $\mathbb{R}^{n}$ e la [[jacobian-matrix|matrice jacobiana]]. Da questo volume servono l'[[unit-roundoff|unità di arrotondamento]] del Capitolo 1, il [[newton-method-systems|metodo di Newton per i sistemi]] (@def:nle-newton-system) e le contrazioni in $\mathbb{R}^{n}$ (@prop:nle-contraction-rn) del Capitolo 2, e l'eliminazione di Gauss del Capitolo 7.
