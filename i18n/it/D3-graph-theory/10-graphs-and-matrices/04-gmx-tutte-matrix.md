---
title: La matrice di Tutte
source: content/D3-graph-theory/10-graphs-and-matrices/04-gmx-tutte-matrix.md
source_hash: "1fd812ee"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 abbiamo trovato accoppiamenti massimi con l'algoritmo del fiore. Un determinante dà un test più breve per l'esistenza di un accoppiamento perfetto: metti numeri casuali in una matrice e calcolane il rango. Il test può fallire, ma con una probabilità piccola a piacere.

## Un determinante che rileva gli accoppiamenti perfetti

::: definition def:gmx-tutte-matrix (Matrice di Tutte)
Sia $G$ un grafo con vertici $1, \dots, n$, e prendi una variabile $x_{ij}$ per ogni arco $ij$ con $i < j$. La **matrice di Tutte** $T(G)$ è la matrice $n \times n$ con l'elemento $x_{ij}$ in $(i, j)$ e $-x_{ij}$ in $(j, i)$ per ogni arco $ij$ con $i < j$, e $0$ in tutte le altre posizioni.
:::

::: lean def:gmx-tutte-matrix
:::

La matrice è antisimmetrica: $T^{\mathsf T} = -T$. Il suo determinante è un polinomio nelle variabili $x_{ij}$, a coefficienti interi. L'@exr:gmat-tutte-matrix chiedeva il seguente teorema di Tutte [@tutte1947]. Lo dimostriamo qui.

::: theorem thm:gmx-tutte-matrix (Teorema del determinante di Tutte) {lean="none: the Tutte matrix is not in Mathlib; the expansion of its determinant is long"}
Il polinomio $\det T(G)$ non è nullo esattamente quando $G$ ha un accoppiamento perfetto. Per ogni accoppiamento perfetto $M$, il monomio $\prod_{e \in M} x_e^2$ ha coefficiente 1 in $\det T(G)$.
:::

::: proof
Per il @thm:det-formula, $\det T = \sum_\sigma \operatorname{sgn}\sigma \prod_i T_{i\sigma(i)}$. Un termine non è nullo solo se $i\sigma(i)$ è un arco per ogni $i$. Allora $\sigma$ non ha punti fissi, e ciascun suo ciclo segue archi di $G$. Un ciclo $(i\,j)$ di lunghezza 2 usa l'arco $ij$ due volte e dà $T_{ij}T_{ji} = -x_{ij}^2$.

Prima annulliamo le permutazioni $\sigma$ con un ciclo dispari. Tra i vertici sui cicli dispari di $\sigma$, prendi il più piccolo. Sia $\sigma'$ la permutazione che si ottiene da $\sigma$ invertendo il ciclo che passa per questo vertice. Allora $\sigma'$ ha gli stessi cicli dispari come insiemi, quindi la stessa scelta riporta a $\sigma$, cioè $\sigma'' = \sigma$. Il ciclo ha lunghezza almeno 3, quindi $\sigma' \ne \sigma$. Entrambe le permutazioni hanno le stesse lunghezze dei cicli, quindi $\operatorname{sgn}\sigma' = \operatorname{sgn}\sigma$. L'inversione sostituisce ogni fattore $T_{i\sigma(i)}$ sul ciclo con $T_{\sigma(i)i} = -T_{i\sigma(i)}$. Il ciclo ha lunghezza dispari, quindi il prodotto cambia segno. Così i termini di $\sigma$ e $\sigma'$ si annullano a vicenda.

Gli altri termini provengono da permutazioni i cui cicli sono tutti pari. Un arco sì e uno no di un ciclo pari danno un accoppiamento perfetto dei suoi vertici, e un ciclo di lunghezza 2 è un solo arco. Quindi se $G$ non ha un accoppiamento perfetto, non resta nessun termine, e $\det T = 0$.

Sia $M$ un accoppiamento perfetto e sia $\sigma_M$ la permutazione che scambia gli estremi di ogni arco di $M$. Ha $n/2$ cicli di lunghezza 2, quindi $\operatorname{sgn}\sigma_M = (-1)^{n/2}$ e il suo termine è $(-1)^{n/2}\prod_{e \in M}(-x_e^2) = \prod_{e \in M} x_e^2$. Un'altra permutazione con soli cicli pari produce questo monomio solo se contiene ogni sua variabile elevata al quadrato. Un ciclo di lunghezza almeno 4 usa i suoi archi una volta sola, quindi la permutazione ha solo cicli di lunghezza 2, sugli archi di $M$. È $\sigma_M$ e il coefficiente è 1.
:::

La @fig:gmx-tutte-matrix illustra il teorema per $K_4$. Lì $\det T$ è il quadrato di un polinomio. Questo vale per ogni matrice antisimmetrica di dimensione pari: il polinomio è il Pfaffiano, di cui A2 parla insieme alle forme alternati.

::: figure fig:gmx-tutte-matrix {fig=d3-gmx-tutte-matrix width=0.85}
Primo riquadro: la matrice di Tutte di $K_4$. Secondo riquadro: i tre accoppiamenti perfetti di $K_4$. Il determinante è $(x_{12}x_{34} - x_{13}x_{24} + x_{14}x_{23})^2$, e ogni accoppiamento dà un termine del polinomio tra parentesi.
:::

## Lemma di Schwartz-Zippel

Un polinomio in molte variabili è difficile da espandere, ma facile da valutare in un punto, e un polinomio non nullo è raramente nullo in un punto casuale. Il **lemma di Schwartz-Zippel** di J. T. Schwartz e R. Zippel dà una stima di questa probabilità [@schwartz1980; @zippel1979].

::: theorem thm:gmx-schwartz-zippel (Lemma di Schwartz-Zippel)
Sia $p$ un polinomio in $x_1, \dots, x_m$ su un campo $F$, non nullo, di grado totale $d$. Sia $S \subseteq F$ un insieme finito, e scegli $s_1, \dots, s_m$ in $S$ in modo indipendente e uniforme. Allora
$$ \Pr\big[p(s_1, \dots, s_m) = 0\big] \le \frac{d}{\lvert S \rvert} . $$
:::

::: proof
Procediamo per induzione su $m$. Per $m = 1$, un polinomio di grado $d$ non nullo ha al più $d$ radici in $F$. Per $m \ge 2$, scrivi $p = \sum_{i=0}^{t} x_1^i q_i(x_2, \dots, x_m)$ con $q_t \ne 0$. Allora $q_t$ ha grado totale al più $d - t$. Sia $A$ l'evento $q_t(s_2, \dots, s_m) = 0$. Per induzione, $\Pr[A] \le (d - t)/|S|$. Se $A$ non si verifica, allora $p(x_1, s_2, \dots, s_m)$ è un polinomio in $x_1$ di grado $t$, non nullo, e $s_1$ è una radice con probabilità al più $t/|S|$. Quindi
$$ \Pr[p = 0] \le \Pr[A] + \Pr[p = 0 \text{ e non } A] \le \frac{d - t}{\lvert S \rvert} + \frac{t}{\lvert S \rvert} . $$
:::

::: lean thm:gmx-schwartz-zippel
:::

::: corollary cor:gmx-random-matching-test (Un test casuale per un accoppiamento perfetto) {lean="none: rests on Tutte's determinant theorem"}
Sia $G$ un grafo con $n$ vertici e sia $q$ un primo. Dai a ogni variabile di $T(G)$ un valore in $\{0, 1, \dots, q - 1\}$, in modo indipendente e uniforme, e calcola il determinante modulo $q$. Se $G$ non ha un accoppiamento perfetto, il risultato è sempre 0. Se $G$ ne ha uno, il risultato è 0 con probabilità al più $n/q$.
:::

::: proof
Per il @thm:gmx-tutte-matrix, $\det T$ è nullo oppure è un polinomio a coefficienti interi con un coefficiente 1. Nel campo $\mathbb{F}_q$ esso resta non nullo, poiché il coefficiente 1 rimane 1. Ogni termine ha grado $n$. Applica il @thm:gmx-schwartz-zippel con $F = \mathbb{F}_q$ e $S = F$.
:::

::: algorithm alg:gmx-tutte-test (Un test casuale per un accoppiamento perfetto)
Input: un grafo $G$ con $n$ vertici e un primo $q$.

1. se $n$ è dispari, restituisci no
2. per ogni arco $ij$ con $i < j$, scegli $s_{ij}$ in modo uniforme in $\{0, \dots, q - 1\}$; metti $s_{ij}$ in $(i, j)$ e $q - s_{ij}$ in $(j, i)$
3. calcola il rango di questa matrice modulo $q$ con l'eliminazione di Gauss
4. restituisci sì se il rango è $n$, e no altrimenti
:::

Un sì è sempre corretto, e un no è sbagliato con probabilità al più $n/q$. La funzione `HasPerfectMatching` in `examples/D3/spectral` lavora con $q = 2^{31} - 1$. Riempie la matrice in questo modo:

```go file=examples/D3/spectral/spectral.go region=tutte
for _, e := range g.Edges() {
    i, j := e[0], e[1]
    x := rng.Uint64N(P) // a random value of the variable x_ij, from 0 to P - 1
    t[i][j] = x
    t[j][i] = (P - x) % P // the entry -x_ij modulo P
}
```

e poi verifica il rango:

```go file=examples/D3/spectral/spectral.go region=tutte-test
t := TutteMatrix(g, rng)
return RankModP(t) == n // the determinant is nonzero modulo P
```

L'eliminazione di Gauss richiede circa $n^3$ operazioni. Il rango dà anche la dimensione di un accoppiamento massimo, per un teorema di L. Lovász [@lovasz1979].

::: theorem thm:gmx-lovasz-rank (Il rango della matrice di Tutte) {lean="none: rests on the Tutte matrix and the Tutte-Berge formula"}
Il rango di $T(G)$ sul campo delle funzioni razionali nelle variabili $x_{ij}$ è $2\nu(G)$.
:::

Dimostriamo solo la stima dal basso. Sia $M$ un accoppiamento massimo, e sia $U$ l'insieme dei suoi $2\nu(G)$ vertici. Le righe e le colonne di $U$ formano la matrice di Tutte di $G[U]$, che ha l'accoppiamento perfetto $M$. Per il @thm:gmx-tutte-matrix il suo determinante non è nullo, quindi il rango è almeno $2\nu(G)$. Con valori casuali, il rango è $2\nu(G)$ con probabilità almeno $1 - n/q$. I test confrontano `MatchingNumber` con l'algoritmo del fiore del Capitolo 2 su 400 grafi casuali.

## Tassellazioni a domino

Un domino copre due caselle adiacenti di una scacchiera. Una tassellazione di una scacchiera $m \times n$ con domino è un accoppiamento perfetto del grafo a griglia $P_m \square P_n$: ogni domino è un arco tra due caselle. Per $m = 2$, la prima colonna contiene un domino verticale o due orizzontali, quindi il numero $f(n)$ di tassellazioni soddisfa $f(n) = f(n - 1) + f(n - 2)$, con $f(1) = 1$ e $f(2) = 2$. Questi sono numeri di Fibonacci, e $f(5) = 8$. La @fig:gmx-dominoes mostra le otto tassellazioni.

Per ogni $m$ fisso i numeri soddisfano una ricorrenza lineare in $n$, per esempio $f(n) = 4f(n - 2) - f(n - 4)$ per $m = 3$, ma le ricorrenze diventano lunghe al crescere di $m$. P. W. Kasteleyn, e indipendentemente H. N. V. Temperley e M. E. Fisher, trovarono una formula, un prodotto, per tutti gli $m$ e $n$ [@kasteleyn1961; @temperley1961].

::: theorem thm:gmx-kasteleyn (Formula di Kasteleyn) {lean="none: needs Pfaffians and plane graphs, which Mathlib does not have"}
Il numero di tassellazioni a domino di una scacchiera $m \times n$ è
$$ \prod_{j=1}^{\lceil m/2 \rceil} \prod_{k=1}^{\lceil n/2 \rceil} \left( 4\cos^2\frac{\pi j}{m+1} + 4\cos^2\frac{\pi k}{n+1} \right) . $$
:::

Non la dimostriamo. L'idea è scegliere i segni nella matrice di Tutte della griglia in modo che tutti i termini del suo Pfaffiano abbiano lo stesso segno. Allora il conteggio è $\sqrt{|\det|}$ di una matrice i cui autovalori si ricavano da quelli dei cammini. Per $m = 2$ e $n = 5$ i fattori sono $1 + 3$, $1 + 1$ e $1 + 0$, con prodotto 8. Per la scacchiera $4 \times 4$ il prodotto è 36. Quando $m$ e $n$ sono entrambi dispari, il fattore per $j = (m+1)/2$ e $k = (n+1)/2$ è 0, come dev'essere.

::: figure fig:gmx-dominoes {fig=d3-gmx-dominoes width=0.85}
Primo riquadro: le otto tassellazioni a domino della scacchiera $2 \times 5$. Secondo riquadro: una tassellazione della scacchiera $4 \times 4$, una delle 36, e l'accoppiamento perfetto del grafo a griglia che essa determina.
:::

::: check chk:gmx-tutte-matrix
1. Dimostra che $\det T(G) = 0$ quando $n$ è dispari, usando solo $T^{\mathsf T} = -T$ e nient'altro.
2. Calcola $\det T(P_4)$ per il cammino $1, 2, 3, 4$.
3. Trova il numero di tassellazioni a domino della scacchiera $2 \times 3$ in due modi: con la ricorrenza e con il @thm:gmx-kasteleyn.
:::
