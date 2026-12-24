---
title: "Fai un elenco, poi moltiplica: il principio di moltiplicazione"
source: content/S21-counting-and-probability/01-multiplication-principle/index.md
source_hash: "b1cf9290"
translator: agent
reviewed_by: ""
---

Un piccolo bar offre un pasto di tre portate. Ci sono 2 antipasti, zuppa o insalata. Ci sono 3 piatti principali, pesce, pollo o riso. Ci sono 2 dessert, frutta o torta. Un pasto è un antipasto, un piatto principale e un dessert. Quanti pasti diversi puoi ordinare?

::: figure fig:mpr-opening {fig=s21-mpr-opening width=1}
L'albero dei pasti. I primi rami danno l'antipasto, i rami successivi il piatto principale e gli ultimi rami il dessert. Ogni cammino dalla radice a una foglia è un pasto, e ci sono 12 foglie.
:::

Puoi elencare i pasti, come fa l'albero nella @fig:mpr-opening. Ogni cammino da sinistra a destra è un pasto. L'albero ha 2 rami all'inizio, 3 rami dopo ogni antipasto e 2 rami dopo ogni piatto principale. Quindi ha $2 \cdot 3 = 6$ cammini dopo due portate e $6 \cdot 2 = 12$ foglie alla fine. In questo capitolo trasformiamo questa osservazione in una regola e la usiamo per contare oggetti troppo numerosi per un elenco, come le password di 8 caratteri.

::: note {for=teachers}
La @sec:mpr-lists chiede elenchi accurati in un ordine fisso, con alberi e tabelle di S13. La @sec:mpr-product enuncia e dimostra il principio di moltiplicazione, prima per due passi, con un rettangolo di punti, e poi per un numero qualsiasi di passi. La @sec:mpr-addition dà il principio di addizione e suddivide un conteggio in casi. La @sec:mpr-words conta stringhe e sottoinsiemi, e dimostra che un insieme di $n$ elementi ha $2^n$ sottoinsiemi tramite una corrispondenza con le stringhe di S e N. Questa corrispondenza è la prima di molte nel libro. L'errore tipico del capitolo è moltiplicare quando il numero di scelte in un passo dipende da una scelta precedente. Chiedi agli studenti di dire ad alta voce «per ogni prima scelta, ci sono ... seconde scelte» prima di moltiplicare.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. fare un elenco di tutti gli oggetti di un conteggio piccolo, in un ordine che non ne salti e non ne ripeta nessuno;
2. contare gli esiti di scelte fatte una dopo l'altra con il principio di moltiplicazione;
3. dividere un conteggio in casi che non si sovrappongono, e sommare i casi;
4. contare le stringhe di una data lunghezza da un dato insieme di simboli;
5. contare i sottoinsiemi di un insieme finito.

## Che cosa ti serve

Da S13, Capitolo 9, ti servono i [[tree-diagram|diagrammi ad albero]] e le [[table-of-outcomes|tabelle degli esiti]] di un [[two-stage-experiment|esperimento in due fasi]]. Da S15, Capitolo 1, ti servono le [[power|potenze]] come $2^{10}$ e $10^6$. Da S11, Capitolo 5, ti servono gli insiemi scritti con le graffe, come $\{2, 4, 6\}$. Le dimostrazioni per induzione di S20, Capitolo 8, compaiono una volta.
