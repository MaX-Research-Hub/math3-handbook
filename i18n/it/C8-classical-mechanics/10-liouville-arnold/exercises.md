---
title: Esercizi
source: content/C8-classical-mechanics/10-liouville-arnold/exercises.md
source_hash: "31993953"
translator: agent
reviewed_by: ""
---

::: exercise exr:larn-two-oscillators {level=1}
Sia $H = \frac12(p_1^2 + p_2^2) + \frac12(q^1)^2 + 2(q^2)^2$. Trova due integrali in involuzione e trova tutti i punti in cui sono dipendenti. Descrivi l'insieme di livello $M_f$ per $f_1 > 0$ e $f_2 = 0$.
:::

::: exercise exr:larn-oscillator-action {level=1}
Trova l'azione $I(E)$ e il periodo dell'oscillatore $H = p^2/(2m) + \frac12m\nu^2q^2$. Poi trova le azioni e $E(I)$ per $n$ oscillatori non accoppiati.
:::

::: exercise exr:larn-closed-orbits {level=1}
Un moto su $T^2$ ha $\nu = (1, \frac12)$. Mostra direttamente che è periodico e trova il suo periodo. Quanti giri completi fa ogni angolo? Trova gli angoli $\varphi' = A\varphi$ per cui $\nu' = (\frac12, 0)$.
:::

::: exercise exr:larn-central-involution {level=1}
Sia $H = \frac1{2m}(p_1^2 + p_2^2) + U(r)$ nel piano, nelle coordinate $(q^1, q^2, p_1, p_2)$, e sia $M_z = q^1p_2 - q^2p_1$. Calcola $\{M_z, H\}$ dalle derivate parziali e mostra che è $0$.
:::

::: exercise exr:larn-commuting {level=2}
Dimostra la @prop:larn-commuting.
:::

::: exercise exr:larn-open-orbit {level=2}
Dimostra il @lem:larn-open-orbit. Indica esattamente dove usi che $Y$ è connessa e dove usi $\dim Y = n$.
:::

::: exercise exr:larn-lagrangian {level=2}
Dimostra la @prop:larn-lagrangian.
:::

::: exercise exr:larn-period {level=2}
Dimostra il @cor:larn-period in due modi: dal @lem:larn-actions-independent e dal @thm:larn-action-angle.
:::

::: exercise exr:larn-separatrix {level=2}
Calcola l'area dentro la separatrice del pendolo $H = \frac12p^2 - \nu^2\cos q$, e la sua azione. Confrontala con $E/\nu$, l'azione dell'oscillatore lineare con la stessa frequenza nel punto più basso, per l'energia $2\nu^2$ sopra il minimo.
:::

::: exercise exr:larn-central-actions {level=2}
Sia $U = -k/r + c/r^2$ nel piano con $k > 0$, e sia $M > 0$, $M^2 + 2mc > 0$. Usa la @prop:larn-kepler-degenerate per mostrare che
$$ I_r = k\sqrt{\frac m{-2E}} - \sqrt{M^2 + 2mc} . $$
Trova $E(I_r, I_\theta)$ e $\nu_\theta/\nu_r$. Mostra che il sistema è non degenere se $c \ne 0$.
:::

::: exercise exr:larn-discrete-second {level=3}
Trova una seconda prova della @prop:larn-discrete-subgroups senza proiezione. Siano $u_1, \dots, u_d \in \Gamma$ indipendenti, con $d$ il più grande possibile. Per ogni $j$ prendi gli elementi $\sum_{i \le j}c_iu_i$ di $\Gamma$ con $c_1, \dots, c_{j - 1} \in [0, 1]$ e $c_j \in (0, 1]$. Scegli uno con $c_j$ più piccolo e chiamalo $v_j$.
:::

::: exercise exr:larn-tori-second {level=3}
Trova una seconda prova del @thm:larn-tori con le forme differenziali. Siano $\alpha^1, \dots, \alpha^n$ le $1$-forme su $Y$ con $\alpha^i(X_j) = \delta_{ij}$. Mostra che sono chiuse. Mostra che $x \mapsto \int_{x_0}^x(\alpha^1, \dots, \alpha^n)$ è un'applicazione ben definita $Y \to \mathbb{R}^n/\Gamma$ e che è inversa dell'applicazione dell'orbita.
:::

::: exercise exr:larn-two-degrees {level=3}
Sia $n = 2$. Trova una seconda prova delle affermazioni 1 e 2 del @thm:larn-liouville-arnold con le Sezioni dalla 10.2 alla 10.4, senza la @prop:larn-discrete-subgroups e il @thm:larn-tori. Prendi un vettore $v \ne 0$ di $\Gamma$ di norma minima, la curva chiusa $C = \{g^{sv}(x_0)\}$, e un vettore $w$ indipendente da $v$. Segui i punti di $C$ lungo il flusso $g^{rw}$ finché non tornano su $C$ per la prima volta.
:::

::: exercise exr:larn-action-angle-one {level=3}
Dimostra il @thm:larn-action-angle per $n = 1$ senza i lemmi della Sezione 10.6. Parti da una curva $\sigma(E)$ trasversale ai livelli, e usa il tempo $t$ lungo questa curva e $E$ come coordinate. Mostra che $\omega = dt \wedge dE$. Poi trova $\varphi$ e $I$.
:::

::: exercise exr:larn-top {level=3}
Mostra che la trottola di Lagrange è un sistema integrabile di Liouville. Usa gli angoli di Eulero dove $0 < \theta < \pi$, e la continuità altrove. Poi mostra che $dM_3 = dM_z$ negli stati della trottola addormentata.
:::

::: exercise exr:larn-delaunay {level=3}
Per la @prop:hjac-delaunay, su un insieme aperto di stati del problema di Keplero esistono coordinate $(\ell, g, h, \Lambda, M, M_3)$ con angoli $\ell, g, h$ modulo $2\pi$, con $\omega = d\ell \wedge d\Lambda + dg \wedge dM + dh \wedge dM_3$ e $H = -mk^2/(2\Lambda^2)$. I valori di $(\Lambda, M, M_3)$ riempiono l'insieme $\lvert M_3\rvert < M < \Lambda$. Mostra che si tratta di variabili azione-angolo. Trova l'applicazione delle frequenze, tutte le risonanze $z$, e i più piccoli insiemi chiusi sui tori che contengono un'orbita. Mostra che $\Lambda$, $M$ e $M_3$ sono gli integrali $\frac1{2\pi}\oint\lambda$, a meno di costanti.
:::

::: exercise exr:larn-liouville-note {level=4 source=liouville1855}
Questo è il teorema della nota di Liouville, per $H$ che non dipende da $t$. Siano $F_1, \dots, F_n$ integrali in involuzione di $H = E(F_1, \dots, F_n)$ con $\det(\partial F_i/\partial p_j) \ne 0$ vicino a un punto di $T^*Q$. (a) Mostra che vicino a questo punto l'equazione $F = a$ si può risolvere rispetto a $p_i = w_i(q, a)$, e che $\sum_iw_i\,dq^i$ è esatta per $a$ fisso. (b) Sia $S(t, q, a)$ con $dS = \sum_iw_i\,dq^i - E(a)\,dt$ per $a$ fisso, liscia in $a$. Mostra che $\partial S/\partial a_j$ è costante lungo ogni moto. (c) Mostra che le equazioni $\partial S/\partial a_j = b_j$ determinano $q(t)$ vicino al punto.
:::

::: exercise exr:larn-ellipsoid {level=4 source=jacobi1866}
Siano $0 < a_1 < a_2 < a_3$, $B = \operatorname{diag}(1/a_1, 1/a_2, 1/a_3)$, e sia $\mathcal{E}$ l'ellissoide $\langle Bx, x\rangle = 1$ in $\mathbb{R}^3$. Una massa unitaria libera su $\mathcal{E}$ si muove lungo geodetiche. (a) Mostra che $x'' = -\mu Bx$ e trova $\mu$. (b) Mostra che $J = \langle Bx, Bx\rangle\langle Bx', x'\rangle$ è costante lungo il moto. (c) Mostra che il sistema è integrabile di Liouville. Come sono fatte le componenti regolari degli insiemi di livello?
:::

::: exercise exr:larn-compute-period {level=2 compute=true}
Calcola $K(1/\sqrt2)$ con l'@alg:larn-agm e il periodo del pendolo con ampiezza $\pi/2$. Poi calcola lo stesso periodo con l'@alg:larn-action e l'@alg:larn-frequency con $h = 10^{-2}, 10^{-3}, 10^{-4}$. Come dipende l'errore da $h$?
:::

::: exercise exr:larn-lean {level=2 lean=true}
Un sottogruppo discreto di $\mathbb{R}$ è ciclico (@prop:larn-discrete-subgroups con $n = 1$). Dimostra in Lean che un sottogruppo di $\mathbb{R}$ che non è ciclico è denso. Cerca `AddSubgroup.dense_or_isCyclic` in Mathlib.

```lean
example (G : AddSubgroup ℝ) (h : ¬ IsAddCyclic G) : Dense (G : Set ℝ) := by
  sorry
```
:::
