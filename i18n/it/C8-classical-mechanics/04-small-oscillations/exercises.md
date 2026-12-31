---
title: Esercizi
source: content/C8-classical-mechanics/04-small-oscillations/exercises.md
source_hash: "9c383ac7"
translator: agent
reviewed_by: ""
---

::: exercise exr:sosc-two-masses {level=1}
Due masse uguali $m$ sono poste tra due pareti e sono unite da tre molle uguali di rigidità $k$. Trova le pulsazioni proprie e le forme dei modi per moti lungo la retta.
:::

::: exercise exr:sosc-free-chain {level=1}
Tre masse uguali $m$ su una retta sono unite da due molle di rigidità $k$ e nient'altro le trattiene. Trova le tre radici $\lambda$ e le loro forme. Quale è un modo nullo?
:::

::: exercise exr:sosc-peak {level=1}
Per $y'' + 0.1y' + y = \cos\Omega t$ trova l'ampiezza della soluzione periodica per $\Omega = 0.9$, $1$, $1.1$ e $2$. Dov'è l'ampiezza massima e quanto vale?
:::

::: exercise exr:sosc-well {level=1}
Trova l'equilibrio di $L = \frac12v^2 - \frac12q^2 - \frac1q$ per $q > 0$. È stabile? Trova la pulsazione delle piccole oscillazioni.
:::

::: exercise exr:sosc-equilibria {level=2}
Dimostra la @prop:sosc-equilibria.
:::

::: exercise exr:sosc-double {level=2}
Parti dalle due equazioni @eq:lagm-double-equations. Linearizzale in $\theta_1 = \theta_2 = 0$ e trova $\nu^2 = 2 \mp \sqrt2$. Poi fai lo stesso in $\theta_1 = 0$, $\theta_2 = \pi$, e descrivi i moti del sistema linearizzato in quel punto.
:::

::: exercise exr:sosc-beat-period {level=2}
Nell'@ex:sosc-beats tutte e due le ampiezze nell'@eq:sosc-beats hanno il fattore lento con pulsazione $\frac12(\nu_2 - \nu_1)$. Spiega perché il periodo del battimento è $2\pi/(\nu_2 - \nu_1)$ e non il doppio di questo tempo. Dimostra che per una molla debole è vicino a $2\pi\sqrt{g/\ell}/\eta$.
:::

::: exercise exr:sosc-co2-modes {level=2}
Deriva le radici e le forme dell'@ex:sosc-co2 per qualsiasi rapporto $r > 0$. Che cosa succede ai tre modi per $r \to \infty$?
:::

::: exercise exr:sosc-stiffer {level=2}
Dimostra la @prop:sosc-stiffer. Dai un esempio con $n = 1$ in cui la parte 2 non vale senza la condizione su $U_0$.
:::

::: exercise exr:sosc-two-forms {level=2}
Dimostra che nessuna base di $\mathbb{R}^2$ diagonalizza contemporaneamente $\frac12(x^2 - y^2)$ e $xy$.
:::

::: exercise exr:sosc-normal-modes {level=3}
Dimostra il @thm:sosc-normal-modes con la matrice $A$ dell'@eq:sosc-reduced.
:::

::: exercise exr:sosc-lagrange-dirichlet {level=3}
Dimostra il @thm:sosc-lagrange-dirichlet. Indica dove usi che il minimo è stretto e perché un intorno è sufficiente.
:::

::: exercise exr:sosc-chain {level=3}
Dimostra la @prop:sosc-chain. Dimostra inoltre che le $n$ forme sono ortogonali.
:::

::: exercise exr:sosc-interlace {level=3}
Dimostra la @prop:sosc-interlace. Poi dimostra che $\lambda_k < \lambda_k' < \lambda_{k+1}$ per ogni $k$ quando i $\lambda_k$ sono tutti diversi e nessuna forma $s_k$ appartiene a $H$.
:::

::: exercise exr:sosc-rayleigh1877 {level=4 source=rayleigh1877}
In *The Theory of Sound* Rayleigh trova la pulsazione fondamentale di una corda a partire da un'ipotesi sulla sua forma. Una corda di lunghezza $l$, densità $\rho$ e tensione $F$ ha le energie $\frac12\rho\int y_t^2\,dx$ e $\frac12F\int y_x^2\,dx$. I suoi estremi $x = \pm l/2$ sono fissi. Prendi la forma $y = 1 - \lvert 2x/l\rvert^n$ con $n \ge 1$.

1. Dimostra che il rapporto tra le energie dà $\nu^2 = \frac{2(n + 1)(2n + 1)}{2n - 1}\,\frac{F}{\rho l^2}$.
2. Trova il miglior $n$ e il valore del fattore corrispondente. Confronta con i fattori per $n = 1$ e $n = 2$, e con il fattore esatto $\pi^2$.
3. Dimostra che ogni forma con $y(\pm l/2) = 0$ dà un fattore almeno $\pi^2$. Poni $y = \cos(\pi x/l)\,w$.
:::

::: exercise exr:sosc-kapitza1951 {level=4 source=kapitza1951}
Kapitza dimostrò sperimentalmente il pendolo capovolto stabile con un'asta lunga da $15$ a $30$ cm, azionato dal motore di una macchina da cucire. Il motore faceva da $2000$ a $7000$ giri al minuto e l'ampiezza era di pochi millimetri. Spiegò il fenomeno scomponendo l'angolo in una parte lenta e una veloce. Segui il suo ragionamento per $q'' = -\frac1\ell(g - d\,\Omega^2\cos\Omega t)\sin q$.

1. Poni $q = \bar{q} + \xi$ con $\xi$ piccola e veloce. Mantieni solo i termini veloci dominanti, $\xi'' = \frac{d\,\Omega^2}{\ell}\cos\Omega t\sin\bar{q}$ con $\bar{q}$ fisso, e trova $\xi$.
2. Sviluppa $\sin q$ al primo ordine in $\xi$ e prendi la media su un periodo. Dimostra che $\bar{q}'' = -\frac{g}{\ell}\sin\bar{q} - \frac{d^2\Omega^2}{2\ell^2}\sin\bar{q}\cos\bar{q}$.
3. Scrivi questa equazione come $\bar{q}'' = -V'(\bar{q})$. Trova tutti gli equilibri e la loro stabilità. Quando la posizione verticale è stabile e di quanto può inclinarsi l'asta prima di cadere?
4. Quali passaggi non sono dimostrati?
:::

::: exercise exr:sosc-compute {level=2 compute=true}
Usa `Inverted` per calcolare la traccia del pendolo capovolto con $d/\ell = 0.1$ e $g/\ell = 1$ per $\Omega = 10, 10.5, \dots, 20$. Qual è la prima di queste pulsazioni con $\lvert\operatorname{tr}M\rvert < 2$? Confronta i valori con $2 - 4\pi^2(\frac12\alpha^2 - 1/\Omega^2)$.
:::

::: exercise exr:sosc-lean {level=2 lean=true}
Dimostra in Lean che una matrice definita positiva ha autovalori positivi, e che tutti i $\lambda$ con $U_0x = \lambda T_0x$, $x \ne 0$, sono positivi quando $T_0$ e $U_0$ sono definite positive. Fatti utili sono `Matrix.PosDef.eigenvalues_pos` e `Matrix.PosDef.dotProduct_mulVec_pos`.

```lean
import Mathlib.Analysis.Matrix.PosDef

open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (A : Matrix n n ℝ) (hA : A.PosDef) (i : n) :
    0 < hA.isHermitian.eigenvalues i := by
  sorry

example {n : Type*} [Fintype n] (T U : Matrix n n ℝ) (hT : T.PosDef) (hU : U.PosDef)
    (x : n → ℝ) (hx : x ≠ 0) (c : ℝ) (h : U *ᵥ x = c • (T *ᵥ x)) : 0 < c := by
  sorry
```
:::
