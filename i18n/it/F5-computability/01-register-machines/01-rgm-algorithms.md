---
title: Gli algoritmi prima delle macchine
source: content/F5-computability/01-register-machines/01-rgm-algorithms.md
source_hash: "bd567b8b"
translator: agent
reviewed_by: ""
---

Le persone calcolavano secondo regole fisse da millenni, prima che qualcuno definisse che cosa sia una regola di calcolo. Questa sezione esamina tre di tali regole, la questione del 1928 che rese necessaria una definizione e ciò che la definizione deve dare.

## Tre vecchi algoritmi

Il Libro VII degli *Elementi* di Euclide trova il massimo comun divisore di due numeri mediante un elenco fisso di istruzioni [@heath1908, Volume 2, Libro VII, Proposizione 2]. Nella forma con i resti suona così.

::: example ex:rgm-euclid
Per trovare $\gcd(a, b)$ con $a$ e $b$ numeri naturali:

1. se $b = 0$, la risposta è $a$; fermati;
2. sostituisci $(a, b)$ con $(b, r)$, dove $r$ è il resto della divisione di $a$ per $b$, e torna al passo 1.

Con $84$ e $36$ le coppie sono $(84, 36)$, $(36, 12)$ e $(12, 0)$, quindi $\gcd(84, 36) = 12$. L'esecuzione termina per ogni ingresso, poiché il secondo numero diminuisce a ogni esecuzione del passo 2 e una successione decrescente di numeri naturali è finita.
:::

La moltiplicazione in colonna insegnata a scuola è un secondo esempio. Moltiplica due numeri scritti in base dieci mediante una tavola dei prodotti delle cifre, una regola per i riporti e una regola per sommare le righe. Il crivello di Eratostene è il terzo. Per elencare i primi fino a $N$, scrivi $2, 3, \dots, N$ e per ogni numero non cancellato cancella i suoi multipli oltre esso stesso. I numeri che restano sono i primi.

Le tre regole hanno una forma comune. Ognuna è un testo finito. Ognuna opera su oggetti finiti, numeri o elenchi di cifre, in passi discreti. Ogni passo è determinato dal testo e dagli oggetti a portata di mano, senza scelta né caso. Chi segue il testo non ha bisogno di alcuna intuizione sul problema, solo di cura. Ogni esecuzione o si ferma con una risposta o prosegue, e il testo non fissa in anticipo alcun limite sul numero di passi né sulla dimensione degli oggetti.

Un **algoritmo** è un elenco finito di istruzioni di questo tipo. Esso opera su dati finiti in passi discreti, ogni passo è determinato dalle istruzioni e dai dati correnti, e un'esecuzione che si ferma dà una risposta. Questa è una descrizione, non ancora una definizione. Non indica istruzioni particolari e non dice che cosa significhi «determinato da».

## Il problema della decisione

Nel 1928 Hilbert e Ackermann chiesero un algoritmo di nuova portata [@hilbert1928]. Il loro *Entscheidungsproblem*, il problema della decisione, chiede un algoritmo che prenda in ingresso una qualsiasi formula della logica del primo ordine e stabilisca in un numero finito di passi se essa sia valida. Lo chiamarono il problema principale della logica matematica. Per la logica proposizionale un tale algoritmo esiste: la tavola di verità (@alg:plf-truth-table) esamina le $2^n$ assegnazioni delle $n$ variabili di una formula e la valuta in ciascuna di esse.

Il teorema di completezza di Gödel, da F2, dà metà di quanto richiesto: se una formula è valida, una ricerca attraverso tutte le deduzioni ne trova una in un numero finito di passi. Se la formula non è valida, la ricerca non finisce mai. Un algoritmo deve rispondere in entrambi i casi.

Church e Turing dimostrarono nel 1936 che il problema della decisione non ha soluzione [@church1936; @turing1937]. F2 enuncia il risultato come il @cor:inc-church e lo dimostra a partire dal teorema d'incompletezza, con la parola «decidibile» presa in senso informale. Questo volume rende esatto il senso.

## Perché serve una definizione

Per mostrare che un problema ha un algoritmo, basta scriverne uno e verificare che funziona; nessuno ha bisogno di una definizione generale per questo. Per mostrare che un problema non ha algoritmo, bisogna dimostrare un enunciato su tutti gli algoritmi, e ciò richiede una definizione della classe di tutti gli algoritmi. Una definizione deve soddisfare due esigenze che tirano in direzioni opposte:

1. Deve essere abbastanza ristretta da permettere di dimostrare teoremi: i suoi oggetti dovrebbero essere semplici e pochi per tipo, così che si possa ragionare su tutti loro contemporaneamente.
2. Deve essere abbastanza ampia da catturare ogni algoritmo, compresi quelli che nessuno ha ancora scritto. Altrimenti una dimostrazione che nessun oggetto della definizione risolve un problema non dice nulla sugli algoritmi in generale.

Questo capitolo soddisfa la prima esigenza con una macchina i cui programmi hanno tre tipi di istruzioni. La seconda esigenza non è dimostrabile, poiché «ogni algoritmo» non è una classe matematica. I Capitoli 2-5 forniscono evidenza a suo favore: quattro modelli di calcolo, definiti in quattro modi diversi, calcolano esattamente le stesse funzioni. Questo è il contenuto della tesi di Church-Turing del Capitolo 4.

Due caratteristiche della descrizione di un algoritmo conteranno subito. Non c'è alcun limite fissato in anticipo sul tempo o sulla memoria, quindi un'esecuzione può procedere all'infinito, e una definizione deve ammetterlo. Un'esecuzione che procede all'infinito non dà alcuna risposta, quindi le funzioni calcolate dagli algoritmi sono funzioni parziali, definite dove l'esecuzione si ferma.

::: check chk:rgm-algorithms
1. Esegui l'algoritmo dell'@ex:rgm-euclid su $105$ e $45$, ed elenca le coppie.
2. Quale caratteristica della descrizione di un algoritmo non vale per la regola «per decidere se una formula è valida, esamina tutte le sue interpretazioni»?
3. Perché una ricerca attraverso tutte le deduzioni non decide la validità nella logica del primo ordine?
:::
