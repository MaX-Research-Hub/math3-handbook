---
title: Soluzioni
source: content/N5-complex-analysis/07-argument-principle/solutions.md
source_hash: "005badaa"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:argp-log-derivative
1. Per l'@eq:argp-log-rules, $f'/f = 3/(z - 2) + 1 - 1/(z + 1)$. I residui sono $3$ in $2$ e $-1$ in $-1$.
2. La funzione $\cos z$ ha uno zero semplice in $\pi/2$, quindi $(\cos z)'/\cos z$ ha residuo $1$ lì per la @prop:argp-log-derivative-residues. Dunque $\tan z$ ha residuo $-1$.
3. Per $|z|$ grande, $\frac{p'}{p} = \frac{2}{z} \big( 1 - \frac{1}{z} \big) \big( 1 - \frac{2}{z} + \frac{5}{z^2} \big)^{-1} = \frac{2}{z} \big( 1 - \frac{1}{z} \big) \big( 1 + \frac{2}{z} - \frac{1}{z^2} + \dots \big) = \frac{2}{z} + \frac{2}{z^2} - \frac{6}{z^3} + \dots$. Quindi $s_1 = 2$ e $s_2 = -6$. Le radici sono $1 \pm 2i$, e infatti $(1 + 2i)^2 + (1 - 2i)^2 = -6$.
:::

::: answer chk:argp-principle
1. In $D(0, 4)$ la funzione $\tan z$ ha gli zeri semplici $0$ e $\pm \pi$ e i poli semplici $\pm \pi/2$. I poli successivi $\pm 3\pi/2$ hanno modulo superiore a $4$. L'integrale è $3 - 2 = 1$.
2. Un polinomio non ha poli e ha un numero finito di zeri. Per $R$ maggiore dei moduli di tutti gli zeri, la circonferenza li racchiude tutti e i loro ordini hanno somma $n$.
3. Gli zeri di $f$ sono le radici quinte di $-1/10$, con modulo $10^{-1/5} \approx 0.63 < 1$. Quindi l'immagine della circonferenza gira $5$ volte attorno a $0$.
:::

::: answer chk:argp-rouche
1. Su $|z| = 1$, $|z^4 + 3| \le 4 < 6 = |6z|$, quindi il polinomio ha in $\mathbb{D}$ tanti zeri quanti ne ha $6z$, cioè uno. Su $|z| = 2$, $|6z + 3| \le 15 < 16 = |z^4|$, quindi ha quattro zeri in $D(0, 2)$.
2. Su $|z| = 1$, $|z^6 + z - 1| \le 3 < 5 = |{-5z^4}|$. Quindi ci sono quattro zeri in $\mathbb{D}$.
3. Con $f(z) = z$ e $g(z) = 2z$, $|f - g| = 1 = |f|$ sulla circonferenza, quindi la disuguaglianza stretta non vale. Scambiando i ruoli, $|g - f| = 1 < 2 = |g|$, e il teorema si applica. Entrambe le funzioni hanno uno zero in $\mathbb{D}$.
:::

::: answer chk:argp-open-mapping
1. Un disco che contiene $0$ contiene $\varepsilon$ e $-\varepsilon$ per $\varepsilon > 0$ piccolo, che hanno lo stesso quadrato. Nel semipiano destro, $z^2 = w^2$ dà $z = \pm w$, e $-w$ non sta nel semipiano quando ci sta $w$.
2. L'immagine $f(U)$ sta su una circonferenza $|w| = c$, e nessun disco sta in una circonferenza. Se $f$ non fosse costante, $f(U)$ sarebbe aperto e non vuoto per il @thm:argp-open-mapping, il che non è possibile. Quindi $f$ è costante.
3. Ogni $w$ con $|w| < 1$ ha una radice quadrata $z$ con $|z| = |w|^{1/2} < 1$. Quindi l'immagine è il disco unitario, che è aperto.
:::

::: answer chk:argp-hurwitz
1. Gli zeri di $\cos(z/n)$ sono $n \pi (k + 1/2)$ e il modulo minore è $n\pi/2 > R$. Il limite è la costante $1$, che non ha zeri, e il @thm:argp-hurwitz con un disco più grande di $D(0, R)$ dice anche che non ci sono zeri per $n$ sufficientemente grande.
2. Gli zeri di $f_n$ sono $0$ e $\pm \sqrt{3/n}$, e il limite $z^3$ ha uno zero di ordine $3$ in $0$. Per $n > 12$ si ha $\sqrt{3/n} < 1/2$, quindi $f_n$ ha tre zeri in $D(0, 1/2)$, tanti quanti $z^3$.
3. Sì. Il limite è $z$. Ogni $f_n$ è iniettiva: da $f_n(z) = f_n(w)$ segue $(z - w)(1 + (z + w)/n) = 0$, e $|z + w| < 2 \le n$. Ciò è coerente con il @cor:argp-univalent-limits.
:::

::: answer chk:argp-counting
1. Gli zeri $0$ e $\pm 1$ stanno in $D(0, 2)$, quindi l'integrale è $s_2 = 0 + 1 + 1 = 2$.
2. Per l'@eq:argp-newton, $e_1 = 0$, $e_2 = (0 - 2)/2 = -1$ e $3 e_3 = e_2 s_1 - e_1 s_2 + s_3 = 0$. Il polinomio è $z^3 - z$, con zeri $0$ e $\pm 1$.
3. Poiché $\pi > 3$, l'unico zero di $\sin z$ in $D(0, 3)$ è $0$. L'integrale è la somma di potenze $s_1 = 0$.
:::

::: answer chk:argp-stability
1. Il primo è $(z + 1)^3$, con tutti gli zeri in $-1$, quindi è stabile. Per il secondo, $a b = 2 < 3 = c$, quindi non è stabile. I suoi zeri sono vicino a $-1.28$ e $0.14 \pm 1.53 i$.
2. Se $c = 0$, allora $0$ è uno zero. Se $b = 0$ e $c > 0$, gli zeri $\pm i \sqrt c$ stanno sull'asse. Altrimenti $p(iy) = (c - y^2) + i b y$ non si annulla mai. Per $b > 0$ e $c > 0$ la curva arriva dalla direzione $-1$ nel semipiano inferiore e attraversa l'asse immaginario negativo, il punto $c > 0$ e l'asse immaginario positivo. Poi ritorna alla direzione $-1$ nel semipiano superiore. L'argomento aumenta di $2\pi$, quindi $L - R = 2$ e $L = 2$. Per $b < 0$ la curva va nel verso opposto, la variazione è $-2\pi$ e $R = 2$. Per $c < 0$ la curva resta nel semipiano sinistro, la variazione è $0$ e $L = R = 1$.
3. Per la regola del terzo grado, è stabile esattamente quando $k > 0$ e $2 \cdot 3 > k$, cioè $0 < k < 6$.
:::

## Esercizi

::: solution exr:argp-rouche-polynomials
Per $z^4 - 5z + 1$: su $|z| = 1$, $|z^4 + 1| \le 2 < 5 = |5z|$, quindi c'è uno zero in $\mathbb{D}$ e nessuno sulla circonferenza. Su $|z| = 2$, $|5z - 1| \le 11 < 16 = |z^4|$, quindi tutti e quattro gli zeri appartengono a $D(0, 2)$. Dunque tre zeri stanno nella corona circolare. I loro moduli sono $1.64$ e due volte $1.75$, e il quarto zero è vicino a $0.2$.

Per $z^6 + 4z^2 - 1$: su $|z| = 1$, $|z^6 - 1| \le 2 < 4 = |4z^2|$, quindi ci sono due zeri in $\mathbb{D}$. Su $|z| = 2$, $|4z^2 - 1| \le 17 < 64$, quindi tutti e sei stanno in $D(0, 2)$ e quattro stanno nella corona circolare. Infatti $w = z^2$ risolve $w^3 + 4w - 1 = 0$, che ha una radice reale vicina a $0.246$ e due radici complesse di modulo $2.015$.
:::

::: solution exr:argp-index-picture
Per l'@eq:argp-w-points, il numero di soluzioni in $\mathbb{D}$ è l'indice $n(f \circ \gamma, w)$ con $\gamma = C(0, 1)$. Conta le intersezioni della curva immagine con una semiretta da $w$, come nell'@eq:argp-winding. Il punto $w = 2$ sta tra i due giri, e l'indice è $1$. Il punto $w = -0.3$ sta dentro il giro piccolo, e l'indice è $2$. Il punto $w = 4$ sta fuori dal giro grande, e l'indice è $0$. Verifica diretta per $w = -0.3$: il polinomio $f + 0.3$ ha due zeri in $\mathbb{D}$, vicini a $0.82 - 0.15i$ e $-0.17 - 0.29i$, e uno vicino a $1.66$.
:::

::: solution exr:argp-residues
Per la prima funzione, $f(z) = (z - 1)^2 / \big( (z - i)^3 (z + i)^2 \big)$, poiché $z^2 + 1 = (z - i)(z + i)$ e un fattore $z + i$ si semplifica, per la @prop:argp-log-derivative-residues $f'/f$ ha residui $2$ in $1$, $-3$ in $i$ e $-2$ in $-i$.

Per $\sin z/z^3$ si ha $f'/f = \cot z - 3/z$. Ha poli semplici in $k\pi$ con residuo $1$ per $k \ne 0$, mentre in $0$ il residuo è $1 - 3 = -2$, poiché $f$ ha un polo di ordine $2$ in $0$.

Per $\cos(\pi z)$, $f'/f = -\pi \tan(\pi z)$. Ha poli semplici nei punti $k + 1/2$, $k \in \mathbb{Z}$, ciascuno con residuo $1$.
:::

::: solution exr:argp-quintic
Su $|z| = 1/2$, $|z^5 + 1| \le 1 + 1/32 < 7.5 = |15 z|$, quindi c'è uno zero in $D(0, 1/2)$. Su $|z| = 3/2$, $|z^5 + 1| \le 7.6 + 1 < 22.5 = |15 z|$, quindi c'è uno zero in $D(0, 3/2)$. Su $|z| = 2$, $|15 z + 1| \le 31 < 32 = |z^5|$, quindi tutti e cinque gli zeri appartengono a $D(0, 2)$. Nessuno zero sta sulle tre circonferenze, poiché le disuguaglianze sono strette. Quindi quattro zeri stanno nella corona circolare $3/2 < |z| < 2$. I loro moduli sono $1.96$ e $1.98$, ciascuno per due zeri.
:::

::: solution exr:argp-exp-power
Sia $f(z) = 3z^n$ e $g(z) = 3z^n - e^z$. Su $|z| = 1$ si ha $|f - g| = |e^z| = e^{\operatorname{Re} z} \le e < 3 = |f|$. Per il @thm:argp-rouche, $g$ ha $n$ zeri in $\mathbb{D}$, contati con i loro ordini. In uno zero si ha $e^z = 3z^n$, quindi $g'(z) = 3n z^{n - 1} - e^z = 3 z^{n - 1} (n - z)$. Qui $z \ne 0$, poiché $g(0) = -1$, e $z \ne n$, poiché $|z| < 1$. Dunque $g'(z) \ne 0$ e gli $n$ zeri sono semplici e distinti.
:::

::: solution exr:argp-injective-entire
1. Una funzione iniettiva non è costante. Per il @thm:argp-open-mapping, $f(\mathbb{D})$ è aperto. Supponi che $g(z) = f(1/z)$ abbia una singolarità essenziale in $0$. Per il @thm:laur-casorati-weierstrass, $g(\{ 0 < |z| < 1 \}) = f(\{ |z| > 1 \})$ è denso in $\mathbb{C}$, quindi interseca l'insieme aperto $f(\mathbb{D})$. Allora $f(z) = f(w)$ con $|z| > 1 > |w|$, contro l'iniettività.
2. Quindi $g$ ha una singolarità eliminabile o un polo in $0$. Se è eliminabile, $f$ è limitata fuori da $\mathbb{D}$ e su $\bar{\mathbb{D}}$, quindi $f$ è costante per il @thm:cif-liouville, il che non è possibile. Quindi $f$ ha un polo in $\infty$ ed è un polinomio per il @thm:laur-entire-polynomial. Se il suo grado $d$ è almeno $2$, allora $f - f(0)$ ha $d$ zeri contati con i loro ordini. L'iniettività lascia solo lo zero $0$, di ordine $d \ge 2$, quindi $f'(0) = 0$, contro la @prop:argp-univalent-derivative. Quindi $d = 1$.
:::

::: solution exr:argp-open-z2
1. Se $|z| < r$, allora $|z^2| < r^2$. Se $w = \rho e^{i\theta}$ con $\rho < r^2$, allora $z = \rho^{1/2} e^{i\theta/2}$ soddisfa $z^2 = w$ e $|z| < r$. Sul semidisco, $z = \rho e^{i\theta}$ con $0 < \rho < 1$ e $|\theta| < \pi/2$, e $z^2 = \rho^2 e^{2i\theta}$ con $|2\theta| < \pi$. Questi sono i punti di $\mathbb{D}$ esclusa la semiretta $(-1, 0]$, e ciascuno di essi proviene da un unico $z$.
2. Sia $|w - a^2| < r(2|a| - r)$ e siano $\pm z$ le radici quadrate di $w$. Poni $u = z - a$ e $v = -z - a$. Allora $uv = a^2 - w$ e $u + v = -2a$, quindi $|u| + |v| \ge 2|a|$. Sia $m = \min(|u|, |v|)$. Se $m \ge r$, allora o $m \le |a|$ e $|uv| \ge m(2|a| - m) \ge r(2|a| - r)$, poiché $t(2|a| - t)$ cresce su $[0, |a|]$, oppure $m > |a|$ e $|uv| \ge m^2 > |a|^2 \ge r(2|a| - r)$. Entrambi i casi contraddicono $|uv| = |w - a^2| < r(2|a| - r)$. Quindi una radice quadrata di $w$ appartiene a $D(a, r)$.
3. L'immagine di $(-1, 1)$ è $[0, 1)$ e nessun intorno di $0$ vi appartiene. Il passo senza analogo reale è il conteggio: per $w$ vicino a $f(a)$ l'equazione $f(z) = w$ ha $m$ soluzioni complesse vicino ad $a$ per il @thm:argp-local-form, ma $x^2 = w$ non ha soluzione reale per $w < 0$.
:::

::: solution exr:argp-stable-cubic
Per $z^3 + 4z^2 + 5z + 2$, $\Delta_1 = 4$, $\Delta_2 = 20 - 2 = 18$ e $\Delta_3 = 2 \cdot 18 = 36$. È stabile. Infatti è $(z + 1)^2 (z + 2)$.

Per $z^3 + z^2 + 4z + 30$, $\Delta_2 = 4 - 30 < 0$, quindi non è stabile. Infatti $-3$ è uno zero e il polinomio è $(z + 3)(z^2 - 2z + 10)$, con zeri $1 \pm 3i$. Dunque $L = 1$ e $R = 2$. Sull'asse, $p(iy) = (30 - y^2) + i y (4 - y^2)$. Per $y \to -\infty$ il punto tende a $\infty$ nella direzione $i$, e per $y \to \infty$ nella direzione $-i$. In mezzo attraversa l'asse immaginario positivo in $y = -\sqrt{30}$, attraversa l'asse reale positivo tre volte in $y = -2, 0, 2$ senza girare attorno a $0$, e attraversa l'asse immaginario negativo in $y = \sqrt{30}$. L'argomento passa da $\pi/2$ a $-\pi/2$, una variazione di $-\pi = \pi (L - R)$.

Per $z^4 + 2z^3 + 3z^2 + 2z + 1$, la matrice di Hurwitz ha righe $(2, 2, 0, 0)$, $(1, 3, 1, 0)$, $(0, 2, 2, 0)$ e $(0, 1, 3, 1)$. I minori sono $\Delta_1 = 2$, $\Delta_2 = 4$, $\Delta_3 = 4$ e $\Delta_4 = 4$, quindi è stabile. Infatti è $(z^2 + z + 1)^2$.
:::

::: solution exr:argp-one-root
Moltiplica per $e^{z}$: le soluzioni sono gli zeri di $g(z) = e^{\lambda} z - e^{z}$. Sia $f(z) = e^\lambda z$. Su $|z| = 1$, $|f - g| = |e^z| \le e < e^\lambda = |f|$. Per il @thm:argp-rouche, $g$ ha uno zero in $\mathbb{D}$, come $f$. Su $[0, 1]$ la funzione reale $x e^{\lambda - x} - 1$ vale $-1$ in $0$ ed $e^{\lambda - 1} - 1 > 0$ in $1$. Dunque ha uno zero in $(0, 1)$, ed è l'unica soluzione in $\mathbb{D}$.
:::

::: solution exr:argp-principle-direct
Sia $f$ meromorfa in un intorno di $\bar D(c, r)$ senza zeri né poli su $C(c, r)$. Gli zeri e i poli sono isolati, quindi in $\bar D(c, r)$ ce n'è un numero finito, ed esiste $r' > r$ tale che nessuno stia in $r \le |z - c| < r'$. Siano $a_j$ gli zeri e $b_k$ i poli in $D(c, r)$, ripetuti secondo i loro ordini. Allora $g = f \prod_k (z - b_k) / \prod_j (z - a_j)$ ha singolarità eliminabili in questi punti e, dopo l'eliminazione, $g$ è olomorfa senza zeri su $D(c, r')$. Per l'@eq:argp-log-rules,
$$ \frac{f'}{f} = \frac{g'}{g} + \sum_j \frac{1}{z - a_j} - \sum_k \frac{1}{z - b_k} . $$
La funzione $g'/g$ è olomorfa su $D(c, r')$, quindi il suo integrale su $C(c, r)$ è $0$ per il @thm:cint-cauchy-disc. Per $|a - c| < r$, $\oint_{C(c, r)} dz/(z - a) = 2\pi i$, poiché $C(c, r)$ ha indice $1$ rispetto ad $a$. Dunque l'integrale di $f'/f$ è $2\pi i$ volte il numero degli zeri meno il numero dei poli.
:::

::: solution exr:argp-rouche-symmetric
Se $f(z) = 0$ in un punto di $\Gamma^*$, la disuguaglianza dà $|g(z)| < |g(z)|$. Quindi $f \ne 0$ su $\Gamma^*$, e allo stesso modo $g \ne 0$. Sia $h = g/f$ vicino a $\Gamma^*$. Dividendo per $|f|$ si ottiene $|1 - h| < 1 + |h|$. L'uguaglianza nella disuguaglianza triangolare $|1 - h| \le 1 + |h|$ vale esattamente quando $-h$ è un numero reale $\ge 0$. Quindi $h$ non assume alcun valore in $(-\infty, 0]$ su $\Gamma^*$, e dunque su un insieme aperto $W \supseteq \Gamma^*$. Su $W$, $\operatorname{Log} h$ è olomorfa con derivata $h'/h$. Quindi $\oint_\Gamma h'/h \, dz = 0$ per il @thm:cint-primitive-integral, e la fine della dimostrazione del @thm:argp-rouche dà lo stesso conteggio per $f$ e per $g$.
:::

::: solution exr:argp-open-minimum
Poiché $|f - f(a)| > 0$ sulla circonferenza compatta, si ha $\delta > 0$. Sia $|w - f(a)| < \delta$. Su $C(a, r)$ vale $|f - w| \ge |f - f(a)| - |f(a) - w| > 2\delta - \delta = \delta$, mentre $|f(a) - w| < \delta$. Quindi il minimo di $|f - w|$ su $\bar D(a, r)$ è raggiunto in un punto di $D(a, r)$. Se $f - w$ non avesse uno zero in $D(a, r)$, allora $f - w$ sarebbe costante su $D(a, r)$ per il @cor:cif-minimum-modulus, e $f$ sarebbe costante su $U$ per il @thm:cif-identity. Dunque $D(f(a), \delta) \subseteq f(D(a, r))$.

Per un insieme aperto $V \subseteq U$ e $a \in V$, gli zeri di $f - f(a)$ sono isolati, quindi esiste $r > 0$ tale che $\bar D(a, r) \subseteq V$ e $f \ne f(a)$ su $C(a, r)$. Allora $f(V)$ contiene un disco di centro $f(a)$, dunque $f(V)$ è aperto.
:::

::: solution exr:argp-hurwitz-integral
Sia $\delta = \min_{C(a, r)} |f| > 0$. Per il @thm:cif-weierstrass, $f_n \to f$ e $f_n' \to f'$ uniformemente sulla circonferenza compatta. Per $n$ sufficientemente grande, $|f_n| \ge \delta/2$ sulla circonferenza, e
$$ \Big| \frac{f_n'}{f_n} - \frac{f'}{f} \Big| = \frac{|f_n' f - f' f_n|}{|f_n| \, |f|} \le \frac{2}{\delta^2} \big( |f_n' - f'| \, |f| + |f'| \, |f - f_n| \big) \to 0 $$
uniformemente su $C(a, r)$. Gli integrali convergono quindi per il @thm:cint-estimate. Per il @thm:argp-argument-principle gli integrali sono i numeri $N_n$ degli zeri di $f_n$ in $D(a, r)$, e il limite è il numero $N$ degli zeri di $f$. Una successione convergente di interi è costante da un certo indice in poi, quindi $N_n = N$ per $n$ sufficientemente grande.
:::

::: solution exr:argp-szego
1. Ponendo $j = n - k$,
$$ \frac{n!}{(nz)^n} s_n(nz) = \sum_{j = 0}^{n} c_{n, j} \, z^{-j} , \qquad c_{n, j} = \frac{n (n - 1) \cdots (n - j + 1)}{n^j} . $$
Qui $0 \le c_{n, j} \le 1$, e $c_{n, j} \to 1$ per ogni $j$ fisso. Per $|z| \ge \rho > 1$ i termini sono al più $\rho^{-j}$, una maggiorante sommabile, quindi la somma tende a $\sum_j z^{-j} = 1/(1 - 1/z)$, uniformemente per $|z| \ge \rho$.
2. Ponendo $k = n + j$,
$$ \frac{n!}{(nz)^n} \big( e^{nz} - s_n(nz) \big) = \sum_{j \ge 1} d_{n, j} \, z^j , \qquad d_{n, j} = \frac{n^j}{(n + 1) \cdots (n + j)} . $$
Ancora $0 < d_{n, j} \le 1$ e $d_{n, j} \to 1$, e per $|z| \le \rho < 1$ i termini sono al più $\rho^j$. Quindi la somma tende a $z/(1 - z)$, uniformemente per $|z| \le \rho$.
3. Per la formula di Stirling, $n! = \sqrt{2\pi n} \, n^n e^{-n} (1 + o(1))$. Quindi $\big| (nz)^n/(n! \, e^{nz}) \big| = |z|^n e^{n (1 - \operatorname{Re} z)} (2\pi n)^{-1/2} (1 + o(1))$, e la radice $n$-esima tende a $|z| e^{1 - \operatorname{Re} z} = |z e^{1 - z}|$.
4. Dividiamo $K$ nelle parti compatte $K_1 = K \cap \{ |z| \ge 1 \}$, $K_2 = K \cap \{ |z| \le 1, |z e^{1 - z}| \le 1 \}$ e $K_3 = K \cap \{ |z| \le 1, |z e^{1 - z}| \ge 1 \}$. Su $K_1$ i punti soddisfano $|z| \ge \rho > 1$, e il punto 1 dà $s_n(nz) = \frac{(nz)^n}{n!} \big( \frac{z}{z - 1} + o(1) \big)$, che non è $0$ per $n$ grande. Su $K_2$, $|z e^{1 - z}| \le q < 1$ e $|z| \le \rho < 1$, quindi dai punti 2 e 3
$$ s_n(nz) = e^{nz} \Big( 1 - \frac{(nz)^n}{n! \, e^{nz}} \big( \tfrac{z}{1 - z} + o(1) \big) \Big) , $$
e il secondo termine nella parentesi tende a $0$. Su $K_3$, $|z e^{1 - z}| \ge q > 1$, quindi $z \ne 0$, e la stessa formula, divisa per $(nz)^n/n!$, dà $s_n(nz) \, n!/(nz)^n = -z/(1 - z) + o(1)$, che non è $0$ per $n$ grande. Quindi ogni punto limite degli zeri di $s_n(nz)$ appartiene alla curva oppure alla circonferenza unitaria. Szegő dimostrò con una stima più fine vicino a $|z| = 1$ che i punti limite sono esattamente i punti della curva, come suggerisce la @fig:argp-szego.
:::

::: solution exr:argp-delves-lyness
1. Per $|z| = r$, $\frac{z^{p + 1}}{z - a} = \sum_{m \ge 0} a^m z^{p - m}$. La media di $(r\omega^k)^{p - m}$ rispetto a $k$ è $r^{p - m}$ quando $N$ divide $p - m$, e $0$ altrimenti. Poiché $0 \le p < N$, gli indici che contano sono $m = p + jN$, $j \ge 0$. La somma è $\sum_j a^{p + jN} r^{-jN} = a^p/(1 - (a/r)^N)$.
2. Per l'@eq:argp-log-rules, $f'/f = \sum_j 1/(z - a_j) + h$, dove $h = g'/g$ e $g = f / \prod_j (z - a_j)$ non ha zeri in $D(0, \rho)$. La somma @eq:argp-trapezoid con $c = 0$ è la media di $z_k^{p + 1} f'(z_k)/f(z_k)$. Per il punto 1, la prima parte dà $\sum_j a_j^p / (1 - (a_j/r)^N)$, che differisce da $s_p$ al più di $\sum_j |a_j|^p \, q^N / (1 - q^N)$ con $q = \max_j |a_j|/r$. La seconda parte è la media discreta di $H(z) = z^{p + 1} h(z)$, che è olomorfa su $D(0, \rho)$ con $H(0) = 0$. Per la @prop:cif-trapezoid-error con $n = 0$ e un raggio $\rho' < \rho$, è al più $M' (r/\rho')^N / (1 - (r/\rho')^N)$ con $M' = \max_{C(0, \rho')} |H|$.
3. Se $s_0$ è grande, il polinomio del passo 6 ha un grado elevato e i suoi zeri dipendono sensibilmente dai coefficienti, che portano gli errori delle somme. Così Delves e Lyness suddividono il disco finché ogni parte contiene pochi zeri. Se uno zero sta vicino alla circonferenza, $q$ è vicino a $1$ e l'errore decresce lentamente in $N$. Inoltre $f'/f$ è grande vicino allo zero, quindi i termini della somma perdono accuratezza.
:::

::: solution exr:argp-count-compute
Gli zeri nei quadrati sono $-0.37$ e $0.61$ per $h = 1$, in più $4.71$ per $h = 5$ e $h = 8$, e anche $6.26 \pm 8.11 i$ per $h = 9$. Quindi i conteggi veri sono $2$, $3$, $3$ e $5$.

1. Con la regola del dimezzamento la funzione restituisce $2$, $3$, $3$ per $h = 1, 5, 8$ sia con $n = 1$ sia con $n = 4$, con un numero di valutazioni tra $26$ e $68$. Per $h = 9$ e $n = 1$ restituisce $2$, che è sbagliato, e con $n = 4$ restituisce $5$ dopo $60$ valutazioni.
2. Senza il dimezzamento, $n = 1$ dà $0$ per ogni quadrato. Per $h = 1$, ogni $n \ge 2$ dà $2$. Per $h = 5$, $n = 2$ e $n = 4$ danno $1$, e $n = 8$ dà $3$. Per $h = 8$, $n = 2$ dà $1$, $n = 4$ dà $-1$ e $n = 8$ dà $3$. Per $h = 9$, $n = 2$ e $n = 4$ danno $1$, e $n = 8$ dà $5$.
3. La regola dimezza un passo quando l'argomento di $f(b)/f(a)$ supera $\pi/4$. Non riesce a vedere un giro dell'immagine di un multiplo di $2\pi$ all'interno di un passo, se i due valori agli estremi hanno argomento vicino. Sui quadrati grandi $e^z$ cresce come $e^{h}$ sul bordo destro e compie giri rapidi, poiché $\arg e^{z} = \operatorname{Im} z$. Per $h = 9$ e $n = 1$ alcuni primi passi superano questo controllo con un argomento sbagliato. Una partenza più fine, oppure una maggiorazione di $|f'|$ che controlli il passo, elimina l'errore.
:::

::: solution exr:argp-lean
Il teorema `AnalyticOnNhd.is_constant_or_isOpen` afferma che una funzione analitica su un insieme aperto preconnesso è costante oppure manda sottoinsiemi aperti in aperti. Una funzione intera è analitica in ogni punto.

```lean
example (f : ℂ → ℂ) (hf : Differentiable ℂ f) (h : ¬ ∃ w, ∀ z, f z = w) :
    IsOpen (Set.range f) := by
  have ha : AnalyticOnNhd ℂ f Set.univ := fun z _ => hf.analyticAt z
  rcases ha.is_constant_or_isOpen isPreconnected_univ with ⟨w, hw⟩ | h2
  · exact absurd ⟨w, fun z => hw z (Set.mem_univ z)⟩ h
  · simpa [Set.image_univ] using h2 Set.univ subset_rfl isOpen_univ
```
:::
