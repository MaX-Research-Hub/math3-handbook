---
title: Che cosa non cambia
source: content/D11-olympiad-combinatorics/02-invariants/01-ivt-what-stays.md
source_hash: "d132415c"
translator: agent
reviewed_by: ""
---

Scrivi su una lavagna i numeri $1, 2, \dots, 10$. Una mossa cancella due numeri, diciamo $a$ e $b$, e scrive al loro posto $\lvert a - b \rvert$. Ogni mossa lascia un numero in meno, così dopo nove mosse resta un solo numero. Quel numero può essere 8?

Prima di leggere oltre, prova qualche partita, come nella @fig:ivt-board. L'ultimo numero cambia da partita a partita, e non sappiamo ancora quali valori sono possibili. Ma una cosa non cambia. La somma sulla lavagna diminuisce a ogni mossa, e diminuisce di un numero pari: la mossa toglie $a + b$ e aggiunge $\lvert a - b \rvert$, e
$$ a + b - \lvert a - b \rvert = 2 \min(a, b) . $$
Quindi la parità della somma non cambia mai. All'inizio la somma è $1 + 2 + \dots + 10 = 55$, che è dispari. Alla fine la somma è l'ultimo numero, quindi l'ultimo numero è dispari, e non può essere 8.

::: figure fig:ivt-board {fig=d11-ivt-board}
Una partita con i numeri da 1 a 10. Ogni riga è la lavagna dopo una mossa in più, e i due numeri ombreggiati vengono cancellati dalla mossa successiva. La somma scende da 55 a 35, e resta dispari.
:::

Il ragionamento non ha seguito nessuna partita in particolare. Ha trovato una quantità che nessuna mossa cambia, e ha confrontato il suo valore all'inizio con il valore nell'obiettivo. Questo capitolo riguarda quantità di questo tipo.

## Stati, mosse e grafo degli stati

Un rompicapo o un gioco a un giocatore ha posizioni e regole per passare da una posizione all'altra. Lo descriviamo in modo uniforme.

::: definition def:ivt-state-graph (Grafo degli stati)
Un processo è un insieme $S$ di stati insieme a un insieme di mosse: ogni mossa porta uno stato $s$ a uno stato $t$. Il **grafo degli stati** del processo è il grafo orientato con insieme dei vertici $S$ e un arco da $s$ a $t$ per ogni mossa da $s$ a $t$. Uno stato $t$ è raggiungibile da $s$ se una successione finita di mosse, eventualmente vuota, porta $s$ a $t$, cioè se il grafo degli stati ha una [[walk|passeggiata]] orientata da $s$ a $t$.
:::

Nel gioco della lavagna gli stati sono gli elenchi di numeri che possono stare sulla lavagna, in qualsiasi ordine, e una mossa è una cancellazione. Nel gioco del 15 gli stati sono le disposizioni delle tessere e della casella vuota.

Spesso ogni mossa può essere annullata da un'altra mossa. Nel gioco del 15 si fa scorrere la tessera all'indietro. Allora ogni arco del grafo degli stati ha un arco inverso, e possiamo leggere il grafo come un grafo non orientato. Gli stati raggiungibili da $s$ sono allora la [[connected-component|componente connessa]] di $s$, ed essere raggiungibili è una [[equivalence-relation|relazione di equivalenza]]. Il gioco della lavagna non può essere annullato, poiché ogni mossa accorcia la lavagna.

::: definition def:ivt-invariant (Invariante di un processo)
Una funzione $f$ sull'insieme degli stati di un processo è un **invariante del processo** se $f(t) = f(s)$ per ogni mossa da uno stato $s$ a uno stato $t$.
:::

I valori di $f$ possono essere numeri, resti, coppie di resti o qualsiasi altra cosa. La definizione chiede una sola cosa: nessuna singola mossa cambia $f$.

::: proposition prop:ivt-unreachable (Il test dell'invariante)
Sia $f$ un invariante di un processo. Se $t$ è raggiungibile da $s$, allora $f(t) = f(s)$. Quindi se $f(t) \ne f(s)$, allora $t$ non è raggiungibile da $s$.
:::

::: proof
Sia $s = s_0, s_1, \dots, s_k = t$ la successione degli stati lungo una successione di mosse da $s$ a $t$. Mostriamo che $f(s_i) = f(s)$ per [[proof-by-induction|induzione]] su $i$. Per $i = 0$ è vero poiché $s_0 = s$. Se $f(s_i) = f(s)$, allora $f(s_{i+1}) = f(s_i) = f(s)$, poiché una mossa porta $s_i$ a $s_{i+1}$. Per $i = k$ otteniamo $f(t) = f(s)$.
:::

::: lean prop:ivt-unreachable
:::

È la stessa dimostrazione del fatto che un [[loop-invariant|invariante del ciclo]] vale quando il ciclo termina, come nel Capitolo 16 di D1: pensa a un programma il cui ciclo esegue una mossa per ogni passaggio.

Per un processo piccolo possiamo disegnare l'intero grafo degli stati. Metti tre monete su un tavolo; una mossa ne gira due qualsiasi. Gli otto stati sono le stringhe di H (testa) e T (croce), e la @fig:ivt-state-graph mostra il grafo. Una mossa cambia il numero di teste di $-2$, $0$ o $+2$, quindi la parità del numero di teste è un invariante. Divide gli stati in due gruppi di quattro, e la figura mostra che all'interno di ogni gruppo ogni stato può raggiungere ogni altro.

::: figure fig:ivt-state-graph {fig=d11-ivt-state-graph}
Il grafo degli stati di tre monete quando una mossa ne gira due. Ogni stato ha tre vicini. Il grafo si divide in due componenti, gli stati con un numero pari di teste (nel primo gruppo) e quelli con un numero dispari (nel secondo).
:::

## Come cercare un invariante

Non esiste una regola che produca un invariante, ma si sa dove cercare. Scrivi in simboli che cosa fa una mossa allo stato, e chiediti che cosa non cambia. I candidati di questo capitolo sono i seguenti.

- Una somma o un conteggio, modulo 2: Sezione 2.
- Una somma, un conteggio o una somma pesata, modulo un $n$ opportuno: Sezione 3.
- Una somma di quadrati, un prodotto o un'altra espressione simmetrica nei numeri dello stato: Sezione 4.
- La parità di una permutazione: Sezione 5.

Spesso il primo candidato non funziona, e il modo in cui non funziona indica il successivo. Sulla lavagna, la somma stessa cambia, ma solo di quantità pari, e questo ha portato alla somma modulo 2.

Un invariante può solo dimostrare che qualcosa non può accadere. Non dimostra mai che qualcosa può accadere: due stati con lo stesso valore possono comunque trovarsi in componenti diverse. La Sezione 6 torna su questo punto.

::: check chk:ivt-what-stays
1. Sulla lavagna $1, 2, \dots, 10$, supponi che una mossa cancelli $a$ e $b$ e scriva al loro posto $a + b$. Qual è l'ultimo numero, e perché?
2. Disegna il grafo degli stati di due monete quando una mossa ne gira una. Poi disegnalo quando una mossa gira entrambe le monete. Quante componenti ha ciascun grafo?
3. Torna alle mosse $a, b \mapsto \lvert a - b \rvert$. Dimostra che il numero massimo sulla lavagna non cresce mai. Che che cosa dice questo sull'ultimo numero?
:::
