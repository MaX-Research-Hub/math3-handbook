---
title: Soluzioni
source: content/G6-riemann-surfaces/03-forms-on-surfaces/solutions.md
source_hash: "2cc412f1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sdf-examples
1. $z \, dz = -dw/w^3$, con uno zero semplice in $0$ e un polo triplo in $\infty$. $dz/z = -dw/w$, con poli semplici in $0$ e $\infty$ e nessuno zero.
2. Per l'@eq:sdf-genus-two-infinity, $x^2 \, dx/y = -du/(u v) = -2 \, dv/(u (1 - 6u^5))$. Poiché $u$ ha uno zero doppio in $\infty$, questo differenziale ha lì un polo doppio. Gli zeri sono $(0, i)$ e $(0, -i)$, tutti e due doppi, dato che $x$ è una carta in quei punti.
3. In $dz' = 2 \, dz$, un multiplo costante di $dz$, come afferma la @prop:sdf-torus-dz.
:::

::: answer chk:sdf-forms
1. $dx = \frac{1}{2} \, dz + \frac{1}{2} \, d\bar{z}$. Per l'@eq:sdf-type-split con $P = x$ e $Q = y$, $x \, dx + y \, dy = \frac{1}{2} \bar{z} \, dz + \frac{1}{2} z \, d\bar{z}$.
2. $f = z \bar{z}$, quindi $\bar{\partial} f = z \, d\bar{z}$ e $\partial \bar{\partial} f = dz \wedge d\bar{z} = -2i \, dx \wedge dy$. Questo è coerente con l'@eq:sdf-laplace, poiché $\Delta f = 4$.
3. $d\bar{f} = \overline{df}$, e la coniugazione scambia i tipi, quindi $\bar{\partial} \bar{f} = \overline{\partial f} = 0$. Allora $\bar{f}$ è olomorfa per la @prop:sdf-holomorphic-dbar.
:::

::: answer chk:sdf-holomorphic
1. L'ordine è $2$ in $0$ e $-1$ in $1$. In $\infty$ la forma è $-dw/(w^3 (1 - w))$, di ordine $-3$. Tutti gli altri ordini sono $0$ e la somma è $-2$.
2. Qui $g = 3$ e la base è $dx/y$, $x \, dx/y$, $x^2 \, dx/y$. Per l'@eq:sdf-hyperelliptic-infinity si ha $dx/y = -u^2 \, du/v$, quindi ha uno zero doppio in ognuno dei due punti sopra $\infty$ e nessun altro zero.
3. A meno del fattore $1/4$ derivante da $f_y = 4y^3$ sono $dx/y^3$, $x \, dx/y^3$ e $y \, dx/y^3 = dx/y^2$.
:::

::: answer chk:sdf-degree
1. $d\wp = \wp' \, dz$. Ha un polo triplo in $[0]$ e zeri semplici nei tre semiperiodi (@exr:rsurf-torus-orders). Il grado è $3 - 3 = 0 = 2 \cdot 1 - 2$.
2. $2g - 2 = 1 + 5 = 6$, quindi $g = 4$.
3. Gli zeri sono i punti della curva sulla retta $X = 0$, dove $Y^3 Z = 0$. In $(0 : 0 : 1)$ la funzione $y$ è una carta e $x = -y^3 + \cdots$, quindi l'ordine è $3$. In $(0 : 1 : 0)$ usa la carta $r = X/Y$ dell'@ex:sdf-klein-zeros. Lì $t = Z/Y$ ha ordine $3$, quindi $x = r/t$ ha ordine $-2$ e $\omega_1$ ha ordine $3$. Quindi l'ordine è $1$ e la somma è $4$.
:::

::: answer chk:sdf-integration
1. $d(d\bar{z}) = 0$. L'integrale lungo un cammino con il sollevamento da $0$ a $\lambda$ è $\bar{\lambda}$. Quindi i periodi sono i numeri $\bar{\lambda}$ con $\lambda \in \Lambda$.
2. Vicino a ogni punto $df/f = d \log f$ per un ramo olomorfo di $\log f$. Prolunga il ramo lungo un cammino chiuso. Alla fine $e^{\log f}$ è di nuovo $f$, quindi $\log f$ è cambiato di $2 \pi i n$ con $n \in \mathbb{Z}$, e questo è l'integrale.
3. Le radici sono $2, 1, -2$, e l'integrale è $\pi/M(\sqrt{4}, \sqrt{1}) = \pi/M(2, 1)$. Le medie sono $(1.5, \; 1.414214)$ e $(1.457107, \; 1.456475)$, quindi $M(2, 1) \approx 1.45679$ e l'integrale è circa $2.15652$.
:::

::: answer chk:sdf-residues
1. $z^3/(z^2 - 1) = z + \frac{1}{2} \big( \frac{1}{z - 1} + \frac{1}{z + 1} \big)$, quindi i residui in $1$ e $-1$ sono $\frac{1}{2}$. Il coefficiente di $1/z$ per $|z|$ grande è $1$, quindi il residuo in $\infty$ è $-1$. La somma è $0$.
2. Il primo non è possibile, poiché il residuo in un polo semplice non è $0$ e sarebbe tutta la somma. Il secondo è possibile: $dz$ su $\mathbb{P}^1$ ha un polo, un polo doppio in $\infty$.
3. L'unico polo è $\infty$, quindi per il @thm:sdf-residue-theorem il residuo lì è $0$. In tutti gli altri punti il differenziale è olomorfo, con residuo $0$.
:::

::: answer chk:sdf-star
1. $\star (dz/z) = -i \, dz/z = -i \, dr/r + d\theta$. Poiché $dz/z = dr/r + i \, d\theta$ e $\star$ manda forme reali in forme reali, $\star (dr/r) = d\theta$ e $\star d\theta = -dr/r$.
2. Per la @prop:sdf-star-conformal $i \star \omega = \omega^{1,0} - \omega^{0,1}$. Quindi $\omega + i \star \omega = 2 \omega^{1,0} = (P - iQ) \, dz$.
3. L'area del toro è $1$. Per l'@eq:sdf-pointwise $\| dx \|^2 = 1$, e $\langle dx, dz \rangle = \langle dx, dx + i \, dy \rangle = 1$.
:::

## Esercizi

::: solution exr:sdf-dz-infinity
1. $dz = -dw/w^2$ ha ordine $-2$ in $\infty$. La forma $z^n \, dz$ ha ordine $n$ in $0$, ed è $-w^{-n - 2} \, dw$, quindi il suo ordine in $\infty$ è $-n - 2$.
2. Siano $a$ e $b$ i coefficienti direttivi di $p$ e $q$. Per $w \to 0$, $R(1/w) = w^{\deg q - \deg p} (a/b + O(w))$. Moltiplica per $-dw/w^2$.
3. Gli zeri di $p$ e $q$ in $\mathbb{C}$ danno gli ordini nei punti finiti, con somma $\deg p - \deg q$. Aggiungendo $\operatorname{ord}_\infty (R \, dz) = \deg q - \deg p - 2$ ottieni $-2$.
:::

::: solution exr:sdf-rational-residues
1. $\frac{1}{z^2 + 1} = \frac{1}{2i} \big( \frac{1}{z - i} - \frac{1}{z + i} \big)$, quindi i residui sono $\frac{1}{2i}$ in $i$ e $-\frac{1}{2i}$ in $-i$. Nella carta $w$, $\omega = -dw/(1 + w^2)$. Quindi in $\infty$ l'ordine è $0$ e il residuo è $0$.
2. $\frac{z}{z^2 + 1} = \frac{1}{2} \big( \frac{1}{z - i} + \frac{1}{z + i} \big)$, con residuo $\frac{1}{2}$ in tutti e due i punti. In $\infty$, $z \, \omega = -dw/(w (1 + w^2))$ ha un polo semplice con residuo $-1$. Le somme sono $\frac{1}{2i} - \frac{1}{2i} + 0 = 0$ e $\frac{1}{2} + \frac{1}{2} - 1 = 0$.
:::

::: solution exr:sdf-rotation-form
1. Qui $P = -y$ e $Q = x$, quindi $\frac{1}{2} (P - iQ) = -\frac{i}{2} (x - iy) = -\frac{i}{2} \bar{z}$. Per l'@eq:sdf-type-split si ha $\omega^{1,0} = -\frac{i}{2} \bar{z} \, dz$ e $\omega^{0,1} = \frac{i}{2} z \, d\bar{z}$. Nessuno dei due è $0$, quindi $\omega$ non ha nessuno dei due tipi.
2. $\partial \omega = d(\omega^{0,1}) = \frac{i}{2} \, dz \wedge d\bar{z} = dx \wedge dy$ per l'@eq:sdf-area. $\bar{\partial} \omega = d(\omega^{1,0}) = -\frac{i}{2} \, d\bar{z} \wedge dz = dx \wedge dy$. La somma è $2 \, dx \wedge dy = d\omega$.
3. $\star \omega = -Q \, dx + P \, dy = -x \, dx - y \, dy$.
:::

::: solution exr:sdf-cubic
1. Nei tre punti $y$ è una carta, poiché $h'(x) = 3x^2 - 1$ assume lì i valori $-1$, $2$ e $2$. Da $2y \, dy = (3x^2 - 1) \, dx$ ottieni $dx/y = 2 \, dy/(3x^2 - 1)$, senza zeri né poli. Negli altri punti affini $x$ è una carta e $y \neq 0$. Per $\infty$ prendi l'@eq:sdf-hyperelliptic-infinity. Con $g = 1$ e $j = 0$, $dx/y = -du/v$ su $v^2 = u^4 h(1/u) = u - u^3$. In $\infty$, $u = v = 0$, $v$ è una carta, e $du/v = 2 \, dv/(1 - 3u^2)$ non ha né zeri né poli.
2. Per la parte 1, $dx = y \cdot dx/y$ ha gli ordini della funzione $y$. Quindi ha zeri semplici nei tre punti con $y = 0$. In $\infty$, $y = v/u^2$ ha ordine $1 - 4 = -3$, quindi $dx$ ha un polo di ordine $3$, e il grado è $0$. Per $dy = \frac{1}{2} (3x^2 - 1) \, dx/y$ gli zeri sono i punti con $x = \pm 1/\sqrt{3}$. Lì $y^2 = x(x^2 - 1) \neq 0$, quindi sono quattro zeri semplici. In $\infty$, $x = 1/u$ ha ordine $-2$, quindi $dy$ ha un polo di ordine $4$. Il grado è $4 - 4 = 0$.
:::

::: solution exr:sdf-dbar-rules
1. $df_p = (\partial f)_p + (\bar{\partial} f)_p$ è una somma di un'applicazione $\mathbb{C}$-lineare e una antilineare $T_p X \to \mathbb{C}$. Se $\bar{\partial} f = 0$, allora $df_p$ è $\mathbb{C}$-lineare. Se $df_p$ è $\mathbb{C}$-lineare, allora $(\bar{\partial} f)_p = df_p - (\partial f)_p$ è sia antilineare sia $\mathbb{C}$-lineare. Un'applicazione $\ell$ di questo tipo soddisfa $i \, \ell(v) = \ell(Jv) = -i \, \ell(v)$, quindi è $0$.
2. Prendi le parti di tipo $(0, 1)$ in $d(fg) = f \, dg + g \, df$. La moltiplicazione per una funzione conserva i tipi.
:::

::: solution exr:sdf-orders-infinity
1. $x$ ha un polo di ordine $2$ in $\infty$, quindi $\operatorname{ord}_\infty (dx) = -2 - 1 = -3$ e $\operatorname{ord}_\infty (dx/y) = -3 + 5 = 2$.
2. $\operatorname{ord}_\infty (x^i y^j \, dx) = -2i - 5j - 3$.
3. In un punto $(a, 0)$ con $a^5 = 1$, $y$ è una carta, $x \neq 0$ e $dx = 2y \, dy/(5x^4)$ ha ordine $1$. Quindi l'ordine di $x^i y^j \, dx$ è $j + 1$ e serve $j \geq -1$. Negli altri punti affini non c'è un polo per $i \geq 0$. In $\infty$ serve $2i + 5j + 3 \leq 0$. Per $j \geq 0$ questa condizione non è soddisfatta, mentre per $j = -1$ dà $i \leq 1$. Quindi le forme sono $dx/y$ e $x \, dx/y$.
:::

::: solution exr:sdf-residue-algebra
1. Se $F = \sum a_n z^n$, allora $F' = \sum n a_n z^{n - 1}$ e il coefficiente di $z^{-1}$ è $0 \cdot a_0 = 0$. Per $n \neq -1$, $w^n \, dw = dF$ con $F = w^{n + 1}/(n + 1)$, una funzione meromorfa in $z$ in $0$. Quindi nella carta $z$ è $F'(z) \, dz$, con residuo $0$.
2. $dw = (h + z h') \, dz$, quindi $dw/w = dz/z + (h'/h) \, dz$. Il secondo termine è olomorfo in $0$, poiché $h(0) \neq 0$.
3. $\omega = \sum_{n = -m}^{-1} c_n w^n \, dw + \omega_0$ con $\omega_0$ olomorfa in $p$. Nella carta $z$ il residuo è una somma di un numero finito di residui. Per le parti 1 e 2 è $c_{-1} \cdot 1$, il residuo nella carta $w$.
:::

::: solution exr:sdf-zeros-pencil
1. Per l'@ex:sdf-genus-two $dx/y$ non ha zero in un punto affine, e $x \, dx/y$ non ne ha in $\infty$. Quindi gli zeri di $x \, dx/y$ sono quelli della funzione $x$, zeri semplici in $(0, i)$ e $(0, -i)$.
2. In $\infty$ la funzione $x - a$ ha un polo di ordine $2$ e $dx/y$ uno zero doppio, quindi $\omega_a$ ha ordine $0$. Nei punti affini gli zeri sono quelli di $x - a$. Per $a^5 \neq 1$ si tratta di due zeri semplici in $(a, \pm \sqrt{a^5 - 1})$. Per $a^5 = 1$, $y$ è una carta in $(a, 0)$ e $x - a = y^2/(5a^4) + \cdots$, quindi c'è un solo zero doppio in $(a, 0)$.
3. Sia $\omega = (c_0 + c_1 x) \, dx/y$. In un punto affine $p = (x_0, y_0)$ si annulla esattamente quando $c_0 + c_1 x_0 = 0$, quindi è un multiplo di $\omega_{x_0}$. In $\infty$, $dx/y$ si annulla e $x \, dx/y$ no, quindi $\omega$ si annulla esattamente quando $c_1 = 0$, ed è un multiplo di $dx/y$.
:::

::: solution exr:sdf-pullback
Sia $e = e_p$. Prendi le carte $z$ in $p$ e $w$ in $F(p)$ con $w = z^e$, e sia $\omega = \sum_{n \geq k} c_n w^n \, dw$ con $c_k \neq 0$. Allora
$$ F^* \omega = \sum_{n \geq k} e \, c_n \, z^{e(n + 1) - 1} \, dz . $$

1. Il primo esponente è $e(k + 1) - 1$. Solo i punti sopra i poli di $\omega$ possono essere poli. Se avessero un punto di accumulazione $q$, allora $F(q)$ sarebbe un polo di $\omega$ per continuità, e $q$ sarebbe un punto di accumulazione della fibra sopra $F(q)$. Ma quella fibra è discreta. Quindi $F^* \omega$ è un differenziale meromorfo.
2. L'esponente $e(n + 1) - 1$ è $-1$ solo per $n = -1$, e il coefficiente è $e \, c_{-1}$.
3. $F^* dz = n z^{n - 1} \, dz$ ha ordine $n - 1$ in $0$ e $-(n - 1) - 2 = -n - 1$ in $\infty$. In tutti e due i punti $e = n$. La formula dà $n(0 + 1) - 1 = n - 1$ e $n(-2 + 1) - 1 = -n - 1$.
:::

::: solution exr:sdf-imaginary-period
1. Con $x = -t$, $-h(-t) = (t + e_1)(t + e_2)(t + e_3)$, una cubica con radici $-e_3 > -e_2 > -e_1$, e $t$ varia in $[-e_3, \infty)$. Per l'@eq:sdf-agm-period l'integrale è $\pi/M(\sqrt{-e_3 + e_1}, \sqrt{-e_3 + e_2})$.
2. $T'(x) = c/(x - e_2)^2 > 0$. Per $x \to -\infty$, $T(x) \to e_2$, e $T(e_3) = e_1$. Inoltre
$$ T - e_1 = \frac{(e_1 - e_2)(e_3 - x)}{x - e_2} , \quad T - e_2 = \frac{(e_1 - e_2)(e_3 - e_2)}{x - e_2} , \quad T - e_3 = \frac{(e_2 - e_3)(x - e_1)}{x - e_2} . $$
Il prodotto è $c^2 (x - e_1)(x - e_3)/(x - e_2)^3 = c^2 h(x)/(x - e_2)^4$. Quindi $T'(x) \, dx/\sqrt{-h(T(x))} = dx/\sqrt{-h(x)}$, e i due integrali sono uguali.
3. Su $(e_2, e_1)$, $h < 0$ e $y = \pm i \sqrt{-h}$. I due sollevamenti del segmento si incontrano in $(e_2, 0)$ e $(e_1, 0)$, quindi insieme formano un laccio chiuso. All'andata $dx/y = \mp i \, dx/\sqrt{-h}$. Al ritorno sia $dx$ sia $y$ cambiano segno, quindi l'integrale è lo stesso. Il periodo è $\mp 2i$ volte l'integrale della parte 2.
:::

::: solution exr:sdf-hurwitz-from-degree
1. Somma la formula dell'@exr:sdf-pullback sui punti di $X$. La somma sulla fibra di $q \in Y$ è $\operatorname{ord}_q \omega \sum_{F(p) = q} e_p + \sum_{F(p) = q} (e_p - 1)$, e $\sum_{F(p) = q} e_p = n$ per il @thm:brc-degree. Solo un numero finito di termini non è $0$.
2. Se $f$ è una funzione meromorfa non costante su $Y$, allora anche $f \circ F$ lo è su $X$, poiché $F$ è suriettiva. Per il @thm:sdf-degree su $Y$ e su $X$, $\deg \omega = 2h - 2$ e $\deg (F^* \omega) = 2g - 2$. Sostituisci nella parte 1.
:::

::: solution exr:sdf-fermat-forms
1. Qui $f = x^d + y^d - 1$ e $dx/y^{d - 1} = d \, dx/f_y$, che non ha zeri nella parte affine. Quindi gli zeri di $\omega_{a,b}$ lì sono quelli di $x^a y^b$. Dove $x = 0$, si ha $y^d = 1$, quindi $f_y \neq 0$, $x$ è una carta e l'ordine è $a$ in questi $d$ punti. Allo stesso modo l'ordine è $b$ nei $d$ punti con $y = 0$. I punti all'infinito sono $(1 : \eta : 0)$ con $\eta^d = -1$. Nella carta dell'@eq:sdf-plane-infinity, $G = 1 + s^d - t^d$ e $G_s = d s^{d - 1} \neq 0$, quindi $t$ è una carta. Per $P = x^a y^b$, $Q = t^{d - 3 - a - b} s^b$ con $s = \eta \neq 0$ nel punto. Quindi l'ordine è $d - 3 - a - b$.
2. La somma è $d \, (a + b + d - 3 - a - b) = d(d - 3)$, e $2g - 2 = (d - 1)(d - 2) - 2 = d^2 - 3d$.
3. Tutte e due le applicazioni derivano da applicazioni lineari di $\mathbb{P}^2$, quindi sono automorfismi di $C$. La prima riporta $\omega_{a,b}$ in $\zeta^{a + 1} \omega_{a,b}$ e la seconda in $\zeta^{b - (d - 1)} \omega_{a,b} = \zeta^{b + 1} \omega_{a,b}$. Un automorfismo conserva il prodotto scalare per la @prop:sdf-star-conformal. Quindi $\langle \omega_{a,b}, \omega_{a',b'} \rangle$ è uguale a $\zeta^{a - a'}$ volte se stesso e $\zeta^{b - b'}$ volte se stesso. Gli esponenti sono compresi tra $-(d - 3)$ e $d - 3$, quindi i fattori sono $1$ solo quando $a = a'$ e $b = b'$. Altrimenti il prodotto scalare è $0$.
:::

::: solution exr:sdf-single-pole
1. Sia $f$ una funzione di questo tipo. Allora $f \omega$ ha esattamente un polo, uno semplice in $p$, e $\operatorname{Res}_p (f \omega) \neq 0$. Questo contraddice il @thm:sdf-residue-theorem.
2. In un punto affine $dx/y$ ha ordine $0$, dalla dimostrazione della @prop:sdf-hyperelliptic-differentials. In un punto sopra $\infty$ prendi $x^{g - 1} \, dx/y = -du/v$, che ha ordine $0$ lì.
3. Per il @cor:brc-simple-pole una funzione di questo tipo è un'applicazione biolomorfa $X \to \mathbb{P}^1$. Allora $X$ ha genere $0$: contraddizione.
:::

::: solution exr:sdf-upper-bound
1. $\bar{\omega}$ è chiusa, quindi $d(F \bar{\omega}) = dF \wedge \bar{\omega} = \omega \wedge \bar{\omega} + \bar{\eta} \wedge \bar{\omega}$. L'ultimo termine è $0$, poiché tutti e due i fattori hanno tipo $(0, 1)$. Per il teorema di Stokes su $X$, che non ha bordo, $i \int_X \omega \wedge \bar{\omega} = 0$, quindi $\omega = 0$. L'equazione coniugata è $\eta + \bar{\omega} = d\bar{F}$ e lo stesso ragionamento dà $\eta = 0$.
2. Le forme in $\Omega(X)$ e $\overline{\Omega(X)}$ sono chiuse e la somma è diretta per la @prop:sdf-orthogonal. L'applicazione è lineare. Se tutti i periodi di $\omega + \bar{\eta}$ sono $0$, è $dF$ per il @thm:sdf-period-map, ed è $0$ per la parte 1. Lo spazio $\operatorname{Hom}(\mathbb{Z}^{2g}, \mathbb{C})$ ha dimensione $2g$. La coniugazione manda una base di $\Omega(X)$ in una base di $\overline{\Omega(X)}$, quindi $2 \dim \Omega(X) \leq 2g$.
:::

::: solution exr:sdf-three-kinds
1. Siano $\gamma_1$ e $\gamma_2$ cammini da $p_0$ a $p$ in $X \setminus P$. I due integrali differiscono per l'integrale lungo il cammino chiuso $\gamma_1 \gamma_2^{-1}$, un periodo della forma chiusa $\omega$ su $X \setminus P$. Una piccola circonferenza attorno a $q$ dà $2 \pi i \operatorname{Res}_q \omega$ per la @prop:sdf-residue-chart.
2. $dx/y$ è di primo tipo (@exr:sdf-cubic). $x \, dx/y$ è olomorfa sulla parte affine. In $\infty$ è $-u^{-1} \, du/v$ con $\operatorname{ord} u = 2$, quindi ha un polo doppio. È l'unico polo, quindi il suo residuo è $0$ e il differenziale è di secondo tipo. $dx/((x - 2) y)$ ha poli semplici in $(2, \sqrt{6})$ e $(2, -\sqrt{6})$ con residui $1/\sqrt{6}$ e $-1/\sqrt{6}$. In $\infty$ il fattore $1/(x - 2)$ ha uno zero doppio, quindi non c'è nessun polo. Questo è un differenziale di terzo tipo.
3. In una carta centrata nel polo, $\omega = \sum_{n \geq -m} c_n z^n \, dz$ con $c_{-1} = 0$. Allora $\sum_{n \neq -1} c_n z^{n + 1}/(n + 1)$ è una primitiva meromorfa sul disco. Ogni ramo di $\int \omega$ nel disco privato del centro differisce da essa per una costante.
4. Riemann prescrive i punti e la forma degli infiniti, con termini logaritmici i cui coefficienti hanno somma $0$, e le parti reali dei $2g$ periodi. Conclude che l'integrale esiste ed è determinato a meno di una costante. Quindi la somma dei residui è l'unica condizione su un integrale. Una funzione è un integrale di secondo tipo se tutti i suoi periodi sono $0$. È una richiesta più forte, e l'@eq:sdf-pole-constraint dice che cosa significa per i poli. Il Capitolo 4 dimostra l'esistenza che Riemann dedusse dal principio di Dirichlet.
:::

::: solution exr:sdf-fermat-periods
1. Su $\gamma$, $y = (1 - x^d)^{1/d}$. Con $t = x^d$, $x^{r - 1} \, dx = \frac{1}{d} t^{r/d - 1} \, dt$ e $y^{s - d} = (1 - t)^{s/d - 1}$. Quindi l'integrale è $\frac{1}{d} \int_0^1 t^{r/d - 1} (1 - t)^{s/d - 1} \, dt$.
2. $\gamma$ va da $(0, 1)$ a $(1, 0)$, $A \gamma$ da $(0, 1)$ a $(\zeta, 0)$, $B \gamma$ da $(0, \zeta)$ a $(1, 0)$ e $A B \gamma$ da $(0, \zeta)$ a $(\zeta, 0)$. In $\partial \kappa$ il punto $(0, 1)$ ha coefficiente $-1 + 1$, $(1, 0)$ ha $1 - 1$, $(\zeta, 0)$ ha $-1 + 1$ e $(0, \zeta)$ ha $1 - 1$.
3. $A^* \omega_{r,s} = \zeta^r \omega_{r,s}$ e $B^* \omega_{r,s} = \zeta^{s - d} \omega_{r,s} = \zeta^s \omega_{r,s}$. Quindi l'integrale lungo $\kappa$ è $1 - \zeta^r - \zeta^s + \zeta^{r + s} = (1 - \zeta^r)(1 - \zeta^s)$ volte l'integrale lungo $\gamma$. Lungo $A^j B^k \kappa$ c'è inoltre il fattore $\zeta^{jr + ks}$.
4. Per $d = 3$ il differenziale è $\omega_{1,1} = dx/y^2$. I fattori $\zeta^{j + k}$ sono $1, \zeta, \zeta^2$, che generano il gruppo $\mathbb{Z}[\zeta] = \mathbb{Z} + \mathbb{Z} \zeta$. Poiché $(1 - \zeta)^2 = - 3 \zeta$, il reticolo è $\frac{1}{3} (1 - \zeta)^2 B(\frac{1}{3}, \frac{1}{3}) \cdot \mathbb{Z}[\zeta] = B(\frac{1}{3}, \frac{1}{3}) \cdot \mathbb{Z}[\zeta]$.
:::

::: solution exr:sdf-compute
1. $I = 2.62205755429212$. Gli errori di $\pi/a_n$ sono circa $-1.9 \cdot 10^{-2}$, $-3.7 \cdot 10^{-5}$ e $-1.3 \cdot 10^{-10}$ per $n = 1, 2, 3$, e per $n = 4$ il valore è esatto in doppia precisione. Quindi quattro passi bastano, e tre sbagliano la decima cifra decimale di un'unità.
2. Con $x = 1/\cos^2 s$, $dx = 2 x \tan s \, ds$ e $x^3 - x = x (x - 1)(x + 1) = x \tan^2 s \, (x + 1)$. Quindi $dx/\sqrt{x^3 - x} = 2 \sqrt{x/(x + 1)} \, ds = 2 \, ds/\sqrt{1 + \cos^2 s}$. La regola dei trapezi ha errore $7.8 \cdot 10^{-7}$ con $4$ passi e $4.2 \cdot 10^{-13}$ con $8$ passi, e con $16$ passi restano solo errori di arrotondamento. La funzione integranda è pari e ha periodo $\pi$. Quindi la regola su $[0, \pi/2]$ è la metà della regola su un periodo completo con il doppio dei passi. È olomorfa in una striscia attorno all'asse reale, e per queste funzioni periodiche l'errore decresce geometricamente col numero di passi.
3. Il programma restituisce $\pm 5.24411510858424$, che è $\pm 2I$, e $y$ torna al suo primo valore. Restringendo il laccio al segmento $[-1, 0]$ ottieni $2 \int_{-1}^0 dx/\sqrt{x^3 - x}$, e l'applicazione $x \mapsto -1/x$ la trasforma in $2I$.
:::

::: solution exr:sdf-lean
Il lemma richiede che $0$ appartenga alla palla aperta di raggio $1$. L'integrale di $(z - 0)^{-1}$ diventa quello di $z^{-1}$ mediante `simp`.

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral

open Complex

example : (∮ z in C(0, 1), z⁻¹) = 2 * Real.pi * I := by
  have h : (0 : ℂ) ∈ Metric.ball (0 : ℂ) 1 := by simp
  simpa using circleIntegral.integral_sub_inv_of_mem_ball h
```
:::
