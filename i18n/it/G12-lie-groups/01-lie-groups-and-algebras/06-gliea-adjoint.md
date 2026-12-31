---
title: La rappresentazione adjunta
source: content/G12-lie-groups/01-lie-groups-and-algebras/06-gliea-adjoint.md
source_hash: "d68484fd"
translator: agent
reviewed_by: ""
---

A9 ha l'applicazione $\operatorname{ad} X = [X, \cdot\,]$ di un algebra di Lie (@prop:lalg-adjoint). Novità qui è l'applicazione del gruppo alla quale essa appartiene. Trasforma una questione sui prodotti in $G$ in algebra lineare su $\mathfrak{g}$.

Per $g \in G$ sia $C_g(h) = ghg^{-1}$. Questa è un automorfismo di $G$, e fissa $e$.

::: definition def:gliea-adjoint (Rappresentazione adjunta di un gruppo di Lie) {lean="none: Mathlib has the Lie algebra of a Lie group, but not the adjoint representation"}
La **rappresentazione adjunta di un gruppo di Lie** $G$ è l'applicazione $\operatorname{Ad} \colon G \to GL(\mathfrak{g})$ con $\operatorname{Ad}(g) = d(C_g)_e$.
:::

Per un gruppo di matrici, $C_g$ è la restrizione di un'applicazione lineare, quindi $\operatorname{Ad}(g)X = gXg^{-1}$.

::: example ex:gliea-ad-so3 (Rotazioni)
Sia $R \in SO(3)$ e $\mathbf{w} \in \mathbb{R}^3$. Per ogni $\mathbf{v}$, $R\hat{\mathbf{w}}R^{-1}\mathbf{v} = R(\mathbf{w} \times R^{-1}\mathbf{v}) = (R\mathbf{w}) \times \mathbf{v}$, perché $R$ conserva il prodotto vettoriale. Quindi $\operatorname{Ad}(R)\hat{\mathbf{w}} = (R\mathbf{w})^\wedge$. Su $\mathfrak{so}(3) = \mathbb{R}^3$, $\operatorname{Ad}(R)$ è $R$ stesso. Se $\hat{\mathbf{w}}$ genera le rotazioni attorno a un asse, allora $\operatorname{Ad}(R)\hat{\mathbf{w}}$ genera le rotazioni attorno all'asse ruotato (@fig:gliea-adjoint).
:::

::: figure fig:gliea-adjoint {fig=g12-gliea-adjoint width=1.0}
La rappresentazione adjunta di $SO(3)$. (a) Il vettore $\mathbf{w}$ e una circonferenza lungo la quale le rotazioni attorno a $\mathbf{w}$ spostano i punti. (b) Lo stesso dopo la rotazione $R$ di $70^\circ$ attorno all'asse verticale. Il vettore è $R\mathbf{w}$, e le rotazioni attorno ad esso sono $R \, e^{t\hat{\mathbf{w}}} R^{-1}$.
:::

::: theorem thm:gliea-ad (La derivata di Ad è ad) {lean="none: Mathlib has no adjoint representation of a Lie group"}
Sia $G$ un gruppo di Lie.

1. $\operatorname{Ad} \colon G \to GL(\mathfrak{g})$ è un omomorfismo di gruppi di Lie e ogni $\operatorname{Ad}(g)$ è un automorfismo dell'algebra di Lie $\mathfrak{g}$.
2. La differenziale di $\operatorname{Ad}$ in $e$ è $\operatorname{ad}$. Questo significa che per $X, Y \in \mathfrak{g}$
$$ \frac{d}{dt}\Big|_{t=0} \operatorname{Ad}(\exp tX) \, Y = [X, Y] . $$ {#eq:gliea-ad}
3. Per $g \in G$ e $X \in \mathfrak{g}$,
$$ \operatorname{Ad}(\exp X) = e^{\operatorname{ad} X} , \qquad g \, (\exp X) \, g^{-1} = \exp(\operatorname{Ad}(g)X) . $$ {#eq:gliea-ad-exp}
:::

::: proof
1. Poiché $C_{gh} = C_gC_h$, la regola della catena dà $\operatorname{Ad}(gh) = \operatorname{Ad}(g)\operatorname{Ad}(h)$. L'applicazione $c(g, h) = ghg^{-1}$ è liscia su $G \times G$. Per la @prop:tgt-global-differential la sua differenziale globale è liscia. Nel vettore $(0, X)$ sopra $(g, e)$ essa ha valore $\operatorname{Ad}(g)X$. Quindi $\operatorname{Ad}(g)X$ dipende in modo liscio da $g$. Per il @thm:lgp-homomorphism, applicato a $C_g$, $\operatorname{Ad}(g)$ rispetta i parentesi di Lie.
2. Per il @thm:lgp-exponential il flusso di $X^L$ è $\theta_t(g) = g\exp(tX)$. Quindi $\theta_{-t}$ è la traslazione a destra per $\exp(-tX)$. Il campo $Y^L$ ha in $\exp(tX)$ valore $d(L_{\exp tX})_eY$. La composizione delle due traslazioni è $h \mapsto \exp(tX) \, h \exp(-tX)$. Quindi
$$ d(\theta_{-t})\big( Y^L_{\exp tX} \big) = d(C_{\exp tX})_eY = \operatorname{Ad}(\exp tX)Y . $$
Per la @prop:vff-lie-derivative in $p = e$, la derivata del primo membro in $t = 0$ è $[X^L, Y^L](e) = [X, Y]$.
3. Si applichi la parte 1 del @thm:lgp-homomorphism agli omomorfismi $\operatorname{Ad}$ e $C_g$. L'applicazione esponenziale di $GL(\mathfrak{g})$ è la serie di matrici.
:::

Per le matrici, la parte 2 è la derivata di $e^{tX}Ye^{-tX}$, che è $XY - YX$. Sia $\mathfrak{z}(\mathfrak{g}) = \{ X : [X, Y] = 0 \text{ for all } Y \}$ il centro di $\mathfrak{g}$.

::: corollary cor:gliea-center (Centro e algebra di Lie) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie connesso.

1. $\ker \operatorname{Ad} = Z(G)$. Quindi $Z(G)$ è una sottovarietà immersa chiusa e un gruppo di Lie, con algebra di Lie $\mathfrak{z}(\mathfrak{g})$.
2. $G$ è abeliano esattamente quando $\mathfrak{g}$ è abeliana.
:::

::: proof
Se $g \in Z(G)$, allora $C_g$ è l'identità e $\operatorname{Ad}(g) = I$. Viceversa, sia $\operatorname{Ad}(g) = I$. Allora $C_g$ e l'identità di $G$ sono omomorfismi con la stessa differenziale in $e$. Poiché $G$ è connesso, sono uguali per il @thm:lgp-homomorphism, e $g \in Z(G)$. Il resto della parte 1 segue dalla @prop:gliea-constant-rank applicata a $\operatorname{Ad}$, poiché il nucleo di $\operatorname{ad}$ è $\mathfrak{z}(\mathfrak{g})$.

Se $G$ è abeliano, allora $\mathfrak{z}(\mathfrak{g}) = \mathfrak{g}$ per la parte 1. Se $\mathfrak{g}$ è abeliana, allora $Z(G)$ ha la dimensione di $G$, quindi è un sottogruppo aperto. Per la parte 2 della @prop:gliea-components esso coincide con $G$.
:::

::: pitfall pit:gliea-ad-not-connected
Senza connessione tutte e due le parti non valgono. Ogni gruppo finito ha algebra di Lie $0$, che è abeliana, e $\ker \operatorname{Ad}$ è allora tutto il gruppo. In $O(2)$ il nucleo di $\operatorname{Ad}$ è $SO(2)$, e il centro è $\{I, -I\}$ (@exr:gliea-ker-ad).
:::

::: example ex:gliea-ad-affine (Le applicazioni $ax + b$)
Si scriva $(x, y)$ per $xv_1 + yv_2$, la matrice con prima riga $(x, y)$ e seconda riga $0$. Allora
$$ \begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix} \begin{pmatrix} x & y \\ 0 & 0 \end{pmatrix} \begin{pmatrix} a^{-1} & -a^{-1}b \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} x & ay - bx \\ 0 & 0 \end{pmatrix} . $$
Quindi $\operatorname{Ad}(a, b)(x, y) = (x, ay - bx)$. Il nucleo di $\operatorname{Ad}$ è $\{e\}$, e lo è anche il centro. Gli autovalori di $\operatorname{Ad}(a, b)$ sono $1$ e $a$. Quindi $\operatorname{Ad}$ ha determinanti diversi da $1$, e il Capitolo 5 mostra cosa questo significa per le aree nel gruppo.
:::

::: check chk:gliea-adjoint
1. Deduci dall'@ex:gliea-ad-affine che $\operatorname{ad}(x, y)(x', y') = (0, xy' - yx')$.
2. Sia $X \in \mathfrak{g}$ e $g = \exp X$. Dimostra che $\operatorname{Ad}(g)X = X$.
3. Il gruppo $SU(2)$ agisce su $\mathfrak{su}(2)$ con $\operatorname{Ad}$. Qual è il nucleo?
:::
