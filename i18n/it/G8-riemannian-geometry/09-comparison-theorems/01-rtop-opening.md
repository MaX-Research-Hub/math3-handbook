---
title: Cerniere nei piani modello
source: content/G8-riemannian-geometry/09-comparison-theorems/01-rtop-opening.md
source_hash: "ffc54d9f"
translator: agent
reviewed_by: ""
---

## I piani modello

Per $k \in \mathbb{R}$ sia $M_k^2$ la sfera di raggio $\frac{1}{\sqrt{k}}$ se $k > 0$, il piano $\mathbb{R}^2$ se $k = 0$, e il piano iperbolico con la sua metrica moltiplicata per $\frac{1}{|k|}$ se $k < 0$. È completo e semplicemente connesso, e ha curvatura costante $k$. Attorno a ogni punto la sua metrica è $dr^2 + \mathrm{sn}_k(r)^2 d\theta^2$, con $\mathrm{sn}_k$ dall'@eq:rmet-sn. Sia $D_k = \frac{\pi}{\sqrt{k}}$ per $k > 0$ e $D_k = \infty$ altrimenti. Questo è il diametro di $M_k^2$. Usiamo altre due funzioni:
$$ \mathrm{cs}_k = \mathrm{sn}_k' , \qquad \mathrm{md}_k(r) = \int_0^r \mathrm{sn}_k(s) \, ds . $$ {#eq:rtop-md}
Quindi $\mathrm{cs}_1 = \cos$, $\mathrm{cs}_0 = 1$, $\mathrm{cs}_{-1} = \cosh$. Inoltre $\mathrm{md}_1(r) = 1 - \cos r$, $\mathrm{md}_0(r) = \frac{r^2}{2}$ e $\mathrm{md}_{-1}(r) = \cosh r - 1$. Integra $\mathrm{sn}_k'' = -k \, \mathrm{sn}_k$. Ottieni
$$ \mathrm{cs}_k' = -k \, \mathrm{sn}_k , \qquad \mathrm{cs}_k + k \, \mathrm{md}_k = 1 . $$ {#eq:rtop-cs}
Poiché $\mathrm{sn}_k > 0$ su $(0, D_k)$, la funzione $\mathrm{md}_k$ cresce strettamente su $[0, D_k]$.

::: definition def:rtop-hinge (Cerniera)
Una **cerniera geodetica** in una varietà riemanniana è una coppia di geodetiche $\gamma \colon [0, a] \to M$ e $c \colon [0, b] \to M$ di velocità unitaria da un punto $q$. Il suo angolo è l'angolo $\alpha \in [0, \pi]$ tra $\gamma'(0)$ e $c'(0)$, e la sua distanza tra gli estremi è $d(\gamma(a), c(b))$. Per $0 \le a, b \le D_k$ sia $\operatorname{side}_k(a, b, \alpha)$ la distanza tra gli estremi di una cerniera in $M_k^2$ con i lati $a$, $b$ e l'angolo $\alpha$.
:::

Il numero $\operatorname{side}_k(a, b, \alpha)$ non dipende dalla cerniera: le rotazioni di $M_k^2$ attorno a un punto agiscono in modo transitivo sulle direzioni in quel punto, e le isometrie agiscono in modo transitivo sui punti (@prop:rmet-models-symmetric).

::: proposition prop:rtop-cosines (Teorema del coseno)
Siano $0 \le a, b \le D_k$ e $\alpha \in [0, \pi]$. Allora $c = \operatorname{side}_k(a, b, \alpha)$ soddisfa
$$ \mathrm{md}_k(c) = \mathrm{md}_k(a - b) + \mathrm{sn}_k(a) \, \mathrm{sn}_k(b) \, (1 - \cos\alpha) . $$ {#eq:rtop-cosines}
Siano $0 < a, b < D_k$. Al crescere di $\alpha$ da $0$ a $\pi$, $c$ cresce strettamente da $|a - b|$ a $\min(a + b, 2D_k - a - b)$.
:::

::: proof
Sia $k = 1$ e sia $q$ un versore. Per la @prop:rgeo-model-geodesics gli estremi sono $x = \cos a \, q + \sin a \, u$ e $y = \cos b \, q + \sin b \, w$, con versori $u, w \perp q$ e $\langle u, w \rangle = \cos\alpha$. Quindi
$$ \cos c = \langle x, y \rangle = \cos a \cos b + \sin a \sin b \cos\alpha = \cos(a - b) - \sin a \sin b \, (1 - \cos\alpha) . $$
Questa è la tesi. Per $k = -1$ usa $\cosh c = -\langle x, y \rangle$ in $\mathbb{R}^{n,1}$, con lo stesso calcolo. Per $k = 0$ è il teorema del coseno del piano, diviso per $2$. Se moltiplichiamo la metrica per $\frac{1}{|k|}$, allora le lunghezze si moltiplicano per $|k|^{-1/2}$, e tutti e due i membri dell'@eq:rtop-cosines per $\frac{1}{|k|}$. Questo dà gli altri valori di $k$.

Il secondo membro cresce strettamente con $\alpha$, e così anche $c$. Per $\alpha = 0$ ottieni $c = |a - b|$. Per $\alpha = \pi$ il secondo membro è $\mathrm{md}_k(a + b)$, dalla formula di addizione. Se $a + b \le D_k$, allora $c = a + b$. Altrimenti $c = 2D_k - a - b$, poiché $\mathrm{md}_k$ è simmetrica rispetto a $D_k$ per $k > 0$.
:::

Quindi per dati lati $a, b \in (0, D_k)$ ogni numero $c$ con $|a - b| \le c \le \min(a + b, 2D_k - a - b)$ corrisponde a un angolo, che chiamiamo $\angle_k(a, b, c)$. È l'angolo opposto al lato $c$ nel triangolo di $M_k^2$ con lati $a, b, c$.

Ora fai muovere l'estremo del lato $b$. Per $a$ e $\alpha$ fissi la funzione $\hat{y}(t) = \mathrm{md}_k(\operatorname{side}_k(a, t, \alpha))$ è
$$ \hat{y}(t) = \mathrm{md}_k(a - t) + \mathrm{sn}_k(a) (1 - \cos\alpha) \, \mathrm{sn}_k(t) . $$ {#eq:rtop-model-side}
Per l'@eq:rtop-cs è la soluzione di
$$ \hat{y}'' + k \hat{y} = 1 , \qquad \hat{y}(0) = \mathrm{md}_k(a) , \qquad \hat{y}'(0) = -\mathrm{sn}_k(a) \cos\alpha . $$ {#eq:rtop-model-ode}
Quindi nel piano modello la distanza da un punto, misurata con $\mathrm{md}_k$ lungo una geodetica, soddisfa un'equazione lineare a coefficienti costanti.

## Un programma per ogni $k$

Per lati piccoli l'@eq:rtop-cosines è una differenza di numeri quasi uguali. L'equazione $\mathrm{md}_k(r) = 2 \, \mathrm{sn}_k(\frac{r}{2})^2$ elimina il problema: dà
$$ \mathrm{sn}_k(\tfrac{c}{2})^2 = \mathrm{sn}_k(\tfrac{a - b}{2})^2 + \mathrm{sn}_k(a) \, \mathrm{sn}_k(b) \sin^2 \tfrac{\alpha}{2} . $$ {#eq:rtop-half}
Per trovare l'angolo usiamo $\mathrm{sn}_k(x)^2 - \mathrm{sn}_k(y)^2 = \mathrm{sn}_k(x + y) \, \mathrm{sn}_k(x - y)$.

::: algorithm alg:rtop-model (Cerniere e triangoli nei piani modello)
In ingresso: $k$, e due lati $a$, $b$ con l'angolo $\alpha$, oppure tre lati $a$, $b$, $c$.

1. Per il terzo lato calcola $s = \mathrm{sn}_k(\frac{c}{2})$ dall'@eq:rtop-half, e inverti $\mathrm{sn}_k$ su $[0, \frac{D_k}{2}]$.
2. Per l'angolo opposto a $c$ calcola $\sin^2 \frac{\alpha}{2} = \dfrac{\mathrm{sn}_k(\frac{c + a - b}{2}) \, \mathrm{sn}_k(\frac{c - a + b}{2})}{\mathrm{sn}_k(a) \, \mathrm{sn}_k(b)}$.
:::

```go file=examples/G8/comparison/model.go region=model

// Sn returns sn_k(t).
func Sn(k, t float64) float64 {
    switch r := math.Sqrt(math.Abs(k)); {
    case k > 0:
        return math.Sin(r*t) / r
    case k < 0:
        return math.Sinh(r*t) / r
    }
    return t
}

// Side returns side_k(a, b, g) for sides a, b of at most D_k.
func Side(k, a, b, g float64) float64 {
    u, v := Sn(k, (a-b)/2), math.Sin(g/2)
    s := math.Sqrt(u*u + Sn(k, a)*Sn(k, b)*v*v) // s = Sn(k, c/2)
    switch r := math.Sqrt(math.Abs(k)); {
    case k > 0:
        return 2 / r * math.Asin(min(1, r*s))
    case k < 0:
        return 2 / r * math.Asinh(r*s)
    }
    return 2 * s
}

// Angle returns the angle opposite c in the model triangle with the sides a, b, c.
func Angle(k, a, b, c float64) float64 {
    q := Sn(k, (c+a-b)/2) * Sn(k, (c-a+b)/2) / (Sn(k, a) * Sn(k, b))
    return 2 * math.Asin(math.Sqrt(max(0, min(1, q))))
}
```

::: example ex:rtop-hinges (La cerniera con lati $1$, $1$ e angolo $60°$)
Il programma dà le distanze tra gli estremi $0.86851$, $1$ e $1.11633$ per $k = 1, 0, -1$, come nella @fig:rtop-opening. Per il triangolo con tre lati $1$ dà gli angoli $69.465°$, $60°$ e $52.643°$. Quindi la curvatura positiva avvicina gli estremi di una cerniera e rende grandi gli angoli di un triangolo.
:::

Supponi ora di conoscere solo $K \ge k$ su una varietà. La distanza tra gli estremi di ogni cerniera è al più quella in $M_k^2$? I campi di Jacobi non sanno nulla dei punti di taglio, quindi per lati lunghi non è chiaro. Cominciamo con geodetiche vicine.

::: check chk:rtop-opening
1. Trova $\operatorname{side}_1(\frac{\pi}{2}, \frac{\pi}{2}, \alpha)$ e $\operatorname{side}_1(\pi, t, \alpha)$.
2. Calcola $\angle_0(3, 4, 5)$. L'angolo $\angle_1$ dei lati $0.3$, $0.4$, $0.5$ è maggiore o minore?
3. Verifica l'@eq:rtop-model-ode per $k = 0$ con il teorema del coseno.
:::
