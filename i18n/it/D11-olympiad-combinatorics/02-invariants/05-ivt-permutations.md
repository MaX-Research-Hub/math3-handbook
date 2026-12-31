---
title: La parità di una permutazione
source: content/D11-olympiad-combinatorics/02-invariants/05-ivt-permutations.md
source_hash: "fb2d0d53"
translator: agent
reviewed_by: ""
---

Molti processi spostano oggetti tra posizioni: tessere in una scatola, carte in un mazzo, persone in una coda. Uno stato è allora una [[permutation|permutazione]], e una mossa cambia la permutazione. Questa sezione trova un invariante che funziona per tutti questi processi, la parità del numero di inversioni, e lo usa per risolvere il gioco del 15.

## Inversioni

Scrivi una permutazione di $1, 2, \dots, n$ come elenco $p_1 p_2 \dots p_n$ dei suoi valori. Un'inversione di $p$ è una coppia di posizioni $i < j$ con $p_i > p_j$: due elementi in ordine sbagliato. Indichiamo con $\operatorname{inv}(p)$ il numero di inversioni. L'identità $1 2 \dots n$ non ha inversioni, e l'elenco invertito $n \dots 2 1$ ha tutte $\binom{n}{2}$ coppie come inversioni.

Per esempio, $p = 3\,6\,1\,5\,2\,4$ ha le inversioni
$$ (3,1),\ (3,2),\ (6,1),\ (6,5),\ (6,2),\ (6,4),\ (5,2),\ (5,4) , $$
scritte qui come coppie di valori, quindi $\operatorname{inv}(p) = 8$. La @fig:ivt-inversions disegna $p$ con dei fili, e ogni inversione è un incrocio tra due fili. D2 studia le inversioni per il loro interesse. Qui ci serve solo la loro parità.

::: figure fig:ivt-inversions {fig=d11-ivt-inversions}
La permutazione $3\,6\,1\,5\,2\,4$ disegnata con dei fili. Un filo collega ogni numero della riga superiore alla sua posizione nella riga inferiore. Due fili si incrociano esattamente quando i loro numeri formano un'inversione, e gli incroci sono 8.
:::

## Uno scambio cambia la parità

Uno scambio, o trasposizione, scambia due elementi dell'elenco e lascia gli altri al loro posto. I due elementi non devono essere vicini.

::: theorem thm:ivt-swap-parity (Uno scambio cambia la parità delle inversioni)
Se $q$ si ottiene dalla permutazione $p$ scambiando due elementi, allora $\operatorname{inv}(q) - \operatorname{inv}(p)$ è dispari.
:::

::: proof
Gli elementi scambiati siano nelle posizioni $i < j$, con valori $a = p_i$ e $b = p_j$. Una coppia di posizioni che non contiene né $i$ né $j$ ha gli stessi due valori nello stesso ordine in $p$ e in $q$. Prendi una posizione $k < i$. In entrambi gli elenchi l'elemento $p_k$ precede sia $a$ sia $b$, quindi le due coppie $\{k, i\}$ e $\{k, j\}$ contengono insieme lo stesso numero di inversioni in $p$ e in $q$. Il caso $k > j$ è analogo. Quindi solo due tipi di coppie possono cambiare il conteggio.

La coppia $\{i, j\}$ stessa contiene $a, b$ in $p$ e $b, a$ in $q$. È un'inversione in esattamente uno dei due elenchi, quindi cambia il conteggio di $\pm 1$.

Prendi una posizione $k$ con $i < k < j$ e valore $c = p_k$. In $p$ le coppie $\{i, k\}$ e $\{k, j\}$ confrontano $a$ prima di $c$ e $c$ prima di $b$. In $q$ confrontano $b$ prima di $c$ e $c$ prima di $a$. Se $c$ è compreso tra $a$ e $b$, entrambe le coppie sono inversioni in un elenco e nessuna nell'altro, quindi il conteggio cambia di $\pm 2$. Se $c$ è minore di entrambi o maggiore di entrambi, esattamente una delle due coppie è un'inversione in ciascun elenco, e il conteggio non cambia.

La variazione totale è $\pm 1$ più una somma di termini in $\{-2, 0, 2\}$, quindi è dispari.
:::

::: lean thm:ivt-swap-parity
:::

La @fig:ivt-swap mostra il conteggio della dimostrazione per uno scambio.

::: figure fig:ivt-swap {fig=d11-ivt-swap}
Scambiare gli elementi 5 e 1 di $2\,5\,3\,6\,1\,4$ dà $2\,1\,3\,6\,5\,4$, e il numero di inversioni scende da 7 a 4. La coppia scambiata perde 1 inversione, l'elemento centrale 3 ne perde 2, e l'elemento centrale 6 non perde né guadagna.
:::

Ne seguono due fatti. Ogni permutazione si può riordinare fino all'identità con degli scambi, e ogni scambio cambia $\operatorname{inv}$ di un numero dispari. Quindi se $k$ scambi portano $p$ all'identità, allora $k \equiv \operatorname{inv}(p) \pmod 2$.

::: corollary cor:ivt-swap-count (Il numero di scambi ha parità fissa)
Se una permutazione $p$ è scritta come prodotto di $k$ scambi in un modo e di $l$ scambi in un altro, allora $k \equiv l \equiv \operatorname{inv}(p) \pmod 2$.
:::

Una permutazione è pari se $\operatorname{inv}(p)$ è pari, e dispari altrimenti. Il segno di una permutazione nell'algebra lineare, $+1$ per le pari e $-1$ per le dispari, si fonda su questo corollario. In termini della [[cycle-decomposition|scomposizione in cicli]], un ciclo di lunghezza $m$ è un prodotto di $m - 1$ scambi, quindi una permutazione di $n$ elementi con $c$ cicli, inclusi i punti fissi, è un prodotto di $n - c$ scambi.

## Il gioco del 15

Numera le caselle della scatola quattro per quattro da 1 a 16, riga per riga dall'angolo in alto a sinistra, e chiama «vuoto» la casella vuota. Leggi una posizione come un elenco di 16 elementi, le tessere nell'ordine delle caselle, con il vuoto come elemento 16. La posizione risolta è l'identità $1\,2 \dots 16$, con il vuoto nell'angolo in basso a destra.

Una mossa sposta una tessera nel vuoto. Nell'elenco, scambia l'elemento 16 con l'elemento di una casella adiacente. È un solo scambio, quindi per il @thm:ivt-swap-parity ogni mossa cambia la parità di $\operatorname{inv}$. Allo stesso tempo il vuoto si sposta di una casella in alto, in basso, a sinistra o a destra. Sia $d$ il numero di righe più il numero di colonne tra il vuoto e l'angolo in basso a destra. Ogni mossa cambia $d$ di esattamente 1, quindi cambia anche la parità di $d$.

::: theorem thm:ivt-fifteen (Il gioco del 15)
Per una posizione del gioco del 15, sia $\operatorname{inv}$ il numero di inversioni del suo elenco e $d$ la distanza del vuoto dall'angolo in basso a destra, come sopra. La parità di $\operatorname{inv} + d$ è un invariante. Una posizione con $\operatorname{inv} + d$ dispari non è risolvibile.
:::

::: proof
Una mossa cambia $\operatorname{inv}$ di un numero dispari e $d$ di $\pm 1$, quindi cambia $\operatorname{inv} + d$ di un numero pari. La posizione risolta ha $\operatorname{inv} = 0$ e $d = 0$. Per il criterio dell'invariante, la @prop:ivt-unreachable, una posizione con $\operatorname{inv} + d$ dispari non può raggiungerla.
:::

La posizione del 1880, a destra della @fig:ivt-opening, ha le tessere 14 e 15 scambiate e il vuoto nel suo angolo. Il suo elenco ha un'inversione, la coppia $(15, 14)$, e $d = 0$, quindi $\operatorname{inv} + d = 1$ è dispari. Nessuna sequenza di mosse la risolve.

Il teorema è la prima metà dell'articolo di W. W. Johnson e W. E. Story del 1879 [@johnson1879]. La seconda metà dimostra che ogni posizione con $\operatorname{inv} + d$ pari è risolvibile. Quindi l'invariante suddivide le $16!$ posizioni in due classi di uguale dimensione, e all'interno di ogni classe ogni posizione raggiunge ogni altra. La Sezione 6 dimostra un enunciato analogo per il gioco dell'8 con una ricerca al calcolatore, e l'@exr:ivt-fifteen-solvable chiede la dimostrazione per il gioco del 15.

::: check chk:ivt-permutations
1. Conta le inversioni di $2\,4\,1\,3$ e di $4\,3\,2\,1$.
2. Un gioco del 15 mostra le tessere nell'ordine 15, 14, $\dots$, 1, riga per riga, con il vuoto nell'angolo in basso a destra. È risolvibile?
3. Scrivi la permutazione $2\,3\,1$ come prodotto di scambi. Quanti scambi ti servono, e qual è la parità delle sue inversioni?
:::
