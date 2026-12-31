---
title: Ordine lessicografico
source: content/D11-olympiad-combinatorics/03-monovariants/04-mono-lex.md
source_hash: "a8f4d33c"
translator: agent
reviewed_by: ""
---

Alcuni processi si fermano per una ragione che nessun singolo numero riesce a catturare. Ecco un esempio. Un sacco contiene palline, e ogni pallina porta un'etichetta da 1 a 3. Una mossa consiste nel togliere una pallina dal sacco e inserirne un numero finito qualsiasi di nuove, ciascuna con un'etichetta minore di quella della pallina tolta. Una pallina con etichetta 1 può solo essere tolta, senza che nulla venga inserito. Il processo si ferma per forza?

Il numero di palline non è un monovariante, poiché una pallina con etichetta 3 può essere sostituita da un milione di palline con etichetta 2. Anche la somma delle etichette non funziona per lo stesso motivo. Eppure il processo si ferma. Conta le palline con etichetta 3. Nessuna mossa aumenta questo conteggio, e una mossa che toglie una pallina con etichetta 3 lo diminuisce. Finché il conteggio non cambia, le mosse tolgono palline con etichetta 2 e 1, e allora il numero di palline con etichetta 2 non cresce. Il monovariante giusto è la lista dei tre conteggi, letta dall'etichetta più grande in giù.

## Confronto tra liste

::: definition def:mono-lex (Ordine lessicografico)
Siano $a = (a_1, \dots, a_k)$ e $b = (b_1, \dots, b_k)$ liste di $k$ numeri naturali, con $a \ne b$. Sia $i$ la prima posizione in cui differiscono. Allora $a < b$ nell'ordine lessicografico se $a_i < b_i$.
:::

È l'ordine di un dizionario, per parole della stessa lunghezza: la prima lettera decide, e le lettere successive contano solo quando quelle precedenti coincidono. Così $(2, 9, 9) < (3, 0, 0)$ e $(3, 0, 5) < (3, 1, 0)$. Due liste qualsiasi e diverse sono confrontabili, e l'ordine è un [[total-order|ordine totale]] su $\mathbb{N}^k$.

Nel sacco, indica con $c_j$ il numero di palline con etichetta $j$, e prendi la lista $(c_3, c_2, c_1)$. Una mossa toglie una pallina con etichetta $j$, quindi $c_j$ cala di 1, e modifica solo i conteggi $c_i$ con $i < j$, che vengono dopo nella lista. La prima posizione in cui le liste differiscono è quella di $c_j$, e lì la nuova lista è minore. Così la lista cala strettamente nell'ordine lessicografico a ogni mossa.

Una lista di numeri naturali che cala non si comporta come un numero naturale che cala. Da $(1, 0)$ una mossa può portare a $(0, 1000)$, e da lì sono possibili altre 1000 mosse. Il secondo elemento può saltare in alto quanto si vuole quando il primo cala. La @fig:mono-lex disegna una catena così nella griglia delle coppie. Ogni catena calante si ferma comunque?

::: figure fig:mono-lex {fig=d11-mono-lex}
Una catena calante di coppie nell'ordine lessicografico: $(3, 2)$, $(3, 0)$, $(2, 7)$, $(2, 1)$, $(1, 8)$, $(1, 3)$, $(0, 5)$, $(0, 0)$. All'interno di una colonna la catena scende. Quando passa alla colonna successiva a sinistra, può saltare a qualsiasi altezza.
:::

## Nessuna catena calante infinita

::: theorem thm:mono-lex-wellfounded (L'ordine lessicografico non ha catene calanti infinite)
Per ogni $k \ge 1$, non esiste una successione infinita $t_1 > t_2 > t_3 > \cdots$ di liste in $\mathbb{N}^k$ nell'ordine lessicografico.
:::

::: proof
Usiamo l'[[proof-by-induction|induzione]] su $k$. Per $k = 1$ le liste sono numeri naturali, e l'enunciato è il @thm:mono-stops, grazie al [[well-ordering-principle|principio del buon ordinamento]].

Sia $k \ge 1$, supponi l'enunciato valido per liste di lunghezza $k$, e supponi che $t_1 > t_2 > \cdots$ sia una successione infinita calante in $\mathbb{N}^{k+1}$. Indica con $a_n$ il primo elemento di $t_n$. Se $a_{n+1} > a_n$ per qualche $n$, allora $t_{n+1} > t_n$, poiché è il primo elemento a decidere. Quindi $a_1 \ge a_2 \ge a_3 \ge \cdots$. Una successione di numeri naturali che non cresce può calare solo un numero finito di volte, ogni volta di almeno 1, quindi da un certo indice $N$ in poi tutti gli $a_n$ sono uguali.

Da $N$ in poi, le liste $t_N > t_{N+1} > \cdots$ concordano nel primo elemento. Due liste così si confrontano come le loro ultime $k$ voci. Quindi le ultime $k$ voci formano una successione infinita calante in $\mathbb{N}^k$. Ciò contraddice l'enunciato per $k$, e così l'enunciato vale per $k + 1$.
:::

::: lean thm:mono-lex-wellfounded
:::

Grazie a questo teorema, la prima metà della dimostrazione del @thm:mono-stops funziona per le liste. Se una mossa abbassa sempre una lista di numeri naturali nell'ordine lessicografico, ogni successione di mosse si ferma. Il sacco si svuota, indipendentemente dalle mosse.

La seconda metà del @thm:mono-stops, la stima sul numero di mosse, non si estende. Dal sacco con una sola pallina di etichetta 2, la prima mossa decide la lunghezza della sequenza: inserisci $m$ palline di etichetta 1, e la successione ha $m + 1$ mosse. Ogni sequenza si ferma, ma non esiste una stima della lunghezza valida per tutte le sequenze che partono da questa configurazione iniziale.

## Due avvertenze

Il teorema richiede liste di lunghezza fissa $k$. In un dizionario, parole di lunghezze diverse sono confrontate anch'esse lettera per lettera, e una parola viene prima di ogni parola più lunga che comincia con lei. In quell'ordine le parole
$$ \mathrm{b} , \ \mathrm{ab} , \ \mathrm{aab} , \ \mathrm{aaab} , \ \dots $$
calano all'infinito: ogni parola viene prima di quella scritta alla sua sinistra. Per esempio, aab viene prima di ab, poiché le due parole differiscono per la prima volta nella seconda lettera, dove aab ha una a e ab ha una b. Per usare parole di lunghezza qualsiasi come monovariante, confrontale prima per lunghezza, e usa l'ordine lessicografico solo per parole della stessa lunghezza.

Il teorema richiede inoltre numeri naturali, o qualsiasi insieme senza catene calanti infinite, in ogni posizione. Per liste di interi l'enunciato non vale già per $k = 1$.

## Liste in altri problemi

Una lista è il monovariante giusto quando una mossa fa progressi in una parte dello stato e può peggiorare le parti meno importanti. Leggi le parti in ordine di importanza, e verifica che ogni mossa abbassi la prima parte che modifica. Due liste comuni sono i conteggi degli oggetti di ogni tipo, dal tipo più grande in giù, come nel sacco, e uno stato scritto come una parola, confrontata lettera per lettera. L'@exr:mono-lex-words usa parole.

::: check chk:mono-lex
1. Metti in ordine lessicografico le liste $(1, 5, 2)$, $(1, 4, 9)$, $(0, 9, 9)$ e $(1, 5, 0)$.
2. Parti con una pallina di etichetta 3 nel sacco. Dai una successione del processo con esattamente 5 mosse e una con più di 100 mosse.
3. Una mossa su una coppia di numeri naturali $(a, b)$ o abbassa $b$ di 1, o abbassa $a$ di 1 e sostituisce $b$ con un numero naturale qualsiasi. Dimostra che ogni sequenza si ferma. Esiste una stima del numero di mosse partendo da $(1, 0)$?
:::
