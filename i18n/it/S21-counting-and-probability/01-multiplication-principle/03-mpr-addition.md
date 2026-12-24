---
title: "Il principio di addizione"
source: content/S21-counting-and-probability/01-multiplication-principle/03-mpr-addition.md
source_hash: "c5d45b0c"
translator: agent
reviewed_by: ""
---

Il principio di moltiplicazione conta scelte fatte una dopo l'altra: prima questa, poi quella. Molti problemi di conteggio richiedono invece questa *o* quella. Allora dividiamo gli oggetti in gruppi, contiamo ogni gruppo e sommiamo.

## Casi che non si sovrappongono

::: theorem thm:mpr-addition (Il principio di addizione)
Un insieme di oggetti è suddiviso in gruppi in modo che ogni oggetto appartenga esattamente a un gruppo. Se i gruppi hanno $a_1, a_2, \dots, a_k$ oggetti, allora l'insieme ha $a_1 + a_2 + \dots + a_k$ oggetti.
:::

::: proof
Contiamo gli oggetti gruppo per gruppo. Ogni oggetto è contato nel proprio gruppo e in nessun altro gruppo, quindi ogni oggetto è contato esattamente una volta.
:::

Questa regola è il **principio di addizione**. La sua condizione è che ogni oggetto appartenga esattamente a un gruppo. I gruppi non devono sovrapporsi e devono contenere tutti gli oggetti. Questi gruppi sono i casi del conteggio.

::: example ex:mpr-even (Numeri pari di tre cifre diverse)
Portiamo a termine il conteggio del @pit:mpr-depends. Dividiamo i numeri pari da 100 a 999 con tre cifre diverse in due casi secondo la cifra delle unità.

- La cifra delle unità è 0. La prima cifra ha 9 possibilità, da 1 a 9, e la cifra delle decine ha 8 possibilità. Questo caso ha $9 \cdot 8 = 72$ numeri.
- La cifra delle unità è 2, 4, 6 oppure 8. Questo passo ha 4 possibilità. La prima cifra non è 0 e non coincide con la cifra delle unità, quindi ha 8 possibilità. La cifra delle decine è diversa da tutte e due, quindi ha 8 possibilità. Questo caso ha $4 \cdot 8 \cdot 8 = 256$ numeri.

Ogni numero pari appartiene esattamente a un caso, quindi per il principio di addizione ci sono $72 + 256 = 328$ numeri.
:::

In ogni caso dell'@ex:mpr-even il principio di moltiplicazione funziona, perché all'interno di un caso il numero di possibilità non dipende dai passi precedenti. Questo è lo schema abituale: dividere in casi, moltiplicare all'interno di ogni caso, poi sommare i casi.

## Strade su una mappa

Una mappa stradale, come nella @fig:mpr-roads, spesso richiede entrambi i principi.

::: figure fig:mpr-roads {fig=s21-mpr-roads width=0.8}
Tre strade vanno dalla città $A$ alla città $B$, e due strade vanno da $B$ a $C$. Altre due strade vanno direttamente da $A$ a $C$.
:::

::: example ex:mpr-roads (Percorsi da A a C)
Nella @fig:mpr-roads, quanti percorsi vanno da $A$ a $C$ senza passare due volte per la stessa città?

Un percorso o passa per $B$ o è diretto. Passando per $B$, il principio di moltiplicazione dà $3 \cdot 2 = 6$ percorsi. I percorsi diretti sono 2. Nessun percorso è dei due tipi insieme, quindi ci sono $6 + 2 = 8$ percorsi.
:::

::: example ex:mpr-plates (Targhe automobilistiche)
In un dato paese, una targa ha o 2 lettere seguite da 3 cifre, come AB 123, o 3 lettere seguite da 2 cifre, come ABC 12. Ci sono 26 lettere. Quante targhe ci sono?

Il primo tipo ha $26^2 \cdot 10^3 = 676\,000$ targhe. Il secondo tipo ha $26^3 \cdot 10^2 = 1\,757\,600$ targhe. Una targa del primo tipo ha una cifra al terzo posto, e una targa del secondo tipo ha una lettera in quella posizione, quindi nessuna targa è dei due tipi insieme. Il totale è $676\,000 + 1\,757\,600 = 2\,433\,600$.
:::

::: pitfall pit:mpr-overlap (Gruppi che si sovrappongono)
«Quanti numeri da 1 a 20 sono pari o divisibili per 3? Ci sono 10 numeri pari e 6 multipli di 3, quindi 16.» Ma 6, 12 e 18 appartengono ai due gruppi e vengono contati due volte. Il conteggio corretto è $16 - 3 = 13$. Il principio di addizione richiede gruppi che non si sovrappongono. Il Capitolo 6 conta gruppi che si sovrappongono.
:::

::: check chk:mpr-addition
1. Una studentessa sceglie un libro tra 6 romanzi, 4 raccolte di poesie e 5 libri di storia. Quante sono le sue possibilità di scelta?
2. Nella @fig:mpr-roads si costruisce una nuova strada da $B$ a $C$. Quanti percorsi vanno ora da $A$ a $C$?
3. Quanti numeri da 10 a 99 hanno due cifre diverse? Contali con il principio di moltiplicazione e poi come tutti i numeri di due cifre meno quelli con cifre uguali.
4. Quanti numeri dispari da 100 a 999 hanno tre cifre diverse?
:::
