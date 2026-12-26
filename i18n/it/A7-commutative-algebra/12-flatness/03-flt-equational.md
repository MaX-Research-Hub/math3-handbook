---
title: Il criterio algebrico
source: content/A7-commutative-algebra/12-flatness/03-flt-equational.md
source_hash: "6838407f"
translator: agent
reviewed_by: ""
---

Nella @sec:flt-opening una nuova relazione $x \cdot u + xu \cdot (-1) = 0$ ha mostrato che lo scoppiamento non è piatto. Il criterio algebrico afferma che questo è l'unico modo in cui la piattezza può venire meno.

::: definition def:flt-trivial-relation (Relazione banale)
Sia $M$ un $A$-modulo, $a_1, \dots, a_n \in A$ e $x_1, \dots, x_n \in M$ con $\sum_i a_i x_i = 0$. Questa relazione è una **relazione banale** quando esistono $y_1, \dots, y_q \in M$ e $b_{ij} \in A$ tali che
$$ x_i = \sum_{j = 1}^{q} b_{ij} y_j \ \text{ per ogni } i, \qquad \sum_{i = 1}^{n} a_i b_{ij} = 0 \ \text{ per ogni } j . $$ {#eq:flt-trivial}
:::

::: lean def:flt-trivial-relation
:::

Le equazioni del secondo gruppo stanno in $A$ e non riguardano $M$. Da esse segue $\sum_i a_i x_i = \sum_j \bigl(\sum_i a_i b_{ij}\bigr) y_j = 0$. In forma matriciale, con riga $a = (a_i)$ e colonne $x = (x_i)$, $y = (y_j)$, la relazione $ax = 0$ è banale quando $x = By$ con $aB = 0$ (@fig:flt-equational). In $M = A$ ogni relazione è banale, con $q = 1$, $y_1 = 1$ e $b_{i1} = x_i$. In $M = \mathbb{Z}/2$ su $\mathbb{Z}$ la relazione $2 \cdot \bar 1 = 0$ non lo è. Servirebbero $b_{1j} \in \mathbb{Z}$ con $2 b_{1j} = 0$ e $\bar 1 = \sum_j b_{1j} y_j$, quindi tutti i $b_{1j}$ sarebbero $0$, e anche $\bar 1 = 0$.

::: figure fig:flt-equational {fig=a7-flt-equational width=0.9}
Una relazione $ax = 0$ in $M$ e la sua scomposizione $x = By$ con $aB = 0$. Gli elementi di $a$ e $B$ appartengono ad $A$, quelli di $x$ e $y$ a $M$. I numeri mostrano $6x_1 - 4x_2 = 0$ in $M = \mathbb{Z}$, con $x = (4, 6)$, $B = (2, 3)$ e $y = 2$.
:::

::: theorem thm:flt-equational (Il criterio algebrico)
Per un $A$-modulo $M$ le condizioni seguenti sono equivalenti.

1. $M$ è piatto.
2. Ogni relazione in $M$ è banale.
3. Un numero finito di relazioni è banale simultaneamente: se $P$ è una matrice $m \times n$ su $A$ e $x \in M^n$ è una colonna con $Px = 0$, allora $x = By$ per una certa matrice $B$ su $A$, di tipo $n \times q$, con $PB = 0$ e un certo $y \in M^q$.
:::

::: proof
*1 implica 3.* Sia $K$ il nucleo di $P : A^n \to A^m$. La successione $0 \to K \to A^n \to A^m$ è esatta, quindi tensorizzando con $M$ si ottiene una successione esatta
$$ 0 \longrightarrow K \otimes_A M \longrightarrow M^n \xrightarrow{\ P\ } M^m . $$ {#eq:flt-kernel}
Poiché $Px = 0$, l'elemento $x$ è l'immagine di un certo $\sum_{j = 1}^q b_j \otimes y_j$ con $b_j \in K$ e $y_j \in M$. Sia $B$ la matrice con colonne $b_1, \dots, b_q$. Allora $PB = 0$ e $x = \sum_j b_j y_j = By$.

*3 implica 2.* Questo è il caso $m = 1$.

*2 implica 1.* Per il @thm:flt-ideal-criterion basta mostrare che $\mu_I$ è iniettiva per ogni ideale $I$. Sia $z = \sum_i a_i \otimes x_i \in I \otimes_A M$ con $\sum_i a_i x_i = 0$. Con l'@eq:flt-trivial,
$$ z = \sum_i a_i \otimes \sum_j b_{ij} y_j = \sum_j \Bigl(\sum_i a_i b_{ij}\Bigr) \otimes y_j = 0 , $$
poiché i $b_{ij}$ appartengono ad $A$ e si possono spostare da un lato all'altro del segno $\otimes$.
:::

::: lean thm:flt-equational
:::

Questo è il **criterio algebrico per la piattezza**. Trasforma la piattezza in una proprietà di sistemi finiti di equazioni lineari: ogni soluzione in $M$ è una combinazione di soluzioni in $A$. Il punto 3 si può ricavare dal punto 2 direttamente, senza prodotti tensoriali (@exr:flt-equational).

## Costruire moduli piatti

Le somme dirette di moduli piatti e i loro addendi diretti sono piatti (@prop:injf-projective-flat). Il criterio aggiunge i limiti diretti. Sia $(M_i)$ una famiglia di moduli indicizzata da un insieme *diretto*, in cui per ogni coppia di indici ce n'è un terzo maggiore di entrambi, con applicazioni $M_i \to M_j$ per $i \le j$ compatibili con la composizione. Il loro *limite diretto* $M$ è un modulo con applicazioni $M_i \to M$ compatibili con le applicazioni $M_i \to M_j$. Ogni elemento di $M$ è l'immagine di un elemento di un certo $M_i$, e un elemento di $M_i$ va a $0$ in $M$ solo se va a $0$ già in un certo $M_j$. Un esempio è l'unione di una famiglia di sottomoduli in cui due qualsiasi sono sempre contenuti in un terzo.

::: proposition prop:flt-limits (Moduli piatti per costruzione)
1. Un limite diretto di $A$-moduli piatti è piatto.
2. Se $M$ è un $A$-modulo piatto e $S \subseteq A$ è un insieme moltiplicativo, allora $S^{-1}M$ è un $A$-modulo piatto.
:::

::: proof
1. Sia $\sum_i a_i x_i = 0$ nel limite diretto $M$, con un numero finito di $x_i$. Provengono da elementi $x_i'$ di un certo $M_j$. L'elemento $\sum_i a_i x_i'$ va a $0$ in $M$, quindi, passando a un indice maggiore, è $0$ in $M_j$. Questa relazione è banale, poiché $M_j$ è piatto. Le immagini in $M$ degli elementi $y$ dell'@eq:flt-trivial, con gli stessi $b_{ij}$, mostrano che $\sum_i a_i x_i = 0$ è banale.
2. Sia $\sum_i a_i (x_i/s) = 0$ in $S^{-1}M$, con denominatore comune. Allora $\sum_i a_i (u x_i) = 0$ in $M$ per un certo $u \in S$. Questa relazione è banale, quindi $u x_i = \sum_j b_{ij} y_j$ con $\sum_i a_i b_{ij} = 0$. Dunque $x_i/s = \sum_j b_{ij}\, y_j/(us)$, e la relazione in $S^{-1}M$ è banale.
:::

::: lean prop:flt-limits
:::

Per esempio, $\mathbb{Q}$ è l'unione dei gruppi liberi $\frac{1}{n!}\mathbb{Z}$, quindi è piatto su $\mathbb{Z}$, anche se non è proiettivo (@prop:injf-q-not-projective). Lazard ha dimostrato un viceversa del punto 1: ogni modulo piatto è un limite diretto di moduli liberi finitamente generati [@lazard1969]. Noi non lo usiamo.

::: check chk:flt-equational
1. Scrivi la relazione $4 \cdot 3 - 6 \cdot 2 = 0$ in $M = \mathbb{Z}$ come relazione banale.
2. Dimostra che la relazione $x \cdot \bar 1 = 0$ nel $k[x]$-modulo $k = k[x]/(x)$ non è banale.
3. L'ideale $(x, y)$ di $k[x, y]$ ha la relazione $y \cdot x - x \cdot y = 0$ tra i suoi generatori. È banale?
:::
