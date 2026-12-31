---
title: Soluzioni
source: content/C8-classical-mechanics/05-symmetry-noether/solutions.md
source_hash: "9561f609"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:symn-opening
1. Nella carta cartesiana solo $z$ è ciclica. In coordinate cilindriche $L = \frac12m(r'^2 + r^2\theta'^2 + z'^2) - U(r^2)$, quindi $\theta$ e $z$ sono cicliche.
2. La coordinata $q_2$ è ciclica, con $p_2 = (1 + q_1^2)v_2$. Questa è costante, ma $v_2 = p_2/(1 + q_1^2)$ varia al variare di $q_1$ a meno che $p_2 = 0$.
3. No, poiché $\partial L/\partial z = -mg \ne 0$. Per l'@eq:symn-p-rate, $p_z = mz'$ decresce con rapidità costante $mg$.
:::

::: answer chk:symn-actions
1. $Dh = \begin{pmatrix} 1 & 2y \\ 0 & 1 \end{pmatrix}$. In $(0, 1)$ il punto immagine è $(1, 1)$ e la velocità immagine è $(1 + 2, 1) = (3, 1)$.
2. $L(ax, av) = a^2L(x, v)$, quindi esattamente per $a = 1$ e $a = -1$.
3. Qui $X^1 = -y$ e $X^2 = x$. La prima somma è $-y \cdot (-2xU') + x \cdot (-2yU') = 0$. Nella seconda somma $\partial X^1/\partial y = -1$ e $\partial X^2/\partial x = 1$, quindi è $-y'x' + x'y' = 0$.
:::

::: answer chk:symn-noether
1. Gli spostamenti $h_s(x, y) = (x + s, y + s)$ lasciano invariati $x - y$ e le velocità. Il generatore è $(1, 1)$ e l'integrale è $x' + y'$.
2. Le rotazioni attorno all'asse lasciano invariati il cono e l'energia potenziale $mgz$. L'integrale è $M_z = mr^2\varphi'$, con $r$ la distanza dall'asse.
3. Allora $\gamma_s = h_s \circ \gamma$ e l'azione non dipende da $s$. L'integrazione per parti ora ha termini agli estremi: $0 = [I_X]_a^b - \int_a^b \sum_i \mathcal{E}_iX^i\,dt$. Su un moto $\mathcal{E}_i = 0$, quindi $I_X$ ha lo stesso valore in $a$ e in $b$. Questa è un'altra dimostrazione breve.
:::

::: answer chk:symn-momentum-map
1. L'algebra di Lie è $\mathbb{R}^2$ con $\exp(s\xi) = s\xi$, quindi $\xi_Q = \xi$ e $\langle J, \xi\rangle = m\mathbf{v} \cdot \xi$. Quindi $J = m\mathbf{v}$, la quantità di moto.
2. Per l'@eq:symn-so3 il nuovo $\mathbf{M}$ è $R(0, 0, 2)$. La rotazione manda $\mathbf{e}_2$ in $\mathbf{e}_3$ e $\mathbf{e}_3$ in $-\mathbf{e}_2$, quindi $\mathbf{M} = (0, -2, 0)$.
3. Le rotazioni attorno all'origine e lo spostamento del tempo conservano $L$. Quindi $\mathbf{M}$ ed $E$ sono costanti, quattro numeri. Gli spostamenti allontanano i corpi dal sole, quindi in generale $\mathbf{P}$ e $\mathbf{K}$ variano.
:::

::: answer chk:symn-time
1. $\hat{L} = \frac{mw^2}{2u} - U(q)u$ e $\partial\hat{L}/\partial u = -\frac{mw^2}{2u^2} - U = -\bigl( \frac12mv^2 + U \bigr)$ con $v = w/u$.
2. Per l'@eq:lagm-frame-energy la funzione energia è $\frac12m\lvert\mathbf{y}'\rvert^2 + U$ meno la parte centrifuga, ed è costante, poiché $L$ nella coordinata dell'anello non dipende da $t$. Non è $T + U$, dato che la parte centrifuga di $T$ ha segno opposto. Il motore compie lavoro sulla perlina.
3. $K = m(x_0 + v_0t) - tmv_0 = mx_0$.
:::

::: answer chk:symn-routh
1. $U_{\mathrm{eff}}' = \sin\theta - c^2\cos\theta/\sin^3\theta$, che è $0$ per $c^2 = \sin^4\theta/\cos\theta$. Per $60$ gradi ottieni $\frac{9}{16} \cdot 2 = \frac98$, quindi $c = \pm\frac{3}{2\sqrt2}$. Poiché $U_{\mathrm{eff}} \to \infty$ ai due estremi e questo è il suo unico punto critico, è il minimo.
2. $p_1 = v^1 + v^2 = c$ dà $\psi = c - v^2$. Quindi $R = \frac12\psi^2 + \psi v^2 + (v^2)^2 - U - c\psi = \frac12(v^2)^2 + cv^2 - \frac12c^2 - U(q^2)$. L'equazione è $(q^2)'' = -U'(q^2)$. Il termine lineare $cv^2$ è una derivata temporale e non dà alcuna forza.
3. Qui $p_1 = q^2$ non contiene $v^1$, quindi $\partial^2L/\partial(v^1)^2 = 0$ e non si può risolvere $p_1 = c$ rispetto a $v^1$.
:::

::: answer chk:symn-similarity
1. $k = 4$, quindi il periodo viene moltiplicato per il fattore $4^{1 - 2} = \frac14$.
2. $\langle T\rangle/E = k/(k + 2) = \frac23$.
3. Le dimensioni hanno rapporto $27^{2/3} = 9$. Le energie hanno rapporto $9^{-1} = \frac19$, dall'orbita più grande a quella più piccola.
:::

::: answer chk:symn-hidden
1. Sì, $\mathbf{M} \cdot \mathbf{w} = m\mathbf{v} \cdot (\mathbf{w} \times \mathbf{x})$. Il campo è $\mathbf{w} \times \mathbf{x}$, il generatore delle rotazioni attorno a $\mathbf{w}$.
2. Sì. L'energia per unità di massa è la stessa, quindi $a$ è lo stesso. Per la @prop:nwtn-third-law il periodo dipende solo da $a$ e dalla massa del pianeta.
3. $\lvert\mathbf{M}\rvert^2 = 1.44$ e $\lvert\mathbf{D}\rvert^2 = 0.44^2/0.56 = 0.345714$. La somma è $1.785714 = 1/0.56$, come dice l'@eq:symn-spheres.
:::

## Esercizi

::: solution exr:symn-charge
$p_y = my' + eBx$ è costante. Chiamala $eBx_0$, quindi $my' = -eB(x - x_0)$. L'equazione di Lagrange per $x$ è $mx'' = eBy'$. Insieme si ha $x'' = -(eB/m)^2(x - x_0)$. Quindi $x$ oscilla attorno a $x_0$, e $x_0$ è determinato dalla costante $p_y$.
:::

::: solution exr:symn-lifts
Tutte e quattro le applicazioni conservano $U = x^2y^2$. Per la @prop:symn-natural una simmetria deve essere anche un'isometria. Le prime tre sono lineari e ortogonali, quindi sono simmetrie. La quarta cambia la lunghezza di $(1, 0)$, quindi non lo è. Il potenziale non è costante su alcuna retta né su alcuna circonferenza del piano, eccetto sugli assi, quindi nessun gruppo a un parametro di isometrie del piano lo lascia invariato. Il teorema di Noether non dà alcun integrale dalle applicazioni di $Q$. (L'energia resta comunque costante.)

In dettaglio, un gruppo a un parametro di isometrie del piano è banale, oppure è fatto di traslazioni, oppure è fatto di rotazioni attorno a un punto. Le orbite delle traslazioni sono tutte rette di una stessa direzione, e quelle delle rotazioni sono tutte circonferenze attorno a un punto. Su una retta che non è un asse, $x^2y^2$ è un polinomio di grado $2$ o $4$ nel parametro, quindi non è costante. Non è costante nemmeno su una circonferenza, poiché nessuna circonferenza è contenuta nei due assi o in un'iperbole $xy = c$.
:::

::: solution exr:symn-screw-chart
$L = \frac12m(r'^2 + r^2\theta'^2 + z'^2) - f(r, \theta - z/\beta)$. Le applicazioni sono $(r, \theta + s, z + \beta s)$, con il generatore $(0, 1, \beta)$, quindi $I = mr^2\theta' + \beta mz'$.

Con $\theta' = w' + z'/\beta$,
$$ L = \tfrac12m\Bigl( r'^2 + r^2\bigl( w' + \tfrac1\beta z' \bigr)^2 + z'^2 \Bigr) - f(r, w) . $$
Quindi $z$ è ciclica. Il suo momento è $p_z = \frac{m}{\beta}r^2\theta' + mz' = I/\beta$, che non è il $mz'$ della vecchia carta. La simmetria sposta una sola coordinata nella nuova carta.
:::

::: solution exr:symn-polar
L'angolo è ciclico quando $\partial U/\partial\theta = 0$, cioè quando $U$ dipende solo da $r$. Per la forza peso $\frac{d}{dt}p_\theta = -\partial U/\partial\theta = -mgr\cos\theta = -mgx$. Questa è $xF_y - yF_x$ con $\mathbf{F} = (0, -mg)$, cioè il momento della forza peso rispetto all'origine.
:::

::: solution exr:symn-cyclic
Sia $q^1$ ciclica in una carta. Il campo $X = \partial/\partial q^1$ nella carta ha componenti $(1, 0, \dots, 0)$, che sono costanti. Quindi il primo membro dell'@eq:symn-infinitesimal è $\partial L/\partial q^1 = 0$ e $X$ lascia invariata $L$. Per il @thm:symn-noether, per il flusso locale $q^1 \mapsto q^1 + s$, la funzione $I_X = \partial L/\partial v^1 = p_1$ è costante lungo ogni moto nella carta.
:::

::: solution exr:symn-clairaut
Qui $L = \frac12m\lvert v\rvert^2$ e le rotazioni attorno all'asse sono isometrie della superficie. L'integrale è $mr^2\varphi'$, come nell'@ex:symn-shift-rotation. La componente della velocità lungo il parallelo è $r\varphi'$, ed è uguale a $\lvert v\rvert\cos\alpha$. Quindi $r\lvert v\rvert\cos\alpha$ è costante. Per l'energia, $\lvert v\rvert$ è anch'essa costante, quindi $r\cos\alpha$ è costante.

Un punto che parte lungo un parallelo ha $\cos\alpha = 1$ e $r = r_0$ (oppure $\cos\alpha = -1$, con lo stesso ragionamento). Quindi $r\cos\alpha = r_0$ a ogni istante, e $r = r_0/\cos\alpha \ge r_0$.
:::

::: solution exr:symn-so2
Una rotazione conserva $\lvert\mathbf{v}\rvert$ e il determinante $x_1v_2 - x_2v_1$, quindi conserva $L$. Con $\partial L/\partial\mathbf{v} = m\mathbf{v} + \frac12eB(-x_2, x_1)$ e $\xi_Q = \xi(-x_2, x_1)$,
$$ J = m(x_1v_2 - x_2v_1) + \tfrac12eB\lvert\mathbf{x}\rvert^2 . $$
$J$ è costante per il @thm:symn-momentum-map. Quindi il momento angolare $m(x_1v_2 - x_2v_1)$ varia al variare di $\lvert\mathbf{x}\rvert$. Per $eB \ne 0$ è costante solo sulle circonferenze centrate nell'origine e per il punto fermo.
:::

::: solution exr:symn-oscillator
Qui $U = x^{2n}/(2n)$ con $k = 2n$. Per $A > 0$ sia $x(t)$ il moto che parte da fermo in $x = 1$. È periodico, poiché $U$ ha il suo unico punto critico in $0$ ed è pari; chiama il suo periodo $T_1$. Per la @prop:symn-similarity con $c = A$, il moto $Ax(t/\lambda)$, $\lambda = A^{1 - n}$, parte da fermo in $A$. Quindi $T(A) = A^{1 - n}T_1$. Non dipende da $A$ esattamente per $n = 1$. Per $n = 2$ il periodo è proporzionale a $1/A$.
:::

::: solution exr:symn-virial
Deriva l'@eq:symn-homogeneous rispetto a $c$ in $c = 1$. Ottieni la relazione di Eulero $\sum_i \mathbf{x}_i \cdot \partial U/\partial\mathbf{x}_i = kU$. Sia $G = \sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i'$. Allora
$$ G' = \sum_i m_i\lvert\mathbf{x}_i'\rvert^2 + \sum_i \mathbf{x}_i \cdot m_i\mathbf{x}_i'' = 2T - \sum_i \mathbf{x}_i \cdot \frac{\partial U}{\partial\mathbf{x}_i} = 2T - kU . $$
Integra da $0$ a $\tau$ e dividi per $\tau$:
$$ 2\langle T\rangle_\tau - k\langle U\rangle_\tau = \frac{G(\tau) - G(0)}{\tau} . $$
Se $\lvert\mathbf{x}_i\rvert \le a$ e $\lvert\mathbf{x}_i'\rvert \le b$ per ogni $i$ e $t$, allora $\lvert G\rvert \le mab$ con $m = \sum_i m_i$. Quindi il secondo membro è al più $C/\tau$ con $C = 2mab$ e tende a $0$.

L'energia $E = T + U$ è costante, quindi $\langle U\rangle_\tau = E - \langle T\rangle_\tau$. Il primo membro è allora $(k + 2)\langle T\rangle_\tau - kE$. Per $k \ne -2$ ottieni $\langle T\rangle_\tau \to kE/(k + 2)$ e $\langle U\rangle_\tau \to E - kE/(k + 2) = 2E/(k + 2)$.
:::

::: solution exr:symn-spherical
Nell'@eq:lagm-spherical-l poni $\varphi' = \psi = c/(m\ell^2\sin^2\theta)$ e sottrai $c\psi$:
$$ R = \tfrac12m\ell^2\theta'^2 + \frac{c^2}{2m\ell^2\sin^2\theta} + mg\ell\cos\theta - \frac{c^2}{m\ell^2\sin^2\theta} . $$
Questa è l'@eq:symn-spherical-r. Il suo potenziale vale
$$ U_{\mathrm{eff}}'(\theta) = -\frac{c^2\cos\theta}{m\ell^2\sin^3\theta} + mg\ell\sin\theta . $$
È $0$ esattamente quando $\cos\theta > 0$ e $\sin^4\theta/\cos\theta = c^2/(m^2g\ell^3)$. Il primo membro cresce da $0$ a $\infty$ su $(0, \pi/2)$, quindi esiste esattamente un $\theta_0$ di questo tipo. Poiché $U_{\mathrm{eff}} \to \infty$ in $0$ e $\pi$, il valore minimo si trova lì.

La derivata seconda in $\theta_0$ è, con $c^2/(m\ell^2) = mg\ell\sin^4\theta_0/\cos\theta_0$,
$$ \frac{c^2}{m\ell^2}\Bigl( \frac{1}{\sin^2\theta_0} + \frac{3\cos^2\theta_0}{\sin^4\theta_0} \Bigr) + mg\ell\cos\theta_0 = mg\ell\,\frac{1 + 3\cos^2\theta_0}{\cos\theta_0} . $$
Intorno a $\theta_0$ l'equazione $m\ell^2\theta'' = -U_{\mathrm{eff}}'(\theta)$ ha parte lineare $\theta'' = -\nu^2(\theta - \theta_0)$ con il $\nu$ dato. Per $\theta_0$ piccolo si ha $\nu \approx 2\sqrt{g/\ell}$. Un piccolo moto è un'ellisse, e la distanza dal suo centro oscilla due volte in un giro.
:::

::: solution exr:symn-lean
Tutti e due gli enunciati sono in Mathlib. Il secondo sviluppa la parentesi di una parentesi, e poi la parentesi è il prodotto vettoriale per definizione.

```lean
example (a b c : Fin 3 → ℝ) :
    crossProduct a (crossProduct b c) + crossProduct b (crossProduct c a)
      + crossProduct c (crossProduct a b) = 0 := by
  exact jacobi_cross a b c

attribute [local instance] Cross.lieRing

example (a b c : Fin 3 → ℝ) :
    ⁅⁅a, b⁆, c⁆ = crossProduct a (crossProduct b c) - crossProduct b (crossProduct a c) := by
  rw [lie_lie]
  rfl
```

La seconda riga dice che $\widehat{\mathbf{a} \times \mathbf{b}} = \hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}}$, applicata a $\mathbf{c}$.
:::

::: solution exr:symn-three-bodies
Il test `TestThreeBodies` del pacchetto `examples/C8/noether` calcola questi valori.

| $h$ | errore di $\mathbf{M}$ | errore di $E$ |
| --- | --- | --- |
| $0.02$ | $8.83 \times 10^{-9}$ | $1.76 \times 10^{-8}$ |
| $0.01$ | $4.84 \times 10^{-10}$ | $1.21 \times 10^{-9}$ |
| $0.005$ | $2.86 \times 10^{-11}$ | $7.91 \times 10^{-11}$ |

Gli errori di $\mathbf{P}$ e $\mathbf{K}$ restano sotto $10^{-12}$ per ogni passo, perché questi integrali sono lineari nello stato. Gli altri due diminuiscono dei fattori $18.2$ e $16.9$ per $\mathbf{M}$, e $14.6$ e $15.3$ per $E$. Sono valori vicini a $2^4 = 16$. Non aspettarti questo fattore su ogni intervallo. Per $0 \le t \le 10$ l'errore di $\mathbf{M}$ diminuisce di un fattore $28.3$ dal primo passo al secondo, quindi lì $h$ non è ancora abbastanza piccolo da mostrare l'ordine.
:::

::: solution exr:symn-noether
Lungo un moto $\frac{d}{dt}\frac{\partial L}{\partial v^i} = \frac{\partial L}{\partial q^i}$. Quindi la regola del prodotto e l'@eq:symn-quasi danno
$$ \frac{d}{dt}\sum_i \frac{\partial L}{\partial v^i}X^i = \sum_i \Bigl( \frac{\partial L}{\partial q^i}X^i + \frac{\partial L}{\partial v^i}\frac{d}{dt}X^i \Bigr) = \frac{d}{dt}f(q(t), t) . $$
Quindi $\sum_i \frac{\partial L}{\partial v^i}X^i - f$ ha derivata $0$ in ogni carta. Per l'@eq:symn-fiber non dipende dalla carta, quindi è costante lungo tutto il moto.

Se $X$ non dipende da $t$, allora $\frac{d}{dt}X^i = \sum_j \frac{\partial X^i}{\partial q^j}(q^j)'$. Se $X$ conserva $L$, l'@eq:symn-infinitesimal è l'@eq:symn-quasi con $f = 0$. Quindi $I_X$ è costante.

Per il peso e $X = \mathbf{e}_3$ il primo membro dell'@eq:symn-quasi è $\partial L/\partial z = -mg = \frac{d}{dt}(-mgt)$. Quindi $f = -mgt$, e l'integrale è $mz' + mgt$. Le traslazioni lungo $z$ non conservano $L$, ma la cambiano di una derivata rispetto al tempo.
:::

::: solution exr:symn-equivariance
Per $\zeta \in \mathfrak{g}$ la curva $s \mapsto g\exp(s\zeta)g^{-1}$ è un sottogruppo a un parametro con derivata $\mathrm{Ad}_g\zeta$ in $0$. Per il @thm:lgp-exponential è $\exp(s\,\mathrm{Ad}_g\zeta)$. Quindi
$$ \Phi_g(\exp(s\zeta) \cdot p) = g\exp(s\zeta)g^{-1} \cdot (g \cdot p) = \exp(s\,\mathrm{Ad}_g\zeta) \cdot (g \cdot p) . $$
La derivata in $s = 0$ è $d(\Phi_g)_p(\zeta_Q(p)) = (\mathrm{Ad}_g\zeta)_Q(g \cdot p)$. Poni $\zeta = \mathrm{Ad}_{g^{-1}}\xi$. Poiché $\mathrm{Ad}_g\mathrm{Ad}_{g^{-1}}$ è la derivata dell'identità, $\mathrm{Ad}_g\zeta = \xi$, e questa è la prima affermazione.

Poiché $\Phi_g$ è una simmetria e $d(\Phi_g)_p$ è lineare,
$$ L\bigl( g \cdot p, d(\Phi_g)_p(v) + s\,d(\Phi_g)_p(w) \bigr) = L(p, v + sw) , \qquad v, w \in T_pQ . $$
La derivata in $s = 0$ è
$$ \Bigl\langle\frac{\partial L}{\partial v}(g \cdot (p, v)), d(\Phi_g)_p(w)\Bigr\rangle = \Bigl\langle\frac{\partial L}{\partial v}(p, v), w\Bigr\rangle . $$
Prendi $w = (\mathrm{Ad}_{g^{-1}}\xi)_Q(p)$. Per la prima affermazione il primo membro è $\langle\frac{\partial L}{\partial v}(g \cdot (p, v)), \xi_Q(g \cdot p)\rangle = \langle J(g \cdot (p, v)), \xi\rangle$. Il secondo membro è $\langle J(p, v), \mathrm{Ad}_{g^{-1}}\xi\rangle$.
:::

::: solution exr:symn-ten-integrals
Parte 1. Per prima cosa, $Q$ è connesso. Siano $\mathbf{x}, \mathbf{y} \in Q$. Per una coppia $i < j$ sia $\mathbf{d} = \mathbf{x}_i - \mathbf{x}_j \ne \mathbf{0}$. Il segmento da $\mathbf{x}$ a $\mathbf{z}$ ha un urto tra $i$ e $j$ solo se $\mathbf{z}_i - \mathbf{z}_j$ sta sulla semiretta $\{-s\mathbf{d} : s \ge 0\}$. Lo stesso vale per $\mathbf{y}$. Le condizioni «$\mathbf{z}_i - \mathbf{z}_j$ sta su una di due semirette» sono in numero finito e definiscono insiemi chiusi senza punti interni, e nemmeno la loro unione ne ha. Quindi puoi scegliere $\mathbf{z}$ fuori da tutti, e il cammino da $\mathbf{x}$ a $\mathbf{z}$ a $\mathbf{y}$ resta in $Q$.

Per $g = (R, \mathbf{b})$ scrivi $g\mathbf{x} = (R\mathbf{x}_i + \mathbf{b})_i$. Per la @prop:nwtn-galilean-invariance, $\mathbf{F}_i(g\mathbf{x}) = R\mathbf{F}_i(\mathbf{x})$. Quindi la funzione $U(g\mathbf{x})$ ha gradiente $R^{\mathsf T}\frac{\partial U}{\partial\mathbf{x}_i}(g\mathbf{x}) = \frac{\partial U}{\partial\mathbf{x}_i}(\mathbf{x})$. Poiché $Q$ è connesso, $U(g\mathbf{x}) - U(\mathbf{x}) = c(g)$ è una costante. Da $U(gg'\mathbf{x}) - U(\mathbf{x}) = [U(gg'\mathbf{x}) - U(g'\mathbf{x})] + [U(g'\mathbf{x}) - U(\mathbf{x})]$ si ottiene $c(gg') = c(g) + c(g')$. Quindi $c(g^{-1}) = -c(g)$ e $c(ghg^{-1}) = c(h)$.

Per una traslazione $h = (I, \mathbf{b})$ scegli una rotazione $R$ di $180$ gradi attorno a un asse ortogonale a $\mathbf{b}$. Allora $RhR^{-1}$ è la traslazione di $R\mathbf{b} = -\mathbf{b}$, cioè $h^{-1}$. Quindi $c(h) = -c(h)$ e $c(h) = 0$. Per una rotazione $R$ prendi le potenze $R^n$. Allora $c(R^n) = nc(R)$. Ma $c$ è continua sul gruppo compatto $SO(3)$, quindi lì è limitata, e $c(R) = 0$. Poiché $(R, \mathbf{b})$ è una rotazione seguita da una traslazione, $c = 0$.

Parte 2. La $U$ abbia la proprietà. Le traslazioni di $s\mathbf{b}$ e le rotazioni attorno a ogni asse conservano $Q$ e $L = T - U$. Per l'@ex:symn-shift-rotation, $\mathbf{P} \cdot \mathbf{b}$ e $\mathbf{M} \cdot \mathbf{n}$ sono costanti per ogni $\mathbf{b}$ e ogni $\mathbf{n}$. La $L$ non dipende da $t$, quindi $E = T + U$ è costante per il @thm:lagm-energy.

Parte 3. Si ha $m\mathbf{X}' = \mathbf{P}$ e $\mathbf{P}' = \mathbf{0}$. Quindi $\mathbf{K}' = \mathbf{P} - \mathbf{P} - t\mathbf{P}' = \mathbf{0}$, e il valore in $t = 0$ è $m\mathbf{X}(0)$.
:::

::: solution exr:symn-boost
Le nuove velocità sono $\mathbf{x}_i' + s\mathbf{u}$. L'energia potenziale non cambia, perché in ogni istante tutti i punti si spostano dello stesso vettore $st\mathbf{u}$. L'energia cinetica cambia di
$$ \sum_i m_i\bigl( s\,\mathbf{x}_i' \cdot \mathbf{u} + \tfrac12s^2\lvert\mathbf{u}\rvert^2 \bigr) = s\,m\mathbf{X}' \cdot \mathbf{u} + \tfrac12s^2m\lvert\mathbf{u}\rvert^2 , $$
che è la derivata rispetto al tempo nell'@eq:symn-boost.

Ora prendi $X = (t\mathbf{u}, \dots, t\mathbf{u})$ nella @prop:symn-up-to-derivative. La derivata di $U(\mathbf{x}_i + s\mathbf{u}) = U(\mathbf{x}_i)$ in $s = 0$ è $\sum_i \frac{\partial U}{\partial\mathbf{x}_i} \cdot \mathbf{u} = 0$. Quindi il primo membro dell'@eq:symn-quasi è $\sum_i m_i\mathbf{x}_i' \cdot \mathbf{u} = \frac{d}{dt}(m\mathbf{X} \cdot \mathbf{u})$, e $f = m\mathbf{X} \cdot \mathbf{u}$. L'integrale è $\sum_i m_i\mathbf{x}_i' \cdot t\mathbf{u} - m\mathbf{X} \cdot \mathbf{u} = (t\mathbf{P} - m\mathbf{X}) \cdot \mathbf{u} = -\mathbf{K} \cdot \mathbf{u}$.
:::

::: solution exr:symn-noether1918
1. Ogni $X_a$ conserva $L$, quindi la parentesi nell'@eq:symn-identity è $0$, e $\sum_i \mathcal{E}_iX_a^i = \frac{d}{dt}I_{X_a}$ lungo ogni curva. Noether chiama divergenza un'espressione di questo tipo. In una variabile è una derivata. Su un moto il primo membro è $0$, e questo è il @thm:symn-noether.
2. $\hat{L}(q, t, \kappa w, \kappa u) = L(q, \frac{\kappa w}{\kappa u}, t)\kappa u = \kappa\hat{L}(q, t, w, u)$. Sia $\tau = \phi(\sigma)$ con $\phi' > 0$. Le velocità in $\sigma$ sono $\phi'$ volte quelle in $\tau$, quindi $\hat{L}$ prende il fattore $\phi'(\sigma)$. Poiché $d\tau = \phi'(\sigma)\,d\sigma$, i due integrali sono uguali. Questo gruppo dipende da una funzione arbitraria $\phi$.
3. Sia $\hat{E} = \sum_i w^i\frac{\partial\hat{L}}{\partial w^i} + u\frac{\partial\hat{L}}{\partial u} - \hat{L}$ la funzione energia di $\hat{L}$. La derivata della parte 2 rispetto a $\kappa$ in $\kappa = 1$ dice che $\hat{E} = 0$ in ogni stato. D'altra parte, la regola del prodotto e la regola della catena danno lungo ogni curva
$$ \frac{d\hat{E}}{d\tau} = \sum_i w^i\hat{\mathcal{E}}_i + u\hat{\mathcal{E}}_t , $$
perché $\hat{L}$ non dipende da $\tau$ e i termini con $dw^i/d\tau$ e $du/d\tau$ si cancellano. Quindi il secondo membro è $0$. Le $n + 1$ equazioni di $\hat{L}$ soddisfano un'identità, e per questo l'equazione per $t$ non aggiunge nulla di nuovo.
4. Scrivi $y = (w, u)$. La relazione $\sum_j y^j\,\partial\hat{L}/\partial y^j = \hat{L}$ vale per ogni $y$ con $u > 0$. La sua derivata rispetto a $y^i$ è $\sum_j y^j\,\partial^2\hat{L}/\partial y^i\partial y^j = 0$. Quindi la matrice manda il vettore $y \ne 0$ in $0$.
:::

::: solution exr:symn-jacobi
1. Nel riferimento rotante le forze dei due corpi vengono dal potenziale $-(1 - \mu)/r_1 - \mu/r_2$ per una massa unitaria, che non dipende da $t$. Per l'@eq:lagm-frame-energy con $\Omega = 1$ e $y_3 = 0$ la funzione energia è $\frac12\lvert\mathbf{y}'\rvert^2 + V(\mathbf{y})$, e il @thm:lagm-energy dice che è costante. Per l'@eq:symn-turning è $E - M_z$ nel riferimento fermo.
2. Le equazioni nel riferimento sono $\mathbf{y}'' + 2\mathbf{e}_3 \times \mathbf{y}' = -\nabla V$, quindi i punti di equilibrio sono i punti critici di $V$. Sia $S = (1 - \mu)/r_1^3 + \mu/r_2^3$. Allora
$$ \frac{\partial V}{\partial y_2} = y_2(S - 1) , \qquad \frac{\partial V}{\partial y_1} = y_1(S - 1) + \mu(1 - \mu)\Bigl( \frac{1}{r_1^3} - \frac{1}{r_2^3} \Bigr) . $$
Se $y_2 \ne 0$, la prima dà $S = 1$, la seconda $r_1 = r_2$, e allora $S = 1/r_1^3 = 1$ dà $r_1 = 1$. Ci sono due punti di questo tipo, $(\frac12 - \mu, \pm\frac12\sqrt3)$. Formano triangoli equilateri con i due corpi.
3. Sulla retta $y_2 = 0$ la prima equazione è soddisfatta. La funzione $V(y_1, 0)$ ha derivata seconda
$$ -\frac{2(1 - \mu)}{r_1^3} - \frac{2\mu}{r_2^3} - 1 < 0 . $$
Quindi $\partial V/\partial y_1$ è strettamente decrescente su ognuno dei tre intervalli. Tende a $+\infty$ all'estremo sinistro di ogni intervallo e a $-\infty$ all'estremo destro. Quindi ha esattamente uno zero in ognuno.
4. La bisezione trova gli zeri. `effectiveGradient` restituisce le due derivate di $V$.

```go file=examples/C8/noether/noether.go region=equilibria
root := func(lo, hi float64) float64 { // V' falls from +inf to -inf
    for i := 0; i < 200; i++ {
        mid := (lo + hi) / 2
        if g, _ := effectiveGradient(mu, mid, 0); g > 0 {
            lo = mid
        } else {
            hi = mid
        }
    }
    return (lo + hi) / 2
}
h := math.Sqrt(3) / 2
return [5][2]float64{
    {root(-mu, 1-mu), 0}, {root(1-mu, 3), 0}, {root(-3, -mu), 0},
    {0.5 - mu, h}, {0.5 - mu, -h},
}
```

Gli zeri stanno in $(-3, 3)$, perché $\lvert\partial V/\partial y_1 + y_1\rvert \le 1$ dove $r_1 \ge 1$ e $r_2 \ge 1$. Per $\mu = 0.01$:

| $y_1$ | $y_2$ | $V$ |
| --- | --- | --- |
| $0.848079$ | $0$ | $-1.583821$ |
| $1.146765$ | $0$ | $-1.577160$ |
| $-1.004167$ | $0$ | $-1.504999$ |
| $0.49$ | $\pm0.866025$ | $-1.495050$ |
:::
