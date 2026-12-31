---
title: Giochi, furto della strategia e teorema di Sprague-Grundy
source: content/D11-olympiad-combinatorics/12-games/index.md
source_hash: "47e62c3e"
translator: agent
reviewed_by: ""
---

Un mucchio contiene 4 sassi. Due giocatori si alternano e con ogni mossa si prendono uno o due sassi. Il giocatore che prende l'ultimo sasso vince. Chi vince e come? La @fig:cgt-opening risponde a questa domanda in due modi. Nel primo riquadro l'albero di tutte le partite da 4 è etichettato dalle foglie verso l'alto. Un mucchio di 0 è perso per il giocatore che deve muovere, e un mucchio è vinto quando qualche mossa porta a un mucchio perso. Nel secondo le stesse etichette sono disposte su una fila di mucchi, e i mucchi persi sono 0, 3 e 6. Il primo giocatore vince da 4 prendendo un sasso e lasciando 3.

::: figure fig:cgt-opening {fig=d11-cgt-opening}
Primo riquadro: l'albero di tutte le partite da un mucchio di 4 quando una mossa prende uno o due sassi. Ogni nodo è un mucchio e i suoi figli sono i mucchi dopo una mossa. Una foglia 0 è segnata P, un nodo con un figlio segnato P è segnato N, e un nodo i cui figli sono tutti segnati N è segnato P. Secondo riquadro: i mucchi da 0 a 7 con una freccia per ogni mossa. I mucchi segnati P sono i multipli di 3.
:::

Alle Olimpiadi ci sono spesso giochi di questo tipo. Due giocatori muovono a turno, entrambi vedono tutto e non c'è caso. In un gioco così uno dei giocatori può sempre imporre il risultato. Le domande sono: quale giocatore e con quale strategia. A volte troviamo la strategia, a volte dimostriamo soltanto che esiste.

La Sezione 1 definisce le posizioni di un gioco e le etichetta come vinte e perse per il giocatore che deve muovere. La Sezione 2 vince i giochi per simmetria: il secondo giocatore copia le mosse del primo, oppure risponde a ogni mossa con quella accoppiata. La Sezione 3 dimostra che il primo giocatore vince alcuni giochi, Chomp e Hex tra questi, senza dire quale sia la mossa vincente. La Sezione 4 risolve Nim, il gioco dei mucchi, scrivendo i mucchi in binario. La Sezione 5 dimostra il teorema di Sprague-Grundy, che trasforma ogni gioco di una classe ampia in un mucchio di Nim e risolve le somme di questi giochi. La Sezione 6 calcola questi mucchi per alcuni giochi noti e trova il rapporto aureo nel gioco di Wythoff.

## Obiettivi

Dopo questo capitolo saprai:

- etichettare le posizioni di un gioco finito come posizioni P e posizioni N, e trovare una mossa vincente da una posizione N;
- vincere un gioco per simmetria o per accoppiamento delle mosse, e verificare che la mossa di risposta sia sempre legale;
- dimostrare con il furto della strategia che il primo giocatore vince a Chomp e Hex, o che non perde in giochi come il tris;
- risolvere Nim con la nim-somma, e trovare una mossa vincente dalle cifre binarie dei mucchi;
- calcolare i valori di Grundy con la regola del mex, e risolvere una somma di giochi con il teorema di Sprague-Grundy;
- trovare il periodo di un gioco di sottrazione, e usare i valori di Kayles e le posizioni P del gioco di Wythoff.

## Prerequisiti

Ti servono l'[[proof-by-induction|induzione]] e l'[[strong-induction|induzione forte]], la [[proof-by-contradiction|dimostrazione per assurdo]], il [[well-ordering-principle|principio del buon ordinamento]] e la [[base-representation|forma binaria]] di un numero naturale. Dal Capitolo 2 ti serve il [[state-graph|grafo degli stati]] della @def:ivt-state-graph. La Sezione 2 usa la formula di Eulero per i grafi piani (@thm:euler-formula), e la Sezione 6 usa il [[golden-ratio|rapporto aureo]] $\phi$ della @def:golden-ratio.
