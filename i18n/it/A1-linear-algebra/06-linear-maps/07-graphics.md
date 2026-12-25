---
title: Applicazioni lineari nella grafica al computer
source: content/A1-linear-algebra/06-linear-maps/07-graphics.md
source_hash: "5ce6ac1f"
translator: agent
reviewed_by: ""
---

Un programma che disegna una scena tridimensionale sposta ogni oggetto al suo posto, ruota la scena verso la telecamera e la proietta sullo schermo. Le rotazioni e i cambi di dimensione sono applicazioni lineari. Gli spostamenti sono traslazioni, che non sono lineari, e la proiezione divide per la profondità, e nemmeno questo è lineare. Eppure ogni scheda grafica esegue tutti questi passi come prodotti di matrici $4 \times 4$. Questa sezione mostra l'idea che rende tutto questo possibile: una coordinata in più. Il Capitolo 3 l'ha incontrata nell'@exr:translation-trick.

## Coordinate omogenee

::: definition def:homogeneous-coordinates (Coordinate omogenee)
Le **coordinate omogenee** di un punto $\mathbf{x} = (x_1, \dots, x_n)$ di $\mathbb{R}^n$ sono gli $n + 1$ numeri $(x_1, \dots, x_n, 1)$. Più in generale, ogni vettore $(y_1, \dots, y_n, w)$ di $\mathbb{R}^{n+1}$ con $w \neq 0$ dà il punto $(y_1/w, \dots, y_n/w)$ di $\mathbb{R}^n$.
:::

Quindi un punto ha molte coordinate omogenee: $(1, 2, 1)$, $(2, 4, 2)$ e $(-3, -6, -3)$ danno tutte il punto $(1, 2)$ del piano. Si divide per l'ultima componente per trovare il punto. Questa libertà è ciò che la proiezione prospettica sfrutta più avanti. Nel piano si scrive la componente in più come terza coordinata, e nello spazio come quarta coordinata $w$.

Una traslazione del piano di $(a, b)$ diventa ora un prodotto di matrici:
$$ \begin{bmatrix} 1 & 0 & a \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} x \\ y \\ 1 \end{bmatrix} = \begin{bmatrix} x + a \\ y + b \\ 1 \end{bmatrix} . $$
La matrice è un'applicazione lineare di $\mathbb{R}^3$. È uno scorrimento che mantiene ogni piano orizzontale $z = c$ e lo fa scorrere di $c(a, b)$. Sul piano $z = 1$, dove vivono i punti del piano, lo fa scorrere di $(a, b)$, come mostra la @fig:homogeneous-translation. Un'applicazione che non è lineare in $\mathbb{R}^2$ diventa la traccia di un'applicazione lineare di $\mathbb{R}^3$.

::: figure fig:homogeneous-translation {fig=a1-homogeneous-translation width=0.7}
Una traslazione come applicazione lineare. Il piano $z = 1$ contiene una copia di $\mathbb{R}^2$, con il punto $(x, y)$ in $(x, y, 1)$. Lo scorrimento di $\mathbb{R}^3$ con la matrice qui sopra mantiene fissi l'origine e il piano $z = 0$, e fa scorrere il piano $z = 1$ di $(a, b)$. Il quadrato sul piano $z = 1$ si sposta nel quadrato traslato.
:::

Anche i vettori con $w = 0$ hanno un significato. La matrice di traslazione manda $(x, y, 0)$ in $(x, y, 0)$: una traslazione sposta i punti, ma non cambia le direzioni. Perciò i programmi di grafica usano $w = 1$ per i punti e $w = 0$ per le direzioni, come la direzione della luce o la normale a una superficie.

## Applicazioni affini

Un'applicazione lineare seguita da una traslazione, $\mathbf{v} \mapsto A\mathbf{v} + \mathbf{t}$, è un'applicazione affine. Le rotazioni attorno a un punto diverso dall'origine, le riflessioni rispetto a rette che non passano per l'origine e tutti i movimenti di corpi rigidi sono applicazioni affini. In coordinate omogenee sono tutte matrici.

::: proposition prop:affine-matrix (Applicazioni affini come matrici)
Sia $A$ una matrice $n \times n$ e $\mathbf{t}$ un vettore di $\mathbb{R}^n$, e sia $M$ la matrice $(n + 1) \times (n + 1)$
$$ M = \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} . $$
Allora $M$ manda le coordinate omogenee di $\mathbf{v}$ in quelle di $A\mathbf{v} + \mathbf{t}$. Per una seconda applicazione affine $\mathbf{v} \mapsto B\mathbf{v} + \mathbf{s}$ con matrice $N$, il prodotto $MN$ è la matrice della composizione, $\mathbf{v} \mapsto A(B\mathbf{v} + \mathbf{s}) + \mathbf{t}$.
:::

::: proof
Moltiplichiamo a blocchi, come nella @sec:blocks. Intanto,
$$ \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}\begin{bmatrix} \mathbf{v} \\ 1 \end{bmatrix} = \begin{bmatrix} A\mathbf{v} + \mathbf{t} \\ 1 \end{bmatrix} . $$
Poi,
$$ \begin{bmatrix} A & \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}\begin{bmatrix} B & \mathbf{s} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} = \begin{bmatrix} AB & A\mathbf{s} + \mathbf{t} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix} , $$
che è la matrice di $\mathbf{v} \mapsto AB\mathbf{v} + (A\mathbf{s} + \mathbf{t}) = A(B\mathbf{v} + \mathbf{s}) + \mathbf{t}$.
:::

::: example ex:rotation-about-point (Rotazione attorno a un punto)
Trova la matrice della rotazione del piano di $90^\circ$ in senso antiorario attorno al punto $\mathbf{c} = (2, 1)$. Portiamo $\mathbf{c}$ nell'origine, ruotiamo e lo riportiamo al suo posto. Con $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, l'applicazione è $\mathbf{v} \mapsto R(\mathbf{v} - \mathbf{c}) + \mathbf{c} = R\mathbf{v} + (\mathbf{c} - R\mathbf{c})$. Poiché $R\mathbf{c} = (-1, 2)$, la parte di traslazione è $(3, -1)$, e
$$ M = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}\begin{bmatrix} 1 & 0 & -2 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 & 3 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix} . $$
Come verifica, $M(2, 1, 1) = (2, 1, 1)$: il centro non si muove.
:::

Il prodotto si scrive da destra verso sinistra, nell'ordine opposto ai passi, come per ogni composizione di applicazioni. Il primo passo sta a destra.

## La pipeline di un renderer

Nello spazio le matrici sono $4 \times 4$. Un renderer, la parte di un programma che disegna una scena, sottopone ogni oggetto a tre passi, come mostra la @fig:graphics-pipeline. La [matrice modello]{.idx} colloca l'oggetto nel mondo, mediante un ingrandimento, una rotazione e una traslazione. La [matrice di vista]{.idx} sposta il mondo in modo che la telecamera si trovi nell'origine e guardi lungo l'asse $z$ negativo. La [matrice di proiezione]{.idx} porta la vista sullo schermo.

::: figure fig:graphics-pipeline {fig=a1-graphics-pipeline width=0.95}
I passi di un renderer. (a) Un cubo nelle sue coordinate modello, con un vertice nell'origine. (b) La matrice modello lo colloca nel mondo, e la telecamera, disegnata come un punto nell'origine delle sue coordinate di vista, lo guarda; i raggi partono dai vertici verso la telecamera. (c) La proiezione disegna il cubo sullo schermo, dove la faccia lontana appare più piccola della faccia vicina.
:::

Una scena può avere milioni di punti, chiamati vertici. Per la @prop:affine-matrix e la regola prospettica qui sotto, ogni passo è una matrice $4 \times 4$, e tutta la catena è un unico prodotto. Il renderer calcola $M = P\,V\,M_{\text{model}}$ una volta per oggetto e poi esegue un prodotto matrice-vettore per vertice.

## Prospettiva

Mettiamo l'occhio nell'origine, rivolto lungo l'asse $z$ negativo, e mettiamo lo schermo nel piano $z = -d$, alla distanza $d$ davanti all'occhio. Il raggio dall'occhio a un punto $(x, y, z)$ con $z < 0$ incontra lo schermo nel punto
$$ \left( \frac{d\,x}{-z},\ \frac{d\,y}{-z} \right) , $$ {#eq:perspective}
per similitudine di triangoli: il punto è alla profondità $-z$, lo schermo alla profondità $d$, quindi tutte le distanze si riducono di un fattore $d/(-z)$. La @fig:perspective mostra questo di lato. L'applicazione divide per $z$, quindi non è lineare né affine: un oggetto lontano appare piccolo. Ma in coordinate omogenee la divisione non costa nulla. La matrice
$$ P = \begin{bmatrix} d & 0 & 0 & 0 \\ 0 & d & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & -1 & 0 \end{bmatrix} $$
manda $(x, y, z, 1)$ in $(d\,x,\ d\,y,\ 1,\ -z)$. Questo vettore ha $w = -z$, e la divisione per $w$ dà il punto $\bigl(d\,x/(-z),\ d\,y/(-z),\ 1/(-z)\bigr)$. Le sue prime due componenti sono l'@eq:perspective. La terza componente $1/(-z)$ è maggiore per i punti più vicini all'occhio, così il renderer può usarla per decidere quale superficie nasconde quale.

::: figure fig:perspective {fig=a1-perspective width=0.95}
La proiezione prospettica. (a) Una vista laterale: l'occhio nell'origine, lo schermo alla profondità $d$. I punti alle profondità 2 e 4 con la stessa altezza si proiettano in altezze in rapporto $2 : 1$. (b) La griglia di un pavimento sotto l'occhio. Le rette che si allontanano dall'occhio sono parallele nello spazio, ma le loro immagini si incontrano in un punto dello schermo, il punto di fuga.
:::

Per esempio, con $d = 2$ il punto $(1, 2, -4)$ va in $(2, 4, 1, 4)$, e nel punto $(0.5, 1)$ dello schermo. I punti $(1, 2, -4 - t)$ più lontani vanno in $\bigl(2/(4 + t),\ 4/(4 + t)\bigr)$, che tende a $(0, 0)$ al crescere di $t$.

Questo spiega i punti di fuga di un disegno. Una retta $\mathbf{p} + t\mathbf{u}$ nello spazio ha coordinate omogenee $(\mathbf{p} + t\mathbf{u}, 1)$, e lo stesso punto è dato da $(\mathbf{p}/t + \mathbf{u},\ 1/t)$. Al crescere di $t$ questo tende a $(\mathbf{u}, 0)$, la direzione della retta. Perciò tutte le rette con direzione $\mathbf{u}$ hanno immagini che tendono a un punto, la proiezione di $(\mathbf{u}, 0)$. Per $\mathbf{u} = (0, 0, -1)$ è il centro dello schermo, come nella @fig:perspective.

## L'algoritmo

::: algorithm alg:graphics-pipeline (Proiezione di una scena)
1. per ogni oggetto, scrivi la sua matrice modello $M_{\text{model}}$ come prodotto di ingrandimenti, rotazioni e traslazioni
2. scrivi la matrice di vista $V$ della telecamera e la matrice di proiezione $P$
3. calcola il prodotto $M = P\,V\,M_{\text{model}}$
4. per ogni vertice $\mathbf{p}$ dell'oggetto, poni $\mathbf{q} = M(\mathbf{p}, 1)$
5. | se $q_w \le 0$, salta $\mathbf{p}$: si trova dietro l'occhio
6. | disegna il punto $(q_x/q_w,\ q_y/q_w)$ dello schermo
:::

In Go, un punto riceve la coordinata in più uguale a 1, e le traslazioni e le applicazioni lineari diventano matrici $4 \times 4$:

```go file=examples/A1/graphics/transform.go region=homogeneous
// Point returns the homogeneous coordinates (x, y, z, 1) of a point.
func Point(x, y, z float64) Vec4 { return Vec4{x, y, z, 1} }

// Translate returns the matrix of the translation by (a, b, c): the
// identity with the vector of the translation in its last column.
func Translate(a, b, c float64) Mat4 {
    m := Identity()
    m[0][3], m[1][3], m[2][3] = a, b, c
    return m
}

// Linear returns the matrix that applies the 3 by 3 matrix l to the
// first three coordinates and keeps w.
func Linear(l [3][3]float64) Mat4 {
    m := Identity()
    for i := 0; i < 3; i++ {
        for j := 0; j < 3; j++ {
            m[i][j] = l[i][j]
        }
    }
    return m
}

// Apply returns the product m p.
func (m Mat4) Apply(p Vec4) Vec4 {
    var q Vec4
    for i := 0; i < 4; i++ {
        for j := 0; j < 4; j++ {
            q[i] += m[i][j] * p[j]
        }
    }
    return q
}

```

La funzione `Compose` prende i passi nell'ordine in cui agiscono e moltiplica ogni nuovo passo a sinistra:

```go file=examples/A1/graphics/transform.go region=compose
// Mul returns the product ab, the matrix of the map "first b, then a".
func Mul(a, b Mat4) Mat4 {
    var c Mat4
    for i := 0; i < 4; i++ {
        for k := 0; k < 4; k++ {
            for j := 0; j < 4; j++ {
                c[i][j] += a[i][k] * b[k][j]
            }
        }
    }
    return c
}

// Compose returns one matrix for the steps in the order in which they
// act: Compose(model, view, proj) is the product proj view model.
func Compose(steps ...Mat4) Mat4 {
    c := Identity()
    for _, s := range steps {
        c = Mul(s, c) // the new step acts after the steps before it
    }
    return c
}

```

La matrice della telecamera e la divisione per $w$ dei passi 5 e 6:

```go file=examples/A1/graphics/transform.go region=project
// Perspective returns the matrix of a camera at the origin that looks
// along the negative z-axis at the screen z = -d. It sends (x, y, z, 1)
// to (d x, d y, 1, -z), so the division by w = -z gives the point
// (d x / (-z), d y / (-z)) of the screen, and 1/(-z) for the depth.
func Perspective(d float64) Mat4 {
    return Mat4{{d, 0, 0, 0}, {0, d, 0, 0}, {0, 0, 0, 1}, {0, 0, -1, 0}}
}

// Project divides by w and returns the point (x/w, y/w) of the screen.
// It returns false for w <= 0: such a point lies behind the camera, or it
// is a direction, which has no place on the screen.
func Project(p Vec4) (x, y float64, ok bool) {
    if p[3] <= 0 {
        return 0, 0, false
    }
    return p[0] / p[3], p[1] / p[3], true
}

```

I renderer veri usano una matrice di proiezione con due numeri in più, la profondità minima e quella massima che disegnano, e riducono la profondità a un intervallo fisso. La forma è la stessa di $P$: l'ultima riga copia $-z$ in $w$. I test del file verificano l'esempio qui sopra, il punto di fuga e l'ordine dei passi.

::: pitfall pit:transform-order
L'ordine dei fattori conta. Ruotare attorno all'origine e poi traslare non è lo stesso che traslare e poi ruotare: nel secondo caso la traslazione sposta l'oggetto attorno all'origine su una circonferenza. Scrivi il prodotto con il primo passo a destra, oppure usa una funzione come `Compose` che prende i passi nel loro ordine.
:::

::: pitfall pit:w-zero
La divisione per $w$ non è un prodotto tra matrici, quindi arriva per ultima, dopo tutti i prodotti. Un punto con $w = 0$ è una direzione e non ha posto sullo schermo. Un punto con $w < 0$ dopo la proiezione si trova dietro l'occhio. La sua divisione per $w$ dà un punto sullo schermo, ma sbagliato, quindi un renderer deve rimuoverlo prima.
:::

La libreria Lean di questo libro scrive le coordinate omogenee con il tipo di indice `Fin n ⊕ Unit`, così la coordinata in più ha il proprio indice, e costruisce la matrice della @prop:affine-matrix a partire da quattro blocchi con `Matrix.fromBlocks` di Mathlib. Le due affermazioni della proposizione seguono quindi dalle regole per i prodotti a blocchi.

::: lean prop:affine-matrix
:::

::: check chk:graphics
1. Scrivi la matrice $3 \times 3$ della traslazione del piano di $(-1, 3)$ e applicala al punto $(2, 2)$.
2. Trova la matrice della rotazione del piano di $180^\circ$ attorno al punto $(1, 1)$.
3. Con $d = 1$, dove appare sullo schermo il punto $(3, 0, -6)$? E il punto $(3, 0, -12)$?
:::
