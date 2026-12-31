---
title: Coordinate
source: content/G12-lie-groups/02-exponential-map/05-gexp-coordinates.md
source_hash: "8b1a1357"
translator: agent
reviewed_by: ""
---

L'applicazione esponenziale fornisce carte di $G$ compatibili con il prodotto. In una base $E_1, \dots, E_n$ di $\mathfrak{g}$, i numeri $(x_1, \dots, x_n)$ sono le **coordinate di primo tipo** di $\exp(x_1 E_1 + \dots + x_n E_n)$ e le **coordinate di secondo tipo** di $\exp(x_1 E_1) \exp(x_2 E_2) \cdots \exp(x_n E_n)$. In generale tutte e due sono coordinate solo nelle vicinanze di $e$.

::: proposition prop:gexp-coordinates (Coordinate di primo e secondo tipo) {lean="none: Mathlib has no exponential map of a Lie group"}
Sia $\mathfrak{g} = V_1 \oplus \dots \oplus V_k$ come spazio vettoriale. Allora l'applicazione $\Psi(X_1 + \dots + X_k) = \exp X_1 \exp X_2 \cdots \exp X_k$ con $X_i \in V_i$ è un diffeomorfismo da un intorno di $0$ su un intorno di $e$. Il caso $k = 1$ dà le coordinate di primo tipo e $k = n$ quelle di secondo tipo.
:::

::: proof
L'applicazione $\Psi$ è liscia. La velocità di $\exp(tX_1) \cdots \exp(tX_k)$ in $t = 0$ è $X_1 + \dots + X_k$. Quindi $d\Psi_0$ è l'identità e il teorema della funzione inversa è applicabile (@thm:tgt-inverse-function).
:::

::: example ex:gexp-euler (Rotazioni attorno ai tre assi)
In $SO(3)$ considera $\Psi(x, y, z) = \exp(x\hat{\mathbf{e}}_1) \exp(y\hat{\mathbf{e}}_2) \exp(z\hat{\mathbf{e}}_3)$. Per il @lem:gexp-left-velocity le velocità sinistre delle tre curve coordinate sono $R_z^{-1} R_y^{-1} \mathbf{e}_1$, $R_z^{-1} \mathbf{e}_2$ e $\mathbf{e}_3$, dove $R_y$ e $R_z$ sono la seconda e la terza rotazione. Il loro determinante è $\det(R_y^{-1} \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3) = \cos y$. Quindi le coordinate di secondo tipo degenerano per $y = \pm 90^\circ$, dove il primo e il terzo asse diventano paralleli.
:::

Nell'algebra di Heisenberg con $[X, Y] = Z$ e $Z$ centrale, la formula $X * Y = X + Y + \frac{1}{2} [X, Y]$ dà il passaggio tra le due tipi di coordinate:
$$ \exp(xX) \exp(yY) \exp(zZ) = \exp\big( xX + yY + (z + \tfrac{1}{2} xy) Z \big) . $$ {#eq:gexp-heisenberg-kinds}

## Ogni gruppo di Lie è analitico

Un'applicazione tra aperti di $\mathbb{R}^m$ e $\mathbb{R}^n$ è [[analytic-function|analitica]] reale se nelle vicinanze di ogni punto le sue componenti sono serie di potenze convergenti nelle coordinate. Somme, prodotti e composizioni di applicazioni analitiche sono analitiche, così come l'inversa locale nel teorema della funzione inversa. L'applicazione $(X, Y) \mapsto X * Y$ è analitica nelle vicinanze di $(0, 0)$. Per vederlo, si prenda la norma $|\sum x_i E_i| = K \sum |x_i|$ con $K$ abbastanza grande che $C = 1$ funzioni per i commutatori con tutte le costanti di struttura sostituite dai loro valori assoluti. Allora la dimostrazione del @thm:gexp-dynkin limita anche la somma dei valori assoluti di tutti i monomi nelle coordinate di $X$ e $Y$.

::: proposition prop:gexp-analytic (La struttura analitica) {lean="none: the proof needs the Baker, Campbell and Hausdorff formula, which Mathlib does not have"}
Esiste una palla $B$ intorno a $0$ in $\mathfrak{g}$ tale che le carte $g \exp X \mapsto X$ sugli insiemi $g \exp B$, con $g \in G$, abbiano applicazioni di transizione analitiche. In queste carte il prodotto e l'inverso di $G$ sono analitici, così come ogni omomorfismo di gruppi di Lie.
:::

::: proof
Sia $B'$ una palla su cui $\exp$ è un diffeomorfismo su un insieme aperto. Scegli $B$ abbastanza piccola che $(X * Y) * Z$ sia definita, analitica e in $B'$ per $X, Y, Z \in B$.

*Applicazioni di transizione.* Sia $g \exp X = h \exp Y$ con $X, Y \in B$, e sia $g \exp X_0 = h \exp Y_0$ un punto fisso dello stesso tipo. Allora $h^{-1} g = \exp Y_0 \exp(-X_0)$. Quindi $\exp Y = \exp Y_0 \exp(-X_0) \exp X$. Poiché $\exp$ è iniettiva su $B'$, si ha $Y = \big( Y_0 * (-X_0) \big) * X$, che è analitico in $X$.

*Operazioni.* Nelle vicinanze di un punto $(g_0, h_0)$ di $G \times G$ si ha
$$ (g_0 \exp X)(h_0 \exp Y) = g_0 h_0 \exp\big( (\operatorname{Ad}(h_0^{-1}) X) * Y \big) , \qquad (g_0 \exp X)^{-1} = g_0^{-1} \exp\big( {-\operatorname{Ad}(g_0) X} \big) . $$
La prima è analitica in $(X, Y)$ nelle vicinanze di $(0, 0)$ e la seconda è lineare. Per un omomorfismo $F$, $F(g_0 \exp X) = F(g_0) \exp(dF_e X)$ è lineare nelle carte.
:::

Quindi ogni gruppo di Lie è una varietà analitica reale con operazioni analitiche, benché la definizione richieda solo operazioni lisce.

::: check chk:gexp-coordinates
1. Usa l'@eq:gexp-heisenberg-kinds per scrivere $\exp(X + Y)$ in coordinate di secondo tipo.
2. Quali coordinate di $SO(3)$ nell'@ex:gexp-euler corrispondono a una rotazione di $90^\circ$ attorno all'asse $y$? Perché non sono coordinate in quel punto?
:::
