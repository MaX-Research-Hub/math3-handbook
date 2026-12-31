---
title: Lunghezze e angoli
source: content/G3-curves-and-surfaces/04-first-fundamental-form/02-ffm-lengths-angles.md
source_hash: "6765f661"
translator: agent
reviewed_by: ""
---

La lunghezza di una curva su una superficie e l'angolo tra due curve si misurano in $\mathbb{R}^3$. In una carta lunghezza e angolo si ricavano da $E$, $F$ e $G$, e della carta non serve sapere altro.

## Lunghezze delle curve

Sia $\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$, $a \le t \le b$, una curva nell'immagine di una carta. Per l'@eq:rsf-velocity la sua velocità è $\boldsymbol{\alpha}' = u'\,\mathbf{x}_u + v'\,\mathbf{x}_v$, quindi l'@eq:ffm-efg dà il modulo della velocità.

::: definition def:ffm-length (Lunghezza di una curva su una superficie)
La lunghezza della curva $\boldsymbol{\alpha}$ su $S$ è la sua [[arc-length|lunghezza d'arco]] in $\mathbb{R}^3$,
$$ L(\boldsymbol{\alpha}) = \int_a^b \lVert \boldsymbol{\alpha}'(t) \rVert \, dt = \int_a^b \sqrt{E\,u'^2 + 2F\,u'v' + G\,v'^2} \, dt , $$ {#eq:ffm-length}
con $E$, $F$, $G$ calcolati in $(u(t), v(t))$.
:::

::: lean def:ffm-length
:::

Il primo integrale non dipende da nessuna carta, quindi il secondo dà lo stesso numero in ogni carta che contiene la curva. Una curva che esce dall'immagine di una carta si divide in tratti, e si sommano le lunghezze dei tratti. Per un meridiano $\theta = \theta_0$ della sfera dalla latitudine $\varphi_0$ alla latitudine $\varphi_1$, l'@eq:ffm-sphere dà $\int_{\varphi_0}^{\varphi_1} \sqrt{G}\,d\varphi = \varphi_1 - \varphi_0$. Per un parallelo $\varphi = \varphi_0$ la lunghezza è $\cos\varphi_0$ volte la variazione di longitudine.

## Angoli

Il prodotto scalare di due vettori tangenti $\mathbf{w}_i = a_i\,\mathbf{x}_u + b_i\,\mathbf{x}_v$ è
$$ \langle \mathbf{w}_1, \mathbf{w}_2 \rangle = E\,a_1 a_2 + F\,(a_1 b_2 + a_2 b_1) + G\,b_1 b_2 . $$ {#eq:ffm-inner}
Due curve regolari su $S$ che passano per $\mathbf{p}$ con le velocità $\mathbf{w}_1$ e $\mathbf{w}_2$ si incontrano con l'[[angle|angolo]] $\vartheta \in [0, \pi]$ dato da
$$ \cos\vartheta = \frac{\langle \mathbf{w}_1, \mathbf{w}_2 \rangle}{\lVert \mathbf{w}_1 \rVert \, \lVert \mathbf{w}_2 \rVert} . $$ {#eq:ffm-angle}
La @fig:ffm-angles mostra questo angolo nel piano tangente. Le curve coordinate $v = \text{cost}$ e $u = \text{cost}$ hanno per velocità $\mathbf{x}_u$ e $\mathbf{x}_v$. Quindi si incontrano con un angolo tale che $\cos\vartheta = F/\sqrt{EG}$, e sono [[orthogonal|ortogonali]] in ogni punto esattamente quando $F = 0$. Tutte le carte della @sec:ffm-definition hanno $F = 0$. Su una superficie di rotazione i meridiani e i paralleli si incontrano ad angolo retto.

::: figure fig:ffm-angles {fig=g3-ffm-angles width=0.75}
Due curve su una superficie per un punto $\mathbf{p}$, le loro velocità $\mathbf{w}_1$, $\mathbf{w}_2$ nel piano tangente $T_{\mathbf{p}}S$, e l'angolo $\vartheta$ tra loro.
:::

## Lossodromie

Una nave che mantiene una rotta fissa alla bussola attraversa tutti i meridiani con lo stesso angolo. La sua traiettoria sulla sfera è una **lossodromia**, una curva che incontra tutti i meridiani con un angolo fisso $\beta$. I casi $\beta = 0$ e $\beta = \pi/2$ danno i meridiani e i paralleli, quindi prendiamo $0 < \beta < \pi/2$.

::: proposition prop:ffm-loxodrome (L'equazione di una lossodromia)
Nella carta dell'@eq:rsf-spherical una lossodromia con angolo $\beta$ è una curva
$$ \theta = \theta_0 + \tan\beta \, \psi(\varphi) , \qquad \psi(\varphi) = \ln\tan\Big( \frac{\pi}{4} + \frac{\varphi}{2} \Big) , \qquad -\frac{\pi}{2} < \varphi < \frac{\pi}{2} , $$ {#eq:ffm-loxodrome}
oppure la sua immagine speculare $\theta = \theta_0 - \tan\beta\,\psi(\varphi)$.
:::

::: proof
La curva non è un parallelo, quindi si può usare la latitudine come suo parametro, $\varphi \mapsto (\theta(\varphi), \varphi)$. La sua velocità è $\theta'\,\mathbf{x}_\theta + \mathbf{x}_\varphi$, e il meridiano per il punto ha velocità $\mathbf{x}_\varphi$. Per l'@eq:ffm-sphere e l'@eq:ffm-angle,
$$ \cos\beta = \frac{1}{\sqrt{\cos^2\varphi\,\theta'^2 + 1}} , \qquad \text{quindi} \qquad \cos\varphi \, \lvert \theta' \rvert = \tan\beta . $$
La funzione $\theta'$ è continua e non è mai $0$, quindi ha segno costante. Con il segno $+$ si ottiene $\theta' = \tan\beta / \cos\varphi$. La derivata di $\psi$ è
$$ \psi'(\varphi) = \frac{1}{2\sin(\pi/4 + \varphi/2)\cos(\pi/4 + \varphi/2)} = \frac{1}{\sin(\pi/2 + \varphi)} = \frac{1}{\cos\varphi} , $$
quindi $\theta - \tan\beta\,\psi$ è costante. Il segno $-$ dà l'immagine speculare.
:::

Per $\varphi \to \pi/2$ la funzione $\psi(\varphi)$ tende a $\infty$. Quindi la lossodromia avvolge il polo nord infinite volte, come mostra la @fig:ffm-loxodrome, e lo stesso vale per il polo sud. La sua lunghezza è comunque finita: l'@exr:ffm-loxodrome-length mostra che è $\pi/\cos\beta$ da un polo all'altro. La funzione $\psi$ è l'altezza sulla carta di Mercatore, e la @sec:ffm-conformal mostra che la carta trasforma ogni lossodromia in una retta.

::: figure fig:ffm-loxodrome {fig=g3-ffm-loxodrome width=1.0}
A sinistra: la lossodromia con $\beta = 75^\circ$ sulla sfera, che attraversa i meridiani con un angolo fisso e avvolge tutti e due i poli. A destra: la vista dall'alto del polo nord.
:::

## Lunghezze al computer

Quando $E$, $F$, $G$ non hanno una forma chiusa, un programma li calcola dalla carta e poi calcola l'integrale dell'@eq:ffm-length.

::: algorithm alg:ffm-coefficients (Coefficienti e lunghezze)
Input: una carta $\mathbf{x}$, una curva $t \mapsto (u(t), v(t))$ su $[a, b]$, un numero $n$ di passi e un passo $h$.

1. In un punto $(u, v)$, calcola $\mathbf{x}_u$ e $\mathbf{x}_v$ con le differenze centrali come nell'@alg:rsf-surface, e restituisci $E = \mathbf{x}_u \cdot \mathbf{x}_u$, $F = \mathbf{x}_u \cdot \mathbf{x}_v$, $G = \mathbf{x}_v \cdot \mathbf{x}_v$.
2. Per i punti medi $t_i$ di $n$ passi uguali di $[a, b]$, calcola $u'(t_i)$, $v'(t_i)$ con le differenze centrali e il modulo della velocità $\sqrt{E u'^2 + 2F u'v' + G v'^2}$.
3. Restituisci la somma dei moduli della velocità moltiplicata per $(b - a)/n$.
:::

::: lean alg:ffm-coefficients
:::

```go file=examples/G3/surface/form.go region=coefficients
// FirstForm returns the coefficients E = x_u.x_u, F = x_u.x_v and G = x_v.x_v at (u, v), from the central
// differences of Partials with the step h.
func FirstForm(x Patch, u, v, h float64) (e, f, g float64) {
    xu, xv := Partials(x, u, v, h)
    return xu.Dot(xu), xu.Dot(xv), xv.Dot(xv)
}
```

```go file=examples/G3/surface/form.go region=length
// CurveLength returns the length of the curve t -> x(u(t), v(t)) for a <= t <= b by the midpoint rule with n
// steps, with the integrand sqrt(E u'^2 + 2F u'v' + G v'^2) and u', v' by central differences.
func CurveLength(x Patch, c func(t float64) (u, v float64), a, b float64, n int, h float64) float64 {
    dt := (b - a) / float64(n)
    sum := 0.0
    for i := 0; i < n; i++ {
        t := a + (float64(i)+0.5)*dt
        u, v := c(t)
        u1, v1 := c(t + h)
        u0, v0 := c(t - h)
        du, dv := (u1-u0)/(2*h), (v1-v0)/(2*h)
        e, f, g := FirstForm(x, u, v, h)
        sum += math.Sqrt(e*du*du + 2*f*du*dv + g*dv*dv)
    }
    return sum * dt
}
```

I test del pacchetto confrontano i coefficienti con l'@eq:ffm-sphere sulla sfera e con la @prop:ffm-revolution sul toro, con precisione $10^{-8}$. La lossodromia con $\beta = \pi/3$ tra le latitudini $\pm 1.4$ ha lunghezza $2.8/\cos\beta = 5.6$, e $4000$ passi la calcolano con precisione $10^{-5}$.

::: check chk:ffm-lengths-angles
1. Sul toro della @prop:ffm-revolution, trova la lunghezza del parallelo $v = v_0$ e del meridiano $u = u_0$.
2. Con quale angolo la curva $\theta = \varphi$ sulla sfera attraversa l'equatore?
:::
