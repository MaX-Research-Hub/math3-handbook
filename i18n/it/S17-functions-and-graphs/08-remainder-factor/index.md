---
title: Il teorema del resto e il teorema di Ruffini
source: content/S17-functions-and-graphs/08-remainder-factor/index.md
source_hash: "e61d18cc"
translator: agent
reviewed_by: ""
---

Dividi il polinomio
$$ p(x) = x^3 - 4x^2 + x + 6 $$
per $x$, per $x - 1$ e per $x - 4$. La divisione tra polinomi o la regola di Ruffini del Capitolo 7 dà i resti 6, 4 e 10. Ora calcola i valori di $p$ in 0, 1 e 4:
$$ p(0) = 6, \qquad p(1) = 1 - 4 + 1 + 6 = 4, \qquad p(4) = 64 - 64 + 4 + 6 = 10. $$
Sono gli stessi numeri. Nella @fig:rft-opening ogni resto è un'altezza sul grafico di $p$. In $-1$, 2 e 3 l'altezza è 0, e lì la divisione non lascia nulla: $x + 1$, $x - 2$ e $x - 3$ sono fattori di $p$.

::: figure fig:rft-opening {fig=s17-rft-opening width=1}
Il grafico di $y = x^3 - 4x^2 + x + 6$. Il resto di una divisione per $x - a$ è l'altezza del grafico sopra $a$: 6 sopra 0, 4 sopra 1 e 10 sopra 4. Sopra le radici $-1$, 2 e 3 l'altezza è 0, e la divisione non lascia resto.
:::

Non è una coincidenza. In questo capitolo dimostriamo che il resto di $p$ per $x - a$ è sempre $p(a)$. Con questo fatto possiamo trovare un resto senza fare una divisione. Per esempio, il resto di $x^{100} - 2x^{51} + 3$ per $x - 1$ è $1 - 2 + 3 = 2$. Dallo stesso fatto ricaviamo il teorema di Ruffini: $x - a$ è un fattore di $p$ esattamente quando $a$ è una radice. Poi dimostriamo che un polinomio di grado $n$ ha al più $n$ radici, e che due polinomi che coincidono in abbastanza numeri sono uguali. Alla fine troviamo il polinomio di grado minimo che passa per punti dati.

::: note {for=teachers}
Il capitolo trasforma il teorema della divisione del Capitolo 7 in fatti sulle radici e sui valori. I risultati principali sono il teorema del resto (@thm:rft-remainder), il teorema di Ruffini (@thm:rft-factor) e il limite sul numero di radici (@thm:rft-at-most-n). La Sezione 4 dimostra il teorema di identità (@thm:rft-identity), che S15, Capitolo 3 ha enunciato senza una dimostrazione generale. La Sezione 5 costruisce il polinomio interpolante nella forma di Lagrange. Gli errori tipici sono il segno di $a$ in $x - a$ (@pit:rft-sign, @pit:rft-root-sign) e la convinzione che un elenco di valori determini il valore successivo (@pit:rft-next-term).
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare il resto di un polinomio per $x - a$ o per $ax - b$ senza fare una divisione, e usarlo per determinare coefficienti incogniti;
2. enunciare e dimostrare il teorema di Ruffini, e usarlo per scomporre polinomi quando conosci alcune radici;
3. dimostrare che un polinomio di grado $n$ ha al più $n$ radici, e che una retta orizzontale incontra il suo grafico al massimo $n$ volte;
4. dimostrare che due polinomi di grado al massimo $n$ che coincidono in $n + 1$ numeri hanno gli stessi coefficienti, e trovare coefficienti incogniti per confronto;
5. trovare il polinomio di grado minimo che passa per punti dati, e spiegare perché un elenco di valori non determina il valore successivo.

## Che cosa ti serve

Ti servono i [[polynomial|polinomi]] di S15, Capitolo 3, con il [[polynomial-degree|grado]] e il [[leading-coefficient|coefficiente direttore]]. Le dimostrazioni usano due fatti di quel capitolo: il grado di una somma (@prop:poly-degree-sum) e il grado di un prodotto (@prop:poly-degree-product). Ti servono le [[root-of-polynomial|radici]] di un polinomio e la legge di annullamento del prodotto di S15, Capitolo 6 (@thm:zp-zero-product). Dal Capitolo 7 ti servono il teorema della divisione (@thm:pdiv-division) e la regola di Ruffini (@thm:pdiv-synthetic).
