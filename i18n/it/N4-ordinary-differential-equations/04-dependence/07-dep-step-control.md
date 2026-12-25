---
title: Scegliere il passo
source: content/N4-ordinary-differential-equations/04-dependence/07-dep-step-control.md
source_hash: "7519ab81"
translator: agent
reviewed_by: ""
---

Il @thm:dep-global-error dice come l'errore decresce con il passo, ma in pratica le sue costanti $C$ e $\Lambda$ non sono note e la maggiorazione è spesso troppo grande. Un programma ha bisogno di un altro modo per scegliere il passo. Stima l'errore locale di ogni passo dai valori calcolati e rende il passo piccolo dove la soluzione varia rapidamente e lungo dove varia lentamente. Questa sezione costruisce un risolutore di questo tipo a partire da una coppia di metodi di Runge-Kutta.

## Due passi contro uno

La prima idea confronta due calcoli dello stesso passo. Supponiamo che un metodo di ordine $p$ abbia l'errore locale $\boldsymbol{\tau} \approx \mathbf{C} h^{p+1}$, dove $\mathbf{C}$ dipende dal punto ma varia poco nell'arco di un passo. Un passo di ampiezza $2h$ a partire da $\mathbf{y}_k$ fornisce un valore $\mathbf{u}$ con errore approssimativamente $\mathbf{C} (2h)^{p+1}$. Due passi di ampiezza $h$ forniscono un valore $\mathbf{w}$ con errore approssimativamente $2\mathbf{C} h^{p+1}$, somma di due errori locali. La differenza è
$$ \mathbf{u} - \mathbf{w} \approx \mathbf{C} h^{p+1} \big( 2^{p+1} - 2 \big) , \qquad \text{quindi} \qquad \text{error of } \mathbf{w} \approx \frac{\mathbf{u} - \mathbf{w}}{2^p - 1} . $$
I due calcoli forniscono una stima dell'errore al costo di un passo aggiuntivo. La stima non è una maggiorazione. Si basa sull'ipotesi che il termine $\mathbf{C} h^{p+1}$ prevalga, il che vale per $h$ piccolo e per una soluzione regolare.

## Coppie incorporate

Una stima più economica usa due metodi che condividono le pendenze. Siano le pendenze $\mathbf{s}_1, \dots, \mathbf{s}_s$ come nella @sec:dep-one-step e siano due serie di pesi $b_i$ e $\hat b_i$ che danno due metodi
$$ \mathbf{z} = \mathbf{y}_k + h \sum_i b_i \mathbf{s}_i \quad (\text{ordine } p + 1) , \qquad \hat{\mathbf{z}} = \mathbf{y}_k + h \sum_i \hat b_i \mathbf{s}_i \quad (\text{ordine } p) . $$
L'errore locale di $\hat{\mathbf{z}}$ è dell'ordine di $h^{p+1}$ e quello di $\mathbf{z}$ dell'ordine di $h^{p+2}$. Quindi $\mathbf{z} - \hat{\mathbf{z}}$ stima l'errore locale di $\hat{\mathbf{z}}$, e la stima non costa alcuna valutazione aggiuntiva di $\mathbf{f}$. Una coppia di metodi di questo tipo si chiama coppia incorporata.

Dormand e Prince hanno trovato una coppia di ordini $5$ e $4$ con sette pendenze [@dormand1980]. La sua ultima pendenza è $\mathbf{f}$ nel nuovo punto, quindi è la prima pendenza del passo successivo, e un passo costa sei valutazioni. Il risolutore che segue usa il valore $\mathbf{z}$ di ordine $5$, benché la stima appartenga al metodo di ordine $4$. In pratica questo funziona bene e la stima risulta prudente.

## Il risolutore

Il risolutore mantiene una tolleranza $\mathrm{tol}$, per esempio $10^{-6}$, e accetta un passo quando la stima è al massimo $\mathrm{tol}$. Misuriamo la stima in una forma mista,
$$ \mathrm{est} = \max_i \frac{|z_i - \hat z_i|}{1 + |y_i|} , $$ {#eq:dep-est}
che è un errore assoluto per coordinate piccole e un errore relativo per quelle grandi. Se un passo viene accettato, il risolutore avanza. Se non lo è, riprova dallo stesso punto con un passo più piccolo. In entrambi i casi sceglie il passo successivo dalla stima. Poiché $\mathrm{est} \approx c h^5$, il passo $h (\mathrm{tol}/\mathrm{est})^{1/5}$ darebbe $\mathrm{est} = \mathrm{tol}$. Un fattore di sicurezza $0.9$ e un limite alla variazione impediscono ai passi di oscillare.

::: definition def:dep-adaptive (Passo adattativo)
Un risolutore usa un **passo adattativo** quando sceglie l'ampiezza di ogni passo da una stima dell'errore del passo stesso, così che la stima resti sotto una data tolleranza.
:::

::: algorithm alg:dep-adaptive (Un risolutore con passi adattativi)
1. ingressi: il campo $\mathbf{f}$, l'intervallo $[t_0, T]$, il valore $\mathbf{y}_0$, la tolleranza $\mathrm{tol}$ e un passo iniziale $h$
2. poni $t = t_0$ e $\mathbf{y} = \mathbf{y}_0$
3. finché $t < T$:
4. $\quad$ se $t + h \ge T$, poni $h = T - t$
5. $\quad$ calcola $\mathbf{z}$, $\hat{\mathbf{z}}$ con la coppia e $\mathrm{est}$ con l'@eq:dep-est
6. $\quad$ se $\mathrm{est} \le \mathrm{tol}$, poni $t = t + h$ e $\mathbf{y} = \mathbf{z}$, e registra $(t, \mathbf{y})$
7. $\quad$ poni $h = h \cdot \min\big(5, \max\big(0.2, \, 0.9 (\mathrm{tol}/\mathrm{est})^{1/5}\big)\big)$
8. restituisci i punti registrati
:::

Il passo della coppia è la funzione `DP54` del pacchetto `rk`, in `examples/N4/rk/adaptive.go`. Calcola le sette pendenze dai coefficienti di Dormand e Prince, le due somme pesate e la stima, e per chiarezza non riusa l'ultima pendenza. Il risolutore `Adaptive` è il ciclo dell'@alg:dep-adaptive. Conta anche i passi rifiutati e termina esattamente in $T$.

```go file=examples/N4/rk/adaptive.go region=adaptive
t, y, h := t0, append([]float64(nil), y0...), h0
ts, ys := []float64{t}, [][]float64{y}
rejected := 0
for t < t1 {
    last := t+h >= t1
    if last {
        h = t1 - t
    }
    z, est := DP54(f, t, y, h)
    if est <= tol {
        t, y = t+h, z
        if last {
            t = t1
        }
        ts, ys = append(ts, t), append(ys, y)
    } else {
        rejected++
    }
    fac := 0.9 * math.Pow(est/tol, -0.2)
    h *= math.Min(5, math.Max(0.2, fac))
}
return ts, ys, rejected
```

Il risolutore controlla gli errori locali, non l'errore globale. Chi lo usa chiede una tolleranza e spera che l'errore globale sia di grandezza analoga. Per la molla $x' = v$, $v' = -x$ su cinque giri, da $(1, 0)$ fino al tempo $10\pi$ con passo iniziale $0.1$, il programma dà questi numeri.

| tolleranza | passi | rifiutati | errore in $10\pi$ |
| --- | --- | --- | --- |
| $10^{-3}$ | 33 | 0 | $1.2 \cdot 10^{-2}$ |
| $10^{-4}$ | 52 | 9 | $9.7 \cdot 10^{-4}$ |
| $10^{-6}$ | 124 | 0 | $1.0 \cdot 10^{-5}$ |
| $10^{-8}$ | 309 | 0 | $1.0 \cdot 10^{-7}$ |
| $10^{-10}$ | 775 | 1 | $1.0 \cdot 10^{-9}$ |

L'errore globale è circa $10$ volte la tolleranza in ogni riga, quindi qui la tolleranza lo controlla bene. Il numero di passi cresce come $\mathrm{tol}^{-1/5}$: da $10^{-6}$ a $10^{-8}$ cresce del fattore $309/124 \approx 2.5$, e $100^{1/5} \approx 2.5$. Una soluzione che amplifica gli errori, come nella @sec:dep-sensitive, rompe il legame tra la tolleranza e l'errore globale.

## Dove vanno i passi

Sulla molla la soluzione è liscia allo stesso modo dappertutto e i passi sono quasi uguali. Il risolutore ripaga il suo costo sulle soluzioni con parti rapide e lente. La @fig:dep-adaptive mostra un corpo nel campo di un sole nell'origine, con le equazioni
$$ \mathbf{x}'' = -\frac{\mathbf{x}}{\lVert \mathbf{x} \rVert^3} $$
nel piano. Con la condizione iniziale $(-1.8, 0)$ e la velocità $(0, -\tfrac13)$ l'orbita è un'ellisse di eccentricità $0.8$ con periodo $2\pi$. Lontano dal sole il corpo si muove lentamente e vicino al sole, alla distanza $0.2$, compie una svolta rapida. Con la tolleranza $10^{-6}$ il risolutore compie $46$ passi su un periodo. I passi variano da $0.49$ lontano dal sole a $0.015$ al tempo $\pi$, vicino al sole. Tutti gli $16$ passi rifiutati avvengono nella discesa, tra i tempi $1.5$ e $3.1$, dove ogni passo deve essere più corto del precedente. Dopo un periodo l'errore è inferiore a $10^{-4}$. Passi uguali abbastanza corti per la svolta vicino al sole richiederebbero $2\pi/0.015 \approx 420$ passi.

::: figure fig:dep-adaptive {fig=n4-dep-adaptive width=0.85}
Un risolutore adattativo su un'orbita con una svolta brusca. L'orbita di $\mathbf{x}'' = -\mathbf{x}/\lVert \mathbf{x} \rVert^3$ da $(-1.8, 0)$ con velocità $(0, -\tfrac13)$, un'ellisse di eccentricità $0.8$, risolta con la tolleranza $10^{-6}$. I punti sono i punti accettati, che si addensano vicino al sole nell'origine. Le ampiezze dei passi in funzione del tempo, su scala logaritmica, calano da circa $0.5$ a $0.015$ al tempo $\pi$ e poi crescono di nuovo.
:::

## Quando i passi restano piccoli

Passi piccoli non significano sempre che la soluzione varia rapidamente. Consideriamo
$$ y' = -50 \big( y - \cos t \big) , \qquad y(0) = 0 , $$ {#eq:dep-stiff}
su $[0, 1]$. Ogni soluzione si avvicina alla curva lenta $y \approx \cos t$ nell'arco di un tempo di circa $0.1$ e poi la segue, mentre la curva varia lentamente. Con la tolleranza $10^{-6}$ il risolutore inizia con passi di circa $0.004$ per l'avvicinamento rapido e poi prende passi fino a $0.025$. Gli servono $53$ passi.

Con la tolleranza $10^{-3}$ i passi su $[0.5, 1]$ dovrebbero essere lunghi, poiché la soluzione lì è vicina a $\cos t$. Ma il risolutore lì prende passi di circa $0.057$ in media, e mai più di $0.071$. Il motivo è la parte lineare $-50y$. Per $y' = \lambda y$ un passo del metodo di ordine $5$ moltiplica $y$ per un polinomio $R(h\lambda)$. Per $h\lambda < 0$ reale, $|R(h\lambda)| \le 1$ solo finché $h\lambda \ge -3.3$. Un passo più lungo fa crescere gli errori di passo in passo, allora la stima cresce e il risolutore taglia il passo. Quindi il passo resta vicino a $3.3/50 \approx 0.066$, qualunque sia la tolleranza. Un'equazione di questo tipo, dove la stabilità e non l'accuratezza limita il passo, si dice rigida. C1 tratta queste equazioni e i metodi impliciti che le risolvono.

::: check chk:dep-step-control
1. Un passo di ampiezza $2h$ e due passi di ampiezza $h$ del metodo di Heun differiscono di $3 \cdot 10^{-6}$. Stima l'errore dei due passi.
2. Un passo del risolutore ha avuto la stima $\mathrm{est} = 32\, \mathrm{tol}$. Viene accettato? Quale passo prova poi il risolutore?
3. Perché il risolutore di questa sezione prende passi corti su $[0.5, 1]$ per l'@eq:dep-stiff?
:::
