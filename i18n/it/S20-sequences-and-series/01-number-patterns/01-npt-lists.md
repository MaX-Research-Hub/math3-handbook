---
title: "Liste ordinate"
source: content/S20-sequences-and-series/01-number-patterns/01-npt-lists.md
source_hash: "707e535d"
translator: agent
reviewed_by: ""
---

In S8 hai continuato schemi di numeri, come 5, 8, 11, 14. Hai trovato il numero successivo con una [[step-rule|regola di passo]] e un numero lontano con una [[general-rule|regola generale]]. In questo libro studiamo questi elenchi in sé. Hanno un nome, una notazione e un significato preciso.

## Successioni e termini

I numeri quadrati 1, 4, 9, 16, 25 seguono un ordine fisso. Il primo è 1, il secondo è 4 e il quinto è 25. Un elenco di numeri in un ordine fisso, con un primo numero, un secondo numero e così via, è una **successione**. I numeri dell'elenco sono i **termini di una successione**.

::: definition def:npt-sequence (Successioni)
Una successione è un elenco di numeri in un ordine fisso: un primo termine, un secondo termine, un terzo termine e così via. Scriviamo $a_1$ per il primo termine, $a_2$ per il secondo termine e $a_n$ per il termine alla posizione $n$. Il numero $n$ è l'indice del termine. Scriviamo l'intera successione come $(a_n)$, oppure come $a_1, a_2, a_3, \dots$.
:::

Leggi $a_n$ come «a con n», oppure «a enne». Altre successioni usano altre lettere, come $b_n$ o $c_n$. L'indice indica la posizione e il termine è il numero a quella posizione. Per i quadrati, $a_5 = 25$: l'indice è 5 e il termine è 25.

Una successione può finire, oppure può andare avanti per sempre. La successione 2, 4, 6, 8, 10 ha cinque termini e poi finisce. È una successione finita. La successione 2, 4, 6, 8, ... di tutti i numeri pari non ha un ultimo termine. È una successione infinita. I tre punti significano «e così via nello stesso modo» e chi legge deve sapere quale modo. Per una successione infinita serve una regola che dia ogni termine.

L'ordine dei termini fa parte della successione. Le successioni 1, 2, 3 e 3, 2, 1 hanno gli stessi numeri, ma sono successioni diverse, perché i loro primi termini sono diversi. Un numero può anche ripetersi. La successione 1, 0, 1, 0, 1, 0, ... ha infiniti termini, ma solo due numeri diversi.

::: example ex:npt-kinds (Successioni di vari tipi)
1. I numeri dispari 1, 3, 5, 7, 9, ... sono una successione infinita con $a_1 = 1$ e $a_4 = 7$.
2. Le cifre decimali di $\frac17 = 0.142857142857\ldots$ formano la successione 1, 4, 2, 8, 5, 7, 1, 4, 2, ... Qui $a_7 = a_1 = 1$, e le sei cifre si ripetono sempre.
3. Sara scrive la temperatura più alta di ogni giorno di una settimana: 21, 23, 22, 19, 18, 20, 24. Questa è una successione finita di 7 termini. Non ha una regola, ma è pur sempre una successione.
4. I numeri primi 2, 3, 5, 7, 11, 13, ... formano una successione infinita. Nessuno conosce una formula semplice per i suoi termini, ma ogni termine è fisso: $a_6 = 13$, e $a_{100} = 541$.
:::

## Successioni da schemi

Molte successioni nascono da uno [[growing-pattern|schema che cresce]]. Ogni figura dello schema dà un termine: il numero di punti, tessere o bastoncini che contiene. La @fig:npt-triangles mostra i [[triangle-number|numeri triangolari]] di S8. Lo schema $n$ ha $n$ righe, con 1, 2, ..., $n$ punti, e i numeri dei punti formano la successione 1, 3, 6, 10, 15, ...

::: figure fig:npt-triangles {fig=s20-npt-triangles width=0.8}
I numeri triangolari. Ogni schema ha una riga in più rispetto allo schema precedente, e la nuova riga è un punto più lunga dell'ultima riga precedente. I punti sono 1, 3, 6, 10 e 15.
:::

Il disegno dà subito una regola di passo. Lo schema $n + 1$ è lo schema $n$ con una nuova riga di $n + 1$ punti, quindi $a_{n+1} = a_n + (n + 1)$. Con questa regola, $a_6 = 15 + 6 = 21$ e $a_7 = 21 + 7 = 28$. Il Capitolo 3 trova una formula per $a_n$ che non richiede termini precedenti (la @prop:gau-first-n).

## Una successione è una funzione

La @fig:npt-arrows disegna i quadrati come frecce dalle posizioni ai termini. Ogni posizione $n = 1, 2, 3, \dots$ riceve esattamente un termine $a_n$. Questa è la condizione di una [[function-machine|funzione]] in S17 (la @def:dom-function): un'uscita per ogni ingresso.

::: figure fig:npt-arrows {fig=s20-npt-arrows width=0.8}
La successione dei quadrati come funzione. Ogni posizione $n$ nella riga superiore invia una freccia al suo termine $a_n = n^2$ nella riga inferiore.
:::

Quindi una successione infinita è una funzione il cui dominio è l'insieme dei numeri interi $1, 2, 3, \dots$. Il termine $a_n$ è il valore di questa funzione in $n$. Scriviamo $a_n$ e non $a(n)$, ma il significato è lo stesso. Una successione finita di $k$ termini è una funzione con dominio $1, 2, \dots, k$.

Alcune successioni sono più facili da scrivere con un indice che parte da 0. Le potenze di 2 sono $1, 2, 4, 8, \dots$ e con $a_0 = 1$ si ottiene $a_n = 2^n$. Con $a_1 = 1$ si ottiene $a_n = 2^{n-1}$. Entrambe sono corrette. Specifica sempre da dove parte l'indice.

::: pitfall pit:npt-index (L'indice e il termine)
Tom legge «$a_3 = 10$» come «il termine 3 è alla posizione 10». È sbagliato. Il numero piccolo è la posizione, e il numero dopo il segno $=$ è il termine: il terzo termine è 10. Allo stesso modo, $a_{n+1}$ è il termine dopo $a_n$, e $a_{2n}$ è il termine alla posizione $2n$.
:::

::: check chk:npt-lists
1. Scrivi i primi cinque termini della successione dei multipli di 7. Quanto vale $a_4$?
2. Nella successione dei numeri primi, per quale $n$ vale $a_n = 11$?
3. 1, 2, 3, 4 e 4, 3, 2, 1 sono la stessa successione? Spiega perché.
4. Le potenze di 3 sono $1, 3, 9, 27, \dots$. Scrivi una formula per il termine alla posizione $n$, prima con l'indice da 0, poi con l'indice da 1.
:::
