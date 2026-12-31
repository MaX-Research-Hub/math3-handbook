---
title: Soluzioni
source: content/G6-riemann-surfaces/04-hodge-decomposition/solutions.md
source_hash: "774a3d07"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hodg-examples
1. Tutti gli angoli diventano un unico vertice $q$, poiché un lato di lunghezza $1$ non viene tagliato in nessun altro punto. Ognuno dei $3$ quadrati ha $4$ lati, incollati a coppie, quindi ci sono $6$ spigoli. Allora $\chi = 1 - 6 + 3 = -2$ e $g = 2$.
2. $2g - 2 = 2$. La forma $dz$ non ha zeri al di fuori di $q$ e ha uno zero di ordine $2$ in $q$.
3. $J(\varphi) = \int_{-1}^1 x^2 / 4 \, dx = 1/6$. Per $\varepsilon = 0.1$ la maggiorazione dà $0.1 / (2 \arctan 10) \approx 0.034$.
:::

::: answer chk:hodg-harmonic
1. Per l'@eq:hodg-harmonic-chart: $x \, dx - y \, dy$ è armonica, poiché $P_y = Q_x = 0$ e $P_x = 1 = - Q_y$. La forma $x \, dy$ non è chiusa. La forma $y \, dx + x \, dy = d(xy)$ è armonica.
2. $dx = \frac{1}{2} dz + \overline{\frac{1}{2} dz}$, quindi $\alpha = \beta = \frac{1}{2} dz$.
3. In coordinate polari $\omega = dr/r$ e $\star \omega = d\theta$. Quindi $\omega^{1, 0} = \frac{1}{2} (dr/r + i \, d\theta) = \frac{1}{2} \, dz/z$.
:::

::: answer chk:hodg-l2
1. Il quadrato della norma di $f \, dz$ è $2 \int |f|^2 \, dA$. È infinito per $dx$ e per $dz/z$. Per $dz/z^2$ è $4 \pi \int_1^\infty r^{-3} \, dr = 2 \pi$. Per $e^{-|z|^2} dz$ è anch'esso finito.
2. La parte in $E$ è $\cos 2 \pi x \, dx = d(\sin(2 \pi x) / 2 \pi)$. La parte in $E^\star$ è $\cos 2 \pi y \, dx = \star dg$ con $g = - \sin(2 \pi y) / 2 \pi$. La parte armonica è $dx$.
3. Un sottospazio contiene il punto medio $\frac{1}{2} (k_n + k_m)$ e i punti $k + c k'$. La chiusura dà $k \in K$ per il limite.
:::

::: answer chk:hodg-weyl
1. Allora segue solo $\partial_u P_\varepsilon + \partial_v Q_\varepsilon = 0$. Le medie possono non essere armoniche, e $\xi$ può non essere liscia.
2. Il teorema del valore medio riguarda le circonferenze. Il peso deve essere costante su ogni circonferenza centrata in $w$ per dare l'@eq:hodg-reproduce.
3. $u(0) = \int_0^\infty s \log s \; \kappa(s) \, ds$. Per $0 < s < 1$ il fattore $\log s$ è negativo, quindi $u(0) < 0$.
:::

::: answer chk:hodg-decomposition
1. $\cos 2 \pi x \, dx$ è esatta, quindi $h = dx + 2 \, dy$, con norma $\sqrt{5}$.
2. Su $\mathbb{D}$ ogni forma chiusa è esatta, quindi c'è una sola classe. Contiene i differenziali armonici $0$ e $dz$. Per $\mathbb{P}^1$ valgono tutte e tre le parti con $g = 0$, e tutti gli spazi in esse sono $0$.
3. Un cubo ha $8$ vertici, $12$ spigoli e $6$ facce quadrate, quindi la dimensione è $12 - 7 - 5 = 0$.
:::

::: answer chk:hodg-singularities
1. Vicino a $p$ la forma $\theta$ ha tipo $(1, 0)$, quindi $i \star \theta = \theta$ e $\eta = 0$ lì.
2. $d(z^{-2}) = - 2 \, dz/z^3$. Il multiplo $- \frac{1}{2} \sigma$ ha parte principale $dz/z^3$.
3. $\frac{dz}{z} + \frac{dz}{z - 1}$. Con $w = 1/z$ ottieni $- \frac{dw}{w} - \frac{dw}{w (1 - w)}$, con residuo $-2$ in $w = 0$.
:::

::: answer chk:hodg-functions
1. $V$ ha base $1$, $\wp$, $\wp'$. Da una funzione in $V$ si sottraggono multipli di $\wp'$ e $\wp$ per eliminare i poli di ordine $3$ e $2$. Il resto ha un polo di ordine al più $1$ in un punto, quindi è costante. La dimensione è $3 = 3 + 1 - 1$, con uguaglianza nell'@eq:hodg-riemann-inequality.
2. $x^2$ ha un polo di ordine $4$ e $y$ uno di ordine $5$. Quindi $x^2/y$ ha uno zero semplice in $\infty$.
3. $|\nabla u|^2 = |n z^{n-1}|^2$, quindi $E(u) = 2 \pi n^2 \int_0^1 r^{2n - 1} \, dr = \pi n$.
:::

## Esercizi

::: solution exr:hodg-torus-forms
1. I coefficienti sono costanti, quindi $d(dx) = d(dy) = 0$. Inoltre $\star dx = dy$ e $\star dy = - dx$ sono chiuse.
2. Con $dx = \frac{1}{2} (dz + d\bar z)$ e $dy = \frac{1}{2i} (dz - d\bar z)$ ottieni $\omega^{1, 0} = \frac{1}{2} (a - ib) \, dz$ e $\omega^{0, 1} = \frac{1}{2} (a + ib) \, d\bar z$. Il quadrato della norma è $\int (|a|^2 + |b|^2) \, dA = (|a|^2 + |b|^2) A$.
:::

::: solution exr:hodg-star-harmonic
1. $d(\star \omega) = 0$ vale poiché $\omega$ è armonica, e $d \star (\star \omega) = - d\omega = 0$.
2. Per l'@eq:hodg-parts-star, $\star \omega = - i \omega$ significa $\omega^{0, 1} = \frac{1}{2} (\omega - i \star \omega) = 0$, cioè $\bar\beta = 0$ nella @prop:hodg-harmonic-split.
:::

::: solution exr:hodg-exact-coexact
1. Come nell'@eq:hodg-by-parts, $df \wedge \star \overline{\star dg} = - df \wedge d\bar g = - d(f \, d\bar g)$. Il suo integrale sulla superficie compatta è $0$ per il teorema di Stokes.
2. $\star dy = - dx$, quindi il prodotto scalare è $- \| dx \|^2 = - \pi$. Le funzioni $x$ e $y$ non hanno supporto compatto in $\mathbb{D}$, quindi $dx$ e $\star dy$ possono non appartenere a $E$ ed $E^\star$.
:::

::: solution exr:hodg-l-cover
1. Per $dz = dx + i \, dy$ la funzione integranda è $1 + 1 = 2$, quindi $\| dz \|^2$ è il doppio dell'area, $2 (1 + a + b)$.
2. Tutte le traslazioni di incollamento sono per $1$, $1 + a$, $i$ oppure $i (1 + b)$, che appartengono al reticolo. Quindi l'applicazione è ben definita ed è olomorfa nelle carte $z$. In $q$ è $w \mapsto w^3$. Un punto generico del toro ha una controimmagine in ognuno degli $1 + a + b$ quadrati unitari di $P$, quindi il grado è $1 + a + b$. L'unico punto di ramificazione è $q$ con $e_q = 3$, poiché $z$ è una carta altrove. La formula dà $2 = (1 + a + b) \cdot 0 + 2$.
3. La funzione $\wp \circ f$ per il reticolo $\mathbb{Z} + i \mathbb{Z}$.
:::

::: solution exr:hodg-split
1. $\alpha = 2 \omega^{1, 0}$ è olomorfa per la @prop:hodg-harmonic-split. Poiché $\omega$ e $\star \omega$ sono reali, $\operatorname{Re} \alpha = \omega$. Se anche $\operatorname{Re} \alpha' = \omega$, allora $\gamma = \alpha - \alpha'$ soddisfa $\gamma = - \bar\gamma$, è una forma di tutti e due i tipi, quindi $\gamma = 0$.
2. $\alpha = du + i \star du = f \, dz$ con $f$ olomorfa. Sul disco $f$ ha una primitiva $F$. Allora $d \operatorname{Re} F = \operatorname{Re} \alpha = du$, e $F$ più una costante reale ha parte reale $u$.
:::

::: solution exr:hodg-parallelogram
1. $\| u \pm v \|^2 = \| u \|^2 \pm 2 \operatorname{Re} \langle u, v \rangle + \| v \|^2$. Somma le due espressioni.
2. Per $u = (1, 0)$ e $v = (0, 1)$ il primo membro è $1 + 1 = 2$, mentre il secondo è $4$. La distanza da $(0, 1)$ a $(t, 0)$ è $\max(|t|, 1)$. Vale $1$ per ogni $|t| \le 1$.
:::

::: solution exr:hodg-sphere
$\mathbb{P}^1$ è semplicemente connessa, quindi la forma chiusa $\omega$ ha solo periodi nulli e $\omega = df$. Allora $d \star df = 0$, quindi $f$ è armonica e costante per il @lem:hodg-harmonic-constant, e $\omega = 0$. Ogni $\alpha \in \Omega(\mathbb{P}^1)$ è armonica per la @prop:hodg-harmonic-split, quindi è $0$.
:::

::: solution exr:hodg-zero-periods
La parte 2 contiene la parte 1. La forma $\omega = \operatorname{Re} \alpha$ è armonica e i suoi periodi sono le parti reali dei periodi di $\alpha$. Quindi $\omega = dF$ con $F$ liscia, $F$ è armonica e $F$ è costante per il @lem:hodg-harmonic-constant. Quindi $\operatorname{Re} \alpha = 0$. Per l'unicità nell'@exr:hodg-split, $\alpha = 0$.
:::

::: solution exr:hodg-torus-parts
Sia $\theta = 2 \pi (x + y)$, $f = \frac{1}{4 \pi} \sin \theta$ e $g = - f$. Allora $df = \frac{1}{2} \cos \theta \, (dx + dy)$, e $\star dg = - \frac{1}{2} \cos \theta \, (dy - dx) = \frac{1}{2} \cos \theta \, (dx - dy)$. La somma è $\cos \theta \, dx = \omega$, quindi $h = 0$. La media di $\cos^2 \theta$ è $\frac{1}{2}$, quindi $\| \omega \|^2 = \frac{1}{2}$ e $\| df \|^2 = \| \star dg \|^2 = \frac{1}{4} \cdot 2 \cdot \frac{1}{2} = \frac{1}{4}$.
:::

::: solution exr:hodg-disc
1. $\langle z^n \, dz, z^m \, dz \rangle = 2 \int_{\mathbb{D}} z^n \bar z^m \, dA = 2 \int_0^1 r^{n + m + 1} \, dr \int_0^{2 \pi} e^{i (n - m) \theta} \, d\theta$. Questo vale $0$ per $n \ne m$ e $4 \pi / (2n + 2)$ per $n = m$. Elementi non nulli ortogonali sono linearmente indipendenti.
2. Sia $\omega = f \, dz + \overline{h \, dz} \in \mathcal{H}(\mathbb{C})$. I due tipi sono ortogonali in ogni punto, quindi $2 \int |f|^2 \, dA \le \| \omega \|^2$. Il valore $f(w)$ è la media di $f$ sul disco $D$ di raggio $R$ centrato in $w$. Per Cauchy-Schwarz $|f(w)|^2 \le \frac{1}{\pi R^2} \int_D |f|^2 \, dA \le \| \omega \|^2 / (2 \pi R^2)$. Fai tendere $R \to \infty$. Quindi $f = 0$, e nello stesso modo $h = 0$.
:::

::: solution exr:hodg-convex
1. Nella dimostrazione del @thm:hodg-projection, la parte 1 usa solo che $C$ non è vuoto e chiuso e contiene il punto medio $\frac{1}{2} (k_n + k_m)$.
2. Per $c \in C$ e $0 < t \le 1$ il punto $k + t (c - k)$ appartiene a $C$. Quindi $\| x - k \|^2 \le \| x - k \|^2 - 2t \operatorname{Re} \langle x - k, c - k \rangle + t^2 \| c - k \|^2$. Dividi per $t$ e fai tendere $t \to 0$. Viceversa, se $k$ ha questa proprietà, allora $\| x - c \|^2 = \| x - k \|^2 - 2 \operatorname{Re} \langle x - k, c - k \rangle + \| c - k \|^2 \ge \| x - k \|^2$. Quindi $k$ è il punto più vicino.
3. Un sottospazio $K$ è convesso e non vuoto. Per $k' \in K$ poni $c = k + s k'$ con uno scalare $s$ qualsiasi. Allora $\operatorname{Re} (\bar s \langle x - k, k' \rangle) \le 0$ per ogni $s$. Con $s = \langle x - k, k' \rangle$ ottieni $\langle x - k, k' \rangle = 0$. Viceversa $x - k \in K^\perp$ dà la proprietà della parte 2.
:::

::: solution exr:hodg-weyl-functions
Sia $u_\varepsilon(w) = \langle \xi, \rho_\varepsilon(z - w) \rangle$ per $w$ in un disco $|w| < R - \varepsilon$, dove il disco chiuso $|w| \le R$ è contenuto in $U$. La convergenza uniforme con supporti in un compatto fissato dà la convergenza nella norma, quindi valgono le due regole della Sezione 4.4. Due derivate in $w$ equivalgono a due derivate in $z$, quindi $\Delta u_\varepsilon(w) = \langle \xi, \Delta \rho_\varepsilon(z - w) \rangle = 0$. Quindi $u_\varepsilon$ è armonica. Come nel passo 2 del @thm:hodg-weyl, $u_\varepsilon = u_\delta$ dove tutte e due sono definite, il che determina un'unica funzione armonica $u$ su $|w| < R$. Come nel passo 3, $\int u \bar\varphi \, dA = \langle \xi, \varphi_\varepsilon \rangle \to \langle \xi, \varphi \rangle$ per $\varphi$ con supporto nel disco. Se $u$ e $u'$ vengono da due dischi, allora $\int (u - u') \bar\varphi \, dA = 0$ per ogni $\varphi$ con supporto nell'intersezione, quindi $u = u'$ lì. Una partizione dell'unità dà l'enunciato per ogni $\varphi \in C^\infty_c(U)$.
:::

::: solution exr:hodg-real-dimension
1. Sia $\omega$ una forma chiusa reale con il differenziale armonico $h$ nella sua classe. Allora $\omega - \bar h$ è esatta e $\bar h$ è armonica, quindi $\bar h = h$. Quindi lo spazio dei differenziali armonici reali è isomorfo a $H^1(X)$, di dimensione reale $2g$. Per l'@exr:hodg-split l'applicazione lineare reale $\omega \mapsto \omega + i \star \omega$ da questi differenziali a $\Omega(X)$ è iniettiva, con inversa $\operatorname{Re}$. La parte reale di $\alpha \in \Omega(X)$ è armonica, quindi l'applicazione è suriettiva. Quindi $\dim_{\mathbb{R}} \Omega(X) = 2g$.
2. L'applicazione $\Omega(X) \to \mathbb{R}^{2g}$ che manda $\alpha$ nei numeri $\operatorname{Re} \int_{c_j} \alpha$ è lineare su $\mathbb{R}$. È iniettiva per l'@exr:hodg-zero-periods. Tutti e due i membri hanno dimensione $2g$, quindi è biiettiva.
:::

::: solution exr:hodg-genus-zero
1. Sia $\sigma$ il differenziale del @thm:hodg-singularities per $p$ e $n = 1$, e sia $\sigma - d(1/z) = dG$ con $G$ olomorfa su un disco vicino a $p$. Prendi una funzione di taglio $\chi$ con supporto nel disco e $\chi = 1$ vicino a $p$. La forma $\tilde\sigma = \sigma - d(\chi \cdot (1/z + G))$ è $0$ vicino a $p$, quindi è liscia e chiusa su $X$. Poiché $H^1(X; \mathbb{C}) = 0$, $\tilde\sigma = dS$. Allora $f = S + \chi \cdot (1/z + G)$ ha $df = \sigma$ al di fuori di $p$. Quindi $f$ è olomorfa lì, e vicino a $p$ è $1/z$ più una funzione olomorfa.
2. Questo è il @cor:brc-simple-pole.
:::

::: solution exr:hodg-weyl1940
1. L'identità $\nabla \cdot (v \times \nabla f) = \nabla f \cdot (\nabla \times v)$ e il teorema della divergenza danno $\langle \nabla f, \nabla \times v \rangle = 0$. Quindi $E \perp S$, la somma $E \oplus S$ è chiusa come nella Sezione 4.3, e $H = (E \oplus S)^\perp$ esiste per il @thm:hodg-projection.
2. Sia $\xi \in H$, sia $\rho_\varepsilon$ un peso radiale su $\mathbb{R}^3$ come nella Sezione 4.4, e siano $e_1, e_2, e_3$ la base standard. Poni $F_j(w) = \langle \xi, \rho_\varepsilon(z - w) \, e_j \rangle$ e $F = (F_1, F_2, F_3)$. Con $f = \rho_\varepsilon(z - w)$ ottieni $0 = \langle \xi, \nabla f \rangle = - (\nabla \cdot F)(w)$. I campi $v = f e_j$ hanno rotore $\nabla f \times e_j$, e $\langle \xi, \nabla f \times e_j \rangle = 0$ per $j = 1, 2, 3$ dà $\nabla \times F = 0$. Quindi $\Delta F = \nabla (\nabla \cdot F) - \nabla \times (\nabla \times F) = 0$, e ogni $F_j$ è armonica. Per il teorema del valore medio sulle sfere, i passi 2-4 della dimostrazione del @thm:hodg-weyl funzionano con le palle al posto dei dischi.
3. Le componenti $h_j$ di un campo $h \in H$ sono armoniche su $\mathbb{R}^3$, e $\int |h_j|^2 \le \| h \|^2$. La media su una palla $B$ di raggio $R$ e Cauchy-Schwarz danno $|h_j(w)|^2 \le \| h \|^2 / \operatorname{vol}(B) \to 0$.
:::

::: solution exr:hodg-hilbert1900
1. Sia $\delta^2$ l'estremo inferiore, e scrivi $\| f' \|^2$ per l'energia. La funzione $\frac{1}{2} (f_n + f_m)$ è ammissibile, quindi $\| f_n' + f_m' \|^2 \ge 4 \delta^2$, e l'@eq:hodg-parallelogram dà $\| f_n' - f_m' \|^2 \le 2 \| f_n' \|^2 + 2 \| f_m' \|^2 - 4 \delta^2 \to 0$. Poiché $f_n - f_m$ vale $0$ in $0$, Cauchy-Schwarz dà $|f_n(x) - f_m(x)| \le \int_0^1 |f_n' - f_m'| \le \| f_n' - f_m' \|$. Quindi la successione converge uniformemente. Per $\ell(x) = a + (b - a) x$ e una funzione ammissibile $f$, $\int_0^1 \ell' (f' - \ell') \, dx = 0$, quindi $\| f' \|^2 = \| \ell' \|^2 + \| f' - \ell' \|^2$. L'estremo inferiore è $(b - a)^2$, e $f_n \to \ell$.
2. Per $x > 0$, $\varphi_\varepsilon(x) \to 1$, per $x < 0$ tende a $0$, e $\varphi_\varepsilon(0) = \frac{1}{2}$. Il limite non è continuo, quindi la convergenza non è uniforme.
3. Per $\varepsilon < |z| < 1$, $|\nabla u_\varepsilon| = 1 / (r \log(1/\varepsilon))$, e $u_\varepsilon = 1$ per $|z| \le \varepsilon$. L'energia è $\frac{2 \pi}{\log(1/\varepsilon)^2} \int_\varepsilon^1 \frac{dr}{r} = \frac{2 \pi}{\log(1/\varepsilon)} \to 0$. Una funzione con energia $0$ è costante, il che contraddice $u = 0$ sulla circonferenza e $u(0) = 1$.
:::

::: solution exr:hodg-compute-dirichlet
1. Gli errori sono $1.06 \cdot 10^{-3}$, $2.76 \cdot 10^{-4}$, $7.07 \cdot 10^{-5}$ e $1.77 \cdot 10^{-5}$, dopo circa $45$, $184$, $712$ e $2711$ iterazioni.
2. L'errore diminuisce di un fattore vicino a $4$. Il passo viene dimezzato, e l'equazione della media ha un errore del quarto ordine nel passo, che si somma a un errore del secondo ordine. Il numero di iterazioni cresce di un fattore vicino a $4$.
3. Con il passo $s$, la media di $x^2 - y^2$ sui quattro vicini è $\frac{1}{4} (4x^2 + 2s^2 - 4y^2 - 2s^2) = x^2 - y^2$. Quindi questa funzione risolve il problema discreto. La soluzione è unica, poiché il valore massimo e il valore minimo della differenza di due soluzioni stanno sul bordo.
:::

::: solution exr:hodg-lean-projection
Un sottospazio chiuso di uno spazio completo è completo, e allora Mathlib trova la proiezione ortogonale su $K$.

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Submodule

example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] [CompleteSpace V]
    (K : Submodule ℝ V) (hK : IsClosed (K : Set V)) : K ⊔ Kᗮ = ⊤ := by
  have : CompleteSpace K := hK.completeSpace_coe
  exact Submodule.sup_orthogonal_of_hasOrthogonalProjection
```
:::
