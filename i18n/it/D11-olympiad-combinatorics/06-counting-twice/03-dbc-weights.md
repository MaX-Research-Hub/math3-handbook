---
title: Pesi e medie
source: content/D11-olympiad-combinatorics/06-counting-twice/03-dbc-weights.md
source_hash: "44b97a32"
translator: agent
reviewed_by: ""
---

Una tabella di 0 e 1 è un caso particolare. Metti dei numeri qualsiasi $w(a, b)$ nelle caselle di una tabella con righe $a \in A$ e colonne $b \in B$. La somma di tutte le caselle è la somma delle somme di riga, ed è anche la somma delle somme di colonna:
$$ \sum_{a \in A} \sum_{b \in B} w(a, b) = \sum_{b \in B} \sum_{a \in A} w(a, b) . $$ {#eq:dbc-swap}
Non è altro che un cambio dell'ordine di una somma finita. È utile quando le righe sono difficili da sommare e le colonne sono facili. L'esempio classico sono i punti fissi delle permutazioni.

## Punti fissi

Un punto fisso di una permutazione $\sigma$ di $\{1, \dots, n\}$ è un numero $i$ con $\sigma(i) = i$. Sia $p_n(k)$ il numero di permutazioni di $\{1, \dots, n\}$ con esattamente $k$ punti fissi. Per $n = 3$ le sei permutazioni, scritte come elenchi $\sigma(1), \sigma(2), \sigma(3)$, sono nella @fig:dbc-fixed-points. L'identità ha 3 punti fissi, le tre trasposizioni ne hanno 1 ciascuna, e i due cicli di lunghezza 3 non ne hanno nessuno. Quindi $p_3(0), p_3(1), p_3(2), p_3(3)$ valgono $2, 3, 0, 1$.

::: figure fig:dbc-fixed-points {fig=d11-dbc-fixed-points}
Le sei permutazioni di $1, 2, 3$, una per riga, con una casella colorata nella colonna $i$ quando $\sigma(i) = i$. Le somme di riga sono i numeri di punti fissi, $3, 1, 1, 1, 0, 0$. Ogni somma di colonna è $2! = 2$, il numero di permutazioni che fissano $i$. Entrambi i modi danno $6 = 3!$ caselle colorate.
:::

Non esiste una formula semplice per $p_n(k)$. Il caso $k = 0$ è il numero $D_n$ delle dismutazioni del Capitolo 5 di D1, e una permutazione con $k$ punti fissi si ottiene scegliendo i $k$ punti e una dismutazione degli altri, quindi $p_n(k) = \binom{n}{k} D_{n-k}$. Eppure una somma pesata dei $p_n(k)$ ha un valore semplicissimo.

::: proposition prop:dbc-fixed-points (IMO 1987, Problema 1)
Per $n \ge 1$,
$$ \sum_{k=0}^{n} k \, p_n(k) = n! $$
[@imo1987].
:::

::: proof
Conta le coppie $(\sigma, i)$, dove $\sigma$ è una permutazione di $\{1, \dots, n\}$ e $i$ è un punto fisso di $\sigma$. Queste coppie sono le caselle colorate di una tabella come la @fig:dbc-fixed-points, con $n!$ righe e $n$ colonne.

Per righe: una permutazione con $k$ punti fissi dà $k$ coppie, e ci sono $p_n(k)$ permutazioni con $k$ punti fissi. Quindi il numero di coppie è $\sum_k k \, p_n(k)$.

Per colonne: le permutazioni che fissano $i$ sono le permutazioni degli altri $n - 1$ numeri, con $i$ tenuto al suo posto. Ce ne sono $(n - 1)!$. Quindi il numero di coppie è $n \cdot (n - 1)! = n!$.
:::

::: lean prop:dbc-fixed-points
:::

Con $p_n(k) = \binom{n}{k} D_{n-k}$, la proposizione è l'identità $\sum_k k \binom{n}{k} D_{n-k} = n!$. Una dimostrazione a partire da una formula per $D_n$ è possibile, ma è più lunga e nasconde perché la risposta sia $n!$.

## Lo stesso conteggio come valore atteso

Scegli una permutazione $\sigma$ di $\{1, \dots, n\}$ in modo casuale, ciascuna con probabilità $1/n!$, e sia $X(\sigma)$ il suo numero di punti fissi. Dividi la proposizione per $n!$:
$$ \mathbb{E}[X] = \sum_{k=0}^{n} k \, \frac{p_n(k)}{n!} = 1 . $$
In media, una permutazione casuale ha esattamente un punto fisso, per ogni $n$. Per $n = 3$ le sei permutazioni hanno $3 + 1 + 1 + 1 + 0 + 0 = 6$ punti fissi, in media uno a testa.

La dimostrazione usa la linearità del valore atteso del Capitolo 15 di D1 (@thm:linearity-expectation-finite). Sia $I_i$ la variabile indicatrice dell'evento $\sigma(i) = i$ (@def:indicator-variable). Allora $X = I_1 + \dots + I_n$, e
$$ \mathbb{E}[X] = \sum_{i=1}^{n} \mathbb{E}[I_i] = \sum_{i=1}^{n} \frac{(n - 1)!}{n!} = n \cdot \frac{1}{n} = 1 . $$
La somma $\sum_\sigma X(\sigma)$ somma le righe della tabella, e la somma $\sum_i \mathbb{E}[I_i]$ somma le colonne. Quindi la linearità del valore atteso per una scelta uniforme è l'@eq:dbc-swap, divisa per il numero di righe. Molti problemi olimpici che chiedono una somma su tutte le permutazioni, tutti i sottoinsiemi o tutte le colorazioni diventano brevi quando leggi la somma come un valore atteso e scomponi la quantità in indicatori.

La stessa idea conta le coppie di punti fissi. Il numero $X(X - 1)$ conta le coppie ordinate $(i, j)$ di punti fissi distinti, e una coppia di colonne dà le permutazioni che fissano sia $i$ sia $j$. L'@exr:dbc-second-moment sviluppa questo calcolo e trova che $X$ ha varianza 1 per ogni $n \ge 2$.

## Cicli

Si possono contare cose più interessanti dei punti fissi. Una permutazione scompone $\{1, \dots, n\}$ in cicli, con la [[cycle-decomposition|scomposizione in cicli]] del Capitolo 8 di D1. Per esempio, la permutazione $2, 3, 1, 5, 4$ di $\{1, \dots, 5\}$ ha i cicli $(1\,2\,3)$ e $(4\,5)$.

::: example ex:dbc-cycles (Il numero medio di cicli)
Sia $c(\sigma)$ il numero di cicli di $\sigma$. Contiamo le coppie $(\sigma, C)$ dove $C$ è un ciclo di $\sigma$. Fissa un insieme $S$ di $k$ numeri. Una permutazione che ha $S$ come ciclo è formata da un ordine ciclico di $S$, in $(k - 1)!$ modi, e da una qualsiasi permutazione degli altri $n - k$ numeri. Quindi $S$ è un ciclo di esattamente $(k - 1)! \, (n - k)!$ permutazioni. Somma sui $\binom{n}{k}$ insiemi di dimensione $k$, e poi su $k$:
$$ \sum_{\sigma} c(\sigma) = \sum_{k=1}^{n} \binom{n}{k} (k - 1)! \, (n - k)! = \sum_{k=1}^{n} \frac{n!}{k} = n! \Bigl( 1 + \frac12 + \dots + \frac1n \Bigr) . $$
Quindi una permutazione casuale ha in media $1 + \frac12 + \dots + \frac1n$ cicli, circa $\ln n$. Per $n = 3$ il numero di cicli è $3 + 2 + 2 + 2 + 1 + 1 = 11 = 6 \cdot \frac{11}{6}$.
:::

Nei termini dell'@eq:dbc-swap, le righe sono le permutazioni e le colonne sono i sottoinsiemi non vuoti $S$, con peso 1 quando $S$ è un ciclo di $\sigma$. Le righe sono difficili da sommare, e ogni colonna è un singolo prodotto.

::: check chk:dbc-weights
1. Elenca le 24 permutazioni di $\{1, 2, 3, 4\}$ secondo il loro numero di punti fissi, e verifica che $p_4(0), \dots, p_4(4)$ valgono $9, 8, 6, 0, 1$. Poi verifica la @prop:dbc-fixed-points per $n = 4$.
2. Usa $p_n(k) = \binom{n}{k} D_{n-k}$ per ricalcolare $p_4(2)$.
3. Quante permutazioni di $\{1, \dots, 6\}$ hanno l'insieme $\{1, 2, 3\}$ come uno dei loro cicli?
:::
