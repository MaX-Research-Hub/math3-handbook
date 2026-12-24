---
title: "Il segno di una somma"
source: content/S20-sequences-and-series/06-sigma-notation/01-sig-symbol.md
source_hash: "c5bb81e5"
translator: agent
reviewed_by: ""
---

La lettera greca maiuscola $\Sigma$, sigma, è la S dei Greci. La S sta per «somma». Questa sezione spiega come funziona il segno e come si legge ad alta voce.

## Le parti del segno

::: definition def:sig-sigma (Notazione di sommatoria)
Sia $a_1, a_2, a_3, \dots$ una successione e siano $m \le n$ numeri interi. Scriviamo
$$ \sum_{k=m}^{n} a_k = a_m + a_{m+1} + a_{m+2} + \dots + a_n. $$
Questo modo di scrivere una somma è la **notazione di sommatoria**. La lettera $k$ è l'**indice di sommatoria**. Il numero $m$ sotto il segno è il limite inferiore e il numero $n$ sopra il segno è il limite superiore.
:::

$\sum_{k=1}^{20} k^2$ si legge «la somma di $k^2$ per $k$ da 1 a 20». La @fig:sig-parts indica le parti. Per calcolare la somma, dai a $k$, uno alla volta, i valori $m, m + 1, m + 2, \dots, n$. Per ogni valore calcola il termine. Poi somma tutti i termini.

::: figure fig:sig-parts {fig=s20-sig-parts width=0.65}
Le parti di $\sum_{k=1}^{6} (2k - 1)$. L'indice $k$ parte dal limite inferiore 1 e si ferma al limite superiore 6. La regola $2k - 1$ dà il termine per ogni $k$.
:::

::: example ex:sig-read (Scrivere i termini e sommare)
(a) $\displaystyle\sum_{k=1}^{6} (2k - 1)$. Per $k = 1, 2, \dots, 6$ i termini sono $1, 3, 5, 7, 9, 11$. La somma è 36.

(b) $\displaystyle\sum_{k=3}^{7} k^2 = 9 + 16 + 25 + 36 + 49 = 135$. Qui $k$ parte da 3, non da 1.

(c) $\displaystyle\sum_{j=0}^{4} 3^j = 1 + 3 + 9 + 27 + 81 = 121$. L'indice è $j$ e parte da 0. Ricorda che $3^0 = 1$.

(d) $\displaystyle\sum_{k=1}^{4} \frac{1}{k} = 1 + \frac12 + \frac13 + \frac14 = \frac{25}{12}$.
:::

La @fig:sig-unfold mostra il lavoro della parte (b) come una macchina. Nella riga in alto l'indice scorre i suoi valori. La regola del termine trasforma ogni valore in un termine della riga in basso. Il segno somma la riga in basso. La regola è la [[nth-term|formula del n-esimo termine]] del Capitolo 1, con la lettera $k$ al posto di $n$.

::: figure fig:sig-unfold {fig=s20-sig-unfold width=0.7}
Come calcolare $\sum_{k=3}^{7} k^2$. L'indice assume i valori da 3 a 7, la regola $k^2$ trasforma ogni valore in un termine e il segno somma i cinque termini: il risultato è 135.
:::

## L'indice è una lettera muta

Non importa quale lettera si usa per l'indice. Le somme $\sum_{k=1}^{4} k^2$ e $\sum_{j=1}^{4} j^2$ significano entrambe $1 + 4 + 9 + 16$. Possiamo usare qualsiasi lettera che non abbia un altro significato nella somma. Di solito si usano $i$, $j$, $k$ e $m$. Allo stesso modo, in S17 non importava il nome della variabile di una [[function-machine|funzione]]: $f(x) = x^2$ e $f(t) = t^2$ danno la stessa funzione.

Quindi l'indice vive solo dentro la somma. Una volta calcolata la somma, l'indice non c'è più. Il valore di $\sum_{k=1}^{n} k$ dipende da $n$, ma non da $k$. Non avrebbe senso chiedere «il valore della somma quando $k = 3$».

Anche i limiti possono essere lettere. In $\sum_{k=1}^{n} a_k$ il limite superiore è $n$, quindi la somma è la [[sum-of-first-terms|somma dei primi n termini]] $S_n$ del Capitolo 3:
$$ S_n = \sum_{k=1}^{n} a_k. $$
Il risultato della @prop:gau-first-n si legge $\sum_{k=1}^{n} k = \frac{n(n + 1)}{2}$ nella nuova notazione.

::: pitfall pit:sig-letters (Indice e limite sono lettere diverse)
Lan scrive $\sum_{k=1}^{n} n = 1 + 2 + \dots + n$. È sbagliato. Il termine $n$ non contiene l'indice $k$, quindi tutti gli $n$ termini sono uguali a $n$ e la somma è $n \cdot n = n^2$. La somma $1 + 2 + \dots + n$ è $\sum_{k=1}^{n} k$. Guarda il termine: la lettera che cambia da un termine all'altro dev'essere l'indice.
:::

## Dai tre puntini al segno

Per scrivere una somma con il segno, trova una regola che dia ogni termine dalla sua posizione. Poi trova la prima e l'ultima posizione.

::: example ex:sig-write (Trova la regola)
(a) $2 + 4 + 6 + \dots + 100$. I termini sono $2k$. Il primo termine ha $k = 1$ e l'ultimo termine $100 = 2 \cdot 50$ ha $k = 50$. Quindi la somma è $\sum_{k=1}^{50} 2k$.

(b) $5 + 8 + 11 + \dots + 62$. È una [[arithmetic-sequence|progressione aritmetica]] con [[common-difference|ragione]] 3, quindi i suoi termini sono $3k + 2$. Il primo termine ha $k = 1$, e $3k + 2 = 62$ dà $k = 20$. Quindi la somma è $\sum_{k=1}^{20} (3k + 2)$.

(c) $\frac12 + \frac23 + \frac34 + \dots + \frac{9}{10}$. I termini sono $\frac{k}{k + 1}$ da $k = 1$ a 9, quindi la somma è $\sum_{k=1}^{9} \frac{k}{k + 1}$.

(d) $1 - 2 + 3 - 4 + \dots - 10$. I valori sono $k$ e i segni cambiano. Il fattore $(-1)^{k+1}$ è $+1$ per $k$ dispari e $-1$ per $k$ pari. Quindi la somma è $\sum_{k=1}^{10} (-1)^{k+1} k$ e il suo valore è $-5$.
:::

Le risposte corrette sono più di una. La parte (b) è anche $\sum_{k=0}^{19} (3k + 5)$, con l'indice da 0 a 19. La @sec:sig-counting mostra come passare da una forma all'altra.

Il segno $\sum$ non dà un nuovo metodo per sommare. È un modo breve ed esatto di dire quali numeri sommare. I tre puntini chiedono al lettore di indovinare la regola; il segno la enuncia.

::: check chk:sig-symbol
1. Scrivi i termini e calcola $\sum_{k=2}^{6} (10 - k)$.
2. Scrivi $1 + 8 + 27 + \dots + 1000$ con il segno $\sum$.
3. Scrivi $\frac13 + \frac19 + \frac{1}{27} + \dots + \frac{1}{729}$ con il segno $\sum$.
4. $\sum_{k=1}^{5} k^3$ è uguale a $\sum_{m=1}^{5} m^3$? Perché?
:::
