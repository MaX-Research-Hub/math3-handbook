---
title: Area
source: content/G3-curves-and-surfaces/04-first-fundamental-form/03-ffm-area.md
source_hash: "fa8c13ac"
translator: agent
reviewed_by: ""
---

N2 ha definito l'[[surface-area|area di una porzione]] di superficie come l'integrale di $\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert$ (@def:surface-area). Per l'@eq:ffm-gram la funzione integranda è $\sqrt{EG - F^2}$. Quindi l'area di una regione su una superficie si ricava dalla prima forma fondamentale e non dipende dalla carta.

## L'area di una regione

Un piccolo rettangolo di parametri $[u, u + \Delta u] \times [v, v + \Delta v]$ si trasforma in un pezzo di $S$ vicino al parallelogramma generato da $\Delta u\,\mathbf{x}_u$ e $\Delta v\,\mathbf{x}_v$, come nella @fig:ffm-area. La sua area è $\lVert \mathbf{x}_u \times \mathbf{x}_v \rVert \, \Delta u \, \Delta v = \sqrt{EG - F^2}\,\Delta u\,\Delta v$.

::: figure fig:ffm-area {fig=g3-ffm-area width=0.8}
Una regione $R$ su un toro, immagine di un rettangolo di parametri $Q$. Una piccola cella di $Q$ si trasforma in un pezzo di $R$ vicino al parallelogramma generato da $\Delta u\,\mathbf{x}_u$ e $\Delta v\,\mathbf{x}_v$.
:::

::: definition def:ffm-area (Area di una regione)
Sia $\mathbf{x} \colon U \to S$ una carta e sia $Q \subseteq U$ una regione chiusa e limitata su cui sono definiti gli integrali doppi. L'area di $R = \mathbf{x}(Q)$ è
$$ A(R) = \iint_Q \sqrt{EG - F^2} \, du \, dv . $$ {#eq:ffm-area}
:::

::: lean def:ffm-area
:::

::: theorem thm:ffm-area-invariant (L'area non dipende dalla carta)
Sia $\bar{\mathbf{x}} \colon \bar U \to S$ una seconda carta e $\bar Q \subseteq \bar U$ una regione tale che $\bar{\mathbf{x}}(\bar Q) = R$. Allora l'@eq:ffm-area dà lo stesso numero per $\bar{\mathbf{x}}$ e $\bar Q$ che per $\mathbf{x}$ e $Q$.
:::

::: proof
Il cambio di parametri $\boldsymbol{\phi} = \mathbf{x}^{-1} \circ \bar{\mathbf{x}}$ è un diffeomorfismo di un insieme aperto che contiene $\bar Q$ su un insieme aperto che contiene $Q$, per il @thm:rsf-change-of-parameters, e $\boldsymbol{\phi}(\bar Q) = Q$. Per l'@eq:ffm-change,
$$ \sqrt{\bar E \bar G - \bar F^2} = \big( \sqrt{EG - F^2} \circ \boldsymbol{\phi} \big) \, \lvert \det D\boldsymbol{\phi} \rvert . $$
Il teorema del cambio di variabili (@thm:change-of-variables) trasforma l'integrale del secondo membro su $\bar Q$ nell'integrale di $\sqrt{EG - F^2}$ su $Q$.
:::

Questo è il @thm:surface-area-reparametrization di N2 nel linguaggio di questo capitolo. Una regione che non sta in una sola carta si divide in pezzi che stanno ognuno in una carta, e i bordi comuni sono curve. I bordi hanno area $0$, quindi la somma delle aree dei pezzi non dipende dalla suddivisione.

::: example ex:ffm-torus-area (Il toro e il catenoide)
1. Il toro della @prop:ffm-revolution ha $EG - F^2 = R^2 (A + R\cos v)^2$. Una carta lo copre tutto tranne due circonferenze, che hanno area $0$. Quindi la sua area è $\int_0^{2\pi}\!\int_0^{2\pi} R(A + R\cos v)\,du\,dv = 4\pi^2 AR$.
2. Il pezzo $\lvert v \rvert \le c$ del catenoide dell'@ex:ffm-catenoid ha $\sqrt{EG - F^2} = \cosh^2 v$. Poiché $\cosh^2 v = (1 + \cosh 2v)/2$, la sua area è
$$ 2\pi \int_{-c}^{c} \cosh^2 v \, dv = 2\pi \big( c + \sinh c \cosh c \big) . $$
Il pezzo $0 \le u \le 2\pi$, $\lvert v \rvert \le c$ dell'elicoide $\mathbf{y}$ ha gli stessi coefficienti, quindi ha la stessa area.
:::

::: example ex:ffm-cap (Una calotta sferica)
La calotta della sfera unitaria sopra la latitudine $\varphi_0$ è, a meno di un semimeridiano di area $0$, l'immagine di $[0, 2\pi] \times [\varphi_0, \pi/2]$ nella carta dell'@eq:rsf-spherical. Per l'@eq:ffm-sphere, $\sqrt{EG - F^2} = \cos\varphi$, e
$$ A = \int_0^{2\pi} \!\! \int_{\varphi_0}^{\pi/2} \cos\varphi \, d\varphi \, d\theta = 2\pi \, (1 - \sin\varphi_0) . $$
La calotta ha altezza $h = 1 - \sin\varphi_0$, quindi la sua area è $2\pi h$. N2 ha incontrato questa regola di Archimede, e il @thm:ffm-archimedes la spiega.
:::

## Area al computer

La regola del punto medio applicata all'@eq:ffm-area dà un secondo modo per calcolare le aree, oltre alla maglia dell'@alg:rsf-mesh.

```go file=examples/G3/surface/form.go region=area
// Area returns the area of x on [u0, u1] x [v0, v1] by the midpoint rule on an nu x nv grid, with the integrand
// sqrt(EG - F^2).
func Area(x Patch, u0, u1, v0, v1 float64, nu, nv int, h float64) float64 {
    du, dv := (u1-u0)/float64(nu), (v1-v0)/float64(nv)
    sum := 0.0
    for i := 0; i < nu; i++ {
        for j := 0; j < nv; j++ {
            e, f, g := FirstForm(x, u0+(float64(i)+0.5)*du, v0+(float64(j)+0.5)*dv, h)
            sum += math.Sqrt(math.Max(e*g-f*f, 0))
        }
    }
    return sum * du * dv
}
```

Sulla sfera con $2n \times n$ celle la regola del punto medio dà $4\pi + 8.27 \cdot 10^{-3}$ per $n = 25$ e $4\pi + 1.29 \cdot 10^{-4}$ per $n = 200$. L'errore è vicino a $\pi^3/(6n^2)$, circa un quinto dell'errore della maglia e di segno opposto (@exr:ffm-mesh-area). Sul toro la funzione integranda è un polinomio trigonometrico in $v$, e una griglia $60 \times 30$ dà $4\pi^2 AR$ con un errore di $10^{-7}$.

::: check chk:ffm-area
1. Trova l'area della parte $0 < u < 1$, $0 < v < 1$ della carta $\mathbf{x}(u, v) = (u, v, uv)$ come integrale, e spiega perché è maggiore di $1$.
2. Quale frazione della sfera unitaria sta tra le latitudini $-30^\circ$ e $30^\circ$?
:::
