---
title: I grafi nei problemi delle Olimpiadi
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/index.md
source_hash: "bba40808"
translator: agent
reviewed_by: ""
---

Sei giocatori si incontrano in un torneo, e ogni coppia gioca una partita senza pareggi. La @fig:ogr-opening rappresenta ogni partita con una freccia dal vincitore allo sconfitto. Possiamo sempre elencare tutti i giocatori in modo che ognuno batta il successivo? Nella figura l'elenco 4, 0, 1, 2, 3, 5 funziona. Rédei dimostrò nel 1934 che un elenco così esiste per ogni torneo, e la dimostrazione è una breve induzione che un programma può eseguire.

::: figure fig:ogr-opening {fig=d11-ogr-opening}
Un torneo con sei giocatori. Tra due giocatori qualsiasi c'è una freccia, dal vincitore allo sconfitto. Le frecce colorate formano un cammino attraverso tutti e sei i giocatori, $4 \to 0 \to 1 \to 2 \to 3 \to 5$, in cui ogni giocatore batte il successivo.
:::

Quasi tutti i problemi di questo capitolo non nominano i grafi. Parlano di persone che si conoscono, giocatori che si incontrano, lettere su certi argomenti e carte in una mano. Il primo passo è scegliere i vertici e gli archi, e dopo quel passo valgono gli strumenti di D1: il lemma delle strette di mano, il teorema di Eulero, il teorema di Hall e il teorema di Ramsey. Il secondo passo è usarli come richiedono i problemi olimpici, con un'idea di conteggio, un'induzione o una scelta estremale dei capitoli precedenti.

La Sezione 1 trasforma i testi dei problemi in grafi. La Sezione 2 studia i tornei: ogni torneo ha un cammino attraverso tutti i giocatori, e un giocatore con il maggior numero di vittorie raggiunge ogni altro giocatore in al massimo due passi. La Sezione 3 mostra che molti archi impongono un triangolo, e li conta. La Sezione 4 usa la parità: l'etichettatura dell'IMO 1991 e la partizione di Gallai di ogni grafo in due parti con gradi pari all'interno. La Sezione 5 applica il teorema di Hall a un gioco di carte e agli orari scolastici. La Sezione 6 risolve il problema dei diciassette corrispondenti dell'IMO 1964 e quello dei nove punti dell'IMO 1992.

## Obiettivi

Dopo questo capitolo saprai:

- trasformare un problema su persone, partite o oggetti in un grafo, e scegliere quali elementi sono vertici e quali sono archi;
- trovare un cammino attraverso tutti i giocatori di un torneo per inserimento, e dimostrare che un giocatore con il maggior numero di vittorie è un re;
- dimostrare che più di $n^2/4$ archi impongono un triangolo, e dare una stima dal basso del numero di triangoli;
- usare la parità dei gradi e passeggiate lungo archi non usati, e dividere i vertici di un grafo qualsiasi in due parti con gradi pari all'interno;
- applicare il teorema di Hall per mezzo dei gradi, come nel gioco di carte di Fitch Cheney e negli orari scolastici;
- risolvere problemi di tipo Ramsey dividendo gli archi in un vertice secondo il colore e contando i triangoli monocromatici.

## Prerequisiti

Ti servono i grafi di D1, Capitoli 9-14: [[vertex-degree|gradi]] e il lemma delle strette di mano (@thm:handshake), [[connected-graph|grafi connessi]] e [[eulerian-circuit|circuiti euleriani]], [[matching|accoppiamenti]] e il teorema di Hall, e i [[ramsey-number|numeri di Ramsey]] del problema della festa. Da questo volume ti servono l'[[proof-by-induction|induzione]] nello stile del Capitolo 1, il [[pigeonhole-principle|principio dei cassetti]] del Capitolo 5 e i conteggi del Capitolo 6.
