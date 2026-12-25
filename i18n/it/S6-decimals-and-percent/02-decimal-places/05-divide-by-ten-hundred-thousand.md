---
title: Dividere per 10, 100 e 1000
source: content/S6-decimals-and-percent/02-decimal-places/05-divide-by-ten-hundred-thousand.md
source_hash: "f8c05791"
translator: agent
reviewed_by: ""
---

La divisione per 10 annulla la moltiplicazione per 10. Quindi se le cifre si spostano a sinistra quando moltiplichiamo, si spostano a destra quando dividiamo.

## Le cifre si spostano a destra

Guarda la @fig:dpl-divide-chart. Ogni riga è la riga sopra divisa per 10. Ogni cifra si sposta di una posizione a destra. Quando le cifre passano la virgola, scriviamo degli zeri nelle posizioni vuote tra la virgola e la prima cifra.

::: figure fig:dpl-divide-chart {fig=s6-dpl-divide-chart width=1}
Una tabella del valore posizionale con le righe 45; 4.5; 0.45 e 0.045. Ogni riga è la riga sopra divisa per 10. Le frecce collegano ogni cifra alla stessa cifra una posizione a destra. Gli zeri riempiono le posizioni vuote davanti alle cifre.
:::

::: proposition prop:dpl-divide-power (Dividere per 10, 100 e 1000)
Per dividere un numero decimale per 10, sposta ogni cifra di una posizione a destra. Per dividere per 100, sposta ogni cifra di due posizioni a destra. Per dividere per 1000, sposta ogni cifra di tre posizioni a destra. Metti degli zeri nelle posizioni vuote tra la virgola e le cifre.
:::

::: proof (Perché funziona)
Una divisione chiede il numero che dobbiamo moltiplicare per tornare al punto di partenza. Se spostiamo le cifre di 45 di una posizione a destra, otteniamo 4.5. Per la @prop:dpl-times-power, $10 \times 4.5 = 45$, perché le cifre tornano indietro di una posizione a sinistra. Quindi $45 \div 10 = 4.5$. Lo stesso ragionamento vale per 100 e 1000, con due e tre posizioni. Possiamo vederlo anche con le frazioni: dividere per 10 significa trovare $\frac{1}{10}$ del numero, e $\frac{1}{10}$ di 4 decine è 4 unità.
:::

::: example ex:dpl-one-sheet (Quanto è spesso un foglio?)
Una pila di 1000 fogli di carta più spessa è alta 96 mm. Quanto è spesso un foglio? Calcola $96 \div 1000$. Il 9 sta nelle decine e si sposta di tre posizioni a destra, nei centesimi. Il 6 si sposta dalle unità ai millesimi. Le unità e i decimi sono vuoti, quindi lì scriviamo degli zeri: $96 \div 1000 = 0.096$. Un foglio è spesso 0.096 mm, un po' meno di 0.1 mm.
:::

::: example ex:dpl-whole-divided (Un numero naturale diviso per 100)
Calcola $3 \div 100$. Pensa a 3 come 3.00. Il 3 si sposta di due posizioni a destra, dalle unità ai centesimi. Quindi $3 \div 100 = 0.03$. Verifica: $100 \times 0.03 = 3$.
:::

::: pitfall pit:dpl-missing-zeros (Gli zeri che riempiono le posizioni)
Ben scrive $3 \div 100 = 0.3$. Ma $100 \times 0.3 = 30$, non 3. Ha spostato il 3 di una sola posizione. Conta le posizioni mentre sposti le cifre e riempi ogni posizione vuota con uno 0. Una verifica con la moltiplicazione fa trovare l'errore.
:::

## Gioco: Quale carta è?

Un gioco per due giocatori. Prepara sei carte con operazioni: $\times 10$, $\times 100$, $\times 1000$, $\div 10$, $\div 100$ e $\div 1000$. Prepara delle carte con numeri decimali come 4.8; 0.36; 25; 7.05 e 0.009. La @fig:dpl-game-cards mostra alcune delle carte.

::: figure fig:dpl-game-cards {fig=s6-dpl-game-cards width=0.85}
Le sei carte con le operazioni, colorate. Sotto, la carta con il numero 4.8, una carta coperta e il risultato 0.048.
:::

1. Metti in un mucchio le carte con i numeri, coperte. Il Giocatore A prende la carta in cima e la mostra.
2. Il Giocatore A sceglie una carta con un'operazione e la tiene segreta. Il Giocatore A calcola il risultato e lo scrive su un foglio. Poi il Giocatore A mette la carta coperta, come nella figura.
3. Il Giocatore B deve indovinare la carta nascosta. Per 4.8 e 0.048, la carta è $\div 100$, perché ogni cifra si è spostata di due posizioni a destra.
4. Se il Giocatore B indovina, prende 1 punto. Se il Giocatore A ha scritto un risultato sbagliato, il Giocatore B prende 2 punti.
5. Scambiate i ruoli. Il primo giocatore a raggiungere 10 punti vince.

Giocate di nuovo con tre carte con le operazioni in fila, per esempio $\times 100$ e poi $\div 1000$. Sai trovare una carta che faccia il lavoro di entrambe?

::: check chk:dpl-divide
1. Calcola $72 \div 10$, $72 \div 100$ e $72 \div 1000$.
2. Calcola $5.6 \div 100$.
3. 1000 chicchi di riso pesano 25 g. Quanto pesa un chicco?
:::
