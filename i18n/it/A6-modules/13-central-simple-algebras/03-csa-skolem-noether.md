---
title: Il teorema di Skolem-Noether
source: content/A6-modules/13-central-simple-algebras/03-csa-skolem-noether.md
source_hash: "8c092e10"
translator: agent
reviewed_by: ""
---

Per un elemento invertibile $u$ di un'algebra $A$, l'applicazione $x \mapsto uxu^{-1}$ è un automorfismo di $A$, un automorfismo interno. In un'algebra centrale semplice ogni automorfismo è interno. Questa sezione lo dimostra e determina gli automorfismi di $M_n(k)$ e di $\mathbb{H}$.

## Il teorema

::: theorem thm:csa-skolem-noether (Il teorema di Skolem-Noether) {lean="none: the Skolem-Noether theorem is not in Mathlib"}
Sia $A$ centrale semplice su $k$, sia $B$ un'algebra semplice su $k$ di dimensione finita e siano $f, g : B \to A$ omomorfismi di algebre. Esiste un elemento invertibile $u \in A$ tale che $g(b) = u f(b) u^{-1}$ per ogni $b \in B$. In particolare, ogni automorfismo di $A$ su $k$ è interno.
:::

Skolem lo dimostrò nel 1927 [@skolem1927] e Noether lo ridimostrò nel 1933 [@noether1933], nel linguaggio dei moduli che usa anche la dimostrazione qui sotto. Noi lo chiamiamo **teorema di Skolem-Noether**.

::: proof
Sia $R = B \otimes A^{\mathrm{op}}$. L'applicazione $b \otimes a \mapsto a \otimes b$ è un isomorfismo $R \cong A^{\mathrm{op}} \otimes B$, quindi $R$ è semplice per il @thm:csa-tensor. Ha dimensione finita.

Sia $M_f$ lo spazio $A$ con azione $(b \otimes a) \cdot x = f(b)\, x\, a$. Questo è un $R$-modulo sinistro: le applicazioni $x \mapsto f(b)x$ e $x \mapsto xa$ commutano, e il @lem:csa-commuting dà un omomorfismo $R \to \operatorname{End}_k(A)$, come nella dimostrazione della @prop:csa-opposite. Definiamo $M_g$ allo stesso modo con $g$. Entrambi i moduli hanno dimensione $\dim_k A$. Il ragionamento con i moduli dopo l'@eq:csa-dim-mnd usa solo che $R$ è semplice di dimensione finita: $R \cong M_m(D')$ per il teorema di Wedderburn, e ogni $R$-modulo è una somma diretta di copie del suo unico modulo semplice. Esiste quindi un isomorfismo $\varphi : M_f \to M_g$ di $R$-moduli.

L'azione di $1 \otimes a$ dà $\varphi(xa) = \varphi(x)a$, quindi $\varphi(x) = \varphi(1)x = ux$ con $u = \varphi(1)$. L'azione di $b \otimes 1$ dà $\varphi(f(b)x) = g(b)\varphi(x)$, e con $x = 1$ si ha $uf(b) = g(b)u$. Poiché $\varphi$ è suriettiva, $ux = 1$ per un certo $x \in A$. Allora $x \mapsto ux$ è una biiezione di $A$, e da $u(xu) = u = u \cdot 1$ segue $xu = 1$. Quindi $u$ è invertibile e $g(b) = uf(b)u^{-1}$. Per un automorfismo $g$ di $A$, prendiamo $B = A$ e $f = \mathrm{id}$.
:::

Il teorema non vale senza le ipotesi. Nelle algebre commutative $k \times k$ (non semplice, non centrale) e $\mathbb{C}$ su $\mathbb{R}$ (semplice, non centrale) ogni automorfismo interno è l'identità. Quindi lo scambio $(x, y) \mapsto (y, x)$ e l'applicazione $z \mapsto \bar z$ non sono interni.

## Automorfismi di un anello di matrici

Per il @thm:csa-skolem-noether, ogni automorfismo di $M_n(k)$ su $k$ è della forma $X \mapsto UXU^{-1}$ per una certa $U \in \mathrm{GL}_n(k)$. Due matrici $U$, $U'$ danno lo stesso automorfismo esattamente quando $U^{-1}U'$ commuta con ogni matrice, cioè quando $U' = cU$ con $c \in k^\times$. Quindi
$$ \operatorname{Aut}_k M_n(k) \cong \mathrm{GL}_n(k)/k^\times . $$

::: example ex:csa-swap (Uno scambio in $M_2(k)$)
Sia $1 + 1 \neq 0$ in $k$ e siano
$$ I' = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad J' = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} . $$
Allora $I'^2 = J'^2 = 1$ e $J'I' = -I'J'$. Come nell'@ex:csa-one-b, l'applicazione $i \mapsto I'$, $j \mapsto J'$ dà $(1, 1)_k \cong M_2(k)$. Quindi il @lem:csa-quaternion-maps applicato alla coppia $J', I'$ dà un automorfismo $\sigma$ dell'anello semplice $M_2(k)$ che scambia $I'$ e $J'$. Il teorema dice che $\sigma$ è un coniugio. Infatti $U = I' + J'$ ha $UI'  = 1 + J'I' = J'U$ e $UJ' = I'U$, con
$$ U = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}, \qquad \det U = -2 \neq 0 . $$
:::

Con $B$ un campo, il teorema dice che $x, y \in A$ con lo stesso polinomio minimo irriducibile $m$ sono coniugati, poiché $k[x] \cong k[t]/(m) \cong k[y]$. Per esempio, $jij^{-1} = -i$ in $(a, b)_k$ (quando $a$ non è un quadrato in $k$; un calcolo diretto lo dà in tutti i casi).

## Gli automorfismi dei quaternioni

Sia $P = \{ v \in \mathbb{H} : \bar v = -v \} = \mathbb{R}i + \mathbb{R}j + \mathbb{R}ij$, lo spazio dei quaternioni puri, identificato con $\mathbb{R}^3$ mediante la base $i, j, ij$. Su $P$ la norma è il quadrato della lunghezza, e la tabella della @fig:csa-quaternion-table con $a = b = -1$ dà, per $v, v' \in P$,
$$ vv' = -\langle v, v' \rangle + v \times v' , $$ {#eq:csa-pure-product}
dove $\langle\,,\rangle$ è il prodotto scalare e $\times$ il prodotto vettoriale di $\mathbb{R}^3$. Sia $S^3 = \{ u \in \mathbb{H} : N(u) = 1 \}$, un gruppo rispetto al prodotto, con $u^{-1} = \bar u$.

::: proposition prop:csa-rotations (Gli automorfismi dei quaternioni sono rotazioni) {lean="none: the proof needs the action of the unit quaternions on the pure quaternions and the rotation angle formula, which are not in Lean yet"}
Per $u \in S^3$, l'applicazione $c_u(v) = uv\bar u$ manda $P$ in $P$ ed è una rotazione. Sia $w \in P$ con $N(w) = 1$ e sia $u = \cos(\theta/2) + \sin(\theta/2)\, w$. Allora $c_u$ è la rotazione di angolo $\theta$ attorno all'asse $w$. L'applicazione $u \mapsto c_u$ è un omomorfismo suriettivo $S^3 \to \mathrm{SO}(3)$ con nucleo $\{\pm 1\}$, e
$$ \operatorname{Aut}_{\mathbb{R}} \mathbb{H} \cong S^3/\{\pm 1\} \cong \mathrm{SO}(3) . $$
:::

::: proof
**La formula.** Scegliamo $w' \in P$ con $N(w') = 1$ e $\langle w, w' \rangle = 0$. Per l'@eq:csa-pure-product, $w^2 = -1$, $w'w = -ww'$, e $w, w', ww' = w \times w'$ è una base ortonormale di $P$ con orientamento positivo. Scriviamo $c = \cos(\theta/2)$ e $s = \sin(\theta/2)$. Allora $u$ commuta con $w$, quindi $c_u(w) = wu\bar u = w$. Inoltre $w'\bar u = w'(c - sw) = (c + sw)w' = uw'$, quindi
$$ c_u(w') = u^2 w' = (c^2 - s^2 + 2cs\, w)\, w' = \cos\theta\; w' + \sin\theta\; ww' . $$
L'applicazione $c_u$ è un automorfismo di $\mathbb{H}$, quindi $c_u(ww') = c_u(w)c_u(w') = \cos\theta\; ww' - \sin\theta\; w'$. Nella base $w, w', ww'$ la matrice di $c_u$ è la rotazione di angolo $\theta$ attorno a $w$.

**L'omomorfismo.** Ogni $u \in S^3$ è della forma $u_0 + v$ con $v \in P$ e $u_0^2 + N(v) = 1$. Se $v = 0$, allora $u = \pm 1$ e $c_u = \mathrm{id}$. Altrimenti prendiamo $w = v/\sqrt{N(v)}$ e $\theta \in (0, 2\pi)$ con $\cos(\theta/2) = u_0$. Quindi ogni $c_u$ è una rotazione, e $c_{uu'} = c_u c_{u'}$. Se $c_u$ è l'identità, allora $u$ commuta con $i$ e $j$, quindi $u \in \mathbb{R}$ per la @prop:csa-quaternion-simple, e $u = \pm 1$.

**Suriettività.** Sia $R \in \mathrm{SO}(3)$. Allora $\det(R - I) = \det(R - RR^{\mathsf{T}}) = \det R \det(I - R^{\mathsf{T}}) = \det(I - R) = -\det(R - I)$, dove l'ultimo passo vale perché $R$ ha dimensione dispari $3$. Quindi $R$ ha un autovettore $w$ di lunghezza $1$, con $Rw = w$. La rotazione $R$ manda il piano $w^\perp$ in se stesso con determinante $1$, quindi ruota $w^\perp$ di un angolo $\theta$. Allora $R = c_u$ con $u = \cos(\theta/2) + \sin(\theta/2)w$.

**Automorfismi.** Per il @thm:csa-skolem-noether, un automorfismo di $\mathbb{H}$ è della forma $x \mapsto uxu^{-1}$ per un elemento invertibile $u$. Sostituire $u$ con $u/\sqrt{N(u)}$ non lo cambia, quindi possiamo assumere $u \in S^3$ e $u^{-1} = \bar u$. Un automorfismo fissa $1$, quindi è determinato dalla sua azione su $P$.
:::

::: example ex:csa-rotation (Una rotazione di ordine tre)
Sia $u = \frac{1}{2}(1 + i + j + ij)$. Allora $N(u) = 1$, $u_0 = \frac{1}{2} = \cos(\pi/3)$ e $\sqrt{N(v)} = \frac{\sqrt 3}{2}$. Quindi $c_u$ è la rotazione di angolo $2\pi/3$ attorno a $w = \frac{1}{\sqrt 3}(i + j + ij)$. Manda $i \mapsto j \mapsto ij \mapsto i$. Per esempio $ui = \frac{1}{2}(-1 + i + j - ij) = ju$, quindi $c_u(i) = uiu^{-1} = j$. La @fig:csa-rotation mostra questa rotazione.
:::

::: figure fig:csa-rotation {fig=a6-csa-rotation width=0.8}
Il quaternione unitario $u = \frac{1}{2}(1 + i + j + ij)$ agisce sui quaternioni puri con $v \mapsto uv\bar u$. È la rotazione di angolo $2\pi/3$ attorno all'asse $w = \frac{1}{\sqrt 3}(i + j + ij)$. Gli archi mostrano $i \mapsto j \mapsto ij \mapsto i$ sulla circonferenza per le tre punte.
:::

::: check chk:csa-skolem-noether
1. Trova un elemento invertibile $u$ in $\mathbb{H}$ tale che $uiu^{-1} = j$.
2. L'applicazione trasposta $X \mapsto X^{\mathsf{T}}$ è un automorfismo di $M_2(k)$?
3. Quale rotazione è $c_u$ per $u = j$?
:::
