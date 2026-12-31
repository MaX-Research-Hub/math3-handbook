---
title: Una forma di lunghezza costante
source: content/G8-riemannian-geometry/12-bochner-method/01-boch-opening.md
source_hash: "25c01821"
translator: agent
reviewed_by: ""
---

Sia $\omega$ una $1$-forma senza zeri su una superficie compatta $\Sigma$ di genere $2$. Il campo $\omega^\sharp$ con $\langle \omega^\sharp, Y \rangle = \omega(Y)$ non ha zeri nemmeno questo. Ma la somma degli indici degli zeri è $\chi(\Sigma) = -2$ per il @thm:ggb-poincare-hopf. Quindi ogni $1$-forma su $\Sigma$, chiusa o no, ha uno zero, e nessuna ha lunghezza costante $1$. Sul toro piatto $dx$ e $dy$ hanno lunghezza $1$. Quale curvatura ha forme del genere? Le forme della @fig:boch-opening soddisfano $d\omega = 0$ e una seconda equazione $\delta\omega = 0$. Questa sezione definisce $\delta$.

## La lunghezza di una forma

In $p \in M$ siano $e_1, \dots, e_n$ una base ortonormale di $T_pM$ e $e^1, \dots, e^n$ la base duale. Definiamo il prodotto scalare sulle $k$-forme in modo che le forme $e^{i_1} \wedge \dots \wedge e^{i_k}$ con $i_1 < \dots < i_k$ siano ortonormali. Questo è l'@eq:wedge-inner per lo spazio duale, quindi non dipende dalla base. La somma usa solo indici crescenti. Così $|e^1 \wedge e^2| = 1$, non $\sqrt2$. Per le $1$-forme $|\omega| = |\omega^\sharp|$.

La contrazione $i_X\beta = \beta(X, \cdot, \dots, \cdot)$ è aggiunta a un prodotto esterno:
$$ \langle e^i \wedge \alpha, \beta \rangle = \langle \alpha, i_{e_i} \beta \rangle . $$ {#eq:boch-contraction}
Basta verificare questa identità per i prodotti degli $e^j$.

Per la @prop:lcc-induced la connessione agisce sulle forme con
$$ (\nabla_X \omega)(Y_1, \dots, Y_k) = X\big( \omega(Y_1, \dots, Y_k) \big) - \sum_j \omega(Y_1, \dots, \nabla_X Y_j, \dots, Y_k) . $$ {#eq:boch-nabla-form}
Questa soddisfa la regola del prodotto per $\alpha \wedge \beta$, e anche per $\langle \alpha, \beta \rangle$, poiché $\nabla g = 0$.

Spesso usiamo un riferimento ortonormale vicino a $p$ con $\nabla e_i = 0$ in $p$. Per ottenerlo, trasporta in modo parallelo una base ortonormale di $T_pM$ lungo le geodetiche da $p$. Lo chiamiamo *parallelo in* $p$.

::: lemma lem:boch-d (La derivata esterna con la connessione)
Per ogni riferimento ortonormale $d\omega = \sum_i e^i \wedge \nabla_{e_i} \omega$.
:::

::: proof
Il secondo membro $D\omega$ non dipende dal riferimento. Sulle funzioni $Df = df$. La regola del prodotto dà $D(\alpha \wedge \beta) = D\alpha \wedge \beta + (-1)^k \alpha \wedge D\beta$ per una $k$-forma $\alpha$. Per una funzione $f$,
$$ (D \, df)(X, Y) = (\nabla_X df)(Y) - (\nabla_Y df)(X) = \operatorname{Hess} f(X, Y) - \operatorname{Hess} f(Y, X) = 0 . $$
Per il @thm:dfm-exterior-derivative queste regole determinano $d$.
:::

## Il codifferenziale

::: definition def:boch-codifferential (Codifferenziale)
Il **codifferenziale** $\delta \colon \Omega^k(M) \to \Omega^{k-1}(M)$ è
$$ \delta\omega = -\sum_{i=1}^{n} i_{e_i} \nabla_{e_i} \omega $$ {#eq:boch-codifferential}
per ogni riferimento ortonormale. Per una funzione $\delta f = 0$.
:::

Non richiede un orientamento. Per una $1$-forma $\delta\omega = -\operatorname{div} \omega^\sharp$ (@exr:boch-divergence), quindi in $\mathbb{R}^n$ è $-\sum \partial_i \omega_i$. Per $\omega = df$ ottieni $\delta \, df = -\Delta f$, dove $\Delta f = \operatorname{div} \operatorname{grad} f$ è l'[[laplace-beltrami|operatore di Laplace]] come in G4.

Per forme $\alpha, \beta$ dello stesso grado, una delle quali a supporto compatto, poni
$$ (\alpha, \beta) = \int_M \langle \alpha, \beta \rangle \, dV_g , \qquad \|\alpha\|^2 = (\alpha, \alpha) , $$ {#eq:boch-l2}
con la densità $dV_g$ dell'@eq:rmet-density.

::: proposition prop:boch-adjoint ($\delta$ è l'aggiunta di $d$)
Siano $\alpha \in \Omega^{k}(M)$ e $\beta \in \Omega^{k+1}(M)$, una delle due a supporto compatto. Allora $(d\alpha, \beta) = (\alpha, \delta\beta)$. Qui $M$ può non essere orientabile.
:::

::: proof
Sia $X$ il campo con $\langle X, Y \rangle = \langle \alpha, i_Y \beta \rangle$ per ogni $Y$. Ha supporto compatto. Prendi un riferimento parallelo in $p$. In $p$ la regola del prodotto e l'@eq:boch-contraction danno
$$ \begin{aligned} \operatorname{div} X = \sum_i e_i \langle X, e_i \rangle &= \sum_i \langle \nabla_{e_i} \alpha, i_{e_i} \beta \rangle + \sum_i \langle \alpha, i_{e_i} \nabla_{e_i} \beta \rangle \\ &= \langle d\alpha, \beta \rangle - \langle \alpha, \delta\beta \rangle . \end{aligned} $$ {#eq:boch-field}
Abbiamo usato il @lem:boch-d. L'integrale di $\operatorname{div} X$ è $0$ per la parte 2 della @prop:lcc-divergence.
:::

Quindi $\delta\delta = 0$, poiché $(\delta\delta\beta, \alpha) = (\beta, dd\alpha) = 0$ per ogni $\alpha$ a supporto compatto.

Se $M$ è orientabile, esiste anche una formula con la stella di Hodge della @def:wedge-hodge-star. Sulle $k$-forme
$$ \delta = (-1)^{n(k+1)+1} \star d \, \star . $$ {#eq:boch-star}
Per il teorema di Stokes $\int d(\alpha \wedge \star\beta) = 0$, quindi per $\beta \in \Omega^k$ ottieni $(d\alpha, \beta) = \int d\alpha \wedge \star\beta = (-1)^k \int \alpha \wedge d \star \beta$. La forma $d \star \beta$ ha grado $n - k + 1$, e lì $\star\star = (-1)^{(n-k+1)(k-1)}$. I due segni danno l'@eq:boch-star. Per esempio, sia $\omega = x \, dx$ nel piano. Allora $\star\omega = x \, dy$ e $\star d \star \omega = 1$. Il segno è $(-1)^5$, e $\delta\omega = -1 = -\partial_x x$.

## Il laplaciano di Hodge

::: definition def:boch-hodge-laplacian (Laplaciano di Hodge)
Il **laplaciano di Hodge** è $\Delta_H = d\delta + \delta d \colon \Omega^k(M) \to \Omega^k(M)$.
:::

Sulle funzioni
$$ \Delta_H f = \delta \, df = -\Delta f . $$ {#eq:boch-sign}
Quindi $\Delta_H$ ha il segno opposto a $\Delta$. Per la @prop:boch-adjoint, su una varietà $M$ compatta,
$$ (\Delta_H \omega, \omega) = \|d\omega\|^2 + \|\delta\omega\|^2 \ge 0 . $$ {#eq:boch-energy}

::: pitfall pit:boch-signs (Quale laplaciano?)
Molti libri scrivono $\Delta$ per il nostro $\Delta_H$. In questo capitolo $\Delta$ agisce solo sulle funzioni, e $\Delta = \operatorname{div} \operatorname{grad}$. Un autovalore $\lambda \ge 0$ è sempre di $-\Delta$ o a $\Delta_H$.
:::

Sia $d$ sia $\delta$ commutano con $\Delta_H$, poiché $dd = 0$ e $\delta\delta = 0$. Per esempio, sia $z$ l'altezza sulla sfera unitaria $S^2$. Per l'@ex:stk-cap $\Delta z = -2z$. Quindi
$$ \Delta_H z = 2z , \qquad \Delta_H \, dz = d\Delta_H z = 2 \, dz . $$ {#eq:boch-dz}

::: check chk:boch-opening
1. Calcola $\delta\omega$ e $\Delta_H\omega$ per $\omega = x^2 \, dy$ e per $\omega = x^2 \, dx$ nel piano.
2. Quanto vale $|dx \wedge dy + dy \wedge dz|$ in $\mathbb{R}^3$?
3. Perché la @prop:boch-adjoint richiede una condizione sui supporti?
:::
