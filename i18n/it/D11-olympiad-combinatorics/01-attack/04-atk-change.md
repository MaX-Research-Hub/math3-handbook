---
title: Cambia il problema
source: content/D11-olympiad-combinatorics/01-attack/04-atk-change.md
source_hash: "cf47b5a3"
translator: agent
reviewed_by: ""
---

Se un problema resiste, cambialo. Risolvilo partendo dalla fine invece che dall'inizio. Conta ciò che non vuoi invece di ciò che vuoi. Traducilo in un altro linguaggio, dove vale un fatto noto. Aggiungi una condizione per ottenere un caso particolare, o togline una per vedere che cosa succede. Il problema cambiato non è quello di partenza, ma la sua soluzione è spesso gran parte della strada. Questa sezione mostra quattro di questi cambiamenti.

## Ragiona a ritroso

::: example ex:atk-bachet (Il gioco del 100)
Due giocatori partono dal totale 0 e giocano a turno. A ogni turno si aggiunge al totale un numero intero da 1 a 10. Il giocatore che porta il totale esattamente a 100 vince. Quale giocatore può assicurarsi la vittoria, e come?
:::

Una versione di questo gioco appare in un libro francese di rompicapi numerici di C.-G. Bachet, stampato nel 1612 [@bachet1612]. In avanti ci si perde: da 0 ci sono dieci mosse, da ciascuna di esse altre dieci, e l'albero ha più rami di quanti se ne possano controllare. Quindi parti dalla fine.

- Se dici 100, vinci. Quindi vuoi dire 100.
- Puoi dire 100 se l'avversario lascia un totale da 90 a 99. L'avversario deve lasciare un totale del genere se tu dici 89: da 89 ogni mossa dà un totale da 90 a 99. Quindi vuoi dire 89.
- Con lo stesso ragionamento, da 78 ogni mossa porta a un totale da 79 a 88, e da lì puoi dire 89. Quindi vuoi dire 78.

Tornando indietro di 11 alla volta, i totali da dire sono $100, 89, 78, 67, 56, 45, 34, 23, 12, 1$: i numeri che lasciano resto 1 nella divisione per 11. La @fig:atk-backwards li contrassegna.

::: figure fig:atk-backwards {fig=d11-atk-backwards}
I totali da dire nel gioco del 100, trovati ragionando a ritroso da 100. Ciascuno è 11 in più del precedente. Qualunque cosa aggiunga l'avversario, da 1 a 10, il giocatore può aggiungere quanto manca a 11 e dire il totale contrassegnato successivo.
:::

Quindi il primo giocatore vince: dice 1, e dopo ogni mossa dell'avversario, che aggiunge un certo $a$ da 1 a 10, aggiunge $11 - a$, che è di nuovo un numero da 1 a 10. Il totale passa così per $1, 12, 23, \dots, 89$ e raggiunge 100 al turno del primo giocatore. L'avversario non potrà mai dire un totale contrassegnato, poiché i totali contrassegnati distano 11 l'uno dall'altro e una mossa aggiunge al massimo 10.

Il metodo del ragionamento a ritroso trova la strategia; la dimostrazione poi va in avanti, come nel paragrafo precedente. Il Capitolo 12 ne fa una teoria dei giochi, con posizioni in cui il giocatore che deve muovere vince o perde.

Ragionare a ritroso non serve solo nei giochi: la Sezione 1 ha trovato la coppia $8$ e $0$ guardando gli estremi dell'elenco delle risposte. Quando l'inizio di un processo ha molte scelte e la fine ne ha poche, comincia dalla fine.

## Conta il complementare

::: example ex:atk-strings (Stringhe con due uni consecutivi)
Quante stringhe di $n$ cifre, ciascuna 0 o 1, contengono due 1 affiancati da qualche parte?
:::

Una stringa può contenere il blocco 11 una volta, due volte, in sovrapposizione come in 111, e in molti altri modi. Per contare direttamente queste stringhe dovremmo ordinarle in base alla prima posizione di un blocco 11, e il conteggio diventa complicato. Le stringhe prive del blocco sono più semplici, e il [[complement|complementare]] di ciò che cerchiamo è esattamente l'insieme di queste stringhe. Ci sono in totale $2^n$ stringhe, quindi la risposta è $2^n - a_n$, dove $a_n$ è il numero di stringhe di lunghezza $n$ senza due 1 affiancati.

Per contare $a_n$, guarda l'ultima cifra. Una stringa valida di lunghezza $n \ge 3$ finisce per 0 o per 01. Se finisce per 0, togliendo lo 0 si ottiene una qualsiasi stringa valida di lunghezza $n - 1$. Se finisce per 01, togliendo 01 si ottiene una qualsiasi stringa valida di lunghezza $n - 2$. Quindi
$$ a_n = a_{n-1} + a_{n-2} , \qquad a_1 = 2 , \quad a_2 = 3 , $$
dato che 0 e 1 sono validi, e 00, 01 e 10 sono validi. Si tratta dei numeri [[fibonacci-number|di Fibonacci]], spostati: $a_n = F_{n+2}$, con $F_1 = F_2 = 1$. La risposta alla domanda è $2^n - F_{n+2}$. Per $n = 10$ è $1024 - 144 = 880$.

Il complementare aiuta quando gli oggetti «cattivi» hanno una descrizione semplice, come quando «almeno uno» si trasforma in «nessuno».

## Traduci il problema

::: proposition prop:atk-consecutive-product (Prodotto di interi consecutivi)
Il prodotto di $k$ interi consecutivi è divisibile per $k!$.
:::

Come enunciato sulla divisibilità, questo ci chiede di contare i fattori 2, 3, 5, ... in un prodotto e in $k!$, e di confrontare i conteggi. Si può fare, ma è faticoso. Traducilo in un problema di conteggio, e diventa un fatto noto.

::: proof
Gli interi siano $m + 1, m + 2, \dots, m + k$. Se uno di essi è 0, il prodotto è 0, che è divisibile per $k!$. Se sono tutti positivi, allora $m \ge 0$ e
$$ (m + 1)(m + 2) \cdots (m + k) = k! \cdot \frac{(m + k)!}{m! \, k!} = k! \binom{m + k}{k} . $$
Il [[binomial-coefficient|coefficiente binomiale]] $\binom{m+k}{k}$ conta i sottoinsiemi di dimensione $k$ di un insieme di $m + k$ elementi, quindi è un intero, e il prodotto è divisibile per $k!$. Se tutti gli interi sono negativi, il prodotto è $(-1)^k$ volte il prodotto dei loro valori assoluti, che sono $k$ interi positivi consecutivi.
:::

::: lean prop:atk-consecutive-product
:::

La traduzione ha ridotto una domanda sui fattori al fatto che un conteggio dà un numero intero. Lo schema ricorre nei Capitoli 6 e 7: un numero è intero, o pari, o divisibile per $p$, perché conta oggetti che vengono a gruppi di 1, 2 o $p$.

## Aggiungi o togli una condizione

Altri due cambiamenti vanno in direzioni opposte.

**Aggiungi una condizione.** Risolvi prima un caso particolare: $n$ piccolo, dati simmetrici, oppure un oggetto in una posizione comoda. Il rompicapo della stretta di mano è stato risolto prima per una coppia invitata. La soluzione di un caso particolare spesso funziona in generale con piccole modifiche; se non funziona, mostra dove il caso generale è più difficile.

**Togli una condizione.** Ometti una condizione e guarda che cosa cambia. Se il problema resta vero, la dimostrazione non dovrebbe usare quella condizione. Se diventa falso, il controesempio mostra dove la condizione entra nella dimostrazione. Per il cerchio, l'esagono ha 30 regioni invece di 31, quindi la dimostrazione deve usare «mai tre corde per un punto» nei punti d'intersezione, e la Sezione 5 mostra dove.

::: example ex:atk-drop-condition (Pesi che non sono potenze di 2)
Nel problema della bilancia, sostituisci i pesi $1, 2, 4$ con $1, 2, 3$. Il peso 3 non è più pesante di $1 + 2$, quindi il @lem:atk-heaviest non vale: la disposizione «1 a sinistra, 2 a sinistra, 3 a destra» è valida, poiché $3 \le 3$, benché il peso più pesante sia a destra. La dimostrazione della Sezione 3 si basa sul lemma, quindi il conteggio può cambiare, e cambia: gli esercizi trovano 17 disposizioni, non 15.
:::

La dimostrazione della Sezione 3 usava il fatto che ogni peso è più pesante della somma di tutti quelli più leggeri, e i nuovi pesi violano esattamente questa proprietà. Togliere una condizione ha mostrato dove era necessaria.

::: check chk:atk-change
1. Nel gioco del 100, l'avversario inizia invece di te. Puoi ancora vincere se l'avversario commette un errore. Quali totali devi cercare di dire?
2. Quante stringhe di lunghezza 5 di 0 e 1 contengono due 1 affiancati? Elenca le 13 stringhe che non lo contengono.
3. Dimostra che il prodotto di 4 interi consecutivi è divisibile per 24, usando la @prop:atk-consecutive-product, e verifica per $5 \cdot 6 \cdot 7 \cdot 8$.
:::
