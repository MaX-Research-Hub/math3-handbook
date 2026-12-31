---
title: L'operatore stella e il prodotto scalare
source: content/G6-riemann-surfaces/03-forms-on-surfaces/07-sdf-star.md
source_hash: "b3428dc7"
translator: agent
reviewed_by: ""
---

Su una superficie di Riemann le lunghezze dei vettori tangenti non hanno significato, ma gli angoli sì, poiché le applicazioni di transizione sono conformi. Questo basta per ruotare un covettore di un angolo retto e per definire l'integrale di $|\omega|^2$ sulla superficie.

## L'operatore stella su 1-forme

Su uno spazio con prodotto scalare orientato di dimensione $n$ la [[hodge-star|operatore stella di Hodge]] manda $\Lambda^k V$ in $\Lambda^{n - k} V$ (@def:wedge-hodge-star). Per $n = 2$ e $k = 1$, sia $e_1, e_2$ una base ortonormale positiva. Allora $\star e_1 = e_2$ e $\star e_2 = - e_1$: la stella è la rotazione di $+\pi/2$. Questo richiede gli angoli e un'orientazione, non le lunghezze (@fig:sdf-star).

::: definition def:sdf-star (Operatore stella) {lean="none: Mathlib has no differential forms on a manifold, so it has no star operator on them"}
Sia $X$ una superficie di Riemann. L'*operatore stella* manda una $1$-forma $\omega$ su $X$ nella $1$-forma $\star \omega$ che, in ogni carta $z = x + iy$, è
$$ \star (P \, dx + Q \, dy) = - Q \, dx + P \, dy . $$ {#eq:sdf-star}
Per la @prop:sdf-star-conformal non dipende dalla carta.
:::

Quindi $\star dx = dy$ e $\star dy = - dx$, $\star \star = -1$, e $\star$ è lineare rispetto alle funzioni lisce. Per linearità
$$ \star dz = dy - i \, dx = - i \, dz , \qquad \star d\bar{z} = dy + i \, dx = i \, d\bar{z} . $$ {#eq:sdf-star-dz}

::: proposition prop:sdf-star-conformal (La stella dipende solo dalla struttura complessa) {lean="none: the statement uses the star operator on forms on a surface, which Mathlib does not have"}
1. La forma $\star \omega$ dell'@eq:sdf-star è la stessa in tutte le carte. È $- i \, \omega^{1,0} + i \, \omega^{0,1}$.
2. Per un'applicazione olomorfa $F \colon X \to Y$ si ha $F^*(\star \omega) = \star F^* \omega$.
3. Sia $m$ una metrica riemanniana su $X$ della forma $\lambda \, (dx^2 + dy^2)$ con una funzione $\lambda > 0$ in ogni carta. La stella di Hodge di $m$ sui covettori è $\star$.
:::

::: proof
1. Per l'@eq:sdf-star-dz, $\star$ moltiplica le forme di tipo $(1, 0)$ per $-i$ e quelle di tipo $(0, 1)$ per $i$. Le due parti di $\omega$ non dipendono dalla carta.
2. $F^*$ conserva i tipi, quindi la tesi segue dalla parte 1.
3. Per $m$ i covettori $\sqrt{\lambda} \, dx$ e $\sqrt{\lambda} \, dy$ formano una base ortonormale positiva. Quindi la stella di Hodge manda $\sqrt{\lambda} \, dx$ in $\sqrt{\lambda} \, dy$ e $\sqrt{\lambda} \, dy$ in $- \sqrt{\lambda} \, dx$. Dividendo per $\sqrt{\lambda}$ ottieni l'@eq:sdf-star.
:::

::: figure fig:sdf-star {fig=g6-sdf-star width=0.9}
L'operatore stella ruota di un angolo retto ogni covettore $P \, dx + Q \, dy$, disegnato come la freccia $(P, Q)$. (a) La forma $\omega = x \, dx + y \, dy$ in otto punti, con $\star \omega = - y \, dx + x \, dy$ in colore. (b) Le stesse due forme nella carta $w = z^2/2$ di un quarto di piano. Gli angoli retti restano tali.
:::

Per una funzione reale $f$ in una carta, $\star df = - f_y \, dx + f_x \, dy$. Quindi $d \star df = (f_{xx} + f_{yy}) \, dx \wedge dy$, che per l'@eq:sdf-laplace è $2 i \, \partial \bar{\partial} f$. Quindi $f$ è armonica quando $\star df$ è chiusa.

## Il prodotto scalare

Siano $\omega = P \, dx + Q \, dy$ ed $\eta = R \, dx + S \, dy$ due $1$-forme, a coefficienti complessi. Allora $\star \bar{\eta} = - \bar{S} \, dx + \bar{R} \, dy$, e
$$ \omega \wedge \star \bar{\eta} = (P \bar{R} + Q \bar{S}) \, dx \wedge dy . $$ {#eq:sdf-pointwise}

::: definition def:sdf-inner-product (Prodotto scalare delle 1-forme) {lean="none: the definition integrates 2-forms over the surface, and Mathlib has no differential forms on a manifold"}
Sia $X$ una superficie di Riemann. Per $1$-forme lisce $\omega$ ed $\eta$ su $X$ a supporto compatto,
$$ \langle \omega, \eta \rangle = \int_X \omega \wedge \star \bar{\eta} , \qquad \| \omega \| = \sqrt{\langle \omega, \omega \rangle} . $$ {#eq:sdf-inner-product}
:::

Se $X$ è compatta, ogni forma ha supporto compatto, e il prodotto scalare è definito per tutte le $1$-forme lisce su $X$. Per l'@eq:sdf-pointwise è lineare in $\omega$, $\langle \eta, \omega \rangle = \overline{\langle \omega, \eta \rangle}$, e $\langle \omega, \omega \rangle$ è localmente l'integrale di $(|P|^2 + |Q|^2) \, dx \wedge dy$. Le carte sono positive, quindi $\langle \omega, \omega \rangle \geq 0$. È $0$ solo per $\omega = 0$, poiché la funzione integranda è continua. Quindi questo è un prodotto scalare sullo spazio delle $1$-forme lisce a supporto compatto. Il Capitolo 4 lo completa. Per una funzione reale $f$ a supporto compatto in una carta, $\| df \|^2 = \int (f_x^2 + f_y^2) \, dx \, dy$, l'integrale di Dirichlet. La stella conserva il prodotto scalare, $\langle \star \omega, \star \eta \rangle = \langle \omega, \eta \rangle$, poiché manda $(P, Q)$ in $(-Q, P)$.

::: theorem thm:sdf-positivity (Positività) {lean="none: the statement uses the inner product of 1-forms on a surface, which Mathlib does not have"}
Sia $\omega$ una $1$-forma liscia di tipo $(1, 0)$ a supporto compatto su una superficie di Riemann $X$. Allora
$$ \| \omega \|^2 = i \int_X \omega \wedge \bar{\omega} . $$ {#eq:sdf-positivity}
Se $X$ è compatta e $\omega \neq 0$ è un differenziale olomorfo su $X$, allora $i \int_X \omega \wedge \bar{\omega} > 0$.
:::

::: proof
La forma $\bar{\omega}$ ha tipo $(0, 1)$, quindi $\star \bar{\omega} = i \bar{\omega}$ per la @prop:sdf-star-conformal. Questo dà l'@eq:sdf-positivity. Se $X$ è compatta, ogni differenziale olomorfo è liscio a supporto compatto, quindi $\| \omega \|^2 > 0$ per $\omega \neq 0$.
:::

In una carta, con $\omega = f \, dz$, l'@eq:sdf-area dà $i \, \omega \wedge \bar{\omega} = 2 |f|^2 \, dx \wedge dy$.

::: proposition prop:sdf-orthogonal (Ortogonalità dei tipi) {lean="none: the statement uses the inner product of 1-forms on a surface, which Mathlib does not have"}
Siano $\omega$ di tipo $(1, 0)$ ed $\eta$ di tipo $(0, 1)$, tutte e due lisce a supporto compatto su $X$. Allora $\langle \omega, \eta \rangle = 0$. In particolare, su una superficie compatta i differenziali olomorfi sono ortogonali ai differenziali *antiolomorfe*, cioè le forme $\bar{\theta}$ con $\theta \in \Omega(X)$.
:::

::: proof
La forma $\bar{\eta}$ ha tipo $(1, 0)$, quindi $\star \bar{\eta} = - i \bar{\eta}$ ha anch'essa tipo $(1, 0)$. Il prodotto esterno di due forme di tipo $(1, 0)$ è $0$.
:::

Quindi su una superficie compatta $\Omega(X) \cap \overline{\Omega(X)} = 0$, e la somma $\Omega(X) \oplus \overline{\Omega(X)}$ è fatta di forme chiuse. L'@exr:sdf-upper-bound mostra che nessuna forma non nulla di questa somma è $dF$ per una funzione liscia $F$. Il Capitolo 4 dimostra che la somma riempie tutta la prima coomologia a coefficienti complessi.

::: example ex:sdf-norms (Norme su due superfici)
Su $X = \mathbb{C}/\Lambda$, $\| dz \|^2 = 2 \int_X dx \wedge dy$, il doppio dell'area di un parallelogramma dei periodi. Per $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ con $\operatorname{Im}(\omega_2/\omega_1) > 0$ questo vale $2 \operatorname{Im}(\bar{\omega}_1 \omega_2)$. Quindi la norma è data dai periodi, cosa che il Capitolo 7 estende a tutte le superfici compatte.

Su $y^2 = x^5 - 1$ sia $\zeta = e^{2 \pi i/5}$ e $\sigma(x, y) = (\zeta x, y)$, un automorfismo della curva affine. Si estende a $\infty$, dove diventa $(u, v) \mapsto (\zeta^{-1} u, \zeta^{-3} v)$. Siano $\omega = dx/y$ ed $\eta = x \, dx/y$. Allora $\sigma^* \omega = \zeta \omega$ e $\sigma^* \eta = \zeta^2 \eta$. Poiché $\sigma$ è biolomorfa, conserva il prodotto scalare per la @prop:sdf-star-conformal. Quindi $\langle \omega, \eta \rangle = \zeta \, \overline{\zeta^2} \, \langle \omega, \eta \rangle = \zeta^{-1} \langle \omega, \eta \rangle$, e quindi $\langle \omega, \eta \rangle = 0$.
:::

::: check chk:sdf-star
1. Calcola $\star (dz/z)$ su $\mathbb{C} \setminus \{ 0 \}$ in coordinate polari, e ricava $\star (dr/r)$ e $\star d\theta$.
2. Sia $\omega = P \, dx + Q \, dy$ reale. Dimostra che $\omega + i \star \omega$ ha tipo $(1, 0)$, e scrivila come multiplo di $dz$.
3. Trova $\| dx \|$ e $\langle dx, dz \rangle$ sul toro quadrato $\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$.
:::
