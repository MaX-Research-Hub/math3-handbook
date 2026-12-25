---
title: Successioni e famiglie
source: content/F1-proofs/05-functions/06-sequences-families.md
source_hash: "9e2181db"
translator: agent
reviewed_by: ""
---

La lista $1, \tfrac12, \tfrac13, \tfrac14, \dots$ prosegue senza fine. Ha un primo termine, un secondo termine, un terzo termine, e così via. Conoscere la lista significa conoscere il suo termine numero $n$ per ogni $n$, e questa è una funzione. Questa sezione legge successioni, liste finite e famiglie indicizzate del Capitolo 4 come funzioni, e conta le funzioni tra due insiemi finiti.

## Successioni

::: definition def:sequence (Successione)
Una **successione** in un insieme $A$ è una funzione $a \colon \mathbb{N} \to A$. Scriviamo $a_n$ per il valore $a(n)$, il termine di indice $n$, e scriviamo la successione come $(a_n)$ oppure $(a_n)_{n \in \mathbb{N}}$.
:::

In questo libro $\mathbb{N} = \{0, 1, 2, \dots\}$ inizia da 0. Alcune successioni iniziano dall'indice 1, come $(\tfrac1n)_{n \geq 1}$. Una successione di questo tipo è una funzione su $\{1, 2, 3, \dots\}$, e nient'altro cambia.

::: example ex:fun-sequences (Successioni come funzioni)
1. La successione $a_n = \tfrac{1}{n + 1}$ è la funzione $n \mapsto \tfrac{1}{n + 1}$ da $\mathbb{N}$ a $\mathbb{R}$. I suoi termini sono $1$, $\tfrac12$, $\tfrac13$ e così via.
2. La successione $b_n = (-1)^n$ è una funzione da $\mathbb{N}$ a $\{-1, 1\}$. I suoi termini sono $1, -1, 1, -1, \dots$, e il suo codominio ha solo due elementi.
3. La successione di Fibonacci ha $F_0 = 0$, $F_1 = 1$ e $F_{n+2} = F_{n+1} + F_n$. I suoi termini sono $0, 1, 1, 2, 3, 5, 8$ e così via. La regola dà ogni termine a partire dai due termini che lo precedono. Il Capitolo 7 mostra che una regola di questo tipo definisce esattamente una funzione su $\mathbb{N}$.
:::

Il grafico di una successione è un insieme di punti separati $(n, a_n)$, uno sopra ogni numero naturale. La @fig:sequence-function lo mostra per il primo esempio. Non c'è alcuna curva tra i punti: la funzione non ha valore in $n = \tfrac12$.

::: figure fig:sequence-function {fig=f1-sequence-function width=0.65}
La successione $a_n = \tfrac{1}{n + 1}$ come funzione su $\mathbb{N}$. Il suo grafico è l'insieme dei punti $(n, a_n)$, e i valori tendono a 0 al crescere di $n$.
:::

Una successione può ripetere valori, come fa $(-1)^n$. Perciò una successione è diversa dall'insieme dei suoi valori. Le successioni $1, 2, 1, 2, \dots$ e $2, 1, 2, 1, \dots$ hanno lo stesso insieme dei valori $\{1, 2\}$, ma sono funzioni diverse, poiché i loro termini di indice 0 sono differenti.

## Liste finite e famiglie

Una lista $(x_1, x_2, \dots, x_n)$ di lunghezza $n$ in un insieme $A$ è una funzione da $\{1, 2, \dots, n\}$ ad $A$, con $x_i$ il valore in $i$. Due liste sono uguali quando hanno la stessa lunghezza e lo stesso elemento in ogni posizione, e questa è la regola della @prop:fun-equal-functions per le funzioni con dominio $\{1, \dots, n\}$. In particolare una coppia ordinata $(a, b)$ è una funzione su $\{1, 2\}$, e il prodotto cartesiano $A^n$ è l'insieme delle funzioni da $\{1, \dots, n\}$ ad $A$.

Le famiglie indicizzate della @def:indexed-union sono anch'esse funzioni. Una famiglia $(A_i)_{i \in I}$ di insiemi assegna un insieme $A_i$ a ogni indice $i$ dell'insieme $I$. Perciò è una funzione con dominio $I$, i cui valori sono insiemi. L'insieme degli indici può non essere $\mathbb{N}$, e nemmeno un insieme di numeri. Per esempio, possiamo usare gli Stati come indici per le loro capitali.

## Contare le funzioni

Quante funzioni ci sono da un insieme finito $A$ a un insieme finito $B$? Prendi $A = \{1, 2, 3\}$ e $B = \{a, b\}$. Una funzione sceglie un valore per 1, un valore per 2 e un valore per 3, e ogni scelta è $a$ oppure $b$. Perciò ci sono $2 \cdot 2 \cdot 2 = 8$ funzioni. Lo stesso conteggio dà la regola generale.

::: proposition prop:fun-count-functions (Il numero delle funzioni)
Se $\lvert A \rvert = m$ e $\lvert B \rvert = n$, allora ci sono $n^m$ funzioni da $A$ a $B$.
:::

::: proof
Scriviamo $A = \{a_1, \dots, a_m\}$ con gli $a_i$ tutti distinti. Una funzione $f \colon A \to B$ è la stessa cosa della lista $(f(a_1), \dots, f(a_m))$ dei suoi valori, per la @prop:fun-equal-functions. Ognuna delle $m$ posizioni della lista è uno degli $n$ elementi di $B$. Perciò ci sono $n \cdot n \cdots n = n^m$ liste, e $n^m$ funzioni.
:::

::: lean prop:fun-count-functions
:::

Per questa ragione l'insieme di tutte le funzioni da $A$ a $B$ si scrive spesso $B^A$. Il caso $m = 0$ dà $n^0 = 1$: esiste esattamente una funzione dall'insieme vuoto a $B$, la funzione vuota, il cui grafico è l'insieme vuoto. Con $A$ vuoto non c'è nulla da verificare.

La regola spiega anche il conteggio dei sottoinsiemi nella @prop:sets-power-set-size. Un sottoinsieme $S$ di $A$ dà la funzione $\chi_S \colon A \to \{0, 1\}$ con $\chi_S(a) = 1$ per $a \in S$ e $\chi_S(a) = 0$ per $a \notin S$. Questa è la funzione caratteristica di $S$. Sottoinsiemi diversi danno funzioni diverse, e ogni funzione $\chi \colon A \to \{0, 1\}$ proviene dal sottoinsieme $\chi^{-1}(\{1\})$. Perciò la regola $S \mapsto \chi_S$ è una biiezione da $\mathcal{P}(A)$ all'insieme delle funzioni da $A$ a $\{0, 1\}$. Quell'insieme ha $2^m$ elementi, e quindi $\mathcal{P}(A)$ ha $2^m$ elementi. I vertici del cubo nella @fig:power-set-cube sono queste funzioni, scritte come liste dei loro valori.

Possiamo anche contare le iniezioni. Un'iniezione da $\{a_1, \dots, a_m\}$ a $B$ ha $n$ scelte per $f(a_1)$, poi $n - 1$ scelte per $f(a_2)$, poiché deve evitare $f(a_1)$, e così via. Perciò ci sono $n (n - 1) \cdots (n - m + 1)$ iniezioni, e nessuna quando $m > n$, per il principio dei cassetti.

::: check chk:fun-sequences
1. Scrivi i primi cinque termini della successione $c_n = n^2 - n$, e stabilisci se la funzione $n \mapsto n^2 - n$ da $\mathbb{N}$ a $\mathbb{N}$ è iniettiva.
2. Quante funzioni ci sono da $\{1, 2\}$ a $\{a, b, c\}$? Quante di esse sono iniettive? Quante sono suriettive?
3. Quale sottoinsieme di $\{1, 2, 3, 4\}$ ha la funzione caratteristica con la lista dei valori $(0, 1, 1, 0)$?
:::
