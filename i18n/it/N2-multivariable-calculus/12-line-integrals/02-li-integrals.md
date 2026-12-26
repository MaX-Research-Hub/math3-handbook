---
title: Integrali di linea
source: content/N2-multivariable-calculus/12-line-integrals/02-li-integrals.md
source_hash: "86c52133"
translator: agent
reviewed_by: ""
---

La massa di un filo sottile la cui densità varia da punto a punto è un integrale lungo la curva rispetto alla lunghezza. Il lavoro di una forza lungo una curva è un integrale della componente della forza nella direzione del moto. Questi sono i due integrali di linea di questa sezione: il primo integra una funzione, il secondo un campo vettoriale.

## Curve lisce a tratti

Il bordo di un quadrato è una curva chiusa con quattro angoli, e in un angolo non ha velocità. Vogliamo integrare lungo curve di questo tipo, quindi ammettiamo un numero finito di angoli.

::: definition def:piecewise-smooth-curve (Curva liscia a tratti)
Una curva $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ è una **curva liscia a tratti** se è continua ed esiste una partizione $a = t_0 < t_1 < \dots < t_k = b$ tale che $\boldsymbol{\gamma}$ è di classe $C^1$ su ogni intervallo $[t_{i-1}, t_i]$, con derivate unilaterali agli estremi. Diciamo anche «di classe $C^1$ a tratti». La curva è una **curva chiusa** se $\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$.
:::

::: lean def:piecewise-smooth-curve
:::

Una curva di classe $C^1$ è liscia a tratti con $k = 1$. Un cammino poligonale, formato da segmenti uno dopo l'altro, è liscio a tratti. Il bordo del quadrato $[0, 1]^2$, percorso in senso antiorario da $(0, 0)$, è la curva chiusa che segue quattro segmenti, per esempio su $[0, 4]$ con $\boldsymbol{\gamma}(t) = (t, 0)$ per $0 \le t \le 1$, $\boldsymbol{\gamma}(t) = (1, t - 1)$ per $1 \le t \le 2$, e così via.

Due operazioni generano curve nuove a partire da curve vecchie.

- La curva inversa di $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ è $-\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$, $(-\boldsymbol{\gamma})(t) = \boldsymbol{\gamma}(a + b - t)$. Ha la stessa immagine, e viene percorsa dalla fine di $\boldsymbol{\gamma}$ all'inizio.
- Se $\boldsymbol{\gamma}_1 \colon [a, b] \to \mathbb{R}^n$ finisce dove $\boldsymbol{\gamma}_2 \colon [c, d] \to \mathbb{R}^n$ comincia, la curva concatenata $\boldsymbol{\gamma}_1 + \boldsymbol{\gamma}_2$ viene percorsa prima secondo $\boldsymbol{\gamma}_1$, poi secondo $\boldsymbol{\gamma}_2$. Su $[a, b + d - c]$ è $\boldsymbol{\gamma}_1(t)$ per $t \le b$ e $\boldsymbol{\gamma}_2(t - b + c)$ per $t \ge b$.

La curva inversa e la curva concatenata di curve lisce a tratti sono lisce a tratti.

## L'integrale di linea di una funzione

Tagliamo il filo in pezzi corti. Un pezzo da $\boldsymbol{\gamma}(t_{i-1})$ a $\boldsymbol{\gamma}(t_i)$ ha una lunghezza vicina a $\lVert \boldsymbol{\gamma}'(t_i) \rVert (t_i - t_{i-1})$ e una massa vicina a $f(\boldsymbol{\gamma}(t_i)) \lVert \boldsymbol{\gamma}'(t_i) \rVert (t_i - t_{i-1})$, dove $f$ è la densità. La somma di queste masse è una somma di Riemann dell'integrale nella definizione seguente.

::: definition def:line-integral-scalar (Integrale di linea rispetto alla lunghezza d'arco)
Sia $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ liscia a tratti con la partizione $t_0 < \dots < t_k$, e sia $f$ una funzione continua su un insieme che contiene l'immagine di $\boldsymbol{\gamma}$. L'**integrale di linea** di $f$ lungo $\boldsymbol{\gamma}$ rispetto alla lunghezza d'arco è
$$ \int_{\boldsymbol{\gamma}} f \, ds = \sum_{i=1}^{k} \int_{t_{i-1}}^{t_i} f(\boldsymbol{\gamma}(t)) \, \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$ {#eq:li-scalar}
:::

::: lean def:line-integral-scalar
:::

Ogni integrando è continuo sul proprio intervallo chiuso, quindi ogni integrale esiste. Una partizione più fine, con più punti in cui $\boldsymbol{\gamma}$ è comunque liscia, dà la stessa somma, perché l'integrale su un intervallo è la somma degli integrali sulle sue parti. Per $f = 1$ l'integrale di linea è la lunghezza di $\boldsymbol{\gamma}$, per il @thm:arc-length-integral su ogni pezzo. Il simbolo $ds = \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ è l'elemento di lunghezza d'arco.

Se $f \ge 0$, l'integrale di linea è l'area di una staccionata, che sorge sull'immagine di $\boldsymbol{\gamma}$ nel piano $(x, y)$ e sale fino al grafico di $f$ (@fig:li-fence).

::: figure fig:li-fence {fig=n2-line-integral-fence width=0.6}
L'integrale di linea di una funzione rispetto alla lunghezza d'arco come area di una staccionata. La staccionata sorge sul quarto di circonferenza $\boldsymbol{\gamma}$ di raggio 2 e sale fino all'altezza $f(x, y) = 1 + \frac{xy}{4}$. Una striscia sottile di larghezza $\Delta s$ ha area circa $f \, \Delta s$. L'area della staccionata intera è $\pi + 1$ (@ex:li-fence).
:::

::: example ex:li-fence (L'area di una staccionata)
Sia $\boldsymbol{\gamma}(t) = (2\cos t, 2\sin t)$ per $0 \le t \le \frac{\pi}{2}$, e $f(x, y) = 1 + \frac{xy}{4}$. Allora $\lVert \boldsymbol{\gamma}'(t) \rVert = \lVert (-2\sin t, 2\cos t) \rVert = 2$ e $f(\boldsymbol{\gamma}(t)) = 1 + \cos t \sin t$. Quindi
$$ \int_{\boldsymbol{\gamma}} f \, ds = \int_0^{\pi/2} (1 + \cos t \sin t) \cdot 2 \, dt = \pi + 2 \Big[ \tfrac12 \sin^2 t \Big]_0^{\pi/2} = \pi + 1 . $$
:::

::: example ex:li-semicircle-wire (Il centro di massa di un filo)
Un filo a densità costante è disteso lungo la semicirconferenza superiore, $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$ per $0 \le t \le \pi$. Il suo centro di massa ha coordinate $\bar x = \frac{1}{L} \int_{\boldsymbol{\gamma}} x \, ds$ e $\bar y = \frac{1}{L} \int_{\boldsymbol{\gamma}} y \, ds$, dove $L = \pi$ è la lunghezza. Qui $\lVert \boldsymbol{\gamma}'(t) \rVert = 1$, quindi $\int_{\boldsymbol{\gamma}} y \, ds = \int_0^\pi \sin t \, dt = 2$ e $\bar y = \frac{2}{\pi} \approx 0.64$. Per simmetria $\bar x = 0$. Il centro di massa del semidisco è più in basso, all'altezza $\frac{4}{3\pi} \approx 0.42$, poiché un semidisco ha una parte maggiore della massa vicino all'asse.
:::

## L'integrale di linea di un campo vettoriale

Una forza costante $\mathbf{F}$ che sposta una particella lungo il segmento da $\mathbf{p}$ a $\mathbf{q}$ compie il lavoro $\mathbf{F} \cdot (\mathbf{q} - \mathbf{p})$. Se la forza varia e il cammino è curvo, tagliamo la curva nei tempi $t_0 < t_1 < \dots < t_m$. Su un pezzo corto la forza è quasi costante, e lo spostamento è $\boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \approx \boldsymbol{\gamma}'(t_i)(t_i - t_{i-1})$. Quindi il lavoro è vicino a
$$ \sum_{i=1}^m \mathbf{F}(\boldsymbol{\gamma}(t_i)) \cdot \big( \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \big) \approx \sum_{i=1}^m \mathbf{F}(\boldsymbol{\gamma}(t_i)) \cdot \boldsymbol{\gamma}'(t_i) \, (t_i - t_{i-1}) , $$
una somma di Riemann dell'integrale di $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$.

::: definition def:line-integral-vector (Integrale di linea di un campo vettoriale)
Sia $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ liscia a tratti con la partizione $t_0 < \dots < t_k$, e sia $\mathbf{F}$ un campo vettoriale continuo su un insieme aperto $U$ che contiene l'immagine di $\boldsymbol{\gamma}$. L'integrale di linea di $\mathbf{F}$ lungo $\boldsymbol{\gamma}$ è
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \sum_{i=1}^{k} \int_{t_{i-1}}^{t_i} \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt . $$ {#eq:li-vector}
Se $\mathbf{F}$ è una forza, l'integrale di linea è il lavoro di $\mathbf{F}$ lungo $\boldsymbol{\gamma}$.
:::

::: lean def:line-integral-vector
:::

Scriviamo $\int_a^b \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$ per la somma quando non c'è ambiguità. Nel piano, con $\mathbf{F} = (P, Q)$ e $\boldsymbol{\gamma} = (x, y)$, l'integrando è $P x' + Q y'$, e scriviamo
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} P \, dx + Q \, dy = \int_a^b \big( P(\boldsymbol{\gamma}(t)) \, x'(t) + Q(\boldsymbol{\gamma}(t)) \, y'(t) \big) \, dt . $$ {#eq:li-plane}
I simboli $dx$ e $dy$ stanno per $x'(t) \, dt$ e $y'(t) \, dt$. Nello spazio scriviamo $\int_{\boldsymbol{\gamma}} P \, dx + Q \, dy + R \, dz$ nello stesso modo.

I due integrali di linea sono collegati. Se $\boldsymbol{\gamma}$ è regolare, il suo versore tangente è $\mathbf{T} = \boldsymbol{\gamma}' / \lVert \boldsymbol{\gamma}' \rVert$, e $\mathbf{F}(\boldsymbol{\gamma}) \cdot \boldsymbol{\gamma}' = (\mathbf{F} \cdot \mathbf{T}) \lVert \boldsymbol{\gamma}' \rVert$. Quindi
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{T} \, ds , $$ {#eq:li-tangential}
l'integrale di linea rispetto alla lunghezza d'arco della componente tangenziale di $\mathbf{F}$.

Il metodo per un integrale di linea di un campo vettoriale ha quattro passi.

1. Scriviamo la curva come $\boldsymbol{\gamma}(t)$, $a \le t \le b$, pezzo per pezzo se ha angoli.
2. Calcoliamo la velocità $\boldsymbol{\gamma}'(t)$.
3. Sostituiamo $\boldsymbol{\gamma}(t)$ in $\mathbf{F}$ e formiamo il prodotto scalare $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$.
4. Integriamo questa funzione di $t$ da $a$ a $b$, e sommiamo i pezzi.

Se il passo 4 non ha una primitiva in forma chiusa, un computer può farlo con la regola di Simpson (@def:simpson-rule). La funzione Go seguente prende il campo, la curva e la sua velocità, e applica la regola all'integrando del passo 3.

```go file=examples/N2/lineint/lineint.go region=simpson
g := func(t float64) float64 {
    F, v := f(gamma(t)), dgamma(t)
    return F.X*v.X + F.Y*v.Y
}
h := (b - a) / float64(n)
s := g(a) + g(b)
for k := 1; k < n; k++ {
    w := 2.0
    if k%2 == 1 {
        w = 4
    }
    s += w * g(a+float64(k)*h)
}
return s * h / 3
```

::: example ex:li-opening (Il lavoro nella figura di apertura)
Nella @fig:li-work-along-curve, $\mathbf{F}(x, y) = (y + 0.4, \, 0.6)$ e $\boldsymbol{\gamma}(t) = (t, \sin t)$ per $0 \le t \le 2\pi$. Allora $\boldsymbol{\gamma}'(t) = (1, \cos t)$ e $\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \sin t + 0.4 + 0.6 \cos t$. Gli integrali di $\sin t$ e $\cos t$ su un periodo completo sono 0, quindi
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} (\sin t + 0.4 + 0.6\cos t) \, dt = 0.8\pi \approx 2.51 . $$
L'integrando è negativo tra i suoi due zeri vicino a $t = 2.95$ e $t = 5.39$, la parte tratteggiata della curva.
:::

::: example ex:li-circle (Attorno alla circonferenza unitaria)
Sia $\boldsymbol{\gamma}(t) = (\cos t, \sin t)$ per $0 \le t \le 2\pi$, quindi $\boldsymbol{\gamma}'(t) = (-\sin t, \cos t)$. Per il campo di rotazione $(-y, x)$ l'integrando è $\sin^2 t + \cos^2 t = 1$, e
$$ \int_{\boldsymbol{\gamma}} -y \, dx + x \, dy = 2\pi . $$
Per il campo radiale $(x, y)$ l'integrando è $-\cos t \sin t + \sin t \cos t = 0$, e l'integrale di linea è 0. Il campo di rotazione spinge lungo la circonferenza in ogni istante, mentre il campo radiale le è ortogonale.
:::

::: example ex:li-two-paths (Due cammini con gli stessi estremi)
Sia $\mathbf{F}(x, y) = (y^2, x)$. Lungo il segmento $\boldsymbol{\gamma}_1(t) = (t, t)$ da $(0, 0)$ a $(1, 1)$,
$$ \int_{\boldsymbol{\gamma}_1} y^2 \, dx + x \, dy = \int_0^1 (t^2 + t) \, dt = \frac13 + \frac12 = \frac56 . $$
Lungo la parabola $\boldsymbol{\gamma}_2(t) = (t, t^2)$ tra gli stessi punti, $dx = dt$ e $dy = 2t \, dt$, quindi
$$ \int_{\boldsymbol{\gamma}_2} y^2 \, dx + x \, dy = \int_0^1 (t^4 + 2t^2) \, dt = \frac15 + \frac23 = \frac{13}{15} . $$
I due valori sono diversi. In generale un integrale di linea dipende dal cammino, non solo dai suoi estremi. La @sec:li-conservative trova i campi per cui dipende solo dagli estremi.
:::

::: proposition prop:li-rules (Regole dell'integrale di linea)
Siano $\mathbf{F}$ e $\mathbf{G}$ campi vettoriali continui su un insieme aperto $U$, sia $c \in \mathbb{R}$, e siano $\boldsymbol{\gamma}$, $\boldsymbol{\gamma}_1$ e $\boldsymbol{\gamma}_2$ curve lisce a tratti in $U$.

1. $\int_{\boldsymbol{\gamma}} (\mathbf{F} + c\mathbf{G}) \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} + c \int_{\boldsymbol{\gamma}} \mathbf{G} \cdot d\mathbf{r}$.
2. Se $\boldsymbol{\gamma}_1$ finisce dove $\boldsymbol{\gamma}_2$ comincia, allora $\int_{\boldsymbol{\gamma}_1 + \boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} + \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$.
3. Se $\lVert \mathbf{F} \rVert \le M$ sull'immagine di $\boldsymbol{\gamma}$ e $L$ è la lunghezza di $\boldsymbol{\gamma}$, allora $\big| \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} \big| \le M L$.
:::

::: proof
Il punto 1 è la linearità dell'integrale su ogni pezzo. Per il punto 2, la curva concatenata su $[a, b + d - c]$ è $\boldsymbol{\gamma}_1$ su $[a, b]$ e $t \mapsto \boldsymbol{\gamma}_2(t - b + c)$ su $[b, b + d - c]$. L'integrale sul secondo intervallo è l'integrale di $\boldsymbol{\gamma}_2$ su $[c, d]$ dopo la traslazione $u = t - b + c$, che ha $du = dt$. Per il punto 3, la disuguaglianza di Cauchy-Schwarz dà $|\mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)| \le M \lVert \boldsymbol{\gamma}'(t) \rVert$. Integriamo su ogni pezzo e sommiamo. La somma degli integrali di $\lVert \boldsymbol{\gamma}' \rVert$ è $L$ per il @thm:arc-length-integral.
:::

::: lean prop:li-rules
:::

## Curve date da punti

Un tracciato GPS o il risultato di un programma di disegno fornisce una curva come elenco di punti $\mathbf{p}_0, \mathbf{p}_1, \dots, \mathbf{p}_m$, senza formula. Allora sostituiamo la curva con il cammino poligonale che passa per i punti e usiamo il campo nel punto medio di ogni corda:
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} \approx \sum_{k=0}^{m-1} \mathbf{F}\Big( \frac{\mathbf{p}_k + \mathbf{p}_{k+1}}{2} \Big) \cdot (\mathbf{p}_{k+1} - \mathbf{p}_k) . $$ {#eq:li-polyline}
Questa è la regola del punto medio su ogni corda. In Go:

```go file=examples/N2/lineint/lineint.go region=polyline
s := 0.0
for k := 0; k+1 < len(p); k++ {
    d := Vec{p[k+1].X - p[k].X, p[k+1].Y - p[k].Y}
    m := Vec{(p[k].X + p[k+1].X) / 2, (p[k].Y + p[k+1].Y) / 2}
    F := f(m)
    s += F.X*d.X + F.Y*d.Y
}
return s
```

Per il campo di rotazione e $m$ punti equidistanti sulla circonferenza unitaria, la regola dà esattamente $m \sin(2\pi/m)$, perché ogni corda è ortogonale al raggio che passa per il suo punto medio. Per $m = 10, 100, 1000$ gli errori sono circa $-0.41$, $-0.0041$ e $-0.000041$. Dieci volte più punti danno un errore cento volte più piccolo, come per la regola del punto medio in una variabile. L'@exr:li-compute usa la stessa funzione per i numeri di avvolgimento.

::: pitfall pit:li-ds-or-dr
I due integrali di linea hanno elementi diversi. In $\int_{\boldsymbol{\gamma}} f \, ds$ l'elemento è $ds = \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$, con una norma e senza direzione. In $\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ l'elemento è il vettore $d\mathbf{r} = \boldsymbol{\gamma}'(t) \, dt$, senza norma. Un errore comune è inserire $\lVert \boldsymbol{\gamma}' \rVert$ nel secondo integrale, oppure ometterla dal primo.
:::

::: check chk:li-integrals
1. Calcola $\int_{\boldsymbol{\gamma}} x \, ds$ lungo il segmento da $(0, 0)$ a $(3, 4)$.
2. Calcola $\int_{\boldsymbol{\gamma}} y \, dx - x \, dy$ attorno alla circonferenza unitaria, percorsa in senso antiorario una volta.
3. Calcola il lavoro di $\mathbf{F}(x, y, z) = (x, y, z)$ lungo l'elica $(\cos t, \sin t, t)$ per $0 \le t \le 2\pi$.
:::
