---
title: "Giochi equi e giochi non equi"
source: content/S13-data-and-chance/10-fair-games/index.md
source_hash: "9508dc0d"
translator: agent
reviewed_by: ""
---

Mai e Leo lanciano due dadi e moltiplicano i due numeri. Mai guadagna un punto quando il prodotto è pari, e Leo guadagna un punto quando è dispari. «Ci sono due tipi di prodotto, pari e dispari», dice Mai, «quindi il gioco è equo.» Dopo 20 partite Mai ha 16 punti e Leo ne ha 4. La @fig:fair-opening mostra perché.

::: figure fig:fair-opening {fig=s13-fair-opening width=0.95}
(a) I prodotti di due dadi. Le 27 celle con prodotto pari sono colorate, e solo le 9 celle con due numeri dispari sono bianche. (b) I punti di Mai e Leo dopo 20 partite.
:::

I prodotti sono pari in 27 delle 36 coppie equiprobabili, quindi Mai vince una partita con probabilità $\tfrac{27}{36} = \tfrac{3}{4}$. In 20 partite può aspettarsi circa $\tfrac{3}{4} \times 20 = 15$ punti. In questo capitolo decidiamo quando un gioco è equo e troviamo la vincita media per partita di molte partite. La usiamo per rendere equo un gioco che non lo è, e dimostriamo che una moneta non ricorda i lanci precedenti.

::: note {for=teachers}
Il capitolo unisce la probabilità dei Capitoli 7-9 e la media del Capitolo 3. La prima Sezione definisce un gioco equo tramite probabilità di vincita uguali, e decide l'equità a partire da tabelle degli esiti. La secondalla Sezione definisce il valore atteso di una vincita come somma di vincite per probabilità. Dimostra che la vincita media di partite vere è la stessa somma con le frequenze relative al posto delle probabilità. La terza sezione trova il prezzo equo di un gioco e i punti che rendono equo un gioco non equo; questa è l'abilità di tappa del capitolo. L'ultima sezione dimostra con la regola del prodotto che una moneta non ha memoria, e studia le serie di risultati uguali in liste di lanci vere e inventate. Gli errori tipici sono contare i tipi di risultato come se fossero equiprobabili, e prendere la media semplice delle vincite possibili. Gli alunni si aspettano anche di vincere il valore atteso in una sola partita, e pensano che dopo una serie di teste «debba» uscire croce.
:::

## Obiettivi

Dopo questo capitolo saprai:

- decidere se un gioco è equo a partire da una tabella o da un diagramma ad albero dei suoi esiti;
- trovare il valore atteso della vincita di un gioco, e spiegarlo come vincita media per partita di molte partite;
- trovare il prezzo equo di un gioco, e assegnare punti che rendano equo un gioco non equo;
- spiegare perché una moneta non ha memoria, e perché le serie di risultati uguali sono frequenti nei lanci veri.

## Prima di cominciare

Dal Capitolo 3 ti serve la media di una lista di numeri. Dal Capitolo 7 ti servono la [[probability-of-event|probabilità di un evento]] e l'[[complementary-event|evento contrario]]. Dal Capitolo 8 ti servono la [[relative-frequency|frequenza relativa]] e il modo in cui si stabilizza con molte prove. Dal Capitolo 9 ti servono la [[table-of-outcomes|tabella degli esiti]], il [[tree-diagram|diagramma ad albero]] e la regola del prodotto.
