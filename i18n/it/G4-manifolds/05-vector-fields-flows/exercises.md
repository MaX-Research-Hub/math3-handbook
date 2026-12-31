---
title: Esercizi
source: content/G4-manifolds/05-vector-fields-flows/exercises.md
source_hash: "16178d60"
translator: agent
reviewed_by: ""
---

::: exercise exr:vff-saddle {level=1}
Sia $X = x \, \partial/\partial x - y \, \partial/\partial y$ su $\mathbb{R}^2$. Trova la curva integrale per ogni punto $(x_0, y_0)$ e il flusso $\theta_t$. Verifica la legge di gruppo e dimostra che ogni curva sta su un'iperbole $xy = c$ oppure su un asse. Quante curve integrali stanno sui due assi? $X$ è completo?
:::

::: exercise exr:vff-circle-sine {level=1}
Su $S^1$, con l'angolo $\theta$, sia $X = \sin\theta \, \partial_\theta$, dove $\partial_\theta$ è il campo di rotazione dell'@ex:vff-circle.

1. Scrivi $X$ come campo di $\mathbb{R}^2$ lungo $S^1$ e trova i suoi zeri.
2. Dimostra che la curva integrale per l'angolo $\theta_0 \in (0, \pi)$ soddisfa $\tan(\theta/2) = e^t \tan(\theta_0/2)$.
3. Dove porta questa curva per $t \to \infty$ e per $t \to -\infty$? $X$ è completo?
:::

::: exercise exr:vff-plane-brackets {level=1}
Calcola queste parentesi su $\mathbb{R}^2$ con l'@eq:vff-bracket-coordinates.

1. $[x \, \partial/\partial y - y \, \partial/\partial x, \ x \, \partial/\partial x + y \, \partial/\partial y]$. Cosa ci dice il risultato sulle rotazioni e sulle dilatazioni?
2. $[\partial/\partial x, \ x^2 \, \partial/\partial y]$ e $[x \, \partial/\partial x, \ x^2 \, \partial/\partial y]$.
:::

::: exercise exr:vff-linear-pushforward {level=1}
Siano $A$ e $B$ matrici reali $n \times n$ con $A$ invertibile, e sia $X(\mathbf{x}) = B\mathbf{x}$ su $\mathbb{R}^n$. Dimostra che $A_*X$ è il campo $\mathbf{x} \mapsto ABA^{-1}\mathbf{x}$. Per $A = \operatorname{diag}(2, 1)$ e il campo di rotazione $X = -y \, \partial/\partial x + x \, \partial/\partial y$, trova $A_*X$ e le curve di $A_*X$.
:::

::: exercise exr:vff-stereographic-coordinate {level=2}
Siano $\varphi_N$ e $\varphi_S$ le carte stereografiche di $S^2$, con $\varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \mathbf{u}/\lVert \mathbf{u} \rVert^2$. Scrivi $\mathbf{u} = (u^1, u^2)$ per le coordinate di $\varphi_N$ e $\mathbf{w} = (w^1, w^2)$ per quelle di $\varphi_S$.

1. Dimostra che sull'intersezione delle due carte
$$ \frac{\partial}{\partial u^1} = \big( (w^2)^2 - (w^1)^2 \big) \frac{\partial}{\partial w^1} - 2 w^1 w^2 \, \frac{\partial}{\partial w^2} . $$
2. Concludi che $\partial/\partial u^1$ si prolunga a un campo vettoriale liscio su $S^2$ con esattamente uno zero. Dove si trova?
:::

::: exercise exr:vff-bracket-derivation {level=2}
Siano $X$ e $Y$ campi lisci su $M$, e siano $f, g \in C^\infty(M)$. Dimostra che $[X, Y](fg) = f \, [X, Y]g + g \, [X, Y]f$. Poi dimostra con un esempio su $\mathbb{R}$ che l'operatore $f \mapsto X(Yf)$ da solo non obbedisce a questa regola del prodotto.
:::

::: exercise exr:vff-s3-frame {level=2}
Su $S^3 \subseteq \mathbb{R}^4$ sia
$$ X_1 = (-x_2, x_1, -x_4, x_3) , \quad X_2 = (-x_3, x_4, x_1, -x_2) , \quad X_3 = (-x_4, -x_3, x_2, x_1) . $$

1. Dimostra che $X_1$, $X_2$ e $X_3$ sono campi lisci su $S^3$ e che in ogni punto $p$ formano una base ortonormale di $T_pS^3$.
2. Per matrici $A$ e $B$, dimostra che i campi lineari $A\mathbf{x}$ e $B\mathbf{x}$ hanno parentesi $[A\mathbf{x}, B\mathbf{x}] = (BA - AB)\mathbf{x}$.
3. Calcola $[X_1, X_2]$, $[X_2, X_3]$ e $[X_3, X_1]$.
:::

::: exercise exr:vff-linear-growth {level=2}
Sia $X$ un campo liscio su $\mathbb{R}^n$ con $\lVert X(\mathbf{x}) \rVert \le C(1 + \lVert \mathbf{x} \rVert)$ per una costante $C$. Dimostra che $X$ è completo. Usa la @prop:vff-escape e limita $1 + \lVert \gamma(t) \rVert$ con $(1 + \lVert \gamma(0) \rVert) e^{Ct}$ per $t \ge 0$.
:::

::: exercise exr:vff-reparametrize {level=2}
Sia $X$ un campo liscio su $\mathbb{R}^n$ e sia $f$ una funzione liscia con $f > 0$.

1. Sia $\gamma \colon J \to \mathbb{R}^n$ una curva integrale di $fX$ con $0 \in J$. Poni $\tau(s) = \int_0^s f(\gamma(r)) \, dr$. Dimostra che $\tau$ è un diffeomorfismo di $J$ su un intervallo $J'$ e che $\beta = \gamma \circ \tau^{-1}$ è una curva integrale di $X$.
2. Dimostra che $X / \sqrt{1 + \lVert X \rVert^2}$ è completo.

Quindi ogni campo su $\mathbb{R}^n$ ha le stesse curve di un campo completo, con velocità diverse.
:::

::: exercise exr:vff-cube {level=2}
Sia $F \colon \mathbb{R} \to \mathbb{R}$, $F(x) = x^3$. Dimostra che $d/dx$ non è $F$-correlato a nessun campo liscio su $\mathbb{R}$. Dimostra che $x \, d/dx$ è $F$-correlato a $3y \, d/dy$ e verifica la parte 2 della @prop:vff-related-flows con i due flussi.
:::

::: exercise exr:vff-projective {level=2}
Siano $X_0 = d/dx$, $X_1 = x \, d/dx$ e $X_2 = x^2 \, d/dx$ su $\mathbb{R}$.

1. Dimostra che $[f \, d/dx, \ g \, d/dx] = (fg' - gf') \, d/dx$ e calcola le tre parentesi $[X_i, X_j]$ con $i < j$.
2. Trova i flussi di $X_0$, $X_1$ e $X_2$, con i loro domini di flusso. Dimostra che ogni applicazione $\theta_t$ ha la forma $x \mapsto (ax + b)/(cx + d)$.
3. Quali dei tre campi sono completi?
:::

::: exercise exr:vff-stereographic-x {level=2}
Sia $L_x = (0, -z, y)$ su $S^2$ e siano $(u, v)$ le coordinate di $\varphi_N(x, y, z) = (x, y)/(1 - z)$.

1. Dimostra che $(\varphi_N)_* L_x = uv \, \partial/\partial u + \frac12 (1 - u^2 + v^2) \, \partial/\partial v$ e trova i suoi zeri.
2. Le curve di $L_x$ stanno sui piani $x = c$. Usa la @prop:vff-related-flows per dimostrare che le curve di $(\varphi_N)_* L_x$ stanno sulla retta $u = 0$ e sulle circonferenze $(u - 1/c)^2 + v^2 = 1/c^2 - 1$ con $0 < |c| < 1$.
3. Verifica direttamente che il campo è tangente a queste circonferenze.
:::

::: exercise exr:vff-kronecker-period {level=2}
Sia $\gamma$ la curva @eq:vff-kronecker.

1. Sia $\alpha = a/b$ con interi $a$ e $b > 0$ privi di fattore comune. Dimostra che il più piccolo $T > 0$ tale che $\gamma(t + T) = \gamma(t)$ è $2\pi b$. Quante volte la curva compie un giro negli angoli $u$ e $v$ prima di chiudersi?
2. Sia $\alpha$ irrazionale. Dimostra che non c'è un $T \ne 0$ con $\gamma(t + T) = \gamma(t)$.
:::

::: exercise exr:vff-rotation-derivative {level=2}
Verifica l'@eq:vff-lie-derivative per $X = L_z$ e $Y = L_x$ su $S^2$. Il flusso di $L_z$ è $R_t$ dell'@ex:vff-sphere-flow, e $R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b}$ per ogni rotazione $R$. Dimostra che il vettore dell'@eq:vff-lie-derivative in $p$ è $(R_{-t}\mathbf{e}_1) \times p$ e confronta la sua derivata in $t = 0$ con l'@eq:vff-rotation-brackets.
:::

::: exercise exr:vff-commuting-local {level=3}
Siano $X$ e $Y$ campi lisci su $M$, non necessariamente completi, con flussi $\theta$ e $\psi$. Supponi che $[X, Y] = 0$ su un intorno $W$ di $p$. Dimostra che esistono un $\varepsilon > 0$ e un insieme aperto $U \ni p$ tali che $\theta_t \circ \psi_s(q)$ e $\psi_s \circ \theta_t(q)$ sono definiti e uguali per $q \in U$ e $|s|, |t| < \varepsilon$.
:::

::: exercise exr:vff-two-parameter {level=3}
Siano $X$ e $Y$ campi lisci su $M$ con flussi $\theta$ e $\psi$, e sia $p \in M$. Per $s$ e $t$ piccoli poni $c(s, t) = \psi_{-s} \circ \theta_{-t} \circ \psi_s \circ \theta_t(p)$. Dimostra che in una carta in $p$
$$ \hat{c}(s, t) = \hat{p} + st \, [X, Y]^\wedge(\hat{p}) + O\big( (|s| + |t|)^3 \big) . $$
Usa $c(s, 0) = c(0, t) = p$ e l'@eq:vff-gap.
:::

::: exercise exr:vff-linear-part {level=3}
Sia $X$ un campo liscio su $M$ con $X_p = 0$. Siano $\hat{X}$ e $\tilde{X}$ i suoi rappresentanti locali in due carte in $p$, con applicazione di transizione $\tau$.

1. Dimostra che $\tilde{X}(\tau(\mathbf{x})) = D\tau(\mathbf{x}) \, \hat{X}(\mathbf{x})$.
2. Dimostra che $D\tilde{X}(\tau(\hat{p})) = D\tau(\hat{p}) \, D\hat{X}(\hat{p}) \, D\tau(\hat{p})^{-1}$. Perché è necessario che $X_p = 0$?
3. Sia $X = d/dx$ su $\mathbb{R}$, con la seconda carta $y = e^x$. Trova $\tilde{X}$ e dimostra che la formula della parte 2 non vale in ogni punto.
:::

::: exercise exr:vff-lie {level=4 source=lie1888}
Leggi i primi capitoli del primo volume del *Theorie der Transformationsgruppen* di Lie ed Engel [@lie1888]. Come scrive Lie una trasformazione infinitesimale e come è legata a un gruppo a un parametro di trasformazioni? Quale combinazione di due trasformazioni infinitesimali $Xf$ e $Yf$ forma e perché è ancora una trasformazione infinitesimale? Quale condizione pone su queste combinazioni perché $r$ trasformazioni infinitesimali generino un gruppo?
:::

::: exercise exr:vff-jacobi {level=4 source=jacobi1862}
Leggi le sezioni iniziali della *Nova methodus* di Jacobi [@jacobi1862], pubblicata da Clebsch dopo la morte di Jacobi. Quale problema sulle equazioni alle derivate parziali Jacobi vuole risolvere? Quale combinazione di due operatori lineari del primo ordine $A(f)$ e $B(f)$ forma e perché non contiene derivate seconde di $f$? Quale identità tra tre parentesi dimostra e come è legata all'@eq:vff-jacobi?
:::

::: exercise exr:vff-compute {level=2 compute=true}
Il pacchetto `examples/G4/flow` contiene `Flow`, `Hopf`, `Rotation` e `Gap`.

1. Esegui `Flow` per il campo `Hopf` da $(\frac12, \frac12, \frac12, \frac12)$ fino a $t = 2$ con $n = 10$, $20$ e $40$ passi e confronta con la curva esatta $t \mapsto e^{it}z$. Di quale fattore diminuisce l'errore quando $n$ raddoppia? Cosa ci dice questo sul metodo?
2. Sia $\mathbf{q} = (0.3, -0.5, 0.7)$. Calcola $\lVert \texttt{Gap}(L_x, L_y, \mathbf{q}, t, 50) \rVert / t^2$ per $t = 0.2, 0.1, \dots, 0.00625$. A quale numero tende e con quale velocità? A quale vettore tende lo scarto diviso per $t^2$?
:::

::: exercise exr:vff-lean {level=2 lean=true}
In Mathlib, `VectorField.lieBracket 𝕜 V W x` è la parentesi di due campi vettoriali su uno spazio normato, dati come applicazioni $V, W \colon E \to E$. È $DW(x) \, V(x) - DV(x) \, W(x)$, come nella @prop:vff-bracket-coordinates. Dimostra che la parentesi è antisimmetrica, punto 1 del @thm:vff-bracket-jacobi.

```lean
example (V W : ℝ × ℝ → ℝ × ℝ) (x : ℝ × ℝ) :
    VectorField.lieBracket ℝ V W x = - VectorField.lieBracket ℝ W V x := by
  sorry
```
:::

::: lean exr:vff-lean
:::
