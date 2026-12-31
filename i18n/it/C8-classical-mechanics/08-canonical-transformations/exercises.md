---
title: Esercizi
source: content/C8-classical-mechanics/08-canonical-transformations/exercises.md
source_hash: "917ff4d0"
translator: agent
reviewed_by: ""
---

::: exercise exr:cano-quarter-turn {level=1}
Dimostra che $(q, p) \mapsto (p, -q)$ è un'applicazione canonica di $\mathbb{R}^{2n}$. Quale applicazione si ottiene applicandola due volte?
:::

::: exercise exr:cano-squares {level=1}
Calcola $\{q^2, p^2\}$ per $n = 1$ dall'@eq:cano-bracket-coordinates, e verifica l'@eq:cano-square-bracket.
:::

::: exercise exr:cano-scaling {level=1}
Sia $c \ne 0$. Dimostra che $(q, p) \mapsto (cq, p/c)$ è canonica. Per quali $a, b$ l'applicazione $(q, p) \mapsto (aq, bp)$ è canonica?
:::

::: exercise exr:cano-bracket-rules {level=2}
Dimostra la @prop:cano-bracket-rules dall'@eq:cano-bracket-derivative.
:::

::: exercise exr:cano-angular {level=2}
Dimostra la @prop:cano-angular-brackets. Prima dimostra che $\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{q}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{q}$ per vettori costanti $\mathbf{a}$ e $\mathbf{b}$.
:::

::: exercise exr:cano-linear {level=2}
Dimostra la @prop:cano-linear.
:::

::: exercise exr:cano-euler-canonical {level=2}
Dimostra la @prop:cano-euler-canonical.
:::

::: exercise exr:cano-verlet-composition {level=2}
Scrivi il passo $S_h$ dell'@eq:cano-verlet come composizione di tre applicazioni canoniche, e dimostra la @prop:cano-verlet-canonical.
:::

::: exercise exr:cano-log-map {level=2}
Per $q > 0$, $0 < p < \pi$, poni $Q = \ln(\sin p/q)$ e $P = q\cot p$. Dimostra che $(q, p) \mapsto (Q, P)$ è canonica e iniettiva.
:::

::: exercise exr:cano-polar-lift {level=2}
Sia $h(x, y) = (r, \theta)$ il passaggio a coordinate polari nel piano senza la semiretta $y = 0$, $x \le 0$. Dimostra che il sollevamento cotangente dà $p_r = (xp_x + yp_y)/r$ e $p_\theta = xp_y - yp_x$. Scrivi $\frac12(p_x^2 + p_y^2)$ nelle nuove coordinate.
:::

::: exercise exr:cano-jacobi {level=3}
Dimostra il @thm:cano-jacobi-identity in due modi.

1. Applica l'@eq:cano-bracket-fields a una funzione $h$.
2. Lavora in coordinate canoniche, senza @eq:cano-bracket-fields. Dimostra che ogni termine della somma contiene esattamente una derivata seconda. Poi dimostra che nessuna derivata seconda di $f$ sopravvive, e usa la simmetria della somma.
:::

::: exercise exr:cano-characterization {level=3}
Dimostra il @thm:cano-characterization. Per il passaggio dalle parentesi alle forme, usa la @prop:cano-fields.
:::

::: exercise exr:cano-darboux-planar {level=3}
Dimostra la @prop:cano-darboux-planar. Mostra con un esempio che $dX \wedge dY = \sigma$ può non dare una carta se $f$ ha uno zero.
:::

::: exercise exr:cano-kepler-algebra {level=3}
Dimostra la @prop:cano-kepler-algebra. Scrivi $m\mathbf{A} = \mathbf{W} - mk\,\mathbf{u}$ con $\mathbf{W} = \lvert\mathbf{p}\rvert^2\mathbf{q} - (\mathbf{q} \cdot \mathbf{p})\mathbf{p}$ e $\mathbf{u} = \mathbf{q}/\lvert\mathbf{q}\rvert$. Per l'ultima affermazione, usa le matrici
$$ R(\mathbf{a}, \mathbf{b}) = \begin{pmatrix} \hat{\mathbf{a}} & \mathbf{b} \\ -\mathbf{b}^{\mathsf T} & 0 \end{pmatrix} , \qquad \hat{\mathbf{a}}\mathbf{x} = \mathbf{a} \times \mathbf{x} . $$
:::

::: exercise exr:cano-moser {level=4 source=moser1965}
Moser unisce due forme con un cammino e si muove lungo di esso.

1. Sia $M$ una varietà compatta, connessa, orientabile, senza bordo, di dimensione $n \ge 1$, e siano $\mu_0$, $\mu_1$ forme di volume positive con $\int_M\mu_0 = \int_M\mu_1$. Poni $\mu_t = \mu_0 + t(\mu_1 - \mu_0)$. Dimostra che esistono una forma $\alpha$ e campi $Z_t$ tali che $\mu_1 - \mu_0 = d\alpha$ e $i_{Z_t}\mu_t = -\alpha$.
2. Sia $\psi_t$ l'applicazione con $\frac{d}{dt}\psi_t = Z_t \circ \psi_t$ e $\psi_0 = \mathrm{id}$. Dimostra che $\psi_1$ è un diffeomorfismo di $M$ con $\psi_1^*\mu_1 = \mu_0$.
3. Modifica l'argomento in modo che dimostri @thm:cano-darboux.
:::

::: exercise exr:cano-modified-hamiltonian {level=4 source=hairer2006}
Sia $S_h$ il passo di Störmer-Verlet per $T = \frac12p^2$ e un $U(q)$ liscio su $\mathbb{R}$. Per funzioni $G$, poni $\mathsf{A}G = \{G, T\}$ e $\mathsf{B}G = \{G, U\}$.

1. Dimostra che la serie di Taylor di $G \circ S_h$ in $h$ è il prodotto formale $e^{\frac h2\mathsf{B}}e^{h\mathsf{A}}e^{\frac h2\mathsf{B}}G$.
2. Trova $H_2$ tale che $\tilde{H}_h = H + h^2H_2$ soddisfi $\tilde{H}_h \circ S_h - \tilde{H}_h = O(h^5)$ su insiemi compatti. Verifica l'@eq:cano-modified-verlet.
3. Supponi che i punti $S_h^k(z_0)$ restino in un compatto per $kh \le t$. Dimostra che $\lvert H(S_h^kz_0) - H(z_0) \rvert \le C(h^2 + th^4)$ con $C$ indipendente da $h \le 1$, $k$ e $t$.
4. Per il pendolo con condizione iniziale $(1, 0)$, trova l'errore di energia massimo all'ordine $h^2$. Confrontalo con l'@ex:cano-pendulum-energy.
:::

::: exercise exr:cano-compute {level=2 compute=true}
Esegui i quattro metodi dell'@ex:cano-pendulum-energy con $h = 0.1$ e $h = 0.2$, e tabula gli errori energetici massimi fino a $t = 10$, $10^3$ e $10^4$. Quali errori crescono con $t$? Di quale fattore cambia ogni errore quando si dimezza $h$?
:::

::: exercise exr:cano-lean {level=2 lean=true}
Dimostra $J^2 = -I$ e $J^{\mathsf T} = -J$ in Lean. `Matrix.J` in Mathlib è $-J$ nella nostra notazione, e i due fatti non dipendono da questo segno.

```lean
open Matrix in
example : Matrix.J (Fin 2) ℝ * Matrix.J (Fin 2) ℝ = -1 := by
  sorry

open Matrix in
example : (Matrix.J (Fin 2) ℝ)ᵀ = -Matrix.J (Fin 2) ℝ := by
  sorry
```
:::
