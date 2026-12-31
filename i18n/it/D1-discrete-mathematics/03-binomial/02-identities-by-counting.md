---
title: Identità per conteggio
source: content/D1-discrete-mathematics/03-binomial/02-identities-by-counting.md
source_hash: "cf474488"
translator: agent
reviewed_by: ""
---

Il triangolo di Tartaglia è pieno di regolarità, e la @fig:pascal-identities ne indica due. Ogni riga si legge allo stesso modo da entrambe le estremità. Una somma lungo una diagonale, interrotta in un punto qualsiasi, è uguale alla voce situata in basso a lato del punto in cui ci si ferma. Questa sezione dimostra queste regolarità e un'altra, l'identità di Vandermonde, per conteggio.

::: figure fig:pascal-identities {fig=d1-pascal-identities width=0.95}
Le righe da 0 a 7 del triangolo di Tartaglia. (a) La simmetria: ogni riga si legge allo stesso modo da sinistra e da destra, quindi le voci sono immagini speculari rispetto all'asse tratteggiato. (b) La mazza da hockey: le voci $1, 3, 6, 10, 15$ lungo una diagonale danno per somma la voce 35 sotto l'estremità della diagonale, $\binom{2}{2} + \binom{3}{2} + \dots + \binom{6}{2} = \binom{7}{3}$.
:::

## Simmetria e assorbimento

::: proposition prop:bin-symmetry (Simmetria)
Per $0 \le k \le n$,
$$ \binom{n}{k} = \binom{n}{n-k} . $$
:::

::: proof
Sia $A$ un insieme di cardinalità $n$. L'applicazione complementare $S \mapsto A \setminus S$ manda un sottoinsieme di cardinalità $k$ in un sottoinsieme di cardinalità $(n-k)$. È la propria inversa, quindi è una biiezione tra le due famiglie. Per il @thm:choose-counts-subsets le famiglie hanno $\binom{n}{k}$ e $\binom{n}{n-k}$ elementi.
:::

::: lean prop:bin-symmetry
:::

Il Capitolo 2 ha contato in due modi i comitati con un presidente e ha trovato $k \binom{n}{k} = n \binom{n-1}{k-1}$ (@exr:sel-chair-identity). Questa identità è detta assorbimento, poiché il fattore $k$ viene assorbito nel coefficiente. È lo strumento per le somme come $\sum_k k \binom{n}{k}$ della sezione successiva.

## La mazza da hockey

::: theorem thm:hockey-stick (La mazza da hockey)
Per interi $0 \le k \le n$,
$$ \sum_{j=k}^{n} \binom{j}{k} = \binom{k}{k} + \binom{k+1}{k} + \dots + \binom{n}{k} = \binom{n+1}{k+1} . $$
:::

::: proof
Il secondo membro conta i sottoinsiemi $S$ di $k + 1$ elementi di $[n+1]$. Ordiniamoli per il loro elemento massimo $m$. Poiché $S$ ha $k + 1$ elementi, $m$ varia tra $k + 1$ e $n + 1$. Quando l'elemento massimo è $m$, il resto di $S$ è un sottoinsieme di $k$ elementi di $[m - 1]$, e ogni sottoinsieme $T$ di $k$ elementi di $[m-1]$ dà luogo all'insieme $T \cup \{m\}$ con elemento massimo $m$. Quindi esattamente $\binom{m-1}{k}$ insiemi hanno elemento massimo $m$. La regola della somma dà
$$ \binom{n+1}{k+1} = \sum_{m=k+1}^{n+1} \binom{m-1}{k} = \sum_{j=k}^{n} \binom{j}{k} . $$
:::

::: lean thm:hockey-stick
:::

Il nome deriva dalla forma delle voci nella @fig:pascal-identities (b): un lungo manico lungo una diagonale e una corta lama alla fine. Per $k = 1$ il teorema dice $1 + 2 + \dots + n = \binom{n+1}{2} = n(n+1)/2$, la somma di F1, Capitolo 7, con una nuova dimostrazione: un 2-sottoinsieme di $[n+1]$ con elemento massimo $m$ ha $m - 1$ scelte per il suo elemento minore. Chiamiamo la formula del @thm:hockey-stick **identità della mazza da hockey**.

::: example ex:bin-cannonballs (Una pila di palle da cannone)
Una pila di palle ha un triangolo di $\binom{m+1}{2}$ palle nel livello $m$, per $m = 1, \dots, n$, con $n$ livelli in tutto. Per il @thm:hockey-stick con $k = 2$, la pila contiene
$$ \binom{2}{2} + \binom{3}{2} + \dots + \binom{n+1}{2} = \binom{n+2}{3} = \frac{n(n+1)(n+2)}{6} $$
palle. Una pila di 6 livelli contiene $\binom{8}{3} = 56$ palle.
:::

La somma $1^2 + 2^2 + \dots + n^2$ segue nello stesso modo. Scrivi $j^2 = 2\binom{j}{2} + \binom{j}{1}$ e applica la mazza da hockey a ciascuna parte: la somma è $2\binom{n+1}{3} + \binom{n+1}{2} = \frac{n(n+1)(2n+1)}{6}$. Allo stesso modo ogni potenza $j^r$ è una combinazione di $\binom{j}{1}, \dots, \binom{j}{r}$, e la mazza da hockey la somma. I coefficienti di queste combinazioni sono i numeri di Stirling del Capitolo 8.

## Identità di Vandermonde

::: theorem thm:vandermonde (Identità di Vandermonde)
Per interi $m, n, k \ge 0$,
$$ \sum_{j=0}^{k} \binom{m}{j} \binom{n}{k-j} = \binom{m+n}{k} . $$ {#eq:bin-vandermonde}
:::

::: proof
Un club ha $m$ donne e $n$ uomini, $m + n$ membri in tutto, e il secondo membro conta i suoi comitati di $k$ membri. Ordiniamo i comitati per il numero $j$ di donne che contengono, da 0 a $k$. Un comitato con $j$ donne è un $j$-sottoinsieme delle donne insieme a un $(k-j)$-sottoinsieme degli uomini. Le due scelte sono indipendenti, quindi la regola del prodotto dà $\binom{m}{j}\binom{n}{k-j}$ comitati di questo tipo. La regola della somma aggiunge le classi. I termini con $j > m$ o $k - j > n$ sono 0, come deve essere: un comitato così non esiste.
:::

::: lean thm:vandermonde
:::

La @fig:vandermonde mostra il caso di 4 donne, 3 uomini e comitati di 3. Chiamiamo l'@eq:bin-vandermonde **identità di Vandermonde**, e l'@exr:bin-vandermonde-two-ways la dimostra una seconda volta per via algebrica.

::: figure fig:vandermonde {fig=d1-vandermonde width=0.95}
Identità di Vandermonde per $m = 4$, $n = 3$, $k = 3$. (a) Un club di 4 donne e 3 uomini, con un comitato di 2 donne e 1 uomo evidenziato. (b) I 35 comitati di 3, ordinati per il numero $j$ di donne: $\binom{4}{j}\binom{3}{3-j}$ vale $1, 12, 18, 4$ per $j = 0, 1, 2, 3$.
:::

Due casi particolari meritano di essere noti. Con $n = 1$ l'identità è la regola di Tartaglia, $\binom{m}{k} + \binom{m}{k-1} = \binom{m+1}{k}$. Con $m = n = k$ e la simmetria $\binom{n}{n-j} = \binom{n}{j}$, dà la somma dei quadrati della riga $n$:
$$ \sum_{j=0}^{n} \binom{n}{j}^2 = \binom{2n}{n} , $$ {#eq:bin-sum-squares}
per cui $1 + 16 + 36 + 16 + 1 = 70 = \binom{8}{4}$. L'@exr:bin-sum-squares chiede una dimostrazione diretta con cammini reticolari.

::: example ex:bin-paths-midline (Cammini attraverso una retta)
Ogni cammino reticolare da $(0,0)$ a $(m, n)$ attraversa la retta $x + y = k$ in esattamente un punto $(j, k - j)$, dopo $k$ passi. Per la @prop:sel-lattice-paths vi arriva in $\binom{k}{j}$ modi e prosegue in $\binom{m+n-k}{m-j}$ modi. Quindi $\sum_j \binom{k}{j}\binom{m+n-k}{m-j} = \binom{m+n}{m}$, che è di nuovo l'identità di Vandermonde, con lettere diverse.
:::

::: check chk:bin-counting
1. Calcola $\binom{3}{3} + \binom{4}{3} + \binom{5}{3} + \binom{6}{3}$ con la mazza da hockey, e verifica sommando.
2. Un negozio ha 5 tipi di tè e 4 tipi di caffè. In quanti modi puoi scegliere 3 bevande diverse? Scrivi la risposta come una somma secondo il numero di tè.
3. Quale voce del triangolo di Tartaglia è uguale a $\binom{12}{9}$ per simmetria?
:::
