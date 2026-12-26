---
title: Moduli sinistri su un anello qualsiasi
source: content/A6-modules/01-modules-over-rings/02-lmod-left.md
source_hash: "d783ddfa"
translator: agent
reviewed_by: ""
---

D'ora in poi un anello $R$ ha un $1$ ma non deve essere commutativo, come nella @def:rng-ring. Le matrici $M_n(k)$, i quaternioni $\mathbb{H}$ e gli endomorfismi di uno spazio vettoriale sono gli anelli che abbiamo in mente. Nella definizione di modulo c'è una scelta da fare: da quale lato agiscono gli scalari.

## La definizione

::: definition def:lmod-left-module (Modulo sinistro)
Sia $R$ un anello. Un **modulo sinistro** su $R$, o un $R$-modulo sinistro, è un gruppo abeliano $(M, +)$ con un prodotto $R \times M \to M$, scritto $(r, m) \mapsto rm$, tale che per ogni $r, s \in R$ e $m, n \in M$:

1. $r(m + n) = rm + rn$;
2. $(r + s)m = rm + sm$;
3. $(rs)m = r(sm)$;
4. $1m = m$.
:::

::: lean def:lmod-left-module
:::

Gli assiomi sono alla lettera quelli della @def:modh-module. La novità è che $rs$ e $sr$ possono essere diversi, e l'assioma 3 fissa l'ordine: per agire con $rs$, si agisce prima con $s$ e poi con $r$. Le regole dei segni valgono con la stessa dimostrazione (@prop:modh-signs). Scriviamo ${}_R M$ quando l'anello ha bisogno di un nome. Salvo indicazione diversa, «modulo» significa modulo sinistro in questo libro.

[[submodule|Sottomoduli]], [[quotient-module|moduli quoziente]] e [[module-homomorphism|omomorfismi]] sono definiti come in A4, e la @sec:lmod-carry-over verifica che cosa si conserva. Un anello $R$ è un modulo sinistro di se stesso per moltiplicazione a sinistra, e i suoi sottomoduli sono i suoi ideali sinistri, i sottogruppi $I$ con $rI \subseteq I$ per ogni $r \in R$.

## Matrici che agiscono su colonne

::: example ex:lmod-columns (Le colonne sono un modulo sulle matrici)
Sia $k$ un campo e $R = M_n(k)$. Le colonne $k^n$ formano un $R$-modulo sinistro, con $Av$ il prodotto di una matrice per una colonna. L'assioma 3 è la proprietà associativa $(AB)v = A(Bv)$. I sottomoduli sono solo $0$ e $k^n$. Infatti, sia $N$ un sottomodulo contenente un vettore $v \neq 0$. Per ogni $w \in k^n$ esiste una matrice $A$ con $Av = w$: se $v_j \neq 0$, prendiamo la matrice la cui colonna $j$ è $w/v_j$ e le cui altre colonne sono $0$. Quindi $w \in N$, e $N = k^n$.
:::

Le stesse colonne sono un modulo su anelli più piccoli. Sull'anello $T_2(k)$ delle matrici $2 \times 2$ triangolari superiori, $k^2$ ha i sottomoduli $0$, $\langle e_1 \rangle$ e $k^2$, poiché $\begin{pmatrix} a & b \\ 0 & d \end{pmatrix} e_1 = ae_1$. Sul sottoanello delle matrici scalari $aI$, è lo spazio vettoriale $k^2$, con infiniti sottomoduli quando $k$ è infinito. Più l'anello è piccolo, più sottomoduli ci sono.

L'anello $M_n(k)$ è anche un modulo sinistro di se stesso. Le sue colonne si comportano una alla volta: per $A, X \in M_n(k)$ la colonna $j$ di $AX$ è $A$ per la colonna $j$ di $X$. Quindi $M_n(k)$ è la somma diretta di $n$ sottomoduli $L_1, \dots, L_n$, dove $L_j$ è l'insieme delle matrici nulle tranne che nella colonna $j$, e ogni $L_j$ è una copia di $k^n$. Questi sono ideali sinistri di $M_n(k)$, e non sono ideali bilateri, poiché moltiplicare a destra sposta una colonna.

## L'algebra di gruppo

Un gruppo finito agisce su spazi vettoriali tramite matrici, come le rotazioni di un poligono regolare agiscono sul piano. Un anello raccoglie tutte queste azioni.

::: definition def:lmod-group-algebra (Algebra di gruppo)
Sia $G$ un gruppo finito e $k$ un campo. L'**algebra di gruppo** $k[G]$ è lo spazio vettoriale su $k$ con base $G$, cosicché i suoi elementi sono le somme formali $\sum_{g \in G} a_g g$ con $a_g \in k$. Il suo prodotto estende il prodotto di $G$ per le leggi distributive:
$$ \Bigl(\sum_{g} a_g g\Bigr)\Bigl(\sum_{h} b_h h\Bigr) = \sum_{g, h} a_g b_h \, gh . $$
:::

::: lean def:lmod-group-algebra
:::

L'identità di $G$ è il $1$ di $k[G]$, e $k$ è contenuto in $k[G]$ come i multipli di $1$. La proprietà associativa di $k[G]$ deriva da quella di $G$, quindi $k[G]$ è un anello di dimensione $|G|$ su $k$. È commutativo esattamente quando $G$ è abeliano. Per il gruppo ciclico $C_n = \langle g \rangle$, l'applicazione $k[x] \to k[C_n]$ con $x \mapsto g$ è suriettiva, e il suo nucleo è $(x^n - 1)$, quindi $k[C_n] \cong k[x]/(x^n - 1)$.

::: proposition prop:lmod-group-action (Moduli su un'algebra di gruppo) {lean="none: this library has only the direction from a representation to a module"}
Sia $G$ un gruppo finito e $k$ un campo. Un $k[G]$-modulo sinistro è la stessa cosa di uno spazio vettoriale $V$ su $k$ con un omomorfismo di gruppi $\rho: G \to \mathrm{GL}(V)$. Le due strutture sono legate da $gv = \rho(g)v$ e $\bigl(\sum a_g g\bigr)v = \sum a_g \rho(g)v$.
:::

::: proof
Sia $V$ un $k[G]$-modulo. È uno spazio vettoriale su $k \subseteq k[G]$, e ogni $g$ agisce tramite un'applicazione lineare $\rho(g)$, poiché $g(av + w) = a(gv) + gw$ per l'assioma 1 e $ga = ag$ in $k[G]$. L'assioma 3 dà $\rho(gh) = \rho(g)\rho(h)$, e l'assioma 4 dà $\rho(1) = I$. Quindi $\rho(g)\rho(g^{-1}) = I$, ogni $\rho(g)$ è invertibile, e $\rho$ è un omomorfismo in $\mathrm{GL}(V)$.

Viceversa, sia dato $\rho$, e poniamo $\bigl(\sum a_g g\bigr)v = \sum a_g \rho(g) v$. Gli assiomi 1, 2 e 4 sono chiari. Per l'assioma 3, per le leggi distributive, basta prendere due elementi della base $g$ e $h$, e allora l'assioma afferma $\rho(gh)v = \rho(g)\rho(h)v$.
:::

Un omomorfismo $\rho: G \to \mathrm{GL}(V)$ è una rappresentazione di $G$, oggetto di A8. Quindi le rappresentazioni di $G$ su $k$ sono i $k[G]$-moduli, e i sottomoduli sono i sottospazi che ogni $\rho(g)$ manda in se stesso.

::: example ex:lmod-group-modules (Moduli su piccole algebre di gruppo)
1. $C_2 = \{1, g\}$. Un $k[C_2]$-modulo è uno spazio vettoriale $V$ con un'applicazione lineare $T = \rho(g)$ tale che $T^2 = I$. Su $k = \mathbb{F}_2$ il modulo $k[C_2]$ stesso, con $T$ lo scambio delle due coordinate, ha solo la retta $\langle 1 + g \rangle$ che $T$ fissa, e quella retta non ha un complemento. In altre caratteristiche $V$ si spezza in autospazi (@exr:lmod-c2-modules).
2. $C_3 = \langle g \rangle$ che agisce su $\mathbb{R}^2$, con $g$ la rotazione di $2\pi/3$, ha solo i sottomoduli $0$ e $\mathbb{R}^2$ (@exr:lmod-rotation-c3). Il modulo $\mathbb{R}[C_3]$ stesso ha due sottomoduli che interessano qui. Uno è la retta $\langle 1 + g + g^2 \rangle$, sulla quale ogni elemento di $C_3$ agisce come l'identità. L'altro è il piano $\{a_0 + a_1 g + a_2 g^2 : a_0 + a_1 + a_2 = 0\}$, sul quale $g$ agisce come questa rotazione in una base opportuna (@fig:lmod-group-action). Ciascuno è un sottomodulo, poiché la moltiplicazione per $g$ lo manda in se stesso.
3. $S_3$ agisce su $k^3$ permutando le coordinate, il che rende $k^3$ un $k[S_3]$-modulo. La retta $L = \langle (1, 1, 1) \rangle$ e il piano $P = \{v : v_1 + v_2 + v_3 = 0\}$ sono sottomoduli. Se la caratteristica di $k$ non è 3, allora $k^3 = L \oplus P$. Se è 3, allora $(1, 1, 1)$ appartiene a $P$, quindi $L \subset P$, e $k^3$ non è $L \oplus P$.
:::

::: figure fig:lmod-group-action {fig=a6-lmod-group-action width=0.9}
A sinistra: il gruppo $C_3$ che agisce su $\mathbb{R}^2$, il generatore $g$ una rotazione di $2\pi/3$; un vettore e le sue due immagini formano un triangolo equilatero. A destra: il modulo $\mathbb{R}[C_3] = \mathbb{R}^3$ con $g$ che permuta gli assi in un ciclo. Si spezza come la retta per $(1, 1, 1)$, che $g$ fissa, e il piano $x + y + z = 0$, sul quale $g$ agisce come la rotazione del pannello sinistro.
:::

I fallimenti in caratteristica 2 e 3 non sono accidentali. A8 dimostra il teorema di Maschke: ogni sottomodulo di un $k[G]$-modulo ha un complemento quando la caratteristica di $k$ non divide $|G|$, e il Capitolo 10 lo enuncia.

## I quaternioni e l'algebra di Weyl

I quaternioni $\mathbb{H}$ di A4, Sezione 1.2 sono un anello in cui ogni elemento non nullo ha un inverso, un [[division-ring|anello a divisione]]. Agiscono su se stessi per moltiplicazione a sinistra, e su $\mathbb{C}^2$ tramite le matrici complesse di A4: $q = z + wj$ con $z, w \in \mathbb{C}$ agisce tramite $\begin{pmatrix} z & w \\ -\bar w & \bar z \end{pmatrix}$. Un modulo sinistro su un anello a divisione $D$ è detto uno spazio vettoriale su $D$, e la @sec:lmod-free mostra che le sue basi hanno lo stesso numero di elementi, come su un campo.

L'ultimo esempio è un anello di operatori sui polinomi. Sia $k$ un campo, e su $k[x]$ sia $X$ la moltiplicazione per $x$ e $\partial$ la derivata $d/dx$. Per la regola del prodotto, $\partial(xf) = f + x\partial f$, quindi
$$ \partial X - X \partial = 1 . $$ {#eq:lmod-weyl}

::: definition def:lmod-weyl-algebra (Algebra di Weyl)
L'**algebra di Weyl** $A_1(k)$ è il sottoanello di $\operatorname{End}_k(k[x])$ generato da $k$, $X$ e $\partial$. I suoi elementi sono gli operatori differenziali $\sum_{i} f_i(x) \partial^i$ con coefficienti polinomiali, e $k[x]$ è un $A_1(k)$-modulo sinistro.
:::

::: lean def:lmod-weyl-algebra
:::

Ogni prodotto di $X$ e $\partial$ prende questa forma quando ogni $\partial$ viene spostato a destra con l'@eq:lmod-weyl.

::: proposition prop:lmod-weyl-no-finite (Nessun modulo piccolo per l'algebra di Weyl)
Sia $k$ un campo di caratteristica 0. Ogni $A_1(k)$-modulo sinistro non nullo ha dimensione infinita su $k$.
:::

::: proof
Sia $V$ un modulo di dimensione finita $n$, e siano $P$ e $Q$ le matrici tramite cui $\partial$ e $X$ agiscono su di esso. Per l'@eq:lmod-weyl, $PQ - QP = I$. La traccia di $PQ - QP$ è $0$, e la traccia di $I$ è $n$. Quindi $n = 0$ in $k$, e poiché la caratteristica è 0, $n = 0$.
:::

::: lean prop:lmod-weyl-no-finite
:::

::: pitfall pit:lmod-order (L'ordine dei fattori)
In un modulo sinistro, $(rs)m$ significa «prima $s$, poi $r$». La regola $(rs)m = s(rm)$ definisce invece un modulo destro (@sec:lmod-right). Le colonne $k^n$ soddisfano la prima regola e non la seconda.
:::

::: check chk:lmod-left
1. In $k[C_3]$, calcola $(1 + g)(1 - g + g^2)$.
2. Trova tutti i sottomoduli del $T_2(\mathbb{F}_2)$-modulo $\mathbb{F}_2^2$, e verifica che ce ne sono tre.
3. Dimostra che la derivata non è un omomorfismo di moduli del $k[x]$-modulo $k[x]$.
:::
