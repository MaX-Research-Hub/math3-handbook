---
title: Le varietà proiettive sono complete
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/05-mrat-complete.md
source_hash: "e74ddf85"
translator: agent
reviewed_by: ""
---

## Un sostituto della compattezza

Nella topologia di Zariski ogni varietà è compatta nel senso dei ricoprimenti aperti, anche $\mathbb{A}^1$. Quindi questa nozione non distingue $\mathbb{A}^1$ da $\mathbb{P}^1$. La topologia offre un'altra descrizione degli spazi compatti: $K$ è compatto se e solo se per ogni spazio $Y$ la proiezione $K \times Y \to Y$ manda insiemi chiusi in insiemi chiusi. Questa funziona per le varietà.

::: definition def:mrat-complete (Varietà completa) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, which the definition of a complete variety needs"}
Una varietà quasi-proiettiva $X$ è una **varietà completa** se per ogni varietà quasi-proiettiva $Y$ la proiezione $X \times Y \to Y$ manda insiemi chiusi in insiemi chiusi.
:::

La retta $\mathbb{A}^1$ non è completa. L'iperbole $xy = 1$ è chiusa in $\mathbb{A}^1 \times \mathbb{A}^1$, e la sua immagine con $(x, y) \mapsto y$ è $\mathbb{A}^1 \setminus \{ 0 \}$, che non è chiusa. Il punto dell'iperbole sopra $y = 0$ manca perché è andato all'infinito. In $\mathbb{P}^1 \times \mathbb{A}^1$ è presente (@fig:mrat-elimination). L'equazione diventa $xy = x_0$, e sopra $y = 0$ ha la soluzione $[x_0 : x] = [0 : 1]$.

::: figure fig:mrat-elimination {fig=g7-mrat-elimination width=0.95}
Due insiemi chiusi sopra la retta con coordinata $y$, e le loro immagini su di essa. A sinistra, la parabola $y = x^2 - 1$ su $\mathbb{C}$, disegnata per $x$ reale, raggiunge ogni punto della retta. A destra, l'iperbole $xy = 1$ in $\mathbb{A}^1 \times \mathbb{A}^1$ non raggiunge il punto $0$. Le frecce indicano dove è andato il punto mancante: all'infinito.
:::

## Il teorema

::: theorem thm:mrat-complete (Le varietà proiettive sono complete) {lean="none: Mathlib has no product of quasi-projective varieties and no elimination theory, which the main theorem of elimination needs"}
Sia $X$ una varietà proiettiva e $Y$ una varietà quasi-proiettiva. Se $Z \subseteq X \times Y$ è chiuso, allora la sua immagine con la proiezione $X \times Y \to Y$ è chiusa in $Y$.
:::

::: proof
*Riduzioni.* Sia $X \subseteq \mathbb{P}^n$. Allora $X \times Y$ è chiuso in $\mathbb{P}^n \times Y$, quindi possiamo supporre $X = \mathbb{P}^n$. Un sottoinsieme di $Y$ è chiuso se la sua intersezione con ogni insieme di un ricoprimento aperto è chiusa lì. Quindi per la @prop:mrat-affine-basis possiamo supporre che $Y$ sia un sottoinsieme chiuso di un qualche $\mathbb{A}^m$. Allora $Z$ è l'insieme degli zeri comuni in $\mathbb{P}^n \times Y$ di polinomi
$$ F_1(x, y), \dots, F_r(x, y) , \qquad F_j \text{ omogeneo di grado } d_j \text{ in } x = (x_0, \dots, x_n) , $$
con coefficienti in $k[Y]$. Questa è la parte 4 della @prop:mrat-product, e un numero finito di equazioni basta per il teorema della base di Hilbert.

*Un punto fuori dall'immagine.* Fissa $q \in Y$. Le forme $F_1(x, q), \dots, F_r(x, q)$ in $S = k[x_0, \dots, x_n]$ hanno uno zero comune in $\mathbb{P}^n$ esattamente quando $q$ appartiene all'immagine. Per il Nullstellensatz proiettivo (@thm:pvar-nullstellensatz), $q$ *non* appartiene all'immagine se e solo se per un qualche $d$
$$ S_d \subseteq \bigl( F_1(x, q), \dots, F_r(x, q) \bigr) . $$ {#eq:mrat-all-forms}
Per $d \ge 0$ sia $W_d \subseteq Y$ l'insieme dei punti $q$ che soddisfano l'@eq:mrat-all-forms. Il complementare dell'immagine è l'unione di tutti i $W_d$. Quindi basta mostrare che ogni $W_d$ è aperto.

*Il rango di una matrice.* La parte di grado $d$ dell'ideale nell'@eq:mrat-all-forms è generata dai prodotti $x^\alpha F_j(x, q)$, dove $x^\alpha$ è un monomio di grado $d - d_j$. Scrivi i coefficienti di questi prodotti come righe di una matrice $A_d(q)$, con una colonna per ogni monomio di grado $d$. I suoi elementi sono funzioni in $k[Y]$. Il punto $q$ appartiene a $W_d$ esattamente quando le righe generano $S_d$, cioè quando $A_d(q)$ ha rango $N = \dim S_d$. Questo significa che un qualche minore $N \times N$ di $A_d(q)$ non è $0$. Ogni minore è un elemento di $k[Y]$, quindi $W_d$ è un'unione di aperti principali.
:::

::: example ex:mrat-rank-matrix (La matrice di due forme lineari)
Sia $X = \mathbb{P}^1$ e $Y = \mathbb{A}^1$ con coordinata $y$, e sia $Z$ dato da $F_1 = yx_0 - x_1$ e $F_2 = x_0 - yx_1$. Per $d = 1$ le righe della matrice sono i coefficienti di $F_1$ e $F_2$ in $x_0$ e $x_1$:
$$ A_1(y) = \begin{pmatrix} y & -1 \\ 1 & -y \end{pmatrix} , \qquad \det A_1(y) = 1 - y^2 . $$
Quindi $W_1$ è l'insieme aperto $y^2 \ne 1$. Per $y = \pm 1$ le forme hanno lo zero comune $[1 : y]$. Quindi l'immagine di $Z$ è $\{ 1, -1 \}$, l'insieme degli zeri del determinante.
:::

La dimostrazione è un metodo di eliminazione. L'immagine è l'insieme degli zeri comuni di tutti i minori $N \times N$ di tutte le matrici $A_d$. Per $n = 1$ e due forme $F$ e $G$ basta una matrice. È la matrice di Sylvester, il cui determinante è il risultante (@exr:mrat-resultant).

## Conseguenze

::: corollary cor:mrat-image (L'immagine di una varietà proiettiva) {lean="none: Mathlib has no completeness of projective varieties, so the closed image of a projective variety has no statement there"}
Sia $X$ una varietà proiettiva e $\varphi : X \to Y$ un morfismo verso una varietà quasi-proiettiva. Allora $\varphi(X)$ è chiuso in $Y$.
:::

::: proof
Il grafico di $\varphi$ è chiuso in $X \times Y$ per la @prop:mrat-graph, e $\varphi(X)$ è la sua immagine in $Y$.
:::

::: corollary cor:mrat-constant (Funzioni regolari su una varietà proiettiva) {lean="none: Mathlib has no regular functions on projective varieties and no completeness theorem, so their constancy has no statement there"}
Sia $X$ una varietà proiettiva e $f \in \mathcal{O}_X(X)$. Se $X$ è irriducibile, o solo connessa, allora $f$ è costante. In generale $f$ è costante su ogni componente connessa di $X$.
:::

::: proof
Consideriamo $f$ come un morfismo $X \to \mathbb{A}^1 \subseteq \mathbb{P}^1$. Per il @cor:mrat-image l'immagine è chiusa in $\mathbb{P}^1$, e non contiene il punto all'infinito. I sottoinsiemi chiusi di $\mathbb{P}^1$ diversi da $\mathbb{P}^1$ sono finiti, quindi l'immagine è finita. Se $X$ è connessa, allora l'immagine è connessa, quindi è un punto. Uno spazio irriducibile è connesso. Per l'ultimo enunciato applichiamo questo alle componenti connesse. Ognuna di esse è un'unione di alcune delle componenti irriducibili, che sono in numero finito, quindi è chiusa in $X$ e proiettiva.
:::

::: corollary cor:mrat-affine-projective (Affine e proiettiva) {lean="none: Mathlib has no completeness of projective varieties and no morphisms to affine varieties as sets of points, so this corollary has no statement there"}
Un morfismo da una varietà proiettiva irriducibile a una varietà affine è costante. Una varietà quasi-proiettiva che è insieme proiettiva e affine è un insieme finito.
:::

::: proof
Le coordinate del morfismo sono funzioni regolari, quindi sono costanti per il @cor:mrat-constant. Per il secondo enunciato applichiamo il primo all'inclusione di ogni componente irriducibile nella varietà affine.
:::

::: check chk:mrat-complete
1. L'insieme $\{ ([x_0 : x_1], y) : x_1y = x_0 \} \subseteq \mathbb{P}^1 \times \mathbb{A}^1$ è chiuso. Qual è la sua immagine in $\mathbb{A}^1$?
2. Per quali $(a, b, c, e) \in \mathbb{A}^4$ le forme lineari $as + bt$ e $cs + et$ hanno uno zero comune in $\mathbb{P}^1$? Qual è la matrice $A_1$ della dimostrazione?
3. Dai una funzione regolare non costante sulla varietà proiettiva $\{ [1 : 0], [0 : 1] \} \subseteq \mathbb{P}^1$.
:::
