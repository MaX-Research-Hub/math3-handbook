---
title: Kernel definiti positivi
source: content/C5-data-analysis/11-kernel-methods/02-krn-kernels.md
source_hash: "5af3131c"
translator: agent
reviewed_by: ""
---

Un prodotto scalare di caratteristiche dà matrici di Gram semidefinite positive. Questa sezione prende questa proprietà come definizione, trova regole per costruire nuovi kernel a partire da quelli esistenti e dimostra che il kernel gaussiano ha questa proprietà. La @sec:krn-rkhs dimostra che la proprietà è sufficiente: ogni funzione di questo tipo è un prodotto scalare di una mappa delle caratteristiche.

## La definizione

In tutto questo capitolo $\mathcal{X}$ è un insieme non vuoto, l'insieme dei dati possibili. Spesso $\mathcal{X} = \mathbb{R}^p$, ma può anche essere un insieme di stringhe o di grafi.

::: definition def:krn-kernel (Kernel definito positivo)
Una funzione $k \colon \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ è un **kernel definito positivo** su $\mathcal{X}$ se $k(x, y) = k(y, x)$ per ogni $x, y$ e se per ogni $n \ge 1$ e per ogni scelta dei punti $x_1, \dots, x_n \in \mathcal{X}$ la matrice di Gram $K \in \mathbb{R}^{n \times n}$ con $K_{ij} = k(x_i, x_j)$ è semidefinita positiva (@def:positive-semidefinite). Cioè, per ogni $c \in \mathbb{R}^n$,
$$ c^{\mathsf T} K c = \sum_{i = 1}^n \sum_{j = 1}^n c_i c_j \, k(x_i, x_j) \ge 0 . $$ {#eq:krn-psd}
:::

::: lean def:krn-kernel
:::

Il nome è una tradizione. Le matrici di Gram devono essere solo semidefinite positive, e alcuni autori usano l'espressione «kernel semidefinito positivo» per la stessa nozione. Con $n = 1$ la definizione dà $k(x, x) \ge 0$. Con $n = 2$ la matrice ha determinante non negativo, quindi $k(x, y)^2 \le k(x, x) \, k(y, y)$, la disuguaglianza di Cauchy-Schwarz per il kernel.

Non ogni funzione simmetrica è un kernel. La distanza al quadrato $k(x, y) = \lVert x - y \rVert^2$ ha matrice di Gram $\begin{pmatrix} 0 & d \\ d & 0 \end{pmatrix}$ in due punti con $d = \lVert x - y \rVert^2 > 0$. Il suo determinante è $-d^2 < 0$, quindi ha un autovalore negativo.

## Nuovi kernel da quelli esistenti

L'esempio fondamentale è un prodotto scalare di caratteristiche. Gli altri si ottengono da esso con somme, prodotti e limiti. Per i prodotti serve un teorema di Schur sul prodotto elemento per elemento $(A \circ B)_{ij} = A_{ij} B_{ij}$ di due matrici della stessa dimensione.

::: theorem thm:krn-schur (Teorema del prodotto di Schur)
Se $A, B \in \mathbb{R}^{n \times n}$ sono semidefinite positive, allora anche $A \circ B$ lo è.
:::

::: proof
Per il teorema spettrale (@thm:spectral-real), $B = \sum_{l = 1}^n \mu_l v_l v_l^{\mathsf T}$ con autovalori $\mu_l \ge 0$ e autovettori ortonormali $v_l$. Allora $B_{ij} = \sum_l \mu_l v_{li} v_{lj}$ e per $c \in \mathbb{R}^n$
$$ c^{\mathsf T} (A \circ B) c = \sum_{l = 1}^n \mu_l \sum_{i, j} (c_i v_{li}) A_{ij} (c_j v_{lj}) = \sum_{l = 1}^n \mu_l \, (c \circ v_l)^{\mathsf T} A \, (c \circ v_l) \ge 0 , $$
poiché ogni $\mu_l \ge 0$ e ogni forma quadratica di $A$ è non negativa.
:::

::: lean thm:krn-schur
:::

::: proposition prop:krn-closure (Regole per i kernel)
Siano $k_1$ e $k_2$ kernel definiti positivi su $\mathcal{X}$.

1. Se $\varphi$ manda $\mathcal{X}$ in uno spazio con prodotto scalare $V$, allora $k(x, y) = \langle \varphi(x), \varphi(y) \rangle$ è un kernel definito positivo.
2. Per $a, b \ge 0$, la funzione $a k_1 + b k_2$ è un kernel definito positivo.
3. Il prodotto $k_1(x, y) \, k_2(x, y)$ è un kernel definito positivo.
4. Se i kernel definiti positivi $k_m$ convergono a $k(x, y)$ per ogni coppia $(x, y)$, allora $k$ è un kernel definito positivo.
5. Se $q(t) = \sum_m a_m t^m$ è un polinomio con tutti gli $a_m \ge 0$, allora $q(k_1(x, y))$ è un kernel definito positivo, e lo è anche $\exp(k_1(x, y))$.
6. Per ogni funzione $f \colon \mathcal{X} \to \mathbb{R}$, la funzione $f(x) \, k_1(x, y) \, f(y)$ è un kernel definito positivo.
:::

::: proof
La simmetria è evidente in ogni caso. Fissa i punti $x_1, \dots, x_n$, un vettore $c \in \mathbb{R}^n$ e siano $K_1$ e $K_2$ le matrici di Gram di $k_1$ e $k_2$.

1. $\sum_{i, j} c_i c_j \langle \varphi(x_i), \varphi(x_j) \rangle = \big\lVert \sum_i c_i \varphi(x_i) \big\rVert^2 \ge 0$, per la linearità del prodotto scalare in ogni argomento.
2. $c^{\mathsf T} (a K_1 + b K_2) c = a \, c^{\mathsf T} K_1 c + b \, c^{\mathsf T} K_2 c \ge 0$.
3. La matrice di Gram del prodotto è $K_1 \circ K_2$, che è semidefinita positiva per il @thm:krn-schur.
4. Ogni forma quadratica $\sum_{i, j} c_i c_j k_m(x_i, x_j)$ è almeno 0, e il limite di numeri che sono almeno 0 è almeno 0.
5. La funzione costante 1 è un kernel per la parte 1, con $\varphi(x) = 1 \in \mathbb{R}$. Per la parte 3 e per induzione, ogni potenza $k_1^m$ è un kernel, e per la parte 2 lo è anche $q(k_1)$. Le somme parziali di $\exp(t) = \sum_m t^m / m!$ hanno coefficienti non negativi e convergono per ogni $t$, quindi la parte 4 dà $\exp(k_1)$.
6. Sia $F$ la matrice diagonale con elementi $f(x_i)$. La matrice di Gram è $F K_1 F$, e $c^{\mathsf T} F K_1 F c = (F c)^{\mathsf T} K_1 (F c) \ge 0$.
:::

::: lean prop:krn-closure
:::

La parte 1 con $\varphi(x) = x$ mostra che il kernel lineare $\langle x, y \rangle$ su $\mathbb{R}^p$ è definito positivo. La sua matrice di Gram è la matrice di Gram $X X^{\mathsf T}$ del Capitolo 1 (@def:dmx-gram). Con le parti 2 e 5, il kernel polinomiale $(\langle x, y \rangle + r)^d$ è definito positivo per $r \ge 0$ e per ogni grado $d$. Con $r = 0$ e $d = 2$ nel piano è il prodotto scalare delle caratteristiche $(x_1^2, \sqrt2 \, x_1 x_2, x_2^2)$, come mostra l'@exr:krn-square-features.

## Il kernel gaussiano

Per un'ampiezza $\sigma > 0$, il **kernel gaussiano** su $\mathbb{R}^p$ è
$$ k(x, y) = \exp\Big( -\frac{\lVert x - y \rVert^2}{2 \sigma^2} \Big) . $$ {#eq:krn-gaussian}
Dipende solo dalla distanza dei due punti. Vale 1 quando $x = y$ e decresce verso 0 al crescere della distanza, su una scala determinata da $\sigma$.

::: proposition prop:krn-gaussian (Il kernel gaussiano è definito positivo)
Per ogni $\sigma > 0$, il kernel gaussiano @eq:krn-gaussian è un kernel definito positivo su $\mathbb{R}^p$.
:::

::: proof
Sviluppa il quadrato, $\lVert x - y \rVert^2 = \lVert x \rVert^2 - 2 \langle x, y \rangle + \lVert y \rVert^2$. Allora
$$ k(x, y) = f(x) \, \exp\Big( \frac{\langle x, y \rangle}{\sigma^2} \Big) \, f(y) , \qquad f(x) = \exp\Big( -\frac{\lVert x \rVert^2}{2 \sigma^2} \Big) . $$
La funzione $\langle x, y \rangle / \sigma^2$ è un multiplo positivo del kernel lineare, quindi è un kernel per le parti 1 e 2 della @prop:krn-closure. Il suo esponenziale è un kernel per la parte 5, e i fattori $f(x)$ e $f(y)$ conservano questa proprietà per la parte 6.
:::

::: lean prop:krn-gaussian
:::

La dimostrazione fornisce una mappa delle caratteristiche di dimensione infinita. La serie dell'esponenziale ha il termine $\langle x, y \rangle^m / (\sigma^{2m} m!)$ per ogni grado $m$, un prodotto scalare dei monomi di grado $m$, con pesi che decrescono rapidamente con il grado.

La @fig:krn-kernels disegna le funzioni $k(\cdot, y)$ di tre kernel sulla retta. Una somma $\sum_i \alpha_i k(\cdot, x_i)$ di funzioni lineari è ancora lineare, mentre una somma di campane può assumere quasi qualsiasi forma. È per questo che il kernel gaussiano può adattarsi a frontiere e tendenze curve.

::: figure fig:krn-kernels {fig=c5-krn-kernels width=0.95}
Le funzioni $x \mapsto k(x, y)$ su $[-2, 2]$ per $y = -1$, $0.5$ e $1$. (a) Il kernel lineare $xy$. (b) Il kernel polinomiale $(1 + xy)^2$, che vale 1 in $x = 0$. Le curve per $y = -1$ e $y = 1$ raggiungono 9 a un estremo. (c) Il kernel gaussiano di ampiezza 1, una campana di altezza 1 centrata in $y$.
:::

## L'ampiezza

L'ampiezza stabilisce che cosa vuol dire «vicino». Per una mappa delle caratteristiche $\varphi$ del kernel gaussiano, $k(x, x) = 1$ vuol dire che le caratteristiche stanno sulla sfera unitaria, e
$$ \lVert \varphi(x) - \varphi(y) \rVert^2 = k(x, x) + k(y, y) - 2 k(x, y) = 2 - 2 k(x, y) . $$
Due punti a distanza molto minore di $\sigma$ hanno caratteristiche vicine. Due punti a distanza molto maggiore di $\sigma$ hanno caratteristiche quasi ortogonali.

La @fig:krn-gram mostra la matrice di Gram di 40 punti degli anelli per tre ampiezze. Per $\sigma \to 0$ essa tende all'identità, e per $\sigma \to \infty$ alla matrice con tutti gli elementi uguali a 1. Nessuno dei due limiti conserva informazioni sui dati. Un'ampiezza utile sta tra le distanze interne a un gruppo e le distanze tra gruppi.

::: figure fig:krn-gram {fig=c5-krn-gram width=0.95}
La matrice di Gram gaussiana di 40 punti degli anelli simulati, 20 per anello, ordinati per angolo, per le ampiezze $\sigma = 0.3$, 1 e 3. Una cella è scura quando l'elemento è vicino a 1 e bianca quando è vicino a 0. (a) $\sigma = 0.3$: una fascia lungo la diagonale, con tutti gli elementi tra gli anelli inferiori a $10^{-4}$. (b) $\sigma = 1$: l'anello interno forma un blocco più scuro rispetto agli elementi tra gli anelli, e l'elemento massimo tra gli anelli è 0.285. (c) $\sigma = 3$: ogni elemento tra gli anelli è almeno 0.377.
:::

::: check chk:krn-kernels
1. Dimostra che $k(x, y) = \min(x, y)$ su $\{1, 2\}$ ha matrice di Gram semidefinita positiva nei punti 1 e 2.
2. La funzione $k(x, y) = \langle x, y \rangle - 1$ è un kernel definito positivo su $\mathbb{R}^p$? Prova con un solo punto.
3. Per il kernel gaussiano di ampiezza $\sigma$, a quale distanza si ha $k(x, y) = 1/2$?
:::
