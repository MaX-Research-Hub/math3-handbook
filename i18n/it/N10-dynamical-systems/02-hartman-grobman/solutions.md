---
title: Soluzioni
source: content/N10-dynamical-systems/02-hartman-grobman/solutions.md
source_hash: "4db379c5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hgr-linear-maps
1. $\operatorname{diag}(2, 1)$ ha autovalore $1$ e non è iperbolica. $\operatorname{diag}(3, \frac13)$ è iperbolica, con $E^u$ l'asse $x$ e $E^s$ l'asse $y$. La matrice con righe $(1, 1)$ e $(1, 0)$ ha autovalori $\phi = \frac{1 + \sqrt 5}{2}$ e $-1/\phi$, poiché $\mu^2 - \mu - 1 = 0$. È iperbolica, con $E^u$ generato da $(\phi, 1)$ e $E^s$ generato da $(-1/\phi, 1)$.
2. $\gamma = \log 4 / \log \frac12 = -2$. La curva per $(1, 1)$ è $y = 1/x^2$ per $x > 0$.
3. La sua matrice ha $\mu^2 = -\frac14$, quindi gli autovalori sono $\pm \frac i2$, di modulo $\frac12$. Poiché $A^2 = -\frac14 I$, ogni due passi un punto $z$ va in $-z/4$: l'orbita gira attorno all'origine e in media si contrae di un fattore $\frac12$ a ogni passo.
:::

::: answer chk:hgr-hyperbolic
1. La derivata in $0$ è $\operatorname{diag}(\frac12, 3)$, quindi $0$ è un punto di sella.
2. Per $a = 0$ l'applicazione è $(1 + y, \, 0.3 x)$, con l'unico punto fisso $(\frac{10}{7}, \frac37)$. La derivata ha righe $(0, 1)$ e $(0.3, 0)$ e autovalori $\pm \sqrt{0.3} = \pm 0.5477$, quindi il punto fisso è un pozzo.
3. Sì: gli autovalori $e^{-1}$ e $e^{-2}$ sono minori di $1$, come prevede la @prop:hgr-time-one per un nodo stabile.
:::

::: answer chk:hgr-theorem
1. La parte stabile di $T(u)$ usa $u_s$ e $\Phi(u)_s$ calcolate in $f^{-1}(x)$, quindi $f^{-1}$ deve essere definita su tutto $\mathbb{R}^n$, e continua perché $T(u)$ sia continua.
2. Qui $F = (y^2, 0)$, quindi $u_u = 0$. La seconda coordinata di $f^{-k}(x, y)$ è $y/2^k$, quindi $u_s = -\sum_{k \ge 1} 2^{-(k-1)} y^2 4^{-k} = -\frac{y^2}{4} \cdot \frac87 = -\frac{2y^2}{7}$. Così $h(x, y) = (x - \frac27 y^2, \, y)$ e $h(f(x, y)) = (\frac x2 + y^2 - \frac87 y^2, \, 2y) = (\frac12 (x - \frac27 y^2), \, 2y)$.
3. Solo $h = I$: per il @lem:hgr-unique con $F = G = 0$ la soluzione $u = 0$ è l'unica limitata.
:::

::: answer chk:hgr-flows
1. $h_s(\mathbf{0}) = e^{-sB} h(\varphi_s(\mathbf{0})) = e^{-sB} h(\mathbf{0}) = \mathbf{0}$, poiché $\mathbf{0}$ è un equilibrio.
2. Lungo una soluzione, $z = y + c x^2$ ha $z' = 2y + x^2 - 2c x^2$, e $z' = 2z$ richiede $1 - 2c = 2c$, quindi $c = \frac14$ e $h(x, y) = (x, y + x^2/4)$.
3. Sì. Per dimostrare che $h_s - I$ è limitata si usa l'@eq:hgr-voc, che limita $\varphi_s - e^{sB}$, e si usa il fatto che $\varphi_s$ è un omeomorfismo per ogni $s$.
:::

::: answer chk:hgr-not-smooth
1. $h(x) = x^3$, poiché $(2x)^3 = 8x^3$.
2. $\frac19 = (\frac13)^2$ è una risonanza di ordine $2$. I prodotti $2^{-m_1} 3^{-m_2}$ con $m_1 + m_2 \ge 2$ non sono mai uguali a $\frac12$ o $\frac13$, quindi $\frac12$ e $\frac13$ non sono risonanti.
3. $h(f(x, y)) = (2x, \, 3y + x^2 + 4c x^2)$ e $A h(x, y) = (2x, \, 3y + 3c x^2)$, quindi $c = -1$.
:::

::: answer chk:hgr-periodic-orbits
1. $Df^2(p_0) = Df(p_1) Df(p_0) = \operatorname{diag}(\frac23, \frac34)$. Il ciclo è iperbolico e attrattivo, benché ogni fattore sia un punto di sella.
2. I moltiplicatori sono $1$, $e^{-0.4\pi} = 0.2846$ e $e^{-0.2\pi} = 0.5335$. Il ciclo è iperbolico e attrattivo.
3. Il flusso sposta i punti di $\Gamma$ lungo $\Gamma$, e $\varphi_T$ li fissa tutti, quindi il vettore tangente $\mathbf{f}(\mathbf{p})$ è un autovettore relativo a $1$. Un'applicazione sposta un punto periodico a salti, e non esiste una direzione che la dinamica lascia fissa.
:::

::: answer chk:hgr-koenigs
1. Con $w = 1/x$ l'applicazione diventa $w \mapsto (w + 1)/\lambda$, e $w + \frac{1}{1 - \lambda}$ è moltiplicata per $1/\lambda$. Quindi $\varphi(x) = \dfrac{(1 - \lambda) x}{1 - \lambda + x}$, che soddisfa $\varphi(0) = 0$, $\varphi'(0) = 1$ e $1/\varphi(f(x)) = 1/(\lambda \varphi(x))$.
2. Scrivi $\varphi = x + 4x^2 + \frac{32}{3} x^3 + c x^4 + \cdots$. Il coefficiente di $x^4$ in $\varphi(f(x))$ è $4 \cdot 1 + \frac{32}{3} \cdot \frac34 + \frac{c}{16} = 12 + \frac{c}{16}$, e viene da $f^2$, $f^3$ e $f^4$. Ponilo uguale a $\frac c2$: allora $c = \frac{192}{7}$.
3. La formula divide per $\lambda^n$. Per $\lambda = 0$ nessuna coniugazione con $x \mapsto \lambda x = 0$ può esistere, poiché $h \circ f = 0$ renderebbe $h$ costante.
:::

## Esercizi

::: solution exr:hgr-which-hyperbolic
La prima matrice è iperbolica, con $E^u$ l'asse $x$ e $E^s$ l'asse $y$. La rotazione di un angolo retto ha autovalori $\pm i$, e il taglio ha autovalore doppio $1$; nessuna delle due è iperbolica. La quarta matrice ha $\mu^2 - 3\mu + 1 = 0$, quindi $\mu = \frac{3 \pm \sqrt 5}{2}$, cioè $2.618$ e $0.382$. È iperbolica, con $E^u$ generato da $(\phi, 1)$ e $E^s$ generato da $(1, -\phi)$, dove $\phi = \frac{1 + \sqrt 5}{2}$. L'ultima matrice è una rotazione, con autovalori $0.6 \pm 0.8 i$ di modulo $1$, e non è iperbolica.
:::

::: solution exr:hgr-three-by-three
L'autovalore $3$ ha l'autospazio generalizzato generato da $e_1$ ed $e_2$, mentre $\frac12$ ha l'autovettore $e_3$. Quindi $E^u = \operatorname{span}(e_1, e_2)$ e $E^s = \operatorname{span}(e_3)$. L'orbita è $A^k x = (3^k + k 3^{k-1}, \, 3^k, \, 2^{-k})$ per ogni intero $k$. Per $k \to +\infty$ le prime due coordinate crescono come $k 3^{k-1}$ e $3^k$, mentre la terza tende a $0$. Per $k \to -\infty$ le prime due tendono a $0$ e la terza cresce come $2^{|k|}$. Il punto non appartiene a nessuno dei due sottospazi e l'orbita è illimitata in entrambe le direzioni, come dice la parte 3 della @prop:hgr-splitting.
:::

::: solution exr:hgr-time-one-eigenvalues
Se $B$ ha autovalori $\mu_1, \mu_2$, allora $e^B$ ha $e^{\mu_1}, e^{\mu_2}$, per la forma di Jordan o per la @prop:hgr-time-one. Poiché $|e^\mu| = e^{\operatorname{Re} \mu}$, il modulo è $1$ se e solo se $\operatorname{Re} \mu = 0$. La matrice $B$ con righe $(1, -1)$ e $(1, 1)$ ha autovalori $1 \pm i$, e $e^B = e \begin{pmatrix} \cos 1 & -\sin 1 \\ \sin 1 & \cos 1 \end{pmatrix}$ ha autovalori complessi $e^{1 \pm i}$, di modulo $e$.
:::

::: solution exr:hgr-henon-fixed
Per $a = 0.3$ e $b = 0.3$ i punti fissi soddisfano $0.3 x^2 + 0.7 x - 1 = 0$, quindi $x = (-0.7 \pm 1.3)/0.6$, cioè $x = 1$ e $x = -\frac{10}{3}$. I punti fissi sono $(1, 0.3)$ e $(-\frac{10}{3}, -1)$. La derivata ha traccia $-0.6 x$ e determinante $-0.3$. In $(1, 0.3)$ gli autovalori soddisfano $\mu^2 + 0.6 \mu - 0.3 = 0$, quindi $\mu = -0.3 \pm \sqrt{0.39}$, cioè $0.3245$ e $-0.9245$: un pozzo. In $(-\frac{10}{3}, -1)$ soddisfano $\mu^2 - 2\mu - 0.3 = 0$, quindi $\mu = 1 \pm \sqrt{1.3}$, cioè $2.1402$ e $-0.1402$: un punto di sella. In generale $a x^2 + 0.7 x - 1 = 0$ ha una radice reale quando $a = 0$, e per $a \ne 0$ quando $0.49 + 4a \ge 0$. Quindi $H$ ha un punto fisso se e solo se $a \ge -0.1225$.
:::

::: solution exr:hgr-classify
Supponi prima che $\lambda$ e $\mu$ siano positivi e minori di $1$. Scegli $\alpha > 0$ con $\lambda^\alpha = \mu$, cioè $\alpha = \log \mu / \log \lambda$, e poni $h(x) = \operatorname{sign}(x) |x|^\alpha$. È un omeomorfismo di $\mathbb{R}$, e $h(\lambda x) = \lambda^\alpha h(x) = \mu h(x)$. La stessa formula funziona quando sono tutti e due maggiori di $1$, e quando sono tutti e due negativi, poiché $h(\lambda x) = \operatorname{sign}(\lambda) |\lambda|^\alpha h(x)$ con $|\lambda|^\alpha = |\mu|$.

Viceversa, sia $h$ una coniugazione tra $x \mapsto \lambda x$ e $x \mapsto \mu x$. Un omeomorfismo di $\mathbb{R}$ è strettamente monotono. Se $h$ è crescente, $x \mapsto \mu x = h(\lambda h^{-1}(x))$ è crescente se e solo se $\lambda > 0$, e lo stesso vale quando $h$ è decrescente, poiché allora due inversioni si cancellano. Quindi $\lambda$ e $\mu$ hanno lo stesso segno. Una coniugazione manda orbite che tendono al punto fisso $0$ in orbite che tendono a $h(0) = 0$, poiché $0$ è l'unico punto fisso delle due applicazioni. Quindi $|\lambda| < 1$ se e solo se $|\mu| < 1$.
:::

::: solution exr:hgr-adapted-two
1. Il polinomio caratteristico è $\mu^2 - \mu + \frac12$, con radici $\frac{1 \pm i}{2}$ di modulo $\frac{1}{\sqrt 2}$, quindi $A$ è contraente. Ma $A e_2 = (1, 1)$ ha lunghezza $\sqrt 2$, quindi la norma operatore euclidea è almeno $\sqrt 2$.
2. $A(x, y) = (y, \, y - x/2)$, quindi $\lVert A(x, y) \rVert^2 = y^2 + (2y - x - y)^2 = y^2 + (y - x)^2 = x^2 - 2xy + 2y^2$, che è la metà di $x^2 + (2y - x)^2 = 2x^2 - 4xy + 4y^2$.
3. Il vettore $w = (1, \lambda)$ con $\lambda = \frac{1 + i}{2}$ è un autovettore. Le sue parti reale e immaginaria $u = (1, \frac12)$ e $v = (0, \frac12)$ formano una base in cui $A$ agisce come $\frac12 \begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$, una rotazione seguita dalla dilatazione $\frac{1}{\sqrt 2}$. Le coordinate di $(x, y)$ in questa base sono $(x, \, 2y - x)$, e la norma è la norma euclidea delle coordinate.
:::

::: solution exr:hgr-planar-conjugacy
Per l'@exr:hgr-classify, $h_1(x) = \operatorname{sign}(x) |x|^\alpha$ con $2^{-\alpha} = \frac13$, quindi $\alpha = \log 3 / \log 2 = 1.585$, coniuga $x/2$ con $x/3$. Inoltre $h_2(y) = \operatorname{sign}(y) |y|^\beta$ con $2^\beta = 5$, quindi $\beta = \log 5 / \log 2 = 2.322$, coniuga $2y$ con $5y$. Allora $h(x, y) = (h_1(x), h_2(y))$ coniuga $\operatorname{diag}(\frac12, 2)$ con $\operatorname{diag}(\frac13, 5)$. Entrambi gli esponenti superano $1$, quindi $h$ è derivabile in $0$ con $Dh(0) = 0$, mentre $h^{-1}$, con esponenti $1/\alpha$ e $1/\beta$, non lo è.
:::

::: solution exr:hgr-power-conjugacy
$h(x) = \operatorname{sign}(x) |x|^\alpha$ con $\alpha = \log 3 / \log 2$. Poiché $\alpha > 1$, $h(x)/x \to 0$, quindi $h'(0) = 0$. L'inversa $\operatorname{sign}(y) |y|^{1/\alpha}$ ha $|y|^{1/\alpha} / |y| \to \infty$ e non è derivabile in $0$. Se $k$ è derivabile in $0$, la derivata di $k(x/2) = k(x)/3$ in $0$ dà $k'(0)/2 = k'(0)/3$, quindi $k'(0) = 0$.
:::

::: solution exr:hgr-koenigs-second
Con $f = \lambda x + x^2$, $\varphi(f(x)) = \lambda x + (1 + a \lambda^2) x^2 + (2a\lambda + b \lambda^3) x^3 + O(x^4)$, e questo deve essere uguale a $\lambda x + \lambda a x^2 + \lambda b x^3 + O(x^4)$. Quindi $a(\lambda - \lambda^2) = 1$ e $b(\lambda - \lambda^3) = 2a\lambda$, cioè
$$ a = \frac{1}{\lambda (1 - \lambda)}, \qquad b = \frac{2}{\lambda (1 - \lambda)(1 - \lambda^2)} . $$
Per $\lambda = \frac12$ questi valgono $4$ e $2 / \frac{3}{16} = \frac{32}{3}$.
:::

::: solution exr:hgr-cycle-multipliers
1. L'equazione per $r$ non contiene $\theta$, e $r = 1$ è un suo equilibrio, quindi la circonferenza unitaria è un'orbita periodica di periodo $2\pi$. Ogni soluzione ritorna alla sezione dopo il tempo $2\pi$, quindi l'applicazione di Poincaré è l'applicazione $R$ al tempo $2\pi$ di $r' = r - r^3$. La derivata di $r - r^3$ in $1$ è $-2$, quindi $R'(1) = e^{-4\pi}$ per la @prop:hgr-time-one in dimensione uno. I moltiplicatori sono $1$ ed $e^{-4\pi} = 3.5 \times 10^{-6}$.
2. In coordinate cartesiane il campo è $(x(1 - r^2) - y, \, y(1 - r^2) + x)$, con divergenza $2(1 - r^2) - 2r^2 = 2 - 4r^2$. Sulla circonferenza è $-2$, e $\exp \int_0^{2\pi} (-2) \, dt = e^{-4\pi}$.
3. Il nuovo moltiplicatore è $e^{2\pi c}$. Il ciclo è iperbolico quando $c \ne 0$, e un punto di sella quando $c > 0$.
:::

::: solution exr:hgr-saddle-unstable
Per il @thm:hgr-hartman-grobman esiste un omeomorfismo $h \colon U \to V$ con $h(p) = 0$ e $h \circ f = A \circ h$ su $U \cap f^{-1}(U)$. Prendi una palla chiusa $N \subseteq U$ centrata in $p$, e una palla $D$ centrata in $0$ nella norma adattata con $D \subseteq h(N)$. Per ogni intorno $W$ di $p$, l'insieme $h(W \cap N)$ contiene un punto $z = (z_s, z_u)$ con $z_u \ne 0$. Se $f^k(x)$ restasse in $N$ per ogni $k$, per $x = h^{-1}(z)$ sarebbe $h(f^k(x)) = A^k z$ per ogni $k$, e $\lVert (A^k z)_u \rVert \ge \lambda^{-k} \lVert z_u \rVert \to \infty$. Ma $h(N)$ è limitata, e questo è assurdo.
:::

::: solution exr:hgr-adapted-necessary
1. Se $A v = \mu v$ con $v \ne 0$, complesso, applica la norma alle parti reale e immaginaria di $A^k v = \mu^k v$: non superano una costante per $\lambda^k$, quindi $|\mu|^k \le C \lambda^k$ per ogni $k$, e $|\mu| \le \lambda$.
2. Per $A = \begin{pmatrix} \rho & 1 \\ 0 & \rho \end{pmatrix}$ con $0 < \rho < 1$, $A^k = \rho^k I + k \rho^{k-1} N$. Una norma con $\lVert A x \rVert \le \rho \lVert x \rVert$ darebbe $\lVert A^k \rVert \le \rho^k$, mentre $\lVert A^k e_2 \rVert \ge c k \rho^{k-1}$ per una costante $c > 0$ per l'equivalenza delle norme. Quindi $\lambda = \rho$ non va bene.
3. Se $A = P D P^{-1}$ con $D$ diagonale su $\mathbb{C}$, allora $\lVert x \rVert = \max_i |(P^{-1} x)_i|$ ristretta ai vettori reali dà $\lVert A x \rVert \le \rho \lVert x \rVert$ con $\rho$ il raggio spettrale. Ripeti la costruzione su $E^s$ e su $E^u$, e trovi $\lambda = \max(\rho_s, \rho_u)$.
:::

::: solution exr:hgr-continuous-dependence
Con $F = 0$ l'applicazione $f$ è $A$ stessa, e l'operatore dell'@eq:hgr-operator è $T_G(u)_s = A u_s \circ A^{-1} + G(I + u)_s \circ A^{-1}$ e $T_G(u)_u = A^{-1}(u_u \circ A - G(I + u)_u)$. È una contrazione con costante $\kappa = \lambda + \delta$, poiché $\lambda(1 + \delta) \le \lambda + \delta$. Per un $u$ fissato, $\lVert T_G(u) - T_{G'}(u) \rVert_\infty \le \lVert G - G' \rVert_\infty$. Allora
$$ \lVert u_G - u_{G'} \rVert_\infty = \lVert T_G(u_G) - T_{G'}(u_{G'}) \rVert_\infty \le \kappa \lVert u_G - u_{G'} \rVert_\infty + \lVert G - G' \rVert_\infty , $$
che dà la maggiorazione con $C = 1/(1 - \lambda - \delta)$.
:::

::: solution exr:hgr-resonant-family
1. La dimostrazione della @prop:hgr-no-c2 funziona anche con $2$ e $4$ sostituiti da $\lambda$ e $\lambda^2$. Al primo ordine $L = \operatorname{diag}(a, d)$, poiché $\lambda \ne \lambda^2$. Al secondo ordine il coefficiente di $x^2$ nella seconda componente è $d + \lambda^2 \alpha$ a sinistra e $\lambda^2 \alpha$ a destra, quindi $d = 0$.
2. La condizione è $g(\lambda x) = \lambda^2 g(x) - x^2$ per $g(x) = c x^2 \log|x|$. Poiché $g(\lambda x) = \lambda^2 g(x) + c \lambda^2 \log \lambda \, x^2$, serve $c = -1/(\lambda^2 \log \lambda)$. Come nella @prop:hgr-no-c2, $g$ è di classe $C^1$.
3. Con $h(x, y) = (x, y + c x^2)$ la condizione è $1 + c \lambda^2 = \mu c$, risolta da $c = 1/(\mu - \lambda^2)$.
:::

::: solution exr:hgr-koenigs-repelling
Poiché $f'(0) \ne 0$, il teorema della funzione inversa dà un'inversa $g$ di classe $C^2$ vicino a $0$, con $g(0) = 0$ e $g'(0) = 1/\lambda$, e $0 < |1/\lambda| < 1$. Per il @thm:hgr-koenigs applicato a $g$, $\varphi(x) = \lim (1/\lambda)^{-n} g^n(x) = \lim \lambda^n g^n(x)$ è un diffeomorfismo di classe $C^1$ con $\varphi \circ g = \varphi / \lambda$. Con $f(x)$ al posto di $x$ vale $\varphi(x) = \varphi(f(x))/\lambda$. Per $f(x) = 2x + x^2 = (1 + x)^2 - 1$, la funzione $\varphi(x) = \log(1 + x)$ soddisfa $\varphi(f(x)) = 2 \log(1 + x)$ e al secondo ordine $\varphi(x) = x - \frac12 x^2$. Per l'unicità è la funzione di Koenigs.
:::

::: solution exr:hgr-compute-grid
1. Con il pacchetto `linearize`, `Saddle{Ls: 0.5, Lu: 3, F: ...}` e `Residual` sulla griglia danno gli errori massimi $5 \times 10^{-5}$ per $n = 5$, $9 \times 10^{-8}$ per $n = 10$ e circa $10^{-15}$ per $n = 15$; altri termini non cambiano niente.
2. I termini della serie sono $F(f^k(z)) / \lambda_u^{k+1}$ e $\lambda_s^{k-1} F(f^{-k}(z))$, e $F$ si annulla fuori dal disco di raggio $2$. Per un punto fuori dalle curve stabile e instabile di $0$, le orbite in avanti e all'indietro escono definitivamente dal disco, e le due somme sono finite. I punti della griglia diversi da $0$ sono di questo tipo, e $15$ termini li coprono tutti, come mostrano gli errori. Vicino alle due curve le orbite restano più a lungo, e lì il fattore $|F(w)| \le 0.2 \lVert w \rVert^2$ rende comunque i termini più piccoli dei tassi.
3. I rapporti incrementali danno le costanti di Lipschitz $0.58$ per $0.2$ e $5.8$ per $2$. Il primo è già superiore a $\frac12$, e il metodo funziona comunque, poiché l'ipotesi del @lem:hgr-unique è sufficiente ma non necessaria. Con $2$ non funziona più: `Inverse` non converge in circa $190$ dei $441$ punti della griglia, e l'errore massimo in $h(f(z)) = A h(z)$ è circa $3$.
:::

::: solution exr:hgr-lean
Il determinante di una matrice $2 \times 2$ data da `!![a, b; c, d]` è $ad - bc$ (`Matrix.det_fin_two_of`), e la sua traccia è $a + d$ (`Matrix.trace_fin_two_of`). Per $A$ valgono $2 \cdot \frac12 - 0 = 1$ e $2 + \frac12 = \frac52$, e `norm_num` chiude i due obiettivi. Il polinomio caratteristico è $\mu^2 - \frac52 \mu + 1 = (\mu - 2)(\mu - \frac12)$. La definizione è `noncomputable`, poiché lo è la divisione tra numeri reali. Il file è stato verificato con Mathlib.

```lean
import Mathlib

/-- The diagonal matrix with the entries 2 and 1/2. -/
noncomputable def hgrA : Matrix (Fin 2) (Fin 2) ℝ := !![2, 0; 0, 1 / 2]

theorem hgrA_det : hgrA.det = 1 := by
  rw [hgrA, Matrix.det_fin_two_of]
  norm_num

theorem hgrA_trace : hgrA.trace = 5 / 2 := by
  rw [hgrA, Matrix.trace_fin_two_of]
  norm_num

/-- The characteristic polynomial μ² - (5/2) μ + 1 vanishes at 2 and at 1/2. -/
theorem hgrA_roots :
    (2 : ℝ) ^ 2 - 5 / 2 * 2 + 1 = 0 ∧ (1 / 2 : ℝ) ^ 2 - 5 / 2 * (1 / 2) + 1 = 0 := by
  norm_num
```
:::

::: solution exr:hgr-hartman
1. Il lemma di Hartman riguarda un'applicazione della forma $x \mapsto Ax + F(x)$ con $A$ iperbolica e $F$ piccola con piccola costante di Lipschitz su tutto $\mathbb{R}^n$, la situazione prodotta dalla @prop:hgr-cutoff. Afferma l'esistenza di un omeomorfismo della forma $I + u$ con $u$ limitata che coniuga l'applicazione ad $A$, come fa il @lem:hgr-unique.
2. I due ragionamenti scompongono $u$ nelle sue parti stabile e instabile e risolvono per ciascuna lungo orbite in avanti o all'indietro. Nel @lem:hgr-unique la piccola costante di Lipschitz rende l'operatore una contrazione e rende $f$ invertibile. Controlla tu dove entra nelle stime di Hartman.
3. Il passaggio da applicazioni a flussi in questo capitolo si basa sull'unicità, come nel @thm:hgr-flows; confronta con il modo in cui Hartman ottiene una coniugazione che commuta con l'intero flusso.
:::

::: solution exr:hgr-grobman
1. Grobman considera un sistema autonomo $\mathbf{x}' = B\mathbf{x} + \mathbf{g}(\mathbf{x})$ la cui parte lineare non ha autovalori con parte reale nulla. Dice che vicino all'equilibrio un omeomorfismo trasporta le sue soluzioni in quelle del sistema lineare.
2. Queste ipotesi dicono che $\mathbf{0}$ è un equilibrio iperbolico, quindi il @thm:hgr-flows dà l'omeomorfismo.
3. L'equazione $x' = x - x^3$ ha l'equilibrio iperbolico $0$, con parte lineare $x' = x$. Ha altri due equilibri $\pm 1$, mentre $x' = x$ ne ha solo uno, e una coniugazione di flussi su tutto $\mathbb{R}$ manda equilibri in equilibri. Quindi i due flussi non sono coniugati su $\mathbb{R}$.
:::
