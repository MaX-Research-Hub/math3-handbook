---
title: Esempi
source: content/A4-rings/01-rings-ideals/02-rng-examples.md
source_hash: "cfd404f1"
translator: agent
reviewed_by: ""
---

Gli anelli di numeri della @sec:rng-rings sono commutativi, e i loro prodotti di elementi non nulli sono non nulli. La maggior parte degli anelli non è così ordinata. Questa sezione raccoglie gli esempi che il resto del volume utilizza: matrici, polinomi, funzioni, anelli di interi algebrici, i quaternioni e i sottoinsiemi di un insieme.

## Anelli di matrici

Sia $R$ un anello commutativo e sia $n \geq 1$. L'insieme $M_n(R)$ delle matrici $n \times n$ a coefficienti in $R$ è un anello rispetto alla somma e al [[matrix-product|prodotto]] usuali di matrici,
$$ (A + B)_{ij} = A_{ij} + B_{ij}, \qquad (AB)_{ij} = \sum_{k=1}^{n} A_{ik} B_{kj} . $$
L'elemento zero è la matrice nulla, e l'identità è $I_n$. A1 ha dimostrato le leggi associativa e distributiva per matrici reali (@prop:product-rules), e le dimostrazioni usano solo gli assiomi dell'anello dei coefficienti. Quindi valgono su ogni anello commutativo $R$, come $\mathbb{Z}$ o $\mathbb{Z}/n$.

Per $n \geq 2$ l'anello $M_n(R)$ non è commutativo, quando $1 \neq 0$ in $R$. Sia $E_{ij}$ la matrice con $1$ in posizione $(i, j)$ e $0$ altrove. Allora
$$ E_{ij} E_{kl} = \begin{cases} E_{il} & \text{se } j = k, \\ 0 & \text{se } j \neq k . \end{cases} $$ {#eq:rng-matrix-units}
Quindi $E_{12} E_{21} = E_{11}$ ma $E_{21} E_{12} = E_{22}$. La regola dà anche prodotti di matrici non nulle che sono nulle, per esempio $E_{12} E_{12} = 0$.

## Anelli di polinomi

Sia $R$ un anello commutativo. Un polinomio con coefficienti in $R$ è un'espressione $a_0 + a_1 x + \dots + a_m x^m$ con ogni $a_i$ in $R$. Due polinomi sono uguali quando hanno gli stessi coefficienti. L'insieme $R[x]$ di questi polinomi è un anello commutativo con la somma e il prodotto usuali,
$$ \Big( \sum_i a_i x^i \Big) \Big( \sum_j b_j x^j \Big) = \sum_k c_k x^k, \qquad c_k = \sum_{i + j = k} a_i b_j . $$ {#eq:rng-poly-product}
A2 ha usato $F[x]$ per un campo $F$. Qui i coefficienti possono appartenere a un qualsiasi anello commutativo, e accadono cose nuove. In $(\mathbb{Z}/4)[x]$,
$$ (2x + 1)^2 = 4x^2 + 4x + 1 = 1 , $$
quindi un polinomio di grado 1 ha un quadrato di grado 0, e $2x + 1$ ha un inverso. Il Capitolo 5 studia gli anelli di polinomi in dettaglio. In questo capitolo ci basta la definizione, con la regola data dall'@eq:rng-poly-product.

## Anelli di funzioni

Sia $X$ un insieme e sia $R$ un anello. Le funzioni $f : X \to R$ formano un anello $R^X$ con le operazioni definite punto per punto:
$$ (f + g)(x) = f(x) + g(x), \qquad (fg)(x) = f(x)g(x) . $$
L'elemento zero è la funzione costante $0$, e l'identità è la funzione costante $1$. Ogni assioma vale perché vale in ogni punto $x$. L'anello $\mathbb{R}^{\mathbb{R}}$ di tutte le funzioni reali è un esempio. Le funzioni continue su $[0, 1]$ formano un anello $C[0, 1]$, poiché somma e prodotto di funzioni continue sono continue.

L'anello $C[0, 1]$ ha prodotti di funzioni non nulle che sono nulle. Sia $f(x) = \max(0, \tfrac12 - x)$ e $g(x) = \max(0, x - \tfrac12)$. Allora $f$ e $g$ sono continue e non nulle, e in ogni punto una di esse è $0$. Quindi $fg = 0$.

## Interi gaussiani e altri anelli di numeri

Gli interi gaussiani sono i numeri complessi $a + bi$ con $a$ e $b$ in $\mathbb{Z}$. Formano l'anello $\mathbb{Z}[i]$. La somma di due interi gaussiani è un intero gaussiano, e così pure il prodotto:
$$ (a + bi)(c + di) = (ac - bd) + (ad + bc)i . $$
Gli assiomi dell'anello valgono poiché valgono in $\mathbb{C}$. Sul piano, $\mathbb{Z}[i]$ è il reticolo dei punti a coordinate intere, come nella @fig:rng-gaussian-lattice. La moltiplicazione per $i$ manda $a + bi$ in $-b + ai$, che è un quarto di giro attorno a $0$, e quindi porta il reticolo in sé stesso.

::: figure fig:rng-gaussian-lattice {fig=a4-rng-gaussian-lattice width=0.6}
Gli interi gaussiani come reticolo dei punti a coordinate intere del piano. I quattro punti cerchiati sono $1, i, -1, -i$. Il punto $z = 2 + i$ va in $iz = -1 + 2i$ per un quarto di giro, e i punti $z, iz, -z, -iz$ sono i vertici di un quadrato attorno a $0$.
:::

 Allo stesso modo, $\mathbb{Z}[\sqrt{2}] = \{a + b\sqrt{2} : a, b \in \mathbb{Z}\}$ è un anello dentro $\mathbb{R}$, poiché
$$ (a + b\sqrt{2})(c + d\sqrt{2}) = (ac + 2bd) + (ad + bc)\sqrt{2} . $$
Il Capitolo 3 studia questi anelli $\mathbb{Z}[\sqrt{d}]$ e i loro elementi invertibili. Un fatto è già visibile: $(1 + \sqrt{2})(-1 + \sqrt{2}) = 1$, quindi $1 + \sqrt{2}$ ha un inverso in $\mathbb{Z}[\sqrt{2}]$.

## I quaternioni

A3 ha usato gli otto quaternioni $\pm 1, \pm i, \pm j, \pm k$ come gruppo (@def:cos-quaternion). L'anello di Hamilton contiene tutte le loro combinazioni a coefficienti reali. I quaternioni sono le espressioni
$$ q = a + bi + cj + dk, \qquad a, b, c, d \in \mathbb{R} , $$
sommate termine per termine e moltiplicate secondo le leggi distributive e le regole
$$ i^2 = j^2 = k^2 = ijk = -1, \qquad ij = k = -ji, \quad jk = i = -kj, \quad ki = j = -ik , $$ {#eq:rng-hamilton-rules}
dove i numeri reali commutano con $i$, $j$ e $k$. Scriviamo $\mathbb{H}$ per questo insieme.

L'associatività non è evidente dalle regole. A3 l'ha stabilita per $Q_8$ con matrici complesse $2 \times 2$, e le stesse matrici la stabiliscono qui. Mandiamo $a + bi + cj + dk$ in
$$ \begin{bmatrix} a + bi & c + di \\ -c + di & a - bi \end{bmatrix} = \begin{bmatrix} z & w \\ -\bar w & \bar z \end{bmatrix}, \qquad z = a + bi, \quad w = c + di . $$
Le immagini di $i$, $j$ e $k$ sono le matrici $\mathbf{i}$, $\mathbf{j}$ e $\mathbf{k}$ di A3, che soddisfano l'@eq:rng-hamilton-rules. La somma e il prodotto di due matrici di questa forma sono ancora di questa forma. Quindi $\mathbb{H}$ è una copia di un insieme di matrici complesse chiuso rispetto a somma e prodotto, e le leggi associativa e distributiva vi valgono. Quindi $\mathbb{H}$ è un anello, e non è commutativo.

Per $q = a + bi + cj + dk$, il coniugato è $\bar q = a - bi - cj - dk$. Un breve calcolo con l'@eq:rng-hamilton-rules dà
$$ q \bar q = \bar q q = a^2 + b^2 + c^2 + d^2 . $$ {#eq:rng-quaternion-norm}
Questo è il determinante della matrice di $q$, cioè $|z|^2 + |w|^2$. È un numero reale, ed è $0$ solo per $q = 0$. Quindi ogni $q \neq 0$ ha l'inverso $q^{-1} = \bar q / (a^2 + b^2 + c^2 + d^2)$. L'@exr:rng-quaternions-division chiede i dettagli.

## L'anello dei sottoinsiemi di un insieme

Sia $S$ un insieme, e sia $\mathcal{P}(S)$ il suo [[power-set|insieme delle parti]]. Per i sottoinsiemi $A$ e $B$, poniamo
$$ A + B = (A \setminus B) \cup (B \setminus A), \qquad AB = A \cap B . $$
La somma è la differenza simmetrica: gli elementi che appartengono a esattamente uno tra $A$ e $B$. Con queste operazioni $\mathcal{P}(S)$ è un anello commutativo. Il suo elemento zero è $\emptyset$, la sua identità è $S$, e $-A = A$, poiché $A + A = \emptyset$. Ogni elemento soddisfa $A^2 = A$. La @fig:rng-subset-ring disegna l'anello per un insieme di tre elementi.

::: figure fig:rng-subset-ring {fig=a4-rng-subset-ring width=0.95}
L'anello dei sottoinsiemi di $S = \{1, 2, 3\}$. A sinistra: gli otto sottoinsiemi, da $\emptyset$ in basso a $S$ in cima, con un segmento da ogni sottoinsieme a ogni sottoinsieme con un elemento in più. Al centro: due sottoinsiemi $A$ e $B$; la loro somma $A + B$ è la parte ombreggiata, che appartiene a esattamente uno di essi. A destra: il loro prodotto $AB = A \cap B$, ombreggiato.
:::

Gli assiomi sono più facili da verificare tramite le [[indicator-function|funzioni indicatrici]]. Mandiamo $A$ nella sua funzione indicatrice $\chi_A : S \to \mathbb{Z}/2$, con $\chi_A(s) = 1$ quando $s \in A$. Allora $\chi_{A + B} = \chi_A + \chi_B$ e $\chi_{AB} = \chi_A \chi_B$, calcolati modulo $2$ in ogni punto. Quindi $\mathcal{P}(S)$ è una copia dell'anello di funzioni $(\mathbb{Z}/2)^S$, e gli assiomi vi valgono.

## Prodotti di anelli

Per anelli $R$ e $S$, il prodotto $R \times S$ è l'insieme delle coppie $(r, s)$ con le operazioni in ogni componente:
$$ (r, s) + (r', s') = (r + r', s + s'), \qquad (r, s)(r', s') = (rr', ss') . $$
Il suo elemento zero è $(0, 0)$, e la sua identità è $(1, 1)$. In $\mathbb{Z} \times \mathbb{Z}$ gli elementi non nulli $(1, 0)$ e $(0, 1)$ hanno prodotto $(0, 0)$. Il Capitolo 7 mostra che $\mathbb{Z}/6$ e $\mathbb{Z}/2 \times \mathbb{Z}/3$ sono lo stesso anello in una nuova forma, grazie al teorema cinese dei resti.

::: check chk:rng-examples
1. Calcola $(1 + 2i)(3 - i)$ in $\mathbb{Z}[i]$ e $(1 + \sqrt{2})^2$ in $\mathbb{Z}[\sqrt{2}]$.
2. Calcola $(1 + i)(1 + j)$ e $(1 + j)(1 + i)$ in $\mathbb{H}$.
3. In $\mathcal{P}(\{1, 2, 3\})$, trova $\{1, 2\} + \{2, 3\}$ e $\{1, 2\}\{2, 3\}$. Quale insieme $X$ soddisfa $\{1, 2\} + X = \{3\}$?
4. Trova due matrici non nulle $A$ e $B$ in $M_2(\mathbb{Z})$ tali che $AB = 0$ e $BA \neq 0$.
:::
