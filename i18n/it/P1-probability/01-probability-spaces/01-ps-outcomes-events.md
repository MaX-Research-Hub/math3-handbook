---
title: Esperimenti, esiti ed eventi
source: content/P1-probability/01-probability-spaces/01-ps-outcomes-events.md
source_hash: "cdd90e73"
translator: agent
reviewed_by: ""
---

Un esperimento casuale è un'azione di cui non possiamo prevedere il risultato: un lancio di dadi, un lancio di una moneta, un'estrazione da un mazzo di carte, il tempo di attesa di un autobus. Prima di poter parlare di probabilità, dobbiamo dire quali sono i risultati possibili. Considera il dado rosso e il dado blu dell'introduzione. Un risultato è una coppia $(i, j)$, dove $i$ è il numero sul dado rosso e $j$ il numero sul dado blu. Ci sono 36 coppie di questo tipo, e la @fig:ps-sample-space le mostra come una griglia.

::: definition def:ps-sample-space (Spazio campionario)
Lo **spazio campionario** di un esperimento casuale è l'insieme $\Omega$ di tutti i suoi risultati possibili. Un elemento $\omega$ di $\Omega$ è un **esito**.
:::

::: lean def:ps-sample-space
:::

Per i due dadi, $\Omega = \{1, \ldots, 6\} \times \{1, \ldots, 6\}$, il [[cartesian-product|prodotto cartesiano]] di due copie di $\{1, \ldots, 6\}$. Ogni esecuzione dell'esperimento produce esattamente un esito. Due esiti diversi non possono verificarsi insieme nella stessa esecuzione.

::: example ex:ps-sample-spaces (Spazi campionari)
1. Un lancio di moneta: $\Omega = \{H, T\}$, con $H$ per testa e $T$ per croce (dall'inglese *head* e *tail*).
2. Tre lanci di moneta: $\Omega = \{H, T\}^3$, l'insieme delle 8 parole di lunghezza 3 nelle lettere $H$ e $T$, come ad esempio $HTT$.
3. Lanciare una moneta fino alla prima testa: $\Omega = \{1, 2, 3, \ldots\}$, dove l'esito $n$ significa che la prima testa esce al lancio $n$.
4. Il tempo di attesa di un autobus, in minuti: $\Omega = [0, \infty)$.
:::

La scelta di $\Omega$ fa parte del modello, e un esperimento può avere più modelli. Per i due dadi potremmo registrare solo la somma, con $\Omega' = \{2, 3, \ldots, 12\}$. Questo insieme è più piccolo, ma i suoi esiti non sono equiprobabili: la somma 2 viene da una sola coppia, la somma 7 da sei coppie. Un buono spazio campionario registra abbastanza dettagli per rispondere alle domande che ci poniamo, e spesso è più semplice quando gli esiti sono equiprobabili.

Un controesempio: per un solo dado, l'insieme $\{1, 2, 3, 4, 5, 6, \text{pari}\}$ non è uno spazio campionario. Un lancio che mostra 4 darebbe contemporaneamente due risultati dell'elenco, 4 e «pari». Gli esiti di uno spazio campionario devono escludersi a vicenda.

## Gli eventi come insiemi

Una domanda sull'esperimento è un enunciato che è vero per alcuni esiti e falso per gli altri. «La somma è 7» è vero per $(1, 6)$ e falso per $(2, 2)$. Quindi un enunciato individua l'insieme degli esiti per cui è vero:
$$ A = \{(1, 6), (2, 5), (3, 4), (4, 3), (5, 2), (6, 1)\} . $$
Chiamiamo un insieme di questo tipo un evento, e diciamo che l'evento $A$ si verifica quando l'esito dell'esperimento appartiene ad $A$. La @sec:ps-axioms rende precisa questa nozione. Nella griglia della @fig:ps-sample-space l'evento $A$ è la diagonale tratteggiata, e l'evento $B$ «il dado rosso mostra 6» è la colonna incorniciata.

Le parole della logica diventano operazioni sugli insiemi, come nel corso sulle dimostrazioni. La tabella le elenca.

| In parole | Come insiemi |
| --- | --- |
| si verifica $A$ o $B$ | l'[[union|unione]] $A \cup B$ |
| si verificano $A$ e $B$ | l'[[intersection|intersezione]] $A \cap B$ |
| $A$ non si verifica | il [[complement|complementare]] $A^c = \Omega \setminus A$ |
| $A$ e $B$ non possono verificarsi insieme | $A \cap B = \varnothing$, gli eventi sono [[disjoint|disgiunti]] |
| quando si verifica $A$, si verifica $B$ | $A \subseteq B$ |
| si verifica qualche esito | $\Omega$, l'evento certo |
| non si verifica nessun esito | $\varnothing$, l'evento impossibile |

Per i due dadi, $A \cap B = \{(6, 1)\}$: la somma è 7 e il dado rosso mostra 6 solo per la coppia $(6, 1)$. L'evento $A^c$ «la somma non è 7» ha $36 - 6 = 30$ esiti. L'evento $A \cup B$ ha $6 + 6 - 1 = 11$ esiti, perché la coppia $(6, 1)$ sta in tutti e due gli insiemi.

## Il modello finito

Nel corso di matematica discreta uno spazio di probabilità finito è un insieme finito $\Omega$ con un peso $p(\omega) \ge 0$ per ogni esito, tale che la somma dei pesi sia 1. La probabilità di un insieme $A \subseteq \Omega$ è
$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) . $$
Quando tutti gli $n$ esiti hanno lo stesso peso $\frac1n$, si ha $\mathbb{P}(A) = |A| / n$, il numero degli esiti favorevoli diviso il numero di tutti gli esiti. Per i due dadi, $\mathbb{P}(A) = \frac{6}{36} = \frac16$, $\mathbb{P}(B) = \frac16$ e $\mathbb{P}(A \cap B) = \frac{1}{36}$.

Nel modello finito ogni sottoinsieme di $\Omega$ è un evento e ha una probabilità. Valgono due regole. La prima è $\mathbb{P}(\Omega) = 1$. La seconda: se $A$ e $B$ sono disgiunti, allora $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$, perché la somma su $A \cup B$ si spezza nella somma su $A$ e nella somma su $B$. La sezione successiva mostra che queste due regole non bastano quando $\Omega$ è infinito.

::: example ex:ps-dice-worked (Eventi con due dadi)
Sia $C$ l'evento «il più grande dei due numeri è al più 3». Allora $C = \{1, 2, 3\} \times \{1, 2, 3\}$ ha 9 esiti, e $\mathbb{P}(C) = \frac{9}{36} = \frac14$. L'evento «il numero più grande è esattamente 3» è $C \setminus D$ con $D = \{1, 2\} \times \{1, 2\}$. Poiché $D \subseteq C$, ha $9 - 4 = 5$ esiti e probabilità $\frac{5}{36}$.
:::

::: pitfall pit:ps-outcome-vs-event (Un esito non è un evento)
L'esito $(6, 1)$ è un elemento di $\Omega$. L'evento «il risultato è $(6, 1)$» è l'insieme $\{(6, 1)\}$ con un solo elemento. Assegniamo le probabilità agli eventi, quindi scriviamo $\mathbb{P}(\{(6, 1)\})$, non $\mathbb{P}((6, 1))$. La differenza sembra piccola, ma su un $\Omega$ infinito è importante: lì, gli insiemi con un solo elemento non sono sempre i mattoni giusti.
:::

::: check chk:ps-outcomes-events
1. Indica uno spazio campionario per l'esperimento «estrai due carte da un mazzo di 52, una dopo l'altra, senza rimettere la prima nel mazzo». Quanti esiti ha?
2. Per due dadi, scrivi l'evento «i due numeri differiscono di almeno 4» come insieme, e calcola la sua probabilità.
3. Siano $A$, $B$ e $C$ eventi. Scrivi «si verifica esattamente uno tra $A$ e $B$» e «si verificano almeno due tra $A$, $B$, $C$» con unioni, intersezioni e complementari.
:::
