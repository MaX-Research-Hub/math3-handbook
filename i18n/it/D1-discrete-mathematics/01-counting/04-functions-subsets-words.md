---
title: Funzioni, sottoinsiemi e parole
source: content/D1-discrete-mathematics/01-counting/04-functions-subsets-words.md
source_hash: "7589f558"
translator: agent
reviewed_by: ""
---

Il lucchetto di una bicicletta ha tre dischi, ognuno con le cifre da 0 a 9. Una combinazione del lucchetto è una lista di tre cifre, come 0 4 7, e la regola del prodotto dà $10^3 = 1000$ combinazioni. Le cifre possono ripetersi e il loro ordine conta: 0 4 7 e 7 4 0 aprono lucchetti diversi. Liste di questo genere appaiono ovunque nel conteggio, quindi ricevono un nome.

::: definition def:word (Parola)
Sia $A$ un insieme finito, l'[alfabeto]{.idx}, e sia $k \ge 0$ un intero. Una **parola** di lunghezza $k$ su $A$ è una lista $(a_1, a_2, \dots, a_k)$ di elementi di $A$, scritta $a_1a_2 \cdots a_k$. L'insieme di queste parole è $A^k$. Per $k = 0$ c'è una sola parola, la [parola vuota]{.idx}.
:::

::: lean def:word
:::

Le combinazioni del lucchetto sono le parole di lunghezza 3 su $\{0, 1, \dots, 9\}$. Le [parole binarie]{.idx} di lunghezza 3 sono le parole su $\{0, 1\}$: 000, 001, 010, 011, 100, 101, 110, 111. Una stringa di DNA è una parola su $\{\mathrm{A}, \mathrm{C}, \mathrm{G}, \mathrm{T}\}$. Un controesempio: l'insieme $\{0, 4, 7\}$ non è una parola, poiché non ha un ordine, e $\{0, 4, 7\} = \{7, 4, 0\}$.

Una parola $a_1 \cdots a_k$ è la stessa cosa di una funzione da $[k]$ a $A$, cioè $i \mapsto a_i$, nello stesso modo in cui F1, Capitolo 5, legge una successione. Quindi contare le parole è un caso di conteggio di funzioni.

## Conteggio delle funzioni

La @fig:function-arrows disegna tutte le funzioni da $\{1, 2\}$ a $\{a, b, c\}$. Ciascuna manda 1 da qualche parte e 2 da qualche parte. Scrivi la funzione come la parola $f(1)f(2)$. Le nove parole $aa, ab, \dots, cc$ sono tutte le parole di lunghezza 2 su $\{a, b, c\}$, e sono $3 \cdot 3 = 9$.

::: figure fig:function-arrows {fig=d1-function-arrows width=0.95}
Le nove funzioni da $\{1, 2\}$ a $\{a, b, c\}$, ciascuna nominata dalla sua parola $f(1)f(2)$. L'elemento 1 ha tre destinazioni possibili, e per ciascuna di esse l'elemento 2 ha tre destinazioni possibili.
:::

::: theorem thm:count-functions (Conteggio delle funzioni)
Siano $A$ e $B$ insiemi finiti con $\lvert A \rvert = m$ e $\lvert B \rvert = n$. L'insieme $B^A$ di tutte le funzioni da $A$ a $B$ ha $n^m$ elementi. In particolare $\lvert A^k \rvert = \lvert A \rvert^k$.
:::

::: proof
Elenca gli elementi di $A$ come $a_1, \dots, a_m$. Una funzione $f \colon A \to B$ dà la lista $(f(a_1), \dots, f(a_m))$, e ogni lista $(b_1, \dots, b_m)$ di elementi di $B$ proviene da una sola funzione, quella con $f(a_i) = b_i$. Quindi $f \mapsto (f(a_1), \dots, f(a_m))$ è una biiezione da $B^A$ all'insieme delle liste di lunghezza $m$ su $B$. Ciascuna posizione della lista ha $n$ opzioni, qualunque cosa contengano le altre posizioni, quindi la regola del prodotto (@thm:product-rule) conta $n^m$ liste. La @prop:cnt-same-size dà $\lvert B^A \rvert = n^m$. Le parole di lunghezza $k$ su $A$ sono le funzioni da $[k]$ ad $A$, quindi $\lvert A^k \rvert = \lvert A \rvert^k$.
:::

::: lean thm:count-functions
:::

Il teorema spiega la notazione $B^A$: la sua cardinalità è $\lvert B \rvert^{\lvert A \rvert}$. Attenzione alla direzione: la base è la cardinalità dell'arrivo. Una funzione da un insieme di 3 elementi a un insieme di 4 elementi fa 3 scelte con 4 opzioni ciascuna, quindi ci sono $4^3 = 64$ funzioni di questo tipo, mentre nella direzione opposta ci sono $3^4 = 81$ funzioni.

I casi piccoli seguono la stessa regola. Se $A = \varnothing$ c'è esattamente una funzione da $A$ a $B$, la funzione vuota, e $n^0 = 1$. Se $A$ non è vuoto e $B = \varnothing$, non c'è nessuna funzione, e $0^m = 0$ per $m \ge 1$. Il caso $A = B = \varnothing$ ha una funzione, ed è per questo che nel conteggio si pone $0^0 = 1$.

## Conteggio dei sottoinsiemi

Ogni sottoinsieme $S$ di un insieme $A$ risponde a una domanda sì o no per ogni elemento: sta in $S$? Scrivi 1 per sì e 0 per no. Per $A = [3]$, il sottoinsieme $\{1, 3\}$ diventa la parola 101, e l'insieme vuoto diventa 000. La @fig:subsets-bits elenca tutti gli otto sottoinsiemi di $[3]$ con le loro parole.

::: figure fig:subsets-bits {fig=d1-subsets-bits width=0.7}
Gli otto sottoinsiemi di $\{1, 2, 3\}$ e le loro parole binarie. La posizione $i$ della parola è 1, una cella piena, esattamente quando $i$ appartiene al sottoinsieme. Le righe seguono i numeri binari da 0 a 7 letti da destra a sinistra, l'ordine dell'@alg:enumerate-subsets.
:::

La regola «1 se sta in $S$, 0 se non ci sta» è la [funzione indicatrice]{.idx} di $S$, la funzione $\chi_S \colon A \to \{0, 1\}$ con $\chi_S(x) = 1$ per $x \in S$ e $\chi_S(x) = 0$ per $x \notin S$.

::: theorem thm:count-subsets (Conteggio dei sottoinsiemi)
Sia $A$ un insieme finito con $n$ elementi. Il suo [[power-set|insieme delle parti]] $\mathcal{P}(A)$ ha $2^n$ elementi.
:::

::: proof
L'applicazione $S \mapsto \chi_S$ manda ogni sottoinsieme di $A$ in una funzione da $A$ a $\{0, 1\}$. È una biiezione. La sua inversa manda una funzione $g \colon A \to \{0, 1\}$ nel sottoinsieme $\{x \in A : g(x) = 1\}$, e le due applicazioni si annullano a vicenda: il sottoinsieme di $\chi_S$ è $S$, e l'indicatrice di $\{x : g(x) = 1\}$ è $g$. Per il @thm:count-functions ci sono $2^n$ funzioni da $A$ a $\{0, 1\}$, quindi $\lvert \mathcal{P}(A) \rvert = 2^n$ per la @prop:cnt-same-size.
:::

::: lean thm:count-subsets
:::

Le condizioni sui sottoinsiemi si trasformano spesso in posizioni fisse della parola. I sottoinsiemi di $[10]$ che contengono 1 e non contengono 2 sono le parole che iniziano con 10. Le altre 8 posizioni sono libere, quindi ci sono $2^8 = 256$ sottoinsiemi di questo tipo.

## Elencarli con un programma

La dimostrazione del @thm:count-subsets è anche un metodo per elencare i sottoinsiemi. Scorri i numeri da 0 a $2^n - 1$ e leggi ciascuno in binario: il bit $i$ dice se l'elemento $i + 1$ sta nel sottoinsieme.

::: algorithm alg:enumerate-subsets (Tutti i sottoinsiemi di $[n]$)
1. per ogni intero $\mathit{mask}$ da 0 a $2^n - 1$:
2. $\quad S \gets \varnothing$
3. $\quad$ per $i$ da 0 a $n - 1$: se il bit $i$ di $\mathit{mask}$ è 1, aggiungi $i + 1$ a $S$
4. $\quad$ restituisci $S$
:::

::: lean alg:enumerate-subsets
:::

```go file=examples/D1/enumerate/enumerate.go region=subsets
for mask := 0; mask < 1<<n; mask++ {
    s := []int{}
    for i := 0; i < n; i++ {
        if mask&(1<<i) != 0 { // bit i stands for the element i + 1
            s = append(s, i+1)
        }
    }
    all = append(all, s)
}
```

Per le parole su un alfabeto con $m$ lettere, pensa a un contachilometri con $k$ dischi. Ogni passo fa avanzare di una lettera l'ultimo disco. Quando un disco supera la sua ultima lettera, torna alla prima, e il disco alla sua sinistra avanza di una. L'elenco finisce quando tutti i dischi tornano insieme alla prima lettera.

::: algorithm alg:cnt-enumerate-words (Tutte le parole di lunghezza $k$)
1. imposta ciascuno dei $k$ dischi sulla prima lettera
2. ripeti:
3. $\quad$ restituisci la parola sui dischi
4. $\quad$ da destra, riporta alla prima lettera ogni disco che mostra l'ultima
5. $\quad$ se non resta nessun disco, fermati; altrimenti fai avanzare il disco successivo di una lettera
:::

::: lean alg:cnt-enumerate-words
:::

```go file=examples/D1/enumerate/enumerate.go region=words
for {
    for i, j := range idx {
        w[i] = alphabet[j]
    }
    all = append(all, string(w))
    i := k - 1
    for i >= 0 && idx[i] == m-1 {
        idx[i] = 0 // this wheel turns over to the first letter
        i--
    }
    if i < 0 {
        return all // every wheel turned over: the list is complete
    }
    idx[i]++
}
```

I test in `examples/D1/enumerate/` verificano i conteggi $2^n$ e $m^k$ per casi piccoli, e controllano che nessun sottoinsieme e nessuna parola appaia due volte. Un elenco di tutti i sottoinsiemi è pratico solo per $n$ piccolo: per $n = 30$ ce ne sono più di $10^9$, e per $n = 300$ il numero $2^{300}$ è maggiore di $10^{90}$. Il conteggio è il modo di sapere quanti oggetti ci sono senza un elenco.

::: pitfall pit:cnt-direction (La base e l'esponente)
Il numero di funzioni da $A$ a $B$ è $\lvert B \rvert^{\lvert A \rvert}$. Una prova rapida rivela lo scambio: se $\lvert A \rvert = 1$, una funzione è la scelta di un elemento di $B$, quindi il conteggio deve essere $\lvert B \rvert$.
:::

::: pitfall pit:cnt-set-or-word (Insiemi e parole)
Il sottoinsieme $\{1, 2\}$ e il sottoinsieme $\{2, 1\}$ sono uguali, ma le parole 12 e 21 sono diverse. Le parole di lunghezza 2 su $[3]$ sono 9, i sottoinsiemi di $[3]$ con 2 elementi sono 3. Prima di contare, stabilisci se l'ordine e le ripetizioni contano.
:::

::: check chk:cnt-functions
1. Quante funzioni vanno da un insieme di 3 elementi a un insieme di 4 elementi? Quante vanno nella direzione opposta?
2. Quanti sottoinsiemi di $[6]$ non contengono né 1 né 6?
3. Quante parole di lunghezza 5 su $\{a, b, c\}$ iniziano e finiscono con $a$?
:::
