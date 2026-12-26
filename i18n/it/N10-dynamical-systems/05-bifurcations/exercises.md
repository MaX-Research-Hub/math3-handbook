---
title: Esercizi
source: content/N10-dynamical-systems/05-bifurcations/exercises.md
source_hash: "51f7f810"
translator: agent
reviewed_by: ""
---

::: exercise exr:bif-fold-flow {level=1}
Sia $x' = \mu - \cosh x$.

1. Trova gli equilibri per ogni $\mu$ e la loro stabilità.
2. Verifica le condizioni della @prop:foe-saddle-node in $(x, \mu) = (0, 1)$.
3. Disegna il diagramma di biforcazione nel piano $(\mu, x)$.
:::

::: exercise exr:bif-transcritical-flow {level=1}
Sia $x' = x(\mu - x)(1 + x)$.

1. Trova gli equilibri vicini a $0$ per $\mu$ piccolo e i loro autovalori.
2. Verifica le condizioni dell'@eq:bif-transcritical-test in $(0, 0)$ e confronta il ramo $q(\mu)$ e la sua pendenza con la @prop:bif-transcritical.
3. Quale equilibrio attira per $\mu < 0$ e quale per $\mu > 0$?
:::

::: exercise exr:bif-logistic-multiplier {level=1}
Per l'applicazione logistica $f_\mu(x) = \mu x(1 - x)$ con $\mu > 0$:

1. Trova i moltiplicatori dei punti fissi $0$ e $p_\mu = 1 - 1/\mu$.
2. Per quali $\mu$ ogni punto fisso attira?
3. Per quali valori di $\mu$ un moltiplicatore è uguale a $1$ o $-1$, e quale biforcazione di questo capitolo avviene lì?
:::

::: exercise exr:bif-brusselator {level=1}
Per il Brusselatore dell'@ex:bif-brusselator:

1. Verifica che $(A, B/A)$ sia l'unico equilibrio e calcola la traccia e il determinante di $J$ in questo punto.
2. Dimostra che gli autovalori attraversano l'asse immaginario in $B = 1 + A^2$, con $\alpha'(B_c) = \frac12$ e $\omega = A$.
3. Con $a = -(A^2 + 2)/(8A^2)$, trova il raggio previsto dal @thm:bif-hopf nelle coordinate $(X, Y)$ per $A = 1$ e $B = 2.03$.
:::

::: exercise exr:bif-normal-form-cubic {level=2}
1. Sia $f(x) = x + ax^2 + bx^3 + O(x^4)$. Dimostra che il cambiamento $x = y + cy^2$ dà $g(y) = y + ay^2 + by^3 + O(y^4)$ per ogni $c$, quindi i coefficienti di grado $2$ e $3$ non si possono cambiare in questo modo.
2. Per la famiglia $x \mapsto x + \mu + x^2 + x^3$, mostra che i punti fissi vicini a $0$ sono le soluzioni di $\mu = -x^2(1 + x)$.
3. Poni $y = x\sqrt{1 + x}$ per $x > -1$. Dimostra che i punti fissi diventano $\mu = -y^2$, i punti fissi della forma normale $y \mapsto y + \mu + y^2$, e che $y$ è crescente in $x$ vicino a $0$.
:::

::: exercise exr:bif-lyapunov-system {level=2}
Calcola il primo coefficiente di Ljapunov (@eq:bif-lyapunov-coefficient) di:

1. $x' = -y + x^2$, $y' = x + x^2$;
2. $u' = y$, $y' = -u - u^2 + uy$, dopo averlo ridotto alla forma dell'@eq:bif-hopf-coordinates.

Per il primo sistema, l'@alg:bif-lyapunov-coefficient dà $a = -0.25$ e nelle coordinate della sua funzione `Normal` lo spostamento dopo un giro a partire da $(0.01, 0)$ è circa $-1.56 \cdot 10^{-6}$. Confronta questo valore con l'@eq:bif-hopf-displacement.
:::

::: exercise exr:bif-flip-cubic {level=2}
Sia $f(x, \mu) = -(1 + \mu)x + x^3$.

1. Calcola $\lambda(\mu)$ e $c$ nell'@eq:bif-flip-coefficient. Da quale parte di $\mu = 0$ il @thm:bif-flip prevede un ciclo di periodo $2$, ed è attrattivo?
2. Trova il ciclo esattamente, risolvendo $f(x) = -x$.
3. Dimostra che il suo moltiplicatore è $(2\mu - 1)^2$ e confronta con l'@eq:bif-flip-multiplier. Per quali $\mu > 0$ il ciclo attira?
:::

::: exercise exr:bif-snic-integral {level=2}
Sia $\theta' = \mu - \sin^3\theta$ sulla circonferenza.

1. Dimostra che ci sono equilibri per $|\mu| \le 1$ e nessuno per $\mu > 1$, e che due equilibri si incontrano in $\theta = \pi/2$ quando $\mu = 1$.
2. Sviluppa $\sin^3\theta$ vicino a $\theta = \pi/2$ al secondo ordine.
3. Usando l'osservazione dopo la @prop:bif-snic-period, trova la costante $C$ tale che $T(\mu)\sqrt{\mu - 1} \to C$ per $\mu \to 1^+$.
:::

::: exercise exr:bif-henon-flip {level=2}
Per l'applicazione di Hénon $(x, y) \mapsto (1 - ax^2 + y, \, bx)$ con $0 < b < 1$ e $a > 0$, considera il punto fisso con $x > 0$ (@ex:bif-henon-fold).

1. Dimostra che il polinomio caratteristico della matrice jacobiana in un punto fisso $(x, bx)$ è $\lambda^2 + 2ax\lambda - b$.
2. Dimostra che $-1$ è un moltiplicatore se e solo se $x = (1 - b)/(2a)$, e che questo accade per $a_1 = \frac34 (1 - b)^2$.
3. Trova $a_1$, il punto fisso e il secondo moltiplicatore per $b = 0.3$.
:::

::: exercise exr:bif-delayed-logistic {level=2}
Per l'applicazione logistica con ritardo $(x, y) \mapsto (y, \mu y(1 - x))$ dell'@ex:bif-delayed-logistic:

1. Trova i moltiplicatori nel punto fisso $(0, 0)$. Per quali $\mu > 0$ attira?
2. Dimostra che i moltiplicatori in $(p, p)$ sono reali per $1 < \mu \le \frac54$ e che stanno in $(0, 1)$.
3. Trova l'argomento dei moltiplicatori per $\mu = 2$ e il loro modulo per $\mu = 2.1$.
:::

::: exercise exr:bif-subcritical-radii {level=2}
Per il modello dell'@eq:bif-subcritical-model:

1. Trova i raggi delle orbite periodiche per $-\frac14 < \mu < 0$ e per $\mu > 0$.
2. Decidi la stabilità di ciascuna, dal segno della derivata di $\mu r + r^3 - r^5$ rispetto a $r$.
3. Dimostra che questa derivata si annulla nella piega $\mu = -\frac14$, $r = 1/\sqrt2$.
:::

::: exercise exr:bif-ns-model {level=2}
Sia $f_\mu(z) = e^{i\theta_0} z (1 + \mu - |z|^2)$ su $\mathbb{C}$, con $\theta_0$ fisso.

1. Scrivi $f_\mu$ in coordinate polari.
2. Dimostra che per $0 < \mu \le \frac12$ la circonferenza $|z| = \sqrt\mu$ è invariante e che l'orbita di ogni $z$ con $0 < |z| < 1$ tende a questa circonferenza. Dimostra che per $-1 < \mu \le 0$ le orbite con $0 < |z| < \sqrt{1 + \mu}$ tendono a $0$.
3. Qual è il numero di rotazione di $f_\mu$ sulla circonferenza? Quando ha orbite periodiche?
:::

::: exercise exr:bif-pitchfork-theorem {level=3}
Sia $f(x, \mu)$ una famiglia di classe $C^5$ su $\mathbb{R}$ con $f(-x, \mu) = -f(x, \mu)$, e supponi che $f_x(0, 0) = 0$, $f_{x\mu}(0, 0) \ne 0$ e $f_{xxx}(0, 0) \ne 0$.

1. Dimostra che $h(x, \mu) = f(x, \mu)/x$ si prolunga a una funzione di classe $C^4$, pari in $x$, con $h(0, 0) = 0$, $h_\mu(0, 0) = f_{x\mu}(0, 0)$ e $h_{xx}(0, 0) = \frac13 f_{xxx}(0, 0)$.
2. Dimostra che vicino a $(0, 0)$ gli equilibri di $x' = f(x, \mu)$ diversi da $0$ stanno su una curva $\mu = m(x)$ con
$$ m(x) = -\frac{f_{xxx}(0, 0)}{6 f_{x\mu}(0, 0)} x^2 + O(x^4) . $$
3. Deduci che per $\mu$ da una parte di $0$ ci sono due equilibri $\pm x(\mu)$ oltre a $0$, con $x(\mu)^2 = -6 f_{x\mu} \mu / f_{xxx} \, (1 + o(1))$, e nessuno dall'altra parte. Dimostra che attraggono se $f_{xxx}(0, 0) < 0$.
4. Applica il risultato a $x' = \mu \sin x - x^3$.
:::

::: exercise exr:bif-hopf-average {level=3}
Sia $x' = -\omega y + f(x, y)$, $y' = \omega x + g(x, y)$, dove $f$ e $g$ sono polinomi cubici omogenei, $f = f_{30}x^3 + f_{21}x^2 y + f_{12}xy^2 + f_{03}y^3$ e analogamente per $g$.

1. Dimostra che in coordinate polari $r' = r^3 \Phi(\theta)$ e $\theta' = \omega + r^2 \Psi(\theta)$, con $\Phi(\theta) = \cos\theta \, f(\cos\theta, \sin\theta) + \sin\theta \, g(\cos\theta, \sin\theta)$.
2. Dimostra che l'applicazione di Poincaré del semiasse positivo $x$ è $P(r_0) = r_0 + \frac{r_0^3}{\omega} \int_0^{2\pi} \Phi(\theta) \, d\theta + O(r_0^5)$.
3. Calcola la media di $\Phi$ e mostra che è uguale a $\frac18 (3f_{30} + f_{12} + g_{21} + 3g_{03})$, che è l'@eq:bif-lyapunov-coefficient per questo sistema.
:::

::: exercise exr:bif-transcritical-maps {level=3}
1. Sia $f(x, \mu)$ una famiglia di classe $C^2$ di applicazioni di $\mathbb{R}$ con $f(0, \mu) = 0$, $f_x(0, 0) = 1$, $f_{x\mu}(0, 0) \ne 0$ e $f_{xx}(0, 0) \ne 0$. Usando la @prop:bif-transcritical, descrivi i punti fissi vicini a $0$ per $\mu$ piccolo e i loro moltiplicatori.
2. Applica il risultato a $f(x, \mu) = x e^{\mu - x}$. Trova esattamente il secondo punto fisso e il suo moltiplicatore.
3. Quale punto fisso attira per $\mu > 0$ piccolo?
:::

::: exercise exr:bif-homoclinic-period {level=3}
Sia $u' = \lambda_+ u$, $v' = \lambda_- v$ con $\lambda_- < 0 < \lambda_+$ la sella lineare.

1. Trova il tempo che la soluzione da $(\delta, 1)$ con $0 < \delta < 1$ impiega per raggiungere la retta $u = 1$, e il valore di $v$ in questo punto.
2. Un'orbita periodica vicina a un cappio omoclinico entra nel quadrato $[0, 1]^2$ in $(\delta, 1)$ con $\delta$ proporzionale a $\mu_c - \mu$, e passa fuori dal quadrato un tempo limitato. Deduci che il suo periodo è $-\ln(\mu_c - \mu)/\lambda_+ + O(1)$.
3. Confronta con i periodi nell'@ex:bif-homoclinic.
:::

::: exercise exr:bif-hopf-paper {level=4 source=marsden1976}
L'articolo di Hopf del 1942 è tradotto nel libro di Marsden e McCracken, con commenti. Leggi la traduzione ed enuncia il teorema di Hopf per una famiglia di campi vettoriali su $\mathbb{R}^n$ in cui una coppia di autovalori attraversa l'asse immaginario e gli altri restano nel semipiano sinistro. Spiega come la varietà centrale del @thm:stm-center-manifold lo riduce al @thm:bif-hopf, e che cosa suppone Hopf al posto di $a \ne 0$.
:::

::: exercise exr:bif-ns-proof {level=4 source=kuznetsov2004}
Seguendo [@kuznetsov2004, Sezioni 4.6 e 4.7], dimostra il @thm:bif-neimark-sacker nel caso supercritico. Mostra prima che la forma normale troncata ha una circonferenza invariante attrattiva. Poi mostra che una curva chiusa invariante sopravvive ai termini dell'ordine $4$, come punto fisso di una contrazione su uno spazio di curve $r = R(\varphi)$.
:::

::: exercise exr:bif-continuation {level=2 compute=true}
Usa l'@alg:bif-continuation sui punti fissi della famiglia quadratica $x \mapsto \mu - x^2$, partendo da $(x, \mu) = (0, 0)$ e procedendo in entrambe le direzioni.

1. Trova a mano la piega e il flip sul ramo $\mu = x^2 + x$.
2. Esegui il programma e confronta gli eventi che segnala con i tuoi valori.
3. Continua fino a $\mu = 1$ e trova i moltiplicatori dei due punti fissi per questo valore.
:::

::: exercise exr:bif-lean {level=2 lean=true}
Dimostra in Lean che per $\mu \ne 0$ i punti fissi di $x \mapsto \mu x(1 - x)$ in $\mathbb{R}$ sono $0$ e $1 - 1/\mu$: enuncia che $\mu x(1 - x) = x$ vale se e solo se $x = 0$ oppure $x = 1 - 1/\mu$, e dimostralo con `field_simp` e `ring`.
:::
