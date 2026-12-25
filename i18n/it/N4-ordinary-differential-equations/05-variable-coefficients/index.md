---
title: "Equazioni lineari a coefficienti variabili e il wronskiano"
source: content/N4-ordinary-differential-equations/05-variable-coefficients/index.md
source_hash: "b2cddf19"
translator: agent
reviewed_by: ""
---

Una bambina è su un'altalena e nessuno la spinge. Si alza in piedi nel punto più basso e si accovaccia nei punti più alti, due volte per ogni oscillazione completa, e l'altalena sale più in alto. La @fig:lvar-opening mostra un modello di questo fenomeno: un oscillatore la cui rigidità varia con frequenza doppia di quella propria. L'equazione è lineare, ma il suo coefficiente dipende dal tempo e i metodi del Capitolo 2 non si applicano.

::: figure fig:lvar-opening {fig=n4-lvar-opening width=0.9}
La soluzione di $y'' + (1 - 0.2\cos 2t) y = 0$ con $y(0) = 1$ e $y'(0) = 0$, per $0 \le t \le 60$ (linea continua). La rigidità $1 - 0.2\cos 2t$ varia con periodo $\pi$, metà del periodo $2\pi$ dell'oscillazione libera (tratteggiato). L'ampiezza cresce come $e^{0.05 t}$, come mostra l'inviluppo sottile. Questa è la risonanza parametrica.
:::

In questo capitolo studiamo $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ con coefficienti continui. In generale non esistono formule per le soluzioni, ma l'insieme delle soluzioni ha la stessa struttura del caso a coefficienti costanti. Le soluzioni esistono finché esistono i coefficienti. Le soluzioni del sistema omogeneo formano uno spazio vettoriale di dimensione $n$ e una matrice fondamentale contiene una base. Il suo determinante, il wronskiano, soddisfa la formula di Abel e il sistema con termine forzante si risolve come sempre con la variazione delle costanti. Per le equazioni del secondo ordine una soluzione nota ne fornisce una seconda, e le equazioni di Eulero-Cauchy si riducono a coefficienti costanti.

Le ultime due sezioni trattano i coefficienti periodici. Il teorema di Floquet riduce un tale sistema a uno a coefficienti costanti mediante un cambiamento periodico di coordinate, e gli autovalori di una matrice, la matrice di monodromia, decidono la stabilità. Per l'equazione di Hill $y'' + Q(t)y = 0$ questa matrice si riduce a un solo numero, la sua traccia. Un programma la calcola per l'equazione di Mathieu e disegna le regioni in cui l'altalena della @fig:lvar-opening è instabile.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che un sistema lineare a coefficienti continui ha le sue soluzioni su tutto l'intervallo, e maggiorarle;
- dimostrare che le soluzioni formano uno spazio di dimensione $n$, e lavorare con matrici fondamentali e la matrice principale;
- calcolare wronskiani, usare la formula di Abel e stabilire se le soluzioni formano un sistema fondamentale;
- risolvere equazioni forzate con la variazione delle costanti, anche per equazioni del secondo ordine a coefficienti variabili;
- trovare una seconda soluzione con la riduzione d'ordine, e risolvere le equazioni di Eulero-Cauchy;
- enunciare e dimostrare il teorema di Floquet, e decidere la stabilità di un sistema periodico dai suoi moltiplicatori;
- decidere la stabilità dell'equazione di Hill dalla traccia della sua matrice di monodromia, e calcolare il diagramma di stabilità dell'equazione di Mathieu.

## Prerequisiti

Dal Capitolo 17 di N1 servono le equazioni lineari del primo ordine. Da A1 servono il determinante, l'inversa di una matrice e la regola di Cramer, e da A2 la forma di Jordan e le potenze di un blocco di Jordan (@cor:jor-complex, @prop:jor-power, @cor:jor-stability). Il Capitolo 2 ha dato l'esponenziale di matrice, il sistema associato e la variazione delle costanti per coefficienti costanti (@thm:lsys-variation-constants, @thm:lsys-order-n-basis). Il Capitolo 3 ha dato la soluzione massimale e i campi a crescita lineare (@thm:exu-maximal, @prop:exu-linear-growth). Il Capitolo 4 ha dato la disuguaglianza di Grönwall e la derivata di un determinante lungo una soluzione (@thm:dep-gronwall, @lem:dep-det).
