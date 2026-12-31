---
title: I due significati di un coefficiente binomiale
source: content/D1-discrete-mathematics/03-binomial/01-two-meanings.md
source_hash: "c4985675"
translator: agent
reviewed_by: ""
---

Abbiamo incontrato il simbolo $\binom{n}{k}$ due volte. F1, Capitolo 7, lo ha definito con una regola: $\binom{n}{0} = 1$, $\binom{0}{k+1} = 0$, e la regola di Tartaglia
$$ \binom{n+1}{k+1} = \binom{n}{k} + \binom{n}{k+1} . $$ {#eq:bin-pascal-rule}
Il Capitolo 2 lo ha usato per un conteggio, il numero dei sottoinsiemi di $k$ elementi di un insieme di $n$ elementi, e ha trovato la formula $n!/(k!\,(n-k)!)$ per tale conteggio. Due definizioni di uno stesso simbolo sono sicure solo se danno gli stessi numeri. Questa sezione dimostra che è così, e la dimostrazione è un modello per il resto del capitolo.

## Regola e conteggio coincidono

::: theorem thm:choose-counts-subsets (I coefficienti binomiali contano sottoinsiemi)
Sia $A$ un insieme finito con $n$ elementi e sia $k \ge 0$ un intero. Il numero dei sottoinsiemi di $k$ elementi di $A$ è il coefficiente binomiale $\binom{n}{k}$ della regola di Tartaglia.
:::

::: proof
Scrivi $s(A, k)$ per il numero dei sottoinsiemi di cardinalità $k$ di $A$. Per la @prop:cnt-same-size, una biiezione $A \to B$ manda i sottoinsiemi di cardinalità $k$ di $A$ in corrispondenza biiettiva con i sottoinsiemi di cardinalità $k$ di $B$. Quindi $s(A, k)$ dipende solo da $n = \lvert A \rvert$, e possiamo scrivere $s(n, k)$. Dimostriamo che $s$ soddisfa le tre equazioni della regola; allora $s(n, k) = \binom{n}{k}$ per tutti gli $n$ e i $k$, per induzione su $n$.

Ogni insieme ha esattamente un sottoinsieme con 0 elementi, l'insieme vuoto, quindi $s(n, 0) = 1$. L'insieme vuoto non ha sottoinsiemi con $k + 1$ elementi, quindi $s(0, k + 1) = 0$.

Per la regola di Tartaglia, sia $A$ un insieme con $n + 1$ elementi e fissa uno di essi, $a$. Dividi i sottoinsiemi $(k+1)$-ari $S$ di $A$ in due classi. Se $a \notin S$, allora $S$ è un sottoinsieme $(k+1)$-ario di $A \setminus \{a\}$, un insieme con $n$ elementi; questi $S$ sono $s(n, k+1)$. Se $a \in S$, allora $S \setminus \{a\}$ è un sottoinsieme $k$-ario di $A \setminus \{a\}$, e l'applicazione $S \mapsto S \setminus \{a\}$ è una biiezione sui sottoinsiemi $k$-ari di $A \setminus \{a\}$, con inversa $T \mapsto T \cup \{a\}$. Questi $S$ sono $s(n, k)$. Le due classi sono disgiunte e coprono tutti i sottoinsiemi $(k+1)$-ari, quindi la regola della somma dà $s(n+1, k+1) = s(n, k) + s(n, k+1)$.
:::

::: lean thm:choose-counts-subsets
:::

F1, Capitolo 7, ha dimostrato lo stesso fatto per l'insieme $\{1, \dots, n\}$, con $n + 1$ come elemento fissato. La dimostrazione qui sopra vale per qualsiasi insieme finito, che è la forma che usiamo. L'idea della dimostrazione, fissare un elemento e chiedersi se un sottoinsieme lo contiene, è il primo strumento per le identità binomiali. La @fig:subset-layers la mostra per $n + 1 = 3$ e $a = 3$. Dei tre sottoinsiemi con 2 elementi, uno sta sulla faccia grigia ed evita 3, e due stanno sulla faccia colorata e contengono 3, quindi $\binom{3}{2} = \binom{2}{2} + \binom{2}{1}$.

Tre fatti seguono ora subito. Primo, il @thm:count-combinations del Capitolo 2 dà
$$ \binom{n}{k} = \frac{n^{\underline{k}}}{k!} = \frac{n!}{k!\,(n-k)!} \qquad (0 \le k \le n) , $$ {#eq:bin-factorial-formula}
una seconda dimostrazione della formula con i fattoriali di F1, Capitolo 7, mediante il conteggio invece che l'induzione. Secondo, per $k > n$ un insieme di $n$ elementi non ha sottoinsiemi di $k$ elementi, quindi $\binom{n}{k} = 0$. Terzo, i sottoinsiemi di un insieme di $n$ elementi si ripartiscono nelle classi di dimensione $0, 1, \dots, n$, per cui la regola della somma e il @thm:count-subsets danno la somma della riga $n$.

::: corollary cor:bin-row-sum (La somma di una riga)
Per ogni $n \ge 0$,
$$ \sum_{k=0}^{n} \binom{n}{k} = 2^n . $$
:::

::: lean cor:bin-row-sum
:::

Quindi la riga 4 ha somma 16, come si è trovato all'inizio. Nelle somme di questo capitolo, un indice che scorre su «tutti i $k$» scorre su tutti gli interi, e poni $\binom{n}{k} = 0$ per $k < 0$ e per $k > n$. Con questa convenzione la regola di Tartaglia @eq:bin-pascal-rule vale per tutti gli interi $k$, e molte somme non hanno bisogno di estremi.

## Tre modi di leggere un numero

Ogni significato di $\binom{n}{k}$ suggerisce il proprio tipo di dimostrazione.

1. Come conteggio, $\binom{n}{k}$ è il numero dei sottoinsiemi di $k$ elementi di un insieme di $n$ elementi, oppure dei cammini reticolari con $k$ passi E e $n - k$ passi N (@prop:sel-lattice-paths). Un'identità segue quando entrambi i membri contano lo stesso insieme.
2. Come regola, $\binom{n}{k}$ è una voce del triangolo di Tartaglia. Un'identità segue per induzione su $n$ con l'@eq:bin-pascal-rule.
3. Come coefficiente, $\binom{n}{k}$ è il coefficiente di $x^k$ in $(1 + x)^n$, per il teorema binomiale. Un'identità segue quando si confrontano i coefficienti o si sostituisce un valore per $x$.

Le tre letture sono equivalenti, quindi la scelta della dimostrazione è una questione di gusto e di intuito. Una dimostrazione per conteggio spesso spiega perché un'identità vale; una dimostrazione algebrica è spesso più breve e non richiede idee. Una buona abitudine è cercare entrambe.

::: example ex:bin-two-proofs (Un'identità, due dimostrazioni)
Mostriamo che $\binom{n}{2} + \binom{n+1}{2} = n^2$ per $n \ge 1$. Per via algebrica: $\frac{n(n-1)}{2} + \frac{(n+1)n}{2} = \frac{n(2n)}{2} = n^2$. Per conteggio: $n^2$ conta le coppie $(i, j)$ in $[n] \times [n]$. Quelle con $i < j$ sono i sottoinsiemi di 2 elementi di $[n]$, e sono $\binom{n}{2}$. Quelle con $i \ge j$ corrispondono ai sottoinsiemi di 2 elementi $\{j, i + 1\}$ di $[n + 1]$, poiché $j < i + 1$, e questa applicazione è una biiezione; quindi ce ne sono $\binom{n+1}{2}$.
:::

Un programma costruisce le righe secondo la regola, con sole addizioni, come in F1, Capitolo 7:

```go file=examples/D1/binomial/binomial.go region=pascal
rows := make([][]uint64, n+1)
for m := 0; m <= n; m++ {
    row := make([]uint64, m+1)
    row[0], row[m] = 1, 1
    for k := 1; k < m; k++ {
        row[k] = rows[m-1][k-1] + rows[m-1][k] // Pascal's rule
    }
    rows[m] = row
}
return rows
```

I test di `examples/D1/binomial` confrontano ogni voce fino alla riga 60 con la formula fattoriale, calcolata con numeri interi grandi. Controllano anche la simmetria di ogni riga e le somme di riga $2^n$, e le identità delle due sezioni successive.

::: check chk:bin-meanings
1. Usa il @thm:choose-counts-subsets per spiegare perché $\binom{5}{2} = \binom{4}{1} + \binom{4}{2}$, con $A = \{1, \dots, 5\}$ e $a = 5$.
2. Quanti sottoinsiemi di $\{1, \dots, 10\}$ hanno al più 2 elementi?
3. Leggi $\binom{6}{2}$ nei tre modi: come conteggio di sottoinsiemi, come conteggio di cammini e come coefficiente.
:::
