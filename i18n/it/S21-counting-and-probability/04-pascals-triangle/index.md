---
title: "Il triangolo di Tartaglia"
source: content/S21-counting-and-probability/04-pascals-triangle/index.md
source_hash: "fc8ba52b"
translator: agent
reviewed_by: ""
---

Scrivi il numero 1 in cima. Sotto, scrivi righe di numeri. Ogni riga inizia e finisce con 1, e ogni altro numero è la somma dei due numeri che gli stanno sopra. Quali numeri compaiono nelle righe?

::: figure fig:pas-opening {fig=s21-pas-opening width=0.75}
Righe da 0 a 7 del triangolo. I due numeri 10 nella riga 5 danno il numero $10 + 10 = 20$ nella riga 6.
:::

La @fig:pas-opening mostra le prime otto righe. La riga 5 è $1, 5, 10, 10, 5, 1$. Questi sono i numeri $\binom{5}{0}, \binom{5}{1}, \dots, \binom{5}{5}$ del Capitolo 3, e anche tutte le altre righe danno i coefficienti binomiali. Questo capitolo lo dimostra, e usa il triangolo per contare cammini su un reticolo e per trovare somme di coefficienti binomiali.

::: note {for=teachers}
La @sec:pas-rows definisce il triangolo con i coefficienti binomiali e legge nelle sue righe i fatti del Capitolo 3. La @sec:pas-rule dimostra la regola di Tartaglia in due modi. La dimostrazione per conteggio divide le scelte in quelle che contengono un oggetto fissato e quelle che non lo contengono. La dimostrazione algebrica somma due frazioni. Ne segue che il triangolo delle somme è il triangolo dei coefficienti binomiali. Nella @sec:pas-paths un cammino su un reticolo corrisponde a una stringa di passi a destra e in alto, quindi il numero dei cammini è un coefficiente binomiale. La @sec:pas-patterns dimostra l'identità della mazza da hockey. Fai costruire agli studenti le righe a mano fino alla riga 10 prima che usino una calcolatrice.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. scrivere le righe del triangolo di Tartaglia con addizioni, e leggerci i coefficienti binomiali;
2. dimostrare la regola di Tartaglia con un conteggio e per via algebrica;
3. contare i cammini su un reticolo che vanno solo a destra e in alto;
4. trovare somme lungo una diagonale del triangolo con l'identità della mazza da hockey.

## Che cosa ti serve

Dal Capitolo 3 ti servono i [[binomial-coefficient-school|coefficienti binomiali]] e la loro formula (@thm:cmb-formula), la simmetria $\binom{n}{k} = \binom{n}{n - k}$ (@thm:cmb-symmetry) e le somme delle righe (@cor:cmb-sum). Dal Capitolo 2 ti servono le parole con lettere ripetute (@thm:pmn-repeats). Due dimostrazioni usano l'induzione, come in S20.
