---
title: La famiglia logistica e il raddoppio del periodo
source: content/N10-dynamical-systems/07-logistic-family/index.md
source_hash: "5df3ffb0"
translator: agent
reviewed_by: ""
---

Una popolazione con generazioni separate, come gli insetti che si riproducono una volta all'anno, si può descrivere con la regola $x_{n+1} = \mu x_n (1 - x_n)$. Qui $x_n$ è la dimensione della generazione $n$ come frazione della dimensione massima possibile, e $\mu$ è il tasso di crescita. Che cosa succede a $x_n$ a lungo termine? Per $\mu < 3$ la popolazione si stabilizza su una dimensione fissa. Aumenta $\mu$, e la @fig:logi-opening mostra come cambia la risposta. La dimensione fissa si spezza in due dimensioni che si alternano, poi in quattro, otto e sedici, per valori di $\mu$ che si accumulano. Oltre questi valori le dimensioni riempiono strisce intere, interrotte da finestre in cui la popolazione torna a un ciclo.

::: figure fig:logi-opening {fig=n10-logi-opening panels=1 width=1.0}
Il diagramma di biforcazione della famiglia logistica $f_\mu(x) = \mu x (1 - x)$ per $2.8 \le \mu \le 4$. Sopra ogni valore di $\mu$ sono segnati i punti visitati dall'orbita di $\frac12$ dopo $1000$ passi, più scuri dove cadono più punti dei $5000$ calcolati. Le tacche indicano i raddoppi a $\mu_1 = 3$ e $\mu_2 = 1 + \sqrt6 = 3.4495$, il limite $\mu_\infty = 3.5699$ della cascata, e $1 + \sqrt8 = 3.8284$, dove si apre la finestra di periodo tre.
:::

Questo capitolo spiega la figura, fin dove arrivano gli strumenti di un primo corso. La maggior parte delle orbite dell'applicazione logistica tende a un punto fisso quando $\mu \le 3$, e noi lo dimostriamo. Il punto fisso cede poi il posto a un ciclo di periodo $2$, e i cicli di periodo $2^n$ seguono in una cascata. Un'applicazione continua di un intervallo non può avere periodi a caso. Il teorema di Sharkovskii ordina gli interi positivi in modo che ogni periodo imponga tutti i periodi successivi nell'ordine, e il periodo tre, il primo nell'ordine, li impone tutti. La derivata di Schwarz spiega perché il diagramma mostra un ciclo alla volta: l'applicazione logistica ha al più un ciclo attrattivo, e l'orbita di $\frac12$ lo trova. Feigenbaum scoprì che la cascata ha le stesse proporzioni in ogni famiglia liscia di questa forma, misurate da due costanti universali. L'ultima sezione codifica l'orbita di $\frac12$ con lettere, un primo passo verso la dinamica simbolica del Capitolo 8.

## Obiettivi

Dopo questo capitolo potrai:

- ricavare l'applicazione logistica dall'equazione logistica, e dimostrare che per $0 < \mu \le 3$ ogni orbita tende a un punto fisso;
- seguire la nascita del $2$-ciclo a $\mu = 3$ e la cascata dei raddoppi di periodo, e calcolare un diagramma di biforcazione;
- enunciare l'ordine di Sharkovskii, trovare un'orbita periodica a partire da un cammino chiuso di intervalli che si coprono, e dimostrare che il periodo tre implica tutti i periodi;
- descrivere la finestra di periodo tre e gli insiemi rimescolati di Li e Yorke;
- calcolare la derivata di Schwarz, e usare il teorema di Singer per dimostrare che l'applicazione logistica ha al più un ciclo attrattivo;
- calcolare i parametri superstabili della cascata con il metodo di Newton, e stimare da questi le costanti di Feigenbaum $\delta$ e $\alpha$;
- calcolare la successione di kneading di un'applicazione unimodale e confrontare gli itinerari nel loro ordine.

## Prerequisiti

Dal Capitolo 1 ti servono i punti periodici e i loro periodi minimi (@def:orb-periodic-point, @lem:orb-prime-period), e i punti fissi attrattivi e repulsivi (@def:orb-attracting-point, @thm:orb-attracting, @prop:orb-repelling). Ti servono anche la derivata lungo un ciclo (@prop:orb-cycle-derivative), il diagramma a ragnatela (@alg:orb-cobweb), e l'applicazione logistica stessa (@ex:orb-logistic-fixed, @ex:orb-logistic-two-cycle, @prop:orb-tent-logistic). Da N1 ti servono il teorema dei valori intermedi (@thm:intermediate-value), il teorema di Lagrange (@thm:mean-value) e l'equazione logistica (@eq:ode-logistic). Il Capitolo 5 tratta la biforcazione flip, quella che raddoppia un periodo, per famiglie generali; questo capitolo usa solo il caso dell'applicazione logistica, che sviluppa direttamente.
