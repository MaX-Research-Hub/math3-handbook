---
title: Soluzioni
source: content/N10-dynamical-systems/04-structural-stability/solutions.md
source_hash: "fd2f685d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sst-idea
1. $g(x) - f(x) = 0.1x$ ha estremo superiore $0.1$ su $[0, 1]$ e la sua derivata è $0.1$. Quindi $d_1(f, g) = 0.1 + 0.1 = 0.2$.
2. Sì. Sia $\alpha = \log 3 / \log 2$ e $h(x) = \operatorname{sign}(x) |x|^\alpha$, un omeomorfismo di $\mathbb{R}$. Allora $h(2x) = 2^\alpha h(x) = 3h(x)$, quindi $h \circ f = g \circ h$ per $f(x) = 2x$ e $g(x) = 3x$. Non c'è contraddizione: $h'(0) = 0$, quindi l'inversa di $h$ non è derivabile nel punto fisso $0$, e $h$ non è una coniugazione liscia.
3. Sia $\varepsilon > 0$. Se $\alpha$ è razionale, scegli un $\beta$ irrazionale con $|\alpha - \beta| < \varepsilon$, e se $\alpha$ è irrazionale, un numero razionale. Allora $d_1(R_\alpha, R_\beta) = |\alpha - \beta| < \varepsilon$. Una delle due rotazioni ha punti periodici e l'altra non ne ha, e una coniugazione manda punti periodici in punti periodici, quindi non sono coniugate.
:::

::: answer chk:sst-persistence
1. Qui $p = 0$, $A = 2$ e $L = (2 - 1)^{-1} = 1$. Su una palla di raggio $r$, $d_1(f, g) = \delta \sup |\cos x| + \delta \sup |\sin x| = \delta(1 + \sin r)$, quindi l'@eq:sst-move dà $|p_g| \le 2\delta(1 + \sin r)$. Un passo di $\Phi$ partendo da $0$ dà $\Phi(0) = -L(g(0) - 0) = -\delta$. Il punto fisso risolve $x = -\delta \cos x$, quindi è $-\delta + O(\delta^3)$; la stima è circa il doppio della distanza vera.
2. Poiché $0.2 < 0.385$, ci sono tre punti fissi, le radici di $x^3 - x - 0.2 = 0$: $-0.879$, $-0.209$ e $1.088$. I due esterni hanno $3p^2 > 1$ e attraggono; quello centrale respinge.
3. In un estremo $p_i \pm r$ di $J_i$ interno a $(0, 1)$, il teorema di Lagrange e $|f' - 1| \ge c_1$ su $J_i$ danno $|f(x) - x| \ge c_1 r$. Con $\varepsilon \le c_1 r$ la variazione $|g(x) - f(x)| < \varepsilon$ non può invertire questo segno, quindi $g(x) - x$ cambia ancora segno attraversando $J_i$ e ha lì uno zero. La stima $\varepsilon \le c_1$ da sola tiene $g' - 1$ lontano da $0$ su $J_i$, il che garantisce al più uno zero, ma non che ce ne sia uno.
:::

::: answer chk:sst-cat-map
1. $A(0.3, 0.9) = (1.5, 1.2)$, quindi $f_A(0.3, 0.9) = (0.5, 0.2)$. $A^{-1}(0.3, 0.9) = (-0.6, 1.5)$, quindi $f_A^{-1}(0.3, 0.9) = (0.4, 0.5)$.
2. $A^2 = \left(\begin{smallmatrix} 5 & 3 \\ 3 & 2 \end{smallmatrix}\right)$ e $A^3 = \left(\begin{smallmatrix} 13 & 8 \\ 8 & 5 \end{smallmatrix}\right)$, quindi $\det(A^3 - I) = 12 \cdot 4 - 8 \cdot 8 = -16$. La traccia di $A^3$ è $18 = \lambda^3 + \lambda^{-3}$, e $18 - 2 = 16$, come dice l'@eq:sst-cat-count.
3. No. Il suo unico autovalore è $1$, che ha modulo $1$. L'applicazione è $(x, y) \mapsto (x + y, y)$, quindi $f^k(x, y) = (x + ky, y)$. Un punto è periodico se e solo se $ky \in \mathbb{Z}$ per qualche $k \ge 1$, cioè quando $y$ è razionale; $x$ è arbitrario.
:::

::: answer chk:sst-expanding
1. Sì. Il sollevamento $F(x) = 3x + 0.1 \sin 2\pi x$ ha $F'(x) = 3 + 0.2\pi \cos 2\pi x \ge 3 - 0.2\pi = 2.37 > 1$, e $F(x + 1) - F(x) = 3$, quindi il grado è $3$.
2. Qui $c = \frac12$. L'orbita è $x_0 = 0.3$, $x_1 = 0.6 + 0.12 \sin 0.6\pi = 0.7141$, e $F(x_1) = 1.3113$, quindi $x_2 = 0.3113$. Quindi $b_0 = 0$, $b_1 = 1$ e $b_2 = 0$, e $h(0.3)$ appartiene a $[\frac14, \frac38)$. Il valore esatto è $h(0.3) = 0.3353$.
3. Ponendo $x = 0$ nell'@eq:sst-expanding-equation ottieni $H(0) = H(F(0)) = 2H(0)$, quindi $H(0) = 0$. Più in generale, se $f(p) = p$, allora $h(p) = h(f(p)) = E_2(h(p))$, quindi $h(p)$ è un punto fisso di $E_2$, e l'unico è $0$.
:::

::: answer chk:sst-peixoto
1. $\gamma(0) = 2\arctan 1 = \frac{\pi}{2}$. La retta $x = 0$ corrisponde a $t = 0$, dove $\cosh t = 1$. Quindi il ramo instabile interseca in $y = 0.15 \cdot \frac{\pi}{2} = 0.236$ e quello stabile in $y = -0.15(\pi - \frac{\pi}{2}) = -0.236$.
2. Ogni orbita diversa da $0$ è una circonferenza in entrambi i sistemi, percorsa nella stessa direzione, con periodo $2\pi$ nel primo e $\pi$ nel secondo. Una coniugazione conserva i periodi, quindi i due sistemi non sono coniugati. L'identità manda ogni orbita del primo in un'orbita del secondo con la stessa direzione, quindi i due sistemi sono topologicamente equivalenti.
3. Gli equilibri sono $(0, 0)$ e $(\pm 1, 0)$, con linearizzazioni $\operatorname{diag}(1, -1)$ e $\operatorname{diag}(-2, -1)$. Quindi $(0, 0)$ è un punto di sella iperbolico e $(\pm 1, 0)$ sono pozzi iperbolici. Poiché $y = y_0 e^{-t}$, un'orbita con $y_0 \ne 0$ non è chiusa, e su $y = 0$ non ci sono orbite chiuse se non gli equilibri. L'unica sella è $(0, 0)$. Le orbite che la lasciano sono i segmenti $0 < x < 1$ e $-1 < x < 0$ dell'asse $x$, che tendono ai pozzi. Quindi non esiste una connessione tra selle, e le condizioni 1 e 2 sono soddisfatte. Sul bordo del quadrato il campo punta verso l'interno, poiché $x' = \mp 6$ in $x = \pm 2$ e $y' = \mp 2$ in $y = \pm 2$.
:::

::: answer chk:sst-morse-smale
1. $\partial_x V = -2\pi \sin 2\pi x$ e $\partial_y V = 0$, quindi i punti critici formano le due circonferenze $x = 0$ e $x = \frac12$. L'hessiana è $\operatorname{diag}(-4\pi^2 \cos 2\pi x, 0)$, che è singolare, quindi sono degeneri. Non sono nemmeno isolati.
2. Le orbite sono le curve $\tan \pi y = k \tan \pi x$, e $(\frac14, \frac14)$ dà $k = 1$, la diagonale $y = x$. Per $0 < x < \frac12$ vale $x' = 2\pi \sin 2\pi x > 0$, quindi l'orbita parte dal massimo $(0, 0)$ per $t \to -\infty$ e arriva al minimo $(\frac12, \frac12)$.
3. Per la @def:sst-saddle-connection una connessione tra selle ha una sella a ogni estremo. Un'orbita da una sorgente a un pozzo appartiene all'insieme instabile aperto della sorgente e al bacino aperto del pozzo. La loro intersezione è aperta, quindi i sistemi vicini hanno comunque orbite di questo tipo e non c'è niente che si possa rompere.
:::

::: solution exr:sst-c1-distance
1. $g - f = 0.01 \sin 10x$ ha estremo superiore $0.01$ su $[0, 1]$ e la sua derivata $0.1 \cos 10x$ ha estremo superiore $0.1$ in $x = 0$. Quindi $d_1(f, g) = 0.11$.
2. $g - f = \delta x^2 (1 - x)$ ha massimo $\frac{4}{27}\delta$ in $x = \frac23$. La sua derivata $\delta(2x - 3x^2)$ varia tra $-\delta$, in $x = 1$, e $\frac13 \delta$, in $x = \frac13$. Quindi $d_1(f, g) = \frac{4}{27}\delta + \delta = \frac{31}{27}\delta$.
3. I sollevamenti con differenza periodica sono $F$ e $G - k$ per $k$ interi, e $G - 1 - F = 0.05 \sin 2\pi x$ dà il valore minimo. Il suo estremo superiore è $0.05$ e quello della sua derivata $0.1\pi \cos 2\pi x$ è $0.1\pi$. Quindi $d_1(f, g) = 0.05 + 0.1\pi = 0.364$.
:::

::: solution exr:sst-cat-fixed
$A - I = \left(\begin{smallmatrix} 1 & 1 \\ 1 & 0 \end{smallmatrix}\right)$, quindi $(A - I)(x, y) = (x + y, x)$. Se le due coordinate sono intere, allora $x \in \mathbb{Z}$, cioè $x = 0$ in $[0, 1)$; allora anche $y \in \mathbb{Z}$, cioè $y = 0$. L'unico punto fisso è $0$, e $|\det(A - I)| = |0 - 1| = 1$, come dice il @lem:sst-lattice-count.
:::

::: solution exr:sst-cat-fifth
Nelle coordinate $(5x, 5y)$ l'applicazione è $(i, j) \mapsto (2i + j, i + j) \bmod 5$. Da $(1, 0)$ l'orbita è
$$ (1, 0), (2, 1), (0, 3), (3, 3), (4, 1), (4, 0), (3, 4), (0, 2), (2, 2), (1, 4) , $$
e poi di nuovo $(1, 0)$. Quindi il periodo minimo è $10$, e $10$ dei $25$ punti di $G_5$ appartengono a questa orbita. Dopo cinque passi l'orbita si trova in $(\frac45, 0) = -(\frac15, 0)$. Infatti $A^5 = M^{10} \equiv F_4^2 I = 9I \equiv -I$ modulo $5$, quindi $f_A^5(x) = -x$ su tutto $G_5$.
:::

::: solution exr:sst-linear-line
1. $f'(x) = 1 + a(1 - 2x)$ è compreso tra $1 - |a|$ e $1 + |a|$, quindi $f' > 0$. Con $f(0) = 0$ e $f(1) = 1$, $f$ è un diffeomorfismo crescente di $[0, 1]$. I suoi punti fissi soddisfano $a x(1 - x) = 0$, quindi sono $0$ e $1$, con moltiplicatori $f'(0) = 1 + a$ e $f'(1) = 1 - a$.
2. Entrambi i moltiplicatori sono diversi da $1$, quindi i due punti fissi sono iperbolici e vale il @thm:sst-interval. Per $a > 0$, $f(x) > x$ su $(0, 1)$, quindi ogni orbita interna cresce verso il punto fisso attrattivo $1$, con $f'(1) = 1 - a < 1$.
3. Per $a = 0$, $f$ è l'identità. Ogni punto è fisso con moltiplicatore $1$, quindi il teorema non si applica e l'identità non è strutturalmente stabile: le applicazioni della parte 1 le sono arbitrariamente vicine e hanno solo due punti fissi.
:::

::: solution exr:sst-cat-period-two
1. $A^2 - I = \left(\begin{smallmatrix} 4 & 3 \\ 3 & 1 \end{smallmatrix}\right)$, con determinante $4 - 9 = -5$.
2. Serve $4x + 3y \in \mathbb{Z}$ e $3x + y \in \mathbb{Z}$. La prima meno tre volte la seconda dà $-5x \in \mathbb{Z}$, quindi $x = i/5$, e allora $y \equiv -3x$. Le cinque soluzioni sono $0$, $(\frac15, \frac25)$, $(\frac25, \frac45)$, $(\frac35, \frac15)$ e $(\frac45, \frac35)$.
3. $f_A(\frac15, \frac25) = (\frac45, \frac35)$ e $f_A(\frac45, \frac35) = (\frac{11}{5}, \frac75) \equiv (\frac15, \frac25)$. Inoltre $f_A(\frac25, \frac45) = (\frac85, \frac65) \equiv (\frac35, \frac15)$ e $f_A(\frac35, \frac15) = (\frac75, \frac45) \equiv (\frac25, \frac45)$. Nessuno dei quattro è fisso, poiché $0$ è l'unico punto fisso (@exr:sst-cat-fixed), quindi formano due orbite di periodo minimo $2$.
:::

::: solution exr:sst-cubic
1. $g_\varepsilon - f = -\varepsilon x$ ha estremo superiore $|\varepsilon|$ su $[-1, 1]$ e la sua derivata è $-\varepsilon$. Quindi $d_1(f, g_\varepsilon) = 2|\varepsilon|$.
2. I punti fissi risolvono $x^3 = \varepsilon x$, quindi sono $0$ e $\pm\sqrt\varepsilon$. Poiché $g_\varepsilon'(x) = 1 + 3x^2 - \varepsilon$, i moltiplicatori sono $g_\varepsilon'(0) = 1 - \varepsilon \in (0, 1)$ e $g_\varepsilon'(\pm\sqrt\varepsilon) = 1 + 2\varepsilon > 1$. Tutti e tre sono iperbolici; $0$ attira e $\pm\sqrt\varepsilon$ respinge.
3. Per $\varepsilon < 0$ l'equazione $x(x^2 - \varepsilon) = 0$ ha solo la radice $0$, poiché $x^2 - \varepsilon > 0$. Quindi le applicazioni $g_\varepsilon$ sono arbitrariamente vicine a $f$, con un punto fisso vicino a $0$ per $\varepsilon < 0$ e tre in ogni palla di raggio maggiore di $\sqrt\varepsilon$ centrata in $0$ per $\varepsilon > 0$. Nessuna scelta di $r$ e $\varepsilon$ nel @thm:sst-persistence può dare uno e un solo punto fisso nella palla per tutte queste applicazioni. Il numero di punti fissi vicino a un punto fisso non iperbolico non è stabile.
:::

::: solution exr:sst-pendulum-connection
1. Lungo una soluzione, $\frac{d}{dt} E = y y' + \sin x \cdot x' = y(-\sin x) + y \sin x = 0$ per $\varepsilon = 0$. I punti di sella $(\pm\pi, 0)$ hanno $E = 1$, e $E = 1$ significa $y^2 = 2(1 + \cos x) = 4\cos^2(x/2)$. Per $-\pi < x < \pi$ l'insieme di livello è formato dalle due curve $y = \pm 2\cos(x/2)$, che non contengono alcun equilibrio, quindi ciascuna è un'orbita. Sulla curva superiore $x' = y > 0$, quindi $x$ cresce da $-\pi$ a $\pi$: l'orbita va da $(-\pi, 0)$ a $(\pi, 0)$. Sulla curva inferiore torna indietro. Tutte e due sono connessioni tra selle.
2. $\frac{d}{dt} E = y(-\sin x - \varepsilon y) + y \sin x = -\varepsilon y^2$. Lungo un'orbita che non è un equilibrio, $y$ si annulla solo in tempi isolati, poiché $y \equiv 0$ su un intervallo impone $\sin x = 0$. Quindi $E$ decresce strettamente. Un'orbita da $(-\pi, 0)$ a $(\pi, 0)$ avrebbe $E \to 1$ alle due estremità, e questo è impossibile; lo stesso vale per l'orbita di ritorno.
3. No. I campi smorzati sono a distanza $d_1 \le 3\varepsilon$ da quello non smorzato sulla regione $[-\pi, \pi] \times [-2, 2]$, non hanno connessioni tra selle, e un'equivalenza manda le connessioni tra selle in connessioni tra selle. Anche il centro in $0$ si rompe, come nella @prop:sst-center.
:::

::: solution exr:sst-doubling-first-order
1. L'equazione di coniugazione è $F_\varepsilon(x) + u_\varepsilon(F_\varepsilon(x)) = 2x + 2u_\varepsilon(x)$. Poni $u_\varepsilon = \varepsilon u_1 + O(\varepsilon^2)$ e $F_\varepsilon(x) = 2x + O(\varepsilon)$ e confronta i termini di ordine $\varepsilon$: risulta $\sin 2\pi x + u_1(2x) = 2u_1(x)$. Questo è un calcolo formale: suppone che $u_1(F_\varepsilon(x)) = u_1(2x) + o(1)$, e questo è vero poiché $u_1$ è continua.
2. I termini hanno maggiorazioni $2^{-k-1}$, quindi la serie converge uniformemente per il criterio di Weierstrass, e $u_1$ è continua e periodica. Allora
$$ 2u_1(x) - u_1(2x) = \sum_{k \ge 0} 2^{-k} \sin(2^{k+1}\pi x) - \sum_{k \ge 0} 2^{-k-1} \sin(2^{k+2}\pi x) = \sin 2\pi x , $$
poiché la seconda somma è la prima priva del termine $k = 0$. La soluzione in $P$ è unica, poiché l'equazione è l'equazione del punto fisso della contrazione $u \mapsto \frac12(\sin 2\pi x + u(2x))$.
3. $0.12 \cdot 0.665 = 0.080$, contro il valore esatto $0.0635$. Il valore $\varepsilon = 0.12$ non è piccolo, e i termini di ordine superiore riducono il valore del primo ordine di circa il $20$ per cento. La derivata del termine $k$ di $u_1$ ha grandezza $\pi$ per ogni $k$, quindi la serie delle derivate diverge. Da qui viene l'irregolarità di $h - x$ nella @fig:sst-expanding.
:::

::: solution exr:sst-gradient-torus
1. $\nabla V = (-2\pi \sin 2\pi x, \, -4\pi \sin 4\pi y)$ si annulla per $x \in \{0, \frac12\}$ e $y \in \{0, \frac14, \frac12, \frac34\}$. L'hessiana è $\operatorname{diag}(-4\pi^2 \cos 2\pi x, \, -16\pi^2 \cos 4\pi y)$. I massimi sono $(0, 0)$ e $(0, \frac12)$, con $V = 2$; i minimi sono $(\frac12, \frac14)$ e $(\frac12, \frac34)$, con $V = -2$; i punti di sella sono $(\frac12, 0)$, $(\frac12, \frac12)$, $(0, \frac14)$ e $(0, \frac34)$, con $V = 0$. Tutti e otto sono non degeneri.
2. Il flusso è $x' = 2\pi \sin 2\pi x$, $y' = 4\pi \sin 4\pi y$, e le circonferenze $x = \text{const}$ e $y = \text{const}$ per i punti critici sono invarianti. In $(\frac12, 0)$ e $(\frac12, \frac12)$ la direzione $x$ si contrae e la direzione $y$ si dilata. Le loro varietà instabili sono i segmenti di $x = \frac12$ che terminano nei minimi da ciascuna parte, e le loro varietà stabili sono le circonferenze $y = 0$ e $y = \frac12$ private dei massimi. In $(0, \frac14)$ e $(0, \frac34)$ i ruoli si scambiano: le varietà instabili sono le circonferenze $y = \frac14$ e $y = \frac34$ private dei minimi, e le varietà stabili sono i segmenti di $x = 0$ tra i massimi.
3. I punti critici sono non degeneri e non ci sono orbite periodiche, quindi la condizione 1 è soddisfatta. La varietà instabile di una sella sta su $x = \frac12$ oppure su $y = \frac14, \frac34$, e le varietà stabili delle selle stanno su $y = 0, \frac12$ oppure su $x = 0$. Queste rette si incontrano solo nei punti di sella, quindi la varietà instabile di una sella non incontra in nessun punto la varietà stabile di un'altra sella. Tutti gli altri incontri avvengono con il bacino aperto di un minimo o con l'insieme instabile aperto di un massimo, e sono trasversali. Quindi il flusso è di Morse-Smale.
:::

::: solution exr:sst-persistence-family
1. $D_x f_\mu(p) - 1 = 0.2(1 - 3p^2)$ e $\partial_\mu f_\mu = 0.2$, quindi l'@eq:sst-branch dà $p'(\mu) = -0.2/(0.2(1 - 3p^2)) = 1/(3p^2 - 1)$. La derivata di $\mu = p^3 - p$ rispetto a $\mu$ dà $1 = (3p^2 - 1)p'$, lo stesso risultato.
2. $f_0'(1) = 0.6$, quindi $L = -2.5$. Il passaggio da $f_0$ a $f_{0.01}$ è la costante $0.002$, quindi $d_1 = 0.002$, e l'@eq:sst-move dà $|p_g - 1| \le 2 \cdot 2.5 \cdot 0.002 = 0.01$. Le costanti della dimostrazione sono $\eta = 0.1$, $r = 0.08$ e $\varepsilon = 0.016$, quindi il teorema vale. La stima lineare è $p'(0) \cdot 0.01 = 0.005$, mentre il punto fisso esatto è $1.00496$.
3. $f_\mu'(p) = 1.2 - 0.6p^2$. È minore di $1$ se e solo se $p^2 > \frac13$, e maggiore di $-1$ se e solo se $p^2 < \frac{11}{3}$.
:::

::: solution exr:sst-periodic-persistence
1. Per la regola della catena, $D(g^k)(x) = Dg(g^{k-1}(x)) \cdots Dg(x)$, e analogamente per $f$. Sia $K_j = f^j(K)$ e sia $W$ un intorno compatto di $K_0 \cup \cdots \cup K_{k-1}$ in $U$. Per induzione su $j$, $g^j \to f^j$ uniformemente su $K$ per $d_1(f, g) \to 0$ su $W$: se $g^j(x)$ è vicino a $f^j(x)$, allora $g^{j+1}(x) - f^{j+1}(x) = (g - f)(g^j(x)) + f(g^j(x)) - f(f^j(x))$, ed entrambi i termini sono piccoli per la continuità uniforme di $f$ su $W$. Lo stesso ragionamento, con la continuità uniforme di $Df$ su $W$, mostra che ogni fattore $Dg(g^j(x))$ è vicino a $Df(f^j(x))$, e un prodotto di $k$ fattori limitati dipende dai fattori in modo continuo.
2. Applica il @thm:sst-persistence a $f^k$ e al suo punto fisso iperbolico $p$. Per $g$ abbastanza vicina a $f$ vicino all'orbita, la parte 1 rende piccolo $d_1(f^k, g^k)$ su una palla intorno a $p$, quindi $g^k$ ha un unico punto fisso $q$ in questa palla, iperbolico. I punti $g^j(q)$ stanno vicino ai punti distinti $f^j(p)$ per $j < k$, quindi sono distinti, e il periodo minimo di $q$ è $k$.
:::

::: solution exr:sst-homoclinic-dense
1. $a(m) e_u = m - b(m) e_s$, che modulo $\mathbb{Z}^2$ è il punto $-b(m) e_s$ della retta stabile. Un punto su entrambe le rette ha orbita in avanti e orbita all'indietro che tendono a $0$, quindi è omoclinico a meno che non sia $0$. La retta instabile incontra $\mathbb{Z}^2$ solo in $0$, poiché la sua pendenza è irrazionale, quindi $a(m) e_u \ne 0$ in $T^2$ per $m \ne 0$.
2. Da $m_1 = a + b$ e $m_2 = as - b/s$ si ricava $a(m) = (m_1 + s m_2)/(1 + s^2)$, quindi $\alpha = 1/(1 + s^2)$ e $\beta = s/(1 + s^2)$, con $\alpha/\beta = 1/s$ irrazionale. I numeri $m_1 + s m_2$ sono densi in $\mathbb{R}$: per ogni $t$, scegli $m_2$ in modo che $s m_2 \bmod 1$ disti da $t \bmod 1$ meno di $\varepsilon$, per il @thm:orb-irrational-rotation, e poi scegli $m_1$ per fissare la parte intera. Quindi gli $a(m)$ sono densi.
3. L'applicazione $t \mapsto t e_u$ da $\mathbb{R}$ a $T^2$ è continua, quindi manda l'insieme denso $\{a(m)\}$ in un sottoinsieme denso dell'immagine della retta. Questa immagine è densa in $T^2$ per la @prop:sst-cat-dense-lines. Quindi i punti omoclinici sono densi in $T^2$.
:::

::: solution exr:sst-expanding-reversing
1. Ora $F(x + 1) = F(x) + d$ con $d \le -2$, e $S(u)(x) = (F(x) - dx + u(F(x)))/d$ manda $P$ in $P$ come prima. Poiché $\lVert S(u) - S(v) \rVert_\infty \le \lVert u - v \rVert_\infty / |d|$, è una contrazione.
2. $F^n$ è crescente per $n$ pari e decrescente per $n$ dispari, e lo è anche $d^n$. Quindi $H_n = F^n/d^n$ è crescente per ogni $n$, e $H_n(x + 1) = (F^n(x) + d^n)/d^n = H_n(x) + 1$. Il resto della dimostrazione del @thm:sst-expanding non cambia. $H$ è non decrescente. Se fosse costante su $[x, y]$, sarebbe costante sull'immagine di $F^n$, di lunghezza almeno $\mu^n(y - x)$. Quindi $H$ è un omeomorfismo con $H \circ F = d H$.
3. Poiché $F$ decresce da $F(0) = 0$, esiste uno e un solo $c \in (0, 1)$ con $F(c) = -1$. Allora $H(c) = H(-1)/(-2) = (H(0) - 1)/(-2) = \frac12$. Quindi gli archi sono $[0, c)$ e $[c, 1)$, che $h$ manda rispettivamente su $[0, \frac12)$ e $[\frac12, 1)$, i due archi su cui $E_{-2}$ manda la circonferenza.
:::

::: solution exr:sst-upright-torus
1. $\partial_\theta V = (R + r\cos\varphi)\cos\theta$ e $\partial_\varphi V = -r \sin\varphi \sin\theta$. Poiché $R + r\cos\varphi > 0$, un punto critico ha $\theta = \pm\frac\pi2$ e allora $\sin\varphi = 0$. I quattro punti critici sono $(\frac\pi2, 0)$, il massimo con $V = R + r$; $(\frac\pi2, \pi)$, un punto di sella con $V = R - r$; $(-\frac\pi2, \pi)$, un punto di sella con $V = -(R - r)$; e $(-\frac\pi2, 0)$, il minimo con $V = -(R + r)$. In ciascuno di questi la derivata mista si annulla e l'hessiana è $\operatorname{diag}(-(R + r\cos\varphi)\sin\theta, \, -r\cos\varphi\sin\theta)$, con i segni $(-, -)$, $(-, +)$, $(+, -)$ e $(+, +)$.
2. $\varphi' = r\sin\varphi\sin\theta$ si annulla su $\varphi = \pi$, quindi la circonferenza è invariante, e lì $\theta' = -(R - r)\cos\theta$. Per $-\frac\pi2 < \theta < \frac\pi2$, $\theta$ decresce da $\frac\pi2$ a $-\frac\pi2$; per $\frac\pi2 < \theta < \frac{3\pi}2$ cresce da $\frac\pi2$ a $\frac{3\pi}2$, che è $-\frac\pi2$. Quindi la circonferenza è formata dalle due selle e da due orbite dalla sella superiore a quella inferiore, tutte e due connessioni tra selle.
3. $\partial_\theta V_\delta = \partial_\theta V$, quindi di nuovo $\theta = \pm\frac\pi2$, e allora $\partial_\varphi V_\delta = \mp r\sin\varphi + \delta\cos\varphi = 0$, quindi $\tan\varphi = \pm\delta/r$. Questo ha due soluzioni in $\varphi$ per ogni segno: quattro punti critici vicini a quelli precedenti, non degeneri per $\delta$ piccolo poiché l'hessiana varia di $O(\delta)$. Ma $\varphi' = -\partial_\varphi V_\delta = \delta$ in $\varphi = \pi$, quindi la circonferenza non è più invariante. I punti di sella si spostano in $\varphi = \pi + \arctan(\delta/r)$ sul lato superiore e $\varphi = \pi - \arctan(\delta/r)$ su quello inferiore. Numericamente, per $R = 2$, $r = 1$ e $\delta = 0.1$, i due rami della varietà instabile della sella superiore vanno verso il minimo e non arrivano a meno di $0.78$ dalla sella inferiore.
:::

::: solution exr:sst-anosov
1. Un diffeomorfismo $f$ di una varietà compatta è un sistema U se lo spazio tangente in ogni punto si scinde continuamente come $E^s_x \oplus E^u_x$, invariante per $Df$, con $\lVert Df^n v \rVert \le C\lambda^n \lVert v \rVert$ su $E^s$ e $\lVert Df^{-n} v \rVert \le C\lambda^n \lVert v \rVert$ su $E^u$ per un $\lambda < 1$. Per un flusso la scissione ha un terzo addendo, la direzione del campo. Per l'applicazione del gatto, $E^s_x$ ed $E^u_x$ sono le rette per $e_s$ e $e_u$ in ogni punto, con $C = 1$ e $\lambda = (3 - \sqrt5)/2$.
2. Anosov dimostra che il flusso geodetico di una varietà riemanniana compatta con curvature sezionali negative è un sistema U. La curvatura negativa fa sì che i campi di Jacobi ortogonali a una geodetica crescano o decrescano esponenzialmente, e questi danno le direzioni stabile e instabile.
3. Nella dimostrazione del @thm:sst-cat-map le perturbazioni sono applicazioni del piano $\mathbb{Z}^2$-periodiche, e la periodicità le rende limitate e le colloca in uno spazio di Banach con la norma del sup. Su una varietà compatta generale non esiste un ricoprimento da uno spazio lineare. Anosov lavora con sezioni continue lungo le orbite, espresse in carte locali con l'applicazione esponenziale, e la compattezza della varietà dà le maggiorazioni uniformi che prima venivano dalla periodicità. La continuità della scissione e le costanti uniformi $C$ e $\lambda$ sostituiscono gli autospazi fissi di $A$. Dimostra inoltre che questi flussi geodetici sono ergodici, estendendo il lavoro di Hopf sulle superfici. Confronta tu gli enunciati precisi con la monografia.
:::

::: solution exr:sst-peixoto-paper
1. Un campo vettoriale di classe $C^1$ su una superficie compatta orientabile è strutturalmente stabile se e solo se valgono tre condizioni. Ha un numero finito di punti singolari e un numero finito di orbite chiuse, tutte generiche (iperboliche). Nessuna orbita congiunge due punti di sella, e gli insiemi $\alpha$-limite e $\omega$-limite di ogni orbita sono punti singolari o orbite chiuse. Questo è il @thm:sst-peixoto con la condizione 3 espressa con gli insiemi limite.
2. Peixoto usa la topologia $C^1$ sullo spazio dei campi vettoriali: due campi sono vicini quando i campi e le loro derivate prime sono uniformemente vicini. Questa è la topologia della distanza $C^1$ della @def:sst-c1-distance, letta nelle carte.
3. Una connessione tra selle si elimina con una piccola rotazione del campo in un piccolo intorno di un suo punto. La rotazione sposta la separatrice instabile su un lato di quella stabile, come fa $\varepsilon$ nella @prop:sst-saddle-connection, senza creare nuove connessioni. Controlla tu i dettagli nell'articolo.
:::

::: solution exr:sst-compute-periods
1. Le funzioni `GridPeriod`, `Order` e `Pisano` del pacchetto concordano, e il periodo è uguale a $\pi(N)/2$ per $3 \le N \le 200$ ($\pi(N)$ è pari per $N \ge 3$). Il periodo massimo è $300$, in $N = 150$, e il periodo è uguale a $3N$ solo per $N = 10$ e $N = 50$.
2. Poiché $F_{m+1} = F_m + F_{m-1} \equiv F_{m-1}$, l'identità di Cassini dà $F_{m-1}^2 \equiv (-1)^m$ modulo $F_m$. Allora $M^m = \left(\begin{smallmatrix} F_{m+1} & F_m \\ F_m & F_{m-1} \end{smallmatrix}\right) \equiv F_{m-1} I$, e $A^m = M^{2m} \equiv F_{m-1}^2 I \equiv (-1)^m I$. Per $m$ pari questa è $I$, quindi il periodo divide $m$; per $m$ dispari, $A^{2m} \equiv I$, quindi il periodo divide $2m$.
3. $F_{10} = 55$ dà $10$, $F_{11} = 89$ dà $22$, $F_{12} = 144$ dà $12$, $F_{13} = 233$ dà $26$ e $F_{14} = 377$ dà $14$. In ogni caso il periodo è $m$ oppure $2m$.
:::

::: solution exr:sst-lean
Per una matrice scritta come `!![a, b; c, d]`, il lemma `Matrix.det_fin_two_of` calcola il determinante. Il lemma `Matrix.mul_fin_two` moltiplica due matrici di questo tipo e `Matrix.one_fin_two` scrive l'identità nella stessa forma. `norm_num` conclude l'aritmetica e la differenza di due matrici esplicite viene calcolata voce per voce. Il file che segue compila con Mathlib con le sole importazioni indicate.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.LinearAlgebra.Matrix.Notation
import Mathlib.Tactic.FinCases
import Mathlib.Tactic.NormNum

/-- The matrix of the cat map. -/
def catA : Matrix (Fin 2) (Fin 2) ℤ := !![2, 1; 1, 1]

/-- The cat map preserves area: det A = 1. -/
theorem catA_det : catA.det = 1 := by
  rw [catA, Matrix.det_fin_two_of]
  norm_num

/-- A² = [[5, 3], [3, 2]]. -/
theorem catA_sq : catA * catA = !![5, 3; 3, 2] := by
  rw [catA, Matrix.mul_fin_two]
  norm_num

/-- det(A² - I) = -5, so f_A has five points of period dividing 2. -/
theorem catA_sq_sub_one_det : (catA * catA - 1).det = -5 := by
  rw [catA_sq, Matrix.one_fin_two]
  have : (!![5, 3; 3, 2] - !![1, 0; 0, 1] : Matrix (Fin 2) (Fin 2) ℤ) = !![4, 3; 3, 1] := by
    ext i j
    fin_cases i <;> fin_cases j <;> rfl
  rw [this, Matrix.det_fin_two_of]
  norm_num
```
:::
