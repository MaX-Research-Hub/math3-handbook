---
title: Esercizi
source: content/C8-classical-mechanics/02-lagrangian-mechanics/exercises.md
source_hash: "077ac7c8"
translator: agent
reviewed_by: ""
---

::: exercise exr:lagm-cart {level=1}
Un carrello di massa $m_0$ rotola su un binario orizzontale senza attrito. Un pendolo di lunghezza $\ell$ con una pallina di massa $m$ è appeso al carrello. Scrivi $L$ in funzione della posizione $x$ del carrello e dell'angolo $q$, e le equazioni di Lagrange. Quale quantità è costante?
:::

::: exercise exr:lagm-torus {level=1}
Dimostra che $(\theta_1, \theta_2) \mapsto (\mathbf{X}_1, \mathbf{X}_2)$ dell'@eq:lagm-pendulum-charts è una biiezione del toro $S^1 \times S^1$ sullo spazio delle configurazioni del pendolo doppio, liscia con inversa liscia.
:::

::: exercise exr:lagm-parabola {level=1}
Una perlina di massa $m$ scorre senza attrito sul filo $y = kx^2$ in un piano verticale, con $y$ verso l'alto. Scrivi $L$ in funzione della coordinata $x$ e trova l'equazione del moto.
:::

::: exercise exr:lagm-count {level=1}
Trova la dimensione dello spazio delle configurazioni e scegli le coordinate generalizzate.

1. Un'asta di lunghezza fissa in un piano.
2. Una perlina su un filo retto che ruota in un piano orizzontale con una data velocità angolare.
3. Tre punti nello spazio uniti da tre aste.
:::

::: exercise exr:lagm-spherical {level=2}
Per il pendolo sferico sia $\kappa = \sin^2\theta\,\varphi'$, una costante per l'@eq:lagm-spherical, e sia $\kappa \ne 0$. Dimostra che $\theta'' = -V'(\theta)$ con $V(\theta) = \frac{\kappa^2}{2\sin^2\theta} - \frac{g}{\ell}\cos\theta$. Trova la velocità $\varphi'$ del moto con angolo costante $\theta_0$. Perché questo moto richiede $\theta_0 < \pi/2$?
:::

::: exercise exr:lagm-atwood {level=2}
Due masse $m_1$ e $m_2$ sono appese alle due estremità di un filo su una carrucola leggera senza attrito. Trova l'accelerazione dall'equazione di Lagrange. Poi usa la @prop:lagm-constraint-force per trovare la tensione del filo.
:::

::: exercise exr:lagm-gauge {level=2}
Dimostra la @prop:lagm-gauge.
:::

::: exercise exr:lagm-hoop {level=2}
Dimostra la @prop:lagm-hoop. Usa il @thm:phpl-energy per gli equilibri instabili e il @thm:lyap-stability per quelli stabili. Fai attenzione al caso $\Omega^2 = g/R$.
:::

::: exercise exr:lagm-lorentz {level=2}
Dimostra che l'@eq:lagm-charge-l dà le equazioni di Lagrange $m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$.
:::

::: exercise exr:lagm-leave-sphere {level=2}
Un punto parte quasi da fermo dalla sommità di una sfera liscia di raggio $\ell$ e scorre verso il basso. La sfera può spingere ma non tirare. Usa l'@eq:lagm-tension per trovare l'angolo dalla sommità al quale il punto lascia la sfera.
:::

::: exercise exr:lagm-coordinate-free {level=3}
Dimostra il @thm:lagm-coordinate-free. Parti da $\partial\tilde{v}^j/\partial v^i$ e $\frac{d}{dt}(\partial\tilde{q}^j/\partial q^i)$ con $\tilde{q} = \tau(q)$, $\tilde{v} = D\tau(q)v$.
:::

::: exercise exr:lagm-rolling-disk {level=3}
Un disco verticale di raggio $r$ rotola su un piano senza strisciare. La sua posizione è $(x, y, \varphi, \psi)$ in $M = \mathbb{R}^2 \times S^1 \times S^1$, con il punto di contatto $(x, y)$, la direzione $\varphi$ del rotolamento e l'angolo $\psi$ di rotazione del disco attorno al suo asse. Quindi $x' = r\psi'\cos\varphi$ e $y' = r\psi'\sin\varphi$.

1. Scrivi le velocità ammissibili come una distribuzione $\mathcal{D}$ di rango $2$, e usa il @thm:frb-frobenius per mostrare che non è integrabile.
2. Dimostra che una funzione liscia $f$ su $M$ che è costante lungo ogni moto ammissibile è costante. Quindi nessuna relazione tra le posizioni segue dal rotolamento.
:::

::: exercise exr:lagm-foucault {level=3}
Ricava l'@eq:lagm-foucault dall'@eq:lagm-frame-equation. Poi risolvela con $z = y_1 + iy_2$, e mostra che il piano dell'oscillazione ruota con velocità angolare $-\Omega\sin\beta$.
:::

::: exercise exr:lagm-time-energy {level=3}
Sia $0 < \gamma < 2$ e $L = e^{\gamma t}\bigl( \frac12v^2 - \frac12q^2 \bigr)$ su $\mathbb{R}$. Trova l'equazione del moto. Dimostra che $E$ non è costante lungo nessun moto tranne $q = 0$. Poi mostra che $E + \frac{\gamma}{2}e^{\gamma t}qq'$ è costante.
:::

::: exercise exr:lagm-lagrange1788 {level=4 source=lagrange1788}
Nella *Méchanique analitique* Lagrange ottiene la dinamica di ogni sistema da una sola formula. Nella nostra notazione dice
$$ \sum_{i=1}^N\bigl( m_i\mathbf{x}_i'' - \mathbf{F}_i \bigr) \cdot \delta\mathbf{x}_i = 0 $$
per tutti gli spostamenti $\delta\mathbf{x}_i$ che i vincoli permettono.

1. Dimostra che questa è l'@eq:lagm-dalembert.
2. Sia $\delta$ la derivata in $s$ per $s = 0$ di una famiglia di curve $q(t, s)$, e siano $\delta T$ e $\delta U$ le variazioni di $T$ e $U$. Dimostra
$$ \sum_i m_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i = \frac{d}{dt}\Bigl( \sum_i m_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i \Bigr) - \delta T . $$
3. Esprimi tutti e due i membri in coordinate generalizzate, e ottieni le equazioni di Lagrange.
:::

::: exercise exr:lagm-cycloid {level=4 source=huygens1673}
Huygens dimostrò che una pallina su una cicloide oscilla con lo stesso tempo per ogni ampiezza. Fai scorrere un punto senza attrito su $x = a(s + \sin s)$, $y = a(1 - \cos s)$, $-\pi < s < \pi$, con $y$ verso l'alto.

1. Scrivi $L$. Usa la lunghezza d'arco $\sigma = 4a\sin(s/2)$ come coordinata, e trova il periodo.
2. Appendi una pallina a un filo di lunghezza $4a$ dalla cuspide $(0, 4a)$, tra due guance di forma $\bigl( \pm a(u - \sin u), \, a(3 + \cos u) \bigr)$, $0 \le u \le \pi$. Il filo si avvolge lungo una guancia e la lascia in direzione tangente. Dimostra che la pallina si muove sulla cicloide qui sopra.
:::

::: exercise exr:lagm-compute {level=2 compute=true}
Avvia due pendoli doppi da fermi, dalle condizioni iniziali $(\theta_1, \theta_2) = (2.5, 2)$ e $(2.5 + 10^{-8}, 2)$. Usa `RK4` e `DoublePendulum` per trovare il primo istante in cui la distanza tra i loro angoli supera $10^{-2}$, con i passi $0.01$, $0.005$ e $0.001$. Fai lo stesso per le condizioni iniziali $(1, 1)$ e $(1 + 10^{-8}, 1)$ fino a $t = 40$.
:::

::: exercise exr:lagm-lean {level=2 lean=true}
Dimostra la conservazione dell'energia per $x'' = -U'(x)$ in Lean. Fatti utili sono `HasDerivAt.add`, `HasDerivAt.pow` e `HasDerivAt.comp`.

```lean
example (U U' x v : ℝ → ℝ) (hU : ∀ q, HasDerivAt U (U' q) q)
    (hx : ∀ t, HasDerivAt x (v t) t) (hv : ∀ t, HasDerivAt v (-U' (x t)) t) (t : ℝ) :
    HasDerivAt (fun s => v s ^ 2 / 2 + U (x s)) 0 t := by
  sorry
```
:::
