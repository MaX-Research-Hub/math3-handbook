---
title: Riepilogo
source: content/C1-numerical-analysis/10-one-step-methods/summary.md
source_hash: "fc66e451"
translator: agent
reviewed_by: ""
---

- *Problemi.* Un problema di Cauchy $y' = f(t, y)$, $y(t_0) = y_0$ in $\mathbb{R}^{n}$ con una $f$ lipschitziana ammette un'unica soluzione e le differenze crescono al più come $e^{L t}$ (@eq:osm-growth). Un'equazione di ordine superiore diventa un sistema del primo ordine.
- *Metodi a un passo.* Un metodo a un passo è $y_{n + 1} = y_n + h \Phi(t_n, y_n; h)$ (@def:osm-one-step). Il suo errore di troncamento locale è l'errore di un passo rispetto alla soluzione (@def:osm-local-error) ed ha ordine $p$ se tale errore è $O(h^{p + 1})$ (@def:osm-order). La consistenza, $\Phi(t, y; 0) = f(t, y)$, garantisce ordine almeno 1 (@prop:osm-consistent-order-one).
- *Convergenza.* Per il lemma di Grönwall discreto (@lem:osm-discrete-gronwall), un metodo di ordine $p$ con una $\Phi$ lipschitziana ha un errore globale al più $(C h^{p}/\Lambda)(e^{\Lambda (t_n - t_0)} - 1)$ (@thm:osm-convergence). La stima è spesso pessimistica. L'arrotondamento aggiunge un termine di ordine $u/h$, che conta solo per passi molto piccoli o precisione bassa.
- *Metodi di Taylor.* Il metodo di Taylor di ordine $p$ usa le derivate $f^{[k]}$ di $f$ lungo le soluzioni e ha ordine $p$ (@prop:osm-taylor-order). La differenziazione automatica lo rende pratico.
- *Metodi di Runge-Kutta.* Un metodo di Runge-Kutta è dato dal suo tableau di Butcher (@def:osm-runge-kutta). Ha ordine 1, 2, 3 o 4 quando valgono 1, 2, 4 oppure 8 condizioni polinomiali (@thm:osm-order-conditions), una per ogni albero con radice. Il metodo classico ha ordine 4 con 4 stadi (@thm:osm-rk4-order). Un metodo esplicito ha ordine al più pari al suo numero di stadi e l'ordine 5 richiede 6 stadi (@prop:osm-butcher-barrier).
- *Controllo del passo.* Una coppia incorporata stima senza altre valutazioni l'errore locale del risultato di ordine inferiore (@thm:osm-embedded-estimate). La coppia Dormand-Prince 5(4) con la formula del passo @eq:osm-step-formula segue l'orbita di Arenstorf con passi che variano di un fattore superiore a 200. La tolleranza controlla l'errore locale, non quello globale.
- *Metodi impliciti.* Il metodo di Eulero implicito e il metodo dei trapezi hanno ordine 1 e 2 (@thm:osm-trapezoid-order). Le loro equazioni sono risolvibili per iterazione di punto fisso quando $hL < 1$ (@prop:osm-implicit-solvable) e con il metodo di Newton senza tale limite. Su un problema rigido consentono passi ben oltre il limite di stabilità dei metodi espliciti.
- *Tempi lunghi.* Sull'oscillatore, il metodo di Eulero guadagna energia in modo esponenziale e il RK4 la perde linearmente nel tempo. Il metodo dei trapezi la conserva esattamente e il metodo di Eulero simplettico conserva un'energia vicina, per cui il suo errore di energia resta limitato.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $h$ | il passo di un metodo a un passo | @sec:osm-one-step |
| $\Phi(t, y; h)$ | la funzione incremento di un metodo a un passo | @sec:osm-one-step |
| $\tau_{n + 1}$ | l'errore di troncamento locale di un metodo a un passo al passo $n + 1$ | @sec:osm-one-step |
