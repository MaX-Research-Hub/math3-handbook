---
title: Grafi su superfici
source: content/D3-graph-theory/12-kuratowski/07-kur-heawood.md
source_hash: "da0fccab"
translator: agent
reviewed_by: ""
---

Un grafo non planare potrebbe comunque ammettere un disegno senza intersezioni su un'altra superficie, come un toro. Per le colorazioni su queste superfici P. J. Heawood trovò una stima nel 1890 [@heawood1890]. Su ogni superficie chiusa tranne la bottiglia di Klein la sua stima è la risposta esatta; sulla bottiglia di Klein dà 7, ma bastano 6 colori. Per la sfera la stima è il teorema dei quattro colori, che il suo ragionamento non dimostra. Questa sezione descrive i disegni su superfici con un oggetto combinatorio, il sistema di rotazione. Non serve alcuna topologia oltre alle definizioni.

## Sistemi di rotazione

Disegna un grafo nel piano e guarda gli archi in un vertice $v$ nell'ordine antiorario. Questi ordini, uno per ogni vertice, determinano già le facce. Percorri un arco da $u$ a $v$ e in $v$ gira verso l'arco che viene dopo $vu$ nell'ordine in $v$. Un percorso di questo tipo gira attorno a una faccia e la lascia alla propria destra.

::: definition def:kur-rotation-system (Sistema di rotazione)
Un **sistema di rotazione** di un grafo $G$ è una scelta di un ordine ciclico di $N(v)$ per ogni vertice $v$. Una [freccia]{.idx} è un arco con una direzione, $(u, v)$ per un arco $uv$. La freccia dopo $(u, v)$ è $(v, w)$, dove $w$ segue $u$ nell'ordine ciclico in $v$. Un **giro di faccia** è un ciclo di frecce secondo questa regola. Indichiamo con $f$ il numero dei giri di faccia.
:::

::: lean def:kur-rotation-system
:::

La regola è una permutazione delle frecce: la freccia prima di $(v, w)$ è $(u, v)$, dove $u$ viene prima di $w$ in $v$. Così ogni freccia appartiene a un solo giro di faccia. L'@alg:kur-faces segue la regola.

::: algorithm alg:kur-faces (Tracciamento delle facce)
Input: un sistema di rotazione di un grafo.

1. marca tutte le frecce come non usate
2. per ogni freccia non usata $d$: segui la regola da $d$ finché non ritorna a $d$, marca le frecce del percorso come usate e restituiscile come un unico giro di faccia
:::

La funzione `Faces` in `examples/D3/planarity` memorizza la posizione di ogni vicino nell'ordine ciclico, così ogni passo richiede tempo costante in media:

```go file=examples/D3/planarity/planarity.go region=faces
used := make([]map[int]bool, n)
for v := range used {
    used[v] = make(map[int]bool)
}
var faces [][][2]int
for u := range r {
    for _, v := range r[u] {
        if used[u][v] {
            continue
        }
        var face [][2]int
        for a, b := u, v; !used[a][b]; {
            used[a][b] = true
            face = append(face, [2]int{a, b})
            w := r[b][(pos[b][a]+1)%len(r[b])] // the neighbour after a around b
            a, b = b, w
        }
        faces = append(faces, face)
    }
}
```

Prendi $K_4$ con vertici $0, 1, 2, 3$. Gli ordini $0: (1, 2, 3)$, $1: (0, 3, 2)$, $2: (0, 1, 3)$, $3: (0, 2, 1)$ provengono da un disegno piano e danno 4 giri di faccia di lunghezza 3. Se invece ogni vertice elenca i suoi vicini in ordine crescente, il percorso da $(0, 1)$ è $(0,1), (1,2), (2,3), (3,0)$, e le altre 8 frecce formano un unico percorso di lunghezza 8. Quindi $f = 2$ per questo sistema di rotazione.

## Il genere

Un disegno di un grafo connesso nel piano ha $n - m + f = 2$ facce per la formula di Eulero. Per altri sistemi di rotazione $n - m + f$ è minore, e diminuisce a passi di 2.

::: theorem thm:kur-genus-integer (Disuguaglianza di Eulero per i sistemi di rotazione) {lean="none: needs rotation systems and counts of faces; the proof is long"}
Per un sistema di rotazione di un grafo connesso, $2 - n + m - f$ è un numero pari e almeno 0.
:::

::: proof
Contiamo un vertice isolato come un giro di faccia a sé e dimostriamo che $\Phi = n - m + f - 2c$ è pari e al più 0, dove $c$ è il numero delle componenti connesse. Per un grafo connesso questa è l'affermazione. Togli un arco $uv$ dal sistema di rotazione, cioè togli $v$ dall'ordine in $u$ e $u$ dall'ordine in $v$. Siano $d = (u, v)$ e $d' = (v, u)$. La freccia prima di $d$ porta ora alla freccia dopo $d'$, e la freccia prima di $d'$ porta alla freccia dopo $d$. Tutti gli altri passi restano uguali.

Se $d$ e $d'$ appartengono a due giri di faccia diversi, questi due percorsi si fondono in uno e $f$ diminuisce di 1. Qui $uv$ non è un ponte, poiché un percorso che esce lungo un ponte deve tornare indietro lungo lo stesso ponte. Quindi $\Phi$ non cambia. Se $d$ e $d'$ appartengono a un unico percorso $d, A, d', B$, questo si spezza nei due percorsi $A$ e $B$, e $f$ aumenta di 1. Allora $\Phi$ aumenta di 2, oppure resta uguale quando $uv$ è un ponte e $c$ aumenta di 1. Quando tutti gli archi sono stati tolti, $\Phi = n - 0 + n - 2n = 0$. Quindi $\Phi$ era pari e al più 0 all'inizio.
:::

::: definition def:kur-genus (Genere)
Il **genere** di un sistema di rotazione di un grafo connesso è $g = (2 - n + m - f)/2$. Il genere $\gamma(G)$ di un grafo connesso $G$ è il minimo genere tra i suoi sistemi di rotazione.
:::

::: lean def:kur-genus
:::

Incolla un poligono su ogni giro di faccia di un sistema di rotazione di genere $g$. Il risultato è una superficie chiusa, una sfera con $g$ manici, e il grafo vi sta sopra senza intersezioni. I sistemi di rotazione di genere 0 sono i disegni nel piano, e un grafo connesso è planare se e solo se $\gamma(G) = 0$. Non dimostriamo questi fatti per via topologica. La dimostrazione formale del teorema dei quattro colori di G. Gonthier prende l'equazione $n - m + f = 2$ stessa come definizione di una carta piana [@gonthier2008], e la Sezione 8 ne riparla.

Il sistema di rotazione di $K_4$ con ordini crescenti ha $g = (2 - 4 + 6 - 2)/2 = 1$, quindi sta su un toro. I test in `examples/D3/planarity` provano tutti i sistemi di rotazione di $K_5$, $K_{3,3}$ e del grafo di Petersen, e trovano genere 1 per ciascuno.

La stima della @prop:planar-edge-bound si estende a tutte le superfici. In un grafo semplice connesso con $n \ge 3$ vertici, ogni giro di faccia ha lunghezza almeno 3. Quindi $3f \le 2m$, e $n - m + 2m/3 \ge 2 - 2g$ dà
$$ m \le 3(n - 2 + 2g) . $$ {#eq:kur-genus-edges}
Perciò $\gamma(G) \ge (m - 3n + 6)/6$ per ogni grafo di questo tipo.

## La stima di Heawood

Per un intero $g \ge 0$, il numero
$$ H(g) = \left\lfloor \frac{7 + \sqrt{1 + 48 g}}{2} \right\rfloor $$ {#eq:kur-heawood}
è il **numero di Heawood** di $g$. Così $H(0) = 4$, $H(1) = 7$, $H(2) = 8$ e $H(3) = 9$. Il numero $h = H(g)$ è il più grande intero tale che $(h - 3)(h - 4) \le 12 g$.

::: theorem thm:kur-heawood (Teorema di Heawood) {lean="none: needs graphs on surfaces and Euler's formula for them"}
Sia $g \ge 1$ e sia $G$ un grafo le cui componenti hanno tutte genere al più $g$. Allora $\chi(G) \le H(g)$.
:::

::: proof
Sia $h = \chi(G)$ e supponi $h \ge 8$; altrimenti $h \le 7 = H(1) \le H(g)$. Una componente di $G$ ha numero cromatico $h$ e contiene un sottografo $h$-critico $G'$, che è connesso. Restringiamo a $G'$ un sistema di rotazione di genere al più $g$ di quella componente. Per la dimostrazione del @thm:kur-genus-integer, togliere archi e vertici non abbassa $\Phi$, quindi la restrizione ha genere al più $g$. Per il @thm:vcol-critical-degree ogni vertice di $G'$ ha grado almeno $h - 1$. Con $n$ e $m$ per $G'$ e per l'@eq:kur-genus-edges,
$$ (h - 1)\, n \le 2m \le 6n - 12 + 12 g , \qquad \text{quindi} \qquad h - 7 \le \frac{12 g - 12}{n} \le \frac{12 g - 12}{h} , $$
poiché $n \ge h$ e $12 g - 12 \ge 0$. Quindi $h^2 - 7h + 12 \le 12 g$, cioè $(h - 3)(h - 4) \le 12 g$, e $h \le H(g)$.
:::

Per $g = 0$ l'ultimo passo non funziona, poiché $12 g - 12 < 0$, e la stima $H(0) = 4$ è il teorema dei quattro colori. Quindi tra le sfere con $g$ manici, il caso $g = 0$ è l'unico in cui il ragionamento di Heawood non arriva al risultato.

::: corollary cor:kur-k7-torus (Sette colori sul toro) {lean="none: needs graphs on the torus; the drawing of K_7 is explicit but long"}
I grafi sul toro sono 7-colorabili, e $K_7$ sta sul toro.
:::

::: proof
La prima affermazione è il @thm:kur-heawood con $H(1) = 7$. Per la seconda prendi i vertici $0, \dots, 6$ e l'ordine ciclico $i + 1, i + 5, i + 4, i + 6, i + 2, i + 3$ in $i$, modulo 7. L'@alg:kur-faces dà 14 giri di faccia, tutti di lunghezza 3, e $g = (2 - 7 + 21 - 14)/2 = 1$.
:::

La @fig:kur-torus disegna questo sistema di rotazione su un quadrato con i lati opposti incollati, che è il toro. Quindi 7 è la risposta esatta per il toro. G. Ringel e J. W. T. Youngs completarono il calcolo del genere dei grafi completi nel 1968 [@ringel1968].

::: theorem thm:kur-ringel-youngs (Il genere di $K_n$) {lean="none: needs graphs on surfaces; the proof is very long"}
Per $n \ge 3$, $\gamma(K_n) = \lceil (n - 3)(n - 4)/12 \rceil$.
:::

Con $h = H(g)$ si ha $(h - 3)(h - 4) \le 12 g$, quindi $K_h$ ha genere al più $g$ e richiede $h$ colori. Perciò la stima $H(g)$ è esatta per ogni $g \ge 1$, come mostra la @fig:kur-heawood.

::: figure fig:kur-torus {fig=d3-kur-torus width=0.55}
$K_7$ sul toro. I lati opposti del quadrato sono incollati. Il vertice $i$ è nel punto $(i/7, 3i/7)$, preso modulo 1. Gli archi seguono le tre direzioni $(1, 3)/7$, $(2, -1)/7$ e $(3, 2)/7$, e le 14 facce sono triangoli. Ogni coppia di vertici è adiacente, quindi servono 7 colori.
:::

::: figure fig:kur-heawood {fig=d3-kur-heawood width=0.7}
Il numero di Heawood $H(g)$ per $g = 0, 1, \dots, 10$ (punti), sotto la curva $(7 + \sqrt{1 + 48g})/2$. Per $g \ge 1$ è il massimo numero cromatico di un grafo di genere $g$. Per $g = 0$ la stima 4 richiede il teorema dei quattro colori.
:::

::: check chk:kur-heawood
1. Calcola $H(4)$ e $H(5)$.
2. Usa l'@eq:kur-genus-edges per dimostrare che $K_8$ non sta sul toro.
3. Un sistema di rotazione di un grafo connesso con 10 vertici e 20 archi ha 8 giri di faccia. Qual è il suo genere?
:::
