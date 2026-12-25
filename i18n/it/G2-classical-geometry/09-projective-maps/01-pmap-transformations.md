---
title: Trasformazioni proiettive
source: content/G2-classical-geometry/09-projective-maps/01-pmap-transformations.md
source_hash: "178f5d85"
translator: agent
reviewed_by: ""
---

Sia $F$ un [[field|campo]] e sia $V$ uno [[vector-space|spazio vettoriale]] su $F$ di dimensione finita. Un'[[linear-map|applicazione lineare]] invertibile di $V$ manda sottospazi di dimensione $1$ in sottospazi di dimensione $1$. Quindi agisce sui punti di $\mathbf{P}(V)$.

::: definition def:pmap-projective-transformation (Trasformazione proiettiva)
Sia $A \colon V \to V$ un'applicazione lineare invertibile. L'applicazione $f_A \colon \mathbf{P}(V) \to \mathbf{P}(V)$, $[v] \mapsto [Av]$, è la **trasformazione proiettiva** di $A$. Su $\mathbf{P}^n(F)$ l'applicazione $A$ è una matrice invertibile $(n + 1) \times (n + 1)$.
:::

::: lean def:pmap-projective-transformation
:::

L'applicazione è ben definita. Se $[v] = [w]$, allora $w = \lambda v$ con $\lambda \ne 0$, quindi $Aw = \lambda Av$ e $[Aw] = [Av]$. Inoltre $Av \ne 0$ per $v \ne 0$, quindi $[Av]$ è un punto.

Una trasformazione proiettiva manda rette su rette, poiché $A$ manda un sottospazio di dimensione $2$ su un sottospazio di dimensione $2$. Conserva l'incidenza, poiché $U \subseteq W$ implica $AU \subseteq AW$. È una biiezione con inversa $f_{A^{-1}}$, e $f_A \circ f_B = f_{AB}$. Quindi il gruppo lineare generale $\mathrm{GL}(V)$ agisce su $\mathbf{P}(V)$ tramite $A \cdot [v] = [Av]$, nel senso della @def:act-action.

::: example ex:pmap-chart-map (Una trasformazione proiettiva in una carta)
La matrice
$$A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & 0 & 1 \end{pmatrix}$$
Manda $[x : y : 1]$ in $[x : y : x + 1]$. Nella carta $z \ne 0$ questa è l'applicazione $(x, y) \mapsto (x / (x + 1), y / (x + 1))$. Manda la retta $x = -1$ sulla retta all'infinito, e la retta all'infinito $z = 0$ sulla retta $z = x$, che nella carta è $x = 1$. L'applicazione non è definita su tutto $F^2$, ma è definita su tutto $\mathbf{P}^2(F)$.
:::

Le trasformazioni affini del Capitolo 5 (@def:afg-affine-map) sono trasformazioni proiettive che mandano in sé la retta all'infinito.

::: proposition prop:pmap-affine-maps (Applicazioni affini come trasformazioni proiettive) {lean="none: this library has not stated it yet"}
Una trasformazione proiettiva $f_A$ di $\mathbf{P}^2(F)$ manda la retta $z = 0$ su sé stessa se e solo se $A$ è un multiplo non nullo di una matrice
$$\begin{pmatrix} M & t \\ 0 & 1 \end{pmatrix}$$
con $M \in \mathrm{GL}_2(F)$ e $t \in F^2$. Nella carta $z \ne 0$, questa applicazione è la trasformazione affine $x \mapsto Mx + t$.
:::

::: proof
La retta $z = 0$ è il sottospazio generato da $e_1$ ed $e_2$. L'applicazione $A$ lo manda in sé esattamente quando le terze coordinate di $Ae_1$ ed $Ae_2$ sono $0$, cioè quando l'ultima riga di $A$ è $(0, 0, c)$. Allora $c \ne 0$, poiché $A$ è invertibile, e dividiamo $A$ per $c$. La matrice manda $(x, 1)$ in $(Mx + t, 1)$.
:::

## Il nucleo dell'azione

Matrici diverse possono dare la stessa applicazione. La matrice $\lambda I$ con $\lambda \ne 0$ manda $v$ in $\lambda v$, quindi $f_{\lambda I}$ è l'identità.

::: proposition prop:pmap-pgl-kernel (Matrici che danno la stessa applicazione) {lean="none: this library has the centre of the general linear group, but not this statement"}
Sia $\dim V \ge 2$. Allora $f_A = f_B$ se e solo se $B = \lambda A$ per un certo $\lambda \ne 0$ in $F$.
:::

::: proof
Poiché $f_A = f_B$ esattamente quando $f_{A^{-1}B}$ è l'identità, possiamo prendere $A = I$ e dimostrare: se $[Bv] = [v]$ per ogni $v \ne 0$, allora $B$ è un multiplo di $I$. Ogni $v \ne 0$ è allora un [[eigenvector|autovettore]] di $B$, con $Bv = c_v v$. Siano $u$ e $w$ linearmente indipendenti. Allora
$$c_{u + w}(u + w) = B(u + w) = c_u u + c_w w,$$
e l'indipendenza dà $c_u = c_{u + w} = c_w$. Quindi tutti i $c_v$ sono uguali a un unico $\lambda$, e $B = \lambda I$.
:::

::: definition def:pmap-pgl (Gruppo lineare proiettivo)
Il **gruppo lineare proiettivo** $\mathrm{PGL}(V)$ è il quoziente di $\mathrm{GL}(V)$ per il sottogruppo normale $\{\lambda I : \lambda \ne 0\}$. Scriviamo $\mathrm{PGL}_{n+1}(F)$ per $\mathrm{PGL}(F^{n+1})$.
:::

::: lean def:pmap-pgl
:::

L'applicazione $A \mapsto f_A$ è un omomorfismo da $\mathrm{GL}(V)$ sul gruppo delle trasformazioni proiettive di $\mathbf{P}(V)$. Il suo nucleo è il gruppo delle matrici scalari, per la @prop:pmap-pgl-kernel. Per il primo teorema di isomorfismo (@thm:hom-first-isomorphism), il gruppo delle trasformazioni proiettive è isomorfo a $\mathrm{PGL}(V)$. Quindi possiamo pensare un elemento di $\mathrm{PGL}_3(F)$ come una matrice definita a meno di un fattore non nullo, come le coordinate di un punto.

Per un campo finito $\mathbb{F}_q$, il gruppo $\mathrm{GL}_3(\mathbb{F}_q)$ ha $(q^3 - 1)(q^3 - q)(q^3 - q^2)$ elementi: la prima colonna è un qualsiasi vettore non nullo, la seconda evita i multipli della prima, e la terza evita il loro sottospazio generato. Il nucleo ha $q - 1$ elementi, quindi
$$|\mathrm{PGL}_3(\mathbb{F}_q)| = q^3(q^3 - 1)(q^2 - 1).$$
Per $q = 2$ questo dà $168$, l'ordine del gruppo di simmetrie del piano di Fano.

## Collineazioni

Una trasformazione proiettiva manda rette in rette. Diamo un nome alle applicazioni con questa proprietà.

::: definition def:pmap-collineation (Collineazione)
Una **collineazione** di un piano proiettivo è una biiezione dei suoi punti che manda ogni retta su una retta.
:::

::: lean def:pmap-collineation
:::

Ogni trasformazione proiettiva di $\mathbf{P}^2(F)$ è una collineazione. Il viceversa non vale per alcuni campi. Su $\mathbf{P}^2(\mathbb{C})$ l'applicazione $[x : y : z] \mapsto [\bar{x} : \bar{y} : \bar{z}]$ è una collineazione, perché il coniugato di una retta $ax + by + cz = 0$ è la retta $\bar{a}x + \bar{b}y + \bar{c}z = 0$. Non è proiettiva (@exr:pmap-conjugation). La @sec:pmap-frames mostra che su $\mathbb{R}$ il viceversa vale.

::: check chk:pmap-transformations
1. Trova l'immagine del punto $[2 : 3 : 1]$ tramite l'applicazione dell'@ex:pmap-chart-map, e il suo punto nella carta $z \ne 0$.
2. Le matrici $\begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}$ e $I$ danno la stessa trasformazione proiettiva? E $\operatorname{diag}(1, 1, -1)$ e $\operatorname{diag}(-1, -1, 1)$?
3. Quanti elementi ha $\mathrm{PGL}_3(\mathbb{F}_3)$?
:::
