---
title: Esercizi
source: content/D1-discrete-mathematics/09-graphs/exercises.md
source_hash: "7429a80b"
translator: agent
reviewed_by: ""
---

::: exercise exr:graph-degrees {level=1}
Un grafo ha i vertici $a, b, c, d, e, f$ e gli archi $ab$, $ac$, $bc$, $bd$, $cd$, $de$, $ef$.

1. Trova il grado di ogni vertice, la sequenza dei gradi, $\delta(G)$ e $\Delta(G)$.
2. Verifica il @thm:handshake per questo grafo.
3. Quali vertici hanno grado dispari? Controlla che il loro numero sia pari.
:::

::: exercise exr:graph-complement-count {level=1}
Un grafo $G$ ha 8 vertici e 11 archi, e la sua sequenza dei gradi è $(4, 4, 3, 3, 3, 2, 2, 1)$.

1. Quanti archi ha $\overline{G}$?
2. Qual è la sequenza dei gradi di $\overline{G}$?
3. Può $G$ essere isomorfo a $\overline{G}$?
:::

::: exercise exr:graph-special-counts {level=1}
Per ciascun grafo, indica il numero di vertici, il numero di archi e il grado di ogni vertice: $K_n$, $P_n$, $C_n$, $K_{p,q}$, $Q_d$ e il grafo di Petersen. Quali di essi sono regolari?
:::

::: exercise exr:graph-iso-small {level=1}
Decidi per ciascuna coppia se i grafi sono isomorfi. Da' un isomorfismo oppure un invariante che differisce.

1. $C_4$ e $K_{1,3}$.
2. $C_4$ e $K_{2,2}$.
3. $C_6$ e due triangoli disgiunti, ciascuno con i propri tre vertici.
4. $K_4$ privato di un arco, e $C_4$ con una diagonale.
:::

::: exercise exr:graph-adjacency-matrix {level=1}
1. Scrivi le liste di adiacenza e la matrice di adiacenza di $K_{1,3}$, con il vertice 1 al centro.
2. Un grafo su $\{1, 2, 3, 4, 5\}$ ha la matrice di adiacenza con le righe $01001$, $10100$, $01010$, $00101$, $10010$. Disegnalo e di' come si chiama.
:::

::: exercise exr:graph-no-3331 {level=2}
1. Dimostra che nessun grafo ha sequenza dei gradi $(3, 3, 3, 1)$.
2. Dimostra che nessun grafo ha sequenza dei gradi $(5, 5, 4, 3, 2, 1)$.
3. Esiste un multigrafo con i gradi $3, 3, 3, 1$?
:::

::: exercise exr:graph-labelled-count {level=2}
1. Quanti grafi sull'insieme dei vertici $\{1, \dots, n\}$ hanno esattamente $m$ archi?
2. Usa la parte 1 per dare una seconda dimostrazione della @prop:graph-count-labelled.
3. Quanti grafi su $\{1, \dots, 5\}$ hanno esattamente 5 archi? Quanti di essi sono cicli $C_5$?
:::

::: exercise exr:graph-same-degree {level=2}
Sia $G$ un grafo con $n \ge 2$ vertici.

1. Dimostra che due vertici di $G$ hanno lo stesso grado. (Suggerimento: i gradi appartengono a $\{0, \dots, n - 1\}$, ma 0 e $n - 1$ non possono comparire entrambi.)
2. Per ogni $n \ge 2$, trova un grafo in cui esattamente due vertici hanno lo stesso grado.
:::

::: exercise exr:graph-bipartite-edges {level=2}
1. Dimostra che un grafo bipartito con $n$ vertici ha al massimo $n^2 / 4$ archi.
2. Per quali grafi vale l'uguaglianza?
:::

::: exercise exr:graph-regular-exists {level=2}
Sia $0 \le r \le n - 1$. Dimostra che esiste un grafo $r$-regolare su $n$ vertici esattamente quando $nr$ è pari. (Suggerimento: disponi i vertici lungo una circonferenza e collega ogni vertice ai più vicini.)
:::

::: exercise exr:graph-petersen {level=2}
Usa la @def:graph-petersen.

1. Dimostra che il grafo di Petersen ha 10 vertici e 15 archi ed è 3-regolare.
2. Dimostra che non contiene triangoli.
3. Dimostra che due vertici non adiacenti hanno esattamente un vicino comune. Deduci che il grafo non contiene cicli $C_4$ come sottografo.
:::

::: exercise exr:graph-triangle-six {level=3}
Sia $G$ un grafo su 6 vertici.

1. Dimostra che $G$ o $\overline{G}$ contiene un triangolo. (Suggerimento: un vertice $v$ ha in tutto 5 vicini, tra $G$ e $\overline{G}$, quindi ne ha almeno 3 in uno dei due.)
2. Da' un grafo su 5 vertici tale che né il grafo né il suo complementare contengano un triangolo.
:::

::: exercise exr:graph-self-complementary {level=3}
Un grafo è autocomplementare quando $G \cong \overline{G}$.

1. Dimostra che un grafo autocomplementare su $n$ vertici ha $n(n-1)/4$ archi, e deduci che $n \equiv 0$ oppure $1 \pmod 4$.
2. Trova un grafo autocomplementare su 4 vertici e uno su 5 vertici.
3. Trova un grafo autocomplementare su 8 vertici. (Suggerimento: sostituisci ogni vertice di $P_4$ con due vertici.)
:::

::: exercise exr:graph-hypercube {level=3}
Sia $d \ge 1$.

1. Dimostra che $Q_d$ è bipartito, con le parole con un numero pari di 1 da un lato.
2. Dimostra che due vertici distinti di $Q_d$ hanno 0 oppure 2 vicini comuni.
3. Conta i cicli $C_4$ in $Q_d$.
:::

::: exercise exr:graph-unlabelled-four {level=3}
1. Disegna gli 11 grafi su 4 vertici a meno di isomorfismo, ordinati per numero di archi.
2. Accoppia ogni grafo con il suo complementare. Quali di essi sono autocomplementari?
3. Per ciascuno degli 11 grafi, conta i grafi etichettati su $\{1, 2, 3, 4\}$ nella sua classe, e verifica che la somma dia $2^6$.
:::

::: exercise exr:graph-havel-hakimi-compute {level=3 compute=true}
Una lista $d_1 \ge \dots \ge d_n \ge 0$ di interi è una sequenza dei gradi candidata quando ogni $d_i \le n - 1$.

1. Usa `IsGraphic` in `examples/D1/havelhakimi` per contare i candidati grafici per $n = 1, \dots, 9$.
2. Conta i candidati con somma pari. Quale frazione di essi è grafica per $n = 9$?
3. Verifica a mano i tuoi conteggi per $n \le 4$, con gli 11 grafi dell'@exr:graph-unlabelled-four.
:::

::: exercise exr:graph-erdos-gallai {level=4}
Siano $d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ interi con somma pari. Erdős e Gallai dimostrarono nel 1960 che la lista è grafica esattamente quando per ogni $k = 1, \dots, n$
$$ \sum_{i=1}^{k} d_i \le k(k-1) + \sum_{i=k+1}^{n} \min(d_i, k) . $$

1. Dimostra che la condizione è necessaria. (Suggerimento: conta gli estremi degli archi nei primi $k$ vertici; un arco interno all'insieme ne dà 2, un arco verso un vertice $i > k$ ne dà 1.)
2. Dimostra che la condizione vale per $(3, 3, 3, 3)$ e non vale per $(4, 4, 4, 1, 1)$, e trova il primo $k$ per cui non vale.
3. Dimostra che la condizione è sufficiente. (Suggerimento: procedi per induzione sulla somma. Sottrai 1 da $d_n$ e dall'ultima voce prima di $d_n$ che è uguale a $d_1$, e mostra che la nuova lista soddisfa di nuovo la condizione [@choudum1986].)
:::
