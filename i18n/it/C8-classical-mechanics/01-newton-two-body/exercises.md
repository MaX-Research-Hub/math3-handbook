---
title: Esercizi
source: content/C8-classical-mechanics/01-newton-two-body/exercises.md
source_hash: "f3e7b982"
translator: agent
reviewed_by: ""
---

::: exercise exr:nwtn-center-of-mass {level=1}
Tre punti di masse $1$, $2$ e $3$ partono rispettivamente da $(0, 0, 0)$, $(3, 0, 0)$ e $(0, 2, 0)$ con velocità $(1, 0, 0)$, $(0, 1, 0)$ e $(0, 0, 1)$. Formano un sistema chiuso, con forze a coppie opposte. Trova il loro centro di massa a ogni istante $t$.
:::

::: exercise exr:nwtn-escape-speed {level=1}
Sia $m = k = 1$. Trova la velocità di fuga a $r = 4$. Un punto parte da $r = 4$ con velocità $1$ in una direzione che non passa per il centro. Trova la sua velocità lontano dal centro.
:::

::: exercise exr:nwtn-circular-energy {level=1}
Dimostra che un'orbita circolare di raggio $r_0$ nel problema di Keplero ha $E = U/2 = -k/(2r_0)$, e che la sua energia cinetica è $-E$.
:::

::: exercise exr:nwtn-equal-masses {level=1}
Due punti di massa $m$ si attraggono con $U = -Gm^2/r$. Si muovono su un'unica circonferenza di raggio $R$ attorno al loro centro di massa. Dimostra che il periodo è $4\pi\sqrt{R^3/(Gm)}$.
:::

::: exercise exr:nwtn-central-planar {level=2}
Dimostra la parte 3 della @prop:nwtn-central-planar: se $\mathbf{M} = \mathbf{0}$, il moto sta su una retta passante per $\mathbf{0}$.
:::

::: exercise exr:nwtn-third-law {level=2}
Dimostra $T = 2\pi\sqrt{ma^3/k}$ nella @prop:nwtn-third-law a partire dal @cor:nwtn-areal e dall'area $\pi ab$ dell'ellisse.
:::

::: exercise exr:nwtn-hyperbola {level=2}
Nella @fig:nwtn-conics, la condizione iniziale con $v = 1.6$ dà un'iperbole. Trova $E$, $e$, la velocità $v_\infty$ lontano dal centro e il parametro d'urto $M/v_\infty$. Dimostra che la velocità ruota dell'angolo $\chi$ con $\sin(\chi/2) = 1/e$, e calcola $\chi$.
:::

::: exercise exr:nwtn-virial {level=2}
Per un'orbita di Keplero limitata con $M > 0$, sia $\langle f \rangle$ la media di $f$ su un periodo. Deriva $m\,\mathbf{x} \cdot \mathbf{x}'$ per mostrare che $2\langle \frac12 m\lvert\mathbf{x}'\rvert^2 \rangle = -\langle U \rangle$. Trova tutte e due le medie per l'orbita di esempio.
:::

::: exercise exr:nwtn-galilean-dimension {level=2}
Scrivi $g(s, \mathbf{u}, \mathbf{b}, R)$ per l'applicazione @eq:nwtn-galilean. Trova i parametri di $g(s, \mathbf{u}, \mathbf{b}, R) \circ g(s', \mathbf{u}', \mathbf{b}', R')$ e di $g(s, \mathbf{u}, \mathbf{b}, R)^{-1}$. Con (G4, @prop:sie-orthogonal-group), dimostra che il gruppo galileiano è una varietà di dimensione 10 sulla quale il prodotto e l'inverso sono lisci.
:::

::: exercise exr:nwtn-quartic {level=2}
Una massa unitaria si muove in $U(x) = x^4/4$ con $E = 1/4$. Dimostra che il suo periodo è $4K(1/\sqrt2)$, il periodo del pendolo di ampiezza $\pi/2$ nella @prop:nwtn-pendulum-period. Sostituisci $x = \cos\varphi$.
:::

::: exercise exr:nwtn-runge-lenz {level=3}
Dimostra la parte 1 del @thm:nwtn-runge-lenz. Usa la regola $\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = \mathbf{b}(\mathbf{a} \cdot \mathbf{c}) - \mathbf{c}(\mathbf{a} \cdot \mathbf{b})$ di (A1, @exr:double-cross).
:::

::: exercise exr:nwtn-pendulum-elliptic {level=3}
Sia $T(A) = 4K(\sin(A/2))$ come nella @prop:nwtn-pendulum-period. Dimostra che $T$ è crescente su $(0, \pi)$, che $T(A) > 2\pi$, che $T(A) \to \infty$ per $A \to \pi$, e che $T(A) = 2\pi(1 + A^2/16) + O(A^4)$.
:::

::: exercise exr:nwtn-rosette {level=3}
Sia $U = -k/r + c/r^2$ con $k > 0$, e $M^2 + 2mc > 0$. Dimostra che $u = 1/r$ risolve $\ddot u + \gamma^2 u = mk/M^2$ con $\gamma^2 = 1 + 2mc/M^2$. Dimostra che su un'orbita limitata che non è una circonferenza, il punto più vicino ruota di $2\pi/\gamma - 2\pi$ a ogni giro. Per il campo della @fig:nwtn-rosette, trova $\gamma^2$, $r_{\max}$ e quest'angolo.
:::

::: exercise exr:nwtn-kepler-contraction {level=3}
Sia $0 \le e < 1$ e $\varphi(u) = \ell + e\sin u$. Dimostra che $\lvert \varphi(u) - \varphi(v) \rvert \le e\lvert u - v \rvert$, e che $u_{j+1} = \varphi(u_j)$ converge alla soluzione $u^*$ dell'equazione di Keplero da ogni $u_0$. Per $u_0 = \ell$ dimostra che $\lvert u_j - u^* \rvert \le e^{j+1}$. Quanti passi richiede questa stima per arrivare a $10^{-12}$ quando $e = 0.44$?
:::

::: exercise exr:nwtn-bertrand {level=4 source=bertrand1873}
Dimostra il @thm:nwtn-bertrand seguendo i suggerimenti di [@arnold1989, §8]. Sia $m = 1$ e $W(x) = x^2/2 + U(M/x)$.

1. Dimostra che l'angolo da un punto più vicino al successivo è $\Phi = 2\int_{x_1}^{x_2} dx/\sqrt{2(E - W(x))}$, dove $W(x_1) = W(x_2) = E$.
2. Dimostra che per orbite vicine alla circonferenza di raggio $r$ tende a $\Phi_c = 2\pi\sqrt{U'/(3U' + rU'')}$.
3. Quando tutte le orbite limitate con $M > 0$ sono chiuse, assumi come dato che non tutte sono circonferenze e che $\Phi$ è lo stesso per tutte. Dimostra che $U = ar^\alpha$ con $\alpha > -2$, $\alpha \ne 0$, oppure $U = b\log r$, e $\Phi_c = 2\pi/\sqrt{\alpha + 2}$.
4. Dimostra che $\Phi \to \pi$ per $E \to \infty$ per $\alpha > 0$, e $\Phi \to 2\pi/(2 + \alpha)$ per $E \to 0$ per $\alpha < 0$. Concludi.
:::

::: exercise exr:nwtn-newton-areas {level=4 source=newton1687}
Newton dimostrò la legge delle aree con un poligono [@newton1687, Libro I, Prop. 1]. Un corpo si muove uniformemente per il tempo $h$, riceve un momento verso il centro $\mathbf{0}$, si muove di nuovo uniformemente, e così via: $\mathbf{x}_{j+1} = \mathbf{x}_j + h\mathbf{v}_j$ e $\mathbf{v}_j = \mathbf{v}_{j-1} + c_j\mathbf{x}_j$ con numeri $c_j$.

1. Dimostra che $\mathbf{x}_j \times \mathbf{v}_j$ è lo stesso per ogni $j$, quindi i triangoli $\mathbf{0}\mathbf{x}_j\mathbf{x}_{j+1}$ hanno aree uguali.
2. Riscrivi il ragionamento di Newton con rette parallele e triangoli di uguale base e altezza.
3. Dimostra il viceversa nel caso liscio, Libro I, Prop. 2: se $\mathbf{M}$ è costante e $\mathbf{x} \ne \mathbf{0}$, la forza è parallela a $\mathbf{x}$.
:::

::: exercise exr:nwtn-compute {level=2 compute=true}
Con `OrbitElements` e `Step` del pacchetto `kepler`, integra l'orbita di esempio per dieci periodi con $h = T/1000$ e $h = T/4000$. Verifica $T = 14.993321$, e trova la variazione massima di $\mathbf{A}$ e di $E$ e la distanza dal punto di partenza dopo dieci periodi. Come dipendono da $h$?
:::

::: exercise exr:nwtn-lean-torque {level=2 lean=true}
In Mathlib, `crossProduct x y` è il prodotto vettoriale di `x y : Fin 3 → ℝ`, bilineare in `x` e `y`, e `cross_self` afferma `crossProduct x x = 0`. Dimostra il passo $\mathbf{x} \times (c\mathbf{x}) = \mathbf{0}$ della @prop:nwtn-central-planar.

```lean
example (x : Fin 3 → ℝ) (c : ℝ) : crossProduct x (c • x) = 0 := by
  sorry
```
:::
