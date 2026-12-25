---
title: Successioni di numeri reali
source: content/N1-calculus/02-sequences/01-seq-sequences.md
source_hash: "4767ba0c"
translator: agent
reviewed_by: ""
---

Una successione di numeri reali è una funzione dai numeri interi positivi a $\mathbb{R}$ (F1, Capitolo 5). Scriviamo $a_n$ per il suo valore in $n$, chiamiamo $a_n$ l'$n$-esimo termine e $n$ il suo indice, e scriviamo l'intera successione come $(a_n)$ oppure $(a_n)_{n \ge 1}$. A volte l'indice parte da 0, come in $(r^n)_{n \ge 0}$; nulla in questo capitolo dipende dal punto di partenza.

## Tre modi di dare una successione

Una successione può essere data da una formula per il suo $n$-esimo termine, da una regola che ricava ogni termine da quelli precedenti, oppure da una descrizione.

::: example ex:seq-first-terms (Primi termini)
1. La formula $a_n = (n + 1)/n$ dà $2, \tfrac32, \tfrac43, \tfrac54, \dots$.
2. La formula $b_n = (-1)^n$ dà $-1, 1, -1, 1, \dots$. La successione ha infiniti termini ma solo due valori.
3. La regola $c_1 = 1$, $c_{n+1} = \tfrac12 (c_n + 2/c_n)$ dà $1, \tfrac32, \tfrac{17}{12}, \tfrac{577}{408}, \dots$. Sono le approssimazioni di Erone di $\sqrt{2}$, studiate nel Capitolo 3: $\tfrac{577}{408} = 1.4142156\dots$ ha già cinque decimali corretti.
4. La descrizione «$d_n$ è $\sqrt{2}$ troncato dopo $n$ decimali» dà $1.4, 1.41, 1.414, 1.4142, \dots$. Conosciamo ogni termine, ma non esiste una formula in $n$.
:::

Una regola come quella del punto 3 è una ricorsione, e nel Capitolo 7 di F1 si mostra che definisce una e una sola successione. Una ricorsione può essere facile da enunciare e difficile da risolvere: l'@exr:seq-golden-ratio e l'ultimo esercizio del capitolo sono di questo tipo.

## Due raffigurazioni

La @fig:seq-sequence-plot rappresenta la successione $a_n = 1 + (-1)^{n+1}/n$ in due modi. Sulla retta dei numeri vedi dove stanno i termini e come si affollano attorno a 1. Nel grafico dei punti $(n, a_n)$ vedi anche in che ordine arrivano. Quasi tutte le figure di questo capitolo sono grafici del secondo tipo.

::: pitfall pit:seq-not-a-set
Una successione non è l'insieme dei suoi valori. La successione $(-1)^n$ ha come insieme dei valori $\{-1, 1\}$, e così anche la successione $-1, 1, 1, 1, \dots$; ma sono successioni diverse, e solo la seconda si stabilizza. In una successione l'ordine dei termini conta, e un termine può ripetersi.
:::

## Code

Che una successione si stabilizzi o no dipende solo dai suoi termini lontani. Per un indice $N$, la **coda** di $(a_n)$ a partire da $N$ è la successione $a_N, a_{N+1}, a_{N+2}, \dots$. Se due successioni coincidono da un certo indice in poi, da lì in poi hanno le stesse code. La sezione successiva definisce i limiti in modo che dipendano solo dalle code. Allora puoi cambiare, aggiungere o eliminare un numero finito di termini di una successione senza cambiarne il limite (@rem:seq-tails).

::: check chk:seq-sequences
1. Scrivi i primi cinque termini di $a_n = (-1)^n n/(n + 1)$.
2. Sia $c_1 = 2$ e $c_{n+1} = c_n^2 - 2 c_n + 2$. Trova $c_2$, $c_3$ e $c_{10}$.
3. Indica due successioni diverse con lo stesso insieme dei valori $\{0, 1\}$.
:::
