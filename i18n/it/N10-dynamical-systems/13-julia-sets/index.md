---
title: "Dinamica complessa: insiemi di Julia e insieme di Mandelbrot"
source: content/N10-dynamical-systems/13-julia-sets/index.md
source_hash: "a8299b6b"
translator: agent
reviewed_by: ""
---

Prendi un numero complesso $c$ e itera l'applicazione $z \mapsto z^2 + c$ a partire da $z = 0$. Per $c = -1$ l'orbita è $0, -1, 0, -1, \ldots$, mentre per $c = i$ è $0, i, -1 + i, -i, -1 + i, \ldots$. Nei due casi l'orbita resta limitata. Per $c = -0.8 + 0.4i$ l'orbita lascia il disco di raggio $2$ al settimo passo e poi tende all'infinito. L'insieme dei valori di $c$ per cui l'orbita resta limitata è l'insieme di Mandelbrot $M$, la figura scura a sinistra della @fig:jul-opening.

::: figure fig:jul-opening {fig=n10-jul-opening panels=1 width=1.0}
A sinistra: l'insieme di Mandelbrot $M$ nel piano dei $c$, disegnato come l'insieme dei $c$ con $|f_c^{40}(0)| \le 2$, dove $f_c(z) = z^2 + c$. A destra: gli insiemi di Julia pieni $K_c$ dei quattro parametri indicati, su una scala più piccola. 1: $c = -1$, la basilica. 2: il coniglio, $c \approx -0.1226 + 0.7449i$. 3: $c = i$, un albero senza punti interni. Il suo parametro sta su un filamento di $M$ troppo sottile per la griglia. 4: $c = -0.8 + 0.4i$, fuori da $M$, dove $K_c$ è una polvere di punti.
:::

Con $c$ fissato, possiamo fare la stessa domanda per ogni punto iniziale $z$. I punti con orbita limitata formano l'insieme di Julia pieno $K_c$, e il suo bordo è l'insieme di Julia $J_c$. A destra nella @fig:jul-opening ci sono quattro di questi insiemi. I primi tre sono connessi e i loro parametri appartengono a $M$. Il quarto è una nube di polvere e il suo parametro sta fuori da $M$. Non è un caso. Per ogni $c$, l'insieme $K_c$ è connesso quando $c \in M$ ed è un insieme di Cantor quando $c \notin M$. Quindi $M$ è una mappa degli insiemi di Julia: dice quali restano in un pezzo solo.

Il capitolo inizia con il raggio di fuga, che trasforma «limitata» in un test che un calcolatore può eseguire. Due parametri, $c = 0$ e $c = -2$, hanno insiemi di Julia che sappiamo descrivere esattamente: una circonferenza e un segmento, su cui troviamo l'applicazione di raddoppio e l'applicazione logistica dei capitoli precedenti. Vengono poi i cicli attrattivi e le proprietà di $J_c$, l'insieme di Mandelbrot e il teorema che classifica gli insiemi di Julia in insiemi connessi e insiemi di Cantor. L'ultima sezione usa le famiglie normali dell'analisi complessa per dimostrare quello che le sezioni precedenti si limitano ad affermare.

## Obiettivi

Dopo questo capitolo potrai:

- ridurre ogni polinomio di secondo grado alla forma $z^2 + c$ e usare il raggio di fuga per capire quando un'orbita è illimitata;
- definire $K_c$ e $J_c$, dimostrare che sono compatti, non vuoti e completamente invarianti, e disegnarli con il tempo di fuga e con l'iterazione inversa;
- determinare esattamente $J_c$ per $c = 0$ e $c = -2$ e mettere in relazione l'applicazione su questi insiemi con l'applicazione di raddoppio e l'applicazione logistica;
- trovare i punti fissi e i punti di periodo $2$ di $z^2 + c$ con i loro moltiplicatori, e dimostrare che i punti periodici repulsivi appartengono a $J_c$;
- definire il tasso di fuga e calcolarlo esattamente per $c = 0$ e $c = -2$;
- dimostrare che $M$ è contenuto nel disco di raggio $2$, determinare la cardioide principale e il disco di periodo $2$, e dimostrare che $M \cap \mathbb{R} = [-2, \frac14]$;
- dimostrare che per $|c| \ge 3$ l'insieme $K_c$ è un insieme di Cantor su cui $z^2 + c$ è coniugato allo shift.

## Prerequisiti

Ti servono i numeri complessi, il loro modulo e la forma polare, da A1, Capitolo 8. Da N2 e G1 ti servono gli insiemi compatti (@thm:heine-borel), gli insiemi connessi (@def:tcon-connected) e il bordo di un insieme (@def:tsp-boundary). Da N3 ti servono l'insieme di Cantor (@def:cpt-cantor-set), gli insiemi compatti annidati (@cor:cpt-nested-compact), la disuguaglianza del valor medio (@thm:bder-mean-value) e i polinomi di Chebyshev (@def:sw-chebyshev-polynomial). Da questo libro ti servono i punti fissi, i punti periodici e la coniugazione (@def:orb-attracting-point, @def:orb-periodic-point, @def:orb-conjugacy), l'applicazione di raddoppio (@prop:orb-doubling-periodic), la famiglia logistica (@def:logi-logistic-map, @thm:logi-feigenbaum) e lo shift (@def:symb-shift, @thm:symb-logistic). L'analisi complessa, come in N5, è usata solo nell'ultima sezione.
