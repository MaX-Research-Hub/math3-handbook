---
title: L'operatore di forma
source: content/G3-curves-and-surfaces/05-gauss-map/02-gmap-shape-operator.md
source_hash: "3461d197"
translator: agent
reviewed_by: ""
---

Il differenziale dell'applicazione di Gauss è un'applicazione lineare di ogni piano tangente in sé. Con un cambio di segno diventa l'oggetto principale di questo capitolo. Il suo segno è scelto in modo che una superficie che si piega verso la normale abbia numeri positivi.

## L'operatore di forma è autoaggiunto

::: definition def:gmap-shape-operator (Operatore di forma)
Sia $S$ una superficie regolare orientata con applicazione di Gauss $\mathbf{N}$, e sia $\mathbf{p} \in S$. L'**operatore di forma** di $S$ in $\mathbf{p}$ è l'applicazione lineare
$$ W_{\mathbf{p}} = -d\mathbf{N}_{\mathbf{p}} \colon T_{\mathbf{p}}S \to T_{\mathbf{p}}S . $$
Si chiama anche [applicazione di Weingarten]{.idx}. In una carta, $W(\mathbf{x}_u) = -\mathbf{N}_u$ e $W(\mathbf{x}_v) = -\mathbf{N}_v$.
:::

::: lean def:gmap-shape-operator
:::

Quando cambia l'orientazione, $\mathbf{N}$ e $W_{\mathbf{p}}$ cambiano segno. Sul piano tangente c'è il prodotto scalare di $\mathbb{R}^3$, la prima forma fondamentale del Capitolo 4. Rispetto a questo prodotto scalare l'operatore di forma è [[self-adjoint-operator|autoaggiunto]] (@def:cip-self-adjoint).

::: theorem thm:gmap-self-adjoint (L'operatore di forma è autoaggiunto)
Per tutti i $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$,
$$ \langle W_{\mathbf{p}}(\mathbf{w}_1), \mathbf{w}_2 \rangle = \langle \mathbf{w}_1, W_{\mathbf{p}}(\mathbf{w}_2) \rangle . $$
:::

::: proof
Scegliamo una carta $\mathbf{x}$ con $\mathbf{x}(u_0, v_0) = \mathbf{p}$. Tutti e due i membri sono bilineari in $(\mathbf{w}_1, \mathbf{w}_2)$, e $\mathbf{x}_u$, $\mathbf{x}_v$ è una base di $T_{\mathbf{p}}S$. Basta quindi mostrare che $\langle W(\mathbf{x}_u), \mathbf{x}_v \rangle = \langle \mathbf{x}_u, W(\mathbf{x}_v) \rangle$, cioè $\langle \mathbf{N}_u, \mathbf{x}_v \rangle = \langle \mathbf{x}_u, \mathbf{N}_v \rangle$. La normale è ortogonale al piano tangente, quindi $\langle \mathbf{N}, \mathbf{x}_u \rangle = 0$ e $\langle \mathbf{N}, \mathbf{x}_v \rangle = 0$ su tutto il dominio. La derivata della prima identità rispetto a $v$ e quella della seconda rispetto a $u$ danno
$$ \langle \mathbf{N}_v, \mathbf{x}_u \rangle + \langle \mathbf{N}, \mathbf{x}_{uv} \rangle = 0 , \qquad \langle \mathbf{N}_u, \mathbf{x}_v \rangle + \langle \mathbf{N}, \mathbf{x}_{vu} \rangle = 0 . $$
La carta è liscia, quindi $\mathbf{x}_{uv} = \mathbf{x}_{vu}$ per il @thm:schwarz. Basta sottrarre le due identità.
:::

::: lean thm:gmap-self-adjoint
:::

## La seconda forma fondamentale

Un'applicazione autoaggiunta $W$ di uno spazio con prodotto scalare dà la [[quadratic-form|forma quadratica]] $\mathbf{w} \mapsto \langle W\mathbf{w}, \mathbf{w} \rangle$ (@def:quadratic-form), e la forma determina l'applicazione.

::: definition def:gmap-second-form (Seconda forma fondamentale)
La **seconda forma fondamentale** di $S$ in $\mathbf{p}$ è la forma quadratica su $T_{\mathbf{p}}S$
$$ II_{\mathbf{p}}(\mathbf{w}) = \langle W_{\mathbf{p}}(\mathbf{w}), \mathbf{w} \rangle = -\langle d\mathbf{N}_{\mathbf{p}}(\mathbf{w}), \mathbf{w} \rangle . $$
:::

::: lean def:gmap-second-form
:::

Come $W_{\mathbf{p}}$, la forma $II_{\mathbf{p}}$ cambia segno con l'orientazione. La prima forma fondamentale $I_{\mathbf{p}}$ misura i vettori tangenti, e $II_{\mathbf{p}}$ misura come ruota la normale lungo questi vettori. In una carta la seconda forma ha tre coefficienti, come la prima.

::: lemma lem:gmap-second-form-coefficients (I coefficienti della seconda forma)
In una carta $\mathbf{x}$ con la normale della carta $\mathbf{N}$, poni
$$ e = \langle \mathbf{N}, \mathbf{x}_{uu} \rangle , \qquad f = \langle \mathbf{N}, \mathbf{x}_{uv} \rangle , \qquad g = \langle \mathbf{N}, \mathbf{x}_{vv} \rangle . $$ {#eq:gmap-efg}
Allora $e = -\langle \mathbf{N}_u, \mathbf{x}_u \rangle$, $f = -\langle \mathbf{N}_u, \mathbf{x}_v \rangle = -\langle \mathbf{N}_v, \mathbf{x}_u \rangle$, $g = -\langle \mathbf{N}_v, \mathbf{x}_v \rangle$, e
$$ II_{\mathbf{p}}(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = e\,a^2 + 2f\,ab + g\,b^2 = \begin{pmatrix} a & b \end{pmatrix} B \begin{pmatrix} a \\ b \end{pmatrix} , \qquad B = \begin{pmatrix} e & f \\ f & g \end{pmatrix} . $$ {#eq:gmap-matrix}
:::

::: proof
La derivata di $\langle \mathbf{N}, \mathbf{x}_u \rangle = 0$ rispetto a $u$ è $\langle \mathbf{N}_u, \mathbf{x}_u \rangle + \langle \mathbf{N}, \mathbf{x}_{uu} \rangle = 0$, che dà $e$. Le formule per $f$ sono le identità nella dimostrazione del @thm:gmap-self-adjoint, e la derivata di $\langle \mathbf{N}, \mathbf{x}_v \rangle = 0$ rispetto a $v$ dà $g$. Infine,
$$ II(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = -\langle a\,\mathbf{N}_u + b\,\mathbf{N}_v, \ a\,\mathbf{x}_u + b\,\mathbf{x}_v \rangle = e\,a^2 + 2f\,ab + g\,b^2 . $$
:::

::: lean lem:gmap-second-form-coefficients
:::

Gauss scrisse la seconda forma con le lettere $D$, $D'$, $D''$, e molti libri usano $L$, $M$, $N$. Noi seguiamo do Carmo con $e$, $f$, $g$ [@docarmo2016]. La matrice $M$ dell'@eq:ffm-matrix e la matrice $B$ sono tutte e due simmetriche, ma solo $M$ è definita positiva.

## La seconda forma come dislivello

La seconda forma fondamentale ha un significato diretto: misura di quanto la superficie si eleva sopra il suo piano tangente.

::: proposition prop:gmap-height (La seconda forma è l'hessiana del dislivello)
Scegli coordinate con $\mathbf{p} = \mathbf{0}$, $T_{\mathbf{p}}S$ il piano $xy$ e $\mathbf{N}(\mathbf{p}) = (0, 0, 1)$. Vicino a $\mathbf{p}$ la superficie è un grafico $z = h(x, y)$ con $h(0, 0) = 0$ e $\nabla h(0, 0) = \mathbf{0}$, e per $\mathbf{w} = (a, b, 0) \in T_{\mathbf{p}}S$,
$$ II_{\mathbf{p}}(\mathbf{w}) = \begin{pmatrix} a & b \end{pmatrix} \operatorname{Hess} h(0, 0) \begin{pmatrix} a \\ b \end{pmatrix} , \qquad h(a, b) = \tfrac{1}{2}\, II_{\mathbf{p}}(\mathbf{w}) + o(a^2 + b^2) . $$ {#eq:gmap-height}
:::

::: proof
Per la @prop:rsf-local-graph un intorno di $\mathbf{p}$ è un grafico sopra il piano tangente, quindi è un grafico $z = h(x, y)$ con $h(0, 0) = 0$. Il piano $z = 0$ è tangente in $\mathbf{0}$, quindi $\nabla h(0, 0) = \mathbf{0}$. La carta $\mathbf{x}(x, y) = (x, y, h(x, y))$ ha $\mathbf{x}_x \times \mathbf{x}_y = (-h_x, -h_y, 1)$, che è $(0, 0, 1)$ nell'origine. Quindi la normale della carta coincide con l'orientazione data in $\mathbf{p}$. Poiché $\mathbf{x}_{xx} = (0, 0, h_{xx})$, $\mathbf{x}_{xy} = (0, 0, h_{xy})$ e $\mathbf{x}_{yy} = (0, 0, h_{yy})$, l'@eq:gmap-efg dà $e = h_{xx}$, $f = h_{xy}$, $g = h_{yy}$ nell'origine. Quindi $B$ è la [[hessian-matrix|matrice hessiana]] di $h$ in $(0, 0)$ (@def:hessian), e $\mathbf{x}_x$, $\mathbf{x}_y$ lì sono $(1, 0, 0)$, $(0, 1, 0)$. La seconda affermazione è la formula di Taylor del secondo ordine (@thm:taylor-second-order-rn), poiché $h$ e il suo gradiente si annullano nell'origine.
:::

Quindi al secondo ordine la superficie è il grafico di $\frac{1}{2} II_{\mathbf{p}}$ sopra il suo piano tangente. Quando $II_{\mathbf{p}}(\mathbf{w}) > 0$ la superficie si eleva verso $\mathbf{N}$ nella direzione $\mathbf{w}$, e quando $II_{\mathbf{p}}(\mathbf{w}) < 0$ si allontana da $\mathbf{N}$.

::: example ex:gmap-forms (Il piano, la sfera, il cilindro e la sella)
1. Su un piano $\mathbf{N}$ è costante, quindi $W = 0$ e $II = 0$.
2. Sulla sfera di raggio $r$ con la normale esterna, $d\mathbf{N} = \frac{1}{r}\,\mathrm{id}$, quindi $W = -\frac{1}{r}\,\mathrm{id}$ e $II(\mathbf{w}) = -\lVert \mathbf{w} \rVert^2/r$. Con la normale interna, $II(\mathbf{w}) = \lVert \mathbf{w} \rVert^2/r$. Nella carta dell'@eq:rsf-spherical la normale della carta è $\mathbf{x}_\theta \times \mathbf{x}_\varphi = \cos\varphi\,\mathbf{x}$, la normale esterna, e la sfera unitaria ha $e = -\cos^2\varphi$, $f = 0$, $g = -1$.
3. Il cilindro $\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$ ha $\mathbf{x}_u \times \mathbf{x}_v = (r\cos u, r\sin u, 0)$, quindi $\mathbf{N} = (\cos u, \sin u, 0)$ punta verso l'esterno. Da $\mathbf{x}_{uu} = (-r\cos u, -r\sin u, 0)$ e $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$ si ottiene $e = -r$ e $f = g = 0$. Il versore $\mathbf{x}_u/r$ ha $II = -1/r$, e la direzione delle generatrici $\mathbf{x}_v$ ha $II = 0$.
4. La sella $z = xy$ nell'origine è nella situazione della @prop:gmap-height con $h = xy$. La sua matrice hessiana ha elementi $0, 1, 1, 0$, quindi $II_{\mathbf{0}}(a, b, 0) = 2ab$. È positiva sulla diagonale $a = b$ e negativa su $a = -b$.
:::

::: check chk:gmap-shape-operator
1. Trova $e$, $f$, $g$ nell'origine per il grafico $z = 3x^2 - xy + y^2$.
2. Dimostra che la matrice $B$ della sfera di raggio $r$ nella carta $r\,\mathbf{x}(\theta, \varphi)$ è $-1/r$ volte la matrice $M$ della sua prima forma fondamentale.
:::
