---
title: "Ordini di tutti gli oggetti"
source: content/S21-counting-and-probability/02-lining-up/01-pmn-orders.md
source_hash: "721953c5"
translator: agent
reviewed_by: ""
---

Quattro corridori, $A$, $B$, $C$ e $D$, corrono una gara e non ce ne sono due che arrivano nello stesso momento. In quanti ordini possono arrivare?

## Un elenco in ordine alfabetico

Elenchiamo gli ordini in ordine alfabetico. Gli ordini che iniziano con $A$ sono
$$ ABCD, \ ABDC, \ ACBD, \ ACDB, \ ADBC, \ ADCB. $$
Dopo $A$ restano tre corridori, che possono arrivare in $3 \cdot 2 \cdot 1 = 6$ ordini. Allo stesso modo, 6 ordini iniziano con $B$, 6 con $C$ e 6 con $D$. Quindi ci sono $4 \cdot 6 = 24$ ordini.

::: definition def:pmn-arrangement (Permutazione)
Sia $S$ un insieme finito di $n$ oggetti. Una **permutazione** di $S$ è un elenco di tutti gli $n$ oggetti di $S$ in un certo ordine, ciascuno esattamente una volta.
:::

I 24 ordini della gara sono le permutazioni di $\{A, B, C, D\}$. Gli ordini degli ospiti all'inizio del capitolo sono le permutazioni dell'insieme degli ospiti.

## Il numero di permutazioni

::: theorem thm:pmn-orders (Numero di permutazioni)
Sia $n \ge 1$. Un insieme di $n$ oggetti ha esattamente $n \cdot (n - 1) \cdot (n - 2) \cdots 2 \cdot 1$ permutazioni.
:::

::: proof
Riempiamo le $n$ posizioni dell'elenco da sinistra. Nella prima posizione può stare uno qualsiasi degli $n$ oggetti. Per ogni modo di riempire le prime $j - 1$ posizioni, nella posizione $j$ può stare qualsiasi oggetto non ancora usato. Questi oggetti sono $n - (j - 1)$, indipendentemente dalle scelte precedenti. Per il @cor:mpr-steps il numero degli elenchi è $n \cdot (n - 1) \cdots (n - (n - 1))$, e l'ultimo fattore è 1.
:::

La dimostrazione contiene l'idea dell'intero capitolo. Le opzioni in ogni posizione cambiano con le posizioni precedenti, ma il loro numero no. Questa è la condizione del principio di moltiplicazione.

::: example ex:pmn-books (Libri su un ripiano)
In quanti ordini puoi mettere 5 libri diversi su un ripiano?

I libri sono gli oggetti e un ordine sul ripiano è una permutazione. Per il @thm:pmn-orders ci sono $5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120$ ordini.
:::

::: example ex:pmn-math (Le lettere di MATH)
Quante permutazioni ha l'insieme delle lettere della parola MATH? Quante di esse iniziano con la vocale A?

Le quattro lettere sono diverse, quindi ci sono $4 \cdot 3 \cdot 2 \cdot 1 = 24$ permutazioni. Se A è per prima, le altre tre lettere riempiono le altre tre posizioni in qualsiasi ordine. Quindi $3 \cdot 2 \cdot 1 = 6$ permutazioni iniziano con A. Sono $\frac{1}{4}$ delle 24 permutazioni, perché ciascuna delle 4 lettere inizia lo stesso numero di permutazioni.
:::

## Permutazioni e stringhe

Una permutazione di un insieme $S$ di $n$ oggetti è una stringa di lunghezza $n$ formata con elementi di $S$, come nella @sec:mpr-words, ma una stringa speciale. Una stringa ammette ripetizioni, mentre una permutazione usa ogni oggetto esattamente una volta. Con $S = \{A, B, C\}$ ci sono $3^3 = 27$ stringhe di lunghezza 3, e solo 6 sono permutazioni. Le altre 21 stringhe, come $AAB$ o $CCC$, ripetono una lettera.

::: pitfall pit:pmn-repeats-allowed (Le ripetizioni non sono ammesse)
Lan conta gli ordini di tre ospiti su tre sedie come $3 \cdot 3 \cdot 3 = 27$, con 3 opzioni per ogni sedia. Ma un ospite che si siede sulla prima sedia non può anche sedersi sulla seconda. Dopo ogni sedia, il numero di opzioni diminuisce di uno. Chiediti «quante opzioni restano?» a ogni passo.
:::

::: check chk:pmn-orders
1. Elenca le permutazioni di $\{1, 2, 3\}$ in ordine alfabetico.
2. In quanti ordini possono arrivare 6 corridori in una gara senza pareggi?
3. Quante permutazioni delle lettere di PLANET terminano con T?
4. Quante stringhe di lunghezza 4 formate con $\{a, b, c, d\}$ non sono permutazioni di questo insieme?
:::
