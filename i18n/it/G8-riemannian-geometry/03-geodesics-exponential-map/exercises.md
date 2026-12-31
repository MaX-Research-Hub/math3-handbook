---
title: Esercizi
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/exercises.md
source_hash: "1425d7d3"
translator: agent
reviewed_by: ""
---

::: exercise exr:rgeo-cone {level=1}
Un cono in $\mathbb{R}^3$ con la punta rimossa è un settore piatto di angolo $\beta < 2\pi$ con i due bordi incollati.

1. Descrivi le geodetiche che non raggiungono la punta. Dimostra che una geodetica di questo tipo attraversa in tutto un angolo $\pi$ del settore.
2. Quante volte si incontra se stessa per $\beta = 200^\circ$, $90^\circ$ e $50^\circ$?
:::

::: exercise exr:rgeo-half-circle {level=1}
Trova la geodetica del semipiano da $(0, 1)$ a $(1, 1)$ e la sua lunghezza.
:::

::: exercise exr:rgeo-parallels {level=1}
Quali circonferenze $r = \text{cost}$ sono geodetiche per la metrica $dr^2 + f(r)^2 d\theta^2$? Elencale per il toro con $f = 2 + \cos r$ e per il catenoide con $f = \sqrt{1 + r^2}$.
:::

::: exercise exr:rgeo-product {level=1}
Dimostra che le geodetiche di un prodotto $M \times N$ sono le coppie di una geodetica di $M$ e una geodetica di $N$. Quali sono le geodetiche di $S^2 \times \mathbb{R}$? Quali di esse sono chiuse?
:::

::: exercise exr:rgeo-cylinder {level=2}
1. Dimostra che il cilindro $x^2 + y^2 = \rho^2$ in $\mathbb{R}^3$ ha raggio di iniettività $\pi\rho$.
2. Sia $M = \mathbb{R} \times S^1$ con la metrica $dr^2 + e^{-2r} d\theta^2$. Dimostra che tutte le geodetiche esistono per tutti i tempi, e che $\operatorname{inj}(r, \theta) \le \pi e^{-r}$. Quindi $\operatorname{inj}(M) = 0$.

Suggerimento per 2: la riflessione $\theta \mapsto -\theta$ fissa $(r, 0)$ e $(r, \pi)$.
:::

::: exercise exr:rgeo-reparametrize {level=2}
Sia $c \colon I \to M$ una curva con $c' \ne 0$ ovunque.

1. Dimostra che $c = \gamma \circ \tau$ per una geodetica $\gamma$ e una funzione $\tau$ con $\tau' > 0$ esattamente quando $D_t c' = \lambda c'$ per una funzione $\lambda$ su $I$.
2. Trova $\lambda$ per la semicirconferenza $c(t) = (\cos t, \sin t)$, $0 < t < \pi$, nel semipiano.
:::

::: exercise exr:rgeo-parallel-gradient {level=2}
Sia $f$ una funzione liscia su una varietà connessa $M$ il cui gradiente è parallelo.

1. Dimostra che $f(\gamma(t)) = f(\gamma(0)) + t \, df(\gamma'(0))$ per ogni geodetica $\gamma$.
2. Sia $f$ non costante. Dimostra che ogni insieme di livello di $f$ è una sottovarietà totalmente geodetica.
3. Dimostra che $f$ è costante se $M$ è compatta.
:::

::: exercise exr:rgeo-nearest {level=2}
Sia $S \subset M$ una sottovarietà regolare e $p \notin S$. Supponi che $q \in S$ sia un punto più vicino a $p$, e che $d(p, q) < \operatorname{inj}(p)$.

1. Dimostra che la geodetica più breve da $p$ a $q$ è ortogonale a $S$ in $q$.
2. Trova tutti i punti della parabola $y = x^2$ più vicini a $(0, 1)$, e tutte le rette da $(0, 1)$ che incontrano la parabola ad angolo retto.
:::

::: exercise exr:rgeo-one-parameter {level=2}
Dimostra di nuovo la @prop:rgeo-lie-group, senza usare la formula per $\nabla$.

1. Sia $X$ un campo di Killing la cui lunghezza $|X|$ è costante. Dimostra che le curve integrali di $X$ sono geodetiche.
2. Dimostra che un campo invariante a sinistra su $G$ con una metrica biinvariante è un campo di questo tipo.
:::

::: exercise exr:rgeo-affine {level=3}
Sia $\varphi \colon M \to N$ un diffeomorfismo di varietà connesse che manda la connessione di Levi-Civita di $M$ in quella di $N$: $d\varphi(\nabla_X Y) = \nabla_{d\varphi X} (d\varphi Y)$. Supponi che $d\varphi_p$ preservi il prodotto scalare in un punto $p$. Dimostra che $\varphi$ è un'isometria. Dai un esempio in cui l'ultima condizione non vale e $\varphi$ non è un'isometria.
:::

::: exercise exr:rgeo-isometry-groups {level=3}
Usa il @thm:rgeo-isometry-rigidity per trovare tutte le isometrie.

1. Ogni isometria di $\mathbb{R}^n$ è $x \mapsto Ax + b$ con $A \in \mathrm{O}(n)$.
2. Ogni isometria di $S^n$ è la restrizione di un elemento di $\mathrm{O}(n + 1)$.
3. Ogni isometria di $\mathbb{H}^n$ è la restrizione di un'applicazione lineare di $\mathbb{R}^{n,1}$ che conserva la forma di Lorentz e la falda $\mathbb{H}^n$.
:::

::: exercise exr:rgeo-point-symmetry {level=3}
Sia $p$ un punto di $S^n$ o di $\mathbb{CP}^n$.

1. Trova un'isometria $s_p$ con $s_p(p) = p$ e derivata $-1$ in $p$. Perché è unica?
2. Trova i punti fissi di $s_p$ e le dimensioni delle loro componenti.
3. Supponi che una varietà connessa $M$ ammetta un'isometria di questo tipo in ogni suo punto. Dimostra che $\mathcal{E} = TM$: ogni geodetica esiste per tutti i tempi.
:::

::: exercise exr:rgeo-euler {level=3}
Siano $E_1, E_2, E_3$ i campi invarianti a sinistra su $\mathrm{SO}(3)$ con $[E_1, E_2] = E_3$, $[E_2, E_3] = E_1$ e $[E_3, E_1] = E_2$. Per numeri $I_1, I_2, I_3 > 0$ prendi la metrica per cui essi sono ortogonali con $|E_i|^2 = I_i$. Sia $\gamma' = \sum_i \omega_i(t) E_i$ lungo una curva $\gamma$.

1. Dimostra che $\langle \nabla_X X, Y \rangle = \langle [Y, X], X \rangle$ per $X$ e $Y$ invarianti a sinistra.
2. Dimostra che $\gamma$ è una geodetica esattamente quando
$$ I_1 \omega_1' = (I_2 - I_3) \, \omega_2 \omega_3 , \qquad I_2 \omega_2' = (I_3 - I_1) \, \omega_3 \omega_1 , \qquad I_3 \omega_3' = (I_1 - I_2) \, \omega_1 \omega_2 . $$
Queste sono le equazioni di Eulero per un corpo rigido che ruota senza momento esterno. I numeri $I_i$ sono i suoi momenti d'inerzia.
3. Dimostra che $\sum I_i \omega_i^2$ e $\sum I_i^2 \omega_i^2$ sono costanti. Per quale $X$ è $\exp(tX)$ una geodetica, se i tre numeri $I_i$ sono distinti?
:::

::: exercise exr:rgeo-distance {level=3}
La distanza $d$ determina la metrica.

1. Sia $c$ una curva con $c(0) = p$ e $c'(0) = v$. Mostra in coordinate normali che $d(p, c(t))/|t| \to |v|$ per $t \to 0$.
2. Dimostra che $f(q) = \frac12 d(p, q)^2$ è liscia vicino a $p$ e che $\operatorname{Hess} f$ in $p$ è il prodotto scalare di $T_pM$.
:::

::: exercise exr:rgeo-ellipsoid-jacobi {level=4 source=jacobi1866}
Il teorema di Jacobi [@jacobi1866]: le geodetiche di un ellissoide si possono trovare per quadrature. Sia $a > b > c > 0$. Sull'ellissoide $\frac{x^2}{a} + \frac{y^2}{b} + \frac{z^2}{c} = 1$ usa le coordinate $u \in (b, a)$ e $v \in (c, b)$ con
$$ x^2 = \frac{a (a - u)(a - v)}{(a - b)(a - c)} , \qquad y^2 = \frac{b (u - b)(b - v)}{(a - b)(b - c)} , \qquad z^2 = \frac{c (u - c)(v - c)}{(a - c)(b - c)} . $$

1. Dimostra che la metrica è $(u - v)\big( A(u) \, du^2 + B(v) \, dv^2 \big)$ con
$$ A(u) = \frac{u}{4 (a - u)(u - b)(u - c)} , \qquad B(v) = \frac{v}{4 (a - v)(b - v)(v - c)} . $$
2. Sia $\gamma$ una geodetica di velocità unitaria rispetto a tale metrica con $u > v$. Dimostra che $\kappa = u - (u - v)^2 A \, u'^2$ è costante, e che $\kappa = v + (u - v)^2 B \, v'^2$.
3. Dimostra che $\sqrt{A/(u - \kappa)} \, du = \pm \sqrt{B/(\kappa - v)} \, dv$ lungo $\gamma$, dove $u' \ne 0$ e $v' \ne 0$. Quindi le variabili sono separabili.
:::

::: exercise exr:rgeo-all-closed {level=4 source=besse1978}
Una sfera non rotonda che ha solo geodetiche chiuse [@besse1978]. Sia $h \colon [-1, 1] \to (-1, 1)$ liscia e dispari con $h(1) = 0$. Su $S^2$, con $0 < r < \pi$, prendi
$$ g = (1 + h(\cos r))^2 dr^2 + \sin^2 r \, d\theta^2 . $$

1. Dimostra che $g$ si estende a una metrica liscia su $S^2$.
2. Dimostra che $c = \sin^2 r \, \theta'$ è costante lungo una geodetica. Sia $0 < |c| < 1$ a velocità $1$. Tra quali valori oscilla $r$?
3. Calcola la variazione di $\theta$ e la lunghezza tra un minimo e il massimo successivo di $r$. Concludi che tutte le geodetiche sono chiuse con lunghezza $2\pi$.
4. Calcola la curvatura gaussiana all'equatore e a un polo per $h(x) = \frac12 (x - x^3)$.
:::

::: exercise exr:rgeo-twenty-pairs {level=2 compute=true}
Prendi l'ellissoide con semiassi $1$, $1.5$ e $2$, con il terzo asse attraverso i poli. Per $i = 1, \dots, 20$ sia $\{t\}$ la parte frazionaria di $t$, e prendi i punti con coordinate
$$ p = \Big( \frac{\pi}{3} \big( 1 + \{i \sqrt2 + \tfrac12\} \big) , \, 2\pi \{i \sqrt3 + \tfrac12\} \Big) , \qquad q = \Big( \frac{\pi}{3} \big( 1 + \{i \sqrt5 + \tfrac12\} \big) , \, \theta(p) + \pi \{i \sqrt7 + \tfrac12\} \Big) . $$
Il pacchetto contiene `Ellipsoid`, `Shoot` e `Shortest`.

1. Trova la geodetica più breve da $p$ a $q$ che il metodo di tiro trova con dieci direzioni iniziali. Usa anche $q$ con $\theta - 2\pi$. Perché?
2. Che cosa dimostra il programma riguardo a $d(p, q)$, e che cosa non dimostra?
:::

::: exercise exr:rgeo-lean {level=2 lean=true}
In $\mathbb{R}^n$ sia $v$ la velocità di una curva e $a$ la sua accelerazione. Dimostra in Lean: se $a(t)$ è ortogonale a $v(t)$ per ogni $t$, allora $|v|$ è costante.

```lean
example {n : ℕ} (v a : ℝ → EuclideanSpace ℝ (Fin n)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (t : ℝ) : ‖v t‖ = ‖v 0‖ := by
  sorry
```
:::
