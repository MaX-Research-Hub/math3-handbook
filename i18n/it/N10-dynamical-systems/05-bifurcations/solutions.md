---
title: Soluzioni
source: content/N10-dynamical-systems/05-bifurcations/solutions.md
source_hash: "4c1bab67"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bif-families
1. Il suo moltiplicatore in $0$ è $\frac12$ per ogni $\mu$, quindi il punto fisso è iperbolico per $\mu = 0$ e per la @prop:bif-hyperbolic il ritratto vicino a $0$ non cambia per $\mu$ vicino a $0$.
2. Per $\mu = 0.1$ gli equilibri sono $0$ e $0.1$, con gli autovalori $f_x = \mu - 2x$ uguali a $0.1$ e $-0.1$. L'applicazione al tempo uno ha moltiplicatori $e^{0.1} = 1.105$ in $0$ ed $e^{-0.1} = 0.905$ in $0.1$.
3. No. Con $f(x, \mu) = \mu\sin x$ vale $f(0, \mu) = 0$, $f_x(0, 1) = \cos 0 = 1$ e $f_{x\mu}(0, 1) = 1$, ma $f_{xx}(0, 1) = -\sin 0 = 0$, quindi l'ultima condizione dell'@eq:bif-transcritical-test non è soddisfatta. I punti fissi vicino a $0$ sono $0$ e le soluzioni di $\sin x / x = 1/\mu$, due punti simmetrici per $\mu > 1$: un forcone.
:::

::: answer chk:bif-saddle-node
1. $f(0, 0) = 0$, $f_x = 1 - 2x$ vale $1$ in $0$, $f_{xx} = -2 \ne 0$ e $f_\mu = 1 \ne 0$. I punti fissi soddisfano $\mu - x^2 = 0$, quindi $\rho(x) = x^2$, e $\rho''(0) = 2 = -f_{xx}/f_\mu$.
2. I punti fissi soddisfano $\mu = xe^{-x}$; per $\mu = 0.2$ sono $0.2592$ e $2.5426$. Il moltiplicatore $\mu e^x$ vale $x$ in un punto fisso, quindi $0.2592$ attira con moltiplicatore $0.2592$, mentre $2.5426$ respinge.
3. Qui $f_\mu(x, \mu) = x(1 - x)$, quindi $f_\mu(0, 1) = 0$: il punto $0$ è fisso per ogni $\mu$. L'ultima condizione dell'@eq:bif-fold-test non è soddisfatta e la biforcazione è transcritica (@ex:bif-logistic-transcritical).
:::

::: answer chk:bif-normal-forms
1. I monomi $y^\alpha e_i$ con $\lambda_i = \lambda^\alpha$. In grado $2$, $\lambda^\alpha$ vale $\frac14$, $\frac18$ o $\frac1{16}$ per $\alpha = (2, 0)$, $(1, 1)$, $(0, 2)$. Si presenta solo $\frac14 = \lambda_2$, quindi $y_1^2 e_2$ è risonante. In grado $3$ i valori sono $\frac18, \frac1{16}, \frac1{32}, \frac1{64}$ e nessuno è risonante.
2. Qui $a = 1$, $b = 0$, quindi $c = a/2 = \frac12$ e la nuova applicazione è $-y + y^3 + O(y^4)$ per l'@eq:bif-flip-normal, con coefficiente cubico $a^2 + b = 1$.
3. $z^p \bar z^q$ è risonante quando $p = q + 1$. Quindi $z^2 \bar z$ è risonante, mentre $z^3$ non lo è.
:::

::: answer chk:bif-hopf
1. $f = -x^3$, $g = -y^3$, quindi $f_{xxx} = g_{yyy} = -6$ e tutte le derivate seconde si annullano. Allora $a = -12/16 = -\frac34$.
2. Il raggio è $\sqrt{\alpha'(0)\mu/|a|} = \sqrt\mu$, che è proprio il raggio esatto.
3. $r^2 = \frac12 (1 \pm \sqrt{0.6})$, quindi $r = 0.3357$ e $r = 0.9420$. Tra questi due valori $r' = r(\mu + r^2 - r^4) > 0$, poiché $\mu + r^2 - r^4 = -0.1 + 0.25 - 0.0625 = 0.0875$ per $r = 0.5$. Quindi la soluzione si allontana fino all'orbita attrattiva di raggio $0.9420$.
:::

::: answer chk:bif-flip
1. $\lambda(\mu) = -(1 + \mu)$, $\lambda'(0) = -1$, $f_{xx} = 2$, $f_{xxx} = 0$, quindi $c = 1 > 0$. Il ciclo esiste quando $\lambda'(0)\mu/c = -\mu < 0$, cioè per $\mu > 0$, ed è attrattivo.
2. Se $f$ è crescente, $f'(p) \ge 0$, quindi il moltiplicatore non può essere $-1$. Inoltre $f$ non può avere punti di periodo minimo $2$: se $x < f(x)$ allora $f(x) \le f^2(x)$, quindi $f^2(x) \ne x$, e il caso $x > f(x)$ è analogo.
3. $4 + 2\mu - \mu^2 = 4 + 6.4 - 10.24 = 0.16$, contro $1 - 4 \cdot 0.2 = 0.2$. La differenza è il termine $-\nu^2 = -0.04$ del moltiplicatore esatto.
:::

::: answer chk:bif-neimark-sacker
1. L'applicazione ruota di $2\pi/5$ e moltiplica il raggio per $1 + \mu$. Per $\mu < 0$ tutte le orbite tendono a $0$, per $\mu > 0$ vanno all'infinito e per $\mu = 0$ ogni circonferenza centrata in $0$ è invariante. Per $\mu \ne 0$ non esistono curve invarianti: il coefficiente cubico è $d = 0$ e il @thm:bif-neimark-sacker non vale.
2. $\lambda_0 = i$ soddisfa $\lambda_0^4 = 1$, quindi la condizione dell'@eq:bif-strong-resonance non è verificata per $k = 4$.
3. Il discriminante $1 - 4(\mu - 1)$ è negativo per $\mu > \frac54$. Per $\mu = 2.1$ il modulo è $\sqrt{\mu - 1} = \sqrt{1.1} = 1.0488$.
:::

::: answer chk:bif-global
1. $2\pi/\sqrt{3} = 3.628$.
2. L'analisi di Hopf è locale: descrive il campo in un piccolo intorno di $(1, 0)$ e le orbite di raggio circa $2\sqrt{\mu + 1}$. In $\mu_c$ l'orbita periodica è grande e incontra il punto di sella in $(0, 0)$, lontano da quell'intorno, e i due equilibri lì sono ancora iperbolici.
3. Il sella-nodo su una circonferenza invariante, dove il periodo cresce come $|\mu - \mu_c|^{-1/2}$; vicino a un'orbita omoclinica cresce solo come $-\ln|\mu - \mu_c|$.
:::

## Esercizi

::: solution exr:bif-fold-flow
1. Gli equilibri soddisfano $\cosh x = \mu$. Per $\mu < 1$ non ce ne sono, per $\mu = 1$ esiste solo $x = 0$ e per $\mu > 1$ ce ne sono due, $x = \pm \operatorname{arccosh} \mu$. La derivata $-\sinh x$ è negativa in quello positivo, che è attrattivo, e positiva in quello negativo, che è repulsivo.
2. Con $f = \mu - \cosh x$: $f(0, 1) = 0$, $f_x(0, 1) = -\sinh 0 = 0$, $f_{xx}(0, 1) = -1 \ne 0$ e $f_\mu = 1 \ne 0$.
3. La curva $\mu = \cosh x$ nel piano $(\mu, x)$ si apre verso destra a partire dal suo vertice $(1, 0)$; la metà superiore è attrattiva e la metà inferiore è repulsiva.
:::

::: solution exr:bif-transcritical-flow
1. Gli equilibri sono $0$, $\mu$ e $-1$; vicino a $0$ solo $0$ e $\mu$. L'autovalore in $0$ è $f_x(0, \mu) = \mu$ e in $\mu$ è $-\mu(1 + \mu)$.
2. $f = \mu x + (\mu - 1)x^2 - x^3$, quindi $f_x(0, 0) = 0$, $f_{x\mu}(0, 0) = 1$ e $f_{xx}(0, 0) = -2$. La @prop:bif-transcritical dà $q'(0) = -2 \cdot 1/(-2) = 1$ e infatti $q(\mu) = \mu$. Gli autovalori $\pm f_{x\mu}\mu = \pm\mu$ coincidono con $\mu$ e $-\mu(1 + \mu)$ al primo ordine.
3. Per $\mu < 0$ l'equilibrio $0$ attira e $\mu$ respinge; per $\mu > 0$ vale il contrario.
:::

::: solution exr:bif-logistic-multiplier
1. $f_\mu'(x) = \mu(1 - 2x)$, quindi il moltiplicatore è $\mu$ in $0$ e $\mu(1 - 2p_\mu) = 2 - \mu$ in $p_\mu$.
2. $0$ attira per $0 < \mu < 1$. $p_\mu$ attira quando $|2 - \mu| < 1$, cioè $1 < \mu < 3$.
3. Per $\mu = 1$ i due moltiplicatori valgono $1$ e i due punti fissi coincidono: una biforcazione transcritica (@ex:bif-logistic-transcritical). Per $\mu = 3$ il moltiplicatore $2 - \mu$ vale $-1$: il flip della @prop:bif-logistic-flip.
:::

::: solution exr:bif-brusselator
1. $y' = 0$ dà $x^2 y = Bx$, e quindi $x' = A - x = 0$, quindi $x = A$ e $y = B/A$. La matrice jacobiana dell'@ex:bif-brusselator ha traccia $B - 1 - A^2$ e determinante $-(B - 1)A^2 + A^2 B = A^2$.
2. Gli autovalori sono $\frac12 \operatorname{tr} J \pm \frac12 \sqrt{(\operatorname{tr} J)^2 - 4A^2}$. Vicino a $B_c = 1 + A^2$ la traccia è piccola e sono complessi, con $\alpha(B) = \frac12 (B - B_c)$, quindi $\alpha'(B_c) = \frac12$, e $\omega(B_c) = \sqrt{\det J} = A$.
3. Per $A = 1$, $a = -\frac38$, e $r \approx \sqrt{\alpha'(B - B_c)/|a|} = \sqrt{0.5 \cdot 0.03 \cdot 8/3} = 0.2$.
:::

::: solution exr:bif-normal-form-cubic
1. L'inversa di $h(y) = y + cy^2$ è $h^{-1}(z) = z - cz^2 + 2c^2 z^3 + O(z^4)$. Intanto $f(h(y)) = y + (a + c)y^2 + (2ac + b)y^3 + O(y^4)$. Applica $h^{-1}$, con $z^2 = y^2 + 2(a + c)y^3 + O(y^4)$,
$$ g(y) = y + (a + c)y^2 + (2ac + b)y^3 - cy^2 - 2c(a + c)y^3 + 2c^2 y^3 + O(y^4) = y + ay^2 + by^3 + O(y^4) . $$
Questo coincide con il conteggio delle risonanze: con $\lambda = 1$ ogni monomio è risonante, e $L_A h_m = h_m - h_m = 0$.
2. $x + \mu + x^2 + x^3 = x$ dà $\mu = -x^2 - x^3 = -x^2(1 + x)$.
3. $y^2 = x^2(1 + x)$, quindi $\mu = -y^2$, e i punti fissi di $y \mapsto y + \mu + y^2$ soddisfano la stessa equazione. Inoltre $dy/dx = \sqrt{1 + x} + x/(2\sqrt{1 + x}) = (2 + 3x)/(2\sqrt{1 + x})$, che è positivo per $x > -\frac23$. Quindi $y$ è una coordinata vicino a $0$ che trasforma la curva dei punti fissi nella parabola della forma normale.
:::

::: solution exr:bif-lyapunov-system
1. Qui $\omega = 1$, $f = x^2$ e $g = x^2$. Le uniche derivate diverse da $0$ sono $f_{xx} = g_{xx} = 2$, quindi $a = \frac{1}{16}(-f_{xx} g_{xx}) = -\frac14$. Per l'@eq:bif-hopf-displacement lo spostamento è circa $2\pi a r_0^3/\omega = -\frac{\pi}{2} \cdot 10^{-6} = -1.571 \cdot 10^{-6}$. Il valore calcolato $-1.56 \cdot 10^{-6}$ differisce per i termini dell'ordine di $r_0^4$.
2. La rotazione $u' = y$, $y' = -u$ è in senso orario. Con $v = -y$ il sistema diventa $u' = -v$, $v' = u + u^2 + uv$. Quindi $f = 0$, $g = u^2 + uv$, con $g_{uu} = 2$, $g_{uv} = 1$, $g_{vv} = 0$ e nessuna derivata terza. Allora $a = \frac{1}{16}\big( -g_{uv}(g_{uu} + g_{vv}) \big) = -\frac{2}{16} = -\frac18$.
:::

::: solution exr:bif-flip-cubic
1. $\lambda(\mu) = -(1 + \mu)$, quindi $\lambda'(0) = -1$. $f_{xx}(0, 0) = 0$ e $f_{xxx} = 6$, quindi $c = 1$. Il ciclo esiste per $\lambda'(0)\mu/c = -\mu < 0$, cioè $\mu > 0$, ed è attrattivo poiché $c > 0$.
2. Un ciclo $\{ x, -x \}$ con $x \ne 0$ richiede $f(x) = -x$, poiché $f$ è dispari: $-(1 + \mu)x + x^3 = -x$ dà $x^2 = \mu$. Quindi il ciclo è $\{ \sqrt\mu, -\sqrt\mu \}$. Per il @thm:bif-flip è l'unico vicino a $0$.
3. $f'(x) = -(1 + \mu) + 3x^2 = 2\mu - 1$ in $x = \pm\sqrt\mu$, quindi il moltiplicatore è $(2\mu - 1)^2 = 1 - 4\mu + 4\mu^2$. L'@eq:bif-flip-multiplier prevede $1 + 4\lambda'(0)\mu = 1 - 4\mu$ al primo ordine. Il ciclo è attrattivo quando $|2\mu - 1| < 1$, cioè $0 < \mu < 1$.
:::

::: solution exr:bif-snic-integral
1. $\sin^3\theta$ assume ogni valore in $[-1, 1]$, quindi gli equilibri esistono esattamente per $|\mu| \le 1$. Il massimo $1$ è raggiunto solo in $\theta = \pi/2$. Quindi quando $\mu$ cresce verso $1$ le due soluzioni di $\sin^3\theta = \mu$ vicine a $\pi/2$ si incontrano lì.
2. Con $\theta = \pi/2 + u$ vale $\sin\theta = \cos u = 1 - u^2/2 + O(u^4)$, quindi $\sin^3\theta = 1 - \frac32 u^2 + O(u^4)$.
3. $\theta' = (\mu - 1) + \frac32 u^2 + O(u^4)$. Il collo di bottiglia richiede un tempo $\int_{\mathbb{R}} du/((\mu - 1) + \frac32 u^2) = \pi/\sqrt{\frac32(\mu - 1)}$ al primo ordine, mentre il resto della circonferenza richiede un tempo limitato. Quindi $C = \pi\sqrt{2/3} = 2.565$.
:::

::: solution exr:bif-henon-flip
1. La matrice jacobiana è $\left(\begin{smallmatrix} -2ax & 1 \\ b & 0 \end{smallmatrix}\right)$, con traccia $-2ax$ e determinante $-b$. Quindi il polinomio caratteristico è $\lambda^2 + 2ax\lambda - b$.
2. $\lambda = -1$ dà $1 - 2ax - b = 0$, quindi $x = (1 - b)/(2a)$. Un punto fisso soddisfa $ax^2 + (1 - b)x - 1 = 0$. Con questa $x$ diventa $(1 - b)^2/(4a) + (1 - b)^2/(2a) = 1$, quindi $a = \frac34 (1 - b)^2$.
3. Per $b = 0.3$: $a_1 = 0.75 \cdot 0.49 = 0.3675$, $x = 0.7/0.735 = 0.9524$, $y = bx = 0.2857$. Il prodotto dei moltiplicatori è $-b$, quindi il secondo moltiplicatore è $0.3$. I test dell'@alg:bif-continuation trovano questo flip.
:::

::: solution exr:bif-delayed-logistic
1. In $(0, 0)$ la matrice jacobiana è $\left(\begin{smallmatrix} 0 & 1 \\ 0 & \mu \end{smallmatrix}\right)$, con moltiplicatori $0$ e $\mu$. Il punto attira per $0 < \mu < 1$.
2. Le radici di $\lambda^2 - \lambda + (\mu - 1)$ sono $\frac12 (1 \pm \sqrt{5 - 4\mu})$, reali per $\mu \le \frac54$. Per $1 < \mu \le \frac54$, $0 \le \sqrt{5 - 4\mu} < 1$, quindi le due radici stanno in $(0, 1)$.
3. Per $\mu = 2$, $\lambda = \frac12 (1 \pm i\sqrt3) = e^{\pm i\pi/3}$, con argomento $\pi/3$. Per $\mu = 2.1$ il modulo è $\sqrt{1.1} = 1.0488$.
:::

::: solution exr:bif-subcritical-radii
1. $\mu + r^2 - r^4 = 0$ dà $r^2 = \frac12 (1 \pm \sqrt{1 + 4\mu})$. Per $-\frac14 < \mu < 0$ entrambi i valori sono positivi e ci sono due orbite periodiche. Per $\mu > 0$ solo il segno $+$ dà $r^2 > 0$, quindi ce n'è una sola.
2. La derivata è $\mu + 3r^2 - 5r^4$. Su un'orbita periodica $\mu = r^4 - r^2$, quindi vale $2r^2 - 4r^4 = 2r^2(1 - 2r^2)$. È negativa, e l'orbita è attrattiva, quando $r^2 > \frac12$, il segno $+$. È positiva, e l'orbita è repulsiva, per il segno $-$.
3. Per $\mu = -\frac14$ i due raggi coincidono in $r^2 = \frac12$, e lì $2r^2(1 - 2r^2) = 0$.
:::

::: solution exr:bif-ns-model
1. Con $z = re^{i\varphi}$, $f_\mu(z) = r(1 + \mu - r^2) e^{i(\varphi + \theta_0)}$. Quindi $r \mapsto g(r) = r(1 + \mu - r^2)$, $\varphi \mapsto \varphi + \theta_0$, purché $r^2 < 1 + \mu$.
2. $g(\sqrt\mu) = \sqrt\mu$, quindi la circonferenza è invariante. Sia $0 < \mu \le \frac12$. La funzione $g$ cresce su $(0, r_m]$ con $r_m = \sqrt{(1 + \mu)/3} \ge \sqrt\mu$, e $g(r) > r$ per $r < \sqrt\mu$, $g(r) < r$ per $r > \sqrt\mu$. Quindi su $(0, r_m]$ l'orbita di $r$ è monotona e tende a $\sqrt\mu$. Per $r_m < r < 1$, $0 < g(r) \le g(r_m) = \frac23 (1 + \mu) r_m \le r_m$, quindi un passo porta in $(0, r_m]$. Per $-1 < \mu \le 0$ e $0 < r < \sqrt{1 + \mu}$, $0 < g(r) < r$, quindi $r$ decresce verso un punto fisso di $g$ in $[0, r)$, che può essere solo $0$.
3. Sulla circonferenza l'applicazione è la rotazione di angolo $\theta_0$, con numero di rotazione $\theta_0/2\pi$ modulo $1$. Ha orbite periodiche se e solo se $\theta_0/2\pi$ è razionale, e in tal caso ogni punto della circonferenza è periodico.
:::

::: solution exr:bif-pitchfork-theorem
1. $h(x, \mu) = \int_0^1 f_x(sx, \mu) \, ds$ è di classe $C^4$ ed è pari poiché $f_x$ è pari in $x$. Allora $h(0, \mu) = f_x(0, \mu)$, quindi $h(0, 0) = 0$ e $h_\mu(0, 0) = f_{x\mu}(0, 0)$. Inoltre $h_{xx}(0, 0) = \int_0^1 s^2 f_{xxx}(0, 0) \, ds = \frac13 f_{xxx}(0, 0)$.
2. Gli equilibri diversi da $0$ sono gli zeri di $h$ con $x \ne 0$. Poiché $h_\mu(0, 0) \ne 0$, il @thm:bder-implicit-function li dà vicino a $(0, 0)$ come una curva $\mu = m(x)$ di classe $C^4$. Per l'unicità $m$ è pari, quindi $m'(0) = m'''(0) = 0$. Deriva due volte in $0$ l'identità $h(x, m(x)) = 0$: risulta $h_{xx} + h_\mu m''(0) = 0$, da cui $m''(0) = -f_{xxx}/(3f_{x\mu})$, che dà la $m$ enunciata.
3. Sia $k = -f_{xxx}/(6f_{x\mu})$. Allora $m$ è monotona su ogni lato di $0$, con valori del segno di $k$. Quindi per $\mu$ piccolo di quel segno esistono esattamente due soluzioni $\pm x(\mu)$, con $x^2 = (\mu/k)(1 + o(1))$, e nessuna dall'altra parte. In un punto di questo tipo $h = 0$, quindi $f_x = h + xh_x = xh_x$. Come nella dimostrazione del @thm:bif-flip, $h_x = -h_\mu m'(x) = -f_{x\mu} \cdot 2kx(1 + o(1)) = \frac13 f_{xxx} x(1 + o(1))$. Quindi $f_x = \frac13 f_{xxx}x^2(1 + o(1))$, che è negativo quando $f_{xxx} < 0$.
4. $f = \mu\sin x - x^3$ è dispari, $f_x(0, \mu) = \mu$, $f_{x\mu}(0, 0) = 1$ e $f_{xxx}(0, 0) = -\mu - 6 = -6$. Quindi per $\mu > 0$ piccolo ci sono due equilibri attrattivi con $x^2 = \mu(1 + o(1))$ oltre a $0$, che respinge. Per $\mu < 0$, $0$ è l'unico equilibrio vicino a $0$ ed è attrattivo. Questo è un forcone supercritico.
:::

::: solution exr:bif-hopf-average
1. $r' = \cos\theta \, x' + \sin\theta \, y'$. I termini lineari danno $-\omega r\cos\theta\sin\theta + \omega r\sin\theta\cos\theta = 0$, e i termini cubici danno $r^3\Phi(\theta)$ per omogeneità. Analogamente $r\theta' = \cos\theta \, y' - \sin\theta \, x' = \omega r + r^3(\cos\theta \, g - \sin\theta \, f)$, quindi $\theta' = \omega + r^2\Psi(\theta)$.
2. $dr/d\theta = r^3\Phi/(\omega + r^2\Psi) = r^3\Phi/\omega + O(r^5)$. Quindi $r(\theta) = r_0 + O(r_0^3)$, poi $r^3 = r_0^3 + O(r_0^5)$, e l'integrale su $[0, 2\pi]$ dà la formula.
3. Scrivi $c = \cos\theta$, $s = \sin\theta$. I termini di $\Phi$ con una potenza dispari di $c$ o di $s$ hanno media $0$. Quello che resta è $f_{30}c^4 + f_{12}c^2 s^2 + g_{21}c^2 s^2 + g_{03}s^4$. Le medie sono $\langle c^4 \rangle = \langle s^4 \rangle = \frac38$ e $\langle c^2 s^2 \rangle = \frac18$. Quindi la media di $\Phi$ è $\frac18 (3f_{30} + f_{12} + g_{21} + 3g_{03})$. Poiché $f_{xxx} = 6f_{30}$, $f_{xyy} = 2f_{12}$, $g_{xxy} = 2g_{21}$ e $g_{yyy} = 6g_{03}$, questa è $\frac1{16}(f_{xxx} + f_{xyy} + g_{xxy} + g_{yyy})$, e la seconda parentesi dell'@eq:bif-lyapunov-coefficient si annulla. Per la parte 2, $P(r_0) - r_0 = (2\pi/\omega) a r_0^3 + O(r_0^5)$ con $a$ questa media, come nell'@eq:bif-hopf-displacement.
:::

::: solution exr:bif-transcritical-maps
1. Applica la @prop:bif-transcritical a $F(x, \mu) = f(x, \mu) - x$, che soddisfa $F(0, \mu) = 0$, $F_x(0, 0) = 0$, $F_{x\mu} = f_{x\mu}$ e $F_{xx} = f_{xx}$. Intorno a $0$ i punti fissi sono $0$ e una curva $q(\mu)$ di classe $C^1$ con $q(0) = 0$ e $q'(0) = -2f_{x\mu}/f_{xx}$. I moltiplicatori sono $1 + F_x$, cioè $1 + f_{x\mu}(0, 0)\mu + o(\mu)$ in $0$ e $1 - f_{x\mu}(0, 0)\mu + o(\mu)$ in $q(\mu)$. Quindi i due punti fissi si scambiano la stabilità in $\mu = 0$.
2. L'equazione $xe^{\mu - x} = x$ con $x \ne 0$ dà $x = \mu$. Allora $f_x = e^{\mu - x}(1 - x)$ vale $e^\mu$ in $0$ e $1 - \mu$ in $\mu$. Inoltre $f_{x\mu}(0, 0) = 1$ e $f_{xx}(0, 0) = -2$, quindi $q'(0) = 1$, in accordo con $q(\mu) = \mu$.
3. Per $\mu > 0$ piccolo, $e^\mu > 1$ e $0 < 1 - \mu < 1$. Quindi $0$ respinge e $\mu$ attira.
:::

::: solution exr:bif-homoclinic-period
1. $u = \delta e^{\lambda_+ t}$ raggiunge $1$ per $t = \ln(1/\delta)/\lambda_+$. Allora $v = e^{\lambda_- t} = \delta^{-\lambda_-/\lambda_+} = \delta^{|\lambda_-|/\lambda_+}$.
2. Il periodo è il tempo passato nel quadrato più un tempo limitato all'esterno. Con $\delta = K(\mu_c - \mu)$ il tempo nel quadrato è $\ln(1/\delta)/\lambda_+ = -\ln(\mu_c - \mu)/\lambda_+ - \ln K/\lambda_+$. Vicino alla sella il campo è vicino alla sua parte lineare, e il cambio di coordinate del @thm:hgr-hartman-grobman, oppure una linearizzazione liscia, modifica il tempo di una quantità limitata.
3. Nell'@ex:bif-homoclinic, $1/\lambda_+ = 1.52$ in $\mu_c$, e ogni fattore $10$ in $\mu_c - \mu$ aggiunge $1.52 \ln 10 = 3.50$ al periodo. I periodi calcolati $10.25$, $13.73$, $17.23$ differiscono di $3.48$ e $3.50$.
:::

::: solution exr:bif-hopf-paper
Hopf considera $x' = F(x, \mu)$ su $\mathbb{R}^n$, con $F$ analitica e $F(0, \mu) = 0$. Suppone che $D_x F(0, \mu)$ abbia una coppia $\alpha(\mu) \pm i\omega(\mu)$ con $\alpha(0) = 0$, $\omega(0) \ne 0$ e $\alpha'(0) \ne 0$, e che nessun altro autovalore per $\mu = 0$ sia un multiplo intero di $i\omega(0)$. Dimostra che esiste una famiglia di orbite periodiche $x(t, \varepsilon)$ con $\mu = \mu(\varepsilon)$, di ampiezza circa $\varepsilon$ e periodo vicino a $2\pi/\omega(0)$. La sua stabilità, quando gli altri autovalori hanno parte reale negativa, è determinata dal segno di un coefficiente calcolato a partire dai termini di Taylor di ordine $2$ e $3$, il primo coefficiente di Ljapunov. Hopf non suppone che questo coefficiente sia diverso da $0$. Osserva invece che, quando si annulla, o $\mu(\varepsilon) \equiv 0$, con una famiglia di orbite periodiche nel parametro critico, oppure il primo termine non nullo di $\mu(\varepsilon)$ decide la parte. Nella riduzione, il sistema esteso $x' = F(x, \mu)$, $\mu' = 0$ ha una varietà centrale di dimensione $3$ in $(0, 0)$ per il @thm:stm-center-manifold, che attira le orbite vicine quando gli altri autovalori sono nel semipiano sinistro. Sulla varietà centrale il sistema è una famiglia di campi nel piano che soddisfa le ipotesi del @thm:bif-hopf, e lì stanno le orbite periodiche vicino a $0$. Vedi [@marsden1976], che dà la traduzione, il commento e la riduzione.
:::

::: solution exr:bif-ns-proof
Per la forma normale troncata $r \mapsto (1 + \beta) r + d r^3$, $\varphi \mapsto \varphi + \theta(\beta)$ con $d < 0$ e $\beta > 0$ piccolo, la circonferenza $r_0 = \sqrt{-\beta/d}$ è invariante e lì l'applicazione radiale ha derivata $1 + \beta + 3dr_0^2 = 1 - 2\beta$, quindi la circonferenza è attrattiva. Per l'applicazione completa poni $r = r_0(1 + \rho)$. L'applicazione diventa $\rho \mapsto (1 - 2\beta)\rho + O(\beta\rho^2) + O(\sqrt\beta \, \beta)$, $\varphi \mapsto \varphi + \theta + O(\beta)$, dove i termini di errore vengono dal resto $O(r^4)$ e dipendono da $\varphi$. Nello spazio delle funzioni lipschitziane $\rho = R(\varphi)$ con $|R| \le C\sqrt\beta$ e costante di Lipschitz al più $1$, la trasformazione del grafico manda il grafico di $R$ nel grafico di una nuova funzione $\mathcal{T}R$. La contrazione radiale $1 - 2\beta$ è più forte della variazione degli angoli, che dilata le differenze di angoli al più di un fattore $1 + O(\beta)$. Quindi $\mathcal{T}$ è una contrazione per $\beta$ piccolo, purché $C$ sia scelto abbastanza grande. Il suo punto fisso è la curva invariante. Kuznetsov esegue queste stime, dopo il cambio di parametro $\beta = \rho(\mu) - 1$, e dimostra che la curva è unica e attrattiva [@kuznetsov2004, Sezioni 4.6 e 4.7].
:::

::: solution exr:bif-continuation
1. I punti fissi soddisfano $\mu - x^2 = x$, quindi $\mu = x^2 + x$. Una piega è un punto in cui il ramo torna indietro in $\mu$: $d\mu/dx = 2x + 1 = 0$ per $x = -\frac12$, $\mu = -\frac14$. Il moltiplicatore è $-2x$, che vale $-1$ per $x = \frac12$, $\mu = \frac34$: un flip.
2. Partendo da $(0, 0)$ con passo $0.02$ verso $\mu$ crescente, il programma segnala un flip a $\mu = 0.75$, $x = 0.5$, con precisione $10^{-8}$. Ogni punto calcolato soddisfa $\mu = x^2 + x$ a meno di $10^{-10}$. Nella direzione opposta segnala una piega a $\mu = -0.25$, $x = -0.5$. Il test `TestQuadraticFamily` verifica questi valori.
3. Per $\mu = 1$ i punti fissi sono $x = \frac12 (-1 \pm \sqrt5)$, cioè $0.618$ e $-1.618$, con moltiplicatori $-1.236$ e $3.236$. Tutti e due respingono. Il ramo raggiunge $x = -1.618$ solo dopo aver superato la piega.
:::

::: solution exr:bif-lean
L'equazione $\mu x(1 - x) = x$ diventa $x(\mu(1 - x) - 1) = 0$. Il secondo fattore si annulla se e solo se $1 - x = 1/\mu$. La dimostrazione che segue si basa su questo. È stata verificata con Lean 4 e Mathlib.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Linarith

theorem logistic_fixed_points (μ x : ℝ) (hμ : μ ≠ 0) :
    μ * x * (1 - x) = x ↔ x = 0 ∨ x = 1 - 1 / μ := by
  constructor
  · intro h
    have h2 : x * (μ * (1 - x) - 1) = 0 := by linear_combination h
    rcases mul_eq_zero.mp h2 with h0 | h1
    · exact Or.inl h0
    · have h3 : μ * (1 - x) = 1 := by linear_combination h1
      have h4 : 1 - x = 1 / μ := eq_one_div_of_mul_eq_one_right h3
      exact Or.inr (by linarith)
  · rintro (h | h)
    · rw [h]; ring
    · rw [h]; field_simp; ring
```

Il lemma `eq_one_div_of_mul_eq_one_right` trasforma $\mu(1 - x) = 1$ in $1 - x = 1/\mu$, e `field_simp` elimina il denominatore nel verso opposto.
:::
