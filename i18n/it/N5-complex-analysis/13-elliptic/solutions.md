---
title: Soluzioni
source: content/N5-complex-analysis/13-elliptic/solutions.md
source_hash: "c8a28521"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ell-lattices
(a) No. L'equazione $a(1 + i) + b(1 - i) = 1$ richiede $a + b = 1$ e $a - b = 0$, quindi $a = b = \frac12$, e $1$ non appartiene al primo insieme. Il primo insieme è il reticolo dei $m + ni$ con $m + n$ pari, di indice $2$ in $\mathbb{Z} + \mathbb{Z} i$. (b) $A = |\operatorname{Im}(2 (1 + 3i))| = 6$ e $h = 6/\sqrt{10} \approx 1.897$. (c) Sottrai $2 - 3i$: il punto è $\frac12 + \frac23 i$.
:::

::: answer chk:ell-liouville
(a) Tre soluzioni, contate con molteplicità, per il @thm:ell-zeros-poles applicato a $f - 5$. (b) Per il @thm:ell-abel la somma degli zeri è congruente a $3b$. (c) No. I residui in $P_a$ darebbero somma $1 \ne 0$, in contraddizione con il @thm:ell-residue-sum.
:::

::: answer chk:ell-wp
(a) $\wp'(z) = -2 z^{-3} + 6 G_4 z + 20 G_6 z^3 + O(z^5)$. (b) Quando $\omega$ percorre $\Lambda$, lo stesso accade per $i\omega$. Con $(iz - i\omega)^{-2} = -(z - \omega)^{-2}$ e $(i\omega)^{-2} = -\omega^{-2}$, ogni termine dell'@eq:ell-wp cambia segno, quindi $\wp(iz) = -\wp(z)$. Inoltre $G_6(\Lambda) = G_6(i\Lambda) = i^{-6} G_6(\Lambda) = -G_6(\Lambda)$, quindi $G_6 = 0$. Infine $i \cdot \frac{1 + i}{2} = \frac{1 + i}{2} - 1$, quindi $e_2 = \wp(\frac{1 + i}{2}) = -e_2$ e $e_2 = 0$.
:::

::: answer chk:ell-differential-equation
(a) Sviluppando $4(x - e_1) x (x + e_1) = 4x^3 - 4 e_1^2 x$ si ottiene $g_2 = 4 e_1^2$ e $g_3 = 0$. (b) $g_2 \approx 4 \cdot 6.8752^2 \approx 189.07$. (c) Per l'@eq:ell-wp-second, $\wp''(\frac12) = 6 e_1^2 - \frac{g_2}{2} = 4 e_1^2 \approx 189.07$.
:::

::: answer chk:ell-curves
(a) Qui $g_2 = 4$ e $g_3 = -4$, quindi $g_2^3 - 27 g_3^2 = 64 - 432 = -368 \ne 0$. (b) La retta per $P$ e $Q$ è $y = 2$, quindi $m = 0$, e il terzo punto ha $x = 0 - 0 - 1 = -1$. Dunque $R = (-1, 2)$, che appartiene alla curva, e $P + Q = (-1, -2)$. (c) $P + P = O$ significa $P = -P$, quindi $y = 0$ e $x^3 - x + 1 = 0$. Questo polinomio ha una sola radice reale, quindi la risposta è l'unico punto $(x_0, 0)$ con $x_0 \approx -1.3247$.
:::

::: answer chk:ell-integrals
(a) $a_1 = 1.5$, $b_1 = \sqrt2 \approx 1.414214$, $a_2 \approx 1.457107$, $b_2 \approx 1.456475$, quindi $M(2, 1) \approx 1.457$. (b) $k = \sin 30^\circ = \frac12$, e $T/T_0 = \frac{2}{\pi} K(\frac12) \approx 1.0732$. (c) Sostituendo $t = cs$ si ottiene $J(ca, cb) = J(a, b)/c$, quindi $\frac{\pi}{2 M(ca, cb)} = \frac{\pi}{2c M(a, b)}$. Anche i termini della ricorrenza, l'@eq:ell-agm, vengono moltiplicati per $c$ a ogni passo.
:::

::: answer chk:ell-modular
(a) $|\tau|^2 = \frac12 < 1$, quindi applica $S$: $-1/\tau = -\frac{2}{1 + i} = -1 + i$. Poi $T$ dà $i \in F$, e $j(\frac{1 + i}{2}) = j(i) = 1728$. (b) $\tau = (\tau + 1) - 1$ e $\tau + 1$ sono combinazioni intere di $1$ e $\tau$, e vale il viceversa. (c) $T^{-5}$ dà $3i \in F$.
:::

## Esercizi

::: solution exr:ell-periods-orders
(a) $\wp^2$ ha un polo di ordine $4$ in $0$ e nessun altro polo, quindi il suo ordine è $4$. (b) $\wp'^2$ ha ordine $6$, con un polo di ordine $6$ in $0$. (c) $\wp(2z)$ ha poli dove $2z \in \Lambda$: in $0$, $\frac{\omega_1}{2}$, $\frac{\omega_2}{2}$ e $\frac{\omega_1 + \omega_2}{2}$. Presso ciascuno di essi vale $\frac{1}{4(z - u)^2}$ più una funzione olomorfa, quindi l'ordine è $4 \cdot 2 = 8$. (d) $\wp - e_1$ ha uno zero doppio in $\frac{\omega_1}{2}$ (@prop:ell-distinct-roots) e nessun altro zero, quindi $\frac{1}{\wp - e_1}$ ha un polo doppio, in $\frac{\omega_1}{2}$, e ordine $2$. (e) Poli doppi in $0$ e in $\frac{\omega_1}{2}$, quindi l'ordine è $4$.
:::

::: solution exr:ell-laurent
Per l'@eq:ell-wp-laurent con $3 G_4 = g_2/20 \approx 9.4536$ e $5 G_6 = 0$,
$$ \wp(z) = z^{-2} + 9.4536 \, z^2 + 0 \cdot z^4 + O(z^6) . $$
Quindi $\wp(0.1) \approx 100 + 0.094536 = 100.094536$. Il termine successivo è $7 G_8 z^6 = 3 G_4^2 z^6 \approx 3 \cdot 3.1512^2 \cdot 10^{-6} \approx 3.0 \cdot 10^{-5}$, che dà $100.094566$. Il programma dell'@alg:ell-wp con $n = 400$ dà $100.0945661$ con la stima dell'errore $1.5 \cdot 10^{-6}$.
:::

::: solution exr:ell-real-cubics
(a) $g_2 = 4$, $g_3 = 0$, e $g_2^3 - 27 g_3^2 = 64$. È una curva ellittica con radici $-1, 0, 1$: i suoi punti reali formano un ovale sopra $[-1, 0]$ e un ramo sopra $[1, \infty)$, come nella @fig:ell-cubic. (b) $g_2 = 0$, $g_3 = 4$, e il discriminante è $-432 \ne 0$. È una curva ellittica con una sola radice reale $x = 1$, e i suoi punti reali formano un ramo sopra $[1, \infty)$. (c) Il discriminante è $0$, quindi non è una curva ellittica. Entrambe le derivate parziali $2y$ e $-12 x^2$ si annullano in $(0, 0)$, il punto singolare, una cuspide. Per $t \ne 0$, $4 t^{-6} = (-2 t^{-3})^2$, quindi il punto appartiene alla curva. Viceversa, in un punto $(x, y) \ne (0, 0)$ della curva si ha $x \ne 0$ e $y \ne 0$. Allora $t = -2x/y$ dà $t^{-2} = \frac{y^2}{4x^2} = x$ e $-2 t^{-3} = \frac{y^3}{4x^3} = y$, e questo $t$ è l'unica scelta possibile.
:::

::: solution exr:ell-half-period-shift
Il primo membro è ellittico di ordine $2$, con un polo doppio in $-\frac{\omega_1}{2} \equiv \frac{\omega_1}{2}$. In $z = 0$ si annulla insieme alla sua derivata $\wp'(\frac{\omega_1}{2}) = 0$, quindi ha uno zero doppio in $0$ e nessun altro zero. Il secondo membro ha uno zero doppio in $0$, dove $\wp$ ha il suo polo, e un polo doppio nello zero doppio $\frac{\omega_1}{2}$ di $\wp - e_1$. Quindi il quoziente dei due membri è ellittico senza zeri né poli, e costante per il @thm:ell-liouville-constant. In $z = \frac{\omega_2}{2}$ il primo membro è $e_2 - e_1$ e il secondo è $\frac{(e_1 - e_2)(e_1 - e_3)}{e_3 - e_1} = e_2 - e_1$. Quindi la costante è $1$.
:::

::: solution exr:ell-duplication
Scrivi $D = \wp'^2 = 4\wp^3 - g_2 \wp - g_3$ e $\wp'' = 6\wp^2 - \frac{g_2}{2}$. Allora l'@eq:ell-duplication dà
$$ \wp(2z) = \frac{\frac14 (6\wp^2 - \frac12 g_2)^2 - 2\wp D}{D} = \frac{9\wp^4 - \frac32 g_2 \wp^2 + \frac{1}{16} g_2^2 - 8\wp^4 + 2 g_2 \wp^2 + 2 g_3 \wp}{D} , $$
che è la formula enunciata. Il secondo membro ha un polo doppio in $0$, dove si comporta come $\wp/4$, e un polo doppio in ogni semiperiodo, dove $D$ ha uno zero doppio. Perciò il suo ordine è $2 + 3 \cdot 2 = 8$, come nell'@exr:ell-periods-orders.
:::

::: solution exr:ell-agm-quadratic
La prima uguaglianza nell'@eq:ell-agm-quadratic è $\frac{a + b}{2} - \sqrt{ab} = \frac12 (\sqrt a - \sqrt b)^2$. La seconda è $(\sqrt a - \sqrt b)(\sqrt a + \sqrt b) = a - b$. Poiché $b_n \ge b$, si ha $(\sqrt{a_n} + \sqrt{b_n})^2 \ge 4b$, da cui la stima. Con $b = 1$ e $d_n = a_n - b_n$, i numeri $\epsilon_n = d_n/8$ soddisfano $\epsilon_{n+1} \le \epsilon_n^2$. Dunque $\epsilon_n \le \epsilon_0^{2^n}$ con $\epsilon_0 = \frac{\sqrt2 - 1}{8} \approx 0.0518 \approx 10^{-1.286}$. Poiché $M$ appartiene a $[b_n, a_n]$, l'errore di $a_n$ è al più $d_n \le 8 \cdot 10^{-1.286 \cdot 2^n}$. Per $n = 7$ questo è minore di $10^{-160}$, quindi $7$ passi danno $100$ cifre, a condizione che il calcolo conservi abbastanza cifre.
:::

::: solution exr:ell-pendulum-90
Con $a_0 = 1$, $b_0 = 0.7071068$: $a_1 = 0.8535534$, $b_1 = 0.8408964$; $a_2 = 0.8472249$, $b_2 = 0.8472013$; $a_3 = 0.8472131$, $b_3 = 0.8472131$. Quindi $M(1, \frac{1}{\sqrt2}) = 0.847213$ e l'@eq:ell-k-agm dà $K(\frac{1}{\sqrt 2}) = \frac{\pi}{2 \cdot 0.847213} = 1.854075$. Il rapporto è $T/T_0 = \frac{2}{\pi} K = \frac{1}{M} = 1.180341$, come nella @fig:ell-pendulum. Per $L = 1$ m, $\sqrt{L/g} = 0.319275$ s, quindi $T_0 = 2.0061$ s e $T = 4 \cdot 0.319275 \cdot 1.854075 = 2.3678$ s.
:::

::: solution exr:ell-g8
Scrivi $\wp = z^{-2} + \sum_{n \ge 1} c_n z^{2n}$ con $c_n = (2n + 1) G_{2n+2}$. Fino a $z^4$,
$$ \wp'' = 6 z^{-4} + 2 c_1 + 12 c_2 z^2 + 30 c_3 z^4 , \qquad \wp^2 = z^{-4} + 2 c_1 + 2 c_2 z^2 + (2 c_3 + c_1^2) z^4 . $$
I coefficienti di $z^4$ nell'@eq:ell-wp-second danno $30 c_3 = 12 c_3 + 6 c_1^2$, quindi $c_3 = \frac13 c_1^2$. Cioè $7 G_8 = 3 G_4^2$, ovvero $G_8 = \frac37 G_4^2$. In generale il coefficiente di $z^{2n - 2}$ per $n \ge 3$ dà
$$ (2n(2n - 1) - 12) \, c_n = 6 \sum_{i + j = n - 1, \ i, j \ge 1} c_i c_j . $$
Il fattore a sinistra è positivo e il secondo membro contiene solo $c_i$ con $i \le n - 2$. Per induzione ogni $c_n$ è un polinomio in $c_1 = 3G_4$ e $c_2 = 5G_6$ a coefficienti razionali.
:::

::: solution exr:ell-j-real
(a) $G_k(\bar\Lambda) = \sum \bar\omega^{-k} = \overline{G_k(\Lambda)}$, e $g_2$, $g_3$ sono multipli reali di $G_4$, $G_6$. (b) Per $\tau = iy$, $\bar\tau = -\tau$. Per $\tau = \pm \frac12 + iy$, $\bar\tau = \pm 1 - \tau$. In entrambi i casi $\bar\tau \in \Lambda_\tau$, quindi $\bar\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\bar\tau = \Lambda_\tau$. Per $|\tau| = 1$, $\bar\tau = \tau^{-1}$, e $\bar\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau^{-1} = \tau^{-1}(\mathbb{Z}\tau + \mathbb{Z}) = \tau^{-1} \Lambda_\tau$. (c) Per la (a), $j(\bar\Lambda) = \overline{j(\Lambda)}$. Per la (b) e l'invarianza di scala di $j$, $j(\bar\Lambda_\tau) = j(\Lambda_\tau)$ in tutti questi casi. Quindi $j(\tau)$ è reale.
:::

::: solution exr:ell-legendre
(a) Il termine è $\frac{z^2}{\omega^2 (z - \omega)}$, di modulo al più $\frac{2|z|^2}{|\omega|^3}$ per $|\omega| \ge 2|z|$. Per la @prop:ell-lattice-sum con $s = 3$ la serie converge localmente uniformemente su $\mathbb{C} \setminus \Lambda$, e per il @thm:cif-weierstrass possiamo derivare termine a termine: $\zeta'(z) = -z^{-2} - \sum (\frac{1}{(z - \omega)^2} - \frac{1}{\omega^2}) = -\wp(z)$. (b) La derivata di $\zeta(z + \omega_k) - \zeta(z)$ è $-\wp(z + \omega_k) + \wp(z) = 0$, e $\mathbb{C} \setminus \Lambda$ è connesso. (c) Prendi il parallelogramma con vertici $a$, $a + \omega_1$, $a + \omega_1 + \omega_2$, $a + \omega_2$, con un punto del reticolo all'interno e nessuno sul bordo. La funzione $\zeta$ ha un polo semplice di residuo $1$ in ogni punto del reticolo, quindi l'integrale vale $2\pi i$. Accoppiando i lati opposti come nel @lem:ell-opposite-sides si ottiene
$$ \int_a^{a + \omega_1} (\zeta(z) - \zeta(z + \omega_2)) \, dz + \int_a^{a + \omega_2} (\zeta(z + \omega_1) - \zeta(z)) \, dz = -\eta_2 \omega_1 + \eta_1 \omega_2 . $$
(d) Se $F$ fosse ellittica con $F' = \wp$, allora $\zeta + F$ sarebbe costante. Allora $\zeta$ sarebbe ellittica e $\eta_1 = \eta_2 = 0$, in contraddizione con (c).
:::

::: solution exr:ell-period-group
Un insieme limitato contiene solo un numero finito di punti di $G$. Altrimenti questi punti avrebbero un punto di accumulazione, e le differenze tra punti vicini sarebbero elementi di $G \setminus \{ 0 \}$ arbitrariamente vicini a $0$, quindi $G$ non sarebbe discreto in $0$. Dunque i minimi moduli suggeriti nell'esercizio esistono. Se $t\omega_1 \in G$ con $t \notin \mathbb{Z}$, allora $(t - \lfloor t \rfloor)\omega_1$ è un elemento di modulo minore. Quindi $G \cap \mathbb{R}\omega_1 = \mathbb{Z}\omega_1$, e se $G \subseteq \mathbb{R}\omega_1$ abbiamo finito.

Altrimenti prendi $\omega_2$ come nel suggerimento e sia $g \in G$. Scrivi $g = x\omega_1 + y\omega_2$ con $x, y$ reali, e poni $g' = s\omega_1 + t\omega_2$ con $s = x - \lfloor x \rfloor$ e $t = y - \lfloor y \rfloor$. Allora $g' \in G$. Supponi $t > 0$. Se $s + t \le 1$, allora $|g'| < s|\omega_1| + t|\omega_2| \le (s + t)|\omega_2| \le |\omega_2|$. La prima disuguaglianza è stretta poiché $\omega_1$ e $\omega_2$ hanno direzioni diverse, e $s > 0$; se $s = 0$, allora $|g'| = t|\omega_2| < |\omega_2|$. Questo contraddice la scelta di $\omega_2$, poiché $g' \notin \mathbb{R}\omega_1$. Se $s + t > 1$, lo stesso ragionamento si applica a $\omega_1 + \omega_2 - g'$. Dunque $t = 0$, allora $g' \in \mathbb{Z}\omega_1$ e $s = 0$, e $g \in \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$.
:::

::: solution exr:ell-rectangle
Poiché $\bar\Lambda = \Lambda$, si ha $\wp(\bar z) = \overline{\wp(z)}$. Per la parità e la periodicità, $\wp$ è reale sulle rette $\operatorname{Re} z \in \frac{\omega_1}{2}\mathbb{Z}$ e $\operatorname{Im} z \in \frac{|\omega_2|}{2}\mathbb{Z}$. Per esempio $\overline{\wp(\frac{\omega_1}{2} + it)} = \wp(\frac{\omega_1}{2} - it) = \wp(-\frac{\omega_1}{2} + it) = \wp(\frac{\omega_1}{2} + it)$. I quattro rettangoli aperti $R$, $-R$, $\bar R$, $-\bar R$ sono contenuti nel parallelogramma aperto con vertici $\pm\frac{\omega_1}{2} \pm \frac{\omega_2}{2}$, dove due punti distinti non sono mai congruenti.

Se $\wp(z) = x$ fosse reale per qualche $z \in R$, allora $z, -z, \bar z, -\bar z$ sarebbero quattro zeri della funzione $\wp - x$, che ha ordine $2$, e questo è impossibile. Quindi $\wp(R)$ è un insieme connesso privo di punti reali, contenuto in un semipiano. Per $z = \epsilon e^{i\theta}$ con $0 < \theta < \frac{\pi}{2}$ ed $\epsilon$ piccolo, $\wp(z) = \epsilon^{-2} e^{-2i\theta} + O(\epsilon^2)$ ha parte immaginaria negativa, dunque $\wp(R)$ sta nel semipiano inferiore, mentre $\wp(\bar R)$ e $\wp(-\bar R)$ stanno in quello superiore.

Sia $\operatorname{Im} w < 0$. Allora $\wp - w$ ha esattamente due zeri $z_0$ e $-z_0$ in un parallelogramma fondamentale, e non stanno sulle rette dove $\wp$ è reale. Quindi stanno in $R \cup (-R)$, ed esattamente uno dei due appartiene a $R$. Dunque $\wp$ manda $R$ biunivocamente sul semipiano inferiore. L'applicazione inversa trasforma il semipiano in un rettangolo, come fa l'applicazione di Schwarz-Christoffel dell'@alg:conf-schwarz-christoffel, con i quattro vertici che vanno in $\infty, e_1, e_2, e_3$.
:::

::: solution exr:ell-group-law
(a) Sia $w \equiv z$ con $z$ non semiperiodo, quindi $\wp'(z) \ne 0$. La tangente in $\Phi(z)$ ha pendenza $m = \frac{12 \wp(z)^2 - g_2}{2\wp'(z)} = \frac{\wp''(z)}{\wp'(z)}$. Allora $f(u) = \wp'(u) - m\wp(u) - b$ soddisfa $f(z) = 0$ e $f'(z) = \wp''(z) - m\wp'(z) = 0$, uno zero doppio in $z$. Per il @thm:ell-abel il suo terzo zero è $-2z$, quindi la tangente incontra di nuovo la curva in $\Phi(-2z)$, e $\Phi(z) + \Phi(z) = \Phi(2z)$. Se $z$ è un semiperiodo, la tangente è verticale, $\Phi(z) + \Phi(z) = O = \Phi(2z)$. Se $w \equiv -z$, allora $\Phi(w)$ è il riflesso di $\Phi(z)$, e la somma è $O = \Phi(0)$. Se $w \equiv 0$, allora $\Phi(z) + O = \Phi(z)$, poiché la retta verticale per $\Phi(z)$ incontra di nuovo la curva nel suo riflesso.

(b) Per (a) e per il @thm:ell-addition, $P + Q = \Phi(\Phi^{-1}(P) + \Phi^{-1}(Q))$ per ogni $P, Q \in E$, con la biiezione $\Phi$ della @prop:ell-torus-curve. Quindi la somma su $E$ è la legge di gruppo di $\mathbb{C}/\Lambda$ trasportata tramite $\Phi$. È associativa e commutativa, $O$ è elemento neutro e $(x, -y)$ è l'opposto di $(x, y)$.

(c) Usa $x_3 = \frac{m^2}{4} - x_1 - x_2$ e la retta per $y$. Per $P + P$: $m = \frac{12 \cdot 0 - 4}{2 \cdot 2} = -1$, quindi $x = \frac14$ e la retta $y = 2 - x$ dà $y = \frac74$. Dunque $P + P = (\frac14, -\frac74)$. Aggiungendo $Q$: $m = \frac{2 + 7/4}{1 - 1/4} = 5$, $x = \frac{25}{4} - \frac14 - 1 = 5$ e la retta dà $y = 22$, quindi $(P + P) + Q = (5, -22)$. Dall'altra parte, $P + Q = (-1, -2)$ per il @chk:ell-curves. Aggiungendo $P$: $m = \frac{2 + 2}{0 + 1} = 4$, $x = 4 - 0 + 1 = 5$, la retta $y = 4x + 2$ dà $y = 22$ e $P + (P + Q) = (5, -22)$. Infatti $4 \cdot 125 - 20 + 4 = 484 = 22^2$.
:::

::: solution exr:ell-lemniscate
(a) e (b). Parti dal reticolo quadrato $\Lambda_i$. Per il @chk:ell-differential-equation e per l'@eq:ell-half-period, i suoi invarianti sono $g_2 = 4 e_1^2$, $g_3 = 0$ con $e_1 = \varpi^2$, dove $\varpi = \pi/M(\sqrt2, 1)$ come nella @sec:ell-integrals. Per l'@eq:ell-scaling il reticolo $\Lambda = \varpi \Lambda_i = \mathbb{Z}\varpi + \mathbb{Z} i\varpi$ ha $g_2 = 4$, $g_3 = 0$, ed $e_1 = 1$, $e_2 = 0$, $e_3 = -1$. È rettangolare con $\omega_1 = \varpi$. Sostituisci ora $t = s^{-1/2}$ nella lunghezza d'arco:
$$ \int_0^r \frac{dt}{\sqrt{1 - t^4}} = \int_{1/r^2}^{\infty} \frac{ds}{2\sqrt{s^3 - s}} = \int_{1/r^2}^{\infty} \frac{ds}{\sqrt{4 s^3 - 4 s}} . $$
Per l'@eq:ell-inversion il secondo membro è $u$ esattamente quando $\wp(u) = 1/r^2$, per $0 < u \le \frac{\varpi}{2}$. Quindi $\operatorname{sl}(u)^2 = 1/\wp(u)$. Per $r = 1$ questo dà anche $\frac{\varpi}{2} = \int_0^1 \frac{dt}{\sqrt{1 - t^4}}$, il semiperiodo.

(c) Sia $q = \wp(\frac{\varpi}{4})$. Per l'@exr:ell-duplication con $g_2 = 4$ e $g_3 = 0$, si ha $1 = e_1 = \wp(\frac{\varpi}{2}) = \frac{(q^2 + 1)^2}{4q(q^2 - 1)}$. Quindi $q^4 - 4q^3 + 2q^2 + 4q + 1 = (q^2 - 2q - 1)^2 = 0$, e $q = 1 \pm \sqrt2$. Poiché $\wp > e_1 = 1$ su $(0, \frac{\varpi}{2})$, si ha $q = 1 + \sqrt 2$ e $\operatorname{sl}(\frac{\varpi}{4})^2 = \frac{1}{1 + \sqrt2} = \sqrt2 - 1$. Il numero $\sqrt{\sqrt2 - 1}$ si ottiene da $1$ mediante radici quadrate, quindi è costruibile con riga e compasso. Abel dimostrò che la lemniscata può essere divisa in $n$ archi uguali con riga e compasso per gli stessi valori di $n$ per cui ciò è possibile per la circonferenza [@abel1827b].
:::

::: solution exr:ell-wp-compute
Il programma fornisce, in $z = 0.3 + 0.2i$ e con $n = 200$, $\wp(z) \approx 2.962327 - 6.241745 i$ con la stima dell'errore $9.6 \cdot 10^{-5}$, $\wp'(z) \approx 10.58319 + 47.06282 i$ con la stima dell'errore $7.1 \cdot 10^{-4}$, $g_2 \approx 104.8414 + 17.9890 i$ e $g_3 \approx 399.1063 - 79.6318 i$. Il residuo $|\wp'^2 - 4\wp^3 + g_2\wp + g_3|$ vale $0.024$, $0.0061$, $0.0015$ e $0.00039$ per $n = 25, 50, 100, 200$. Decresce di un fattore $4$ quando $n$ raddoppia, come $n^{-2}$, la stessa velocità delle stime dell'errore. Nei semiperiodi $\frac12$, $\frac{1.4 + 1.1i}{2}$ e $\frac{0.4 + 1.1i}{2}$ i valori $|\wp'|$ per $n = 200$ sono $2.0 \cdot 10^{-5}$, $3.6 \cdot 10^{-5}$ e $2.3 \cdot 10^{-5}$, ben al di sotto delle stime $1.0 \cdot 10^{-3}$, $1.8 \cdot 10^{-3}$ e $1.2 \cdot 10^{-3}$.
:::

::: solution exr:ell-lean
La parità è `PeriodPair.weierstrassP_neg`. Per il semiperiodo, $\wp'$ è dispari e ha periodo $\omega_1$, quindi $\wp'(\frac{\omega_1}{2}) = \wp'(-\frac{\omega_1}{2} + \omega_1) = \wp'(-\frac{\omega_1}{2}) = -\wp'(\frac{\omega_1}{2})$. La dimostrazione qui sotto è stata verificata con Mathlib.

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

open PeriodPair

example (L : PeriodPair) (z : ℂ) : L.weierstrassP (-z) = L.weierstrassP z :=
  L.weierstrassP_neg z

example (L : PeriodPair) : L.derivWeierstrassP (L.ω₁ / 2) = 0 := by
  have h1 := L.derivWeierstrassP_neg (L.ω₁ / 2)
  have h2 := L.derivWeierstrassP_add_coe (-(L.ω₁ / 2)) ⟨L.ω₁, L.ω₁_mem_lattice⟩
  have h3 : -(L.ω₁ / 2) + ((⟨L.ω₁, L.ω₁_mem_lattice⟩ : L.lattice) : ℂ) = L.ω₁ / 2 := by
    show -(L.ω₁ / 2) + L.ω₁ = L.ω₁ / 2
    ring
  rw [h3, h1] at h2
  linear_combination h2 / 2
```
:::
