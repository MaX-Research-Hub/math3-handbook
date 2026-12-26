---
title: Soluzioni
source: content/N7-functional-analysis/02-hilbert-spaces/solutions.md
source_hash: "fbf9e7d6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hilb-examples
1. $\lVert x \rVert^2 = \sum_{k \ge 1} 4^{-k} = \frac13$, quindi $\lVert x \rVert = \frac{1}{\sqrt3}$. Inoltre $\langle x, y \rangle = \overline{x_1} \cdot 1 = \frac12$.
2. $f' = 1$ su $(0, \frac12)$ e $f' = -1$ su $(\frac12, 1)$, quindi $\lVert f \rVert^2 = 1$. La disuguaglianza dà $|f(\frac12)| \le \sqrt{\frac14} \cdot 1 = \frac12$, e $f(\frac12) = \frac12$, quindi si ha l'uguaglianza. Infatti $f = 2 G_{1/2}$ con $G_{1/2}$ dell'@ex:hilb-green.
3. $f(1) = 1 \ne 0$.
:::

::: answer chk:hilb-parallelogram
1. $x + y = (4, 1)$ e $x - y = (-2, 3)$, quindi il primo membro è $17 + 13 = 30$. Il secondo membro è $2 (5 + 10) = 30$.
2. $\langle x, y \rangle = \frac14 (25 - 9) = 4$.
3. No, la sua sfera unitaria è un quadrato. Nella legge la coppia $e_1, e_2$ dà $1 + 1$ da una parte e $2 + 2$ dall'altra, quindi per il @thm:hilb-jordan-von-neumann la norma non viene da alcun prodotto scalare.
:::

::: answer chk:hilb-projection
1. La media delle coordinate è $\frac13$, quindi $P x = (\frac23, -\frac13, -\frac13)$ e $x - P x = (\frac13, \frac13, \frac13)$. La distanza è $\frac{1}{\sqrt3}$.
2. $P f = \mathbf{1}_{(1/2, 1]}$ e la distanza è $\lVert \mathbf{1}_{[0, 1/2]} \rVert = \frac{1}{\sqrt2}$.
3. No. Per la @prop:hilb-perp-perp, $M$ è denso, ma può non essere chiuso. Il sottospazio $D$ dell'@ex:hilb-l2-hyperplanes ha $D^\perp = \{0\}$ e $D \ne \ell^2$. Se $M$ è chiuso, allora $M = \overline M = H$.
:::

::: answer chk:hilb-riesz
1. $y = (2, -1, 2)$ e $\lVert f \rVert = \lVert y \rVert = 3$.
2. $y = (1, 1 - i)$, poiché $\langle y, z \rangle = z_1 + \overline{(1 - i)} z_2$. Inoltre $\lVert f \rVert = \sqrt{1 + 2} = \sqrt3$.
3. $\lVert \delta_{1/3} \rVert = \sqrt{\frac13 \cdot \frac23} = \frac{\sqrt2}{3} \approx 0.471$. Per il caso di uguaglianza di Cauchy-Schwarz, la funzione $f$ migliore è $G_{1/3} / \lVert G_{1/3} \rVert = \frac{3}{\sqrt2} G_{1/3}$, con $f(\frac13) = \frac{\sqrt2}{3}$.
:::

::: answer chk:hilb-orthonormal
1. La prima converge, poiché $\sum 1/k^2 < \infty$ (@lem:hilb-series). La seconda non converge, poiché $\sum 1/k = \infty$.
2. $a_1 = \frac32 \int_{-1}^{1} x e^x \, dx = \frac32 \cdot \frac2e = \frac3e \approx 1.104$.
3. $\lVert x - y \rVert^2 = \sum_k |c_k - d_k|^2$, per l'identità di Parseval applicata a $x - y$.
:::

::: answer chk:hilb-fourier
1. $c_0 = \frac12$, e per $n \ne 0$, $c_n = \frac{1}{2\pi} \int_0^\pi e^{-i n x} \, dx = \frac{1 - (-1)^n}{2 \pi i n}$. Questo vale $0$ per $n$ pari e $\frac{1}{\pi i n}$ per $n$ dispari. Parseval dà $\frac12 = \frac14 + 2 \sum_{n \text{ dispari}, \, n > 0} \frac{1}{\pi^2 n^2}$, quindi la somma è $\frac{\pi^2}{8}$.
2. $\langle 1, f \rangle = \frac14$, $\langle \psi_{0,0}, f \rangle = \frac14$, $\langle \psi_{1,0}, f \rangle = \sqrt2 \cdot \frac14$, e tutti gli altri coefficienti sono $0$, poiché $f$ appartiene a $V_2$. Parseval: $\frac{1}{16} + \frac{1}{16} + \frac{2}{16} = \frac14 = \lVert f \rVert^2$.
3. La convergenza in $L^2$ non vede un singolo punto, che ha misura $0$. Non dà informazioni su $S_N(\pi)$.
:::

::: answer chk:hilb-lax-milgram
1. $a(u, u) = \lVert u \rVert^2 + 2 \int u' u + \int u^2 = \lVert u \rVert^2 + \int u^2$, poiché $\int u' u = 0$. Quindi la forma è coerciva con $\alpha = 1$ ed è limitata con $C = 1 + \frac{2}{\sqrt6} + \frac16$. Non è simmetrica: per $u = \sin \pi x$ e $v = \sin 2 \pi x$ si ha $a(u, v) - a(v, u) = 2 \int (u' v - v' u) = \frac{16}{3}$.
2. $\int_0^1 u' v' = \int_0^1 v$ per ogni $v \in H_0^1$. La forma è il prodotto scalare, quindi $\alpha = C = 1$. La soluzione debole è $u = \frac12 x (1 - x)$, quella della @sec:hilb-riesz.
3. Con $h = \frac12$ si ha $a(\varphi_1, \varphi_1) = 4$ e $\ell(\varphi_1) = \frac12$, quindi $c_1 = \frac18$. Questo dà esattamente $u(\frac12) = \frac18$.
:::

## Esercizi

::: solution exr:hilb-dist-x2
1. Le costanti sono i multipli di $1$, e $\lVert 1 \rVert = 1$. Quindi la proiezione è $\langle 1, x^2 \rangle = \frac13$. La distanza al quadrato è $\lVert x^2 \rVert^2 - \frac19 = \frac15 - \frac19 = \frac{4}{45}$, quindi la distanza è $\frac{2}{3 \sqrt 5} \approx 0.298$.
2. La matrice di Gram di $1, x$ su $[0, 1]$ è $\begin{pmatrix} 1 & 1/2 \\ 1/2 & 1/3 \end{pmatrix}$, e $b = (\int x^2, \int x^3) = (\frac13, \frac14)$. Le equazioni $a + \frac12 b = \frac13$ e $\frac12 a + \frac13 b = \frac14$ danno $b = 1$ e $a = -\frac16$. Quindi la proiezione è $x - \frac16$. L'errore è $\int x^4 - \langle x - \frac16, x^2 \rangle = \frac15 - (\frac14 - \frac{1}{18}) = \frac{1}{180}$, quindi la distanza è $\frac{1}{\sqrt{180}} \approx 0.0745$. Quindi le rette riducono l'errore quadratico da $\frac{4}{45}$ a $\frac{1}{180}$.
:::

::: solution exr:hilb-exp-line
Qui $b = (\int e^x, \int x e^x) = (e - 1, 1)$. Le equazioni $a + \frac12 b = e - 1$ e $\frac12 a + \frac13 b = 1$ danno $b = 18 - 6 e$ e $a = 4 e - 10$. Quindi $p = (4 e - 10) + (18 - 6 e) x \approx 0.8731 + 1.6903 x$. L'errore è
$$ \lVert e^x - p \rVert^2 = \int_0^1 e^{2x} - a (e - 1) - b = \frac{e^2 - 1}{2} - (4 e^2 - 20 e + 28) \approx 0.00394 , $$
quindi $\lVert e^x - p \rVert \approx 0.0628$. Per il polinomio di Taylor, $\int_0^1 (e^x - 1 - x)^2 = \frac{e^2 - 1}{2} - 2 e + \frac73 \approx 0.0913$, quindi l'errore è circa $0.302$, quasi cinque volte più grande. Il polinomio di Taylor va bene vicino a $0$ e male vicino a $1$.
:::

::: solution exr:hilb-riesz-x
1. Sia $g(x) = x$. Allora $g \in L^2[0, 1]$ e $\ell(f) = \int_0^1 \overline{g} f = \langle g, f \rangle$, poiché $g$ è reale. Per l'unicità nel @thm:hilb-riesz-frechet, $g$ è il vettore di $\ell$, e $\lVert \ell \rVert = \lVert g \rVert = \big( \int_0^1 x^2 \, dx \big)^{1/2} = \frac{1}{\sqrt 3} \approx 0.577$.
2. Sia $u = \frac16 (x - x^3)$. Allora $u(0) = u(1) = 0$ e $u'' = -x$. Per $v \in H_0^1$, l'integrazione per parti dà $\langle u, v \rangle = \int u' v' = -\int u'' v = \int x v = \ell(v)$. Quindi $u$ è il vettore di $\ell$, e
$$ \lVert \ell \rVert^2 = \int_0^1 \frac{(1 - 3x^2)^2}{36} \, dx = \frac{1}{36} \Big( 1 - 2 + \frac95 \Big) = \frac{1}{45} , $$
quindi $\lVert \ell \rVert = \frac{1}{\sqrt{45}} \approx 0.149$. Inoltre $\int_0^1 (\min(x, t) - x t) t \, dt = \frac{x^3}{3} + \frac{x (1 - x^2)}{2} - \frac{x}{3} = \frac{x - x^3}{6}$.
:::

::: solution exr:hilb-legendre-p3
Poiché $\langle 1, x^3 \rangle = 0$ e $\langle v_2, x^3 \rangle = 0$ (le funzioni integrande sono dispari), conta solo $v_1$: $v_3 = x^3 - \frac{\langle x, x^3 \rangle}{\langle x, x \rangle} x = x^3 - \frac{2/5}{2/3} x = x^3 - \frac35 x$. Allora $\lVert v_3 \rVert^2 = \frac27 - \frac65 \cdot \frac25 + \frac{9}{25} \cdot \frac23 = \frac{8}{175}$. Poiché $v_3(1) = \frac25$, si ha $P_3 = \frac12 (5 x^3 - 3 x)$.
:::

::: solution exr:hilb-dense-perp
1. I polinomi sono densi in $L^2[0, 1]$, per la dimostrazione della @prop:hilb-legendre su $[0, 1]$. Sia $g \in L^2[0, 1]$ ortogonale a $x^n$ per ogni $n \ge 1$. Allora $x g \in L^2[0, 1]$ è ortogonale a $x^m$ per ogni $m \ge 0$, quindi a tutti i polinomi. Per la @prop:hilb-perp-perp, $x g = 0$ quasi ovunque, quindi $g = 0$ quasi ovunque. Per la @prop:hilb-perp-perp ancora una volta, i polinomi con $p(0) = 0$ sono densi.
2. Per ogni $p$ di questo tipo, $\lVert 1 - p \rVert_\infty \ge |1 - p(0)| = 1$. Quindi la costante $1$ non appartiene alla loro chiusura in $C[0, 1]$.
:::

::: solution exr:hilb-basel-four
Per $n \ne 0$, due integrazioni per parti danno $\int_{-\pi}^{\pi} x^2 e^{-i n x} \, dx = \frac{2}{i n} \int_{-\pi}^{\pi} x e^{-i n x} \, dx = \frac{4 \pi (-1)^n}{n^2}$, poiché i termini di bordo si cancellano. Quindi $c_n = \frac{2 (-1)^n}{n^2}$ e $c_0 = \frac{1}{2\pi} \int x^2 = \frac{\pi^2}{3}$. L'identità di Parseval con $\lVert x^2 \rVert^2 = \frac{1}{2\pi} \int x^4 = \frac{\pi^4}{5}$ dà
$$ \frac{\pi^4}{5} = \frac{\pi^4}{9} + 8 \sum_{n \ge 1} \frac{1}{n^4} , \qquad \text{quindi} \qquad \sum_{n \ge 1} \frac{1}{n^4} = \frac{\pi^4}{8} \Big( \frac15 - \frac19 \Big) = \frac{\pi^4}{90} . $$
:::

::: solution exr:hilb-even-odd
1. Sia $R f(x) = f(-x)$. Allora $R$ è lineare e conserva le norme, quindi è continua, e $E = \{ f : R f = f \}$ è chiuso. Per $f \in E$ e $g \in O$, $\overline f g$ è dispari, quindi $\langle f, g \rangle = 0$, e $O \subseteq E^\perp$. Viceversa, sia $g \in E^\perp$ e scrivi $g = e + o$ con $e = \frac12 (g + R g) \in E$ e $o = \frac12 (g - R g) \in O$. Allora $0 = \langle e, g \rangle = \lVert e \rVert^2$, quindi $g = o \in O$.
2. $f = \frac12 (f + R f) + \frac12 (f - R f)$, con la prima parte in $E$ e la seconda in $O = E^\perp$. Per il @thm:hilb-decomposition, $P_E f = \frac12 (f + R f)$.
3. $P_E e^x = \cosh x$, quindi la distanza è $\lVert \sinh \rVert = \big( \int_{-1}^1 \sinh^2 x \, dx \big)^{1/2} = \big( \frac{\sinh 2}{2} - 1 \big)^{1/2} \approx 0.902$.
:::

::: solution exr:hilb-weak-minus
1. Sia $u = \frac12 x (1 - x)$. Allora $u \in H_0^1$ e $u' = \frac12 - x$. Per $v \in H_0^1$, l'integrazione per parti dà $\int_0^1 u' v' = \big[ (\tfrac12 - x) v \big]_0^1 + \int_0^1 v = \int_0^1 v$, poiché $v(0) = v(1) = 0$. Per l'unicità, $u$ è la soluzione debole, e $u(\frac12) = \frac18$.
2. Per la @sec:hilb-riesz, $u = K f$, quindi $u(x) = \int_0^{1/2} (\min(x, t) - x t) \, dt$. Per $x \le \frac12$ si ottiene $\frac{x^2}{2} + x (\frac12 - x) - \frac{x}{8} = -\frac{x^2}{2} + \frac{3x}{8}$, mentre per $x \ge \frac12$ si ottiene $\frac18 - \frac{x}{8} = \frac{1 - x}{8}$. Dunque $u(\frac12) = \frac{1}{16}$. Una verifica diretta: $u' = \frac38 - x$ su $(0, \frac12)$ e $u' = -\frac18$ su $(\frac12, 1)$. L'integrazione per parti su ogni metà dà
$$ \int_0^1 u' v' = \Big( -\frac18 v(\tfrac12) + \int_0^{1/2} v \Big) + \frac18 v(\tfrac12) = \int_0^1 f v . $$
La derivata $u'$ è continua, con valore $-\frac18$ in $\frac12$, ma $u''$ vale $-1$ a sinistra e $0$ a destra. Quindi $u$ non ha derivata seconda in $\frac12$, e il problema non ammette soluzioni con due derivate continue.
:::

::: solution exr:hilb-projection-char
1. Se $y = Q z$, allora $Q y = Q^2 z = y$. Quindi $M = \{ y : Q y = y \}$, il nucleo dell'applicazione continua $I - Q$, e $M$ è chiuso. Per $x \in H$, scrivi $x = Q x + (x - Q x)$. Qui $Q x \in M$, e per $m \in M$,
$$ \langle m, x - Q x \rangle = \langle Q m, x - Q x \rangle = \langle m, Q x - Q^2 x \rangle = 0 . $$
Quindi $x - Q x \in M^\perp$, e $Q x = P_M x$ per l'unicità nel @thm:hilb-decomposition.
2. $Q^2 (a, b) = Q(a + b, 0) = (a + b, 0)$. Per Cauchy-Schwarz, $|a + b| \le \sqrt2 \, \lVert (a, b) \rVert$, con uguaglianza per $a = b$, quindi la norma di $Q$ è $\sqrt2$. Una proiezione ortogonale ha norma $1$ per la @prop:hilb-projection-operator. Inoltre $\langle Q e_2, e_1 \rangle = 1$ e $\langle e_2, Q e_1 \rangle = 0$. Quindi $Q^2 = Q$ non basta.
:::

::: solution exr:hilb-perp-perp
Ogni $u \in M$ è ortogonale a ogni vettore di $M^\perp$, quindi $M \subseteq (M^\perp)^\perp$. Il membro di destra è chiuso, dunque $\overline M \subseteq (M^\perp)^\perp$. La chiusura $N = \overline M$ è un sottospazio chiuso, e $N^\perp = M^\perp$, poiché $z \mapsto \langle z, x \rangle$ è continua. Sia $x \in (M^\perp)^\perp$ e scrivi $x = P_N x + z$ con $z \in N^\perp = M^\perp$. Allora $\langle z, x \rangle = 0$ e $\langle z, P_N x \rangle = 0$, quindi $\lVert z \rVert^2 = \langle z, x - P_N x \rangle = 0$. Perciò $x = P_N x \in N$.

Se $M$ è denso, allora $\overline M = H$ e $M^\perp = H^\perp = \{0\}$. Se $M^\perp = \{0\}$, allora $\overline M = \{0\}^\perp = H$.
:::

::: solution exr:hilb-galerkin-two
Con $h = \frac13$ si ha $d = 6 + \frac29 = \frac{56}{9}$, $e = -3 + \frac{1}{18} = -\frac{53}{18}$ e $b_1 = b_2 = \frac13$. Per simmetria $c_1 = c_2 = c$, e $(d + e) c = \frac13$ dà $\frac{59}{18} c = \frac13$, quindi $c = \frac{6}{59} \approx 0.101695$. L'errore nei nodi è di circa $8.6 \cdot 10^{-4}$, contro $2.2 \cdot 10^{-3}$ in $\frac12$ con una sola tenda.
:::

::: solution exr:hilb-cosine
1. $\int_0^1 2 \cos n \pi x \cos m \pi x \, dx = \int_0^1 (\cos (n - m) \pi x + \cos (n + m) \pi x) \, dx$, che vale $1$ per $n = m \ge 1$ e $0$ per $n \ne m$. Inoltre $\int_0^1 \sqrt2 \cos n \pi x \, dx = 0$. Quindi il sistema è ortonormale. Sia $f$ ortogonale a tutte le sue funzioni e sia $F$ l'estensione pari di $f$ a $[-1, 1]$. Allora $\int_{-1}^1 F \cos n \pi x = 2 \int_0^1 f \cos n \pi x = 0$ per $n \ge 0$, e $\int_{-1}^1 F \sin n \pi x = 0$, poiché l'integrando è dispari. Sia $G(t) = F(t / \pi)$ su $[-\pi, \pi]$. Allora $G$ è ortogonale a $\cos n t$ e $\sin n t$, quindi a ogni $e^{i n t}$. Per il @thm:hilb-trig-complete, $G = 0$ quasi ovunque, dunque $f = 0$.
2. L'ortonormalità si ottiene con lo stesso calcolo usando $\cos (n - m) \pi x - \cos (n + m) \pi x$. Per la completezza, usa l'estensione dispari di $f$: è ortogonale ai seni per ipotesi, e ai coseni e alle costanti poiché gli integrandi sono dispari.
:::

::: solution exr:hilb-separable-converse
1. Due vettori di una famiglia ortonormale hanno distanza $\sqrt2$. Quindi le palle aperte di raggio $\frac{\sqrt2}{2}$ centrate in questi vettori sono disgiunte. Un insieme denso e numerabile $D$ incontra ogni palla. Scegliendo un punto di $D$ in ogni palla si ottiene un'applicazione iniettiva dalla famiglia in $D$, quindi la famiglia è numerabile.
2. $s_n' = \sqrt2 \cos n \pi x$, quindi $\langle s_n, s_m \rangle = \int_0^1 2 \cos n \pi x \cos m \pi x = \delta_{nm}$ per l'@exr:hilb-cosine. Sia $f \in H_0^1$ con $\langle s_n, f \rangle = 0$ per ogni $n$. Allora $f'$ è ortogonale a $\cos n \pi x$ per $n \ge 1$, e $\int_0^1 f' = f(1) - f(0) = 0$. Quindi $f'$ è ortogonale al sistema completo dell'@exr:hilb-cosine, e $f' = 0$. Allora $f(x) = \int_0^x f' = 0$.
:::

::: solution exr:hilb-lax-milgram-second
1. Sia $u \in H_0^1$ e $c_n = \langle s_n, u \rangle$. Per il @thm:hilb-parseval, $u = \sum c_n s_n$ in $H_0^1$ e $\lVert u \rVert^2 = \sum c_n^2$. Per la parte 2 della @prop:hilb-h01 la serie converge anche in $L^2$. In $L^2$ le $s_n$ sono ortogonali, con $\int s_n^2 = \frac{1}{n^2 \pi^2}$. Quindi
$$ \int_0^1 u^2 = \sum_n \frac{c_n^2}{n^2 \pi^2} \le \frac{1}{\pi^2} \sum_n c_n^2 = \frac{\lVert u \rVert^2}{\pi^2} , $$
con uguaglianza esattamente quando $c_n = 0$ per $n \ge 2$, come per $u = \sin \pi x$.
2. Per la parte 1, $|\int u v| \le \pi^{-2} \lVert u \rVert \lVert v \rVert$, quindi $a_c$ è limitato con $C = 1 + |c| / \pi^2$. Per $0 \le c < \pi^2$, $a_c(u, u) = \lVert u \rVert^2 - c \int u^2 \ge (1 - c / \pi^2) \lVert u \rVert^2$. Per $c < 0$, $a_c(u, u) \ge \lVert u \rVert^2$. Quindi $a_c$ è coerciva. Il funzionale $v \mapsto \int f v$ è limitato, come nell'@ex:hilb-lax-milgram-one, e il @thm:hilb-lax-milgram dà una e una sola soluzione debole.
:::

::: solution exr:hilb-lax-milgram-proof
Passo 1. Fissato $u$, l'applicazione $v \mapsto a(u, v)$ è lineare e limitata, con norma al più $C \lVert u \rVert$. Per il @thm:hilb-riesz-frechet esiste un unico vettore $A u \in H$ tale che $a(u, v) = \langle A u, v \rangle$ per ogni $v$, e $\lVert A u \rVert \le C \lVert u \rVert$. Per l'unicità, $A$ è lineare. Allo stesso modo, sia $w$ il vettore di $\ell$, quindi $\ell(v) = \langle w, v \rangle$ e $\lVert w \rVert = \lVert \ell \rVert$. L'equazione $a(u, v) = \ell(v)$ per ogni $v$ equivale ad $A u = w$.

Passo 2. Fissa $\rho > 0$ e poni $T u = u - \rho (A u - w)$. Allora $T u = u$ esattamente quando $A u = w$.

Passo 3. Siano $u, u' \in H$ e $z = u - u'$. Allora $T u - T u' = z - \rho A z$ e
$$ \lVert z - \rho A z \rVert^2 = \lVert z \rVert^2 - 2 \rho \, a(z, z) + \rho^2 \lVert A z \rVert^2 \le (1 - 2 \rho \alpha + \rho^2 C^2) \lVert z \rVert^2 . $$
Prendi $\rho = \alpha / C^2$. Allora il fattore è $1 - \alpha^2 / C^2$, che appartiene a $[0, 1)$, poiché $\alpha \le C$ per la disuguaglianza $\alpha \lVert u \rVert^2 \le a(u, u) \le C \lVert u \rVert^2$. Dunque $T$ è una contrazione dello spazio completo $H$ e ammette uno e un solo punto fisso per il @thm:cmap-banach.

Per la stima, $\alpha \lVert u \rVert^2 \le a(u, u) = \ell(u) \le \lVert \ell \rVert \lVert u \rVert$.
:::

::: solution exr:hilb-separable
Supponi che $H$ abbia un insieme denso e numerabile $d_1, d_2, \ldots$. Elimina ogni $d_k$ che è una combinazione di $d_1, \dots, d_{k-1}$. Il resto è una successione finita o infinita di vettori linearmente indipendenti, con lo stesso spazio generato, che quindi è denso. Il processo di Gram-Schmidt lo trasforma in un sistema ortonormale completo numerabile, come dopo la @prop:hilb-zorn.

Viceversa, sia $(e_k)$ un sistema ortonormale completo numerabile. Sia $D$ l'insieme delle combinazioni finite $\sum_{k \le n} c_k e_k$ con $c_k$ in $\mathbb{Q}$, oppure in $\mathbb{Q} + i \mathbb{Q}$ per $\mathbb{K} = \mathbb{C}$. Allora $D$ è numerabile. Sia $x \in H$ e $\varepsilon > 0$. Per il @thm:hilb-parseval esiste $n$ tale che $\lVert x - \sum_{k \le n} \langle e_k, x \rangle e_k \rVert < \varepsilon$. Sostituisci ogni $\langle e_k, x \rangle$ con un razionale $c_k$ tale che $|c_k - \langle e_k, x \rangle| < \varepsilon / n$. In questo modo la somma si sposta di meno di $\varepsilon$. Quindi $D$ è denso.

Per l'ultima affermazione, sia $n$ il numero degli $e_k$, finito o infinito. L'applicazione $x \mapsto (\langle e_k, x \rangle)_k$ è unitaria da $H$ su $\mathbb{K}^n$ o $\ell^2$, come abbiamo mostrato dopo il @thm:hilb-parseval.
:::

::: solution exr:hilb-trig-complete
Per $m \ne n$, $\langle e_m, e_n \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i (n - m) x} \, dx = 0$, poiché $e^{i (n - m) x}$ ha una primitiva di periodo $2 \pi$. Inoltre $\langle e_n, e_n \rangle = 1$.

Per la @prop:hilb-perp-perp basta mostrare che i polinomi trigonometrici $\sum_{|n| \le N} a_n e_n$ sono densi. Sia $f \in L^2[-\pi, \pi]$ e $\varepsilon > 0$.

1. Prolunga $f$ con il valore $0$ a tutto $\mathbb{R}$. Per il @thm:lsp-dense esiste una funzione continua $g$ su $\mathbb{R}$ a supporto compatto tale che $\lVert f - g \rVert < \varepsilon$ in $L^2[-\pi, \pi]$.
2. Sia $0 < \delta < \pi$ e sia $\varphi$ la funzione continua su $[-\pi, \pi]$ che vale $1$ su $[-\pi + \delta, \pi - \delta]$, $0$ in $\pm \pi$ ed è lineare tra questi punti. Allora $|g - \varphi g| \le \sup |g|$ su due intervalli di lunghezza $\delta$, e $0$ altrove. Quindi $\lVert g - \varphi g \rVert^2 \le \frac{\delta}{\pi} (\sup |g|)^2 < \varepsilon^2$ per un $\delta$ abbastanza piccolo.
3. La funzione $h = \varphi g$ è continua con $h(-\pi) = h(\pi) = 0$, quindi si estende a una funzione continua su $\mathbb{R}$ di periodo $2\pi$. Per il @cor:sw-trigonometric esiste un polinomio trigonometrico $T$ tale che $|h - T| < \varepsilon$ su $[-\pi, \pi]$, quindi $\lVert h - T \rVert \le \varepsilon$.

In tutto, $\lVert f - T \rVert < 3 \varepsilon$.
:::

::: solution exr:hilb-haar-complete
Scrivi $I_m = [m 2^{-n}, (m + 1) 2^{-n})$ per $0 \le m < 2^n$. Lo spazio $V_n$ ha dimensione $2^n$. Le funzioni $1$ e $\psi_{j,k}$ con $j < n$ appartengono a $V_n$, sono ortogonali tra loro e sono $1 + (1 + 2 + \dots + 2^{n - 1}) = 2^n$. Quindi generano $V_n$. Sia $A f$ la funzione che su ogni $I_m$ vale la media di $f$ su $I_m$. Allora $A f \in V_n$ e $f - A f$ ha integrale $0$ su ogni $I_m$, quindi è ortogonale a $V_n$. Per il @thm:hilb-decomposition, $A f = P_{V_n} f$.

Per il @thm:lsp-dense, le funzioni a gradini sono dense in $L^2[0, 1]$. Ogni funzione a gradini è una combinazione finita di indicatrici $\mathbf{1}_{[a, b)}$. Sposta $a$ e $b$ al punto più vicino della forma $m 2^{-n}$. L'indicatrice cambia su un insieme di misura al più $2^{-n}$, quindi la sua distanza in $L^2$ da $V_n$ è al più $2^{-n/2}$. Dunque l'unione dei $V_n$ è densa e il sistema di Haar è completo.
:::

::: solution exr:hilb-haar-step
1. $P_{V_n} f$ vale la media di $f$ su ogni intervallo $I$ di lunghezza $h = 2^{-n}$. Su un intervallo interno a $[0, a)$ o interno a $[a, 1]$ coincide con $f$. Al più un intervallo $I$ contiene $a$ nel suo interno. Se $f = 1$ su una parte $t h$ di $I$, allora $P_{V_n} f = t$ su $I$, e l'errore su $I$ è $h (t (1 - t)^2 + (1 - t) t^2) = h t (1 - t) \le \frac h4$.
2. Se $a = m / 2^n$, allora $f \in V_n$, che è ortogonale alle $\psi_{j,k}$ con $j \ge n$. Se solo un numero finito di coefficienti è non nullo, allora $f \in V_N$ per qualche $N$, quindi $f$ è costante sugli intervalli di livello $N$, e $a$ è un punto $m / 2^N$. Per $a = \frac13$, solo l'intervallo di livello $j$ che contiene $\frac13$ dà un coefficiente non nullo. Le cifre binarie di $\frac13$ sono $0.0101\ldots$, quindi $\frac13$ sta alla distanza $\frac{h}{3}$ da un estremo di questo intervallo, dove $h = 2^{-j}$. Il coefficiente è $2^{j/2} \cdot \frac h3 = \frac{2^{-j/2}}{3}$ per ogni $j$. Parseval lo conferma: $\frac19 + \sum_j \frac{2^{-j}}{9} = \frac13 = \lVert f \rVert^2$.
:::

::: solution exr:hilb-hilbert-forms
1. Fissa $j$ e $n$. Prendi $x = e_j$ e $y_k = b_{jk}$ per $k \le n$, $y_k = 0$ per $k > n$. L'ipotesi dà $\sum_{k \le n} b_{jk}^2 \le M \big( \sum_{k \le n} b_{jk}^2 \big)^{1/2}$, quindi $\big( \sum_{k \le n} b_{jk}^2 \big)^{1/2} \le M$ per ogni $n$. Lo stesso ragionamento vale per le colonne.
2. Sia $B_n(x, y) = \sum_{j, k \le n} b_{jk} x_j y_k$. È bilineare e $|B_n(x, y)| \le M \lVert x \rVert \lVert y \rVert$. Se $x$ e $y$ hanno solo un numero finito di componenti non nulle, allora $B_n(x, y)$ è costante per $n$ abbastanza grande. In generale, sia $\varepsilon > 0$ e taglia $x$ e $y$ in successioni finite $x'$ e $y'$ con $\lVert x - x' \rVert < \varepsilon$ e $\lVert y - y' \rVert < \varepsilon$. Allora
$$ |B_n(x, y) - B_n(x', y')| \le |B_n(x - x', y)| + |B_n(x', y - y')| \le M \varepsilon (\lVert y \rVert + \lVert x \rVert) $$
per ogni $n$. Quindi $(B_n(x, y))$ è una successione di Cauchy e ha un limite $B(x, y)$. Il limite è bilineare e conserva la maggiorazione.
3. Per $x$ fissato, l'applicazione $y \mapsto B(x, y)$ è un funzionale lineare limitato di norma al più $M \lVert x \rVert$. Per il @thm:hilb-riesz-frechet esiste un unico vettore $A x$ tale che $B(x, y) = \langle A x, y \rangle$ e $\lVert A x \rVert \le M \lVert x \rVert$. Per l'unicità, $A$ è lineare. Inoltre $(A x)_k = \langle A x, e_k \rangle = B(x, e_k) = \lim_n \sum_{j \le n} b_{jk} x_j$ e questa serie converge, poiché la $k$-esima colonna appartiene a $\ell^2$. Due applicazioni di questo tipo che danno lo stesso $\langle A x, y \rangle$ per ogni $y$ coincidono. L'esempio di Hilbert è $b_{jk} = 1/(j + k - 1)$, per cui va bene $M = \pi$. Questo è più difficile da dimostrare.
:::

::: solution exr:hilb-gram-determinants
1. Sia $p = \sum c_i u_i$ la proiezione di $x$ sullo spazio generato e sia $d = x - p$. Se sostituisci $x$ con $d$, dall'ultima colonna della matrice di Gram si sottrae la somma delle colonne $i$ moltiplicate per $c_i$, e dall'ultima riga la somma delle righe $i$ moltiplicate per $\overline{c_i}$. Il determinante non cambia. La matrice di Gram di $u_1, \dots, u_n, d$ ha la forma a blocchi $\begin{pmatrix} G & 0 \\ 0 & \lVert d \rVert^2 \end{pmatrix}$, poiché $d \perp u_i$. Quindi $\Gamma(u_1, \dots, u_n, x) = \Gamma(u_1, \dots, u_n) \lVert d \rVert^2$.
2. $v_n = u_n - P u_n$, dove $P$ proietta sullo spazio generato da $u_1, \dots, u_{n-1}$. Quindi $\lVert v_n \rVert^2$ è il quadrato della distanza della parte 1, con $u_n$ al posto di $x$.
3. $\Gamma(1) = 2$, $\Gamma(1, x) = \det \begin{pmatrix} 2 & 0 \\ 0 & 2/3 \end{pmatrix} = \frac43$, e $\Gamma(1, x, x^2) = \frac23 \det \begin{pmatrix} 2 & 2/3 \\ 2/3 & 2/5 \end{pmatrix} = \frac23 \cdot \frac{16}{45} = \frac{32}{135}$. Quindi $\lVert v_1 \rVert^2 = \frac{4/3}{2} = \frac23$ e $\lVert v_2 \rVert^2 = \frac{32/135}{4/3} = \frac{8}{45}$. Direttamente, $\int_{-1}^1 (x^2 - \frac13)^2 = \frac25 - \frac49 + \frac29 = \frac{8}{45}$.
4. Sia $M_n = \operatorname{span}\{u_1, \dots, u_n\}$ e sia $m > n$. Allora $p_m - p_n \in M_m$ e $x - p_m \perp M_m$. Quindi $x - p_n = (x - p_m) + (p_m - p_n)$ è una somma di due vettori ortogonali, e $d_n^2 = d_m^2 + \lVert p_m - p_n \rVert^2$. Quindi $(d_n^2)$ decresce. È limitata inferiormente da $0$, dunque converge, e $(p_n)$ è una successione di Cauchy. Il suo limite $p$ appartiene al sottospazio chiuso $M$. Per ogni $k$, $\langle u_k, x - p_n \rangle = 0$ per $n \ge k$, e quindi $\langle u_k, x - p \rangle = 0$ per continuità. Quindi $x - p$ è ortogonale allo spazio generato dagli $u_k$ e, per continuità, a $M$. Per l'unicità nel @thm:hilb-decomposition, $p = P_M x$. Allora $d_n \to \lVert x - p \rVert = \operatorname{dist}(x, M)$, e la parte 1 dà la formula per $d_n^2$.
:::

::: solution exr:hilb-legendre-errors
1. `GramSchmidt(10)` e `Legendre(10)` in `examples/N7/hilbert` lo fanno con frazioni esatte. Danno
$$ P_{10}(x) = \frac{1}{256} \big( 46189 x^{10} - 109395 x^8 + 90090 x^6 - 30030 x^4 + 3465 x^2 - 63 \big) , $$
e il test controlla il coefficiente direttivo $\frac{46189}{256}$. I coefficienti hanno somma $256$, quindi $P_{10}(1) = 1$. Con $\langle x^i, x^8 \rangle = \frac{2}{i + 9}$ per $i$ pari, la somma $\frac{46189}{19} - \frac{109395}{17} + \frac{90090}{15} - \frac{30030}{13} + \frac{3465}{11} - \frac{63}{9}$ vale $0$.
2. Con `Legendre(n)` e `Inner`, il coefficiente è $a_n = \frac{2n + 1}{2} \langle P_n, |x| \rangle$, dove $\langle x^i, |x| \rangle$ vale $\frac{2}{i + 2}$ per $i$ pari. L'errore è $\frac23 - \sum_{k \le n} a_k^2 \frac{2}{2k + 1}$. Gli stessi errori si ottengono da `Best(MonomialGram(n), AbsMoments(n))`, come $\frac23 - \sum_i b_i c_i$. Ecco i risultati.

| $n$ | $a_n$ | $\lVert \lvert x \rvert - p_n \rVert^2$ | $\lVert \lvert x \rvert - p_n \rVert$ | $n^{3/2}$ volte l'errore |
|---|---|---|---|---|
| 0 | $1/2$ | $1/6$ | $0.4082$ | |
| 2 | $5/8$ | $1/96$ | $0.1021$ | $0.289$ |
| 4 | $-3/16$ | $1/384$ | $0.0510$ | $0.408$ |
| 6 | $13/128$ | $25/24576$ | $0.0319$ | $0.469$ |
| 8 | $-17/256$ | $49/98304$ | $0.0223$ | $0.505$ |
| 10 | $49/1024$ | $147/524288$ | $0.0167$ | $0.530$ |
| 12 | $-75/2048$ | $363/2097152$ | $0.0132$ | $0.547$ |
| 14 | $957/32768$ | $61347/536870912$ | $0.0107$ | $0.560$ |
| 16 | $-1573/65536$ | $511225/6442450944$ | $0.00891$ | $0.570$ |
| 18 | $5291/262144$ | $5909761/103079215104$ | $0.00757$ | $0.578$ |
| 20 | $-9061/524288$ | $17631601/412316860416$ | $0.00654$ | $0.585$ |

L'errore per $n = 10$ è il valore $\frac{147}{524288}$ del test. L'ultima colonna cresce sempre più lentamente, quindi l'errore cala circa come $n^{-3/2}$. È lento: per il punto angoloso di $|x|$ in $0$ i coefficienti diventano piccoli solo come $n^{-3/2}$.
:::

::: solution exr:hilb-lean
Mathlib enuncia la legge per uno spazio con prodotto scalare reale come `parallelogram_law_with_norm`, con il campo `ℝ` come argomento esplicito.

```lean
import Mathlib.Analysis.InnerProductSpace.Basic

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] (x y : E) :
    ‖x + y‖ ^ 2 + ‖x - y‖ ^ 2 = 2 * (‖x‖ ^ 2 + ‖y‖ ^ 2) :=
  parallelogram_law_with_norm ℝ x y
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
