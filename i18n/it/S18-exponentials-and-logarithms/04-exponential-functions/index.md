---
title: "Funzioni esponenziali e i loro grafici"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/index.md
source_hash: "689f88ae"
translator: agent
reviewed_by: ""
---

Traccia le curve $y = x^2$ e $y = 2^x$ su uno stesso sistema di assi. Per $x = 2$ entrambe danno 4 e per $x = 4$ entrambe danno 16. Tra questi due punti la parabola sta più in alto, e a sinistra le due curve si incontrano per la terza volta. Quale curva sta più in alto molto a destra? La curva $y = 2^x$ tocca mai l'asse $x$ a sinistra? E come si distingue una curva esponenziale da una parabola quando si vedono solo pochi suoi punti?

::: figure fig:expf-opening {fig=s18-expf-opening width=0.85}
Le curve $y = x^2$ e $y = 2^x$ per $-2.5 \le x \le 5$. Si intersecano circa in $x = -0.767$, in $x = 2$ e in $x = 4$. A sinistra la curva $2^x$ corre vicino all'asse $x$.
:::

Il Capitolo 3 ha dato un significato a $b^x$ per ogni base $b > 0$ e ogni esponente reale $x$. Quindi $x \mapsto b^x$ è una funzione su tutti i numeri reali. In questo capitolo la studiamo come funzione, con gli strumenti di S17: il suo dominio e la sua immagine, il suo grafico, le sue trasformazioni e la sua inversa. Dimostriamo che il grafico non incontra mai l'asse, che raggiunge ogni altezza positiva esattamente una volta e che alla fine supera ogni parabola. Adattiamo inoltre curve esponenziali a dati sperimentali.

::: note {for=teachers}
La @sec:expf-definition definisce la funzione esponenziale e trasforma i punti del Capitolo 1 in una curva. La @sec:expf-properties dimostra la forma del grafico. La dimostrazione che l'immagine è l'insieme di tutti i numeri positivi dimezza un intervallo più volte e usa la completezza dei numeri reali del Capitolo 3; prepara il logaritmo del Capitolo 7. La @sec:expf-moving mostra che una traslazione di $b^x$ è una dilatazione e che tutte le basi danno un'unica forma; il riquadro «Attenzione» sull'asintoto riguarda l'errore più comune. La @sec:expf-two-points determina $a \cdot b^x$ per due punti e confronta modelli lineari ed esponenziali. La @sec:expf-vs-powers dimostra che $2^x > x^2$ per $x \ge 5$ e che ogni funzione esponenziale con base maggiore di 1 supera ogni potenza. La parte sulla retta reale nella @sec:expf-vs-powers può essere saltata in una prima lettura.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. riconoscere una funzione esponenziale e disegnare il suo grafico a partire da una tabella;
2. enunciare e dimostrare il dominio, l'immagine, l'ordine e l'asintoto di $y = b^x$, per $b > 1$ e per $0 < b < 1$;
3. trasformare il grafico di $y = b^x$, con il nuovo asintoto, l'immagine e le intercette;
4. determinare la curva $y = a \cdot b^x$ per due punti, e scegliere tra un modello lineare e uno esponenziale;
5. dimostrare che $2^n > n^2$ per $n \ge 5$, e che ogni funzione esponenziale con base maggiore di 1 supera ogni potenza di $x$.

## Che cosa ti serve

Dal Capitolo 1 servono il [[growth-factor|fattore di crescita]], il [[initial-value|valore iniziale]], la disuguaglianza di Bernoulli (@prop:dbl-bernoulli) e la corsa della @prop:dbl-wins. Dal Capitolo 2 servono gli [[rational-exponent|esponenti razionali]], come $2^{3/2} = 2\sqrt{2}$. Dal Capitolo 3 servono gli [[real-exponent|esponenti reali]], le loro proprietà (@thm:rexp-laws) e la regola d'ordine (@prop:rexp-order-real). Da S17 servono il [[function-domain|dominio]] e l'[[function-range|immagine]] di una funzione (Capitolo 1), le trasformazioni di grafici (Capitolo 2), le funzioni iniettive (Capitolo 6) e gli asintoti (Capitolo 11).
