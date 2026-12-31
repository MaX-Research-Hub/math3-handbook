---
title: Il disegno a molle di Tutte
source: content/D3-graph-theory/12-kuratowski/04-kur-tutte-embedding.md
source_hash: "867937e5"
translator: agent
reviewed_by: ""
---

In D1 gli archi erano disegnati come spezzate. In questa sezione vediamo che bastano i segmenti, e che un grafo planare 3-connesso ha persino un disegno in cui ogni faccia è un poligono convesso. Il metodo è dovuto a W. T. Tutte [@tutte1963]. Fissa i vertici di una faccia su un poligono convesso e pensa agli archi come a molle. Ogni altro vertice si ferma allora nella media dei suoi vicini.

## Disegni convessi

::: definition def:kur-convex-drawing (Disegno convesso) {lean="none: needs the faces of straight-line drawings, which Mathlib does not have"}
Un **disegno convesso** di un grafo $G$ è un disegno in cui ogni arco è un segmento e ogni faccia interna è l'interno di un poligono convesso. La faccia esterna deve essere l'esterno di un poligono convesso.
:::

Sia $G$ un grafo connesso e sia $C$ un ciclo $c_1 c_2 \dots c_k$ di $G$. Metti $c_1, \dots, c_k$ nei vertici $q_1, \dots, q_k$ di un poligono convesso, in questo ordine, a tre a tre non allineati. Chiamiamo **interni** gli altri vertici e cerchiamo punti $p_v$ nel piano, uno per ogni vertice $v$, tali che $p_{c_i} = q_i$ e
$$ \deg(v)\, p_v = \sum_{w \in N(v)} p_w \qquad \text{per ogni vertice interno } v . $$ {#eq:kur-barycentre}
Quindi ogni vertice interno si trova nel [baricentro]{.idx} dei suoi vicini. Le due coordinate danno due sistemi di equazioni lineari con la stessa matrice.

::: proposition prop:kur-barycentre-solution (Le equazioni delle molle hanno un'unica soluzione) {lean="none: needs the spring equations and the faces of a drawing; the proof is long"}
Sia $G$ connesso. Allora l'@eq:kur-barycentre ha esattamente una soluzione. Se $G$ è 3-connesso, ogni vertice interno sta strettamente dentro il poligono.
:::

::: proof
Sia $I$ l'insieme dei vertici interni e sia $M$ la matrice del sistema per le coordinate $x$, indicizzata da $I$. L'elemento $(v, v)$ è $\deg(v)$ e l'elemento $(v, w)$ è $-1$ se $vw$ è un arco e $0$ altrimenti. Per $\mathbf{x} \in \mathbb{R}^I$, come nell'@eq:gmx-laplacian-form,
$$ \mathbf{x}^{\mathsf T} M \mathbf{x} = \sum_{vw \in E(G[I])} (x_v - x_w)^2 + \sum_{v \in I} d_C(v)\, x_v^2 , $$
dove $d_C(v)$ è il numero di vicini di $v$ su $C$. Se questa è 0, allora $\mathbf{x}$ è costante su ogni componente $D$ di $G[I]$, e $x_v = 0$ quando $v$ ha un vicino su $C$. Ogni $D$ ha un vertice di questo tipo, poiché $G$ è connesso. Quindi $\mathbf{x} = 0$, la matrice $M$ è definita positiva e invertibile, e il sistema ha un'unica soluzione.

Ora sia $G$ 3-connesso e sia $\ell$ una funzione lineare sul piano con massimo $\mu$ sul poligono. Al più due vertici del poligono hanno $\ell = \mu$, poiché a tre a tre non sono allineati. Supponi che qualche vertice interno abbia $\ell(p_v) \ge \mu$ e sia $\nu \ge \mu$ il valore massimo di $\ell(p_v)$ su tutti i vertici. Sia $D$ una componente di $G[I]$ con un vertice al valore $\nu$. Un vertice al valore $\nu$ è la media dei suoi vicini, quindi anche tutti i suoi vicini hanno il valore $\nu$. Quindi tutto $D$ e tutti i vicini di $D$ su $C$ hanno il valore $\nu$. Questi vicini sono vertici del poligono, quindi $\nu = \mu$ e $D$ ha al più due vicini su $C$. Questi separano $D$ dagli altri vertici di $C$, contro la 3-connessione. Quindi $\ell(p_v) < \mu$ per ogni vertice interno $v$ e per ogni $\ell$, e questo dice che $p_v$ sta strettamente dentro il poligono.
:::

Il resto del teorema di Tutte richiede un ragionamento più lungo sull'ordine dei vicini attorno a ogni vertice, e lo enunciamo soltanto.

::: theorem thm:kur-tutte-embedding (Teorema di Tutte) {lean="none: Tutte's embedding theorem is not in Mathlib, and it needs the faces of drawings"}
Sia $G$ un grafo planare 3-connesso e sia $C$ il bordo di una faccia di qualche disegno di $G$. Metti i vertici di $C$ su un poligono convesso nel loro ordine e risolvi l'@eq:kur-barycentre. Allora i segmenti $p_v p_w$ per gli archi $vw$ formano un disegno convesso di $G$ con $C$ come faccia esterna.
:::

La dimostrazione è in [@tutte1963] e in [@diestel2017, Capitolo 4]. Come esempio prendi il cubo $Q_3$, disegnato con il quadrato esterno nei vertici $u_1, \dots, u_4$ di un quadrato di centro $0$. Ogni vertice interno $v_i$ ha come vicini $u_i$, $v_{i-1}$ e $v_{i+1}$. Prova con $p_{v_i} = t u_i$. Allora $u_{i-1} + u_{i+1} = 0$, e l'@eq:kur-barycentre diventa $3 t u_i = u_i$, quindi $t = 1/3$. Il quadrato interno è il quadrato esterno rimpicciolito di un fattore $1/3$, come nella @fig:kur-tutte-embedding.

::: algorithm alg:kur-tutte-embedding (Disegno di Tutte)
Input: un grafo planare 3-connesso $G$ e un ciclo di faccia $c_1 \dots c_k$ di un disegno di $G$.

1. metti $c_1, \dots, c_k$ nei vertici di un poligono convesso, in questo ordine
2. per ogni altro vertice $v$, scrivi le due equazioni dell'@eq:kur-barycentre per le coordinate di $p_v$
3. risolvi i due sistemi lineari
4. disegna ogni arco $vw$ come il segmento da $p_v$ a $p_w$
:::

La funzione `Tutte` in `examples/D3/planarity` colloca i vertici esterni nei punti $(k, k^2)$ per $k = 0, 1, 2, \dots$, che stanno su una parabola e quindi formano un poligono convesso. Risolve il sistema esattamente, sui numeri razionali:

```go file=examples/D3/planarity/planarity.go region=tutte
idx, free := map[int]int{}, []int{}
for v := 0; v < n; v++ {
    if !fixed[v] {
        idx[v] = len(free)
        free = append(free, v)
    }
}
k := len(free)
// row i: deg(v) x_v - (sum of x_w over free neighbours w) = sum of x_w over fixed neighbours w
a := make([][]*big.Rat, k)
for i, v := range free {
    a[i] = make([]*big.Rat, k+2)
    for j := range a[i] {
        a[i][j] = new(big.Rat)
    }
    a[i][i].SetInt64(int64(g.Degree(v)))
    for _, w := range g.Neighbors(v) {
        if fixed[w] {
            a[i][k].Add(a[i][k], pt[w].X)
            a[i][k+1].Add(a[i][k+1], pt[w].Y)
        } else {
            a[i][idx[w]].Sub(a[i][idx[w]], big.NewRat(1, 1))
        }
    }
}
solve(a)
for i, v := range free {
    pt[v] = Point{a[i][k], a[i][k+1]}
}
```

I test verificano, con aritmetica esatta, che due archi non si intersecano mai, per 200 triangolazioni casuali con al più 20 vertici, e per il cubo e il dodecaedro.

::: figure fig:kur-tutte-embedding {fig=d3-kur-tutte-embedding width=0.8}
Disegni di Tutte. (a) Il cubo: il quadrato interno è il quadrato esterno rimpicciolito di un fattore $1/3$. (b) Il dodecaedro con un pentagono esterno: i vertici interni si addensano verso il centro, ma ogni faccia è convessa.
:::

## Segmenti per ogni grafo planare

::: theorem thm:kur-fary (Teorema di Fáry) {lean="none: Fáry's theorem is not in Mathlib, and it needs straight-line drawings"}
Ogni grafo planare ha un disegno in cui ogni arco è un segmento.
:::

::: proof
I grafi con al più tre vertici hanno un disegno di questo tipo. Sia $G$ planare con $n \ge 4$ vertici. Per la @prop:kur-triangulation-edges, $G$ è un sottografo ricoprente di un grafo planare massimale $T$, e $T$ è 3-connesso. Ogni disegno di $T$ è una triangolazione, quindi una sua faccia è delimitata da un triangolo $C$. Il @thm:kur-tutte-embedding disegna $T$ con archi rettilinei e $C$ come triangolo esterno. Togli gli archi di $T$ che non sono in $G$.
:::

I. Fáry dimostrò questo nel 1948 con un'induzione diretta [@fary1948]. Il metodo di Tutte dà di più: il disegno viene da un sistema lineare e le sue facce sono convesse. Il suo punto debole è la grandezza dei numeri. I vertici lontani dalla faccia esterna si avvicinano tra loro, come nel dodecaedro della @fig:kur-tutte-embedding.

## Un disegno per ogni grafo 3-connesso

Per un grafo planare 3-connesso le facce non dipendono dal disegno. Un ciclo $C$ di un grafo piano 3-connesso delimita una faccia esattamente quando $C$ è un ciclo indotto e $G - V(C)$ è connesso [@diestel2017, Capitolo 4]. Questa condizione non menziona il disegno, e porta al seguente teorema di H. Whitney.

::: theorem thm:kur-whitney-unique (Teorema di Whitney sull'unicità del disegno) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
In tutti i disegni di un grafo planare 3-connesso, gli stessi cicli delimitano le facce.
:::

Quindi un grafo planare 3-connesso ha un insieme di facce e un duale. Un grafo 2-connesso può averne molti: capovolgi un lato di una 2-separazione, e alcune facce cambiano. Il cubo ha 6 facce in ogni disegno, e il metodo di Tutte può usare ciascuna di esse come faccia esterna.

::: check chk:kur-tutte
1. Disegna $K_4$ con l'@alg:kur-tutte-embedding usando un triangolo come faccia esterna. Dove si trova il quarto vertice?
2. Perché la faccia esterna deve essere una faccia di qualche disegno nel @thm:kur-tutte-embedding?
3. La ruota $W_5$ ha un mozzo unito a un ciclo di lunghezza 5. Quali cicli delimitano le sue facce?
:::
