---
title: Sistemi lineari piani
source: content/N4-ordinary-differential-equations/02-linear-systems/04-lsys-planar.md
source_hash: "b320d081"
translator: agent
reviewed_by: ""
---

Per un sistema nel piano, $\mathbf{x}' = A\mathbf{x}$ con $A$ matrice reale $2 \times 2$, possiamo disegnare tutte le soluzioni in un'unica immagine. Ogni soluzione $\mathbf{x}(t)$ descrive una curva nel piano, la sua orbita, e una freccia sulla curva indica la direzione del tempo. Il **ritratto di fase** del sistema è il piano con una selezione di orbite che mostra il comportamento di tutte. A1 ha disegnato quattro ritratti di questo tipo (@fig:phase-gallery). Questa sezione dà loro un nome, aggiunge i casi che A1 ha omesso e dimostra che la traccia e il determinante decidono quale immagine si ottiene.

Le orbite non si intersecano. Se due orbite si incontrassero in un punto $\mathbf{p}$, con $\mathbf{x}(t_1) = \mathbf{y}(t_2) = \mathbf{p}$, allora $t \mapsto \mathbf{y}(t + t_2 - t_1)$ sarebbe una soluzione con valore $\mathbf{p}$ in $t_1$, e per il @thm:lsys-exp-solution coincide con $\mathbf{x}$. Quindi le due orbite sono la stessa curva. L'origine è sempre un equilibrio, e se $\det A \ne 0$ è l'unico.

## I quattro tipi

Siano $\lambda_1$ e $\lambda_2$ gli autovalori di $A$, e supponiamo $\det A = \lambda_1 \lambda_2 \ne 0$.

::: definition def:lsys-saddle (Sella)
L'equilibrio $\mathbf{0}$ di $\mathbf{x}' = A\mathbf{x}$ è una **sella** se gli autovalori sono reali con $\lambda_1 < 0 < \lambda_2$.
:::

::: lean def:lsys-saddle
:::

Per una sella, siano $\mathbf{v}_1$ e $\mathbf{v}_2$ autovettori. Le soluzioni sulla retta di $\mathbf{v}_1$ tendono a $\mathbf{0}$, e quelle sulla retta di $\mathbf{v}_2$ si allontanano da esso. Nelle coordinate $\mathbf{x} = y_1 \mathbf{v}_1 + y_2 \mathbf{v}_2$ le soluzioni sono $y_1 = c_1 e^{\lambda_1 t}$ e $y_2 = c_2 e^{\lambda_2 t}$, quindi $|y_1|^{\lambda_2} |y_2|^{-\lambda_1} = |c_1|^{\lambda_2} |c_2|^{-\lambda_1}$ è costante lungo ogni soluzione. Le orbite fuori dalle due rette sono curve simili a iperboli: entrano lungo la retta di $\mathbf{v}_1$ ed escono lungo la retta di $\mathbf{v}_2$. La @fig:lsys-saddle le mostra.

::: figure fig:lsys-saddle {fig=n4-lsys-saddle width=0.55}
Il ritratto di fase della sella $\mathbf{x}' = A\mathbf{x}$ con $A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$, autovalori $3$ e $-1$. Le rette degli autovettori (in evidenza) contengono le soluzioni che escono in linea retta lungo $(1, 2)$ ed entrano in linea retta lungo $(1, -2)$. Tutte le altre orbite entrano vicino alla retta stabile ed escono vicino alla retta instabile.
:::

::: definition def:lsys-node (Nodo)
L'equilibrio $\mathbf{0}$ è un **nodo** se gli autovalori sono reali e dello stesso segno. È un nodo stabile se entrambi sono negativi e un nodo instabile se entrambi sono positivi. Un nodo con $\lambda_1 = \lambda_2$ è un [nodo stellare]{.idx} se $A = \lambda_1 I$, e un [nodo degenere]{.idx} altrimenti.
:::

::: lean def:lsys-node
:::

Prendiamo un nodo stabile con $\lambda_1 < \lambda_2 < 0$ e autovettori $\mathbf{v}_1$ e $\mathbf{v}_2$. Nella soluzione $c_1 e^{\lambda_1 t}\mathbf{v}_1 + c_2 e^{\lambda_2 t}\mathbf{v}_2$, entrambi i termini decrescono, e il primo decresce più rapidamente. Se $c_2 \ne 0$, allora
$$ \frac{\mathbf{x}(t)}{e^{\lambda_2 t}} = c_1 e^{(\lambda_1 - \lambda_2)t}\mathbf{v}_1 + c_2 \mathbf{v}_2 \to c_2 \mathbf{v}_2 , $$
quindi la soluzione entra in $\mathbf{0}$ tangente alla retta di $\mathbf{v}_2$, l'autovettore del decadimento più lento. Solo le due soluzioni sulla retta di $\mathbf{v}_1$ entrano lungo $\mathbf{v}_1$. Per un nodo stellare tutte le soluzioni sono $e^{\lambda t}\mathbf{x}_0$ e le orbite sono raggi. Per un nodo degenere, l'@ex:lsys-double e la @fig:lsys-jordan-shear mostrano che le soluzioni girano ed entrano lungo l'unica retta degli autovettori. La @fig:lsys-nodes mostra i tre tipi.

::: figure fig:lsys-nodes {fig=n4-lsys-nodes width=1}
Tre nodi stabili. (a) $A = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$ con autovalori $-1$ e $-3$: le orbite entrano tangenti alla retta lenta degli autovettori $(1, 1)$. (b) Il nodo stellare $A = -I$: le orbite sono raggi. (c) Il nodo degenere $A = \begin{bmatrix} -1 & 1 \\ 0 & -1 \end{bmatrix}$: una sola retta degli autovettori, e le orbite girano per entrare lungo questa retta.
:::

::: definition def:lsys-focus (Fuoco)
L'equilibrio $\mathbf{0}$ è un **fuoco**, o punto di spirale, se gli autovalori sono $a \pm ib$ con $b \ne 0$ e $a \ne 0$. È stabile se $a < 0$ e instabile se $a > 0$.
:::

::: lean def:lsys-focus
:::

::: definition def:lsys-center (Centro)
L'equilibrio $\mathbf{0}$ è un **centro** se gli autovalori sono $\pm ib$ con $b \ne 0$.
:::

::: lean def:lsys-center
:::

Per la @prop:lsys-real-pair, nelle coordinate della base $(\mathbf{u}, \mathbf{w})$ ogni soluzione è $e^{at}$ moltiplicato per una rotazione di velocità angolare $b$. Quindi in queste coordinate le orbite di un fuoco sono spirali logaritmiche $r = r_0 e^{-(a/b)\theta}$, e le orbite di un centro sono circonferenze. Nelle coordinate originali le circonferenze diventano ellissi e le spirali vengono deformate, come mostra la @fig:lsys-spirals. Una spirale si avvolge comunque infinite volte attorno a $\mathbf{0}$, e un'ellisse è comunque un'orbita chiusa: ogni soluzione di un centro è periodica con periodo $2\pi/b$.

Il senso di rotazione si legge direttamente da $A$. In coordinate polari l'angolo di una soluzione varia alla velocità
$$ \theta' = \frac{x_1 x_2' - x_2 x_1'}{x_1^2 + x_2^2} = \frac{a_{21} x_1^2 + (a_{22} - a_{11}) x_1 x_2 - a_{12} x_2^2}{x_1^2 + x_2^2} . $$
La forma quadratica al numeratore ha discriminante $(a_{22} - a_{11})^2 + 4a_{12}a_{21} = T^2 - 4D$, nella notazione della parte seguente, che è negativo per un fuoco e per un centro. Quindi la forma ha un solo segno sull'intero piano privato di $\mathbf{0}$, il segno del suo valore $a_{21}$ in $(1, 0)$. La rotazione è antioraria se $a_{21} > 0$ e oraria se $a_{21} < 0$.

::: figure fig:lsys-spirals {fig=n4-lsys-spirals width=0.75}
(a) Il fuoco stabile $A = \begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$ dell'@ex:lsys-spiral-exp, autovalori $-1 \pm 2i$. Le orbite si avvolgono in senso antiorario verso $\mathbf{0}$, poiché $a_{21} = 1 > 0$. (b) Il centro $A = \begin{bmatrix} 0 & 1 \\ -4 & 0 \end{bmatrix}$, autovalori $\pm 2i$. Le orbite sono le ellissi $4x_1^2 + x_2^2 = \text{const}$, percorse in senso orario.
:::

## Il piano traccia-determinante

Il polinomio caratteristico di $A$ è $x^2 - Tx + D$ con $T = \operatorname{tr} A$ e $D = \det A$. Le sue radici sono
$$ \lambda_{1,2} = \frac{T}{2} \pm \sqrt{\frac{T^2}{4} - D} , $$ {#eq:lsys-eigen-td}
quindi i due numeri $T$ e $D$ fissano gli autovalori e perciò il tipo dell'equilibrio. Il **piano traccia-determinante** è il piano con coordinate $(T, D)$, in cui ogni matrice $2 \times 2$ è un punto.

::: theorem thm:lsys-classification (Classificazione dei sistemi piani)
Sia $A$ una matrice reale $2 \times 2$ con $T = \operatorname{tr} A$ e $D = \det A \ne 0$. L'equilibrio $\mathbf{0}$ di $\mathbf{x}' = A\mathbf{x}$ è

1. una sella se $D < 0$;
2. un nodo se $0 < D < T^2/4$, e un nodo stellare o un nodo degenere se $D = T^2/4$;
3. un fuoco se $D > T^2/4$ e $T \ne 0$;
4. un centro se $D > 0$ e $T = 0$.

Nei casi 2 e 3 l'equilibrio è stabile quando $T < 0$ e instabile quando $T > 0$. Tutte le soluzioni tendono a $\mathbf{0}$ per $t \to \infty$ esattamente quando $T < 0$ e $D > 0$.
:::

::: proof
Il prodotto degli autovalori è $D$ e la loro somma è $T$. Se $T^2/4 - D \ge 0$, gli autovalori sono reali per l'@eq:lsys-eigen-td. Allora $D < 0$ significa segni opposti, una sella, e $D > 0$ significa segni uguali, un nodo, il cui segno è quello di $T$; gli autovalori sono uguali esattamente quando $D = T^2/4$. Se $T^2/4 - D < 0$, allora $D > 0$ e gli autovalori sono $T/2 \pm ib$ con $b \ne 0$: un fuoco se $T \ne 0$ e un centro se $T = 0$, stabile quando $T < 0$. Questi casi coprono tutti i $(T, D)$ con $D \ne 0$. L'ultimo enunciato è il @cor:dyn-trace-det; segue anche dalle descrizioni sopra, poiché le soluzioni tendono a $\mathbf{0}$ per i nodi e i fuochi stabili, e non per le selle, i tipi instabili o i centri.
:::

::: lean thm:lsys-classification
:::

La @fig:lsys-trace-det disegna la classificazione. La retta $D = 0$ e la parabola $D = T^2/4$ dividono il piano in regioni, e il semiasse positivo di $D$ contiene i centri.

::: figure fig:lsys-trace-det {fig=n4-lsys-trace-det width=1}
Il piano traccia-determinante. Sotto l'asse $D = 0$ si trovano le selle. Sopra, la parabola $D = T^2/4$ (in evidenza) separa i nodi (fuori) dai fuochi (dentro), e il semiasse $T = 0$, $D > 0$ contiene i centri. La metà sinistra è stabile, la metà destra instabile. In ogni regione c'è un piccolo ritratto.
:::

Un punto nelle regioni aperte del piano resta nella sua regione quando gli elementi di $A$ variano poco, poiché $T$ e $D$ dipendono continuamente dagli elementi. Quindi le selle, i nodi con autovalori distinti e i fuochi mantengono il loro tipo sotto piccole variazioni. Un centro no: una piccola variazione di $A$ rende $T \ne 0$, e le orbite chiuse si aprono in spirali. Nemmeno i nodi stellari e degeneri, sulla parabola, lo mantengono. Il Capitolo 9 torna su questo punto, perché decide quando un sistema non lineare vicino a un equilibrio assomiglia alla sua parte lineare.

## I casi degeneri

Se $D = 0$, allora $0$ è un autovalore, e il nucleo di $A$ è una retta di equilibri o un intero piano di equilibri. Se $A = 0$ ogni punto è un equilibrio. Se $A \ne 0$ e $T \ne 0$, l'altro autovalore è $T$ con un autovettore $\mathbf{v}$, e le soluzioni sono $\mathbf{x}(t) = \mathbf{p} + c e^{Tt}\mathbf{v}$ con $\mathbf{p}$ nel nucleo. Percorrono rette parallele verso la retta degli equilibri se $T < 0$, e si allontanano da essa se $T > 0$. Se $A \ne 0$ e $T = D = 0$, allora $A^2 = 0$, le soluzioni sono $\mathbf{x}_0 + tA\mathbf{x}_0$, e l'immagine è il taglio della @fig:lsys-jordan-shear.

## Classificare con un programma

La classificazione consiste in pochi confronti. Il programma seguente restituisce il tipo e se tutte le soluzioni tendono a $\mathbf{0}$. Tratta i valori entro una tolleranza $\varepsilon$ dalla retta, dalla parabola o dall'asse come se vi stessero sopra. Le tracce e i determinanti calcolati portano errori di arrotondamento, e un confronto di uguaglianza esatta non segnalerebbe quasi mai un centro.

::: algorithm alg:lsys-classify (Il tipo di un sistema piano)
1. $\Delta \gets T^2 - 4D$
2. se $|D| \le \varepsilon$: restituisci degenere
3. se $D < 0$: restituisci sella
4. se $|T| \le \varepsilon$: restituisci centro
5. se $|\Delta| \le \varepsilon$: restituisci nodo degenere o stellare, stabile se $T < 0$
6. se $\Delta > 0$: restituisci nodo, stabile se $T < 0$
7. restituisci fuoco, stabile se $T < 0$
:::

```go file=examples/N4/linear/linear.go region=classify
disc := tr*tr - 4*det
switch {
case math.Abs(det) <= eps:
    return Degenerate, false
case det < 0:
    return Saddle, false
case math.Abs(tr) <= eps:
    return Center, false
case math.Abs(disc) <= eps:
    return DegenerateNode, tr < 0
case disc > 0:
    return Node, tr < 0
default:
    return Focus, tr < 0
}
```

::: pitfall pit:lsys-portrait-not-graph
Un ritratto di fase non mostra il tempo. Due soluzioni sulla stessa spirale possono essere molto lontane nel tempo, e la lunghezza di un arco non dice nulla sul tempo che la soluzione impiega a percorrerlo. Per vedere il tempo, disegna le coordinate in funzione di $t$, come nella @fig:lsys-opening.
:::

::: check chk:lsys-planar
1. Classifica $\mathbf{x}' = A\mathbf{x}$ per $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ e per $A = \begin{bmatrix} -1 & 2 \\ -2 & -1 \end{bmatrix}$.
2. Per quali $c \ge 0$ la molla $y'' + cy' + y = 0$ è un fuoco, un nodo o un centro?
3. Una sella ha autovalori $-1$ e $2$. Lungo quale retta degli autovettori le orbite lasciano un intorno di $\mathbf{0}$?
:::
