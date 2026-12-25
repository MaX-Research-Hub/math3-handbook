---
title: "La retta dei minimi quadrati"
source: content/S22-statistics/07-least-squares-line/index.md
source_hash: "d25c5b83"
translator: agent
reviewed_by: ""
---

Il negozio del Capitolo 6 vendeva più bibite fredde nelle giornate più calde, con correlazione $r = 0.97$. Il gestore vuole sapere quante bibite ordinare per domani, quando le previsioni indicano 30 gradi. In S14 abbiamo disegnato una retta di tendenza a occhio. Due persone disegnano due rette diverse e ottengono due risposte diverse. Quale retta è la migliore, e in che senso?

::: figure fig:lsl-opening {fig=s22-lsl-opening width=0.6}
Le 12 giornate inventate del Capitolo 6 con la retta dei minimi quadrati. Ogni segmento verticale unisce un punto alla retta. La sua lunghezza, con un segno, è il residuo del punto.
:::

Questo capitolo risponde alla domanda. Per ogni retta misuriamo le distanze verticali dei punti dalla retta, le eleviamo al quadrato e sommiamo i quadrati. La retta migliore è quella che rende questa somma più piccola possibile. La troviamo completando il quadrato, come in S15, e l'analisi non serve. La retta nella @fig:lsl-opening è questa retta migliore. Prevede circa 150 bibite per una giornata di 30 gradi.

::: note {for=teachers}
La Sezione 1 definisce i residui e la somma dei quadrati dei residui, e dimostra che la retta orizzontale migliore è la media. La Sezione 2 trova la retta dei minimi quadrati: la sua pendenza è $r \frac{\sigma_y}{\sigma_x}$, e la retta passa per il punto delle medie. La Sezione 3 spiega l'effetto di regressione, che Galton trovò nelle altezze di genitori e figli. La Sezione 4 dimostra che la retta lascia non spiegata la frazione $1 - r^2$ della varianza di $y$, e usa i grafici dei residui per giudicare la forma. La Sezione 5 riguarda la previsione, l'estrapolazione e la seconda retta per prevedere $x$ da $y$. Gli studenti spesso pensano che la retta migliore renda più piccola possibile la somma dei residui. Chiedi loro di trovare diverse rette con somma 0.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare i residui e la somma dei quadrati dei residui di una retta, e dimostrare che la costante migliore è la media;
2. dimostrare che la retta dei minimi quadrati ha pendenza $r \frac{\sigma_y}{\sigma_x}$ e passa per il punto delle medie, e calcolarla;
3. spiegare l'effetto di regressione con i punteggi z e riconoscere la fallacia della regressione;
4. usare $r^2$ e la deviazione standard dei residui per dire quanto bene la retta si adatta, e leggere un grafico dei residui;
5. prevedere con la retta, e dire quando una previsione è un'estrapolazione;
6. distinguere la retta per prevedere $y$ da $x$ dalla retta per prevedere $x$ da $y$.

## Che cosa ti serve

Dal Capitolo 6 ti servono il coefficiente di correlazione $r$ (@def:crr-r), la sua seconda formula (@prop:crr-formula) e il suo intervallo (@thm:crr-range). Dal Capitolo 5 ti servono i punteggi z (@def:zsc-score). Da S14 ti servono le [[trend-line|rette di tendenza]] e gli errori di una retta (@prop:trd-means). Da S15 ti servono il completamento del quadrato (@thm:cs-complete) e il valore minimo di $a(x - h)^2 + k$ (@prop:cs-least). Da S20 ti servono le regole per le somme (@prop:sig-constant, @prop:sig-factor, @prop:sig-add).
