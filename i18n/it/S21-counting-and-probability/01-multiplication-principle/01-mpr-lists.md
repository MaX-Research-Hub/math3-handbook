---
title: "Fare un elenco"
source: content/S21-counting-and-probability/01-multiplication-principle/01-mpr-lists.md
source_hash: "0f0bbd27"
translator: agent
reviewed_by: ""
---

Prima di contare con una regola, contiamo con un elenco. Un elenco mostra ciò che contiamo e ci permette di verificare una regola su un caso piccolo. Ma un elenco è utile solo se è completo e non contiene ripetizioni. Un elenco in un ordine fisso garantisce entrambe le cose.

## Elenchi in ordine

Maia ha le cifre 1, 2 e 3 su tre carte. Mette due carte affiancate per formare un numero di due cifre. Quali numeri può formare?

Un elenco in ordine casuale, come 21, 13, 32, 12, 31, è difficile da verificare. Manca un numero? Abbiamo scritto due volte lo stesso numero? Metti invece l'elenco in ordine. Prima vengono i numeri che iniziano con 1, poi quelli che iniziano con 2, poi quelli che iniziano con 3:
$$ 12, \ 13, \qquad 21, \ 23, \qquad 31, \ 32. $$
Ogni gruppo ha 2 numeri, perché dopo la prima carta restano due carte. Così vediamo che 23 mancava nel primo elenco e che i numeri sono 6.

Questo ordine è quello del dizionario. Confrontiamo prima i primi simboli e solo quando sono uguali confrontiamo i secondi. Un elenco in ordine alfabetico mostra la sua struttura: qui ha 3 gruppi di 2.

::: example ex:mpr-outfits (Camicie e pantaloni)
Leo ha 4 camicie, bianca, blu, verde e rossa, e 3 pantaloni, nero, grigio e marrone. Un abbinamento è formato da una camicia e un paio di pantaloni. Una tabella elenca gli abbinamenti, con una riga per ogni camicia e una colonna per ogni paio di pantaloni:

| | nero | grigio | marrone |
| --- | --- | --- | --- |
| bianca | bianca, nero | bianca, grigio | bianca, marrone |
| blu | blu, nero | blu, grigio | blu, marrone |
| verde | verde, nero | verde, grigio | verde, marrone |
| rossa | rossa, nero | rossa, grigio | rossa, marrone |

Ogni abbinamento si trova in una sola cella e ogni cella corrisponde a un abbinamento. La tabella ha 4 righe di 3 celle, quindi ci sono 12 abbinamenti.
:::

## Alberi

Una tabella ha spazio per due scelte. Per tre o più scelte disegniamo un albero, come in S13. Ogni livello dell'albero corrisponde a una scelta e ogni cammino dalla radice a una foglia è un esito. I pasti della @fig:mpr-opening sono un albero con tre livelli.

Un albero funziona anche quando le scelte successive dipendono dalle precedenti. Nei numeri di Maia, la seconda carta dipende dalla prima. Dopo 1 i rami sono 2 e 3, dopo 2 sono 1 e 3, e dopo 3 sono 1 e 2. I nomi dei rami cambiano, ma il loro numero è sempre 2.

::: example ex:mpr-games (Al meglio di tre partite)
Anna e Ben si sfidano finché uno di loro vince due partite. Nessuna partita finisce in pareggio. Come può andare la sfida?

Scrivi A quando Anna vince una partita e B quando la vince Ben. Dopo AA o BB la sfida è finita. Dopo AB o BA c'è una terza partita. L'albero dà l'elenco
$$ \text{AA}, \ \text{ABA}, \ \text{ABB}, \ \text{BAA}, \ \text{BAB}, \ \text{BB}. $$
Ci sono 6 svolgimenti possibili. Qui l'albero non ha lo stesso numero di rami ovunque, quindi il conteggio non è un semplice prodotto. Un elenco è il metodo sicuro.
:::

::: pitfall pit:mpr-random-list (Un elenco senza ordine)
Tom elenca i numeri di due cifre diverse formati con 1, 2, 3 e 4: «12, 21, 34, 43, 13, 31, 24, 42, 14, 41». Ne trova 10. Ha dimenticato 23 e 32. In ordine dizionario l'elenco ha 4 gruppi, uno per ogni cifra iniziale, e ogni gruppo ha 3 numeri. Quindi ci sono 12 numeri e se in un gruppo manca un numero ce ne accorgiamo subito.
:::

::: check chk:mpr-lists
1. Elenca in ordine alfabetico tutti i numeri di due cifre diverse formati con 5, 6, 7 e 8. Quanti sono?
2. Si lancia una moneta tre volte. Elenca i risultati, come TCC, in ordine, con T (testa) prima di C (croce).
3. Nell'@ex:mpr-games, supponiamo che la sfida finisca quando un giocatore ha vinto tre partite. Quante sfide finiscono dopo esattamente tre partite?
:::
