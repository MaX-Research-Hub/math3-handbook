---
title: Soluzioni
source: content/N5-complex-analysis/01-holomorphic/solutions.md
source_hash: "0dfe85f1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hol-complex-field
1. $(1 + 2i)(3 - i) = 3 - i + 6i - 2i^2 = 5 + 5i$. Inoltre $(1 + i)^2 = 2i$, quindi $(1 + i)^4 = (2i)^2 = -4$. Per l'@eq:hol-inverse, $1/(3 + 4i) = (3 - 4i)/25$.
2. Per $z \neq 0$ si ha $z \bar z = |z|^2$, quindi $1/z = \bar z / |z|^2$. Ciò coincide con $\bar z$ esattamente quando $|z|^2 = 1$. Il numero $0$ non ha inverso e ha modulo $0$, quindi non appartiene a nessuno dei due insiemi.
3. La dimostrazione del @thm:hol-triangle dà $|z + w|^2 = |z|^2 + 2 \operatorname{Re}(z \bar w) + |w|^2$. L'uguaglianza vale esattamente quando $\operatorname{Re}(z \bar w) = |z \bar w|$, cioè quando $z \bar w$ è un numero reale $\ge 0$. Per $z, w \neq 0$ questo significa $w = tz$ con un numero reale $t > 0$, come nell'@exr:hol-parallelogram.
:::

::: answer chk:hol-polar
1. $-\sqrt3 + i = 2(\cos\frac{5\pi}{6} + i \sin\frac{5\pi}{6})$ con $\operatorname{Arg} = \frac{5\pi}{6}$. $-2i = 2(\cos(-\frac\pi2) + i \sin(-\frac\pi2))$ con $\operatorname{Arg} = -\frac\pi2$. $-1 - i = \sqrt2 (\cos(-\frac{3\pi}{4}) + i \sin(-\frac{3\pi}{4}))$ con $\operatorname{Arg} = -\frac{3\pi}{4}$.
2. $-8 = 8(\cos\pi + i \sin\pi)$, quindi l'@eq:hol-roots dà $2(\cos\frac{\pi + 2\pi k}{3} + i \sin\frac{\pi + 2\pi k}{3})$ per $k = 0, 1, 2$. Queste sono $1 + \sqrt3 i$, $-2$ e $1 - \sqrt3 i$.
3. Sia $S$ la somma ed $e_1 = \cos\frac{2\pi}{n} + i \sin\frac{2\pi}{n}$. La moltiplicazione per $e_1$ permuta le $n$-esime radici dell'unità, poiché $e_1 e_k = e_{k + 1}$ e $e_1 e_{n - 1} = e_0$. Quindi $e_1 S = S$. Poiché $e_1 \neq 1$ per $n \ge 2$, si ottiene $S = 0$.
:::

::: answer chk:hol-plane-topology
1. Il disco privato del centro è aperto e connesso per cammini, quindi è una regione. La striscia è aperta e convessa, quindi è una regione. Il terzo insieme è aperto, ma è l'unione dei quadranti aperti primo e terzo e non è connesso. Lungo un cammino da $1 + i$ a $-1 - i$ interno all'insieme, la parte reale cambierebbe segno, quindi si annullerebbe in un punto per il teorema dei valori intermedi. Quel punto non appartiene all'insieme. L'insieme $\mathbb{C} \setminus \mathbb{Z}$ è aperto poiché $\mathbb{Z}$ è chiuso, e ogni punto può essere unito a un punto della retta $\operatorname{Im} z = 1$ mediante un segmento, quindi è connesso per cammini ed è una regione.
2. La parte reale della serie è $\sum_{m \ge 1} (-1)^m / (2m)$ e la parte immaginaria è $\sum_{m \ge 0} (-1)^m / (2m + 1)$. Entrambe convergono per il criterio delle serie alterne, quindi la serie converge. Non converge assolutamente, poiché $|i^n / n| = 1/n$ e la serie armonica diverge.
3. $\big| |z_n| - |z| \big| \le |z_n - z|$ per il @thm:hol-triangle, e $|\bar z_n - \bar z| = |\overline{z_n - z}| = |z_n - z|$.
:::

::: answer chk:hol-riemann-sphere
1. $P(i) = \frac12 (0, 2, 0) = (0, 1, 0)$ e $P(1 + i) = \frac13 (2, 2, 1)$. Per l'@eq:hol-stereographic-inverse, $P^{-1}(0, -\frac35, \frac45) = (-\frac35 i) / \frac15 = -3i$.
2. Per l'@eq:hol-chordal, $\chi(0, \infty) = 2$, $\chi(1, -1) = 2 \cdot 2 / (\sqrt2 \sqrt2) = 2$ e $\chi(1, i) = 2\sqrt2 / 2 = \sqrt2$. Le prime due coppie sono punti antipodali di $S$.
3. L'equatore $X_3 = 0$ è l'immagine della circonferenza unitaria $|z| = 1$. La circonferenza $X_1 = 0$ è l'immagine dell'asse immaginario insieme a $\infty$.
:::

::: answer chk:hol-complex-derivative
1. Per la @prop:hol-rules, $\big( (z^2 + 1)^3 \big)' = 3(z^2 + 1)^2 \cdot 2z = 6z(z^2 + 1)^2$, e $\big( z/(z - i) \big)' = \big( (z - i) - z \big) / (z - i)^2 = -i/(z - i)^2$ per $z \neq i$.
2. $\big( f(h) - f(0) \big) / h = h \bar h / h = \bar h$, che tende a $0$. Quindi $f'(0) = 0$.
3. In nessun punto. Il rapporto $\operatorname{Re} h / h$ vale $1$ per $h$ reale e $0$ per $h$ immaginario, quindi non ha limite in $0$. Lo stesso vale in ogni punto $a$, poiché $\operatorname{Re}(a + h) - \operatorname{Re} a = \operatorname{Re} h$.
:::

::: answer chk:hol-cauchy-riemann
1. $z^3 = x^3 - 3xy^2 + i(3x^2 y - y^3)$. Quindi $u_x = 3x^2 - 3y^2 = v_y$ e $u_y = -6xy = -v_x$.
2. Qui $u = x^2 + a y^2$ e $v = bxy$. L'equazione $u_x = v_y$ diventa $2x = bx$, quindi $b = 2$. L'equazione $u_y = -v_x$ diventa $2ay = -by = -2y$, quindi $a = -1$. La funzione è allora $z^2$.
3. Per la regola del prodotto della @sec:hol-cauchy-riemann, con $\partial z / \partial \bar z = 0$ e $\partial \bar z / \partial \bar z = 1$, si ottiene $\partial (z^2 \bar z) / \partial \bar z = z^2$. Questa si annulla solo in $0$. La funzione ha derivate parziali continue, quindi ha una derivata totale ovunque, e per il @thm:hol-cauchy-riemann è derivabile in senso complesso esattamente in $0$.
:::

::: answer chk:hol-holomorphic
1. Su $\mathbb{C} \setminus \{i, -i\}$, dove $z^2 + 1 \neq 0$.
2. Sia $f^2 = c$. Allora $|f| = \sqrt{|c|}$ è costante, quindi $f$ è costante per la @prop:hol-modulus-constant.
3. No. Se $f = u + iv$ fosse olomorfa, allora $v_y = u_x = 2x$ e $v_x = -u_y = -2y$. Queste derivate parziali prime di $v$ hanno derivate parziali continue, e $\partial_x v_y = 2$ mentre $\partial_y v_x = -2$. Ciò contraddice il @thm:schwarz. Inoltre $\Delta u = 4 \neq 0$, quindi $u$ non è armonica.
:::

::: answer chk:hol-pictures
1. Per $z = t(1 + i)$ con $t$ reale si ottiene $z^2 = 2t^2 i$, quindi l'immagine tramite $z^2$ è la semiretta $\{ si : s \ge 0 \}$, coperto due volte. Per $t \neq 0$ si ha $1/z = (1 - i)/(2t)$, quindi l'immagine tramite $1/z$ è la retta $y = -x$ priva di $0$; il punto $0$ della retta va a $\infty$.
2. $1/z = (x - iy)/(x^2 + y^2)$. Per $c \neq 0$ la curva $x/(x^2 + y^2) = c$ è la circonferenza di centro $\frac{1}{2c}$ e raggio $\frac{1}{2|c|}$, priva del punto $0$. Per $d \neq 0$ la curva $-y/(x^2 + y^2) = d$ è la circonferenza di centro $-\frac{i}{2d}$ e raggio $\frac{1}{2|d|}$, priva di $0$. I livelli $0$ sono i due assi privi di $0$. Due circonferenze con centri $p$ sull'asse reale e $q$ sull'asse immaginario e raggi $|p|$ e $|q|$ soddisfano $|p - q|^2 = |p|^2 + |q|^2$. Quindi in ogni punto comune i raggi sono ortogonali, e lo sono anche le circonferenze. Ciò è coerente con il @cor:hol-orthogonal-levels, poiché $(1/z)' = -1/z^2 \neq 0$.
3. Il passo $k = n/2$ dà $z = 0$, dove $1/z$ non è finito. Il programma chiude lì il pezzo e disegna due pezzi, sui segmenti $[-\frac n2, -1]$ e $[1, \frac n2]$ dell'asse reale. I punti più vicini a $0$ danno passi lunghi dell'immagine; quando un passo è più lungo di $J$, anche lì si chiude un pezzo, e i pezzi con un solo punto vengono scartati. Il programma non unisce mai i due pezzi attraverso $\infty$.
:::

## Esercizi

::: solution exr:hol-arithmetic
1. $(1 + 5i)(2 - i) = 2 - i + 10i - 5i^2 = 7 + 9i$, e la somma è $10 + 7i$.
2. $\dfrac{1 + i}{2 - 3i} = \dfrac{(1 + i)(2 + 3i)}{13} = \dfrac{-1 + 5i}{13}$.
3. $2027 = 4 \cdot 506 + 3$, quindi $i^{2027} = i^3 = -i$. Inoltre $(1 - i)^2 = -2i$, quindi $(1 - i)^{10} = (-2i)^5 = -32 i^5 = -32 i$.
:::

::: solution exr:hol-moduli
1. $|3 + 4i| = 5$, $|(1 + i)^7| = (\sqrt2)^7 = 8\sqrt2$, e il terzo modulo è $|2 + i|^3 / |1 - 2i|^2 = 5^{3/2} / 5 = \sqrt5$.
2. La coniugazione conserva i prodotti e $\bar 1 = 1$, quindi $\bar z \cdot \overline{1/z} = \overline{z \cdot (1/z)} = 1$, e $\overline{1/z} = 1/\bar z$. Per $n \ge 0$, $|z^n| = |z|^n$ segue da $|zw| = |z||w|$ per induzione. Inoltre $|z| \cdot |1/z| = 1$, quindi $|z^{-n}| = |1/z^n| = 1/|z|^n$.
3. Il primo insieme è l'insieme dei punti equidistanti da $1$ e $-1$, cioè l'asse immaginario. Poiché $|z - i|^2 - |z + i|^2 = -4 \operatorname{Im} z$, il secondo insieme è il semipiano superiore $\operatorname{Im} z > 0$.
:::

::: solution exr:hol-polar-roots
1. $1 - \sqrt3 i = 2(\cos(-\frac\pi3) + i \sin(-\frac\pi3))$ con $\operatorname{Arg} = -\frac\pi3$, e $-5 = 5(\cos\pi + i \sin\pi)$ con $\operatorname{Arg} = \pi$.
2. $(1 - \sqrt3 i)^6 = 2^6 (\cos(-2\pi) + i \sin(-2\pi)) = 64$.
3. $i = \cos\frac\pi2 + i \sin\frac\pi2$, quindi le radici cubiche hanno argomenti $\frac\pi6$, $\frac{5\pi}{6}$ e $\frac{3\pi}{2}$. Sono $\frac{\sqrt3}{2} + \frac i2$, $-\frac{\sqrt3}{2} + \frac i2$ e $-i$. Poi $-16 = 16(\cos\pi + i \sin\pi)$, quindi le radici quarte sono $2(\cos(\frac\pi4 + \frac{k\pi}{2}) + i \sin(\frac\pi4 + \frac{k\pi}{2}))$. Sono i quattro numeri $\pm\sqrt2 \pm \sqrt2 i$.
:::

::: solution exr:hol-cr-check
1. $u = x^3 - 3xy^2 - 2x$ e $v = 3x^2 y - y^3 - 2y$. Allora $u_x = 3x^2 - 3y^2 - 2 = v_y$ e $u_y = -6xy = -v_x$. Le derivate parziali sono continue, quindi per il @thm:hol-cr-sufficient la funzione $f$ è olomorfa su $\mathbb{C}$, con $f' = 3z^2 - 2$.
2. Ponendo $r^2 = x^2 + y^2$ si ha $u = x/r^2$ e $v = -y/r^2$. Allora $u_x = (y^2 - x^2)/r^4 = v_y$ e $u_y = -2xy/r^4 = -v_x$, e queste sono continue su $\mathbb{C} \setminus \{0\}$. Quindi $f$ è olomorfa lì, con $f' = u_x + i v_x = -(x - iy)^2 / r^4 = -\bar z^2 / |z|^4 = -1/z^2$.
3. $u = x^2$ e $v = y^2$, quindi $u_y = 0 = -v_x$, e $u_x = v_y$ diventa $2x = 2y$. Le derivate parziali sono continue, quindi $f$ ha derivata totale in ogni punto (@thm:c1-implies-differentiable). Per il @thm:hol-cauchy-riemann, $f$ è derivabile in senso complesso esattamente sulla retta $y = x$, con $f'(x + ix) = 2x$. La retta non contiene alcun disco, quindi $f$ non è olomorfa su nessun insieme aperto.
:::

::: solution exr:hol-parallelogram
1. $|z \pm w|^2 = |z|^2 \pm 2 \operatorname{Re}(z \bar w) + |w|^2$. Somma le due equazioni. I punti $0$, $z$, $z + w$ e $w$ sono i vertici di un parallelogramma con diagonali $z + w$ e $z - w$. Dunque la legge afferma che i quadrati delle due diagonali hanno la stessa somma dei quadrati dei quattro lati.
2. Dalla punto 1, l'uguaglianza vale esattamente quando $\operatorname{Re}(z \bar w) = |z||w| = |z \bar w|$, cioè quando $z \bar w = s$ è un numero reale $> 0$. Allora $w = s / \bar z = (s / |z|^2) z$. Viceversa, $w = tz$ con $t > 0$ dà $|z + w| = (1 + t)|z| = |z| + |w|$.
3. $|1 - \bar w z|^2 = 1 - 2 \operatorname{Re}(\bar w z) + |w|^2 |z|^2$ e $|z - w|^2 = |z|^2 - 2 \operatorname{Re}(z \bar w) + |w|^2$. I termini centrali sono uguali, quindi la differenza è $1 + |z|^2 |w|^2 - |z|^2 - |w|^2 = (1 - |z|^2)(1 - |w|^2) > 0$. Poiché $|\bar w z| < 1$, il numero $1 - \bar w z$ non è $0$, e dividendo per $|1 - \bar w z|^2$ si ottiene la disuguaglianza.
:::

::: solution exr:hol-inversion-sphere
1. $1/z = \bar z / |z|^2 = (x - iy)/|z|^2$ e $|1/z|^2 = 1/|z|^2$. Moltiplica il numeratore e il denominatore per $|z|^2$:
$$ P(1/z) = \frac{(2x, \; -2y, \; 1 - |z|^2)}{|z|^2 + 1} = R(P(z)) . $$
Inoltre $R(0, 0, -1) = (0, 0, 1)$, quindi $R$ scambia $P(0)$ e $P(\infty) = N$.
2. Sia $J$ l'applicazione $z \mapsto 1/z$ di $\hat{\mathbb{C}}$. Il punto 1 dà $P \circ J = R \circ P$. La rotazione $R$ conserva le distanze, quindi $\chi(Jz, Jw) = |R P(z) - R P(w)| = |P(z) - P(w)| = \chi(z, w)$.
3. Sia $C$ una circonferenza di $\mathbb{C}$, oppure una retta insieme a $\infty$. Per il @thm:hol-stereographic-circles, $P(C)$ è una circonferenza su $S$, la sezione con un piano $\Pi$. Allora $R(P(C))$ è la sezione di $S$ con il piano $R(\Pi)$, di nuovo una circonferenza. Di nuovo per il teorema, $J(C) = P^{-1}(R(P(C)))$ è una circonferenza di $\mathbb{C}$, oppure una retta insieme a $\infty$. È una retta esattamente quando contiene $\infty = J(0)$, cioè quando $C$ passa per $0$.
:::

::: solution exr:hol-where-differentiable
1. $u = x^2 + y^2$ e $v = 0$, quindi l'@eq:hol-cauchy-riemann dà $2x = 0$ e $2y = 0$. Le derivate parziali sono continue, perciò $f$ ha una derivata totale ovunque e per il @thm:hol-cauchy-riemann è derivabile in senso complesso solo in $0$, dove $f'(0) = 0$.
2. $z \operatorname{Re} z = x^2 + ixy$, quindi $u_x = 2x$, $v_y = x$, $u_y = 0$ e $v_x = y$. Le equazioni danno $x = 0$ e $y = 0$. Dunque $f$ è derivabile in senso complesso solo in $0$, con $f'(0) = 0$, e non è olomorfa su nessun insieme aperto.
3. $f$ si annulla su entrambi gli assi, quindi $u_x = u_y = 0$ in $0$, e $v = 0$. Le equazioni sono quindi soddisfatte in $0$. Per $t > 0$ reale e $h = t(1 + i)$ si ottiene $\big( f(h) - f(0) \big)/h = t / (t(1 + i)) = (1 - i)/2$, mentre per $h$ reale il rapporto è $0$. Quindi il rapporto non ha limite in $0$. Per il @thm:hol-cauchy-riemann, $f$ non ha derivata totale in $0$.
:::

::: solution exr:hol-harmonic-conjugate
1. $u_{xx} + u_{yy} = 6x - 6x = 0$. Le equazioni richiedono $v_y = u_x = 3x^2 - 3y^2$, quindi $v = 3x^2 y - y^3 + \varphi(x)$. Poi $v_x = 6xy + \varphi'(x)$ deve essere uguale a $-u_y = 6xy$, dunque $\varphi$ è una costante $c$. Quindi $v = 3x^2 y - y^3 + c$ e $u + iv = z^3 + ic$.
2. $\Delta u = e^x \cos y - e^x \cos y - 0 = 0$. Poi $v_y = u_x = e^x \cos y - 2y$ dà $v = e^x \sin y - y^2 + \varphi(x)$, e $v_x = e^x \sin y + \varphi'(x) = -u_y = e^x \sin y + 2x$ dà $\varphi = x^2 + c$. Quindi $u + iv = E(z) + iz^2 + ic$, dove $E$ è la funzione dell'@ex:hol-exponential-cr.
3. $\Delta u = 2 + 4 = 6 \neq 0$. Come nella risposta al @chk:hol-holomorphic, una funzione $v$ con $v_y = u_x = 2x$ e $v_x = -u_y = -4y$ avrebbe $\partial_x v_y = 2$ e $\partial_y v_x = -4$, in contraddizione con il @thm:schwarz.
:::

::: solution exr:hol-grid-compute
1. L'applicazione è $f(z) = 1 - 2/(z + 1)$, con il polo $-1$, e $f(-1) = \infty$, $f(\infty) = 1$. Le rette $x = -1$ e $y = 0$ passano per il polo. Su queste rette il programma incontra valori non finiti, oppure passi lunghi vicino al polo, e quindi chiude un pezzo lì e disegna ogni immagine in due pezzi. Per esempio $f(-1 + iy) = 1 + 2i/y$, quindi la retta $x = -1$ va nella retta $\operatorname{Re} w = 1$, e il programma disegna le due parti $\operatorname{Im} w \ge \frac12$ e $\operatorname{Im} w \le -\frac12$. L'asse reale va nell'asse reale. Le altre rette vanno in circonferenze per $1$, per l'@exr:hol-inversion-sphere e dalla forma di $f$.
2. L'asse immaginario va nella circonferenza unitaria privata del punto $1$, e il semipiano destro nel disco unitario aperto. Infatti $|f(z)| < 1$ esattamente quando $|z - 1| < |z + 1|$, cioè quando $\operatorname{Re} z > 0$, e $|f(z)| = 1$ esattamente quando $\operatorname{Re} z = 0$. Viceversa, per $w \neq 1$ il numero $z = (1 + w)/(1 - w)$ soddisfa $f(z) = w$ e $\operatorname{Re} z = (1 - |w|^2)/|1 - w|^2$, che è positivo per $|w| < 1$ e $0$ per $|w| = 1$.
3. Qui $f'(z) = 2/(z + 1)^2$ e $f'(2 + i) = 2/(8 + 6i) = 0.16 - 0.12i$. Il programma dà difetti di circa $5.0 \cdot 10^{-6}$, $5.0 \cdot 10^{-10}$ e $4.2 \cdot 10^{-11}$. Il rapporto centrale ha un errore dell'ordine di $h^2$ per la formula di Taylor, quindi il difetto diminuisce prima di un fattore $10^{-4}$ quando $h$ diminuisce di un fattore $10^{-2}$. Per $h$ piccolo l'errore di arrotondamento, dell'ordine di $10^{-16}/h$, diventa maggiore, e con $h = 10^{-8}$ il difetto ricresce fino a circa $7 \cdot 10^{-9}$.
:::

::: solution exr:hol-lean
La norma in Mathlib è il modulo, e i lemmi per i campi normati e gli spazi con prodotto interno valgono anche per $\mathbb{C}$. Il lemma `Complex.mul_conj` dà $z \bar z$ come numero reale `Complex.normSq z`, e `Complex.normSq_eq_norm_sq` lo trasforma in `‖z‖ ^ 2`. La legge del parallelogramma vale in ogni spazio con prodotto interno su $\mathbb{R}$, e $\mathbb{C}$ lo è.

```lean
import Mathlib
open ComplexConjugate

example (z w : ℂ) : ‖z * w‖ = ‖z‖ * ‖w‖ := norm_mul z w

example (z w : ℂ) : ‖z + w‖ ≤ ‖z‖ + ‖w‖ := norm_add_le z w

example (z : ℂ) : z * conj z = ((‖z‖ ^ 2 : ℝ) : ℂ) := by
  rw [Complex.mul_conj, Complex.normSq_eq_norm_sq]

example (z w : ℂ) : ‖z + w‖ ^ 2 + ‖z - w‖ ^ 2 = 2 * ‖z‖ ^ 2 + 2 * ‖w‖ ^ 2 := by
  have := parallelogram_law_with_norm ℝ z w
  nlinarith [this]
```

Il lemma `parallelogram_law_with_norm` enuncia la legge con prodotti del tipo `‖z + w‖ * ‖z + w‖`, e `nlinarith` li trasforma in quadrati.
:::

::: solution exr:hol-cr-polar
1. Sia $\omega = \cos\theta_0 + i \sin\theta_0$, quindi $a = r_0 \omega$. Sia $\gamma$ una curva derivabile con $\gamma(t_0) = a$. Per l'@eq:hol-linear-approximation, $f(\gamma(t)) - f(a) = \big( f'(a) + r(\gamma(t) - a) \big) (\gamma(t) - a)$. Dividi per $t - t_0$ e fai tendere $t$ a $t_0$: allora $(f \circ \gamma)'(t_0) = f'(a) \gamma'(t_0)$. Per il raggio $\gamma(r) = r\omega$ si ottiene $U_r + i V_r = f'(a) \omega$. Per la circonferenza $\gamma(\theta) = r_0(\cos\theta + i \sin\theta)$ si ha $\gamma'(\theta_0) = i r_0 \omega$, quindi $U_\theta + i V_\theta = i r_0 f'(a) \omega = i r_0 (U_r + i V_r)$. Confronta le parti reale e immaginaria: $U_\theta = -r_0 V_r$ e $V_\theta = r_0 U_r$.
2. Da $U_r + i V_r = f'(a) \omega$ e $\bar\omega \omega = 1$.
3. Con $U = \ln r$ e $V = \theta$ si ha $U_r = 1/r = V_\theta / r$ e $V_r = 0 = -U_\theta / r$. Per $\theta = \operatorname{Arg} z \in (-\pi, \pi)$ la formula $\tan(\theta/2) = \sin\theta / (1 + \cos\theta) = y/(|z| + x)$ dà $\operatorname{Arg} z = 2\arctan\big( y/(|z| + x) \big)$, poiché $|z| + x > 0$ fuori da $(-\infty, 0]$. Un calcolo dà $v_x = -y/|z|^2$ e $v_y = x/|z|^2$, e con $u = \frac12 \ln(x^2 + y^2)$ si ha $u_x = x/|z|^2$ e $u_y = y/|z|^2$. Queste sono continue e soddisfano l'@eq:hol-cauchy-riemann, quindi $f$ è olomorfa per il @thm:hol-cr-sufficient. Per il punto 2, $f'(a) = \bar\omega \cdot \frac{1}{r_0} = 1/a$.
:::

::: solution exr:hol-line-constant
1. La funzione $g = (f - c)/w$ è olomorfa su $U$ e a valori reali, quindi $\operatorname{Im} g = 0$ è costante. Per la @prop:hol-modulus-constant, $g$ è costante, e lo è anche $f = c + wg$.
2. Per $f = u + iv$, si ha $(a - ib)(u + iv) = (au + bv) + i(av - bu)$. Dunque $\operatorname{Re}\big( (a - ib) f \big) = 0$, e $(a - ib) f$ è costante per la @prop:hol-modulus-constant. Poiché $a - ib \neq 0$, $f$ è costante.
3. La funzione $(f + \bar f)/2 = \operatorname{Re} f$ è allora olomorfa a valori reali. Per il punto 1 essa è costante, e quindi $f$ è costante per la @prop:hol-modulus-constant.
:::

::: solution exr:hol-angles
1. Come nella soluzione dell'@exr:hol-cr-polar, $(f \circ \gamma_j)'(0) = f'(a) \gamma_j'(0)$, e queste velocità non sono $0$. Il rapporto delle nuove velocità è $f'(a) \gamma_2'(0) / \big( f'(a) \gamma_1'(0) \big) = \gamma_2'(0) / \gamma_1'(0)$, quindi l'angolo è lo stesso.
2. Le curve $\bar\gamma_j$ hanno per velocità $\overline{\gamma_j'(0)}$, con rapporto $\overline{\gamma_2'(0) / \gamma_1'(0)}$. La coniugazione cambia il segno di ogni argomento (@def:hol-argument).
3. Siano le rette $\{ t v_j : t \in \mathbb{R} \}$ con $|v_j| = 1$ e $v_2 / v_1 = \cos\alpha + i \sin\alpha$. Le loro immagini sono i raggi $\{ s v_j^2 : s \ge 0 \}$, e per la @prop:hol-polar-product si ha $v_2^2 / v_1^2 = \cos 2\alpha + i \sin 2\alpha$. Nella @fig:hol-level-curves l'insieme $u = 0$ è la coppia di diagonali, che $z^2$ manda sull'asse immaginario, e l'insieme $v = 0$ è la coppia di assi, che $z^2$ manda sull'asse reale. I raggi nell'immagine si incontrano con angolo $\pi/2$, quindi le rette in $0$ si incontrano con angolo $\pi/4$. Il punto 1 non si applica, poiché $f'(0) = 0$.
:::

::: solution exr:hol-looman
1. Se le derivate parziali sono continue, si applica il @thm:hol-cr-sufficient. In generale le quattro derivate parziali non necessariamente sono continue, e una funzione con derivate parziali non necessariamente ha una derivata totale. Quindi la dimostrazione non può usare il @thm:hol-cauchy-riemann. La dimostrazione di Looman e Menchoff usa il teorema di Baire sulla categoria.
2. Sia $E$ la funzione dell'@ex:hol-exponential-cr. Allora $g(w) = E(-w)$, quindi $g$ è intera per la @prop:hol-rules. L'applicazione $z \mapsto 1/z^4$ è olomorfa su $\mathbb{C} \setminus \{0\}$, e lo è anche $f$, per la regola della catena della @prop:hol-rules.
3. Per $t \neq 0$ reale, $t^4$ e $(it)^4$ sono entrambi uguali al numero reale $t^4$, quindi $f(t) = f(it) = g(t^{-4}) = e^{-1/t^4}$. Poiché $e^s \ge s$ per $s > 0$, si ha $0 < e^{-1/t^4} \le t^4$. Quindi i quozienti $f(t)/t$ e $f(it)/t$ tendono a $0$, e $u_x = v_x = u_y = v_y = 0$ in $0$. Negli altri punti vale l'@eq:hol-cauchy-riemann per il punto 2 e il @thm:hol-cauchy-riemann.
4. Per $z = t(1 + i)/\sqrt2$ si ha $z^2 = t^2 i$ e $z^4 = -t^4$. Quindi $f(z) = g(-t^{-4}) = e^{1/t^4}$, che tende a $\infty$ per $t \to 0$. Quindi $f$ non è continua in $0$, e per la @prop:hol-linear-approximation non è derivabile in senso complesso in quel punto.
:::

::: solution exr:hol-no-three
1. $|L_x y|^2 = |x|^2 |y|^2$ per ogni $y$ significa che $\langle (L_x^{\mathsf T} L_x - |x|^2 I) y, y \rangle = 0$ per ogni $y$. La matrice $L_x^{\mathsf T} L_x - |x|^2 I$ è simmetrica, e una matrice simmetrica $B$ con $\langle By, y \rangle = 0$ per ogni $y$ è $0$, come mostra $\langle B(y + y'), y + y' \rangle = 0$.
2. $L_{u + tv} = L_u + t L_v$ per bilinearità, e $|u + tv|^2 = 1 + t^2$. Il punto 1 dà $L_u^{\mathsf T} L_u + t (L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u) + t^2 L_v^{\mathsf T} L_v = (1 + t^2) I$. Con $L_u^{\mathsf T} L_u = L_v^{\mathsf T} L_v = I$ resta $t(L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u) = 0$ per ogni $t$.
3. $A^{\mathsf T} = L_v^{\mathsf T} L_u = -A$ per il punto 2. La matrice quadrata $L_u$ soddisfa $L_u^{\mathsf T} L_u = I$, quindi è ortogonale e anche $L_u L_u^{\mathsf T} = I$. Allora $A^{\mathsf T} A = L_v^{\mathsf T} L_u L_u^{\mathsf T} L_v = L_v^{\mathsf T} L_v = I$. Dunque $A^2 = -A^{\mathsf T} A = -I$.
4. $(\det A)^2 = \det(-I) = (-1)^3 = -1$, il che è impossibile per il numero reale $\det A$. In $\mathbb{R}^2$ si ottiene $\det(-I) = 1$, e non c'è contraddizione: per $u = 1$ e $v = i$ la matrice $A$ è la rotazione di $\pi/2$, la moltiplicazione per $i$.
:::
