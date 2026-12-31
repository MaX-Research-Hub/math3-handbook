---
title: Esercizi
source: content/D11-olympiad-combinatorics/06-counting-twice/exercises.md
source_hash: "a091ad1c"
translator: agent
reviewed_by: ""
---

::: exercise exr:dbc-table {level=1}
Una tabella di 0 e 1 ha 12 righe e 9 colonne. Ogni riga contiene tre 1, e per ogni coppia di colonne esiste esattamente una riga con un 1 in entrambe. (a) Dimostra che ogni colonna contiene quattro 1. (b) Scrivi una tabella così, con le 12 righe dell'@ex:dbc-grid come sue righe.
:::

::: exercise exr:dbc-sum-sizes {level=1}
(a) Conta le coppie $(A, i)$ con $A \subseteq \{1, \dots, n\}$ e $i \in A$ in due modi, e dimostra che $\sum_{A} \lvert A \rvert = n \, 2^{n-1}$, dove la somma è estesa a tutti i sottoinsiemi $A$. (b) Allo stesso modo, dimostra che $\sum_{A} \binom{\lvert A \rvert}{2} = \binom{n}{2} 2^{n-2}$ per $n \ge 2$. Verifica entrambi per $n = 3$.
:::

::: exercise exr:dbc-k33 {level=1}
(a) Verifica l'@eq:dbc-cherries per il grafo bipartito completo $K_{3,3}$: conta le sue ciliegie per centri e per estremi. (b) Nel grafo di Petersen della @fig:dbc-no-c4, dimostra che due vertici non adiacenti hanno esattamente un vicino comune. Usa il conteggio della figura: 30 ciliegie, 30 coppie non adiacenti, e al più una ciliegia per ogni coppia.
:::

::: exercise exr:dbc-triangles {level=1}
(a) Sia $T$ il numero di triangoli di un grafo. Dimostra che $3T$ è la somma, sugli archi $uv$, del numero di vicini comuni di $u$ e $v$. (b) Calcola entrambi i membri per il grafo completo $K_4$ e per il grafo della @fig:dbc-cherries.
:::

::: exercise exr:dbc-judges-small {level=1}
Tre giudici valutano quattro concorrenti, come nella @prop:dbc-judges. (a) Dimostra che due giudici qualsiasi sono d'accordo su almeno due concorrenti. (b) Trova una tabella in cui due giudici non siano mai d'accordo su più di due concorrenti.
:::

::: exercise exr:dbc-chains-between {level=1}
(a) Quante catene massimali di sottoinsiemi di $\{1, \dots, 5\}$ passano sia per $\{1\}$ che per $\{1, 2, 3\}$? (b) Sia $A \subseteq B \subseteq \{1, \dots, n\}$. Dimostra che le catene massimali che passano sia per $A$ che per $B$ sono $\lvert A \rvert! \, (\lvert B \rvert - \lvert A \rvert)! \, (n - \lvert B \rvert)!$.
:::

::: exercise exr:dbc-cycles-four {level=1}
Verifica l'@ex:dbc-cycles per $n = 4$. Ordina le 24 permutazioni di $\{1, 2, 3, 4\}$ secondo il numero dei loro cicli, e dimostra che i cicli sono in tutto $24 \bigl( 1 + \frac12 + \frac13 + \frac14 \bigr) = 50$.
:::

::: exercise exr:dbc-second-moment {level=2}
Sia $n \ge 2$. (a) Conta le terne $(\sigma, i, j)$, dove $i \ne j$ sono entrambi punti fissi della permutazione $\sigma$, in due modi, e dimostra che $\sum_k k (k - 1) \, p_n(k) = n!$. (b) Deduci che $\sum_k k^2 \, p_n(k) = 2 \cdot n!$, e che la varianza del numero $X$ di punti fissi di una permutazione casuale è $\mathbb{E}[X^2] - \mathbb{E}[X]^2 = 1$.
:::

::: exercise exr:dbc-steiner {level=2}
Supponi che $n$ persone formino comitati di tre persone ciascuno, in modo che due persone qualsiasi stiano insieme in esattamente un comitato. Usa la @prop:dbc-design per dimostrare che $n$ lascia resto 1 o 3 quando diviso per 6. Quali esempi di questo capitolo hanno $n = 7$ e $n = 9$?
:::

::: exercise exr:dbc-inversions {level=2}
Un'inversione di una permutazione $\sigma$ di $\{1, \dots, n\}$ è una coppia $i < j$ con $\sigma(i) > \sigma(j)$, come nella @sec:ivt-permutations. Dimostra che il numero medio di inversioni su tutte le $n!$ permutazioni è $n(n - 1)/4$. (Accoppia ogni permutazione con quella che elenca gli stessi valori in ordine opposto.)
:::

::: exercise exr:dbc-mantel-sharp {level=2}
(a) Per $n$ dispari, dimostra che un grafo su $n$ vertici senza triangoli ha al più $(n^2 - 1)/4$ archi. (b) Trova, per ogni $n$, un grafo senza triangoli con $\lfloor n^2/4 \rfloor$ archi. (c) Dimostra che per $n$ pari, se nell'@ex:dbc-mantel vale l'uguaglianza, tutti i gradi sono $n/2$.
:::

::: exercise exr:dbc-ekr-star {level=2}
(a) Dimostra che la stella di 1 nel @thm:dbc-ekr è una famiglia intersecante con $\binom{n-1}{k-1}$ insiemi. (b) Per $k < n < 2k$, dimostra che la famiglia di tutti i $k$-insiemi è intersecante, e che è più grande della stella. (c) Per $n = 2k$, trova una famiglia intersecante di cardinalità $\binom{n-1}{k-1}$ che non sia una stella. (Accoppia ogni $k$-insieme con il suo complementare.)
:::

::: exercise exr:dbc-intersecting-all {level=2}
Una famiglia di sottoinsiemi di $\{1, \dots, n\}$ è intersecante. Dimostra che ha al più $2^{n-1}$ insiemi, e trova una famiglia intersecante con esattamente $2^{n-1}$ insiemi.
:::

::: exercise exr:dbc-tournament {level=2}
Un torneo su $n$ giocatori è un grafo completo con un verso su ogni arco: in ogni coppia, un giocatore batte l'altro. Sia $s_v$ il numero di giocatori che $v$ batte. Una terna di giocatori è ciclica se ciascuno di essi batte esattamente uno degli altri due. Dimostra che il numero di terne cicliche è
$$ \binom{n}{3} - \sum_{v} \binom{s_v}{2} . $$
(Una terna che non è ciclica ha esattamente un giocatore che batte gli altri due.)
:::

::: exercise exr:dbc-random-judges {level=2 compute=true}
Prendi 10 000 tabelle casuali con $b = 5$ giudici e $a = 20$ concorrenti, dove ogni valutazione è «idoneo» o «non idoneo» con probabilità $\frac12$. Calcola $k$ per ogni tabella, con la funzione `Agreement` di examples/D11/doublecount o con un programma tuo. Annota il valore minimo e medio di $k$, e confrontali con la stima $k \ge 8$ della @prop:dbc-judges. Poi costruisci una tabella con $a = 20$ e $k = 8$ a partire dalle colonne con esattamente due «idoneo».
:::

::: exercise exr:dbc-imo1989 {level=3}
Siano $n$ e $k$ interi positivi, e sia $S$ un insieme di $n$ punti nel piano. I punti di $S$ sono a tre a tre non allineati, e per ogni punto $P$ di $S$ esistono almeno $k$ punti di $S$ alla stessa distanza da $P$. Dimostra che $k < \frac12 + \sqrt{2n}$. È il Problema 3 dell'IMO 1989 [@imo1989].
:::

::: exercise exr:dbc-sperner {level=3}
(a) Deduci dal @thm:dbc-lym che un'anticatena di sottoinsiemi di $\{1, \dots, n\}$ ha al più $\binom{n}{\lfloor n/2 \rfloor}$ insiemi. (b) Per $n$ pari, dimostra che, se vale l'uguaglianza, l'anticatena è la famiglia di tutti gli insiemi di cardinalità $n/2$. (c) Per $n = 3$, trova entrambe le anticatene di 3 insiemi formate da insiemi della stessa cardinalità.
:::

::: exercise exr:dbc-balanced {level=3}
Siano $x_1, \dots, x_n$ interi con somma $s = qn + r$, dove $0 \le r < n$. Dimostra che
$$ \sum_{i=1}^{n} \binom{x_i}{2} \ge (n - r) \binom{q}{2} + r \binom{q + 1}{2} , $$
con uguaglianza quando $n - r$ degli $x_i$ sono uguali a $q$ e gli altri $r$ sono uguali a $q + 1$. (Se $x_i \ge x_j + 2$, sostituisci $x_i$ con $x_i - 1$ e $x_j$ con $x_j + 1$, e osserva la somma.) Usa questo risultato per verificare l'enunciato dell'@ex:dbc-overlap con interi.
:::

::: exercise exr:dbc-bipartite-c4 {level=3}
Un grafo bipartito ha due parti di $n$ vertici ciascuna e nessun ciclo di lunghezza 4. Dimostra che ha al più $\frac{n}{2} \bigl( 1 + \sqrt{4n - 3} \bigr)$ archi. Verifica che il grafo di incidenza del piano di Fano, con i 7 punti da una parte, le 7 rette dall'altra e un arco per ogni 1 della @fig:dbc-opening, raggiunge questa stima.
:::

::: exercise exr:dbc-max-cyclic {level=3}
Usa l'@exr:dbc-tournament per dimostrare che un torneo su $n = 2m + 1$ giocatori ha al più $\frac{n (n^2 - 1)}{24}$ terne cicliche. Trova un torneo su 5 giocatori con 5 terne cicliche.
:::

::: exercise exr:dbc-unit-distances {level=3}
Siano dati $n$ punti nel piano. Dimostra che al più $\frac{n}{4} \bigl( 1 + \sqrt{8n - 7} \bigr)$ coppie di essi sono alla distanza 1. (Due circonferenze di raggio 1 con centri diversi si intersecano in al più due punti.)
:::

::: exercise exr:dbc-kst {level=4 source=kovari1954}
Sia $t \ge 2$, e sia dato un grafo su $n$ vertici che non contiene una copia di $K_{t,t}$: nessun insieme di $t$ vertici ha $t$ vicini comuni. Dimostra che ha al più
$$ \frac12 (t - 1)^{1/t} \, n^{2 - 1/t} + \frac12 (t - 1) \, n $$
archi. Conta le coppie $(v, T)$ dove $T$ è un insieme di $t$ vicini di $v$.
:::

## Approfondimento

- In ogni dimostrazione di questo capitolo un membro del conteggio era esatto e l'altro era una stima. Scegli tre dimostrazioni e discuti con un amico qual era l'uno e qual era l'altro. Sarebbe stato possibile intuire dall'enunciato quale insieme contare?
- Il @thm:dbc-lym e la @prop:dbc-fixed-points si possono leggere entrambi come un valore atteso. Discuti quando il linguaggio della probabilità rende più facile trovare un doppio conteggio, e quando lo nasconde.
- Insegna la dimostrazione della @prop:dbc-judges a un amico. Parti dalla tabella della @fig:dbc-judges, lascia che il tuo amico conti gli accordi per colonne, poi chiedigli quante coppie di giudici li condividano.
- Un piccolo progetto: scrivi un programma che cerchi un grafo su $n$ vertici senza 4-cicli con il maggior numero possibile di archi, per $n = 5, 6, \dots, 10$. Confronta i tuoi migliori grafi con la stima della @prop:dbc-no-c4.
