---
title: L'applicazione di Poincaré e la stabilità dei cicli
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/06-pbt-poincare-map.md
source_hash: "04b31f2d"
translator: agent
reviewed_by: ""
---

Poincaré ridusse lo studio di un'orbita periodica allo studio di un'applicazione di un segmento in sé. Seguiamo le soluzioni che partono su una trasversale per un punto dell'orbita finché non tornano sulla trasversale. L'applicazione che manda ogni punto iniziale al suo punto di ritorno ha il punto dell'orbita come punto fisso, e la sua derivata in quel punto decide se le soluzioni vicine si avvicinano all'orbita.

## L'applicazione di ritorno

Sia $\Gamma$ un'orbita periodica di periodo $T$, sia $\mathbf{p} \in \Gamma$ e sia $L = \{ \mathbf{p} + s \mathbf{v} : |s| < \delta \}$ una trasversale per $\mathbf{p}$ con la normale $\mathbf{n}$, in modo che $\mathbf{n} \cdot \mathbf{f}(\mathbf{p}) > 0$. La funzione $G(t, \boldsymbol{\eta}) = \mathbf{n} \cdot (\varphi_t(\boldsymbol{\eta}) - \mathbf{p})$ è di classe $C^1$ (@thm:dep-differentiable), con $G(T, \mathbf{p}) = 0$ e
$$ \partial_t G(T, \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\mathbf{p}) > 0 . $$
Per il teorema delle funzioni implicite (@thm:implicit-function) esiste, vicino a $\mathbf{p}$, una funzione $\tau$ di classe $C^1$ con $\tau(\mathbf{p}) = T$ e $G(\tau(\boldsymbol{\eta}), \boldsymbol{\eta}) = 0$. Quindi il punto $\varphi_{\tau(\boldsymbol{\eta})}(\boldsymbol{\eta})$ sta sulla retta per $L$, ed è vicino a $\mathbf{p}$ quando $\boldsymbol{\eta}$ è vicino a $\mathbf{p}$.

::: definition def:pbt-poincare-map (Applicazione di Poincaré)
L'**applicazione di Poincaré**, o applicazione di ritorno, di $\Gamma$ su $L$ è la funzione $P$ definita per $|s|$ piccolo da
$$ \varphi_{\tau(\mathbf{p} + s \mathbf{v})}(\mathbf{p} + s \mathbf{v}) = \mathbf{p} + P(s) \, \mathbf{v} . $$
Il numero $\tau(\mathbf{p} + s \mathbf{v})$ è il *tempo di ritorno*.
:::

::: lean def:pbt-poincare-map
:::

La funzione $P$ è di classe $C^1$, con $P(0) = 0$. Per $s$ piccolo, il tempo $\tau$ è il primo istante $t > 0$ in cui la soluzione incontra $L$. Infatti, l'orbita $\Gamma$ incontra $L$ solo in $\mathbf{p}$ (@prop:pbt-one-crossing). Quindi $\varphi_t(\mathbf{p})$ resta a distanza positiva da $L$ per $\varepsilon \le t \le T - \varepsilon$, e per continuità lo stesso vale per $\varphi_t(\boldsymbol{\eta})$ quando $\boldsymbol{\eta}$ è vicino a $\mathbf{p}$. I punti fissi di $P$ sono le orbite periodiche che attraversano $L$, e le iterate $P^k(s)$ sono gli attraversamenti successivi di una soluzione. Per il @thm:pbt-monotone l'applicazione è crescente: due soluzioni non possono scambiarsi l'ordine su $L$.

Per l'@eq:pbt-polar con $L$ sul semiasse $x$ positivo e $s = r - 1$, l'@eq:pbt-polar-solution dà
$$ P(s) = \big( 1 + ((1 + s)^{-2} - 1) e^{-4\pi} \big)^{-1/2} - 1 , \qquad P'(0) = e^{-4\pi} , $$
e il tempo di ritorno è $2\pi$ per ogni $s$. La derivata $P'(0)$ è piccolissima: un giro riduce la distanza dalla circonferenza del fattore $e^{-4\pi} \approx 3.5 \cdot 10^{-6}$.

## La derivata dell'applicazione

La derivata $P'(0)$ non richiede di conoscere le soluzioni vicino a $\Gamma$, solo $\Gamma$ stessa.

::: theorem thm:pbt-cycle-stability (Stabilità di un ciclo)
Sia $\gamma(t) = \varphi_t(\mathbf{p})$ una soluzione periodica di periodo $T$ e sia $P$ la sua applicazione di Poincaré su una trasversale per $\mathbf{p}$. Allora
$$ P'(0) = \exp \int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt . $$ {#eq:pbt-multiplier}
Se $P'(0) < 1$, ogni soluzione che parte vicino a $\Gamma$ tende a $\Gamma$, e $\Gamma$ è un ciclo limite attrattivo. Se $P'(0) > 1$, $\Gamma$ è un ciclo limite repulsivo.
:::

::: proof
Sia $M = D_{\boldsymbol{\xi}} \varphi_T(\mathbf{p})$, la derivata del flusso rispetto al punto iniziale. Per il @thm:dep-differentiable è il valore in $T$ della soluzione dell'equazione variazionale $Y' = D\mathbf{f}(\gamma(t)) \, Y$ con $Y(0) = I$. Per l'@ex:dep-variational-velocity, $\gamma'(t) = \mathbf{f}(\gamma(t))$ risolve questa equazione, quindi $M \mathbf{f}(\mathbf{p}) = \mathbf{f}(\gamma(T)) = \mathbf{f}(\mathbf{p})$.

Sia $\ell$ la forma lineare con $\ell(\mathbf{v}) = 1$ e $\ell(\mathbf{f}(\mathbf{p})) = 0$; esiste perché $\mathbf{v}$ e $\mathbf{f}(\mathbf{p})$ sono indipendenti. Allora $P(s) = \ell(\varphi_{\tau(\boldsymbol{\eta})}(\boldsymbol{\eta}) - \mathbf{p})$ con $\boldsymbol{\eta} = \mathbf{p} + s \mathbf{v}$. Per la regola della catena,
$$ P'(0) = \ell \big( \mathbf{f}(\mathbf{p}) \, D\tau(\mathbf{p}) \mathbf{v} + M \mathbf{v} \big) = \ell(M \mathbf{v}) . $$
Nella base $\mathbf{f}(\mathbf{p})$, $\mathbf{v}$ la matrice di $M$ è quindi $\begin{pmatrix} 1 & \ast \\ 0 & P'(0) \end{pmatrix}$, e $\det M = P'(0)$. La formula di Liouville (@thm:dep-liouville) dà $\det M = \exp \int_0^T \operatorname{tr} D\mathbf{f}(\gamma(t)) \, dt$, e la traccia di $D\mathbf{f}$ è la divergenza.

Sia $P'(0) < 1$, e scegliamo $k$ con $P'(0) < k < 1$. Per $|s|$ piccolo, $|P(s)| \le k |s|$, quindi le iterate $P^j(s)$ tendono a $0$ geometricamente, e così pure la distanza dei punti di attraversamento da $\mathbf{p}$. Tra due attraversamenti la soluzione percorre un tempo vicino a $T$, e per la continuità del flusso resta vicina a $\Gamma$. Una soluzione che parte vicino a $\Gamma$ incontra $L$ vicino a $\mathbf{p}$ entro un tempo vicino a $T$, per la continuità del flusso e il @lem:pbt-flow-box. Quindi tende a $\Gamma$. Nessun'altra orbita periodica sta vicino a $\Gamma$, perché darebbe un secondo punto fisso di $P$. Per $P'(0) > 1$ applichiamo il ragionamento a $-\mathbf{f}$, la cui applicazione di Poincaré è $P^{-1}$.
:::

Il numero $P'(0)$ non dipende dalla scelta di $\mathbf{p}$ né di $L$, perché non ne dipende il membro di destra dell'@eq:pbt-multiplier. La matrice $M$ è la matrice di monodromia dell'equazione variazionale lungo $\gamma$, un sistema lineare a coefficienti $T$-periodici. I suoi autovalori sono i moltiplicatori di Floquet della @def:lvar-floquet-multiplier, e la dimostrazione mostra che sono $1$, dalla direzione lungo l'orbita, e $P'(0)$. Un'orbita periodica è *iperbolica* quando $P'(0) \ne 1$.

Per l'@eq:pbt-polar la divergenza è $2 - 4r^2$, che vale $-2$ sulla circonferenza goniometrica, e l'@eq:pbt-multiplier dà di nuovo $P'(0) = e^{-4\pi}$. Per l'anello @eq:pbt-annulus l'integrale è $-14.066$, e per il ciclo di van der Pol con $\mu = 1$, dove $\operatorname{div} \mathbf{f} = \mu (1 - x^2)$, è $-7.059$, quindi $P'(0) \approx 8.6 \cdot 10^{-4}$ (@fig:pbt-poincare-map). Un ciclo che trascorre più tempo dove la divergenza è negativa attrae più rapidamente. Quando $P'(0) = 1$ il criterio non è concludente, come per il ciclo semistabile dell'@exr:pbt-semistable.

## Il teorema di Liénard

Liénard dimostrò nel 1928 che il ciclo di van der Pol è unico, per una classe di equazioni che lo contiene. Enunciamo il risultato; [@hirsch2013, Capitolo 12] danno una dimostrazione che studia l'applicazione $\alpha \mapsto \beta$ della @sec:pbt-trapping con stime di energia simili a quelle della @prop:pbt-van-der-pol.

::: proposition prop:pbt-lienard (Teorema di Liénard)
Consideriamo $x'' + g(x) x' + h(x) = 0$, dove $g$ e $h$ sono di classe $C^1$ su $\mathbb{R}$, $h$ è dispari con $h(x) > 0$ per $x > 0$, e $g$ è pari. Sia $G(x) = \int_0^x g$, e supponiamo che $G$ abbia un solo zero positivo $a$, che $G < 0$ su $(0, a)$, e che $G$ sia positiva e crescente su $(a, \infty)$ con $G(x) \to \infty$. Allora il sistema ha una e una sola orbita periodica, che attrae ogni orbita diversa dall'equilibrio $\mathbf{0}$.
:::

L'equazione di van der Pol ha $g(x) = \mu (x^2 - 1)$, $h(x) = x$, $G(x) = \mu (x^3/3 - x)$ e $a = \sqrt3$. Quindi per ogni $\mu > 0$ il suo ciclo è unico, e ogni soluzione diversa da $\mathbf{0}$ vi tende.

::: figure fig:pbt-poincare-map {fig=n4-pbt-poincare-map panels=2 width=1.0}
L'applicazione di Poincaré del sistema di van der Pol con $\mu = 1$ sul semiasse $x$ positivo, calcolata con l'@alg:pbt-poincare-map. (a) Il grafico di $P$ e la diagonale; il punto fisso è $s^* = 2.0086$, con $P'(s^*) \approx 8.6 \cdot 10^{-4}$. I gradini mostrano le iterate da $s = 0.2$. (b) L'orbita corrispondente nel piano.
:::

## Calcolo dell'applicazione

L'applicazione si calcola seguendo le soluzioni finché non tornano sulla sezione. Il punto di ritorno è lo zero della funzione $\mathbf{n} \cdot (\mathbf{x} - \mathbf{p})$ lungo un passo, e il metodo delle secanti lo trova regolando l'ampiezza dell'ultimo passo.

::: algorithm alg:pbt-poincare-map (Un ritorno a una sezione)
1. ingressi: il campo $\mathbf{f}$, un punto $\mathbf{p}$ e una direzione $\mathbf{v}$ della sezione, un parametro $s$, un passo $h > 0$ e un numero $N$ di passi
2. $\mathbf{n} \leftarrow (-v_2, v_1)$, $g(\mathbf{x}) = \mathbf{n} \cdot (\mathbf{x} - \mathbf{p})$, $\mathbf{x} \leftarrow \mathbf{p} + s \mathbf{v}$, $t \leftarrow 0$
3. $\sigma \leftarrow$ il segno di $\mathbf{n} \cdot \mathbf{f}(\mathbf{x})$; se è $0$, fermati con un errore
4. ripeti $N$ volte:
5. $\quad$ $\mathbf{y} \leftarrow$ un passo dell'@alg:foe-rk4 di ampiezza $h$ da $\mathbf{x}$
6. $\quad$ se $\sigma g(\mathbf{x}) < 0 \le \sigma g(\mathbf{y})$: trova $\theta \in (0, h]$ con $g = 0$ dopo un passo di ampiezza $\theta$ da $\mathbf{x}$ con il metodo delle secanti che parte da $0$ e $h$; restituisci il parametro del punto finale e il tempo $t + \theta$
7. $\quad$ $\mathbf{x} \leftarrow \mathbf{y}$, $t \leftarrow t + h$
8. fermati con un errore: nessun ritorno
:::

Il criterio nel passo 6 salta l'istante iniziale, dove $g = 0$, e conta solo gli attraversamenti nella direzione del primo. La funzione `Return` del pacchetto Go `poincare` segue l'algoritmo.

```go file=examples/N4/poincare/poincare.go region=return
x := c.Point(s)
fx := f(0, x)
sigma := -c.V[1]*fx[0] + c.V[0]*fx[1]
if sigma == 0 {
    return 0, 0, ErrTangent
}
sigma = math.Copysign(1, sigma)
t := 0.0
for k := 0; k < maxSteps; k++ {
    y := rk.RK4(f, 0, x, h)
    g0, g1 := sigma*c.side(x), sigma*c.side(y)
    if g0 < 0 && g1 >= 0 {
        // secant method for the step theta with side = 0
        a, b := 0.0, h
        ga, gb := g0, g1
        z := y
        for it := 0; it < 50 && math.Abs(gb) > 1e-14; it++ {
            th := b - gb*(b-a)/(gb-ga)
            z = rk.RK4(f, 0, x, th)
            a, ga = b, gb
            b, gb = th, sigma*c.side(z)
        }
        return c.coord(z), t + b, nil
    }
    x = y
    t += h
}
return 0, 0, ErrNoReturn
```

Un punto fisso di $P$ è uno zero di $P(s) - s$, e la funzione `Cycle` lo trova con il metodo delle secanti. Per il sistema polare i test del pacchetto ritrovano $P(s)$ della formula qui sopra con precisione $10^{-8}$ e il moltiplicatore $e^{-4\pi}$ con uno scarto dello $0.1\%$. Per il sistema di van der Pol con $\mu = 1$ trovano il ciclo per $(2.0086, 0)$ con il periodo $6.6633$, e un rapporto incrementale di $P$ dà $\log P'(s^*) \approx -7.06$, in accordo con il valore $-7.059$ dell'@eq:pbt-multiplier.

## Oscillazioni di rilassamento

Per $\mu$ piccolo il ciclo di van der Pol è vicino alla circonferenza di raggio $2$, e il suo periodo è vicino a $2\pi$. Per $\mu$ grande cambia forma. Nel piano di Liénard poniamo $y = \mu w$ e $F(x) = \mu \hat F(x)$ con $\hat F(x) = x^3/3 - x$. Allora
$$ x' = \mu \big( w - \hat F(x) \big) , \qquad w' = -x / \mu . $$
Lontano dalla curva $w = \hat F(x)$ la variabile $x$ si muove rapidamente, con una velocità dell'ordine di $\mu$, mentre $w$ si muove lentamente, con una velocità dell'ordine di $1/\mu$. Quindi la soluzione salta orizzontalmente fino alla curva e poi striscia lungo uno dei suoi rami esterni $|x| \ge 1$, finché raggiunge un ginocchio in $x = \pm 1$ e salta sull'altro ramo. Il salto dal ginocchio $(1, -\frac23)$ atterra in $x = -2$, poiché $\hat F(-2) = -\frac23$. Sul ramo $w = \hat F(x)$ si ha $w' = (x^2 - 1) x' = -x/\mu$, quindi il tempo per strisciare da $x = 2$ a $x = 1$ è
$$ \mu \int_1^2 \frac{x^2 - 1}{x} \, dx = \mu \Big( \frac32 - \ln 2 \Big) . $$
I due rami danno il periodo $T \approx (3 - 2\ln 2) \mu \approx 1.614 \mu$, e l'ampiezza resta vicina a $2$. Questi accumuli lenti seguiti da scariche improvvise si chiamano *oscillazioni di rilassamento*; van der Pol le usò per modellare il battito cardiaco. La @fig:pbt-relaxation mostra il ciclo e la soluzione $x(t)$ per $\mu = 10$, dove il periodo calcolato è $19.08$. Il termine principale $16.14$ sbaglia di circa $3$. Il termine successivo dello sviluppo è $7.014 \, \mu^{-1/3}$, che deriva dal tempo trascorso vicino ai ginocchi, e porta la stima a $19.4$.

::: figure fig:pbt-relaxation {fig=n4-pbt-relaxation panels=2 width=1.0}
Oscillazioni di rilassamento dell'equazione di van der Pol con $\mu = 10$. (a) Il ciclo (in colore) nel piano di $x$ e $w = y / \mu$ segue i rami esterni della cubica $w = x^3/3 - x$ (tratteggiata) e salta da un ramo all'altro nei ginocchi. (b) La soluzione $x(t)$ striscia e salta, con il periodo $19.08$.
:::

::: check chk:pbt-poincare-map
1. Un ciclo ha $P'(0) = 0.2$. Quanti giri servono, all'incirca, a una soluzione vicina per ridurre la distanza di un fattore $10^{-6}$?
2. Quanto vale $\int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt$ per un'orbita chiusa di un sistema hamiltoniano $\mathbf{x}' = J \nabla H$?
3. Calcola il periodo previsto da $(3 - 2\ln 2)\mu$ per $\mu = 5$, e confrontalo con il valore calcolato $11.61$.
:::
