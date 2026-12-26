---
title: Soluzioni
source: content/N2-multivariable-calculus/12-line-integrals/solutions.md
source_hash: "e6a42de4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:li-fields
1. Le frecce sono orizzontali. Sopra l'asse $x$ puntano a destra, sotto a sinistra, e sull'asse sono $\mathbf{0}$. La loro lunghezza è $|y|$. Le linee di flusso soddisfano $x' = y$ e $y' = 0$, quindi $y = y_0$ e $x = x_0 + y_0 t$. Ogni retta orizzontale è percorsa con velocità scalare $|y_0|$, e ogni punto dell'asse $x$ è una linea di flusso costante.
2. $\boldsymbol{\gamma}'(t) = (e^t, 2e^{2t}) = (x, 2y)$ in $\boldsymbol{\gamma}(t)$. Poiché $e^{2t} = (e^t)^2$, l'immagine sta sulla parabola $y = x^2$, ed è la metà con $x > 0$.
3. Il campo costante $(1, \frac12)$ è il gradiente di $x + \frac{y}{2}$, e il campo radiale è il gradiente di $\frac12(x^2 + y^2)$. Il campo $(x, -y)$ è il gradiente di $\frac12(x^2 - y^2)$. Il campo di rotazione non è un gradiente (@ex:li-test).
:::

::: answer chk:li-integrals
1. $\boldsymbol{\gamma}(t) = (3t, 4t)$ per $0 \le t \le 1$ ha velocità scalare 5, quindi l'integrale è $\int_0^1 3t \cdot 5 \, dt = \frac{15}{2}$.
2. Con $(\cos t, \sin t)$ l'integrando è $\sin t \cdot (-\sin t) - \cos t \cdot \cos t = -1$, quindi l'integrale è $-2\pi$.
3. $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = (\cos t, \sin t, t) \cdot (-\sin t, \cos t, 1) = t$, quindi il lavoro è $\int_0^{2\pi} t \, dt = 2\pi^2$.
:::

::: answer chk:li-reparametrization
1. Il segmento da $(1, 1)$ a $(0, 0)$ è la curva inversa, quindi l'integrale è $-\frac56$.
2. Sì. Un integrale di linea rispetto alla lunghezza d'arco non dipende dal verso (punto 3 del @thm:line-integral-reparametrization). In entrambi i casi si ha $\int_0^1 (1 - t)^2 \sqrt2 \, dt = \frac{\sqrt2}{3}$.
3. Sia $\boldsymbol{\gamma}$ definita su $[a, b]$ e ripartiamo da $\boldsymbol{\gamma}(c)$. La nuova curva percorre $\boldsymbol{\gamma}$ su $[c, b]$ e poi $\boldsymbol{\gamma}$ su $[a, c]$. Per la @prop:li-rules il suo integrale è la somma degli stessi due pezzi nell'altro ordine.
:::

::: answer chk:li-gradient
1. $y \, dx + x \, dy$ è $\nabla(xy) \cdot d\mathbf{r}$, quindi l'integrale è $3 \cdot 4 - 1 \cdot 2 = 10$.
2. La circonferenza è chiusa, quindi il lavoro è 0.
3. $\partial P / \partial y = c$ e $\partial Q / \partial x = 1$, quindi un campo gradiente richiede $c = 1$. Per $c = 1$ la funzione $\frac{x^3}{3} + xy$ è un potenziale.
:::

::: answer chk:li-conservative
1. $\partial P / \partial y = e^y = \partial Q / \partial x$, quindi il campo è chiuso. Il piano è stellato, quindi il campo è conservativo per il @thm:poincare-lemma. Integriamo $e^y$ rispetto a $x$ per ottenere $x e^y + g(y)$ e confrontiamo $\partial / \partial y$ con $x e^y + 1$: $g' = 1$. Quindi $f(x, y) = x e^y + y$.
2. No. $\partial P / \partial y = x^2$ e $\partial Q / \partial x = y^2$ sono diversi, quindi il campo non è chiuso e per la @prop:li-conservative-closed non è conservativo.
3. È convesso, quindi è stellato. Se $y_1 > x_1^2$, $y_2 > x_2^2$ e $0 \le t \le 1$, allora $(1 - t)y_1 + t y_2 > (1 - t)x_1^2 + t x_2^2 \ge \big( (1 - t)x_1 + t x_2 \big)^2$, perché $x^2$ è una funzione convessa.
:::

::: answer chk:li-winding
1. $\mathbf{A}(\boldsymbol{\gamma}(t)) = (\sin 3t, \cos 3t)$ e $\boldsymbol{\gamma}'(t) = (-3\sin 3t, -3\cos 3t)$, quindi l'integrando è $-3$ e il numero di avvolgimento è $\frac{-6\pi}{2\pi} = -3$. La curva compie tre giri in senso orario attorno all'origine.
2. È 0, per il punto 2 della @prop:li-winding-rules: il quadrato sta nel semipiano $x > \frac12$, che non contiene l'origine.
3. Sì. Il semipiano destro è convesso e non contiene l'origine, quindi si applica il @thm:poincare-lemma. Un potenziale è $\arctan(y / x)$, che è l'angolo $\theta$ in quel semipiano.
:::

## Esercizi

::: solution exr:li-scalar-practice
1. $\boldsymbol{\gamma}(t) = (1 - t, t)$ ha velocità scalare $\sqrt2$ e su di essa vale $x + y = 1$. L'integrale è $\sqrt2$.
2. La velocità scalare è $\lVert (-\sin t, \cos t, 1) \rVert = \sqrt2$, quindi l'integrale è $\int_0^{2\pi} t \sqrt2 \, dt = 2\sqrt2\,\pi^2$.
3. $\boldsymbol{\gamma}(t) = (t, t^2)$ ha velocità scalare $\sqrt{1 + 4t^2}$, quindi l'integrale è $\int_0^1 t\sqrt{1 + 4t^2} \, dt = \Big[ \frac{1}{12} (1 + 4t^2)^{3/2} \Big]_0^1 = \frac{5\sqrt5 - 1}{12} \approx 0.85$.
:::

::: solution exr:li-vector-practice
1. Su $(t, t)$ l'integrando è $t^2 + t^2$ e l'integrale è $\frac23$.
2. Su $(t, t^2)$, $dx = dt$ e $dy = 2t \, dt$, quindi l'integrando è $t^2 + t^3 \cdot 2t$ e l'integrale è $\frac13 + \frac25 = \frac{11}{15}$.
3. Sull'asse $x$, $(t, 0)$, l'integrando è $t^2$, che dà $\frac13$. Sul lato verticale, $(1, t)$, è $xy \cdot 1 = t$, che dà $\frac12$. La somma è $\frac56$.

I tre valori sono diversi, quindi il campo non è conservativo. Il test lo conferma: $\partial P / \partial y = 0$ ma $\partial Q / \partial x = y$.
:::

::: solution exr:li-work-helix
$\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = (-\sin t, \cos t, t) \cdot (-\sin t, \cos t, 1) = 1 + t$, quindi il lavoro è $2\pi + 2\pi^2$. Lungo l'elica invertita è $-(2\pi + 2\pi^2)$, per il @thm:line-integral-reparametrization.
:::

::: solution exr:li-closed-practice
1. Chiuso, poiché $\partial P / \partial y = 1 = \partial Q / \partial x$. Un potenziale è $x^2 + xy + y^2$.
2. Chiuso, poiché entrambe le derivate parziali sono $2y$. Un potenziale è $xy^2 + y$.
3. Non chiuso: $\partial P / \partial y = x$ e $\partial Q / \partial x = y$.
4. Chiuso, poiché entrambe le derivate parziali sono $-e^x \sin y$. Un potenziale è $e^x \cos y$.

Il piano è stellato, quindi per ogni campo chiuso esiste un potenziale per il @thm:poincare-lemma.
:::

::: solution exr:li-potential-space
1. $\partial P / \partial y = 1 = \partial Q / \partial x$, $\partial P / \partial z = 2x = \partial R / \partial x$ e $\partial Q / \partial z = 0 = \partial R / \partial y$. Integriamo $P$ rispetto a $x$: $f = x^2 z + xy + g(y, z)$. Allora $\partial f / \partial y = x + \partial g / \partial y = x$, quindi $g = k(z)$. Allora $\partial f / \partial z = x^2 + k'(z) = x^2 + 1$, quindi $k(z) = z$. Un potenziale è $f(x, y, z) = x^2 z + xy + z$.
2. $\mathbf{F}(t\mathbf{x}) \cdot \mathbf{x} = (2t^2 xz + ty)x + tx \cdot y + (t^2 x^2 + 1)z = 3t^2 x^2 z + 2t xy + z$. L'integrale su $0 \le t \le 1$ è $x^2 z + xy + z$, lo stesso potenziale.
3. La curva va da $(0, 0, 0)$ a $(1, 2, 3)$, quindi il lavoro è $f(1, 2, 3) - f(0, 0, 0) = 3 + 2 + 3 = 8$.
:::

::: solution exr:li-central-work
1. Qui $g(r) = 1/r^2$, con primitiva $h(r) = -1/r$. Quindi $f(\mathbf{x}) = -1/\lVert \mathbf{x} \rVert$ è un potenziale.
2. $\lVert (0, 3, 4) \rVert = 5$, quindi il lavoro è $-\frac15 - (-1) = \frac45$.
3. Il lavoro è $1 - \frac1R$ e il suo limite è 1. La repulsione allontana la carica e le fornisce una quantità di energia finita, anche su un cammino infinito.
:::

::: solution exr:li-ellipse-circulation
1. $\oint x \, dy = \int_0^{2\pi} a\cos t \cdot b\cos t \, dt = \pi ab$, e $\oint -y \, dx = \int_0^{2\pi} (-b\sin t)(-a\sin t) \, dt = \pi ab$.
2. $\frac12 (\pi ab + \pi ab) = \pi ab$, che è l'area dell'ellisse. Il Capitolo 13 mostra che $\frac12 \oint x \, dy - y \, dx$ è l'area della regione interna a ciascuna di queste curve chiuse.
3. $x \, dx = \nabla \big( \frac{x^2}{2} \big) \cdot d\mathbf{r}$, e la curva è chiusa, quindi l'integrale è 0.
:::

::: solution exr:li-estimate
1. $\lVert \mathbf{F} \rVert^2 = \sin^2(xy) + \cos^2(x + y) \le 2$, quindi $M = \sqrt2$ e la lunghezza della circonferenza è $2\pi$.
2. Il campo costante $(1, 0)$ e il segmento da $(0, 0)$ a $(1, 0)$: l'integrale è 1, $M = 1$ e $L = 1$. In generale c'è uguaglianza quando $\mathbf{F}$ ha lunghezza $M$ e punta nella direzione di $\boldsymbol{\gamma}'$ in ogni punto della curva.
3. $\mathbf{F}$ è continua su un disco chiuso centrato in $\mathbf{p}$, quindi lì è limitata da qualche $M$, per il @thm:extreme-value-rn. Per $n$ sufficientemente grande la circonferenza è contenuta in questo disco, e la maggiorazione dà $|\oint_{\boldsymbol{\gamma}_n} \mathbf{F} \cdot d\mathbf{r}| \le M \cdot 2\pi / n \to 0$. Il campo angolare non è definito in $\mathbf{0}$, e sulla circonferenza di raggio $1/n$ la sua lunghezza è $n$. La maggiorazione è allora $n \cdot 2\pi/n = 2\pi$, e l'integrale vale $2\pi$ per ogni $n$.
:::

::: solution exr:li-wire-helix
1. $\mathbf{B}(\boldsymbol{\gamma}(t)) = (-\sin t, \cos t, 0)$ e $\boldsymbol{\gamma}'(t) = (-\sin t, \cos t, 1)$, quindi l'integrando è 1 e l'integrale vale $4\pi$.
2. Un punto $(x, y, z)$ appartiene a $V$ esattamente quando $(x, y)$ appartiene all'insieme $U$ della @prop:li-angle-potential. Quindi $V$ è aperto e $f(x, y, z) = \theta(x, y)$ è di classe $C^1$ su $V$, con $\nabla f = (\partial\theta / \partial x, \partial\theta / \partial y, 0) = \mathbf{B}$.
3. L'elica incontra il semipiano in $t = \pi$ e $t = 3\pi$, nei punti $(-1, 0, \pi)$ e $(-1, 0, 3\pi)$. Quindi non è una curva in $V$ e il teorema non si applica. Lungo l'elica l'angolo cresce di $4\pi$, ma $\theta$ salta indietro di $2\pi$ ogni volta che l'elica attraversa il semipiano.
:::

::: solution exr:li-compute
Il file `examples/N2/lineint/lineint_test.go` svolge le tre parti:

```go file=examples/N2/lineint/lineint_test.go region=samples
rot := func(p Vec) Vec { return Vec{-p.Y, p.X} }
for _, m := range []int{10, 100, 1000} {
    s := Polyline(rot, circle(m))
    fmt.Printf("m=%-5d estimate %.8f  error %.1e\n", m, s, s-2*math.Pi)
}
// The limacon r = 1/2 + cos t and three points.
m := 2000
p := make([]Vec, m+1)
for k := range p {
    t := 2 * math.Pi * float64(k) / float64(m)
    r := 0.5 + math.Cos(t)
    p[k] = Vec{r * math.Cos(t), r * math.Sin(t)}
}
for _, c := range []Vec{{0.25, 0}, {1, 0}, {-0.6, 0}} {
    w := Winding(p, c)
    fmt.Printf("around (%5.2f, %4.2f): estimate %+.6f  rounded %d\n", c.X, c.Y, w, int(math.Round(w)))
}
```
Uscita:
```text
m=10    estimate 5.87785252  error -4.1e-01
m=100   estimate 6.27905195  error -4.1e-03
m=1000  estimate 6.28314397  error -4.1e-05
around ( 0.25, 0.00): estimate +2.000007  rounded 2
around ( 1.00, 0.00): estimate +1.000002  rounded 1
around (-0.60, 0.00): estimate -0.000000  rounded 0
```
1. Per una corda da $\mathbf{p}_k$ a $\mathbf{p}_{k+1}$ con punto medio $\mathbf{m}$, il termine è $(-m_2, m_1) \cdot (\mathbf{p}_{k+1} - \mathbf{p}_k) = \det(\mathbf{m}, \mathbf{p}_{k+1} - \mathbf{p}_k)$. Con $\mathbf{m} = \frac12(\mathbf{p}_k + \mathbf{p}_{k+1})$ questo è $\det(\mathbf{p}_k, \mathbf{p}_{k+1}) = \sin(2\pi/m)$, lo stesso per ogni corda. Quindi la somma è $m \sin(2\pi/m)$. Con $h = 2\pi/m$ e $\sin h = h - h^3/6 + \dots$, la somma vale $2\pi - (2\pi)^3/(6m^2) + \dots$, e $(2\pi)^3/600 \approx 0.41$, come nei risultati.
2. I valori arrotondati 2, 1 e 0 sono i numeri di avvolgimento della @fig:li-winding-number.
3. Se un punto medio coincide esattamente con $\mathbf{p}$, allora `Angle` divide 0 per 0, il che dà il valore in virgola mobile NaN (not a number). Go non si ferma in questo caso, e la somma è NaN. Se $\mathbf{p}$ sta sulla curva ma non è un punto medio, il programma restituisce un numero. Per il @pit:li-winding-on-curve questo numero non significa nulla, perché il numero di avvolgimento non è definito per i punti sulla curva.
:::

::: solution exr:li-flow-no-cycle
1. Per la regola della catena, $\frac{d}{dt} f(\boldsymbol{\gamma}(t)) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$, e $\boldsymbol{\gamma}'(t) = \nabla f(\boldsymbol{\gamma}(t))$.
2. La curva è di classe $C^1$, poiché $\boldsymbol{\gamma}' = \nabla f(\boldsymbol{\gamma})$ è continua. Per il @thm:gradient-theorem e il punto 1,
$$ 0 = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) = \int_a^b \lVert \nabla f(\boldsymbol{\gamma}(t)) \rVert^2 \, dt . $$
L'integrando è continua e non negativa, quindi è nulla in ogni $t \in [a, b]$: se fosse positiva in un punto, sarebbe positiva su un intervallo piccolo e l'integrale sarebbe positivo. Dunque $\boldsymbol{\gamma}'(t) = \mathbf{0}$ per ogni $t \in [a, b]$, e $\boldsymbol{\gamma}$ è costante su $[a, b]$ per il teorema di Lagrange applicato a ciascuna coordinata.
3. Le circonferenze sono linee di flusso chiuse non costanti. Quindi il campo di rotazione non è un gradiente su nessun insieme aperto che contenga una di queste circonferenze. Questo è coerente con l'@ex:li-test.
:::

::: solution exr:li-winding-constant
1. Sviluppiamo il quadrato della norma:
$$ \Big\lVert \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} - \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert^2} \Big\rVert^2 = \frac{1}{\lVert \mathbf{u} \rVert^2} - \frac{2 \, \mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} + \frac{1}{\lVert \mathbf{v} \rVert^2} = \frac{\lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{u} \rVert^2}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} = \frac{\lVert \mathbf{u} - \mathbf{v} \rVert^2}{\lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2} . $$
Il campo angolare è $\mathbf{A}(\mathbf{u}) = J(\mathbf{u} / \lVert \mathbf{u} \rVert^2)$ con la rotazione $J(x, y) = (-y, x)$, che conserva le lunghezze. Quindi vale la stessa limitazione per $\mathbf{A}$.
2. L'immagine $K$ è chiusa e limitata, come immagine di $[a, b]$ tramite una funzione continua. La distanza da $\mathbf{p}_0$ è continua, quindi ha un minimo $d$ su $K$ per il @thm:extreme-value-rn, e $d > 0$ poiché $\mathbf{p}_0 \notin K$. Per $\mathbf{x} \in K$ e $\lVert \mathbf{p} - \mathbf{p}_0 \rVert < d/2$ si ha $\lVert \mathbf{x} - \mathbf{p}_0 \rVert \ge d$ e $\lVert \mathbf{x} - \mathbf{p} \rVert > d/2$. Per il punto 1, con $\mathbf{u} = \mathbf{x} - \mathbf{p}$ e $\mathbf{v} = \mathbf{x} - \mathbf{p}_0$,
$$ \lVert \mathbf{A}_{\mathbf{p}}(\mathbf{x}) - \mathbf{A}_{\mathbf{p}_0}(\mathbf{x}) \rVert \le \frac{\lVert \mathbf{p} - \mathbf{p}_0 \rVert}{(d/2) \, d} . $$
Per i punti 1 e 3 della @prop:li-rules, $2\pi |w(\boldsymbol{\gamma}, \mathbf{p}) - w(\boldsymbol{\gamma}, \mathbf{p}_0)| \le 2 L \lVert \mathbf{p} - \mathbf{p}_0 \rVert / d^2$. Dividiamo per $2\pi$.
3. Siano $\mathbf{p}$ e $\mathbf{q}$ punti di un insieme $S$ di questo tipo, e sia $\boldsymbol{\sigma} \colon [0, 1] \to S$ un cammino da $\mathbf{p}$ a $\mathbf{q}$. Per il punto 2 la funzione $s \mapsto w(\boldsymbol{\gamma}, \boldsymbol{\sigma}(s))$ è continua e, per il @thm:winding-integer, i suoi valori sono interi. Se assumesse due valori diversi, per il teorema dei valori intermedi (@thm:intermediate-value) assumerebbe ogni numero compreso tra i due, e alcuni di questi non sono interi. Quindi è costante, e $w(\boldsymbol{\gamma}, \mathbf{p}) = w(\boldsymbol{\gamma}, \mathbf{q})$.
4. Sia $\mathbf{q}$ un punto esterno al disco, raggiunto da $\mathbf{p}$ con un cammino che non incontra $K$. Per il punto 3 della @prop:li-winding-rules, $w(\boldsymbol{\gamma}, \mathbf{q}) = 0$. L'immagine del cammino è connessa per cammini e non incontra $K$, quindi per il punto 3, $w(\boldsymbol{\gamma}, \mathbf{p}) = w(\boldsymbol{\gamma}, \mathbf{q}) = 0$.
:::

::: solution exr:li-dog-leash
Per $0 \le s \le 1$ sia $\boldsymbol{\gamma}_s = \boldsymbol{\delta} + s(\boldsymbol{\gamma} - \boldsymbol{\delta})$. Ciascuna $\boldsymbol{\gamma}_s$ è una curva chiusa liscia a tratti con la stessa partizione, e non passa per l'origine:
$$ \lVert \boldsymbol{\gamma}_s(t) \rVert \ge \lVert \boldsymbol{\delta}(t) \rVert - s \lVert \boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t) \rVert > 0 . $$
Sia $W(s) = w(\boldsymbol{\gamma}_s, \mathbf{0})$. Su ogni tratto $[t_{i-1}, t_i]$ l'integrando
$$ \phi(s, t) = \mathbf{A}\big( \boldsymbol{\delta}(t) + s(\boldsymbol{\gamma}(t) - \boldsymbol{\delta}(t)) \big) \cdot \big( \boldsymbol{\delta}'(t) + s(\boldsymbol{\gamma}'(t) - \boldsymbol{\delta}'(t)) \big) $$
è continua sull'insieme chiuso e limitato $[0, 1] \times [t_{i-1}, t_i]$, quindi lì è uniformemente continua per il @thm:uniform-continuity-rn. Per $\varepsilon > 0$ esiste $\eta > 0$ tale che $|\phi(s, t) - \phi(s_0, t)| < \varepsilon$ per ogni $t$ quando $|s - s_0| < \eta$. Allora gli integrali sul tratto differiscono al più di $\varepsilon (t_i - t_{i-1})$. Dunque $W$ è continua su $[0, 1]$. I suoi valori sono interi per il @thm:winding-integer, quindi $W$ è costante, con lo stesso ragionamento del punto 3 dell'@exr:li-winding-constant. Così $w(\boldsymbol{\delta}, \mathbf{0}) = W(0) = W(1) = w(\boldsymbol{\gamma}, \mathbf{0})$.
:::

::: solution exr:li-punctured-plane
Sia $\mathbf{G} = \mathbf{F} - c\mathbf{A}$. È chiuso, come somma di campi chiusi, e $\oint_C \mathbf{G} \cdot d\mathbf{r} = 2\pi c - c \cdot 2\pi = 0$ per l'@eq:li-angle-circle.

Sia $U_1$ il piano privato della semiretta $\{(x, 0) : x \le 0\}$ e $U_2$ il piano privato di $\{(x, 0) : x \ge 0\}$. Sono aperti e stellati rispetto a $(1, 0)$ e $(-1, 0)$, quindi per il @thm:poincare-lemma esistono potenziali $g_1$ di $\mathbf{G}$ su $U_1$ e $g_2$ su $U_2$. La loro intersezione è l'unione del semipiano superiore aperto $H_+$ e del semipiano inferiore aperto $H_-$. Su di essa $\nabla(g_1 - g_2) = \mathbf{0}$. Ciascun semipiano è convesso, quindi per il @thm:gradient-theorem lungo i segmenti, $g_1 - g_2$ è una costante $k_+$ su $H_+$ e una costante $k_-$ su $H_-$.

Percorriamo la circonferenza unitaria a partire da $(0, -1)$, come permette la risposta al @chk:li-reparametrization. La semicirconferenza destra $C_r$, da $(0, -1)$ attraverso $(1, 0)$ fino a $(0, 1)$, sta in $U_1$. La semicirconferenza sinistra $C_l$, da $(0, 1)$ attraverso $(-1, 0)$ fino a $(0, -1)$, sta in $U_2$. Quindi
$$ 0 = \oint_C \mathbf{G} \cdot d\mathbf{r} = \big( g_1(0, 1) - g_1(0, -1) \big) + \big( g_2(0, -1) - g_2(0, 1) \big) = k_+ - k_- . $$
Ora poniamo $g = g_1$ su $U_1$ e $g = g_2 + k_+$ su $U_2$. Sull'intersezione le due formule coincidono, poiché $k_+ = k_-$. L'unione di $U_1$ e $U_2$ è $\mathbb{R}^2 \setminus \{\mathbf{0}\}$. Intorno a ogni punto, $g$ coincide con $g_1$ oppure con $g_2 + k_+$, quindi è di classe $C^1$ con $\nabla g = \mathbf{G}$.
:::

::: solution exr:li-gradient-lean
La dimostrazione è quella del @thm:gradient-theorem. La regola della catena `HasFDerivAt.comp_hasDerivAt` dà la derivata di $t \mapsto f(\boldsymbol{\gamma}(t))$, e `integral_eq_sub_of_hasDerivAt` è il secondo teorema fondamentale del calcolo. Richiede inoltre che l'integrando sia integrabile, il che segue dalla sua continuità. In questa versione di Mathlib, `ContDiff.differentiable` e `ContDiff.continuous_fderiv` prendono il fatto `1 ≠ 0` come argomento. Questo file compila con Mathlib:
```lean
import Mathlib.Analysis.Calculus.FDeriv.Comp
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open intervalIntegral

/-- The gradient theorem: the line integral of the derivative of `f` along `γ`
is the change of `f` between the ends of the curve. -/
theorem gradient_theorem (f : ℝ × ℝ → ℝ) (γ : ℝ → ℝ × ℝ) (hf : ContDiff ℝ 1 f)
    (hγ : ContDiff ℝ 1 γ) (a b : ℝ) :
    ∫ t in a..b, fderiv ℝ f (γ t) (deriv γ t) = f (γ b) - f (γ a) := by
  apply integral_eq_sub_of_hasDerivAt
  · intro t _
    have h1 : HasFDerivAt f (fderiv ℝ f (γ t)) (γ t) :=
      (hf.differentiable one_ne_zero (γ t)).hasFDerivAt
    have h2 : HasDerivAt γ (deriv γ t) t := (hγ.differentiable one_ne_zero t).hasDerivAt
    exact h1.comp_hasDerivAt t h2
  · apply Continuous.intervalIntegrable
    have h1 : Continuous fun t => fderiv ℝ f (γ t) :=
      (hf.continuous_fderiv one_ne_zero).comp hγ.continuous
    have h2 : Continuous fun t => deriv γ t := hγ.continuous_deriv_one
    exact h1.clm_apply h2
```
:::

::: solution exr:li-fta
1. $\boldsymbol{\gamma}_0(t) = p(0) = a_0$ per ogni $t$. La sua velocità è $\mathbf{0}$, quindi il suo integrale di linea è 0.
2. Sia $R > 0$. La funzione $(\rho, t) \mapsto \mathbf{A}(p(\rho e^{it})) \cdot \frac{\partial}{\partial t} p(\rho e^{it})$ è continua su $[0, R] \times [0, 2\pi]$. Qui $\mathbf{A}$ è definita, poiché $p$ non ha radici, e $\frac{\partial}{\partial t} p(\rho e^{it}) = p'(\rho e^{it}) \, i\rho e^{it}$ è continua. Come nella soluzione dell'@exr:li-dog-leash, la continuità uniforme mostra che $\rho \mapsto w(\boldsymbol{\gamma}_\rho, \mathbf{0})$ è continua su $[0, R]$. I suoi valori sono interi, quindi è costante su $[0, R]$, per ogni $R$, e dunque su $[0, \infty)$.
3. Sia $z = \rho e^{it}$ e $S = |a_0| + \dots + |a_{n-1}|$. Poiché $\rho > 1$, si ha $\rho^k \le \rho^{n-1}$ per $k \le n - 1$, e
$$ |p(z) - z^n| \le |a_{n-1}| \rho^{n-1} + \dots + |a_0| \le S \rho^{n-1} < \rho \cdot \rho^{n-1} = \rho^n = |z^n| . $$
Quindi $\boldsymbol{\gamma}_\rho$ e $\boldsymbol{\delta}(t) = z^n = \rho^n e^{int}$ soddisfano la condizione dell'@exr:li-dog-leash. La curva $\boldsymbol{\delta}(t) = (\rho^n \cos nt, \rho^n \sin nt)$ percorre $n$ volte in senso antiorario la circonferenza di raggio $\rho^n$: l'integrando $\mathbf{A}(\boldsymbol{\delta}) \cdot \boldsymbol{\delta}'$ è $n$, e $w(\boldsymbol{\delta}, \mathbf{0}) = n$. Quindi $w(\boldsymbol{\gamma}_\rho, \mathbf{0}) = n$.
4. Dai punti 1 e 2 il numero di avvolgimento è 0 per ogni $\rho$, e dal punto 3 è $n \ge 1$ per $\rho$ grandi. Questa contraddizione mostra che $p$ ha una radice.
:::

::: hint exr:li-flow-no-cycle
Nel punto 2, usa il @thm:gradient-theorem per la curva chiusa, e il fatto che una funzione continua non negativa con integrale 0 è identicamente nulla.
:::

::: hint exr:li-winding-constant
Nel punto 2, calcola la distanza da $\mathbf{p}$ ai punti di $K$ e usa la limitazione $ML$ della @prop:li-rules. Nel punto 3, una funzione continua a valori interi su un intervallo è costante.
:::

::: hint exr:li-dog-leash
Muovi il cane verso l'uomo lungo il guinzaglio: guarda le curve $\boldsymbol{\delta} + s(\boldsymbol{\gamma} - \boldsymbol{\delta})$ per $0 \le s \le 1$. Nessuna di esse passa per l'albero e i loro numeri di avvolgimento dipendono in modo continuo da $s$.
:::

::: hint exr:li-punctured-plane
Il campo $\mathbf{F} - c\mathbf{A}$ ha potenziali sul piano privato del semiasse negativo delle $x$ e sul piano privato del semiasse positivo delle $x$. Confrontali nel semipiano superiore e in quello inferiore, e usa l'integrale lungo la circonferenza.
:::

::: hint exr:li-gradient-lean
Usa `intervalIntegral.integral_eq_sub_of_hasDerivAt`. Per la derivata, combina `HasFDerivAt` per $f$ con `HasDerivAt` per $\boldsymbol{\gamma}$. Per l'integrabilità, dimostra che l'integrando è continua, con `continuous_fderiv` e `continuous_deriv_one`.
:::

::: hint exr:li-fta
Per $\rho$ grande, confronta $p(\rho e^{it})$ con $\rho^n e^{int}$ per l'@exr:li-dog-leash. Per la continuità in $\rho$, usa la continuità uniforme dell'integrando su $[0, R] \times [0, 2\pi]$.
:::
