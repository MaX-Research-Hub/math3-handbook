---
title: Il vettore di Runge-Lenz
source: content/C8-classical-mechanics/01-newton-two-body/07-nwtn-runge-lenz.md
source_hash: "710d6def"
translator: agent
reviewed_by: ""
---

Nel problema di Keplero il punto dell'orbita più vicino al centro resta fisso. Un vettore che lo indica è un nuovo integrale del moto, e determina l'orbita senza integrazione [@goldsteinpoolesafko2002, Cap. 3].

## Il vettore e la sua costanza

::: definition def:nwtn-runge-lenz (Vettore di Runge-Lenz)
Per un moto del problema di Keplero con momento angolare $\mathbf{M} = m\,\mathbf{x} \times \mathbf{x}'$, il **vettore di Runge-Lenz** è
$$ \mathbf{A} = \mathbf{x}' \times \mathbf{M} - k \frac{\mathbf{x}}{\lvert \mathbf{x} \rvert} . $$
Si chiama anche vettore di Laplace-Runge-Lenz e, diviso per $k$, vettore dell'eccentricità.
:::

::: lean def:nwtn-runge-lenz
:::

::: theorem thm:nwtn-runge-lenz (Il vettore di Runge-Lenz è costante)
Lungo ogni moto del problema di Keplero:

1. il vettore $\mathbf{A}$ è costante;
2. $\mathbf{A} \cdot \mathbf{M} = 0$, quindi per $\mathbf{M} \ne \mathbf{0}$ il vettore $\mathbf{A}$ sta nel piano dell'orbita.
:::

::: proof
La parte 1 è l'@exr:nwtn-runge-lenz. Per la parte 2, $(\mathbf{x}' \times \mathbf{M}) \cdot \mathbf{M} = 0$ per la @prop:cross-orthogonal, e $\mathbf{x} \cdot \mathbf{M} = m\,\mathbf{x} \cdot (\mathbf{x} \times \mathbf{x}') = 0$ per lo stesso motivo.
:::

::: lean thm:nwtn-runge-lenz
:::

::: corollary cor:nwtn-orbit-from-a (L'orbita dal vettore di Runge-Lenz)
Sia $M > 0$, e siano $p$ ed $e$ come nell'@eq:nwtn-p-e. Allora:

1. $\mathbf{A} \cdot \mathbf{x} = M^2/m - k\lvert\mathbf{x}\rvert$ lungo il moto;
2. $\lvert \mathbf{A} \rvert = k e$;
3. se $e > 0$, allora $\mathbf{A}$ indica dal centro il punto più vicino dell'orbita, e con l'angolo $\theta$ misurato da $\mathbf{A}$ l'orbita è $r = p/(1 + e\cos\theta)$.
:::

::: proof
1. Per la @prop:triple-product, $(\mathbf{x}' \times \mathbf{M}) \cdot \mathbf{x} = \mathbf{M} \cdot (\mathbf{x} \times \mathbf{x}') = \mathbf{M} \cdot \mathbf{M}/m$. Inoltre $\mathbf{x} \cdot \mathbf{x}/\lvert\mathbf{x}\rvert = \lvert\mathbf{x}\rvert$.

2 e 3. Se $\mathbf{A} = \mathbf{0}$, la parte 1 dà la circonferenza $r = p$, e $e = 0$ per il @thm:nwtn-kepler-orbit. Se $\mathbf{A} \ne \mathbf{0}$, sia $\theta$ l'angolo da $\mathbf{A}$ a $\mathbf{x}$ nel piano dell'orbita. La parte 1 diventa $\lvert\mathbf{A}\rvert r\cos\theta = M^2/m - kr$, quindi
$$ r = \frac{p}{1 + (\lvert\mathbf{A}\rvert/k)\cos\theta} . $$
Per il @thm:nwtn-kepler-orbit vale anche $r = p/(1 + e\cos(\theta - \theta_0))$. Quindi $e\cos(\theta - \theta_0) = (\lvert\mathbf{A}\rvert/k)\cos\theta$ su un intervallo di angoli. Due polinomi trigonometrici di grado 1 che coincidono su un intervallo coincidono ovunque, quindi $e = \lvert\mathbf{A}\rvert/k$, e $\theta_0 = 0$ poiché $e > 0$. Allora $r$ è minimo a $\theta = 0$, nella direzione di $\mathbf{A}$.
:::

::: lean cor:nwtn-orbit-from-a
:::

Quindi $\lvert\mathbf{A}\rvert^2 = k^2 + 2EM^2/m$ per l'@eq:nwtn-p-e, e le sette costanti $E$, $\mathbf{M}$, $\mathbf{A}$ non sono indipendenti.

::: example ex:nwtn-orbit-from-a (L'orbita di esempio in due righe)
Per l'orbita di esempio, $\mathbf{x}_0' \times \mathbf{M} = (0, 1.2, 0) \times (0, 0, 1.2) = (1.44, 0, 0)$, quindi $\mathbf{A} = (0.44, 0, 0)$. Allora la parte 1 del @cor:nwtn-orbit-from-a diventa $0.44\,r\cos\theta = 1.44 - r$, cioè $r = 1.44/(1 + 0.44\cos\theta)$, con il punto più vicino sull'asse $x$ positivo.
:::

La @fig:nwtn-runge-lenz disegna $\mathbf{A}$ otto volte sull'orbita di esempio.

::: figure fig:nwtn-runge-lenz {fig=c8-nwtn-runge-lenz width=0.8}
Il vettore di Runge-Lenz sull'orbita di esempio, disegnato dal punto mobile in otto istanti equidistanti (in colore). È sempre $(0.44, 0)$ e indica il punto più vicino. In un punto sono disegnati in grigio i due termini $\mathbf{x}' \times \mathbf{M}$ e $-\mathbf{x}/\lvert\mathbf{x}\rvert$. Il programma verifica che $\mathbf{A}$ resti costante a meno di $10^{-8}$ lungo un'integrazione di Runge-Kutta.
:::

## Elementi orbitali da uno stato

Il pacchetto Go `kepler` scrive il campo come $-\mathrm{gm}\,\mathbf{x}/\lvert\mathbf{x}\rvert^3$ per unità di massa, quindi $k = \mathrm{gm} \cdot m$.

::: algorithm alg:nwtn-orbit-elements (Elementi orbitali da uno stato)
1. In ingresso: le costanti $\mathrm{gm} > 0$ e $m > 0$, una posizione $\mathbf{x}$ e una velocità $\mathbf{v}$ con $\mathbf{x} \times \mathbf{v} \ne \mathbf{0}$
2. poni $r = \lvert\mathbf{x}\rvert$, $k = \mathrm{gm} \cdot m$ ed $E = \frac12 m\lvert\mathbf{v}\rvert^2 - k/r$
3. poni $\mathbf{M} = m\,\mathbf{x} \times \mathbf{v}$ e $\mathbf{A} = \mathbf{v} \times \mathbf{M} - k\,\mathbf{x}/r$
4. poni $p = \lvert\mathbf{M}\rvert^2/(mk)$, $e = \lvert\mathbf{A}\rvert/k$ e $r_{\min} = p/(1 + e)$
5. se $E < 0$:
6. $\quad$ poni $a = -k/(2E)$, $T = 2\pi\sqrt{a^3/\mathrm{gm}}$ e $r_{\max} = p/(1 - e)$
7. restituisci $E$, $\mathbf{M}$, $\mathbf{A}$, $p$, $e$, $r_{\min}$, e per $E < 0$ anche $a$, $T$ e $r_{\max}$
:::

I passaggi seguono il @thm:nwtn-kepler-orbit, il @cor:nwtn-orbit-from-a e la @prop:nwtn-third-law. Il passaggio 4 usa $\lvert\mathbf{A}\rvert/k$, poiché vicino a $e = 0$ la radice quadrata nell'@eq:nwtn-p-e perde cifre. Queste righe di `OrbitElements` eseguono i passaggi da 2 a 6.

```go file=examples/C8/kepler/kepler.go region=elements
r := x.Norm()
var el Elements
el.E = m*v.Dot(v)/2 - gm*m/r
el.M = x.Cross(v).Scale(m)
el.A = v.Cross(el.M).Add(x.Scale(-gm * m / r))
el.P = el.M.Dot(el.M) / (gm * m * m)
el.Ecc = el.A.Norm() / (gm * m)
el.RMin = el.P / (1 + el.Ecc)
if el.E < 0 {
    el.Axis = -gm * m / (2 * el.E)
    el.Period = 2 * math.Pi * math.Sqrt(el.Axis*el.Axis*el.Axis/gm)
    el.RMax = el.P / (1 - el.Ecc)
}
```

Sull'orbita di esempio il programma restituisce $E = -0.28$, $e = 0.44$, $a = 1.785714$, $T = 14.993321$, $r_{\min} = 1$ e $r_{\max} = 2.571429$. Il pacchetto contiene anche il passo di Runge-Kutta dell'@alg:foe-rk4, che usa l'@exr:nwtn-compute.

## Il teorema di Bertrand

In un campo centrale generale, supponi che un'orbita limitata abbia due punti di inversione $r_{\min} < r_{\max}$ come nella @sec:nwtn-central. Allora $r$ oscilla tra questi due valori, e l'angolo cresce di un certo $\Phi$ in un'oscillazione. L'orbita si chiude solo quando $\Phi$ è un multiplo razionale di $2\pi$. Nel campo della @fig:nwtn-rosette, $\Phi = 2\pi\sqrt{72/67}$ per l'@exr:nwtn-rosette, un multiplo irrazionale di $2\pi$, quindi l'orbita non si chiude mai.

::: figure fig:nwtn-rosette {fig=c8-nwtn-rosette width=1.0}
(a) L'orbita di una massa unitaria in $U = -1/r - 0.05/r^2$ da $(1, 0)$ con velocità $(0, 1.2)$, fino al tempo $70$. Gira tra le circonferenze $r = 1$ e $r = 67/33$, e il suo punto più vicino ruota di $0.230229$ a ogni giro, come mostra l'@exr:nwtn-rosette. (b) L'orbita di Keplero dalle stesse condizioni iniziali, che si chiude dopo un periodo.
:::

Due campi chiudono ogni orbita limitata con $\mathbf{M} \ne \mathbf{0}$: il campo di Keplero e il campo elastico, $U = ar^2$, le cui orbite sono ellissi con il centro nell'origine. Bertrand dimostrò che non ce ne sono altri [@bertrand1873].

::: theorem thm:nwtn-bertrand (Teorema di Bertrand) {lean="none: the book states the theorem without a proof, and Mathlib does not have it"}
Sia $U$ una funzione liscia per $r > 0$, e supponi che il campo centrale con energia potenziale $U$ abbia orbite limitate con $\mathbf{M} \ne \mathbf{0}$. Se tutte queste sono chiuse, allora, a meno di una costante additiva, $U = ar^2$ con $a > 0$ oppure $U = -k/r$ con $k > 0$.
:::

Questo è il **teorema di Bertrand**, enunciato senza dimostrazione. L'@exr:nwtn-bertrand segue i suggerimenti di [@arnold1989, §8].

::: pitfall pit:nwtn-a-other-fields (Il vettore è proprio del potenziale 1/r)
Il vettore $\mathbf{A}$ è costante solo per il potenziale $-k/r$. Nel campo della @fig:nwtn-rosette ruota insieme al punto più vicino, di $0.230229$ a ogni giro.
:::

::: check chk:nwtn-runge-lenz
1. Calcola $\mathbf{A}$ per una massa unitaria con $k = 1$ in $(1, 0, 0)$ con velocità $(0, 1, 0)$. Qual è l'orbita?
2. Calcola $\mathbf{A}$ per la condizione iniziale $(1, 0, 0)$ e la velocità $(0, 1.6, 0)$ con $m = k = 1$, e ricava $e$.
3. Per il campo $U = r^2$ con $m = 1$, il vettore $\mathbf{x}' \times \mathbf{M} - k\mathbf{x}/\lvert\mathbf{x}\rvert$ è costante per qualche $k$?
:::
