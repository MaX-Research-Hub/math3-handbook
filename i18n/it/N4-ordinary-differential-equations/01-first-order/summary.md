---
title: Riepilogo
source: content/N4-ordinary-differential-equations/01-first-order/summary.md
source_hash: "5e10ac22"
translator: agent
reviewed_by: ""
---

- Raffreddamento, miscelazione, caduta con resistenza e crescita di una popolazione portano a equazioni $y' = f(t, y)$ del primo ordine (@sec:foe-models). Una soluzione generale con una costante può non contenere tutte le soluzioni, e ogni soluzione esiste su un intervallo (@pit:foe-general-solution).
- L'isoclina di pendenza $c$ è l'insieme dove $f = c$ (@def:foe-isocline). Una barriera inferiore e una superiore intrappolano le soluzioni (@prop:foe-fences). In un imbuto le soluzioni convergono, e in un antimbuto c'è almeno una soluzione che vi resta sempre (@ex:foe-funnel, @ex:foe-antifunnel).
- L'equazione $M + N y' = 0$ è esatta quando $(M, N)$ è il gradiente di un potenziale $F$, e allora le sue soluzioni stanno sulle curve di livello di $F$ (@def:foe-exact, @prop:foe-exact-levels). Su un insieme stellato il criterio $M_y = N_t$ decide, e su un rettangolo l'@eq:foe-rectangle-potential fornisce $F$ (@thm:foe-exact-test). Un fattore integrante che dipende solo da $t$ o solo da $y$ si trova con un'integrazione (@prop:foe-integrating-factor).
- La sostituzione $v = y/t$ trasforma un'equazione omogenea in una a variabili separabili (@prop:foe-homogeneous), e $w = y^{1 - n}$ rende lineare un'equazione di Bernoulli (@prop:foe-bernoulli). Una soluzione nota di un'equazione di Riccati dà tutte le altre con un'equazione lineare del primo ordine, e $y = -u'/(q_2 u)$ la trasforma in un'equazione lineare del secondo ordine (@thm:foe-riccati-linear). Per $y' = y^2 - t$ si ottiene l'equazione di Airy, e la soluzione che separa le altre è $-\mathrm{Ai}'/\mathrm{Ai}$ (@ex:foe-airy).
- Le soluzioni di un'equazione autonoma $y' = f(y)$ sono costanti negli equilibri e strettamente monotone altrove, e tra due equilibri vanno da uno all'altro (@def:foe-autonomous, @def:foe-equilibrium, @thm:foe-phase-line). Il segno di $f'(c)$ stabilisce se $c$ è un pozzo o una sorgente, quando non è $0$ (@prop:foe-sign-test). Il modello della pesca perde i suoi equilibri quando il prelievo supera $\tfrac14$ (@eq:foe-harvest).
- Una biforcazione modifica la retta di fase al variare di un parametro, e richiede $f = f_y = 0$ (@def:foe-bifurcation, @lem:foe-no-bifurcation). Con $f_{yy} \ne 0$ e $f_r \ne 0$ si tratta di una biforcazione sella-nodo (@prop:foe-saddle-node). Una simmetria produce un forcone (@eq:foe-pitchfork), e due pieghe producono isteresi (@eq:foe-hysteresis).
- Il metodo di Runge-Kutta classico usa quattro pendenze in un passo e ha ordine $4$ (@alg:foe-rk4). Su $y' = y$ gli errori di Eulero, di Heun e di Runge-Kutta decrescono come $h$, $h^2$ e $h^4$ (@fig:foe-rk-errors). Un programma dà valori finiti anche oltre il punto in cui la soluzione diverge, quindi un risultato va confrontato con quello a passo dimezzato (@pit:foe-blow-up-numerics).
