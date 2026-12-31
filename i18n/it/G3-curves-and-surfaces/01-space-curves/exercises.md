---
title: Esercizi
source: content/G3-curves-and-surfaces/01-space-curves/exercises.md
source_hash: "5677e135"
translator: agent
reviewed_by: ""
---

::: exercise exr:scv-three-curves {level=1}
Trova la curvatura e la torsione di ogni curva con il @thm:scv-any-parameter.

1. $(3t - t^3, \, 3t^2, \, 3t + t^3)$.
2. $(e^t, \, e^{-t}, \, \sqrt{2}\,t)$.
3. $(\cosh t, \, \sinh t, \, t)$.

Quali delle tre curve sono eliche generalizzate?
:::

::: exercise exr:scv-twisted-cubic-planes {level=1}
Trova le equazioni del piano osculatore, del piano normale e del piano rettificatore della cubica sghemba $(t, t^2, t^3)$ in $t = 1$.
:::

::: exercise exr:scv-rigid-matrix {level=1}
1. Trova il moto rigido proprio che porta l'origine in $(1, 2, 3)$ e la base standard $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ nel triedro $\mathbf{T} = \mathbf{e}_2$, $\mathbf{N} = \mathbf{e}_3$, $\mathbf{B} = \mathbf{e}_1$.
2. Siano $F_1$ e $F_2$ le matrici le cui righe sono due triedri ortonormali propri, nei punti $\mathbf{p}_1$ e $\mathbf{p}_2$. Dimostra che $M(\mathbf{x}) = F_2^{\mathsf T}F_1(\mathbf{x} - \mathbf{p}_1) + \mathbf{p}_2$ è l'unico moto rigido che porta il primo punto e il primo triedro nel secondo, e che è proprio.
:::

::: exercise exr:scv-evolute-parabola {level=1}
Dimostra che l'evoluta della parabola $y = x^2/2$ è $(-t^3, \, 1 + 3t^2/2)$, e scrivila come il grafico $y = 1 + \tfrac{3}{2}\lvert x \rvert^{2/3}$. Dove non è regolare?
:::

::: exercise exr:scv-planar-det {level=2}
1. Sia $\boldsymbol{\gamma}$ una curva di classe $C^3$ su un intervallo con $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \ne \mathbf{0}$ e $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = 0$ ovunque. Dimostra che $\boldsymbol{\gamma}$ sta in un piano.
2. Sia $\boldsymbol{\gamma}(t) = (t, e^{-1/t^2}, 0)$ per $t > 0$, $\boldsymbol{\gamma}(t) = (t, 0, e^{-1/t^2})$ per $t < 0$ e $\boldsymbol{\gamma}(0) = \mathbf{0}$. Dimostra che $\boldsymbol{\gamma}$ è regolare e di classe $C^\infty$, che il determinante è $0$ ovunque, e che $\boldsymbol{\gamma}$ non sta in un piano.
:::

::: exercise exr:scv-cone-helix {level=2}
Trova la curvatura e la torsione dell'elica conica $(t\cos t, \, t\sin t, \, t)$, che sta sul cono $x^2 + y^2 = z^2$. È un'elica generalizzata?
:::

::: exercise exr:scv-log-spiral {level=2}
Trova la curva piana parametrizzata per lunghezza d'arco con $\kappa(s) = 1/s$ per $s > 0$, il punto $\boldsymbol{\beta}(1) = \tfrac{1}{2}(1, -1)$ e $\mathbf{T}(1) = (1, 0)$. Dimostra che è una spirale logaritmica $r = a e^{\varphi}$ in coordinate polari.
:::

::: exercise exr:scv-sphere-curvature {level=2}
Sia $\boldsymbol{\beta}$ una curva parametrizzata per lunghezza d'arco con $\kappa > 0$ sulla sfera di raggio $r$. Dimostra che $\kappa \ge 1/r$ in ogni punto, con uguaglianza in ogni punto esattamente per le circonferenze massime.
:::

::: exercise exr:scv-exp-skew {level=2}
Sia $K$ una matrice reale $3 \times 3$ con $K^{\mathsf T} = -K$. Dimostra che $\exp(K)$ è ortogonale con determinante $1$. Dimostra che $F(s) = \exp((s - s_0)K)F_0$ risolve $F' = KF$ con $F(s_0) = F_0$, e usa questo fatto per scrivere in forma chiusa il triedro dell'elica del @cor:scv-helix-unique.
:::

::: exercise exr:scv-cylinder {level=3}
Sia $\boldsymbol{\beta}$ un'elica generalizzata parametrizzata per lunghezza d'arco con $\mathbf{T} \cdot \mathbf{u} = \cos\theta$, $0 < \theta < \pi$. Sia $\boldsymbol{\beta}_\perp = \boldsymbol{\beta} - (\boldsymbol{\beta} \cdot \mathbf{u})\mathbf{u}$ la sua proiezione sul piano ortogonale a $\mathbf{u}$. Dimostra che $\boldsymbol{\beta}_\perp$ ha velocità $\sin\theta$ e curvatura $\kappa/\sin^2\theta$. Concludi che un'elica generalizzata sta sul cilindro costruito su una curva piana, e che è un'elica circolare quando $\kappa$ è costante.
:::

::: exercise exr:scv-osculating-sphere {level=3}
Sia $\boldsymbol{\beta}$ una curva parametrizzata per lunghezza d'arco con $\kappa > 0$ e $\tau(s_0) \ne 0$, e sia $f(s) = \lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert^2$. Dimostra che $f'(s_0) = f''(s_0) = f'''(s_0) = 0$ se e solo se $\mathbf{c} = \boldsymbol{\beta}(s_0) + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$ in $s_0$. Questa sfera è la sfera osculatrice in $s_0$.
:::

::: exercise exr:scv-bertrand {level=3}
Sia $\boldsymbol{\beta}$ una curva parametrizzata per lunghezza d'arco con $\kappa > 0$ e $\tau \ne 0$.

1. Dimostra che $\boldsymbol{\beta}$ è una curva di Bertrand se e solo se esistono costanti $a \ne 0$ e $b$ con $a\kappa + b\tau = 1$. Dimostra che la compagna è $\boldsymbol{\beta} + a\mathbf{N}$ e che l'angolo tra le tangenti nei punti corrispondenti è costante.
2. Dimostra che un'elica circolare ha infinite compagne di Bertrand.
:::

::: exercise exr:scv-unique-direct {level=3}
Dimostra la parte 2 del @thm:scv-fundamental senza il @thm:scv-linear-ode. Siano due curve con la stessa $\kappa$ e $\tau$ e il stesso triedro in $s_0$, e sia $f = \mathbf{T}_1 \cdot \mathbf{T}_2 + \mathbf{N}_1 \cdot \mathbf{N}_2 + \mathbf{B}_1 \cdot \mathbf{B}_2$. Dimostra che $f' = 0$, e concludi che i triedri coincidono.
:::

::: exercise exr:scv-rebuild-compute {level=2 compute=true}
La curva $(\cosh t, \sinh t, t)$ ha lunghezza d'arco $s = \sqrt{2}\sinh t$ da $t = 0$, e $\kappa(s) = \tau(s) = 1/(2 + s^2)$. Usa la funzione `Rebuild` di `examples/G3/frenet` per ricostruirla su $[0, 5]$ a partire dal punto e dal triedro in $t = 0$, con $n = 25$, $50$ e $100$ passi. Confronta l'ultimo punto con il punto esatto e stima l'ordine del metodo.
:::

::: exercise exr:scv-lean {level=2 lean=true}
In Mathlib, `u ⬝ᵥ v` è il prodotto scalare di vettori `Fin 3 → ℝ`, e `u ⨯₃ v` è il loro prodotto vettoriale. Completa la dimostrazione che la binormale $\mathbf{T} \times \mathbf{N}$ di un triedro ortonormale è un versore ortogonale a tutti e due.

```lean
open Matrix

example (T N : Fin 3 → ℝ) (hT : T ⬝ᵥ T = 1) (hN : N ⬝ᵥ N = 1) (hTN : T ⬝ᵥ N = 0) :
    (T ⨯₃ N) ⬝ᵥ T = 0 ∧ (T ⨯₃ N) ⬝ᵥ N = 0 ∧ (T ⨯₃ N) ⬝ᵥ (T ⨯₃ N) = 1 := by
  sorry
```

Quale identità di A1 dà la terza parte?
:::

::: lean exr:scv-lean
:::

::: exercise exr:scv-frenet-paper {level=4 source=frenet1852}
Leggi l'articolo di Frenet del 1852 [@frenet1852]. Usa i coseni degli angoli che la tangente, la normale principale e l'asse del piano osculatore formano con gli assi coordinati. Usa anche l'angolo di contingenza $\omega$ e l'angolo di torsione $u$ di un elemento d'arco. Trova le sue formule per i differenziali dei coseni della normale principale, e scrivile nella notazione dell'@eq:cur-frenet. Quale relazione attribuisce a Lancret, e che cosa dice su $\mathbf{N}'$?
:::

::: exercise exr:scv-serret-paper {level=4 source=serret1851}
Leggi l'articolo di Serret del 1851 [@serret1851]. Trova le sue formule per $d\cos\alpha$, $d\cos\lambda$ e $d\cos\xi$, dove $\alpha$, $\xi$ e $\lambda$ sono gli angoli della tangente, della normale principale e dell'asse del piano osculatore con un asse coordinato. Scrivile nella notazione dell'@eq:cur-frenet, e confronta il suo segno della torsione con il nostro. A chi aveva già comunicato alcuni di questi risultati?
:::

::: exercise exr:scv-bertrand-paper {level=4 source=bertrand1850}
Leggi la memoria di Bertrand del 1850 [@bertrand1850]. Divide le superfici rigate in quattro classi, secondo il numero di curve di cui contengono le normali principali. Quali superfici formano la classe con infinite curve? Trova la sua relazione lineare tra i due raggi di curvatura, e confrontala con $a\kappa + b\tau = 1$ dell'@exr:scv-bertrand. Che cosa ottiene quando la sua costante è $0$?
:::
