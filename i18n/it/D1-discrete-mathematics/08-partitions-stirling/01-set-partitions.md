---
title: Partizioni di un insieme e numeri di Stirling di seconda specie
source: content/D1-discrete-mathematics/08-partitions-stirling/01-set-partitions.md
source_hash: "5dcfaba3"
translator: agent
reviewed_by: ""
---

Una partizione di un insieme $A$ è un insieme di blocchi non vuoti a due a due disgiunti che coprono $A$ (@def:partition). F1, Capitolo 6, ha mostrato che le partizioni di $A$ sono la stessa cosa delle relazioni di equivalenza su $A$ (@thm:equivalence-partition). In questo capitolo le contiamo. I nomi degli elementi non contano per il conteggio, quindi prendiamo $A = [n] = \{1, \dots, n\}$.

## Partizioni in $k$ blocchi

::: definition def:set-partition (Partizioni di $[n]$ in $k$ blocchi)
Siano $n, k \ge 0$ interi. Una partizione di $[n]$ in $k$ blocchi è una [[partition|partizione]] di $[n]$ con esattamente $k$ blocchi. La scriviamo come una parola con barre: ogni blocco elenca i suoi elementi in ordine crescente, e i blocchi sono ordinati secondo i loro elementi minimi.
:::

::: lean def:set-partition
:::

Quindi $13|24$ è la partizione $\{\{1, 3\}, \{2, 4\}\}$ di $[4]$ in due blocchi, e $1|2|34$ ne ha tre. Con queste regole ogni partizione ha esattamente una parola. Per $n = 0$ l'insieme vuoto ha esattamente una partizione, l'insieme vuoto di blocchi, e ha $k = 0$ blocchi.

::: definition def:stirling-second (Numeri di Stirling di seconda specie)
Siano $n, k \ge 0$ interi. Il **numero di Stirling di seconda specie** $S(n, k)$ è il numero di partizioni di $[n]$ in $k$ blocchi.
:::

::: lean def:stirling-second
:::

Una biiezione tra due insiemi trasporta le partizioni dell'uno in quelle dell'altro, blocco per blocco. Quindi ogni insieme con $n$ elementi ha $S(n, k)$ partizioni in $k$ blocchi. Alcuni valori seguono subito dalla definizione:

- $S(0, 0) = 1$, e $S(n, 0) = 0$ per $n \ge 1$, poiché un insieme non vuoto richiede almeno un blocco;
- $S(n, k) = 0$ per $k > n$, poiché ogni blocco contiene almeno un elemento;
- $S(n, 1) = 1$ e $S(n, n) = 1$ per $n \ge 1$: un blocco con tutti gli elementi, oppure $n$ blocchi con un elemento ciascuno.

La @fig:ptn-set-partitions elenca le partizioni di $[4]$ e dà $S(4, 1), \dots, S(4, 4) = 1, 7, 6, 1$. Il Capitolo 5 ha trovato la formula
$$ S(n, k) = \frac{1}{k!} \sum_{j=0}^{k} (-1)^j \binom{k}{j} (k - j)^n $$
contando le suriezioni (@prop:ie-stirling-formula). La formula ha segni e una divisione, quindi non mostra che $S(n, k)$ è un intero non negativo. Una ricorrenza con sole addizioni fornisce un modo migliore per calcolare.

## La ricorrenza

::: theorem thm:stirling-second-recurrence (La ricorrenza per $S(n, k)$)
Per tutti gli interi $n, k \ge 1$,
$$ S(n, k) = k \, S(n - 1, k) + S(n - 1, k - 1) . $$ {#eq:ptn-second-rule}
:::

::: proof
Ordina le partizioni di $[n]$ in $k$ blocchi secondo il blocco che contiene $n$.

Nella prima classe, il blocco di $n$ è $\{n\}$. Togli questo blocco. Ciò che resta è una partizione di $[n - 1]$ in $k - 1$ blocchi. Viceversa, aggiungi il blocco $\{n\}$ a una partizione di $[n - 1]$ in $k - 1$ blocchi, e ottieni una partizione della prima classe. Le due applicazioni si annullano a vicenda, quindi la prima classe ha $S(n - 1, k - 1)$ elementi.

Nella seconda classe, il blocco di $n$ contiene anche altri elementi. Togli $n$ dal suo blocco. Il blocco resta non vuoto, quindi il risultato è una partizione $\pi$ di $[n - 1]$ in $k$ blocchi. Ogni $\pi$ si ottiene in esattamente $k$ modi, poiché $n$ poteva trovarsi in uno qualsiasi dei $k$ blocchi di $\pi$, e i $k$ modi danno partizioni diverse. Quindi la seconda classe ha $k \, S(n - 1, k)$ elementi. La regola della somma (@thm:sum-rule) conclude.
:::

::: lean thm:stirling-second-recurrence
:::

Per $n = 4$ e $k = 2$ la dimostrazione si legge come segue. Il blocco $\{4\}$ con una partizione di $[3]$ in un blocco dà $123|4$. Metti 4 in uno dei due blocchi di ciascuna delle tre partizioni $1|23$, $12|3$ e $13|2$ di $[3]$, e ottieni altre sei. Quindi $S(4, 2) = 2 \cdot 3 + 1 = 7$.

La ricorrenza e i valori $S(0, 0) = 1$ e $S(n, 0) = 0$ per $n \ge 1$ fissano tutti i numeri. Scrivili in un triangolo, con la riga $n$ che contiene $S(n, 0), \dots, S(n, n)$. Allora ogni voce è $k$ volte la voce sopra di essa più quella in alto a sinistra, come nel triangolo di Tartaglia con un peso. La @fig:ptn-stirling-triangle mostra le righe da 0 a 7.

::: figure fig:ptn-stirling-triangle {fig=d1-stirling-triangle width=0.85}
I numeri di Stirling $S(n, k)$ di seconda specie per $n \le 7$. La voce $S(6, 3) = 90$ deriva dalle due voci sopra di essa: $3 \cdot 25 + 15 = 90$, per l'@eq:ptn-second-rule con $k = 3$.
:::

::: example ex:ptn-toys-again (Giocattoli in sacchetti)
Il Capitolo 5 ha messo sei giocattoli diversi in tre sacchetti uguali, senza sacchetti vuoti, in $S(6, 3) = 90$ modi (@ex:ie-toys). Il triangolo dà lo stesso numero senza divisione: $S(6, 3) = 3 \, S(5, 3) + S(5, 2) = 3 \cdot 25 + 15 = 90$.
:::

La seconda colonna ha una forma semplice: $S(n, 2) = 2^{n-1} - 1$ per $n \ge 1$, come ha trovato il Capitolo 5. La diagonale accanto al bordo è $S(n, n - 1) = \binom{n}{2}$, poiché una partizione così ha un blocco di due elementi e tutti gli altri blocchi di un elemento.

## Potenze e fattoriali decrescenti

Il Capitolo 2 ha definito il fattoriale decrescente $n^{\underline{k}}$ per interi $n$ (@def:falling-factorial). Lo stesso prodotto ha senso per ogni numero $x$: $x^{\underline{k}} = x (x - 1) \cdots (x - k + 1)$, con $x^{\underline{0}} = 1$. È un polinomio in $x$ di grado $k$. I numeri di Stirling di seconda specie convertono le potenze in fattoriali decrescenti.

::: proposition prop:powers-by-falling-factorials (Potenze e fattoriali decrescenti)
Per ogni intero $n \ge 0$ e ogni numero $x$,
$$ x^n = \sum_{k=0}^{n} S(n, k) \, x^{\underline{k}} . $$ {#eq:ptn-powers}
:::

::: proof
Sia dapprima $x = m$ un intero positivo, e conta in due modi le funzioni $f \colon [n] \to [m]$. Per il @thm:count-functions ce ne sono $m^n$. Ora ordiniamole secondo la cardinalità $k$ della loro immagine. Una $f$ di questo tipo determina una partizione di $[n]$ in $k$ blocchi, gli insiemi non vuoti $f^{-1}(y)$. Determina anche un'applicazione iniettiva dall'insieme dei blocchi a $[m]$, che manda ogni blocco nel valore comune di $f$ su di esso. Viceversa, una partizione in $k$ blocchi e un'applicazione iniettiva dei suoi blocchi in $[m]$ danno esattamente una funzione con immagine di cardinalità $k$. Per la regola del prodotto e il @thm:count-injections ci sono $S(n, k) \, m^{\underline{k}}$ di queste funzioni, e la regola della somma dà l'@eq:ptn-powers per $x = m$.

Entrambi i membri dell'@eq:ptn-powers sono polinomi in $x$. La loro differenza è un polinomio con infinite radici, tutti gli interi positivi. Un polinomio non nullo ha al massimo tante radici quante indica il suo grado, quindi la differenza è il polinomio nullo.
:::

::: lean prop:powers-by-falling-factorials
:::

Per $n = 3$ la proposizione dice che $x^3 = x + 3 x (x - 1) + x (x - 1) (x - 2)$, il che si può verificare sviluppando. Il ragionamento della seconda parte ha un nome: principio di identità dei polinomi: un'identità tra polinomi vale per ogni $x$ appena valga per infiniti valori.

I fattoriali decrescenti sono facili da sommare. Poiché $j^{\underline{k}} = k! \binom{j}{k}$, l'identità della mazza da hockey (@thm:hockey-stick) dà
$$ \sum_{j=0}^{m-1} j^{\underline{k}} = k! \binom{m}{k+1} = \frac{m^{\underline{k+1}}}{k + 1} . $$
Insieme all'@eq:ptn-powers questo somma qualsiasi potenza.

::: example ex:ptn-sum-cubes (La somma dei cubi)
Per l'@eq:ptn-powers con $n = 3$,
$$ \sum_{j=0}^{m-1} j^3 = \sum_{j=0}^{m-1} \bigl( j^{\underline{1}} + 3 j^{\underline{2}} + j^{\underline{3}} \bigr) = \frac{m^{\underline{2}}}{2} + m^{\underline{3}} + \frac{m^{\underline{4}}}{4} . $$
Per $m = 4$ il primo membro è $0 + 1 + 8 + 27 = 36$, e il secondo membro è $6 + 24 + 6 = 36$. Sviluppato, il secondo membro è $\bigl( m (m - 1) / 2 \bigr)^2$.
:::

La prima parte della dimostrazione spiega anche la formula del Capitolo 5. Una suriezione da $[n]$ su $[k]$ è una funzione con immagine di cardinalità $k$, quindi ce ne sono $S(n, k) \, k^{\underline{k}} = k! \, S(n, k)$, come dice la @prop:ie-stirling-formula.

::: check chk:ptn-set-partitions
1. Usa la riga 7 della @fig:ptn-stirling-triangle per calcolare $S(8, 3)$.
2. Scrivi $x^4$ come somma di fattoriali decrescenti.
3. In quanti modi 5 persone possono dividersi in due gruppi, senza gruppi vuoti e senza nomi per i gruppi?
:::
