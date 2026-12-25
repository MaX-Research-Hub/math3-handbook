---
title: Le matrici come applicazioni
source: content/A1-linear-algebra/03-matrices/01-matrices-as-maps.md
source_hash: "5c34f64d"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 una matrice conteneva i coefficienti di un sistema. Qui diamo alla matrice un nome tutto suo e una vita propria.

::: definition def:matrix (Matrice)
Siano $m$ e $n$ interi positivi. Una **matrice** $m \times n$ è una tabella di $mn$ numeri reali con $m$ righe e $n$ colonne. Il numero nella riga $i$ e nella colonna $j$ di una matrice $A$ è l'elemento $a_{ij}$, e scriviamo $A = [a_{ij}]$. Due matrici sono uguali quando hanno la stessa dimensione e lo stesso elemento in ogni posizione. L'insieme di tutte le matrici $m \times n$ è $\mathbb{R}^{m \times n}$.
:::

In Lean una matrice $m \times n$ è una funzione di una posizione di riga e di una posizione di colonna, con il tipo `Matrix` di Mathlib:

::: lean def:matrix
:::

Una matrice $n \times n$ è una [matrice quadrata]{.idx}. La colonna $j$ di una matrice $m \times n$ è un vettore $\mathbf{a}_j$ in $\mathbb{R}^m$, e la riga $i$ è un elenco di $n$ numeri. Matrici della stessa dimensione si sommano elemento per elemento, e un numero moltiplica ogni elemento, come per i vettori. La matrice $m \times n$ con tutti gli elementi uguali a 0 è la [matrice nulla]{.idx} $0$.

## Una matrice muove vettori

Il [[matrix-vector-product|prodotto matrice-vettore]] del Capitolo 2 è la combinazione delle colonne con le componenti di $\mathbf{x}$ come pesi:

$$ A\mathbf{x} = x_1 \mathbf{a}_1 + x_2 \mathbf{a}_2 + \dots + x_n \mathbf{a}_n . $$

Quindi una matrice $A$ di tipo $m \times n$ prende ogni vettore $\mathbf{x}$ in $\mathbb{R}^n$ e lo manda a un vettore $A\mathbf{x}$ in $\mathbb{R}^m$. Chiamiamo $\mathbf{x} \mapsto A\mathbf{x}$ l'[applicazione di una matrice]{.idx}, e diciamo che $A$ agisce su $\mathbb{R}^n$. Prendi $\mathbf{x} = \mathbf{e}_j$, il vettore della base standard con 1 nella posizione $j$. Tutti i pesi sono 0 tranne quello di $\mathbf{a}_j$, quindi

$$ A\mathbf{e}_j = \mathbf{a}_j . $$ {#eq:columns-images}

La colonna $j$ di $A$ è il punto in cui $A$ manda $\mathbf{e}_j$. Basta questo per leggere una matrice come un disegno e per scrivere un disegno come una matrice. La @fig:columns-image lo mostra per una matrice $2 \times 2$.

::: figure fig:columns-image {fig=a1-columns-image width=0.95}
Le colonne di $A = \begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$ sono le immagini di $\mathbf{e}_1$ e $\mathbf{e}_2$. (a) Il vettore $\mathbf{x} = (1, 2)$ è $\mathbf{e}_1 + 2\mathbf{e}_2$ sulla griglia quadrata. (b) La sua immagine $A\mathbf{x} = (5, 5)$ è $\mathbf{a}_1 + 2\mathbf{a}_2$ sulla griglia generata dalle colonne.
:::

::: example ex:columns-image (Un punto e la sua immagine)
Sia $A = \begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$ e $\mathbf{x} = (1, 2)$. Allora $\mathbf{x} = 1\mathbf{e}_1 + 2\mathbf{e}_2$, e
$$ A\mathbf{x} = 1 \begin{bmatrix} 3 \\ 1 \end{bmatrix} + 2 \begin{bmatrix} 1 \\ 2 \end{bmatrix} = \begin{bmatrix} 5 \\ 5 \end{bmatrix}. $$
Il vettore $\mathbf{x}$ è un passo lungo $\mathbf{e}_1$ e due passi lungo $\mathbf{e}_2$. La sua immagine è un passo lungo $\mathbf{a}_1$ e due passi lungo $\mathbf{a}_2$, come nella @fig:columns-image. L'applicazione conserva i pesi e cambia le frecce.
:::

L'applicazione di una matrice conserva somme e multipli: $A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y}$ e $A(c\mathbf{x}) = cA\mathbf{x}$, per la @prop:mulvec-linear. Questo ha tre conseguenze che puoi vedere nella @fig:matrices-opening. L'origine resta dov'è, perché $A\mathbf{0} = \mathbf{0}$. Una retta $\mathbf{p} + t\mathbf{d}$ va nell'insieme dei punti $A\mathbf{p} + tA\mathbf{d}$, che è una retta oppure, se $A\mathbf{d} = \mathbf{0}$, un punto. I punti equidistanti su una retta, come $\mathbf{p}$, $\mathbf{p} + \mathbf{d}$, $\mathbf{p} + 2\mathbf{d}$, restano equidistanti. Quindi una griglia quadrata va in una griglia di parallelogrammi, oppure collassa.

## Una galleria di applicazioni del piano

Ogni applicazione del piano dell'elenco seguente conserva somme e multipli. Per l'@eq:columns-images, la sua matrice ha l'immagine di $\mathbf{e}_1$ come prima colonna e l'immagine di $\mathbf{e}_2$ come seconda colonna. La @fig:map-gallery mostra come ciascuna agisce su una casa.

1. La [rotazione]{.idx} di angolo $\theta$ manda $\mathbf{e}_1$ in $(\cos\theta, \sin\theta)$ e $\mathbf{e}_2$ in $(-\sin\theta, \cos\theta)$.
2. La [riflessione]{.idx} rispetto alla retta $y = x$ scambia $\mathbf{e}_1$ e $\mathbf{e}_2$.
3. Lo [scorrimento]{.idx} lascia fisso $\mathbf{e}_1$ e manda $\mathbf{e}_2$ in $(1, 1)$. I punti scivolano verso destra, e lo scivolamento è proporzionale alla loro altezza.
4. La dilatazione di fattore 2 lungo l'asse $x$ raddoppia $\mathbf{e}_1$ e lascia fisso $\mathbf{e}_2$.
5. La [proiezione]{.idx} sull'asse $x$ lascia fisso $\mathbf{e}_1$ e manda $\mathbf{e}_2$ in $\mathbf{0}$.

$$ R_\theta = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}, \quad \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}, \quad \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}. $$

::: figure fig:map-gallery {fig=a1-map-gallery width=1.0}
Cinque applicazioni del piano agiscono su una casa, in grigio prima e a colori dopo. (a) La rotazione di $90^\circ$. (b) La riflessione rispetto alla retta $y = x$. (c) Lo scorrimento. (d) La dilatazione di fattore 2 lungo l'asse $x$. (e) La proiezione sull'asse $x$, che appiattisce la casa su un segmento.
:::

::: example ex:rotation-matrix (La rotazione di 90 gradi)
Per $\theta = 90^\circ$, $\cos\theta = 0$ e $\sin\theta = 1$, quindi
$$ R_{90} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}, \qquad R_{90}\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} -y \\ x \end{bmatrix}. $$
Il punto $(2, 1)$ va in $(-1, 2)$. Il prodotto scalare è $(2, 1) \cdot (-1, 2) = 0$, quindi l'immagine è perpendicolare al punto, ed entrambi hanno lunghezza $\sqrt5$.
:::

La proiezione perde informazione: i punti $(3, 0)$ e $(3, 5)$ hanno la stessa immagine $(3, 0)$. Le altre quattro applicazioni non perdono nulla, e la @sec:inverses mostra come annullarle.

::: remark rem:every-linear-map
L'elenco potrebbe continuare. Prendi qualsiasi applicazione $T$ di $\mathbb{R}^n$ in $\mathbb{R}^m$ con $T(\mathbf{x} + \mathbf{y}) = T\mathbf{x} + T\mathbf{y}$ e $T(c\mathbf{x}) = cT\mathbf{x}$. Sia $A$ la matrice con colonne $T\mathbf{e}_1, \dots, T\mathbf{e}_n$. Allora $T\mathbf{x} = T(x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n) = x_1 T\mathbf{e}_1 + \dots + x_n T\mathbf{e}_n = A\mathbf{x}$. Quindi ogni applicazione di questo tipo è l'applicazione di una e una sola matrice. Il Capitolo 6 le chiama applicazioni lineari e parte da questo fatto.
:::

::: pitfall
Lo spostamento di ogni punto di un vettore fisso $\mathbf{b} \neq \mathbf{0}$, $\mathbf{x} \mapsto \mathbf{x} + \mathbf{b}$, non è l'applicazione di una matrice. Sposta l'origine, e l'applicazione di una matrice non lo fa mai. Nella grafica al computer si aggiunge una terza coordinata uguale a 1 per ottenere anche questi spostamenti con una matrice: è l'idea dell'@exr:translation-trick.
:::

::: check chk:matrices-as-maps
1. Scrivi la matrice $A$ di tipo $2 \times 3$ con $a_{ij} = i + j$, e calcola $A(1, 0, -1)$.
2. Trova la matrice dell'applicazione del piano che manda $\mathbf{e}_1$ in $(1, 2)$ e $\mathbf{e}_2$ in $(0, -1)$.
3. Trova la matrice della riflessione rispetto all'asse $x$, e l'immagine di $(3, 4)$.
:::
