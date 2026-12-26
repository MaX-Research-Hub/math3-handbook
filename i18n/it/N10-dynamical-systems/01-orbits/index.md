---
title: "Flussi e applicazioni: orbite, punti fissi e punti periodici"
source: content/N10-dynamical-systems/01-orbits/index.md
source_hash: "5bee4422"
translator: agent
reviewed_by: ""
---

Prendi una popolazione di insetti che si riproduce una volta all'anno e sia $x_n$ la sua dimensione nell'anno $n$, come frazione della dimensione massima che l'habitat consente. Un modello semplice dice che $x_{n+1} = \mu x_n (1 - x_n)$, con un tasso di crescita $\mu$. Nella @fig:orb-opening il tasso $2.8$ dà una popolazione che si stabilizza, mentre il tasso $3.3$ ne dà una che alterna tra un anno buono e uno cattivo. Il tasso $3.9$ dà una popolazione che non si stabilizza mai e che non si può prevedere a lungo termine, anche se la regola non contiene niente di casuale. Come fa una sola formula a fare tutto questo?

::: figure fig:orb-opening {fig=n10-orb-opening panels=3 width=1.0}
Orbite dell'applicazione logistica $f_\mu(x) = \mu x (1 - x)$ da $x_0 = 0.2$, disegnate come i punti $(n, x_n)$ per $0 \le n \le 40$. (a) Per $\mu = 2.8$ l'orbita tende al punto fisso $9/14 = 0.6429$. (b) Per $\mu = 3.3$ tende al $2$-ciclo $\{0.4794, 0.8236\}$. (c) Per $\mu = 3.9$ non mostra nessuno schema, e l'orbita di $0.2 + 10^{-10}$ dista da questa più di $0.3$ in qualche passo $n \le 40$.
:::

Questo capitolo introduce il linguaggio in cui fare questa domanda. Un'applicazione $f$ si applica tante volte di seguito, e l'orbita di un punto è la successione delle sue immagini. Troviamo i punti fissi e i punti periodici, stabiliamo dalla derivata se le orbite vicine tendono a questi punti, e disegniamo le orbite sul grafico dell'applicazione. Due applicazioni che differiscono per un cambio di coordinate sono coniugate e hanno le stesse orbite; così l'applicazione a tenda, l'applicazione logistica con $\mu = 4$ e l'applicazione di raddoppio condividono i loro punti periodici. Sulla circonferenza, le rotazioni mostrano le prime orbite dense. L'ultima sezione collega le applicazioni ai flussi di N4 con l'applicazione di Poincaré, e traccia il piano del libro.

## Obiettivi

Dopo questo capitolo potrai:

- iterare un'applicazione e descrivere le sue orbite in avanti e all'indietro, i suoi insiemi invarianti e i suoi insiemi $\omega$-limite;
- trovare i punti periodici di un'applicazione e i loro periodi minimi, e contare i punti periodici dell'applicazione di raddoppio e dell'applicazione a tenda dai loro grafici;
- disegnare diagrammi a ragnatela e stabilire da $|f'(p)|$ se un punto fisso o un ciclo attira o respinge, con dimostrazioni;
- trattare i punti fissi neutri con lo sviluppo di Taylor, come per $x + x^2$ e $\sin x$;
- dimostrare che una coniugazione conserva orbite, periodi, insiemi limite e punti attrattivi, e usare la coniugazione tra l'applicazione a tenda e l'applicazione logistica;
- sollevare un'applicazione della circonferenza, calcolare il suo grado e dimostrare che ogni orbita di una rotazione irrazionale è densa;
- costruire l'applicazione di Poincaré di un'orbita periodica in $\mathbb{R}^n$ e la sospensione di un omeomorfismo.

## Prerequisiti

Da N1 servono i punti fissi di un'iterazione (@cor:num-local-fixed-point) e il metodo di Newton. Da N4 servono flussi, orbite e insiemi invarianti (@def:exu-flow, @def:exu-orbit, @def:exu-invariant), la derivabilità del flusso (@thm:dep-differentiable), l'angolo continuo (@lem:phpl-lift), gli insiemi limite (@def:pbt-omega-limit, @thm:pbt-limit-set) e l'applicazione di Poincaré nel piano (@def:pbt-poincare-map). Da N3 servono gli spazi metrici e il teorema della funzione implicita (@thm:bder-implicit-function). Le iterate di una funzione sono quelle di S17.
