---
title: "Correlazione"
source: content/S22-statistics/06-correlation/index.md
source_hash: "3e613a54"
translator: agent
reviewed_by: ""
---

Un negozio vende bibite fredde. Nelle giornate calde ne vende di più. Quanto è forte questo legame tra la temperatura e le vendite? La @fig:crr-opening mostra 12 giorni di dati inventati. Ogni giorno è un punto: la temperatura massima in orizzontale e il numero di bibite vendute in verticale.

::: figure fig:crr-opening {fig=s22-crr-opening width=0.6}
La temperatura massima e il numero di bibite fredde vendute in 12 giorni inventati. I punti salgono da sinistra a destra e sono vicini a una retta.
:::

I punti salgono da sinistra a destra e sono vicini a una retta. Anche un secondo negozio potrebbe vendere più bibite nelle giornate calde, ma i suoi punti potrebbero essere lontani da qualsiasi retta. Serve un numero che dica quanto i punti sono vicini a una retta e se la retta sale o scende. Questo capitolo costruisce quel numero, il coefficiente di correlazione $r$, a partire dai punteggi z del Capitolo 5. Per i 12 giorni della figura, $r = 0.97$.

::: note {for=teachers}
La Sezione 1 descrive a parole la forma di un grafico a dispersione: la direzione, la forma e l'intensità. La Sezione 2 definisce $r$ come la media dei prodotti dei punteggi z e dà una seconda formula per il calcolo a mano. La Sezione 3 dimostra che $-1 \le r \le 1$, che $r = \pm 1$ esattamente quando i punti stanno su una retta e che un cambio di unità non modifica $r$. La Sezione 4 mostra ciò che $r$ non vede: le curve, i singoli punti lontani e le medie di gruppi. La Sezione 5 discute perché una correlazione non dimostra una causa. Gli studenti spesso leggono $r = 0.5$ come «metà dei punti sta sulla retta». Chiedi loro di disegnare una nuvola con $r = 0.5$ e di confrontarla con la @fig:crr-strength.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. descrivere un grafico a dispersione per la sua direzione, la sua forma e la sua intensità;
2. calcolare il coefficiente di correlazione $r$ di una breve lista di coppie con i punteggi z o con la seconda formula;
3. dimostrare che $r$ sta tra $-1$ e 1, che $r = \pm 1$ esattamente quando i punti stanno su una retta e che un cambio di unità non modifica $r$;
4. spiegare perché $r$ misura solo la vicinanza a una retta e trovare l'effetto di un singolo punto lontano;
5. distinguere una correlazione tra medie di gruppi da una correlazione tra persone;
6. spiegare perché una correlazione in uno studio osservazionale non dimostra una causa e nominare le possibili variabili confondenti.

## Che cosa ti serve

Dal Capitolo 3 ti servono la media $\bar{x}$ e la deviazione standard $\sigma$ di una lista, con il divisore $n$. Dal Capitolo 5 ti servono il punteggio z (@def:zsc-score), la sua media e deviazione standard (@prop:zsc-mean-sd) e l'effetto di un cambio di unità (@prop:zsc-change). Dal Capitolo 1 ti servono gli [[observational-study|studi osservazionali]], le [[confounding-variable|variabili confondenti]] e gli [[randomized-controlled-experiment|esperimenti controllati randomizzati]]. Da S14 ti servono i [[scatter-plot|grafici a dispersione]] e le [[trend-line|rette di tendenza]], e da S20 le regole per le somme (@prop:sig-constant, @prop:sig-factor, @prop:sig-add).
