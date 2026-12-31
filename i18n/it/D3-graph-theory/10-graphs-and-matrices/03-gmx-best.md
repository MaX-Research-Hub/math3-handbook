---
title: Arborescenze e circuiti euleriani
source: content/D3-graph-theory/10-graphs-and-matrices/03-gmx-best.md
source_hash: "19e0bb09"
translator: agent
reviewed_by: ""
---

Nel Capitolo 9 abbiamo costruito le successioni di de Bruijn a partire dai circuiti euleriani, e abbiamo promesso un conteggio. Il conteggio viene da un teorema matrice-albero per i grafi orientati e da una biiezione tra circuiti euleriani e alberi orientati verso una radice.

In questa sezione un grafo orientato $D$ può avere lacci e più archi con la stessa coda e la stessa testa. Gli archi sono oggetti distinti, anche quando collegano gli stessi due vertici.

## Arborescenze

::: definition def:gmx-arborescence (Arborescenza)
Sia $r$ un vertice di un grafo orientato $D$. Un'**arborescenza** di $D$ convergente a $r$ è un insieme $T$ di archi di $D$ privo di cicli orientati. Ogni vertice $v \ne r$ è la coda di esattamente un arco di $T$, e $r$ non è la coda di alcun arco. Indichiamo con $\tau_r(D)$ il numero di questi insiemi.
:::

::: lean def:gmx-arborescence
:::

Da ogni vertice $v \ne r$, gli archi di $T$ danno un cammino orientato senza vertici ripetuti, che quindi termina in $r$. Quindi $T$ è un albero ricoprente del grafo sottostante, con ogni arco orientato verso $r$. Un laccio è un ciclo orientato, quindi non appartiene mai a $T$.

La matrice laplaciana dei gradi uscenti di $D$ è $L^{+} = D^{+} - A$. Qui $A$ conta gli archi da $i$ a $j$ per $i \ne j$, e $D^{+}$ è la matrice diagonale dei gradi uscenti, entrambe senza i lacci. La somma di ogni riga di $L^{+}$ è 0, ma $L^{+}$ non è necessariamente simmetrica. Sia $L^{+}_r$ la matrice $L^{+}$ con la riga e la colonna di $r$ eliminate.

::: theorem thm:gmx-directed-matrix-tree (Il teorema matrice-albero per i grafi orientati) {lean="none: the matrix-tree theorem for directed graphs is not in Mathlib; the proof is long"}
Per ogni vertice $r$ di un grafo orientato $D$, $\tau_r(D) = \det L^{+}_r$.
:::

::: proof
Eliminiamo i lacci; non cambiano nessuno dei due membri. Siano gli archi $e_1, \dots, e_m$. Definiamo due matrici $m \times n$. La matrice $S$ ha l'elemento 1 alla coda di ogni arco e 0 altrove. La matrice $B$ ha 1 alla coda e $-1$ alla testa. L'elemento $(u, v)$ di $S^{\mathsf T}B$ è la somma di $B_{ev}$ sugli archi $e$ uscenti da $u$. Per $v = u$ questo è il grado uscente di $u$, e per $v \ne u$ è meno il numero di archi da $u$ a $v$. Quindi $L^{+} = S^{\mathsf T}B$.

Siano $S_r$ e $B_r$ le matrici $S$ e $B$ senza la colonna di $r$. Allora $L^{+}_r = S_r^{\mathsf T}B_r$, e il @thm:gmx-cauchy-binet dà
$$ \det L^{+}_r = \sum_{F} \det S_r[F] \det B_r[F] , $$
dove la somma è sugli insiemi $F$ di $n - 1$ archi, con le righe di $F$ nello stesso ordine in entrambe le matrici. Un nuovo ordine delle righe cambia entrambi i segni contemporaneamente, quindi possiamo scegliere l'ordine. Ogni riga di $S_r[F]$ ha al più un 1, ed è una riga nulla per un arco uscente da $r$. Quindi $\det S_r[F] \ne 0$ solo se ogni vertice $v \ne r$ è la coda di esattamente un arco $h_v$ di $F$, e $r$ non è la coda di alcun arco. Ordiniamo la riga di $h_v$ come la riga di $v$. Allora $S_r[F] = I$.

Ora $B_r[F]$ ha l'elemento 1 in $(v, v)$ e $-1$ in $(v, w)$ quando $h_v$ va da $v$ a un vertice $w \ne r$. Se gli archi $h_v$ contengono un ciclo orientato, la somma delle righe dei suoi vertici è il vettore nullo, quindi $\det B_r[F] = 0$. Se non contengono alcun ciclo, allora $F$ è un'arborescenza. Ordiniamo i vertici in modo che ogni $v$ venga dopo la testa di $h_v$, per esempio secondo la lunghezza del cammino verso $r$. Allora $B_r[F]$ è triangolare con 1 sulla diagonale, e il suo determinante è 1.
:::

Per un grafo non orientato, sostituisci ogni arco con due archi orientati opposti. Allora $L^{+} = L$, e un'arborescenza convergente a $r$ è un albero ricoprente con i suoi archi orientati verso $r$. Quindi il @thm:gmx-matrix-tree è un caso particolare. La @fig:gmx-arborescence dà un esempio.

::: figure fig:gmx-arborescence {fig=d3-gmx-arborescence width=0.8}
Primo riquadro: un grafo orientato con i vertici $r, 1, 2, 3$ e la sua matrice $L^{+}_r$, con le righe e le colonne $1, 2, 3$. Il determinante è $2 \cdot 3 = 6$. Secondo riquadro: le sei arborescenze convergenti a $r$. Ogni vertice $v \ne r$ ha due archi uscenti, il che dà otto scelte; le due scelte che usano sia $1 \to 2$ sia $2 \to 1$ contengono un ciclo.
:::

## Il teorema BEST

Sia $D$ un grafo orientato il cui grafo sottostante è connesso, con $\deg^{+}(v) = \deg^{-}(v)$ in ogni vertice, come nel @thm:dig-euler-directed. Qui un laccio conta in entrambi i gradi. Contiamo i circuiti euleriani di $D$ come successioni cicliche di archi. Quindi due circuiti sono uguali se uno è una rotazione dell'altro. Sia $\operatorname{ec}(D)$ il loro numero. Il **teorema BEST** prende il nome da N. G. de Bruijn, T. van Aardenne-Ehrenfest, C. A. B. Smith e W. T. Tutte [@vanaardenne1951; @smith1941].

::: theorem thm:gmx-best (Il teorema BEST) {lean="none: the BEST theorem is not in Mathlib, and it needs Euler circuits of directed graphs"}
Sia $D$ un grafo orientato come sopra. Allora per ogni vertice $r$,
$$ \operatorname{ec}(D) = \tau_r(D) \prod_{v} \big(\deg^{+}(v) - 1\big)! . $$ {#eq:gmx-best}
:::

::: proof
Fissa un arco $e_0$ uscente da $r$. Ogni circuito euleriano ha esattamente una rotazione che inizia con $e_0$, quindi contiamo i circuiti euleriani $W$ che iniziano con $e_0$ e terminano in $r$. Per ogni $v \ne r$ sia $\ell_v$ l'ultimo arco uscente da $v$ in $W$.

Gli archi $\ell_v$ formano un'arborescenza $T$ convergente a $r$. Supponi che $\ell_v$ vada da $v$ a $w$, con $w \ne r$. Dopo $\ell_v$ il circuito si trova in $w$, e poiché termina in $r$ esce di nuovo da $w$ più tardi. Quindi l'ultima uscita da $w$ avviene dopo l'ultima uscita da $v$. Lo stesso ragionamento mostra che $\ell_v$ non è un laccio. Lungo gli archi di $T$, gli istanti delle ultime uscite crescono, quindi $T$ non ha cicli orientati.

Ora registriamo, per ogni vertice, l'ordine in cui $W$ usa gli altri archi uscenti. In $r$ sono i $\deg^{+}(r) - 1$ archi diversi da $e_0$, e in $v \ne r$ sono gli archi diversi da $\ell_v$. Questo dà $\prod_v (\deg^{+}(v) - 1)!$ scelte. Dimostriamo che $T$ e gli ordini determinano $W$, e che ogni $T$ e ogni scelta di ordini vengono da qualche $W$.

Dati $T$ e gli ordini, parti da $e_0$ ed esci da ogni vertice con l'arco successivo non ancora usato nel suo ordine, con $\ell_v$ dopo tutti gli altri. Questa è l'unica passeggiata con questi dati, quindi $W$ è determinato. Quando la passeggiata entra in un vertice $v \ne r$, ha usato più archi entranti in $v$ che uscenti da $v$, quindi un arco uscente da $v$ non è ancora stato usato. Quindi la passeggiata si ferma in $r$, con tutti gli archi uscenti da $r$ già usati. Supponi che un arco uscente da qualche $u$ non sia stato usato. Allora $u \ne r$, e l'arco $\ell_u$, che è l'ultimo, non è stato usato. La sua testa $w$ ha un arco entrante non usato. Se $w \ne r$, la passeggiata è entrata in $w$ e uscita da $w$ lo stesso numero di volte, quindi anche $w$ ha un arco uscente non usato, e $\ell_w$ non è stato usato. Seguiamo $T$ in questo modo fino a $r$. Allora $r$ ha un arco entrante non usato, benché la passeggiata sia entrata in $r$ tante volte quante ne è uscita, cioè $\deg^{+}(r) = \deg^{-}(r)$ volte. Questa è una contraddizione. Quindi la passeggiata è un circuito euleriano, le sue ultime uscite sono gli archi di $T$, e i suoi ordini sono quelli dati.
:::

La @fig:gmx-best mostra il passo inverso, dall'arborescenza al circuito, su un grafo piccolo.

::: figure fig:gmx-best {fig=d3-gmx-best width=0.75}
Il grafo orientato completo con i vertici $1, 2, 3$, con entrambi gli archi tra ogni coppia di vertici. Primo riquadro: l'arborescenza $T = \{2 \to 1, 3 \to 1\}$ a colori e il primo arco $e_0 = 1 \to 2$. Secondo riquadro: il circuito euleriano $1, 2, 3, 2, 1, 3, 1$ che si ottiene, con gli archi numerati in ordine. Qui $\tau_1 = 3$ e ogni grado uscente è 2, quindi $\operatorname{ec} = 3$.
:::

## Conteggio delle successioni di de Bruijn

Un circuito euleriano del grafo di de Bruijn $B(k, n)$ della @def:dig-de-bruijn-graph dà una successione di de Bruijn, e ogni successione viene da esattamente un circuito. Quindi il numero delle successioni di de Bruijn, a meno di rotazione, è $\operatorname{ec}(B(k, n))$.

::: proposition prop:gmx-de-bruijn-count (Il numero delle successioni di de Bruijn) {lean="none: rests on the BEST theorem"}
Per $k \ge 2$ e $n \ge 2$ esistono esattamente $(k!)^{k^{n-1}}/k^n$ successioni di de Bruijn per $k$ e $n$, a meno di rotazione.
:::

::: proof
Sia $N = k^{n-1}$ il numero dei vertici e $A$ la matrice di adiacenza di $B(k, n)$, con i lacci contati sulla diagonale. Da ogni parola a ogni parola esiste esattamente una passeggiata di lunghezza $n - 1$: essa aggiunge le lettere della seconda parola una alla volta. Quindi $A^{n-1} = J$. La somma di ogni riga di $A$ è $k$, quindi $AJ = kJ$. Allora $A^{n-1}(A - kI) = AJ - kJ = 0$, e ogni autovalore di $A$ è 0 oppure $k$. La traccia di $A$ è il numero dei lacci, che è $k$. Quindi $k$ è un autovalore una volta, 0 lo è $N - 1$ volte, e $\det(xI - A) = x^{N-1}(x - k)$.

Ogni grado uscente è $k$, quindi $L^{+} = kI - A$ e $\det(xI - L^{+}) = x(x - k)^{N-1}$. Per la @prop:eig-charpoly-coefficients il coefficiente di $x$ è $(-1)^{N-1}$ volte la somma dei minori principali di dimensione $N - 1$, che sono i numeri $\det L^{+}_r = \tau_r$. Quindi $\sum_r \tau_r = k^{N-1}$. Per il @thm:gmx-best, $\tau_r$ è $\operatorname{ec}$ diviso per un prodotto che non dipende da $r$, quindi tutti i $\tau_r$ sono uguali, e $\tau_r = k^{N-1}/N = k^{N-n}$. Allora
$$ \operatorname{ec}(B(k, n)) = k^{N-n} \big((k-1)!\big)^{N} = \frac{(k!)^{N}}{k^n} . $$
:::

Per $k = 2$ questo dà $2^{2^{n-1} - n}$, il conteggio delle successioni di de Bruijn nel Capitolo 9. Per $k = 2$ e $n = 3$ dà 2, e per $k = 3$ e $n = 2$ dà 24. La funzione `EulerCircuits` in `examples/D3/spectral` calcola il secondo membro dell'@eq:gmx-best. I test la confrontano con una ricerca su tutti i circuiti e con la formula per sette coppie $(k, n)$.

::: check chk:gmx-best
1. Trova $\tau_r$ per il ciclo orientato con $n$ vertici, e verifica l'@eq:gmx-best per esso.
2. Due lacci in un vertice formano un grafo orientato. Conta i suoi circuiti euleriani con l'@eq:gmx-best.
3. Un grafo orientato ha due archi da 1 a 2 e due archi da 2 a 1. Trova $\tau_1$ e $\operatorname{ec}$, ed elenca i circuiti.
:::
