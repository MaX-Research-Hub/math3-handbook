---
title: Calcolo delle forme di Killing
source: content/A9-lie-algebras/04-killing-form/03-kill-computing.md
source_hash: "a3a7ce69"
translator: agent
reviewed_by: ""
---

In questa sezione $k$ è un campo qualsiasi, e ne indichiamo la caratteristica quando è rilevante.

## L'algebra lineare generale

::: lemma lem:kill-sandwich (La traccia di un prodotto a due lati) {lean="none: a trace computation over the basis of matrix units; Mathlib does not state the trace of the maps z to azb and z to azᵀb"}
Siano $a$ e $b$ matrici $n \times n$ su $k$. L'applicazione lineare $z \mapsto azb$ sulle matrici $n \times n$ ha traccia $\operatorname{tr} a \operatorname{tr} b$. L'applicazione $z \mapsto az^{\mathsf T}b$ ha traccia $\operatorname{tr}(ab^{\mathsf T})$.
:::

::: proof
La traccia di un'applicazione lineare è la somma, su una base, del coefficiente di ciascun vettore di base nella propria immagine. La base è $E_{ij}$. L'elemento $(i, j)$ di $aE_{ij}b$ è $a_{ii}b_{jj}$, e la somma su $i$ e $j$ è $\operatorname{tr} a \operatorname{tr} b$. L'elemento $(i, j)$ di $aE_{ji}b$ è $a_{ij}b_{ij}$, e la somma è $\sum_{i,j} a_{ij}b_{ij} = \operatorname{tr}(ab^{\mathsf T})$.
:::

::: proposition prop:kill-sl-n (Le forme di Killing di $\mathfrak{gl}_n$ e $\mathfrak{sl}_n$) {lean="none: a computation of the Killing form in a basis; Mathlib does not state the Killing form of gl n or sl n"}
Sia $k$ un campo qualsiasi.

1. Su $\mathfrak{gl}_n$, $\kappa(x, y) = 2n\operatorname{tr}(xy) - 2\operatorname{tr} x \operatorname{tr} y$.
2. Su $\mathfrak{sl}_n$, $\kappa(x, y) = 2n\operatorname{tr}(xy)$.
:::

::: proof
Per $z \in \mathfrak{gl}_n$,
$$ \operatorname{ad} x \operatorname{ad} y \, z = x(yz - zy) - (yz - zy)x = xyz - xzy - yzx + zyx . $$
Per il @lem:kill-sandwich i quattro termini hanno tracce $n\operatorname{tr}(xy)$, $\operatorname{tr} x \operatorname{tr} y$, $\operatorname{tr} y \operatorname{tr} x$ e $n\operatorname{tr}(yx)$. Tenendo conto dei segni si ottiene il punto 1. Ora $\mathfrak{sl}_n$ è un ideale di $\mathfrak{gl}_n$, quindi per la @prop:kill-ideal-restriction la sua forma di Killing è la restrizione della forma del punto 1, dove le tracce di $x$ e $y$ sono $0$.
:::

Il punto 1 mostra che l'identità appartiene al radicale su $\mathfrak{gl}_n$: $\kappa(I, y) = 2n\operatorname{tr} y - 2n\operatorname{tr} y = 0$. Su $\mathfrak{gl}_2$, in caratteristica diversa da $2$, la forma ha rango $3$ e il suo radicale è la retta dei multipli di $I$ (@fig:kill-gl2).

::: figure fig:kill-gl2 {fig=a9-kill-gl2 width=0.85}
La forma di Killing di $\mathfrak{gl}_2$ su $\mathbb{R}$. A sinistra: la sua matrice nella base $E_{11}$, $E_{12}$, $E_{21}$, $E_{22}$, con i sei elementi non nulli evidenziati. A destra: il piano delle matrici diagonali $\operatorname{diag}(a, d)$, dove $\kappa(x, x) = 2(a - d)^2$. La retta spessa è il radicale, la retta dei multipli dell'identità. Su ciascuna delle due rette sottili $a - d = 1$ e $a - d = -1$, $\kappa(x, x) = 2$.
:::

::: example ex:kill-sl3 (La forma di Killing di $\mathfrak{sl}_3$)
Su $\mathfrak{sl}_3$, $\kappa(x, y) = 6\operatorname{tr}(xy)$. Usiamo la base formata dalle sei matrici $E_{ij}$ con $i \neq j$, e $h_1 = E_{11} - E_{22}$, $h_2 = E_{22} - E_{33}$. Allora $\kappa(E_{ij}, E_{ji}) = 6$, $\kappa(h_1, h_1) = \kappa(h_2, h_2) = 12$ e $\kappa(h_1, h_2) = -6$. Gli altri valori sono $0$. Quindi la matrice ha tre blocchi per le coppie $E_{ij}$, $E_{ji}$ e uno per $h_1$, $h_2$ (@fig:kill-gram-sl3), e
$$ \det = \begin{vmatrix} 0 & 6 \\ 6 & 0 \end{vmatrix}^3 \begin{vmatrix} 12 & -6 \\ -6 & 12 \end{vmatrix} = (-36)^3 \cdot 108 = -5038848 = -3 \cdot 6^8 . $$
Quindi $\kappa$ è non degenere esattamente quando la caratteristica di $k$ non è né $2$ né $3$.
:::

::: figure fig:kill-gram-sl3 {fig=a9-kill-gram-sl3 width=0.55}
La matrice $8 \times 8$ di $\kappa$ su $\mathfrak{sl}_3$ nella base $E_{12}$, $E_{13}$, $E_{21}$, $E_{23}$, $E_{31}$, $E_{32}$, $h_1$, $h_2$. I dieci elementi non nulli sono scritti ed evidenziati, e gli altri $54$ sono $0$.
:::

## Algebre ortogonali e simplettiche

Scriviamo $\mathfrak{so}_n$ per le matrici $n \times n$ antisimmetriche, e $\mathfrak{sp}_{2n}$ per le matrici $x$ di ordine $2n$ tali che $x^{\mathsf T}J + Jx = 0$. Qui $J$ ha blocchi $0$, $I_n$ nelle righe superiori e $-I_n$, $0$ in quelle inferiori. Quindi $J^{\mathsf T} = -J = J^{-1}$.

::: proposition prop:kill-classical (Le forme di Killing di $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$) {lean="none: a computation of the Killing forms of so n and sp 2n in a basis; Mathlib does not state them"}
Sia la caratteristica di $k$ diversa da $2$.

1. Su $\mathfrak{so}_n$, $\kappa(x, y) = (n - 2)\operatorname{tr}(xy)$.
2. Su $\mathfrak{sp}_{2n}$, $\kappa(x, y) = (2n + 2)\operatorname{tr}(xy)$.
:::

::: proof
Sia $N$ la dimensione delle matrici, quindi $N = n$ nel punto 1 e $N = 2n$ nel punto 2. Poniamo $\sigma(z) = -z^{\mathsf T}$ nel punto 1 e $\sigma(z) = Jz^{\mathsf T}J$ nel punto 2. Allora $\sigma$ è lineare e $\sigma(\sigma(z)) = z$, per $J^{\mathsf T} = -J$ e $J^2 = -I$. L'algebra $L$ di ciascun punto è lo spazio delle $z$ con $\sigma(z) = z$: basta moltiplicare $z^{\mathsf T}J = -Jz$ per $J$ a sinistra.

Siano $x, y \in L$ e sia $T$ l'applicazione $\operatorname{ad} x \operatorname{ad} y$ su tutto $\mathfrak{gl}_N$. L'applicazione $P = \tfrac12(\mathrm{id} + \sigma)$ manda $\mathfrak{gl}_N$ su $L$ ed è l'identità su $L$. Quindi $TP$ manda $\mathfrak{gl}_N$ in $L$ e coincide con $T$ su $L$, e
$$ \kappa_L(x, y) = \operatorname{tr}(T|_L) = \operatorname{tr}(TP) = \tfrac12\operatorname{tr} T + \tfrac12\operatorname{tr}(T\sigma) . $$
Un elemento di $L$ ha traccia $0$, poiché $\operatorname{tr} \sigma(z) = -\operatorname{tr} z$. Nel punto 2 si usa $\operatorname{tr}(Jz^{\mathsf T}J) = \operatorname{tr}(z^{\mathsf T}J^2)$. Quindi $\operatorname{tr} T = 2N\operatorname{tr}(xy)$ per la @prop:kill-sl-n.

Nel punto 1, $T\sigma(z) = -xyz^{\mathsf T} + xz^{\mathsf T}y + yz^{\mathsf T}x - z^{\mathsf T}yx$. Per il @lem:kill-sandwich la sua traccia è $-\operatorname{tr}(xy) + \operatorname{tr}(xy^{\mathsf T}) + \operatorname{tr}(yx^{\mathsf T}) - \operatorname{tr}((yx)^{\mathsf T})$. Con $x^{\mathsf T} = -x$ e $y^{\mathsf T} = -y$ si ottiene $-4\operatorname{tr}(xy)$. Quindi $\kappa_L(x, y) = \tfrac12(2n - 4)\operatorname{tr}(xy)$.

Nel punto 2, $T\sigma(z) = xyJz^{\mathsf T}J - xJz^{\mathsf T}Jy - yJz^{\mathsf T}Jx + Jz^{\mathsf T}Jyx$. Il primo termine ha traccia $\operatorname{tr}(xyJJ^{\mathsf T}) = \operatorname{tr}(xy)$. Il secondo ha $-\operatorname{tr}(xJ(Jy)^{\mathsf T}) = -\operatorname{tr}(xJy^{\mathsf T}J^{\mathsf T}) = \operatorname{tr}(xJy^{\mathsf T}J) = \operatorname{tr}(xy)$, e il terzo ha $\operatorname{tr}(yx)$ nello stesso modo. Il quarto ha $\operatorname{tr}(J(Jyx)^{\mathsf T}) = \operatorname{tr}((yx)^{\mathsf T}J^{\mathsf T}J) = \operatorname{tr}(yx)$. La somma è $4\operatorname{tr}(xy)$, e $\kappa_L(x, y) = \tfrac12(4n + 4)\operatorname{tr}(xy)$.
:::

Le costanti delle tre famiglie sono nella @fig:kill-constants. Per $n = 2$ la costante di $\mathfrak{so}_n$ è $0$, poiché $\mathfrak{so}_2$ è abeliana. Su $\mathfrak{so}_3$, con $[e_1, e_2] = e_3$, $[e_2, e_3] = e_1$ e $[e_3, e_1] = e_2$, l'@exr:kill-so3 trova $\kappa(u, v) = -2\, u \cdot v$, con determinante $-8$.

::: figure fig:kill-constants {fig=a9-kill-constants width=0.8}
Le costanti $c$ con $\kappa(x, y) = c\operatorname{tr}(xy)$, per $n$ da $2$ a $6$: $2n$ per $\mathfrak{sl}_n$, $n - 2$ per $\mathfrak{so}_n$ e $2n + 2$ per $\mathfrak{sp}_{2n}$. Ciascuna costante è scritta accanto al suo punto.
:::

## La forma di Killing dalle costanti di struttura

Siano $x_1, \dots, x_d$ una base di $L$ con $[x_i, x_j] = \sum_l c_{ij}^l x_l$. Il coefficiente di $x_a$ in $\operatorname{ad} x_i \operatorname{ad} x_j \, x_a$ è $\sum_b c_{ja}^b c_{ib}^a$. Sommando su $a$ si ottiene
$$ \kappa(x_i, x_j) = \sum_{a, b = 1}^{d} c_{ia}^{b}\, c_{jb}^{a}, $$ {#eq:kill-gram}
dove abbiamo scambiato i nomi $a$ e $b$.

::: algorithm alg:kill-gram (La matrice della forma di Killing)
Ingressi: costanti di struttura $c_{ij}^l$ di un'algebra di Lie con una base $x_1, \dots, x_d$. Uscita: la matrice $d \times d$ con gli elementi $\kappa(x_i, x_j)$.

1. Per ogni coppia $(i, j)$, parti dalla somma $0$.
2. Per ogni coppia $(a, b)$, aggiungi alla somma $c_{ia}^{b} c_{jb}^{a}$.
3. Restituisci la matrice delle somme.
:::

Il pacchetto Go esegue questo calcolo su $\mathbb{Q}$, con `c[i][a][b]` per $c_{ia}^{b}$.

```go file=examples/A9/killing/killing.go region=gram
t := new(big.Rat)
for i := range d {
    for j := range d {
        for a := range d {
            for b := range d { // the entry (a, b) of ad x_j times the entry (b, a) of ad x_i
                k[i][j].Add(k[i][j], t.Mul(c[i][a][b], c[j][b][a]))
            }
        }
    }
}
return k
```

I test del pacchetto trovano i determinanti $-128$ per $\mathfrak{sl}_2$, $-5038848$ per $\mathfrak{sl}_3$ e $-8$ per $\mathfrak{so}_3$. Trovano anche $4096$ per $\mathfrak{so}_4$ nella base delle $E_{ij} - E_{ji}$ con $i < j$.

::: check chk:kill-computing
1. Calcola $\kappa(h, h)$ in $\mathfrak{sl}_n$ per $h = E_{11} - E_{22}$ e $n \ge 2$.
2. Per quali $n \ge 1$ la forma di Killing di $\mathfrak{sp}_{2n}$ su $\mathbb{F}_5$ è uguale a $0$?
3. Usa l'@eq:kill-gram per calcolare $\kappa(x, x)$ nell'algebra con base $x$, $y$ e $[x, y] = y$.
:::
