---
title: Esercizi
source: content/D1-discrete-mathematics/12-matchings/exercises.md
source_hash: "5cf25534"
translator: agent
reviewed_by: ""
---

::: exercise exr:match-find {level=1}
Per ciascun grafo, trova un accoppiamento massimo e una copertura di vertici minima, e usali per determinare $\nu(G)$ e $\beta(G)$.

1. Il grafo bipartito con $X = \{a, b, c, d\}$, $Y = \{1, 2, 3, 4\}$ e $N(a) = \{1, 2\}$, $N(b) = \{1\}$, $N(c) = \{2, 3, 4\}$, $N(d) = \{2\}$.
2. Il cubo $Q_3$.
3. Il ciclo $C_7$.
:::

::: exercise exr:match-hall-check {level=1}
Stabilisci se gli insiemi hanno rappresentanti distinti. Da' i rappresentanti, oppure un gruppo di insiemi che non soddisfa la condizione di Hall.

1. $A_1 = \{1, 2\}$, $A_2 = \{1, 2\}$, $A_3 = \{1, 2, 3, 4\}$, $A_4 = \{3\}$.
2. $A_1 = \{1, 2\}$, $A_2 = \{2, 3\}$, $A_3 = \{1, 3\}$, $A_4 = \{3, 4, 5\}$, $A_5 = \{1, 2, 3\}$.
:::

::: exercise exr:match-gs-run {level=1}
1. Esegui @alg:gale-shapley sulle liste della @fig:stable-blocking con i riceventi come proponenti. Dimostra che il risultato è l'accoppiamento della @fig:gale-shapley-rounds.
2. Quattro proponenti $a$, $b$, $c$, $d$ e quattro riceventi $1$, $2$, $3$, $4$ hanno le liste
$$ \begin{gathered} a\colon 1, 2, 3, 4 \quad b\colon 1, 4, 3, 2 \quad c\colon 2, 1, 3, 4 \quad d\colon 4, 2, 3, 1 \\ 1\colon d, c, b, a \quad 2\colon a, c, d, b \quad 3\colon b, a, d, c \quad 4\colon c, b, a, d . \end{gathered} $$
Esegui l'algoritmo con $a$, $b$, $c$, $d$ come proponenti e conta le proposte. Poi eseguilo con $1$, $2$, $3$, $4$ come proponenti. I due risultati sono uguali?
:::

::: exercise exr:match-tutte-small {level=1}
1. Sia $G$ formato da tre triangoli e un vertice $s$ in più, con un arco da $s$ a ciascun triangolo. Mostra con l'@eq:match-tutte-condition che $G$ non ha un accoppiamento perfetto.
2. Dimostra che $K_{2,4}$ non ha un accoppiamento perfetto, con un insieme $S$ di due vertici.
3. Trova un insieme $S$ che mostri che l'albero con archi $12$, $23$, $24$, $45$, $46$ non ha un accoppiamento perfetto.
:::

::: exercise exr:match-regular {level=2}
1. Sia $G$ un grafo bipartito con lati $X$ e $Y$ e sia $k \ge 1$. Ogni vertice di $X$ ha grado almeno $k$, e ogni vertice di $Y$ ha grado al più $k$. Dimostra che $G$ ha un accoppiamento che copre $X$.
2. In una scuola ogni club ha almeno 3 membri, e ogni studente fa parte di al più 3 club. Dimostra che ogni club può scegliere uno dei suoi membri come presidente, senza che nessuno studente sia presidente di due club.
3. Per la @sec:hall-theorem, gli archi di un grafo bipartito $k$-regolare si decompongono in $k$ accoppiamenti perfetti. Dimostra che questo non vale per grafi non bipartiti: il grafo di Petersen ha un accoppiamento perfetto, ma i suoi archi non si decompongono in tre accoppiamenti perfetti. (Suggerimento: in una decomposizione così, due degli accoppiamenti formano un'unione di cicli di lunghezza pari che coprono tutti i dieci vertici. Il grafo di Petersen non ha cicli di lunghezza inferiore a 5, e non ha un ciclo hamiltoniano per l'@exr:conn-petersen-hamilton.)
:::

::: exercise exr:match-latin-square {level=2}
1. Dimostra che ogni rettangolo latino $r \times n$ con $r < n$ si può estendere a un quadrato latino $n \times n$, una riga alla volta.
2. Estendi il rettangolo della @fig:latin-rectangle con la sua nuova riga a un quadrato latino $5 \times 5$.
3. Dimostra che esistono almeno $n! \, (n-1)! \cdots 2! \, 1!$ quadrati latini di ordine $n$. Puoi usare senza dimostrazione il fatto che un grafo bipartito $k$-regolare ha almeno $k!$ accoppiamenti perfetti, che segue da un teorema di Marshall Hall del 1948 [@hall1948].
:::

::: exercise exr:match-greedy-half {level=2}
Sia $M$ un accoppiamento massimale in un grafo $G$, e sia $M^*$ un accoppiamento massimo.

1. Dimostra che i $2 \lvert M \rvert$ estremi degli archi di $M$ formano una copertura di vertici.
2. Deduci che $\lvert M^* \rvert \le 2 \lvert M \rvert$ e $\beta(G) \le 2 \nu(G)$.
3. Da' un grafo e un accoppiamento massimale per cui $\lvert M^* \rvert = 2 \lvert M \rvert$.
:::

::: exercise exr:match-chessboard {level=2}
Una tessera di domino copre due caselle di una scacchiera che condividono un lato. Un ricoprimento di una scacchiera con tessere di domino è un accoppiamento perfetto del grafo i cui vertici sono le caselle e i cui archi uniscono caselle che condividono un lato.

1. Dimostra che questo grafo è bipartito.
2. Da una scacchiera $8 \times 8$ si tolgono due caselle d'angolo opposte. Dimostra che le altre 62 caselle non si possono ricoprire con tessere di domino, e trova un insieme $S$ di caselle bianche con $\lvert N(S) \rvert < \lvert S \rvert$.
3. Dimostra che una scacchiera $2 \times n$ ha $F_{n+1}$ ricoprimenti con tessere di domino, dove $F_1 = F_2 = 1$ e $F_{k+1} = F_k + F_{k-1}$ sono i numeri di Fibonacci.
:::

::: exercise exr:match-sdr {level=2}
1. Le 52 carte di un mazzo vengono distribuite in 13 mazzetti di 4 carte ciascuno. Dimostra che si può scegliere una carta da ciascun mazzetto in modo che le 13 carte scelte abbiano i 13 valori diversi $A, 2, \dots, 10, J, Q, K$.
2. Siano $A_1, \dots, A_n$ sottoinsiemi di un insieme di $n$ elementi, ciascuno con $k \ge 1$ elementi, tali che ogni elemento appartiene a esattamente $k$ degli insiemi. Dimostra che gli insiemi hanno rappresentanti distinti.
:::

::: exercise exr:match-tutte-hall {level=2}
Sia $G$ un grafo bipartito con lati $X$ e $Y$ che soddisfa l'@eq:match-tutte-condition.

1. Per $S \subseteq X$, dimostra che ogni vertice di $S$ è una componente di $G - N(S)$ con un solo vertice. Deduci che $\lvert S \rvert \le \lvert N(S) \rvert$.
2. Deduci dal @thm:hall che $G$ ha un accoppiamento perfetto. Questo dimostra il @thm:tutte per i grafi bipartiti.
:::

::: exercise exr:match-bipartite-compute {level=2 compute=true}
Usa `Max` in `examples/D1/matching`. Nel grafo bipartito casuale $G(n, n, p)$, ciascuna delle $n^2$ coppie $xy$ con $x \in X$ e $y \in Y$ è un arco con probabilità $p$, indipendentemente.

1. Sia $n = 100$ e $p = (\ln n + c)/n$. Stima la probabilità di un accoppiamento perfetto per $c = 0.5, 1, 1.5, 2$, con 2000 grafi ciascuno.
2. Confronta i risultati con il limite $e^{-2 e^{-c}}$ per $n$ grande, trovato da Erdős e Rényi.
3. Stima la probabilità che qualche vertice abbia grado 0, e confrontala con la parte 1. Che cosa suggerisce?
:::

::: exercise exr:match-gs-compute {level=2 compute=true}
Usa `Match` in `examples/D1/galeshapley`. Da' a ciascuna delle $2n$ persone una lista casuale, con ogni ordine ugualmente probabile.

1. Per $n = 100$ e $n = 1000$, trova il numero medio di proposte su 200 esecuzioni, e confrontalo con $n \ln n$.
2. Trova la posizione media del partner nella lista di un proponente, e nella lista di un ricevente. Confrontale con $\ln n$ e $n / \ln n$.
:::

::: exercise exr:match-konig-hall {level=3}
Il @thm:konig è stato dedotto dal @thm:hall. Dimostra il viceversa: supponi il @thm:konig, e sia $G$ un grafo che soddisfa l'@eq:match-hall-condition. Sia $C$ una copertura di vertici minima, e sia $S = X \setminus C$.

1. Dimostra che $N(S) \subseteq C \cap Y$.
2. Deduci che $\lvert C \rvert \ge \lvert X \rvert$, e che $G$ ha un accoppiamento che copre $X$.
:::

::: exercise exr:match-gs-optimal {level=3}
Chiama un ricevente $r$ [possibile]{.idx} per un proponente $p$ se qualche accoppiamento stabile accoppia $p$ con $r$.

1. Dimostra che nessun proponente viene mai rifiutato da un ricevente per lui possibile. (Suggerimento: considera il primo rifiuto di questo tipo, di $p$ da parte di $r$ a favore di $q$, e un accoppiamento stabile che accoppia $p$ con $r$.)
2. Deduci che l'@alg:gale-shapley dà a ogni proponente il suo miglior ricevente possibile, indipendentemente dall'ordine delle proposte.
3. Dimostra che in questo accoppiamento ogni ricevente ottiene il suo proponente peggiore possibile.
4. Usa la parte 1 dell'@exr:match-gs-run per dimostrare che le liste della @fig:stable-blocking hanno esattamente un accoppiamento stabile.
:::

::: exercise exr:match-tree-perfect {level=3}
1. Dimostra che un albero ha al più un accoppiamento perfetto. (Suggerimento: una foglia deve essere accoppiata con il suo vicino.)
2. Dimostra che un albero $T$ ha un accoppiamento perfetto se e solo se $\operatorname{odd}(T - v) = 1$ per ogni vertice $v$.
:::

::: exercise exr:match-receiver-lies {level=3}
Tre proponenti $A$, $B$, $C$ e tre riceventi $1$, $2$, $3$ hanno le liste
$$ A\colon 3, 2, 1 \quad B\colon 3, 2, 1 \quad C\colon 2, 3, 1 \qquad 1\colon C, B, A \quad 2\colon A, C, B \quad 3\colon C, A, B . $$

1. Esegui @alg:gale-shapley e trova il partner del ricevente $2$.
2. Il ricevente $2$ dichiara la lista falsa $A, B, C$. Esegui di nuovo l'algoritmo, e dimostra che $2$ ottiene un partner che preferisce davvero.
3. Trova tutti gli accoppiamenti stabili per le liste vere.
:::

::: exercise exr:match-birkhoff {level=4}
Questo esercizio usa le matrici di A1, e si può saltare. Una matrice quadrata con elementi $a_{ij} \ge 0$ è bistocastica se ogni riga e ogni colonna ha somma 1. Una matrice di permutazione ha un elemento uguale a 1 in ogni riga e in ogni colonna, e 0 altrove. Birkhoff dimostrò nel 1946 [@birkhoff1946] che ogni matrice bistocastica $A$ è una somma $t_1 P_1 + \dots + t_k P_k$ di matrici di permutazione con $t_i > 0$ e $t_1 + \dots + t_k = 1$.

1. Unisci la riga $i$ alla colonna $j$ quando $a_{ij} > 0$. Per un insieme $S$ di righe, somma gli elementi di queste righe in due modi, e dimostra che $\lvert N(S) \rvert \ge \lvert S \rvert$.
2. Sia $P$ la matrice di permutazione di un accoppiamento perfetto di questo grafo, e sia $t$ l'elemento più piccolo di $A$ nelle posizioni degli uni di $P$. Dimostra che se $t < 1$, allora $(A - tP)/(1 - t)$ è bistocastica, con meno elementi non nulli di $A$. Dimostra il teorema per induzione sul numero di elementi non nulli.
3. Scrivi la matrice con righe $(\tfrac12, \tfrac12, 0)$, $(0, \tfrac12, \tfrac12)$, $(\tfrac12, 0, \tfrac12)$ in questa forma.
:::
