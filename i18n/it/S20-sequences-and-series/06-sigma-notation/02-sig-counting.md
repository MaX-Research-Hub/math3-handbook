---
title: "Conta i termini, sposta l'indice"
source: content/S20-sequences-and-series/06-sigma-notation/02-sig-counting.md
source_hash: "c482513b"
translator: agent
reviewed_by: ""
---

Prima di sommare, conta. Una somma con un numero sbagliato di termini dà una risposta sbagliata, e l'errore è spesso di esattamente un termine. Questa sezione conta i termini di una somma e poi cambia l'indice senza cambiare la somma.

## Il numero dei termini

::: proposition prop:sig-count (Il numero dei termini)
Per numeri interi $m \le n$, la somma $\sum_{k=m}^{n} a_k$ ha $n - m + 1$ termini.
:::

::: proof
L'indice assume i valori $m, m + 1, \dots, n$. Sottraiamo $m - 1$ da ogni valore. Si ottiene $1, 2, \dots, n - m + 1$, un elenco con lo stesso numero di valori. Quindi ci sono $n - m + 1$ valori di $k$, e un termine per ogni valore.
:::

Questo è il conteggio della @prop:ari-count per la progressione aritmetica dei valori di $k$, con ragione 1. La @fig:sig-count lo mostra con punti e intervalli. Da $k = 4$ a $k = 10$ l'indice compie $10 - 4 = 6$ passi, ma si ferma a $10 - 4 + 1 = 7$ valori.

::: figure fig:sig-count {fig=s20-sig-count width=0.7}
I valori dell'indice in $\sum_{k=4}^{10} a_k$ come punti su una retta dei numeri. Ci sono 6 intervalli tra i punti e 7 punti, quindi la somma ha 7 termini.
:::

::: example ex:sig-constant-sum (Una somma di una costante)
Quanto vale $\sum_{k=5}^{24} 3$? Il termine è 3 per ogni $k$. Ci sono $24 - 5 + 1 = 20$ termini, quindi la somma è $20 \cdot 3 = 60$. La risposta $19 \cdot 3 = 57$ è l'errore tipico.
:::

## La somma vuota

Che cosa significa $\sum_{k=1}^{0} a_k$? L'indice dovrebbe andare da 1 fino a 0, quindi non assume alcun valore e la somma non ha termini. Per la formula, ha $0 - 1 + 1 = 0$ termini. Per convenzione una somma senza termini, una somma vuota, vale 0.

Questa convenzione è utile. Una somma con un termine in più è la somma precedente più il nuovo termine:
$$ \sum_{k=1}^{n+1} a_k = \sum_{k=1}^{n} a_k + a_{n+1}. $$
Con la somma vuota uguale a 0, questa regola vale anche per $n = 0$: $\sum_{k=1}^{1} a_k = 0 + a_1$. Allo stesso modo il prodotto vuoto vale 1, e infatti $2^0 = 1$. Nel Capitolo 3 la somma dei primi $n$ termini soddisfa $S_n = S_{n-1} + a_n$, e la somma vuota dà $S_0 = 0$.

## Spostare l'indice

I termini di una somma possono essere numerati in più modi. Nella @fig:sig-shift gli stessi cinque termini $3, 5, 7, 9, 11$ sono numerati da 1 a 5 nella riga superiore e da 0 a 4 nella riga inferiore.

::: figure fig:sig-shift {fig=s20-sig-shift width=0.7}
I termini $3, 5, 7, 9, 11$ con due numerazioni. Nella riga in alto l'indice $k$ va da 1 a 5 e il termine è $2k + 1$. Nella riga in basso l'indice $j = k - 1$ va da 0 a 4 e il termine è $2j + 3$.
:::

Con l'indice $k$ da 1 a 5, il termine è $2k + 1$. Con il nuovo indice $j = k - 1$, si ha $k = j + 1$, quindi il termine è $2(j + 1) + 1 = 2j + 3$, e $j$ varia da $1 - 1 = 0$ a $5 - 1 = 4$. Quindi
$$ \sum_{k=1}^{5} (2k + 1) = \sum_{j=0}^{4} (2j + 3). $$

::: proposition prop:sig-shift (Uno spostamento dell'indice)
Per ogni intero $p$,
$$ \sum_{k=m}^{n} a_k = \sum_{j=m-p}^{n-p} a_{j+p}. $$
:::

::: proof
I due membri hanno $n - m + 1$ termini. A destra, l'indice $j$ varia da $m - p$ a $n - p$, quindi $j + p$ varia da $m$ a $n$. Perciò i termini a destra sono $a_m, a_{m+1}, \dots, a_n$, gli stessi termini di sinistra, nello stesso ordine.
:::

Per spostare l'indice si fanno tre cose insieme: si sostituisce $j + p$ al posto di $k$ nel termine, si sottrae $p$ dal limite inferiore e si sottrae $p$ dal limite superiore. Poi si può rinominare $j$ in $k$, se si preferisce, dato che l'indice è una lettera muta.

::: example ex:sig-start-one (Partire da 1)
Scrivi $\sum_{k=4}^{12} (k - 3)^2$ con l'indice che parte da 1. Poni $k = j + 3$. Il termine diventa $j^2$, e $j$ varia da 1 a 9. Quindi la somma è $\sum_{j=1}^{9} j^2 = 285$.
:::

::: pitfall pit:sig-half-shift (Spostare tutte e tre le parti)
Kenji scrive $\sum_{k=1}^{10} k^2 = \sum_{k=0}^{9} k^2$. Ha spostato i limiti ma non il termine. La somma a sinistra ha i termini $1, 4, \dots, 100$, e quella a destra ha $0, 1, \dots, 81$. Lo spostamento corretto è $\sum_{k=0}^{9} (k + 1)^2$. Controlla uno spostamento confrontando il primo e l'ultimo termine dei due membri.
:::

## Invertire l'ordine

Una somma non cambia se si sommano i suoi termini nell'ordine opposto. Nella notazione di sommatoria, l'inversione mette $n + 1 - k$ al posto di $k$. Quando $k$ cresce da 1 a $n$, la nuova posizione $n + 1 - k$ decresce da $n$ a 1.

::: proposition prop:sig-reverse (Inversione)
Per ogni numero intero $n \ge 1$,
$$ \sum_{k=1}^{n} a_k = \sum_{k=1}^{n} a_{n+1-k}. $$
:::

::: proof
Il secondo membro è $a_n + a_{n-1} + \dots + a_1$. Sono i termini del primo membro nell'ordine opposto, e l'addizione non dipende dall'ordine.
:::

È il trucco delle due righe del @thm:gau-sum, scritto con il segno di somma. Somma le due forme della somma e usa la regola per la somma di due somme della @sec:sig-rules:
$$ 2\sum_{k=1}^{n} a_k = \sum_{k=1}^{n} \left(a_k + a_{n+1-k}\right). $$
La @fig:sig-reverse mostra le coppie per $\sum_{k=1}^{6} k$. Ogni coppia $k + (7 - k)$ dà 7, quindi il secondo membro è $6 \cdot 7 = 42$, e la somma è 21.

::: figure fig:sig-reverse {fig=s20-sig-reverse width=0.7}
I termini $1, 2, \dots, 6$ e gli stessi termini nell'ordine opposto. Il termine nella posizione $k$ si abbina al termine $7 - k$, e ciascuna delle 6 colonne dà 7.
:::

::: check chk:sig-counting
1. Quanti termini ha $\sum_{k=0}^{30} a_k$? Quanti ne ha $\sum_{k=15}^{40} a_k$?
2. Calcola $\sum_{k=11}^{30} 5$.
3. Scrivi $\sum_{k=1}^{8} 2^{k-1}$ con l'indice che parte da 0.
4. Scrivi $\sum_{k=5}^{20} \frac{1}{k - 4}$ con l'indice che parte da 1.
:::
