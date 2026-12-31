---
title: Esercizi
source: content/D1-discrete-mathematics/16-asymptotics/exercises.md
source_hash: "04c8b800"
translator: agent
reviewed_by: ""
---

::: exercise exr:asy-order {level=1}
Metti le seguenti funzioni in ordine di crescita, dalla più lenta alla più veloce. Giustifica ogni passaggio con la @prop:growth-hierarchy e il @thm:big-o-rules.
$$ n \log_2 n, \quad 10^6 n, \quad 2^{n/2}, \quad (\log_2 n)^{10}, \quad n^{3/2}, \quad 3^n, \quad \frac{n^2}{\log_2 n}, \quad n! $$
:::

::: exercise exr:asy-constants {level=1}
Dimostra ogni enunciato con costanti esplicite $C$ (o $c$) e $n_0$.

1. $5n^3 - 2n^2 + 100 = O(n^3)$.
2. $n^2 - 10 n = \Omega(n^2)$.
3. $\sqrt{n} + \log_2 n = O(\sqrt{n})$. (Mostra prima che $\log_2 n \le \sqrt{n}$ per $n \ge 64$.)
4. $(n + 1)^5 = \Theta(n^5)$.
5. $2^{n+10} = O(2^n)$, ma $4^n$ non è $O(2^n)$.
:::

::: exercise exr:asy-count-loops {level=1}
Conta esattamente le esecuzioni della riga più interna di ciascun programma, come funzione di $n$, e da' il risultato con $\Theta$.

```text
(a) for i = 1, ..., n:
        for j = 1, ..., i:
            for k = 1, ..., j:
                count
(b) m = n
    while m > 1:
        m = floor(m / 2)
        count
(c) for i = 1, ..., n:
        j = 1
        while j < i:
            j = 2 * j
            count
```

Per (c), basta una stima $O(n \log n)$; poi mostra che è anche $\Omega(n \log n)$.
:::

::: exercise exr:asy-dijkstra-run {level=1}
Esegui l'algoritmo di Dijkstra da $s$ sul grafo con vertici $s, a, b, c, d$ e pesi $w(sa) = 7$, $w(sb) = 2$, $w(sc) = 6$, $w(ab) = 3$, $w(bc) = 4$, $w(ad) = 2$, $w(cd) = 5$. Elenca i vertici nell'ordine in cui vengono conclusi, con $D$ e $P$ per ciascuno, e disegna l'albero dei cammini minimi.
:::

::: exercise exr:asy-big-o-rules {level=1}
Dimostra il @thm:big-o-rules dalla @def:big-o. Parti dalle costanti $C_1, n_1$ per $f_1$ e $C_2, n_2$ per $f_2$, e usa $N = \max(n_1, n_2)$. Nella regola 1, perché la costante $|a|$ non è sempre sufficiente?
:::

::: exercise exr:asy-binary-cost {level=2}
Sia $R(n)$ il numero massimo di giri che la ricerca binaria esegue su una lista ordinata di lunghezza $n$.

1. Mostra che una ricerca di un numero $x < a_0$ richiede esattamente $\lfloor \log_2 n \rfloor + 1$ giri. Quindi $R(n) = \lfloor \log_2 n \rfloor + 1$, e la stima della @prop:asy-binary-search è esatta.
2. Sia $n = 2^k - 1$. Mostra che ogni ricerca di un numero non presente nella lista richiede esattamente $k$ giri.
3. Per $n = 16$, quanti giri richiede una ricerca di un numero $x$ maggiore di tutti gli elementi? Spiega perché le due parti si comportano diversamente.
:::

::: exercise exr:asy-insertion-invariant {level=2}
Considera il passaggio dell'ordinamento per inserimento per un $i$ fissato, e siano $b_0 \le b_1 \le \dots \le b_{i-1}$ i valori di $a_0, \dots, a_{i-1}$ prima del passaggio. Dimostra che il ciclo interno delle righe 3 e 4 ha l'invariante: prima di ogni test della riga 3,

- $a_0, \dots, a_{j-1}$ sono $b_0, \dots, b_{j-1}$,
- $a_{j+1}, \dots, a_i$ sono $b_j, \dots, b_{i-1}$, e ciascuno di essi è maggiore di $x$.

Deduci che, quando il ciclo si ferma, tutti gli $a_0, \dots, a_{j-1}$ sono al più $x$, e che la riga 5 rende ordinata la lista $a_0, \dots, a_i$. Perché il ciclo interno si ferma?
:::

::: exercise exr:asy-merge-proof {level=2}
Dimostra il @lem:asy-merge. Mostra che il ciclo conserva questo invariante: l'output è ordinato, e il suo ultimo elemento è al più $x_i$ (se $i < p$) e al più $y_j$ (se $j < q$). Poi conta i confronti.
:::

::: exercise exr:asy-merge-count {level=2}
1. Mostra che fondere liste ordinate di lunghezze $p$ e $q$ richiede almeno $\min(p, q)$ confronti, e trova liste per cui ne servono esattamente $\min(p, q)$.
2. Deduci che l'ordinamento per fusione esegue almeno $\frac{n}{2} \log_2 n$ confronti su ogni lista di lunghezza $n = 2^k$. Quindi il suo numero di confronti è $\Theta(n \log n)$ per ogni input, non solo nel caso peggiore.
3. Trova una lista di lunghezza 4 su cui l'ordinamento per fusione esegue 5 confronti, e una su cui ne esegue 4.
:::

::: exercise exr:asy-harmonic {level=2}
1. Mostra che $\frac{1}{2} \le H_{2n} - H_n \le 1$ per $n \ge 1$, confrontando ogni termine con $1/(2n)$ e $1/n$.
2. Usa la @prop:harmonic-log per mostrare che $H_n \ge 10$ per $n \ge 22\,026$, e che $H_n < 10$ per $n \le 8103$. Usa $e^9 \approx 8103.1$ e $e^{10} \approx 22\,026.5$.
3. Un programma esegue `for k = 1, ..., n: for j = k, 2k, 3k, ... fino a n: count`. Mostra che il conteggio è $\sum_{k=1}^{n} \lfloor n/k \rfloor$, e che questo è $\Theta(n \log n)$.
:::

::: exercise exr:asy-master-apply {level=2}
Risolvi ogni ricorrenza con il @thm:master-theorem, per $n$ potenza di $b$, oppure spiega perché il teorema non si applica.

1. $T(n) = 3 T(n/3) + n$.
2. $T(n) = 2 T(n/4) + 1$.
3. $T(n) = 2 T(n/4) + \sqrt{n}$.
4. $T(n) = 16 T(n/4) + n$.
5. $T(n) = 2 T(n/2) + n^3$.
6. $T(n) = T(n - 1) + n$.

Per la parte 3, l'esponente $d = 1/2$ non è intero; verifica che la dimostrazione del teorema funziona comunque.
:::

::: exercise exr:asy-dijkstra-negative {level=2}
1. Nel grafo del @pit:asy-negative-weights, aggiungi 2 a ogni peso, in modo che tutti i pesi siano non negativi. Trova i cammini minimi da $s$ nel nuovo grafo. Sono cammini minimi nel grafo originale?
2. Mostra con un esempio che aggiungere la stessa costante a tutti i pesi può cambiare quale cammino da $s$ a $t$ è il più breve, anche quando tutti i pesi sono positivi.
3. Mostra che l'algoritmo di Dijkstra conclude i vertici nell'ordine delle loro distanze: se $u$ viene concluso prima di $v$, allora $d_w(s, u) \le d_w(s, v)$.
:::

::: exercise exr:asy-growth-proof {level=2}
Dimostra la @prop:growth-hierarchy.
1. Scrivi $c = 1 + h$ con $h > 0$, e stima $c^n$ dal basso con il termine $\binom{n}{k+1} h^{k+1}$ dello sviluppo binomiale.
2. Per un intero $m \ge 2c$, confronta $c^n / n!$ con $(1/2)^{n-m}$.
3. Poni $m = \lfloor \log_2 n \rfloor$ e usa la parte 1 con $c = 2$.

Poi mostra che ogni funzione della lista cresce più velocemente della precedente.
:::

::: exercise exr:asy-master-all-n {level=2}
Dimostra il @cor:asy-master-all-n. Sia $g$ la funzione della conclusione, e trova una costante $M$ tale che $g(bn) \le M g(n)$ per $n \ge b$. Poi confronta $T(n)$ con $T(b^k)$ e $T(b^{k+1})$, dove $b^k \le n < b^{k+1}$.
:::

::: exercise exr:asy-dijkstra-invariant {level=2}
Completa la dimostrazione del @thm:dijkstra-correct.
1. Mostra che (I3) vale dopo il passaggio in cui $u$ viene aggiunto a $F$. Prendi una $(F \cup \{u\})$-passeggiata minima $W$ da $s$ a $v$, e considera il vertice che precede $v$ su $W$.
2. Mostra che $D(v) = d_w(s, v)$ per ogni vertice $v$ quando il ciclo si ferma, e che la passeggiata che risale da $v$ lungo $P$ raggiunge $s$ e dà un cammino minimo.
:::

::: exercise exr:asy-timing {level=2 compute=true}
Il test `TestTiming` in `examples/D1/sorting` misura il tempo di entrambi gli ordinamenti su liste casuali. Esegui con `go test -run TestTiming -v ./D1/sorting` sul tuo computer.

1. Registra i tempi e adatta gli esponenti con `FitExponent`. Confrontali con le pendenze 2,09 e 0,98 della @fig:timing-plot.
2. Dal tuo tempo per l'ordinamento per inserimento con $n = 128\,000$, prevedi il tempo per $n = 10^6$ con la crescita $n^2$. Poi misuralo. Il nostro server ha impiegato 6 minuti e 54 secondi. Che cosa potrebbe causare una differenza tra previsione e misura?
3. Cambia l'input in una lista in ordine crescente, e in una lista in ordine decrescente, e misura di nuovo entrambi gli ordinamenti. Spiega i risultati con la @prop:asy-insertion-cost.
:::

::: exercise exr:asy-lean {level=2 lean=true}
La libreria di Lean definisce l'ordinamento per fusione sulle liste come `List.mergeSort`, che prende una lista e una funzione di confronto `le : α → α → Bool`. Dimostra che l'ordinamento per fusione su numeri naturali ordina una lista e ne conserva gli elementi:

```lean
example (l : List ℕ) :
    (l.mergeSort fun x y => decide (x ≤ y)).SortedLE ∧
    (l.mergeSort fun x y => decide (x ≤ y)).Perm l := by
  sorry
```

Usa `List.sortedLE_mergeSort` e `List.mergeSort_perm`. Poi valuta `#eval [5, 2, 4, 6, 1, 3].mergeSort (fun x y => decide (x ≤ y))`. Quale parte del @thm:merge-sort-correct afferma ciascuno dei due fatti della libreria?
:::

::: lean exr:asy-lean
:::

::: exercise exr:asy-master-general {level=3}
Siano $a \ge 1$ e $b \ge 2$ interi e $d \ge 0$ un numero reale. Sia $T(1) \ge 0$ e $T(n) = a \, T(n/b) + f(n)$ per le potenze $n$ di $b$, dove $c_1 n^d \le f(n) \le c_2 n^d$ per ogni $n \ge 1$, con costanti $0 < c_1 \le c_2$. Dimostra che le tre conclusioni del @thm:master-theorem valgono ancora. (Confronta $T$ con le soluzioni $T_1$ e $T_2$ delle ricorrenze con $f$ sostituita da $c_1 n^d$ e da $c_2 n^d$.)
:::

::: exercise exr:asy-sorting-average {level=3}
1. Considera un albero binario con $N \ge 1$ foglie, e sia $S$ la somma delle profondità delle sue foglie. Dimostra che $S \ge N \log_2 N$. (Procedi per induzione sul numero di vertici dell'albero. Se la radice ha sottoalberi con $N_1$ e $N_2$ foglie, allora $S = S_1 + S_2 + N$. Usa che $x \log_2 x + (N - x) \log_2 (N - x) \ge N \log_2 (N/2)$ per $0 < x < N$, che segue dalla convessità di $x \log_2 x$.)
2. Deduci che ogni ordinamento per confronti esegue in media almeno $\log_2 n!$ confronti sugli $n!$ ordini di $n$ numeri distinti, quindi $\Omega(n \log n)$ in media.
3. Per $n = 3$, la stima è $\log_2 6 \approx 2.58$. Trova il numero medio di confronti dell'ordinamento per inserimento sui 6 ordini, usando la @fig:decision-tree.
:::

::: exercise exr:asy-akra-bazzi {level=4}
Il teorema di Akra e Bazzi [@akra1998] risolve ricorrenze con parti di dimensioni diverse. In una forma semplice: sia $T(n) = \sum_{i=1}^{k} a_i \, T(b_i n) + g(n)$ con $a_i > 0$, $0 < b_i < 1$ e $g(n) = \Theta(n^d)$, $d \ge 0$, con opportuni arrotondamenti e valori iniziali. Sia $p$ il numero reale tale che $\sum_i a_i b_i^p = 1$. Allora
$$ T(n) = \Theta\Bigl( n^p \Bigl( 1 + \int_1^n \frac{g(u)}{u^{p+1}} \, du \Bigr) \Bigr) . $$

1. Mostra che il teorema master, per $k = 1$, $a_1 = a$ e $b_1 = 1/b$, è un caso particolare: calcola $p$ e l'integrale nei tre casi.
2. Applica il teorema a $T(n) = T(n/3) + T(2n/3) + n$. Mostra che $p = 1$, e deduci $T(n) = \Theta(n \log n)$.
3. Senza il teorema, dimostra $T(n) = O(n \log n)$ per questa ricorrenza per induzione forte, nella versione $T(n) = T(\lfloor n/3 \rfloor) + T(n - \lfloor n/3 \rfloor) + n$ con $T(1) = T(2) = 1$. Prova la stima $T(n) \le C n \log_2 n$ per $n \ge 2$. Verificalo direttamente per $n \le 7$, e per $n \ge 8$ usa $\lfloor n/3 \rfloor \ge 2$ e $n - \lfloor n/3 \rfloor \le 3n/4$. Quali valori di $C$ funzionano?
4. Disegna l'albero delle chiamate di $T(n)$ fino alla profondità 3, con il lavoro di ogni livello. Perché ogni livello esegue al massimo $n$ unità di lavoro, e perché ci sono circa $\log_{3/2} n$ livelli?
:::

## Parliamone

- La tabella della @sec:comparing-growth mostra che $2^n$ passi sono inutili per $n = 100$ su qualsiasi macchina. Discuti se un computer più veloce o un algoritmo migliore sia più utile, con l'ordinamento per inserimento e l'ordinamento per fusione come esempi.
- Il caso peggiore è una garanzia, ma la maggior parte degli input non è il caso peggiore. Discuti quando il caso medio è la misura migliore, e perché richiede una probabilità sugli input.
- La maggior parte dei ricercatori crede che P non sia NP, ma nessuno lo ha dimostrato. Discuti che cosa significa per un settore della matematica accettare una congettura come ipotesi di lavoro, e che cosa potrebbe cambiare se fosse falsa.
