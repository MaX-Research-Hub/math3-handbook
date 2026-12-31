---
title: Soluzioni
source: content/C8-classical-mechanics/11-perturbation-kam/solutions.md
source_hash: "c680526c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kam-opening
1. $\varphi = \varphi_0 + \nu t$ e $I' = \varepsilon\sin\varphi$. Quindi $I = I_0 + \frac\varepsilon\nu\bigl( \cos\varphi_0 - \cos(\varphi_0 + \nu t) \bigr)$ per $\nu \ne 0$, e la variazione è al più $2\varepsilon/\lvert\nu\rvert$ per ogni $t$. La stima $\varepsilon t$ è debole per $t$ grande.
2. Qui $\varphi_2$ è costante e anche $I_2' = \varepsilon\sin\varphi_2$ è costante. L'azione cresce in modo proporzionale a $t$, e la stima è ottimale per $\varphi_2 = \pi/2$. Il vettore delle frequenze $(1, 0)$ è risonante.
3. Scrivi la serie in potenze di $u = \varepsilon t$. Per la formula di Taylor in $u$, l'errore dopo la potenza $k$ è al più $u^{k + 1}/(k + 1)!$. Per $u = 1$ e $k = 6$ ottieni $1/5040$. Quindi sette termini bastano.
:::

::: answer chk:kam-averaging
1. La media di $\cos^2t$ è $\frac12$. Quindi $Y' = \frac12Y^2$ e $Y = 1/(1 - \tau/2)$. Questa soluzione esiste per $\tau < 2$, quindi ogni $T < 2$ è ammesso, con un intervallo limitato come $D$.
2. Il periodo rende $G(x, t) = \int_0^tg\,ds$ limitato. Per $f(t) = \cos(\ln(1 + t))$ la media su $[0, t]$ oscilla per sempre. Allora $x(T/\varepsilon) - x(0) = \varepsilon\int_0^{T/\varepsilon}f\,dt$ non ha limite per $\varepsilon \to 0$, e nessuna equazione mediata può darlo.
3. I massimi di $V$ si hanno per $\cos\psi = 2g\ell/(d\,\Omega)^2 = 2 \cdot 9.81 \cdot 0.2/9 \approx 0.436$. Quindi l'asta può inclinarsi fino a circa $64^\circ$.
:::

::: answer chk:kam-adiabatic
1. L'orbita nel piano di $q$ e $p$ è un rettangolo con lati $L$ e $2v$. Quindi $I = Lv/\pi$. Se $L$ diventa la metà, $v$ raddoppia e l'energia diventa quattro volte più grande.
2. Il bambino si muove due volte per ogni oscillazione. Il parametro non varia lentamente, perché la sua velocità di variazione è confrontabile con la frequenza dell'oscillazione.
:::

::: answer chk:kam-small-divisors
1. Gli indici sono $\pm(1, 0)$ e $\pm(1, -1)$, con i divisori $\pm1$ e $\pm(1 - \alpha)$. Quindi $S = -\sin\varphi_1 - \frac1{1 - \alpha}\sin(\varphi_1 - \varphi_2)$. Non esiste soluzione per $\alpha = 1$.
2. No. Per $z = (1, 1, -1)$ si ha $\langle z, \nu\rangle = 0$. Quindi $\nu$ è risonante.
3. Con $x_0 = A\cos s$ il secondo membro del primo ordine è $r_1 = 2\nu_1A\cos s + A\sin s$. Il termine con $\sin s$ persiste per ogni $\nu_1$, quindi l'algoritmo si interrompe. Infatti le soluzioni decrescono e nessuna è periodica.
:::

::: answer chk:kam-theorem
1. La prima matrice è $\operatorname{diag}(1, 0)$ con determinante $0$, quindi no. La seconda è $\operatorname{diag}(1, -1)$ con determinante $-1$, quindi sì.
2. Quelli in $D_0$ i cui vettori di frequenze soddisfano l'@eq:kam-diophantine con il $\gamma$ e il $\tau$ fissati. Gli altri tori sopravvivono qui solo perché non c'è perturbazione.
3. Sia $H_0'(I_*) \ne 0$. Per il teorema della funzione implicita e la compattezza della circonferenza, il livello $H = H_0(I_*)$ vicino a $I_*$ è una curva chiusa $I = I(\varphi)$ per $\varepsilon$ piccolo. Su di essa $\varphi' \ne 0$, quindi l'orbita percorre tutta la curva.
:::

::: answer chk:kam-standard-map
1. $(\pi/2, 0) \mapsto (\pi, \pi/2) \mapsto (3\pi/2, \pi/2) \mapsto (3\pi/2, 0)$. Per esempio, nell'ultimo passo si ha $\sin(3\pi/2) = -1$.
2. La ruota compie un giro completo tra un colpo e l'altro. Al momento del colpo si trova sempre all'angolo $\pi$, dove $\sin q = 0$.
3. La traccia è $2 - K = 2\cos\frac\pi2 = 0$, quindi $K = 2$.
:::

::: answer chk:kam-resonances
1. $z = (1, -1)$, per la risonanza $I_1 = I_2$. Allora $a = 1 + 1 = 2$ e $c = 1$, e la larghezza in $J$ è $4\sqrt{\varepsilon/2}$ a meno di $O(\varepsilon)$. Le azioni si muovono lungo $(1, -1)$ e $I_1 + I_2$ è costante.
2. Le risonanze sono in $p = 0$ e $p = 1$, tutte e due con $a = 1$ e $c = 1$. Le isole si toccano se $4\sqrt\varepsilon = 1$, quindi $\varepsilon = \frac1{16}$.
3. La matrice può essere indefinita. Per $H_0 = \frac12I_1^2 - \frac12I_2^2$ e $z = (1, 1)$ si ha $a = 1 - 1 = 0$.
:::

## Esercizi

::: solution exr:kam-mean-sin
Poiché $\sin^2t = \frac12 - \frac12\cos2t$, la media è $\frac12$. L'equazione mediata è $Y' = -\frac12Y$, quindi $Y(\varepsilon t) = e^{-\varepsilon t/2}$. La soluzione esatta è $x(t) = e^{-\varepsilon(t/2 - \frac14\sin2t)}$. Quindi $\lvert x - Y\rvert = e^{-\varepsilon t/2}\lvert e^{\frac\varepsilon4\sin2t} - 1\rvert \le e^{\varepsilon/4} - 1$, e questo è minore di $\varepsilon/2$ per $\varepsilon \le 1$.
:::

::: solution exr:kam-rotor-area
Da $p' = p + K\sin q$ e $q' = q + p + K\sin q$ la derivata in $(q, p)$ è
$$ \begin{pmatrix}1 + K\cos q & 1\\K\cos q & 1\end{pmatrix} , $$
e il suo determinante è $1$. L'applicazione è il taglio $(q, p) \mapsto (q, p + K\sin q)$, seguito dal taglio $(q, p) \mapsto (q + p, p)$. L'inversa li annulla nell'ordine opposto: $q = q' - p'$ e $p = p' - K\sin q$.
:::

::: solution exr:kam-fixed-points
Sul cilindro un punto fisso richiede $K\sin q = 0$ e $p' = p \in 2\pi\mathbb{Z}$. Quindi $q \in \{0, \pi\}$ e $p \in 2\pi\mathbb{Z}$. Il determinante è $1$ e gli autovalori risolvono $\lambda^2 - s\lambda + 1 = 0$, dove $s$ è la traccia. Per $q = 0$ si ha $s = 2 + K > 2$. Quindi $\lambda = 1 + \frac K2 \pm \sqrt{K + \frac{K^2}4}$ sono reali, positivi e diversi da $1$, e il punto è un punto di sella. Per $q = \pi$ si ha $s = 2 - K$ e $\lambda = 1 - \frac K2 \pm \sqrt{\frac{K^2}4 - K}$. Per $0 < K < 4$ gli autovalori non sono reali e hanno modulo $1$, quindi il punto è ellittico. Per $K > 4$ sono reali e negativi, con prodotto $1$, quindi il punto è un punto di sella. Per $K = 4$ c'è un autovalore doppio $-1$ e la matrice non è diagonalizzabile.
:::

::: solution exr:kam-accelerator
A $q = \pi/2$ il colpo aggiunge $2\pi$ a $p$. Quindi $p$ è un multiplo di $2\pi$ dopo ogni colpo, e $q$ non cambia sulla circonferenza. Dopo $j$ colpi l'orbita si trova in $(\pi/2, 2\pi j)$ e $p$ è illimitato. Una circonferenza invariante attorno al cilindro ne ha infinite copie, traslate di multipli di $2\pi$. Due di esse racchiuderebbero il punto iniziale e l'orbita rimarrebbe tra loro. Questa è una contraddizione.
:::

::: solution exr:kam-kapitza
*Enunciato 1.* Per l'@eq:kam-kapitza-w e l'@eq:kam-kapitza,
$$ w' = \phi'' + \frac{a\,\Omega}\ell\cos\Omega t\sin\phi + \frac a\ell\sin\Omega t\cos\phi\;\phi' = \frac g\ell\sin\phi + \frac a\ell\sin\Omega t\cos\phi\;\phi' , $$
poiché $d\,\Omega^2 = a\,\Omega$. Con $\phi' = w - \frac a\ell\sin\Omega t\sin\phi$ e $s = \Omega t$ ottieni l'@eq:kam-kapitza-system. La media di $\sin s$ è $0$ e quella di $\sin^2s$ è $\frac12$. Così il sistema mediato nel tempo lento $\tau = s/\Omega = t$ è
$$ \psi' = \bar w , \qquad \bar w' = \frac g\ell\sin\psi - \frac{a^2}{2\ell^2}\sin\psi\cos\psi = -V'(\psi) . $$
Le condizioni iniziali sono $\psi(0) = \phi(0)$ e $\bar w(0) = w(0) = \phi'(0)$, poiché $\sin0 = 0$. La funzione $\frac12\bar w^2 + V(\psi)$ è costante e $V$ è limitata, quindi $\lvert\bar w\rvert \le R_0$ per un certo $R_0$. Prendi $D = \mathbb{R} \times (-R_0 - 2, R_0 + 2)$ e $\rho = 1$. Su $D$ i secondi membri dell'@eq:kam-kapitza-system senza il fattore $1/\Omega$, e le loro derivate prime, sono limitati. Ora il @thm:kam-averaging con $\varepsilon = 1/\Omega$ dà l'enunciato per $0 \le s \le T\Omega$, quindi per $0 \le t \le T$.

*Enunciati 2 e 3.* Sia $c = \cos\psi$ e $W(c) = \frac g\ell c + \frac{a^2}{4\ell^2}(1 - c^2)$. Allora $V(\psi) = W(\cos\psi)$ e $W'(c) = \frac g\ell - \frac{a^2}{2\ell^2}c$ si annulla solo in $c_* = 2g\ell/a^2$. Quindi $W$ è strettamente crescente per $c < c_*$ e strettamente decrescente per $c > c_*$. Se $a^2 > 2g\ell$, allora $0 < c_* < 1$. Vicino a $\psi = 0$ si ha $c_* < \cos\psi \le 1$ e $V$ ha un minimo stretto dove $\cos\psi$ è massimo, cioè in $\psi = 0$. Al crescere di $\lvert\psi\rvert$, $V$ cresce finché $\cos\psi = c_*$ e poi decresce. Se $a^2 \le 2g\ell$, allora $c_* \ge 1$ e $W$ è strettamente crescente su $[-1, 1]$. Quindi $V$ ha un massimo stretto in $\psi = 0$.
:::

::: solution exr:kam-section-area
*L'enunciato 1* è l'@exr:kam-rotor-area.

*Enunciato 2.* Sia $g^t$ l'applicazione dallo stato al tempo $0$ a quello al tempo $t$, e sia $M(t) = Dg^t(x)$. Allora $M' = AM$ con
$$ A = \begin{pmatrix}H_{pq} & H_{pp}\\-H_{qq} & -H_{qp}\end{pmatrix} , $$
lungo la soluzione. La traccia di $A$ è $0$, quindi $(\det M)' = 0$ e $\det M(t) = \det M(0) = 1$. Per $t = T$ questo dà l'enunciato.

*Enunciato 3.* Poiché $\partial H/\partial p_2 > 0$, si può risolvere $H = E$ rispetto a $p_2$ su $q^2 = c$, e $(q^1, p_1)$ sono coordinate. Poiché $(q^2)' = \partial H/\partial p_2 \ne 0$, il tempo $\vartheta(x)$ di primo ritorno è liscio per il teorema della funzione implicita. L'applicazione di ritorno è $P(x) = g^{\vartheta(x)}(x)$. Per un vettore tangente $v$ della sezione,
$$ DP\,v = Dg^\vartheta v + d\vartheta(v)X_H . $$
Sia $\omega = dq^1 \wedge dp_1 + dq^2 \wedge dp_2$. Il numero $\omega(X_H, u)$ è $\pm dH(u)$, quindi è $0$ per ogni vettore $u$ tangente alla superficie $H = E$. I vettori $Dg^\vartheta v$, $Dg^\vartheta w$ e $X_H$ le sono tangenti. Quindi
$$ \omega(DP\,v, DP\,w) = \omega(Dg^\vartheta v, Dg^\vartheta w) = \omega(v, w) , $$
perché il flusso conserva $\omega$. Sulla sezione $dq^2 = 0$, quindi lì $\omega$ è $dq^1 \wedge dp_1$.
:::

::: solution exr:kam-homological
Vale $\cos\varphi_1\cos\varphi_2 = \frac12\cos(\varphi_1 + \varphi_2) + \frac12\cos(\varphi_1 - \varphi_2)$. Per $S = b\sin\langle z, \varphi\rangle$ il primo membro dell'@eq:kam-homological è $b\langle z, \nu\rangle\cos\langle z, \varphi\rangle$, mentre per $S = b\cos\langle z, \varphi\rangle$ è $-b\langle z, \nu\rangle\sin\langle z, \varphi\rangle$. Quindi
$$ S = -\frac{\sin(\varphi_1 + \varphi_2)}{2(1 + \sqrt2)} - \frac{\sin(\varphi_1 - \varphi_2)}{2(1 - \sqrt2)} + \frac{\cos(3\varphi_1 - 2\varphi_2)}{3 - 2\sqrt2} . $$
I coefficienti hanno circa i valori $0.21$, $1.21$ e $5.83$. L'ultimo è il più grande, perché $3 - 2\sqrt2 \approx 0.17$ è un divisore piccolo. Non esiste soluzione se $\nu_1 = -\nu_2$, $\nu_1 = \nu_2$ oppure $3\nu_1 = 2\nu_2$.
:::

::: solution exr:kam-golden
Le radici di $x^2 + x - 1$ sono $\alpha$ e $\alpha' = -1 - \alpha$, con $\alpha + \alpha' = -1$ e $\alpha\alpha' = -1$. Quindi
$$ (z_1 + z_2\alpha)(z_1 + z_2\alpha') = z_1^2 - z_1z_2 - z_2^2 . $$
Questo è un intero. Non è $0$ per $z \ne 0$, perché $\alpha$ e $\alpha'$ sono irrazionali. Quindi il suo valore assoluto è almeno $1$. Inoltre
$$ \lvert z_1 + z_2\alpha'\rvert \le \lvert z\rvert(1 + \lvert\alpha'\rvert) = \lvert z\rvert(2 + \alpha) = \lvert z\rvert\,\frac{3 + \sqrt5}2 . $$
Quindi $\lvert z_1 + z_2\alpha\rvert \ge \frac2{3 + \sqrt5}\cdot\frac1{\lvert z\rvert} = \frac{3 - \sqrt5}2\cdot\frac1{\lvert z\rvert}$. Per $z = (1, -1)$ si ha l'uguaglianza, poiché $1 - \alpha = (3 - \sqrt5)/2$. Quindi la costante è la migliore possibile.
:::

::: solution exr:kam-duffing
*La serie.* Con $s = \nu t$ l'equazione diventa $\nu^2x_{ss} + x + \varepsilon x^3 = 0$. L'ordine $0$ dà $x_0 = A\cos s$. L'ordine $1$ dà
$$ x_1'' + x_1 = -2\nu_1x_0'' - x_0^3 = 2\nu_1A\cos s - A^3\bigl( \tfrac34\cos s + \tfrac14\cos3s \bigr) . $$
Il termine con $\cos s$ si annulla per $\nu_1 = \frac38A^2$. L'equazione $x_1'' + x_1 = -\frac14A^3\cos3s$ ha soluzione $\frac1{32}A^3\cos3s$. Con $x_1(0) = x_1'(0) = 0$ ottieni $x_1 = \frac1{32}A^3(\cos3s - \cos s)$.

*Le stime.* L'energia $\frac12x'^2 + \frac12x^2 + \frac14\varepsilon x^4$ è costante, quindi
$$ x'^2 = (A^2 - x^2)\bigl( 1 + \tfrac12\varepsilon(A^2 + x^2) \bigr) . $$
Per $x = A\sin u$ ottieni $u'^2 = 1 + w$ con $w = \frac12\delta(1 + \sin^2u) \ge 0$. Un periodo corrisponde a un incremento di $u$ di $2\pi$. Quindi $2\pi/\nu = \int_0^{2\pi}(1 + w)^{-1/2}\,du$, e $1/\nu$ è la media di $(1 + w)^{-1/2}$ rispetto a $u$. Le medie di $\sin^2u$ e $\sin^4u$ sono $\frac12$ e $\frac38$. Quindi la media di $w$ è $\frac34\delta$ e quella di $w^2$ è $\frac14\delta^2(1 + 1 + \frac38) = \frac{19}{32}\delta^2$.

La funzione $(1 + w)^{-1/2}$ è convessa. Per la disuguaglianza di Jensen si ha $1/\nu \ge (1 + \frac34\delta)^{-1/2}$, quindi $\nu \le \sqrt{1 + \frac34\delta} \le 1 + \frac38\delta$. Per l'altra stima usa $(1 + w)^{-1/2} \le 1 - \frac12w + \frac38w^2$ per $w \ge 0$, per la formula di Taylor. Quindi
$$ \frac1\nu \le 1 - y , \qquad y = \tfrac38\delta - \tfrac{57}{256}\delta^2 . $$
Poiché $1/\nu > 0$, si ha $y < 1$, e $\nu \ge 1/(1 - y) \ge 1 + y$. Le due stime danno $\nu = 1 + \frac38\delta + O(\delta^2)$ per la frequenza esatta.
:::

::: solution exr:kam-rope
Per $q$ piccolo la funzione dell'@eq:kam-rope vale $-g\ell + \frac{p^2}{2\ell^2} + \frac12g\ell q^2$ a meno di termini di ordine superiore. La curva con energia $E$ sopra il punto più basso è un'ellisse con semiassi $\sqrt{2E/(g\ell)}$ e $\ell\sqrt{2E}$. La sua area è $2\pi E\sqrt{\ell/g}$, quindi $I = E\sqrt{\ell/g} = E/\nu$. Se $I$ è costante, allora $E \propto \ell^{-1/2}$. Da $E = \frac12g\ell q_{\max}^2$ ottieni $q_{\max}^2 \propto \ell^{-3/2}$, quindi $q_{\max} \propto \ell^{-3/4}$. Lo spostamento orizzontale $\ell q_{\max}$ è proporzionale a $\ell^{1/4}$ e cresce del fattore $1.19$ quando $\ell$ raddoppia.

La variazione deve essere lenta rispetto a un'oscillazione. Il periodo è $2\pi\sqrt{\ell/g}$, circa $2$ s per $\ell = 1$ m e $2.8$ s per $\ell = 2$ m. Nelle unità della tabella, l'unità di tempo è $\sqrt{\ell/g} \approx 0.32$ s, e $\varepsilon = 0.01$ dà $100$ unità, circa $32$ s. In questo tempo l'azione è cambiata di meno dell'1 per cento. Quindi un tempo di mezzo minuto va bene.
:::

::: solution exr:kam-averaging
*Una stima per una funzione di media $0$.* Sia $h(t)$ di periodo $2\pi$ e di media $0$, con $\lvert h\rvert \le M$. Allora $\lvert\int_0^th\rvert \le \pi M$ per ogni $t$. Infatti possiamo supporre $0 \le t \le 2\pi$. Per $t \le \pi$ la stima è immediata, mentre per $t > \pi$ l'integrale vale $-\int_t^{2\pi}h$.

Sia $g = f - \bar f$ e $G(x, t) = \int_0^tg(x, s)\,ds$. Allora $\lvert g\rvert \le 2B$ e $\lVert\partial_xg\rVert \le 2L$, e tutti e due hanno media $0$ in $t$. Quindi $\lvert G\rvert \le 2\pi B$ e $\lVert\partial_xG\rVert \le 2\pi L$.

*L'integrale lungo la media.* Sia $y(t) = Y(\varepsilon t)$, quindi $y' = \varepsilon\bar f(y)$. Da $\frac d{ds}G(y(s), s) = g(y(s), s) + \varepsilon\,\partial_xG\,\bar f(y(s))$ si ottiene per $0 \le t \le T/\varepsilon$
$$ \Bigl\lvert\int_0^tg(y(s), s)\,ds\Bigr\rvert \le 2\pi B + \varepsilon t \cdot 2\pi L \cdot B \le 2\pi B(1 + LT) . $$

*La differenza.* Finché $x(s)$ esiste e appartiene alla palla chiusa di raggio $\rho$ centrata in $y(s)$, questa palla è un sottoinsieme convesso di $D$ e vale $\lvert f(x, s) - f(y, s)\rvert \le L\lvert x - y\rvert$. Poiché $x' - y' = \varepsilon\bigl( f(x, t) - f(y, t) \bigr) + \varepsilon g(y, t)$ e $x(0) = y(0)$,
$$ \lvert x(t) - y(t)\rvert \le \varepsilon L\int_0^t\lvert x - y\rvert\,ds + 2\pi B(1 + LT)\varepsilon . $$
La disuguaglianza di Gronwall (@cor:dep-gronwall-affine) dà $\lvert x(t) - y(t)\rvert \le 2\pi B(1 + LT)e^{\varepsilon Lt}\varepsilon \le C\varepsilon < \rho$.

*La soluzione non esce.* Supponi che $\lvert x - y\rvert$ raggiunga il valore $\rho$ per la prima volta in un istante $t_1 \le T/\varepsilon$. Fino a $t_1$ la stima vale, quindi $\lvert x(t_1) - y(t_1)\rvert \le C\varepsilon < \rho$, una contraddizione. Quindi $x$ resta nell'unione delle palle chiuse centrate nei punti $y(t)$, $0 \le t \le T/\varepsilon$. Questo è un sottoinsieme compatto di $D$. Per il @thm:exu-blowup una soluzione che termina prima dell'istante $T/\varepsilon$ esce da ogni insieme compatto. Quindi $x$ esiste su $[0, T/\varepsilon]$ e lì vale la stima.
:::

::: solution exr:kam-adiabatic
Scrivi $I = \mathcal{I}(q, p, \tau)$ e $\varphi = \Phi(q, p, \tau)$, con l'inversa $q = Q(\varphi, I, \tau)$, $p = P(\varphi, I, \tau)$.

*Le equazioni.* Per $\tau$ congelato si ha $I' = 0$ e $\varphi' = \nu(I, \tau)$. Con $\tau = \varepsilon t$ compaiono i termini aggiuntivi $\varepsilon\,\partial_\tau\mathcal{I}$ e $\varepsilon\,\partial_\tau\Phi$. Quindi $I' = \varepsilon g(\varphi, I, \tau)$ e $\varphi' = \nu(I, \tau) + \varepsilon h(\varphi, I, \tau)$, dove $g$ e $h$ sono lisce e hanno periodo $2\pi$ in $\varphi$.

*La media di $g$ è $0$.* Deriva $\mathcal{I}(Q, P, \tau) = I$ rispetto a $\tau$. Si ottiene $g = -\mathcal{I}_qQ_\tau - \mathcal{I}_pP_\tau$. Il determinante jacobiano è $1$, quindi la matrice inversa ha $Q_\varphi = \mathcal{I}_p$ e $P_\varphi = -\mathcal{I}_q$. Quindi $g = P_\varphi Q_\tau - Q_\varphi P_\tau$. La condizione di area è $2\pi I = \int_0^{2\pi}PQ_\varphi\,d\varphi$ per ogni $\tau$. Deriva rispetto a $\tau$ e integra per parti:
$$ 0 = \int_0^{2\pi}(P_\tau Q_\varphi + PQ_{\varphi\tau})\,d\varphi = \int_0^{2\pi}(P_\tau Q_\varphi - P_\varphi Q_\tau)\,d\varphi = -\int_0^{2\pi}g\,d\varphi . $$

*Una variabile migliore.* Così $G(\varphi, I, \tau) = \int_0^\varphi g\,d\varphi$ ha periodo $2\pi$ in $\varphi$. Poni $J_* = I - \varepsilon G/\nu$. Poiché $I'$ e $\tau'$ sono $O(\varepsilon)$ e $\varphi' = \nu + O(\varepsilon)$,
$$ J_*' = \varepsilon g - \frac\varepsilon\nu\,g\,\nu + O(\varepsilon^2) = O(\varepsilon^2) . $$
Scegli $a < a'' < a'$ e $b' < b'' < b$. Sull'insieme compatto $a'' \le I \le b''$, $0 \le \tau \le 1$ esistono costanti tali che $\lvert J_*'\rvert \le C_1\varepsilon^2$ e $\lvert I - J_*\rvert \le C_2\varepsilon$. Quindi finché la soluzione resta in questo insieme e $t \le 1/\varepsilon$,
$$ \lvert I(t) - I(0)\rvert \le C_1\varepsilon^2t + 2C_2\varepsilon \le (C_1 + 2C_2)\varepsilon = C\varepsilon . $$
Scegli $\varepsilon_0$ con $C\varepsilon_0 < \min(a' - a'', b'' - b')$. Allora la soluzione non può raggiungere $I = a''$ né $I = b''$. Resta in un insieme compatto, quindi esiste fino al tempo $1/\varepsilon$ e lì vale la stima.
:::

::: solution exr:kam-diophantine-measure
Fissa $R > 0$ e sia $B_R$ la palla di raggio $R$ centrata in $0$. Per $\gamma > 0$ sia $E_\gamma$ l'insieme di tutti i $\nu \in B_R$ tali che $\lvert\langle z, \nu\rangle\rvert < \gamma\lvert z\rvert^{-\tau}$ per qualche $z \ne 0$.

Per un dato $z$ questi $\nu$ stanno in uno strato compreso tra due iperpiani paralleli. Il suo spessore è $2\gamma\lvert z\rvert^{-\tau}$ diviso per la lunghezza euclidea di $z$, quindi al massimo $2\gamma\lvert z\rvert^{-\tau - 1}$. La parte in $B_R$ sta in una scatola ruotata con gli altri lati pari a $2R$, e il suo volume è al massimo $2\gamma\lvert z\rvert^{-\tau - 1}(2R)^{n - 1}$.

Se $\lvert z\rvert = m$, allora qualche coordinata è $\pm m$ e le altre coordinate hanno al più $2m + 1 \le 3m$ valori. Quindi gli $z$ di questo tipo sono al più $2n\,3^{n - 1}m^{n - 1}$. La somma di tutti i volumi è al più
$$ C_R\,\gamma , \qquad C_R = 4n(6R)^{n - 1}\sum_{m = 1}^\infty m^{n - 2 - \tau} . $$
La somma converge, poiché $\tau > n - 1$. Una scatola ruotata di volume $v$ può essere coperta da un numero finito di scatole con i lati paralleli agli assi e di volume totale al più $2v$. Quindi $E_\gamma$ ha un ricoprimento numerabile di scatole con volume totale $2C_R\gamma$.

Un vettore in $B_R$ che non soddisfa l'@eq:kam-diophantine per nessun $\gamma$ appartiene a $E_\gamma$ per ogni $\gamma > 0$. Quindi l'insieme di questi vettori ha misura nulla (@rem:mult-measure-zero). L'insieme completo è l'unione per $R = 1, 2, 3, \dots$. Un'unione numerabile di insiemi di misura nulla ha misura nulla: ricopri l'insieme numero $k$ con scatole di volume totale $2^{-k}\eta$.
:::

::: solution exr:kam-resonance-pendulum
*Enunciato 1.* Le equazioni di Hamilton sono $\varphi' = \nu(I)$ e $I' = \varepsilon cz\sin\langle z, \varphi\rangle$. Quindi $I'$ ha direzione $z$ e $I = I_* + Jz$ resta sulla retta, con $J' = \varepsilon c\sin\psi$. Sia $G(J) = H_0(I_* + Jz)$. Allora $\psi' = \langle z, \nu(I_* + Jz)\rangle = G'(J)$. Queste sono le equazioni $\psi' = \partial\mathcal{K}/\partial J$ e $J' = -\partial\mathcal{K}/\partial\psi$ per $\mathcal{K} = G(J) + \varepsilon c\cos\psi$. Inoltre $G'(0) = \langle z, \nu(I_*)\rangle = 0$ e $G''(0) = a$, e la formula di Taylor dà l'@eq:kam-pendulum.

*Enunciato 2.* I punti con $J = 0$ e $\sin\psi = 0$ sono equilibri. Con $\cos\psi = \sigma = \pm1$ la parte lineare è $u' = aJ$, $J' = \varepsilon c\sigma u$ per la deviazione $u$ di $\psi$. Quindi $u'' = \varepsilon ac\sigma u$. Per $\sigma = -\operatorname{sign}(ac)$ questo è un oscillatore con frequenza $\sqrt{\varepsilon\lvert ac\rvert}$. Lì $\mathcal{K}$ ha un minimo o un massimo stretto, poiché $a$ e $-\varepsilon c\sigma$ hanno lo stesso segno. Quindi le orbite vicino a questo punto sono curve chiuse, ed è un centro. Per l'altro segno il punto è un punto di sella.

*Enunciato 3.* Possiamo supporre $a > 0$, altrimenti si prende $-\mathcal{K}$. La sella ha $c\cos\psi = \lvert c\rvert$ e $J = 0$. Il livello di $\mathcal{K}$ per esso è
$$ G(J) - G(0) = \varepsilon(\lvert c\rvert - c\cos\psi) =: u , \qquad 0 \le u \le 2\varepsilon\lvert c\rvert . $$
Intorno a $0$ la funzione $G$ è strettamente convessa con minimo in $J = 0$. Quindi per $\varepsilon$ piccolo ogni $u > 0$ corrisponde a un solo $J_+ > 0$ e a un solo $J_- < 0$ vicino a $0$. Da $G(J) - G(0) = \frac12aJ^2(1 + O(J))$ si ricava $J_\pm = \pm\sqrt{2u/a} + O(u)$. La larghezza $J_+ - J_-$ cresce con $u$. Il suo valore massimo è in $u = 2\varepsilon\lvert c\rvert$, sul centro, ed è $2\sqrt{4\varepsilon\lvert c\rvert/a} + O(\varepsilon) = 4\sqrt{\varepsilon\lvert c/a\rvert} + O(\varepsilon)$.
:::

::: solution exr:kam-kolmogorov
La funzione generatrice dà, con le derivate rispetto a $\varphi$,
$$ I = I' + \varepsilon\Bigl( \frac{\partial X}{\partial\varphi} + \xi + \frac{\partial\langle Y, I'\rangle}{\partial\varphi} \Bigr) , \qquad \varphi' = \varphi + \varepsilon Y(\varphi) . $$
Per $\varepsilon$ piccolo questa definisce un'applicazione simplettica vicina all'identità. Scrivi $\partial_\nu = \langle\nu, \partial/\partial\varphi\rangle$ e porta $I$ dentro $H$. A meno di $O(\varepsilon^2)$, per $I'$ limitata,
$$ H = \langle\nu, I'\rangle + \tfrac12\langle QI', I'\rangle + \varepsilon\bigl( \partial_\nu X + \langle\nu, \xi\rangle + A \bigr) + \varepsilon\Bigl\langle\partial_\nu Y + Q\Bigl( \frac{\partial X}{\partial\varphi} + \xi \Bigr) + B, \; I'\Bigr\rangle + \varepsilon R , $$
dove $R = \langle QI', \partial\langle Y, I'\rangle/\partial\varphi\rangle$ è quadratica in $I'$.

*Scelta di $X$.* Sia $\bar A$ la media di $A$. Risolvi $\partial_\nu X = -(A - \bar A)$. I coefficienti di Fourier di una funzione liscia decrescono più in fretta di ogni potenza di $\lvert z\rvert$. Quindi per la @prop:kam-homological esiste una soluzione. La stessa stima per derivate di ogni ordine mostra che $X$ è liscia.

*Scelta di $\xi$ e $Y$.* Serve $\partial_\nu Y = -Q(\partial X/\partial\varphi + \xi) - B$. Il primo membro ha media $0$. Quindi $\xi$ deve soddisfare
$$ \bar Q\xi = -\overline{Q\,\partial X/\partial\varphi} - \bar B , $$
dove le barre indicano le medie. Questa equazione ha soluzione perché $\bar Q$ è invertibile, ed è l'unico punto in cui questo serve. Allora $Y$ esiste ed è liscia come prima.

Ora $H = E' + \langle\nu, I'\rangle + \frac12\langle QI', I'\rangle + \varepsilon R + O(\varepsilon^2)$ con $E' = \varepsilon(\bar A + \langle\nu, \xi\rangle)$. Qui $Q$ e $R$ sono funzioni di $\varphi = \varphi' + O(\varepsilon)$. Se le scriviamo come funzioni di $\varphi'$, solo i termini quadratici in $I'$ cambiano all'ordine $\varepsilon$. Quindi la parte quadratica è $\frac12\langle Q'(\varphi')I', I'\rangle$ con $Q' = Q + O(\varepsilon)$, e i termini senza $I'$ e lineari in $I'$ sono $O(\varepsilon^2)$. Il passo si può ripetere, poiché $\bar Q'$ resta invertibile per $\varepsilon$ piccolo.
:::

::: solution exr:kam-poincare
(a) In coordinate canoniche $\{F, H\} = \sum_j(\partial_{\varphi_j}F\,\partial_{I_j}H - \partial_{I_j}F\,\partial_{\varphi_j}H)$. L'ordine $0$ dà $\langle\nu(I), \partial F_0/\partial\varphi\rangle = 0$. Quindi $F_0$ è costante lungo le orbite $\varphi + t\nu(I)$. Se $\nu(I)$ è non risonante, queste orbite sono dense nel toro (per la @prop:larn-weyl), e $\partial F_0/\partial\varphi = 0$ per questo $I$. L'applicazione $\nu$ è un diffeomorfismo locale e i vettori non risonanti sono densi. Quindi gli $I$ non risonanti sono densi in $D$ e per continuità $\partial F_0/\partial\varphi = 0$ dappertutto.

(b) L'ordine $1$ dà $\langle\nu, \partial F_1/\partial\varphi\rangle - \langle\partial F_0/\partial I, \partial H_1/\partial\varphi\rangle = 0$. Il coefficiente di Fourier con indice $z$ è $i\langle z, \nu\rangle f_z - i\langle z, \partial F_0/\partial I\rangle h_z = 0$.

(c) Sia $\nu(I)$ risonante, con $\langle z, \nu(I)\rangle = 0$ e $z \ne 0$. Per (b) e $h_z(I) \ne 0$ risulta anche $\langle z, \partial F_0/\partial I\rangle = 0$. Quindi i due vettori $\nu(I)$ e $\partial F_0/\partial I$ di $\mathbb{R}^2$ sono ortogonali allo stesso vettore $z \ne 0$ e sono linearmente dipendenti. Quindi $\det(\partial H_0/\partial I, \partial F_0/\partial I) = 0$ per ogni $I$ risonante. Questi sono densi per la @prop:larn-resonant-dense, quindi il determinante è $0$ su $D$. Poiché $F_0$ e $H_0$ dipendono solo da $I$, $dF_0$ e $dH_0$ sono dipendenti dappertutto. Quindi la serie $F$ non è un secondo integrale indipendente da $H$ per $\varepsilon \to 0$.

(d) Poni $H_1(\varphi) = \sum_{z \in \mathbb{Z}^2}e^{-\lvert z\rvert}\cos\langle z, \varphi\rangle$. I termini per $z$ e $-z$ sono uguali, quindi $h_z = e^{-\lvert z\rvert} > 0$. I coefficienti decrescono esponenzialmente, quindi la serie converge per $\varphi$ complesso con parte immaginaria piccola e $H_1$ è analitica.
:::

::: solution exr:kam-compute-rotor
La funzione `Rotor` in `examples/C8/kam` esegue i passaggi. Le figure sono la @fig:kam-rotor-small e la @fig:kam-rotor-large. Per $K = 0.5$ il valore massimo di $\lvert p\rvert$ è compreso tra $1.44$ e $1.47$. Una variazione iniziale di $10^{-9}$ cambia il punto dopo $40$ colpi di meno di $10^{-6}$. Per $K = 2$ il valore massimo di $\lvert p\rvert$ nella nostra esecuzione supera $50$. Dopo $40$ colpi le due orbite non hanno più nulla in comune e la loro distanza è maggiore di $1$. Quindi il tuo valore differirà dal nostro: gli errori di arrotondamento agiscono come una variazione della condizione iniziale. Quello che coincide è la figura nel suo complesso e il fatto che $p$ diventa grande.
:::

::: solution exr:kam-lean
Il teorema in Mathlib dà interi $m$ e $b$ con $0 < b \le N$ e $\lvert bx - m\rvert \le 1/(N + 1)$. Poni $a = -m$.

```lean
example (x : ℝ) (N : ℕ) (hN : 0 < N) :
    ∃ a b : ℤ, 0 < b ∧ b ≤ N ∧ |a + b * x| ≤ 1 / (N + 1) := by
  obtain ⟨m, b, hb, hbN, h⟩ := Real.exists_int_int_abs_mul_sub_le x hN
  refine ⟨-m, b, hb, hbN, ?_⟩
  have e : ((-m : ℤ) : ℝ) + b * x = b * x - m := by push_cast; ring
  rw [e]
  exact h
```
:::
