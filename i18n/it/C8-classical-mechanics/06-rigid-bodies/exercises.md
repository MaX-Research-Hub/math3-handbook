---
title: Esercizi
source: content/C8-classical-mechanics/06-rigid-bodies/exercises.md
source_hash: "934cea91"
translator: agent
reviewed_by: ""
---

::: exercise exr:rigb-rod {level=1}
Un'asta sottile di massa $m$ e lunghezza $l$ è disposta lungo $\mathbf{e}_3$ e ha densità costante. Calcola con un integrale i suoi momenti principali rispetto a un estremo. Confrontali con quelli rispetto al centro e con la @prop:rigb-parallel-axis.
:::

::: exercise exr:rigb-cube {level=1}
Calcola il tensore d'inerzia di un cubo di spigolo $a$ e massa $m$ rispetto a un vertice, con gli assi lungo gli spigoli. Dimostra che la diagonale del cubo è un asse principale e trova i tre momenti principali.
:::

::: exercise exr:rigb-disk {level=1}
Un disco sottile di massa $m$ e raggio $r$ è contenuto nel piano $b_3 = 0$. Trova i suoi momenti principali rispetto al centro. Poi trova i momenti rispetto a un punto del bordo, per l'asse normale al disco, per la tangente e per il diametro passante per quel punto.
:::

::: exercise exr:rigb-wobble {level=1}
Lanci un disco piatto in modo che ruoti attorno al suo asse con velocità angolare $\Omega_3$, con un piccolo errore. Il suo asse allora oscilla attorno a $\mathbf{M}_s$. Usa la @prop:rigb-triangle e l'@ex:rigb-symmetric per confrontare la velocità di questa oscillazione con $\Omega_3$.
:::

::: exercise exr:rigb-konig {level=2}
Un corpo senza punto fisso ha posizioni $\mathbf{x}_i = \mathbf{y} + R\mathbf{b}_i$, dove $\mathbf{y}$ è il centro di massa e $\sum_i m_i\mathbf{b}_i = \mathbf{0}$. Dimostra che nella gravità $-g\,\mathbf{e}_3$
$$ L = \tfrac12m\lvert\mathbf{y}'\rvert^2 - mg\,y_3 + \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} . $$
Perché il libro lanciato ruota come se non ci fosse gravità?
:::

::: exercise exr:rigb-angular-velocity {level=2}
Dimostra la @prop:rigb-angular-velocity. Dimostra inoltre che una soluzione di $R' = R\hat{\boldsymbol{\Omega}}(t)$ con $\boldsymbol{\Omega}(t)$ continuo e $R(0) \in SO(3)$ resta in $SO(3)$.
:::

::: exercise exr:rigb-triangle {level=2}
Dimostra la @prop:rigb-triangle. Poi mostra che ogni terna di numeri positivi che soddisfa le tre disuguaglianze è la terna dei momenti principali di un corpo rigido.
:::

::: exercise exr:rigb-integrals {level=2}
Dimostra la @prop:rigb-integrals.
:::

::: exercise exr:rigb-stationary {level=2}
Dimostra la @prop:rigb-stationary, per qualsiasi terna di momenti principali $I_1, I_2, I_3 > 0$.
:::

::: exercise exr:rigb-precession {level=2}
Sia $I_1 = I_2$, $\mathbf{M}_s \ne \mathbf{0}$, $\mathbf{m} = \mathbf{M}_s/\lvert\mathbf{M}_s\rvert$ e $\kappa = \frac{I_3 - I_1}{I_1}\Omega_3$. Mostra che il corpo libero si muove secondo
$$ R(t) = R\Bigl(\mathbf{m}, \frac{\lvert\mathbf{M}\rvert}{I_1}t\Bigr)\,R(0)\,R(\mathbf{e}_3, -\kappa t) . $$
Trova l'apertura del cono dell'asse $R(t)\mathbf{e}_3$. Quando l'asse resta fermo?
:::

::: exercise exr:rigb-flip-time {level=2 compute=true}
Scrivi un programma per l'@alg:rigb-euler con $I = (1, 2, 3)$ e condizione iniziale $\boldsymbol{\Omega}(0) = (10^{-3}, 1, 0)$. Trova i primi tre istanti $t > 0$ in cui $\Omega_2$ cambia segno e confrontali con l'@eq:rigb-flip-time. Poi raddoppia $\boldsymbol{\Omega}(0)$. Che cosa succede agli istanti e perché?
:::

::: exercise exr:rigb-lean {level=2 lean=true}
In Mathlib una rotazione è una matrice in `Matrix.specialOrthogonalGroup`. Dimostra i tre fatti seguenti. L'ultimo è il passo nella dimostrazione della @prop:rigb-angular-velocity in cui $A$ rappresenta $R'$. Fatti utili sono `Matrix.mem_orthogonalGroup_iff'` e `Matrix.mem_specialOrthogonalGroup_iff`.

```lean
example (R : Matrix (Fin 3) (Fin 3) ℝ) (h : R ∈ Matrix.orthogonalGroup (Fin 3) ℝ) :
    R.transpose * R = 1 := by
  sorry

example (R : Matrix (Fin 3) (Fin 3) ℝ)
    (h : R ∈ Matrix.specialOrthogonalGroup (Fin 3) ℝ) : R.det = 1 := by
  sorry

example (R A : Matrix (Fin 3) (Fin 3) ℝ)
    (h : A.transpose * R + R.transpose * A = 0) :
    (R.transpose * A).transpose = -(R.transpose * A) := by
  sorry
```
:::

::: exercise exr:rigb-torque {level=3}
Siano date forze $\mathbf{F}_i$ che agiscono su un corpo rigido con punto fisso e vincoli ideali. Dimostra l'@eq:rigb-torque dal @thm:lagm-dalembert. Ricava di nuovo le equazioni di Eulero del corpo libero dal risultato ottenuto.
:::

::: exercise exr:rigb-lagrange-so3 {level=3}
Ricava le equazioni di Eulero dalle equazioni di Lagrange su $SO(3)$, senza il teorema di Noether.

1. Sia $q(s, t)$ una famiglia liscia di curve in una carta e $V = \partial q/\partial s$ in $s = 0$. Mostra che $q(0, t)$ risolve le equazioni di Lagrange esattamente quando $\frac{d}{dt}\bigl(\frac{\partial L}{\partial v}V\bigr) = \frac{\partial L}{\partial s}$ in $s = 0$ per tutte le famiglie con questa curva.
2. Per una famiglia $R(s, t)$ siano $\hat{\boldsymbol{\Omega}} = R^{\mathsf T}\partial_tR$ e $\hat{\boldsymbol{\eta}} = R^{\mathsf T}\partial_sR$. Mostra che $\partial_s\boldsymbol{\Omega} = \partial_t\boldsymbol{\eta} + \boldsymbol{\Omega} \times \boldsymbol{\eta}$.
3. Concludi per $L = \frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$.
:::

::: exercise exr:rigb-stability {level=3}
Dimostra qualcosa di più di quanto afferma il @thm:rigb-stability riguardo al terzo asse.

1. Sia $I_1 \le I_2 < I_3$. Mostra che $\Omega_1^2 + \Omega_2^2 \le C(\Omega_1(0)^2 + \Omega_2(0)^2)$ per ogni $t$, con una costante $C$ che dipende solo dai momenti. Il terzo asse è stabile?
2. Mostra che l'angolo tra $R(t)\mathbf{e}_3$ e $\mathbf{M}_s$ resta piccolo se lo è a $t = 0$.
3. Quali rotazioni stazionarie sono stabili se $I_1 < I_2 = I_3$?
:::

::: exercise exr:rigb-sleeping-top {level=3}
Dimostra l'instabilità nella @prop:rigb-sleeping-top. Sia $p^2 < 4I_1mgl$ con $p = I_3\Omega_3$. Parti con $\theta' = 0$ e con un piccolo $\theta(0) > 0$ e $M_3 = M_z = p$, e mostra che $\theta$ cresce fino a un valore che non dipende da $\theta(0)$.
:::

::: exercise exr:rigb-poinsot-cones {level=4 source=poinsot1834}
Sviluppa il moto libero a partire dalla costruzione di Poinsot. Sia $\delta$ la distanza di $\Pi$ da $\mathbf{0}$.

1. Mostra che il piano tangente a $\mathcal{E}$ in $\mathbf{w}$ ha distanza $1/\lvert\mathbb{I}\mathbf{w}\rvert$ da $\mathbf{0}$. Mostra che la polodia sta sul cono $\sum_i I_i(1 - \delta^2I_i)w_i^2 = 0$.
2. Mostra che questo cono rotola senza strisciare su un secondo cono, fisso nello spazio.
3. Per $I = (1, 2, 3)$ e condizione iniziale $\boldsymbol{\Omega}(0) = (1, 1, 1)$ trova la corona circolare in $\Pi$ che contiene l'erpolodia.
:::

::: exercise exr:rigb-kovalevskaya {level=4 source=kowalevski1889}
La trottola di Kovalevskaya ha $I_1 = I_2 = 2I_3$ rispetto al punto fisso, e il suo centro di massa sta nel piano dei momenti uguali: $\mathbf{c} = l\mathbf{e}_1$. Sia $\mu = mgl/I_3$.

1. Scrivi l'@eq:rigb-heavy per $z = \Omega_1 + i\Omega_2$, $\zeta = \gamma_1 + i\gamma_2$, $\Omega_3$ e $\gamma_3$.
2. Mostra che $\lvert z^2 - \mu\zeta\rvert^2 = (\Omega_1^2 - \Omega_2^2 - \mu\gamma_1)^2 + (2\Omega_1\Omega_2 - \mu\gamma_2)^2$ è costante.
3. Verifica questo risultato con un calcolo per $I = (2, 2, 1)$ e $\mu = 1$, e poi per $I = (2, 2, 1.1)$ con lo stesso $mgl = 1$ e la stessa funzione.
:::
