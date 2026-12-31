---
title: Esercizi
source: content/G8-riemannian-geometry/07-second-variation/exercises.md
source_hash: "9c41cb61"
translator: agent
reviewed_by: ""
---

::: exercise exr:svar-length-four {level=1}
Un arco di lunghezza $4$ su $S^2$ viene spinto di $0.1 \sin\frac{\pi t}{4}$. Calcola la variazione della sua lunghezza fino a $O(\varepsilon^4)$ e confrontala con la lunghezza esatta $3.996175$.
:::

::: exercise exr:svar-sphere-radius {level=1}
Confronta la limitazione del @thm:svar-bonnet-myers con il diametro della sfera di raggio $r$ in $\mathbb{R}^{n+1}$.
:::

::: exercise exr:svar-index-seven {level=1}
Qual è l'indice di una geodetica di lunghezza $7$ su $S^4$? Da quale lunghezza in poi l'indice è almeno $10$?
:::

::: exercise exr:svar-which {level=1}
Quale tra $S^1 \times S^3$, $S^2 \times S^2$ e $T^3$ ha una metrica con $\operatorname{Ric} > 0$?
:::

::: exercise exr:svar-surface {level=2}
Sia $\gamma$ una geodetica di velocità unitaria e di lunghezza $L$ su una superficie, $E$ un campo unitario parallelo lungo $\gamma$, $E \perp \gamma'$, e $V = fE$ con $f(0) = f(L) = 0$.

1. Dimostra che la variazione seconda della lunghezza è $\int_0^L (f'^2 - Kf^2) \, dt$.
2. L'equatore dello sferoide con semiassi $1, 1, c$ ha $K = \frac{1}{c^2}$. Fino a quale lunghezza un suo arco è minimo tra le curve vicine? Per quali valori di $c$ il semiequatore non è minimo?
:::

::: exercise exr:svar-cut-examples {level=2}
Trova $\operatorname{Cut}(p)$ per il cilindro $S^1 \times \mathbb{R}$ e per $\mathbb{R}P^2$. Che cos'è $M \setminus \operatorname{Cut}(p)$ in ogni caso?
:::

::: exercise exr:svar-cut-symmetric {level=2}
Sia $M$ completa e connessa, e sia $q$ il punto di taglio di $p$ lungo $\gamma$. Dimostra che $p$ è il punto di taglio di $q$ lungo la geodetica inversa.
:::

::: exercise exr:svar-quotients {level=2}
Sia $\Gamma \ne \{1\}$ un gruppo finito di isometrie di $S^n$, $n \ge 2$, in cui solo $1$ ha punti fissi. Dimostra che $\operatorname{diam}(S^n/\Gamma) < \pi$. Quindi $S^n/\Gamma$ non raggiunge la limitazione del @thm:svar-bonnet-myers.
:::

::: exercise exr:svar-two-closed {level=2}
Dimostra che due geodetiche chiuse su una superficie compatta connessa con $K > 0$ hanno un punto in comune. Possono incontrare se stesse, quindi il @thm:svar-frankel non si applica direttamente.
:::

::: exercise exr:svar-ricci-decay {level=3}
Sia $M$ completa e connessa, $n \ge 2$, $p \in M$, $c > \frac14$ e $r_0 > 0$. Supponi che $\operatorname{Ric}(v, v) \ge (n - 1) \frac{c}{r^2} |v|^2$ in ogni punto alla distanza $r \ge r_0$ da $p$. Dimostra che $M$ è compatta. Usa la funzione $f(t) = \sqrt{t} \sin(\alpha \log\frac{t}{a})$ su una semiretta. Mostra con l'@ex:svar-paraboloid che $c = \frac14$ non basta.
:::

::: exercise exr:svar-weinstein {level=3}
Sia $M$ compatta, connessa e orientata, di dimensione pari, con curvatura sezionale positiva. Sia $\varphi$ un'isometria di $M$ che conserva l'orientamento. Dimostra che $\varphi$ ha un punto fisso (Weinstein). Deduci la parte 1 del @thm:svar-synge.
:::

::: exercise exr:svar-minimal {level=3}
Un'ipersuperficie è *minima* se il suo vettore curvatura media è $0$. Sia $M$ compatta e connessa con $\operatorname{Ric}(v, v) > 0$ per $v \ne 0$. Dimostra che due ipersuperfici minime compatte di $M$, non vuote, hanno un punto in comune.
:::

::: exercise exr:svar-cpn-index {level=3}
Usa l'@ex:jac-cpn per determinare tutti i punti coniugati lungo una geodetica di $\mathbb{C}P^2$ con le loro molteplicità. Determina l'indice per le lunghezze $2$ e $4$ e una formula per ogni lunghezza.
:::

::: exercise exr:svar-cut-topology {level=3}
Sia $M$ compatta e connessa, $n \ge 2$ e $p \in M$.

1. Dimostra che $\operatorname{Cut}(p)$ è connesso.
2. Dimostra che $\operatorname{Cut}(p)$ è un retratto di deformazione di $M \setminus \{p\}$. Quindi i due spazi hanno lo stesso tipo di omotopia.
3. Supponi che $\operatorname{Cut}(p)$ sia un punto. Dimostra che $M$ è omeomorfa a $S^n$.
:::

::: exercise exr:svar-myers-ricci {level=4 source=myers1941}
Myers sostituì una limitazione per $K$ con una per $\operatorname{Ric}$. Sia $M$ completa e connessa, $n \ge 2$, $k > 0$.

1. Dimostra che $K \ge k$ implica l'@eq:svar-ric-bound, e che il viceversa è falso.
2. Supponi che $\operatorname{Ric}(\gamma', \gamma') \ge (n - 1)k$ solo lungo le geodetiche $\gamma$ di velocità unitaria da un punto $p$. Dimostra che $M$ è compatta, con $\operatorname{diam} M \le 2\pi/\sqrt{k}$.
3. Supponi che $\int_0^\infty \operatorname{Ric}(\gamma', \gamma') \, dt = \infty$ per ogni geodetica $\gamma$ di velocità unitaria da un punto $p$. Dimostra che $M$ è compatta. Usa la traccia dell'@eq:jac-radial.
:::

::: exercise exr:svar-negative-closed {level=4 source=synge1936}
Per una geodetica chiusa di periodo $L$ usa $I$ sui campi normali $V$ con $V(L) = V(0)$ e definisci l'indice con essi. Sia $M$ una superficie compatta connessa.

1. Sia $K < 0$. Dimostra che ogni classe di omotopia libera di lacci non banale contiene esattamente una geodetica chiusa, a meno di traslazione del parametro. Per due geodetiche chiuse nella stessa classe, sollevale al rivestimento universale, unisci $\tilde\gamma_0(u)$ e $\tilde\gamma_1(u)$ con una geodetica e studia la sua energia come funzione di $u$.
2. Sia $K < 0$. Dimostra che ogni geodetica chiusa ha indice $0$.
3. Sia $K > 0$ e sia $M$ orientata. Dimostra che nessuna geodetica chiusa ha indice $0$.
:::

::: exercise exr:svar-ellipsoid-index {level=2 compute=true}
Prendi l'ellissoide e il punto della @sec:svar-computing, e le dieci direzioni $\frac{2\pi i}{10}$. Per ognuna determina per bisezione la lunghezza alla quale la matrice di $I$ con $200$ pezzi ha il primo autovalore negativo. Confrontala con la distanza dal primo punto coniugato.
:::

::: exercise exr:svar-lean {level=2 lean=true}
Dimostra in Lean che l'ultima espressione dell'@eq:svar-myers-sum è negativa per $L > \pi/\sqrt{k}$. Ometti il fattore $n - 1$.

```lean
example (L k : ℝ) (hk : 0 < k) (hL : Real.pi / Real.sqrt k < L) :
    L * (Real.pi ^ 2 / L ^ 2 - k) / 2 < 0 := by
  sorry
```
:::
