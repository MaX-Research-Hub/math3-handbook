---
title: Flussi
source: content/G4-manifolds/05-vector-fields-flows/03-vff-flows.md
source_hash: "ccd7b5f4"
translator: agent
reviewed_by: ""
---

Ogni punto $p$ ha la sua curva integrale massimale $\gamma_p$. Ora varia anche il punto di partenza. Seguire tutte le curve per lo stesso tempo $t$ muove insieme tutti i punti di $M$, come la rotazione del globo terrestre muove tutti i suoi punti.

::: definition def:vff-flow (Flusso) {lean="none: Mathlib has integral curves, but not the maximal flow of a vector field"}
Sia $X$ un campo vettoriale liscio su $M$, con curve integrali massimali $\gamma_p \colon J_p \to M$. Il **dominio del flusso** di $X$ è l'insieme
$$ \mathcal{D} = \{ (t, p) \in \mathbb{R} \times M : t \in J_p \} , $$
e il **flusso massimale** di $X$ è l'applicazione $\theta \colon \mathcal{D} \to M$, $\theta(t, p) = \gamma_p(t)$. Lo chiamiamo il **flusso di un campo vettoriale**, e scriviamo $\theta_t(p) = \theta(t, p)$. Per ogni $t$, l'applicazione $\theta_t$ è definita sull'insieme $M_t = \{ p \in M : (t, p) \in \mathcal{D} \}$.
:::

La curva $t \mapsto \theta_t(p)$ è $\gamma_p$, e $\theta_0 = \mathrm{id}_M$. Due esempi mostrano la forma di $\mathcal{D}$ nella @fig:vff-flow-domain. Per il campo $\partial/\partial x$ sull'intervallo $M = (0, 1)$, la curva per $x$ è $t \mapsto x + t$ fintanto che resta in $(0, 1)$. Quindi $J_x = (-x, 1 - x)$, e $\mathcal{D}$ è la striscia obliqua $-x < t < 1 - x$. Per $x^2 \, \partial/\partial x$ su $\mathbb{R}$, l'@eq:vff-escape dà $\theta_t(x) = x/(1 - tx)$ sulla regione $tx < 1$.

::: figure fig:vff-flow-domain {fig=g4-vff-flow-domain width=1.0}
Due domini del flusso $\mathcal{D}$ nel piano $(t, x)$. (a) Il campo $\partial/\partial x$ su $(0, 1)$: la striscia $-x < t < 1 - x$. (b) Il campo $x^2 \, \partial/\partial x$ su $\mathbb{R}$: la regione $tx < 1$ tra i due rami dell'iperbole $tx = 1$. In ogni riquadro il segmento orizzontale è il dominio $J_x$ di una curva integrale massimale.
:::

In tutti e due gli esempi $\mathcal{D}$ è aperto e contiene la retta $t = 0$. Il flusso obbedisce a una legge di gruppo, nella misura in cui è definito.

::: lemma lem:vff-group-law (La legge di gruppo) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
Sia $p \in M$ e $s \in J_p$, e sia $q = \theta_s(p)$. Allora $J_q = J_p - s = \{ t - s : t \in J_p \}$, e $\theta_t(q) = \theta_{s + t}(p)$ per $t \in J_q$.
:::

::: proof
La curva $\gamma(t) = \gamma_p(s + t)$, per $t \in J_p - s$, parte da $q$, e la sua velocità è $\gamma_p'(s + t) = X_{\gamma(t)}$. Quindi è una curva integrale che parte da $q$. Per il @thm:vff-integral-curves, $J_p - s \subseteq J_q$ e $\gamma = \gamma_q$ su $J_p - s$. Allo stesso modo la curva $t \mapsto \gamma_q(t - s)$ è una curva integrale che parte da $p$, poiché $\gamma_q(-s) = p$ per la prima parte. Quindi $J_q + s \subseteq J_p$, e i due intervalli coincidono.
:::

## Dipendenza liscia dai valori iniziali

Il flusso è liscio sia in $p$ sia in $t$. Ciò richiede la dipendenza liscia delle soluzioni dai valori iniziali. N3 dimostra la dipendenza continua (@thm:cmap-dependence). La dipendenza liscia è un teorema di N4 (@cor:dep-ck), che enunciamo qui senza dimostrazione; la dimostra anche [@lee2013, Appendice D].

::: lemma lem:vff-smooth-dependence (Dipendenza liscia dai valori iniziali) {lean="none: the proof is long and is left to a later pass"}
Sia $F \colon W \to \mathbb{R}^n$ liscia su un insieme aperto $W \subseteq \mathbb{R}^n$, e sia $\mathbf{x}_0 \in W$. Esistono un $\varepsilon > 0$, un insieme aperto $V \ni \mathbf{x}_0$ in $W$ e un'applicazione liscia $\Phi \colon (-\varepsilon, \varepsilon) \times V \to W$ tali che per ogni $\mathbf{x} \in V$ la curva $t \mapsto \Phi(t, \mathbf{x})$ risolva $\mathbf{y}' = F(\mathbf{y})$, $\mathbf{y}(0) = \mathbf{x}$.
:::

La continuità di $\Phi$ segue già dal @thm:cmap-dependence, applicato con lo stesso campo in tutti e due i problemi: due soluzioni del problema troncato del @lem:vff-cutoff con punti iniziali $\mathbf{x}$ e $\mathbf{z}$ soddisfano $|\Phi(t, \mathbf{x}) - \Phi(t, \mathbf{z})| \le |\mathbf{x} - \mathbf{z}| \, e^{L|t|}$. La derivata $D_{\mathbf{x}} \Phi$ risolve l'equazione linearizzata $\mathbf{Y}' = DF(\Phi) \, \mathbf{Y}$, e la dimostrazione in N4 mostra che i rapporti incrementali convergono ad essa.

## Il teorema fondamentale sui flussi

::: theorem thm:vff-fundamental-flows (Il teorema fondamentale sui flussi) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
Sia $X$ un campo vettoriale liscio su $M$, con dominio del flusso $\mathcal{D}$ e flusso massimale $\theta$.

1. $\mathcal{D}$ è aperto in $\mathbb{R} \times M$ e contiene $\{0\} \times M$, e $\theta \colon \mathcal{D} \to M$ è liscia.
2. Per ogni $t$, l'insieme $M_t$ è aperto, e $\theta_t$ è un diffeomorfismo di $M_t$ su $M_{-t}$ con inversa $\theta_{-t}$.
3. Se $p \in M_s$ e $\theta_s(p) \in M_t$, allora $p \in M_{s + t}$ e $\theta_t(\theta_s(p)) = \theta_{s + t}(p)$.
4. Per $p \in M_t$, $d(\theta_t)_p(X_p) = X_{\theta_t(p)}$.
:::

::: proof
La parte 3 è il @lem:vff-group-law. Dimostriamo prima la parte 1.

*Un flusso locale.* Sia $q \in M$. Applica il @lem:vff-smooth-dependence in una carta $(U, \varphi)$ in $q$ alle componenti $\hat{X}$. Il lemma dà un $\varepsilon > 0$, un insieme aperto $U_0 \ni q$ e un'applicazione liscia $\Phi$ su $(-\varepsilon, \varepsilon) \times \varphi(U_0)$. Per $p \in U_0$, la curva $t \mapsto \varphi^{-1}(\Phi(t, \varphi(p)))$ è una curva integrale che parte da $p$. Per il @thm:vff-integral-curves è una restrizione di $\gamma_p$. Quindi $(-\varepsilon, \varepsilon) \times U_0 \subseteq \mathcal{D}$, e $\theta$ è liscia lì.

*Tutto* $\mathcal{D}$. Sia $\mathcal{W}$ l'insieme dei punti $(t, p) \in \mathcal{D}$ che ammettono un intorno $I \times U$ in $\mathcal{D}$ su cui $\theta$ è liscia. Qui $I$ è un intervallo aperto che contiene $0$ e $t$, e $U$ è aperto. Allora $\mathcal{W}$ è aperto e $\theta$ è liscia su $\mathcal{W}$. Mostriamo che $\mathcal{W} = \mathcal{D}$. Supponi che $(t_0, p_0) \in \mathcal{D} \setminus \mathcal{W}$, diciamo con $t_0 > 0$; il caso $t_0 < 0$ è analogo. Sia $\tau$ l'estremo inferiore dei $t \ge 0$ tali che $(t, p_0) \notin \mathcal{W}$. Il flusso locale in $p_0$ dà $\tau > 0$, e $\tau \le t_0$, quindi $\tau \in J_{p_0}$. Sia $q_0 = \theta_\tau(p_0)$ e prendi $\varepsilon$ e $U_0$ per il flusso locale in $q_0$. Per la continuità di $\gamma_{p_0}$ esiste un $t_1 \in (\tau - \varepsilon, \tau)$ con $\theta_{t_1}(p_0) \in U_0$. Poiché $t_1 < \tau$, il punto $(t_1, p_0)$ appartiene a $\mathcal{W}$, con un intorno $I \times U_1$ su cui $\theta$ è liscia. Riduci $U_1$ in modo che $\theta_{t_1}(U_1) \subseteq U_0$. Per $p \in U_1$ e $|t - t_1| < \varepsilon$, la parte 3 dà
$$ \theta(t, p) = \theta\big( t - t_1, \theta(t_1, p) \big) , $$
e il secondo membro è liscio in $(t, p)$ come composizione di applicazioni lisce. Quindi $\theta$ è liscia su $(I \cup (t_1 - \varepsilon, t_1 + \varepsilon)) \times U_1$, che contiene $[0, t_1 + \varepsilon) \times \{p_0\}$. Allora $(t, p_0) \in \mathcal{W}$ per $0 \le t < t_1 + \varepsilon$, e $t_1 + \varepsilon > \tau$. Ciò contraddice la scelta di $\tau$.

Parte 2. $M_t$ è aperto, poiché $\mathcal{D}$ è aperto. Sia $p \in M_t$. Per il @lem:vff-group-law con $s = t$, il dominio della curva per $\theta_t(p)$ è $J_p - t$, che contiene $-t$. Quindi $\theta_t(p) \in M_{-t}$ e $\theta_{-t}(\theta_t(p)) = \theta_0(p) = p$. Allo stesso modo $\theta_t \circ \theta_{-t}$ è l'identità di $M_{-t}$. Tutte e due le applicazioni sono lisce per la parte 1.

Parte 4. Per $|s|$ piccolo, la parte 3 dà $\theta_t(\gamma_p(s)) = \gamma_p(s + t)$. La derivata in $s = 0$, per la regola della catena @thm:tgt-chain-rule, è $d(\theta_t)_p(\gamma_p'(0)) = \gamma_p'(t)$, che è la tesi.
:::

La dimostrazione mostra come l'informazione locale si propaghi lungo una curva: vicino a ogni punto di $\gamma_{p_0}$ il flusso è liscio per un breve intervallo di tempo, e la legge di gruppo incolla questi pezzi in tutta la curva.

::: example ex:vff-sphere-flow (Il flusso del campo di rotazione)
Per l'@ex:vff-latitude, il flusso del campo di rotazione $Z = (-y, x, 0)$ di $S^2$ è
$$ \theta_t(x, y, z) = (x\cos t - y\sin t, \ x\sin t + y\cos t, \ z) = R_t \, p , $$
dove $R_t \in SO(3)$ è la rotazione di angolo $t$ attorno all'asse $z$. Qui $\mathcal{D} = \mathbb{R} \times S^2$, e la legge di gruppo è $R_s R_t = R_{s + t}$. Il riquadro (b) della @fig:vff-sphere-rotation mostra $\theta_{\pi/3}$ su un quadratino. La parte 4 afferma che $R_t$ trasporta il campo in se stesso: $R_t Z(p) = Z(R_t p)$, come puoi verificare dalla formula.
:::

## Calcolare un flusso

La maggior parte dei flussi non ha una formula. Per disegnarli integriamo l'@eq:vff-ode numericamente. Il metodo classico di Runge-Kutta prende quattro valori del campo a ogni passo, e il suo errore su un tempo fisso è dell'ordine di $h^4$ rispetto al passo $h$.

::: algorithm alg:vff-flow (Un flusso con il metodo di Runge-Kutta)
In ingresso: un campo liscio $X$ su un insieme aperto di $\mathbb{R}^n$, o su una varietà in $\mathbb{R}^n$ data da un campo di $\mathbb{R}^n$; un punto $\mathbf{x}$; un tempo $t$; il numero di passi $m$.

1. Poni $h = t/m$ e $\mathbf{y} = \mathbf{x}$.
2. Ripeti $m$ volte: calcola $\mathbf{k}_1 = X(\mathbf{y})$, $\mathbf{k}_2 = X(\mathbf{y} + \frac{h}{2}\mathbf{k}_1)$, $\mathbf{k}_3 = X(\mathbf{y} + \frac{h}{2}\mathbf{k}_2)$ e $\mathbf{k}_4 = X(\mathbf{y} + h\mathbf{k}_3)$, e sostituisci $\mathbf{y}$ con $\mathbf{y} + \frac{h}{6}(\mathbf{k}_1 + 2\mathbf{k}_2 + 2\mathbf{k}_3 + \mathbf{k}_4)$.

In uscita: un'approssimazione di $\theta_t(\mathbf{x})$, con un errore dell'ordine di $h^4$.
:::

```go file=examples/G4/flow/flow.go region=flow
// Field is a vector field on an open set of R^n, or on a manifold in R^n: it gives the vector X(x) at the point x.
type Field func(x []float64) []float64

// axpy returns x + a*v.
func axpy(x []float64, a float64, v []float64) []float64 {
    out := make([]float64, len(x))
    for i := range x {
        out[i] = x[i] + a*v[i]
    }
    return out
}

// Step returns one step of the classical Runge-Kutta method of order 4 for x' = X(x), from x with the step h.
func Step(X Field, x []float64, h float64) []float64 {
    k1 := X(x)
    k2 := X(axpy(x, h/2, k1))
    k3 := X(axpy(x, h/2, k2))
    k4 := X(axpy(x, h, k3))
    out := make([]float64, len(x))
    for i := range x {
        out[i] = x[i] + h*(k1[i]+2*k2[i]+2*k3[i]+k4[i])/6
    }
    return out
}

// Flow returns theta_t(x), the point at the time t on the integral curve of X that starts at x, by n steps of
// Step. A negative t runs the curve backwards.
func Flow(X Field, x []float64, t float64, n int) []float64 {
    h := t / float64(n)
    y := append([]float64(nil), x...)
    for k := 0; k < n; k++ {
        y = Step(X, y, h)
    }
    return y
}
```

Il pacchetto contiene anche i campi di questo capitolo.

```go file=examples/G4/flow/flow.go region=fields
// Rotation returns the field x -> a x x on R^3, the velocity of the rotation about the axis a. It is tangent to
// every sphere about 0. Rotation([]float64{0, 0, 1}) is (-y, x, 0).
func Rotation(a []float64) Field {
    return func(x []float64) []float64 {
        return []float64{a[1]*x[2] - a[2]*x[1], a[2]*x[0] - a[0]*x[2], a[0]*x[1] - a[1]*x[0]}
    }
}

// Hopf is the field (-x2, x1, -x4, x3) on R^4, which is tangent to S^3 and has no zero there: it is
// multiplication by i on C^2.
func Hopf(x []float64) []float64 {
    return []float64{-x[1], x[0], -x[3], x[2]}
}

// Torus returns the field d/dtheta + alpha d/dphi on the torus of revolution with the radii a > b, as a field on
// R^3: at the point with the angles (theta, phi) it is the derivative of the parametrization along (1, alpha).
func Torus(a, b, alpha float64) Field {
    return func(x []float64) []float64 {
        theta := math.Atan2(x[1], x[0])
        r := math.Hypot(x[0], x[1])
        phi := math.Atan2(x[2], r-a)
        st, ct, sp, cp := math.Sin(theta), math.Cos(theta), math.Sin(phi), math.Cos(phi)
        R := a + b*cp
        return []float64{-R*st - alpha*b*sp*ct, R*ct - alpha*b*sp*st, alpha * b * cp}
    }
}

// TorusPoint is the point of the torus of revolution with the radii a > b at the angles theta and phi.
func TorusPoint(a, b, theta, phi float64) []float64 {
    R := a + b*math.Cos(phi)
    return []float64{R * math.Cos(theta), R * math.Sin(theta), b * math.Sin(phi)}
}
```

I test verificano il metodo confrontandolo con i flussi che conosciamo. Per il campo di rotazione e $p = (0.6, 0, 0.8)$, il flusso al tempo $t = 1.3$ con $200$ passi coincide con $R_{1.3}\,p$ a $10^{-10}$, e il punto resta su $S^2$ a $10^{-12}$. Due flussi per i tempi $0.7$ e $0.6$ danno il flusso per il tempo $1.3$ a $10^{-10}$, come afferma la legge di gruppo. Sul toro con raggi $2$ e $0.75$, il flusso di $\partial/\partial u + \sqrt{2} \, \partial/\partial v$ per il tempo $2$ con $400$ passi arriva agli angoli $(u_0 + 2, v_0 + 2\sqrt{2})$ a $10^{-8}$. Su $S^3$ la curva del campo di Hopf per $(\frac12, \frac12, \frac12, \frac12)$ si chiude dopo il tempo $2\pi$, a $10^{-9}$ con $1000$ passi.

Il metodo non conosce la varietà. Un campo di $\mathbb{R}^3$ tangente a $S^2$ ha le sue curve esatte su $S^2$, ma ogni passo del metodo esce dalla sfera di una quantità minima. Su tempi lunghi questo errore cresce, e i programmi allora proiettano i punti sulla varietà o integrano in carte.

::: check chk:vff-flows
1. Trova il dominio del flusso di $\partial/\partial x$ su $M = \mathbb{R} \setminus \{0\}$.
2. Trova il flusso di $x \, \partial/\partial x + 2y \, \partial/\partial y$ su $\mathbb{R}^2$, e verifica la legge di gruppo.
3. Per $Z$ e $R_t$ dell'@ex:vff-sphere-flow, verifica $R_t Z(p) = Z(R_t p)$.
:::
