---
title: Soluzioni
source: content/N10-dynamical-systems/03-stable-manifolds/solutions.md
source_hash: "9aa3a2bc"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:stm-stable-sets
1. Da $(2, 4)$: $(1, 1)$, $(\frac12, \frac14)$, $(\frac14, \frac1{16})$, con $y - x^2 = 0$ lungo tutta l'orbita. Da $(2, 3)$: $(1, -1)$, $(\frac12, -\frac{15}4)$, $(\frac14, -\frac{127}{16})$, con $y - x^2 = -1, -2, -4, -8$.
2. Un pozzo $p$ ha un intorno $U$ i cui punti tendono tutti a $p$ (@prop:hgr-sink). Un punto appartiene a $W^s(p)$ se e solo se qualche $f^k(x)$ appartiene a $U$, quindi $W^s(p) = \bigcup_k f^{-k}(U)$, unione di aperti.
3. $f'(x) = \frac12 + \frac32 x^2 > 0$ e $f(x) \to \pm\infty$ per $x \to \pm\infty$, quindi $f$ è un diffeomorfismo. I suoi punti fissi risolvono $x^3 = x$: sono $0$, un pozzo con $f'(0) = \frac12$, e $\pm 1$, sorgenti con $f'(\pm 1) = 2$. Poiché $f(x) - x = \frac12 x(x^2 - 1)$, le orbite in $(0, 1)$ decrescono verso $0$ e le orbite in $(1, \infty)$ crescono verso $\infty$, e in modo simmetrico per $x$ negativo. Quindi $W^s(0) = (-1, 1)$, $W^u(1) = (0, \infty)$ e $W^u(-1) = (-\infty, 0)$.
:::

::: answer chk:stm-graph-transform
1. Il punto $ma + a$, con $ma \in E^s$ e $a \in E^u$, va in $\frac m2 a + 2a$, che è $\frac m4 c + c$ per $c = 2a$. Quindi $\Gamma\sigma(c) = \frac m4 c$ e le iterate sono $\frac{m}{4^k} c$; i grafici convergono a $E^u$.
2. Con la norma del massimo, $\lVert v \rVert = \max(\lVert v_s \rVert, \lVert v_u \rVert)$, e $\lVert v_s \rVert \le \lVert v_u \rVert$ in $C^u$.
3. $\sigma_1(x) = -\frac x8 + \frac78 x^2$ e $\sigma_2(x) = -\frac{x}{32} + \frac{63}{64} x^2$. Per induzione $\sigma_k(x) = -\frac{x}{2 \cdot 4^k} + (1 - 8^{-k}) x^2$, che tende a $x^2$ uniformemente sugli insiemi limitati.
:::

::: answer chk:stm-smoothness
1. $A$ manda il punto $a + Pa$ in $A_u a + A_s P a$, che è $c + A_s P A_u^{-1} c$ con $c = A_u a$. Quindi $A_* P = A_s P A_u^{-1}$ e $(A_*)^j P = A_s^j P A_u^{-j}$, la cui norma è al più $\lambda^{2j} \lVert P \rVert$.
2. Se $\mu < 0$, il punto $f(a)$ è dalla parte opposta di $p$ rispetto ad $a$, e il segmento da $a$ a $f(a)$ passa vicino a $p$ e attraversa $E^s$. L'applicazione $f \circ f$ ha autovalore $\mu^2 > 1$ lungo la stessa direzione e lascia ogni ramo dalla sua parte.
3. La parabola ha pendenza $2x = 0$ in $0$, quindi è tangente all'asse $x$, che è $E^s$ per la derivata $\operatorname{diag}(\frac12, 2)$. La varietà instabile globale è l'asse $y$, per la @prop:stm-parabola.
:::

::: answer chk:stm-perron
1. La parte instabile di $x_{k+1} = A x_k + F(x_k)$ dà $(x_k)_u = A_u^{-1} (x_{k+1})_u - A_u^{-1} F_u(x_k)$. Applica di nuovo questa relazione a $(x_{k+1})_u$:
$$ (x_k)_u = A_u^{-2} (x_{k+2})_u - A_u^{-2} F_u(x_{k+1}) - A_u^{-1} F_u(x_k) . $$
Dopo $m$ passi il primo termine è $A_u^{-m} (x_{k+m})_u$, che tende a $0$ per un'orbita limitata, e la somma diventa l'ultimo termine dell'@eq:stm-sum.
2. Qui $A_s = \frac12$, $A_u = 2$, $F_s = 0$ e $F_u(x, y) = x^2$. Quindi $x_k = \xi / 2^k$ e $y_k = -\sum_{j \ge 0} 2^{-(j+1)} \xi^2 4^{-(k+j)} = -\frac47 \xi^2 4^{-k}$. L'insieme stabile è la parabola $y = -\frac47 x^2$, e le orbite sulla parabola soddisfano $y_k = -\frac47 x_k^2$.
3. Se $(x_{k+m})_u$ è illimitato, $A_u^{-m} (x_{k+m})_u$ può non tendere a $0$, e il passaggio che lo elimina non è valido. Infatti la somma nell'@eq:stm-sum può divergere.
:::

::: answer chk:stm-periodic-orbits
1. $W^s(\Gamma)$ è il piano $z = 0$ privato dell'origine, dove $r \to 1$ e $z$ resta $0$. $W^u(\Gamma)$ è il cilindro $r = 1$, dove $z = z_0 e^{0.1 t} \to 0$ per $t \to -\infty$. Poiché $\theta' = 1$ non dipende da $r$, il punto $(r, \theta, 0)$ ha fase asintotica $(1, \theta, 0)$.
2. No. Per il @thm:dep-liouville il prodotto dei moltiplicatori non banali è $\exp \int_0^T \operatorname{div} F > 0$, quindi hanno lo stesso segno. Le due varietà sono annuli quando i moltiplicatori sono positivi e nastri di Möbius quando sono negativi.
3. L'applicazione di Poincaré è lineare, quindi l'intersezione è $(-e^{-0.4\pi} \cdot 0.1, \, -e^{0.2\pi} \cdot 0.1) = (-0.02846, -0.18745)$ nelle coordinate $(u, z)$.
:::

::: answer chk:stm-homoclinic
1. Le varietà stabile e instabile di un punto di sella di un flusso nel piano sono orbite. Se si incontrano in un punto, l'orbita per quel punto appartiene a tutte e due, e in quel punto le due curve sono tangenti al campo vettoriale. Le loro rette tangenti coincidono, quindi non generano il piano.
2. Con $u = \tanh t$, $du = \operatorname{sech}^2 t \, dt$, l'integrale è $\int_{-1}^1 u^2 \, du = \frac23$.
3. $\gamma / \delta > \frac{4 \cosh \pi}{3\sqrt2 \, \pi \cdot 2} = 1.7394$.
:::

::: answer chk:stm-center
1. Gli autovalori sono $-1$ e $0$, quindi $E^c$ è l'asse $y$. Poni $x = h(y) = c y^2 + d y^4 + \cdots$ in $h'(y) y^3 = -h(y) + y^2$: il coefficiente di $y^2$ dà $c = 1$ e quello di $y^4$ dà $2c = -d$. Quindi $h(y) = y^2 - 2y^4 + \cdots$ e l'equazione ridotta $y' = y^3$ mostra che l'origine è instabile.
2. Per $x > 0$ le curve $y = C e^{1/x}$ che portano le soluzioni sono illimitate per $x \to 0^+$, a meno che $C = 0$. Per l'invarianza locale all'indietro nel tempo, una varietà centrale su un intervallo piccolo $(0, x_0]$ contiene l'arco di una di queste curve che passa per ciascuno dei suoi punti. È inoltre il grafico di una funzione che tende a $0$ in $0$. Quindi $C = 0$.
3. Sì. $E^u = 0$ e l'equazione ridotta $x' = x^2$ ha $0$ instabile, poiché le soluzioni con $x > 0$ si allontanano. Quindi l'origine è instabile.
:::

## Esercizi

::: solution exr:stm-linear-sets
Per $\operatorname{diag}(3, \frac13)$, $W^u(0)$ è l'asse $x$ e $W^s(0)$ l'asse $y$. La seconda matrice ha autovalori $\frac{3 \pm \sqrt5}{2}$, cioè $2.618$ e $0.382$, con autovettori $(1, \frac{\sqrt5 - 1}{2})$ e $(1, -\frac{1 + \sqrt5}{2})$. $W^u(0)$ è la retta per il primo e $W^s(0)$ la retta per il secondo. La terza matrice è un pozzo: $W^s(0) = \mathbb{R}^2$ e $W^u(0) = \{ 0 \}$.
:::

::: solution exr:stm-conjugate-sets
1. Se $f^k(x) \to p$, allora $g^k(h(x)) = h(f^k(x)) \to h(p)$ per la continuità di $h$. Il viceversa usa $h^{-1}$, che coniuga $g$ a $f$. Per gli insiemi instabili usa $h \circ f^{-1} = g^{-1} \circ h$.
2. $h(f(x, y)) = (2x, \, \frac12 y + x^2 - 4c x^2)$ e $A h(x, y) = (2x, \, \frac12 y - \frac c2 x^2)$. Coincidono quando $1 - 4c = -\frac c2$, cioè $c = \frac27$.
3. Per $A$, $W^s(0)$ è l'asse $y$ e $W^u(0)$ è l'asse $x$. Le loro controimmagini secondo $h$ sono $W^s(0) = \{ x = 0 \}$ e $W^u(0) = \{ y = \frac27 x^2 \}$.
:::

::: solution exr:stm-henon-tangents
$DH(p_+)$ ha righe $(-2.8 \cdot 0.6314, 1) = (-1.7678, 1)$ e $(0.3, 0)$, con autovalori $\lambda_u = -1.9237$ e $\lambda_s = 0.1559$. Dalla seconda riga un autovettore per $\lambda$ è $(1, 0.3 / \lambda)$: $(1, -0.1559)$ per $\lambda_u$ e $(1, 1.9237)$ per $\lambda_s$. Poiché $\lambda_u \lambda_s = -0.3$, le due pendenze sono $-\lambda_s$ e $-\lambda_u$. Le rette tangenti in $p_+ = (0.6314, 0.1894)$ sono
$$ W^u : \ y - 0.1894 = -0.1559 \, (x - 0.6314) , \qquad W^s : \ y - 0.1894 = 1.9237 \, (x - 0.6314) , $$
e la retta stabile è quella più ripida.
:::

::: solution exr:stm-flow-sets
Su $y = c x^2$, $y' = 2c x x' = -2c x^2$, mentre il sistema dà $y' = y + x^2 = (c + 1) x^2$. Quindi $c = -\frac13$. Poni $w = y + \frac13 x^2$. Allora $w' = y + x^2 - \frac23 x^2 = w$, quindi $w = w_0 e^t$. Una soluzione tende a $0$ solo se $w_0 = 0$, e su $w = 0$ vale $x = \xi e^{-t} \to 0$ e $y = -\frac13 x^2 \to 0$. Quindi $W^s(0)$ è la parabola $y = -\frac13 x^2$. All'indietro, $x = \xi e^{-t}$ non è limitato, a meno che $\xi = 0$, e sull'asse $y$ vale $y = y_0 e^t \to 0$ per $t \to -\infty$. Quindi $W^u(0)$ è l'asse $y$.
:::

::: solution exr:stm-cone-check
1. $A(v_u, v_s) = (3 v_u, \frac12 v_s)$ e $|\frac12 v_s| \le \frac12 |v_u| = \frac16 |3 v_u|$. Nella norma euclidea, $|Av|^2 \ge 9 v_u^2$ e $|v|^2 = v_u^2 + v_s^2 \le 2 v_u^2$, quindi $|Av| \ge \frac{3}{\sqrt2} |v|$.
2. L'immagine di $(v_u, v_s)$ è $(3v_u + 0.1 v_s, \, 0.1 v_u + 0.5 v_s).$ Con $t = v_s / v_u \in [-1, 1]$ il rapporto tra le due componenti è $|0.1 + 0.5t| / |3 + 0.1t|$, che è massimo in $t = 1$. Quindi $\gamma' = \frac{0.6}{3.1} = \frac{6}{31} = 0.1935$.
:::

::: solution exr:stm-invariance-maps
1. Il grafico è invariante quando $f(x, \sigma(x)) = (2x, \frac12 \sigma(x) + x^3)$ sta sul grafico, cioè quando $\sigma(2x) = \frac12 \sigma(x) + x^3$. Per $\sigma = c x^3$ questo dà $8c = \frac c2 + 1$, quindi $c = \frac{2}{15}$. Con $w = y - \frac{2}{15} x^3$ vale $w \circ f = \frac12 y + x^3 - \frac{16}{15} x^3 = \frac12 w$, quindi $w(f^{-k}(z)) = 2^k w(z)$ e un'orbita all'indietro tende a $0$ solo se $w = 0$. Su $w = 0$ l'orbita all'indietro è $(x / 2^k, \frac{2}{15} x^3 / 8^k) \to 0$. Quindi l'insieme instabile è la curva $y = \frac{2}{15} x^3$.
2. $f(x, 0) = (2x, 0)$, quindi l'asse $x$ è invariante ed è la varietà instabile. Una curva $x = \tau(y)$ è invariante quando $\tau(\frac12 y) = 2\tau(y) + y^2$. Per $\tau = c y^2$ questo dà $\frac c4 = 2c + 1$, quindi $c = -\frac47$, e la varietà stabile è $x = -\frac47 y^2$.
:::

::: solution exr:stm-linear-graph-transform
1. $A(x, sx) = (2x, \, x + \frac s2 x)$, che sta sulla retta di pendenza $\frac{1 + s/2}{2} = \frac12 + \frac s4$.
2. L'applicazione $s \mapsto \frac12 + \frac s4$ è una contrazione con punto fisso $\frac23$, quindi $s_k = \frac23 (1 - 4^{-k})$ partendo da $s_0 = 0$, e $s_k - \frac23 = -\frac23 \cdot 4^{-k}$. La retta $y = \frac23 x$ è generata da $(3, 2)$, l'autovettore di $A$ relativo all'autovalore $2$: $A(3, 2) = (6, 4)$. Il tasso $\frac14$ è il rapporto $\frac{1/2}{2}$ tra l'autovalore stabile e quello instabile.
:::

::: solution exr:stm-perron-flow
Qui $B = \operatorname{diag}(-1, 1)$, $G_s = 0$ e $G_u(x, y) = x^2$. L'equazione è
$$ x(t) = e^{-t} \xi , \qquad y(t) = -\int_t^\infty e^{t - \tau} x(\tau)^2 \, d\tau . $$
Con $x(\tau) = \xi e^{-\tau}$ l'integrale vale $\xi^2 e^t \int_t^\infty e^{-3\tau} \, d\tau = \frac13 \xi^2 e^{-2t}$, quindi $y(t) = -\frac13 \xi^2 e^{-2t} = -\frac13 x(t)^2$. Per $t = 0$ le soluzioni limitate partono da $y = -\frac13 x^2$, come nell'@exr:stm-flow-sets.
:::

::: solution exr:stm-twisted
1. La riflessione $S(\theta)$ è uguale a $R(\theta) S(0)$, e $S(0) R(\phi) = R(-\phi) S(0)$. Quindi $R(-\phi) S(\theta) R(\phi) = R(\theta - \phi) R(-\phi) S(0) = S(\theta - 2\phi)$. Le rotazioni commutano tra loro e $J = R(\frac\pi2)$.
2. Scrivi $w = (u, z)$, $\tilde w = R(-\theta/2) w$ e $M(\theta)$ per la matrice dell'@eq:stm-twisted. Poiché $\theta' = 1$, $\frac{d}{dt} R(\theta/2) = \frac12 J R(\theta/2)$, quindi $w' = \frac12 J w + R(\theta/2) \tilde w'$. Quindi
$$ \tilde w' = R(-\tfrac\theta2) M(\theta) R(\tfrac\theta2) \tilde w - \tfrac12 J \tilde w = \big( -0.05 \, I - 0.15 \, S(0) \big) \tilde w , $$
per la parte 1, e $S(0) = \operatorname{diag}(1, -1)$ dà $\tilde u' = -0.2 \tilde u$ e $\tilde z' = 0.1 \tilde z$.
3. Lo stesso calcolo con $\tilde w = R(-\theta) w$ dà lo stesso sistema diagonale. Dopo un giro completo $R(2\pi) = I$, quindi l'applicazione di Poincaré è $(u, z) \mapsto (e^{-0.4\pi} u, e^{0.2\pi} z)$, con moltiplicatori positivi $0.2846$ e $1.8745$. La varietà stabile è l'insieme dove $\tilde z = 0$, la retta nella direzione $(\cos\theta, \sin\theta)$ nel semipiano all'angolo $\theta$. Compie un giro completo mentre $\theta$ fa un giro, quindi si chiude e forma un annulo, e lo stesso vale per la varietà instabile.
:::

::: solution exr:stm-nonhyperbolic
Per $x_0 < 0$, $x(t) = x_0 / (1 - x_0 t)$ tende a $0$ per $t \to \infty$, e $y(t) = y_0 e^{-t} \to 0$. Per $x_0 > 0$, $x(t)$ va all'infinito in $t = 1/x_0$. Per $x_0 = 0$, la soluzione tende a $0$. Quindi $W^s(0)$ è il semipiano chiuso $x \le 0$. Nessun intorno di $0$ in questo insieme è omeomorfo a un intervallo aperto o a un disco aperto, quindi non è una varietà vicino a $0$. Gli autovalori della derivata in $0$ sono $0$ e $-1$, quindi l'equilibrio non è iperbolico, come richiede il @thm:stm-stable-manifold-flows.
:::

::: solution exr:stm-pendulum-heteroclinic
1. $\frac{d}{dt} 4 \arctan e^t = \frac{4 e^t}{1 + e^{2t}} = 2 \operatorname{sech} t$. Con $\theta / 2 = 2 \arctan e^t - \frac\pi2$, $\cos\frac\theta2 = \sin(2 \arctan e^t) = \frac{2 e^t}{1 + e^{2t}} = \operatorname{sech} t$, quindi $\theta' = 2 \cos\frac\theta2$. La derivata è $\theta'' = -\sin\frac\theta2 \, \theta' = -2 \sin\frac\theta2 \cos\frac\theta2 = -\sin\theta$. Per $t \to -\infty$, $\arctan e^t \to 0$ e $\theta \to -\pi$; per $t \to \infty$, $\arctan e^t \to \frac\pi2$ e $\theta \to \pi$.
2. Per $t = 0$ la soluzione passa per $(\theta, \theta') = (0, 2)$, quindi questo punto appartiene a $W^u((-\pi, 0)) \cap W^s((\pi, 0))$, un punto eteroclinico. Sul cilindro $-\pi$ e $\pi$ sono lo stesso punto, e $(0, 2)$ è omoclinico rispetto a questo punto.
:::

::: solution exr:stm-center-family
1. Sostituisci $h(x) = x^2 + c x^4 + \cdots$ in $h'(x) \big( a x^3 + x h(x) \big) = -h(x) + x^2$. Il primo membro è $2(a + 1) x^4 + O(x^6)$ e il secondo $-c x^4 + O(x^6)$, quindi $c = -2(a + 1)$. L'equazione ridotta è $x' = a x^3 + x h(x) = (a + 1) x^3 - 2(a + 1) x^5 + O(x^7)$.
2. Per il @thm:stm-center-manifold l'origine è asintoticamente stabile per $a < -1$ e instabile per $a > -1$.
3. Per $a = -1$ e $y = x^2$, $x' = -x^3 + x^3 = 0$ e $y' = -x^2 + x^2 = 0$. La parabola è una curva di equilibri e una varietà centrale, e l'equazione ridotta è $x' = 0$, per la quale $0$ è stabile ma non asintoticamente stabile. Per il @thm:stm-center-manifold l'origine è stabile. Non è asintoticamente stabile, poiché gli equilibri $(x_0, x_0^2)$ le stanno vicini quanto vuoi.
:::

::: solution exr:stm-pendulum-melnikov
1. Il campo non perturbato è $f = (y, -\sin\theta)$, la perturbazione è $g = (0, \gamma\cos t - \delta y)$, e $f \wedge g = y \, (\gamma \cos t - \delta y)$. Lungo la separatrice superiore $y = 2 \operatorname{sech} t$,
$$ M(t_0) = 2\gamma \int_{\mathbb{R}} \operatorname{sech} t \cos(t + t_0) \, dt - 4\delta \int_{\mathbb{R}} \operatorname{sech}^2 t \, dt = 2\pi\gamma \operatorname{sech}\tfrac\pi2 \cos t_0 - 8\delta , $$
poiché la parte con $\sin t$ è dispari e $\int \operatorname{sech}^2 t \, dt = 2$.
2. Per $\delta = 0$, $M(t_0) = 2\pi\gamma \operatorname{sech}\frac\pi2 \cos t_0 = 2.5041 \, \gamma \cos t_0$ ha gli zeri semplici $t_0 = \pm\frac\pi2$ per ogni $\gamma > 0$. Per il @thm:stm-melnikov le varietà si intersecano trasversalmente per $\varepsilon > 0$ abbastanza piccolo. La separatrice inferiore dà lo stesso risultato con segno opposto.
3. $M$ ha zeri semplici quando $2\pi\gamma \operatorname{sech}\frac\pi2 > 8\delta$, cioè $\gamma / \delta > \frac{4 \cosh(\pi/2)}{\pi} = 3.1948$.
:::

::: solution exr:stm-duffing-frequency
1. Scrivi la soglia come $R(\omega) = \frac{4}{3\sqrt2\,\pi} \cdot \frac{\cosh(\pi\omega/2)}{\omega}$. Per $\omega \to 0$ il fattore $1/\omega$ tende a infinito, e per $\omega \to \infty$ il fattore $\cosh(\pi\omega/2)$ cresce esponenzialmente. Il termine forzante di $M$ è $\int y_0(t) \cos\omega(t + t_0) \, dt$. Una forza lenta è quasi costante durante il passaggio lungo il cappio. Poiché $y_0$ è dispari, la parte costante non fa lavoro in totale: l'energia guadagnata all'andata è restituita al ritorno. Una forza veloce oscilla molte volte durante il passaggio e il suo lavoro si annulla in media; per il cappio analitico l'integrale è esponenzialmente piccolo in $\omega$.
2. Con $x = \pi\omega/2$, $R$ è una costante moltiplicata per $\cosh x / x$, la cui derivata $(x \sinh x - \cosh x)/x^2$ si annulla dove $x \tanh x = 1$. Il metodo di bisezione dà $x = 1.1997$, quindi $\omega = 2x/\pi = 0.7637$, e la soglia minima è $R = 0.7113$, poco inferiore al valore $0.7530$ per $\omega = 1$.
:::

::: solution exr:stm-compute-henon
1. Un ramo ha $11311$ punti e lunghezza $15.58$, l'altro $12082$ punti e lunghezza $16.34$. Dopo $4$, $6$ e $8$ pezzi un ramo ha lunghezze $0.0186$, $0.238$ e $2.48$, quindi la lunghezza cresce di un fattore circa $3.5$ per pezzo. Ogni pezzo è l'immagine del precedente con $f \circ f$, che dilata la curva vicino a $p_+$ del fattore $\mu^2 = 3.70$. Lontano da $p_+$ la dilatazione varia lungo la curva e la curva si ripiega.
2. Tutti i $2000$ punti distano al più $0.011$ dai punti calcolati della curva, il $99.6$ per cento dista al più $0.01$ e la distanza media è $0.0005$. L'attrattore sta lungo la varietà instabile, come mostra la @fig:stm-opening.
3. Poiché $\mu < 0$, $f$ manda ogni ramo nell'altro. Il segmento da $a$ a $f(a)$ attraversa $p_+$, le sue immagini non si uniscono in una curva e i pezzi saltano tra i due rami.
:::

::: solution exr:stm-lean
L'applicazione manda $(x, y)$ in $(\frac x2, 2y - \frac74 x^2)$, e $w \circ f = 2y - \frac74 x^2 - \frac14 x^2 = 2w$ è un'identità polinomiale, che `ring` dimostra dopo aver sostituito le definizioni. Se $w = 0$, allora $w \circ f = 0$, che è l'invarianza della parabola. Per le iterate, `Function.iterate_succ_apply'` scrive $f^{[k+1]}(p)$ come $f(f^{[k]}(p))$, e l'ipotesi induttiva completa il passo. Il file è stato verificato con Mathlib.

```lean
import Mathlib

/-- The map f(x, y) = (x/2, 2y - 7x²/4) of the parabola example. -/
noncomputable def stmF (p : ℝ × ℝ) : ℝ × ℝ := (p.1 / 2, 2 * p.2 - 7 / 4 * p.1 ^ 2)

/-- The function w(x, y) = y - x² doubles along the map. -/
theorem stmF_doubles (p : ℝ × ℝ) :
    (stmF p).2 - (stmF p).1 ^ 2 = 2 * (p.2 - p.1 ^ 2) := by
  simp only [stmF]
  ring

/-- The parabola y = x² is invariant. -/
theorem stmF_parabola (p : ℝ × ℝ) (h : p.2 = p.1 ^ 2) :
    (stmF p).2 = (stmF p).1 ^ 2 := by
  have hw := stmF_doubles p
  rw [h, sub_self, mul_zero, sub_eq_zero] at hw
  exact hw

/-- Along an orbit, w(f^k(p)) = 2^k w(p). -/
theorem stmF_iterate (k : ℕ) (p : ℝ × ℝ) :
    (stmF^[k] p).2 - (stmF^[k] p).1 ^ 2 = 2 ^ k * (p.2 - p.1 ^ 2) := by
  induction k generalizing p with
  | zero => simp
  | succ k ih =>
    rw [Function.iterate_succ_apply', stmF_doubles, ih, pow_succ]
    ring
```
:::

::: solution exr:stm-hadamard
1. Hadamard considera una trasformazione puntuale del piano vicino a un punto fisso i cui moltiplicatori sono reali, uno di modulo maggiore di $1$ e uno di modulo minore di $1$. È una sella di un'applicazione derivabile. Il @thm:stm-unstable-manifold richiede solo un diffeomorfismo di classe $C^1$ e un punto fisso iperbolico, in ogni dimensione.
2. Hadamard prende una curva che passa per il punto fisso, tangente alla direzione che si dilata, e ripete la trasformazione; le immagini successive convergono a una curva invariante. È l'iterazione $\sigma_{k+1} = \Gamma\sigma_k$ della @prop:stm-global-graph, in cui l'immagine di un grafico è letta come un nuovo grafico.
3. La nota dice che lo stesso metodo dà superfici invarianti in dimensione più alta. La @prop:stm-global-graph e il @thm:stm-unstable-manifold lo dimostrano in $\mathbb{R}^n$, dove i grafici sono applicazioni da $E^u$ a $E^s$. Controlla tu l'enunciato preciso nella nota.
:::

::: solution exr:stm-perron-paper
1. Perron studia $x' = Bx + g(t, x)$ dove $g(t, x)$ è piccolo rispetto a $\lVert x \rVert$ vicino a $0$, in modo uniforme in $t$. Se $B$ ha $k$ autovalori con parte reale negativa e nessuno sull'asse immaginario, le soluzioni che tendono a $0$ formano una famiglia con $k$ parametri, le componenti stabili iniziali.
2. Perron scrive le soluzioni come punti fissi di un'equazione integrale che integra la componente stabile in avanti dal tempo iniziale e la componente instabile all'indietro dall'infinito. È l'@eq:stm-perron-flow, e Perron la risolve con approssimazioni successive.
3. Il passo di contrazione del @thm:stm-stable-manifold-flows usa solo una maggiorazione della costante di Lipschitz di $G$ in $z$, e va bene quando questa vale in modo uniforme in $t$. La conclusione diventa un insieme stabile che dipende dal tempo iniziale. Per ogni $t_0$, le soluzioni che partono al tempo $t_0$ e tendono a $0$ partono dal grafico di un'applicazione $\psi_{t_0}$ da $E^s$ a $E^u$. Il passo di regolarità attraverso l'applicazione al tempo uno richiede un sistema autonomo.
:::
