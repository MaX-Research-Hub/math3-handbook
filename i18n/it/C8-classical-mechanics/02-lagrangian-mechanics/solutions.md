---
title: Soluzioni
source: content/C8-classical-mechanics/02-lagrangian-mechanics/solutions.md
source_hash: "ad54c981"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lagm-opening
1. Ci sono $6$ coordinate e un'equazione, quindi la dimensione è $5$. Prendi la posizione del primo punto e il versore dal primo punto al secondo. Questo mostra che $Q = \mathbb{R}^3 \times S^2$.
2. Il gradiente $(2x, -2y)$ è $\mathbf{0}$ solo in $(0, 0)$. Questo punto appartiene a $g = 0$, quindi $0$ non è un valore regolare e la risposta è no. Non appartiene a $g = 1$, quindi $1$ è un valore regolare e la risposta è sì.
3. $\partial\mathbf{X}/\partial\theta = \ell(\cos\theta\cos\varphi, \cos\theta\sin\varphi, \sin\theta)$ e $\partial\mathbf{X}/\partial\varphi = \ell(-\sin\theta\sin\varphi, \sin\theta\cos\varphi, 0)$. I prodotti scalari con $\mathbf{X}$ sono $\ell^2(\cos\theta\sin\theta - \sin\theta\cos\theta) = 0$ e $0$. Il gradiente di $\lvert\mathbf{x}\rvert^2$ è $2\mathbf{X}$, quindi tutti e due i vettori sono tangenti alla sfera per l'@eq:lagm-tangent.
:::

::: answer chk:lagm-dalembert
1. L'accelerazione è tangente al piano, quindi $\mathbf{R}$ annulla la componente normale della gravità. Il suo modulo è $mg\cos\alpha$.
2. Nell'@eq:lagm-multiplier-system vale $\nabla g_1 = 2\mathbf{x}$ e $D^2g_1 = 2I$, quindi $(4\ell^2/m)\lambda = -2v^2$ e $\lambda = -mv^2/(2\ell^2)$. Allora $\mathbf{R} = 2\lambda\mathbf{x} = -(mv^2/\ell^2)\mathbf{x}$. È diretto verso il centro e ha modulo $mv^2/\ell$.
3. Il vettore orizzontale nel piano, perpendicolare alla direzione di massima pendenza. Il blocco potrebbe muoversi in quella direzione, anche se non lo fa.
:::

::: answer chk:lagm-equations
1. $L = \frac12 m(r'^2 + r^2\theta'^2) - U(r)$. Le equazioni sono $mr'' = mr\theta'^2 - U'(r)$ e $(mr^2\theta')' = 0$. La seconda esprime la conservazione del momento angolare.
2. $\partial L/\partial v^2 = \theta_2' + \theta_1'\cos\Delta$, con derivata $\theta_2'' + \theta_1''\cos\Delta - \theta_1'(\theta_1' - \theta_2')\sin\Delta$. Inoltre $\partial L/\partial\theta_2 = \theta_1'\theta_2'\sin\Delta - \sin\theta_2$. I prodotti $\theta_1'\theta_2'\sin\Delta$ si cancellano e resta $\theta_2'' + \cos\Delta\,\theta_1'' = \sin\Delta\,\theta_1'^2 - \sin\theta_2$.
3. La costante $m\ell^2\sin^2\theta\,\varphi'$ è $0$, quindi $\varphi' = 0$ purché $\sin\theta \ne 0$. Il pendolo oscilla in un piano verticale come il pendolo piano.
:::

::: answer chk:lagm-tq
1. $T = \frac12\sum g_{ij}v^iv^j$ con $T = \theta_1'^2 + \frac12\theta_2'^2 + \theta_1'\theta_2'\cos\Delta$. Quindi $g_{11} = 2$, $g_{12} = g_{21} = \cos\Delta$ e $g_{22} = 1$. Questa è la matrice @eq:lagm-double-matrix.
2. $W = 3v^2$ è invertibile esattamente dove $v \ne 0$. L'equazione di Lagrange è $\frac{d}{dt}v^3 = 0$. Quindi $q'^3$ è costante, $q'$ è costante e i moti sono quelli uniformi.
3. $x' = e^ss'$ dà $L = \frac12me^{2s}s'^2$. L'equazione è $(e^{2s}s')' = e^{2s}s'^2$, cioè $s'' + s'^2 = 0$. D'altra parte, $x'' = e^s(s'' + s'^2)$, quindi $x'' = 0$ dice la stessa cosa.
:::

::: answer chk:lagm-energy
1. $E = v(v + a(q)) - L = \frac12v^2 + U(q)$. Il termine lineare non compare.
2. $\partial L/\partial t = m\ell\ell'v^2 + mg\ell'\cos q = m\ell'(\ell v^2 + g\cos q)$, poiché il termine con $\ell''$ è $0$. Per l'@eq:lagm-energy-rate, $E$ cresce quando $\ell'(\ell v^2 + g\cos q) < 0$. La parentesi moltiplicata per $m$ è la tensione. Quindi $E$ cresce quando la mano accorcia un pendolo il cui filo è teso.
3. $E = v^2/\sqrt{1 + v^2} - \sqrt{1 + v^2} = -1/\sqrt{1 + v^2}$. La funzione $L$ non dipende da $t$, quindi $E$ è costante e anche $\lvert q'\rvert$ è costante. Una funzione continua con valore assoluto costante è costante.
:::

::: answer chk:lagm-rotating
1. Il punto è $\mathbf{y}(t) = A(t)^{-1}\mathbf{x}_0$. Si muove su una circonferenza attorno all'asse con velocità angolare $-\Omega$, quindi $\mathbf{y}' = -\boldsymbol{\Omega} \times \mathbf{y}$ e $\mathbf{y}'' = \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y})$. Il secondo membro dell'@eq:lagm-frame-equation è $m$ volte $2\,\boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y}) - \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{y})$, cioè lo stesso vettore. La forza di Coriolis è il doppio della forza centrifuga e punta verso l'asse.
2. Verso est, cioè verso destra. Con $y_2' > 0$ la prima equazione dell'@eq:lagm-foucault ha il termine $2\Omega\sin\beta\,y_2' > 0$.
3. Il piano ruota con velocità angolare $\Omega\sin\beta$, quindi $24/\sin\beta = 48$ ore e $\sin\beta = \frac12$. La latitudine è $30$ gradi, nord o sud.
:::

::: answer chk:lagm-magnetic
1. La traiettoria è un'elica. Nel piano la velocità è $3$ e $c = 2$, quindi il raggio è $\frac32$. La carica ruota in senso orario, vista dall'alto, e un giro richiede il tempo $\pi$. Lungo $z$ si muove con velocità $1$, quindi sale di $\pi$ a ogni giro.
2. $\operatorname{curl}\mathbf{A}_1 = (0, 0, -\partial(-By)/\partial y) = (0, 0, B)$. La differenza è $\mathbf{A}_1 - \mathbf{A} = (-By/2, -Bx/2, 0)$, quindi $\chi = -Bxy/2$.
3. Nella coordinata $\xi = x - ut$ il moto nel piano è una circonferenza, e deve avere raggio $0$. Quindi $\xi' = 0$ e $y' = 0$: la velocità nel piano è $(E_0/B, 0)$. Si può aggiungere qualsiasi velocità lungo $z$.
:::

::: answer chk:lagm-numerics
1. $2a_1 + ca_2 = (2r_1 - 2cr_2 + 2cr_2 - c^2r_1)/D = r_1$ e $ca_1 + a_2 = (cr_1 - c^2r_2 + 2r_2 - cr_1)/D = r_2$. Queste sono le equazioni @eq:lagm-double-equations.
2. $P_k = v_k = (q_{k+1} - q_k)/h$ e $G_k = 0$. Quindi $r_1 = (v_1 - v_0)/h = (q_2 - 2q_1 + q_0)/h^2$, la seconda differenza dei punti.
3. La distanza cresce di $6$ potenze di dieci nel tempo $20.5$. Da $10^{-16}$ a $10^{-2}$ ci sono $14$ potenze, quindi il tempo è $20.5 \cdot 14/6 \approx 48$.
:::

## Esercizi

::: solution exr:lagm-cart
Il pendolo si trova in $(x + \ell\sin q, -\ell\cos q)$ con velocità $(x' + \ell q'\cos q, \ell q'\sin q)$. Quindi
$$ L = \tfrac12(m_0 + m)x'^2 + m\ell x'q'\cos q + \tfrac12m\ell^2q'^2 + mg\ell\cos q . $$
L'equazione di Lagrange per $x$ è $\frac{d}{dt}\bigl( (m_0 + m)x' + m\ell q'\cos q \bigr) = 0$. Per $q$, i termini $\pm m\ell x'q'\sin q$ si cancellano e, dividendo per $m\ell$, ottieni $\ell q'' + x''\cos q + g\sin q = 0$. La costante è $(m_0 + m)x' + m\ell q'\cos q$, la quantità di moto orizzontale del carrello e della pallina. L'energia $T + U$ è anch'essa costante, per il @thm:lagm-energy.
:::

::: solution exr:lagm-torus
Identifica $S^1$ con la circonferenza unitaria con $\theta \mapsto \mathbf{u}(\theta) = (\sin\theta, -\cos\theta)$. L'applicazione è $(\mathbf{u}_1, \mathbf{u}_2) \mapsto (\ell\mathbf{u}_1, \ell\mathbf{u}_1 + \ell\mathbf{u}_2)$. La sua immagine appartiene a $Q$, poiché $\lvert\mathbf{x}_1\rvert = \ell$ e $\lvert\mathbf{x}_2 - \mathbf{x}_1\rvert = \ell$. L'applicazione $(\mathbf{x}_1, \mathbf{x}_2) \mapsto (\mathbf{x}_1/\ell, (\mathbf{x}_2 - \mathbf{x}_1)/\ell)$ manda $Q$ in $S^1 \times S^1$, e le due applicazioni sono inverse l'una dell'altra.

Tutte e due le applicazioni sono restrizioni di applicazioni lineari di $\mathbb{R}^4$. Gli insiemi $S^1 \times S^1$ e $Q$ sono sottovarietà regolari di $\mathbb{R}^4$, quindi tutte e due le restrizioni sono lisce.
:::

::: solution exr:lagm-parabola
La velocità è $(x', 2kxx')$, quindi $L = \frac12m(1 + 4k^2x^2)x'^2 - mgkx^2$. L'equazione di Lagrange è
$$ m(1 + 4k^2x^2)x'' + 8mk^2xx'^2 = 4mk^2xx'^2 - 2mgkx , $$
cioè $(1 + 4k^2x^2)x'' + 4k^2xx'^2 + 2gkx = 0$.
:::

::: solution exr:lagm-count
1. La dimensione è $3$: la posizione $(x, y)$ del centro dell'asta e l'angolo $\theta$ dell'asta con l'asse $x$.

2. La dimensione è $1$: la distanza con segno $r$ della perlina da un punto fisso del filo. L'angolo del filo è una funzione assegnata di $t$, quindi non è una coordinata, e il vincolo si muove.

3. Ci sono $9$ coordinate e $3$ equazioni, quindi la dimensione è $6$ quando i tre punti non sono allineati. I punti formano allora un corpo rigido, e $Q = \mathbb{R}^3 \times SO(3)$. Le coordinate sono la posizione del centro di massa e tre coordinate della rotazione. Per la rotazione possiamo prendere i due angoli della normale del triangolo e l'angolo di rotazione del triangolo nel proprio piano.
:::

::: solution exr:lagm-spherical
Sostituisci $\varphi' = \kappa/\sin^2\theta$ nell'@eq:lagm-spherical. Ottieni
$$ \theta'' = \frac{\kappa^2\cos\theta}{\sin^3\theta} - \frac{g}{\ell}\sin\theta = -V'(\theta) , $$
poiché la derivata di $\frac{\kappa^2}{2\sin^2\theta}$ è $-\kappa^2\cos\theta/\sin^3\theta$. Puoi dividere per $\sin\theta$, dato che $\kappa \ne 0$ garantisce $\sin\theta \ne 0$ lungo il moto.

Per $\theta = \theta_0$ costante la prima equazione dell'@eq:lagm-spherical dà $\cos\theta_0\,\varphi'^2 = g/\ell$. Quindi $\varphi' = \pm\sqrt{g/(\ell\cos\theta_0)}$ e ciò richiede $\cos\theta_0 > 0$, cioè $\theta_0 < \pi/2$. Il motivo è che l'asta tira nella propria direzione. La componente verticale di questa forza deve equilibrare il peso, quindi la pallina deve stare sotto il punto fisso.
:::

::: solution exr:lagm-atwood
Siano $y_1, y_2$ le profondità delle masse sotto la carrucola, con $y_1 + y_2 = \ell$. Poni $q = y_1$. Allora
$$ L = \tfrac12(m_1 + m_2)q'^2 + m_1gq + m_2g(\ell - q) , \qquad q'' = \frac{m_1 - m_2}{m_1 + m_2}\,g . $$
Per la tensione sia $g_1(y_1, y_2) = y_1 + y_2$ con $\nabla g_1 = (1, 1)$ e $D^2g_1 = 0$. La forza nota è $(m_1g, m_2g)$. Il sistema @eq:lagm-multiplier-system è $\bigl( \frac1{m_1} + \frac1{m_2} \bigr)\lambda = -2g$, quindi
$$ \lambda = -\frac{2m_1m_2g}{m_1 + m_2} . $$
La forza su ogni massa è $\lambda$ nella direzione della profondità, quindi è diretta verso l'alto. La tensione è $2m_1m_2g/(m_1 + m_2)$. Per masse uguali è $m_1g$.
:::

::: solution exr:lagm-gauge
Sia $\Lambda(q, v, t) = \partial f/\partial t + \sum_j(\partial f/\partial q^j)v^j$ il termine aggiunto. Allora $\partial\Lambda/\partial v^i = \partial f/\partial q^i$ e lungo una curva
$$ \frac{d}{dt}\frac{\partial\Lambda}{\partial v^i} = \frac{\partial^2f}{\partial t\,\partial q^i} + \sum_j\frac{\partial^2f}{\partial q^j\,\partial q^i}(q^j)' . $$
Dall'altra parte,
$$ \frac{\partial\Lambda}{\partial q^i} = \frac{\partial^2f}{\partial q^i\,\partial t} + \sum_j\frac{\partial^2f}{\partial q^i\,\partial q^j}(q^j)' . $$
Le derivate parziali miste di una funzione liscia non dipendono dall'ordine, quindi le due espressioni sono uguali per ogni curva. Le equazioni di Lagrange sono lineari in $L$, quindi $\tilde{L} = L + \Lambda$ ha le stesse equazioni di $L$.
:::

::: solution exr:lagm-hoop
Per l'@eq:lagm-hoop-potential,
$$ V'(q) = \sin q\Bigl( \frac{g}{R} - \Omega^2\cos q \Bigr) , \qquad V''(q) = \frac{g}{R}\cos q - \Omega^2\cos 2q . $$
*Gli equilibri.* $V'(q) = 0$ quando $\sin q = 0$ oppure $\cos q = g/(R\Omega^2)$. La prima dà $0$ e $\pi$. La seconda ha soluzioni diverse da $0$ esattamente quando $\Omega^2 > g/R$, e allora sono $\pm q_*$.

*Quelli instabili.* $V''(\pi) = -g/R - \Omega^2 < 0$ sempre, e $V''(0) = g/R - \Omega^2 < 0$ quando $\Omega^2 > g/R$. Per la parte 3 del @thm:phpl-energy questi equilibri sono punti di sella. Una sella ha un autovalore positivo, quindi le soluzioni si allontanano dall'equilibrio, che è instabile.

*Quelli stabili.* Sia $p$ un equilibrio in cui $V$ ha un minimo locale stretto. Allora $\frac12v^2 + V(q) - V(p)$ vale $0$ in $(p, 0)$ ed è positivo in tutti gli altri punti vicini a esso, ed è costante lungo ogni soluzione. Quindi è una funzione di Ljapunov, e $(p, 0)$ è stabile per il @thm:lyap-stability. Resta da trovare i minimi stretti.

In $\pm q_*$, con $C = \cos q_* = g/(R\Omega^2)$,
$$ V''(q_*) = \Omega^2C^2 - \Omega^2(2C^2 - 1) = \Omega^2(1 - C^2) = \Omega^2\sin^2q_* > 0 . $$
Quindi $V$ ha lì un minimo stretto, e l'equazione lineare in $q_*$ ha pulsazione $\sqrt{V''(q_*)} = \Omega\sin q_*$. In $0$, con $\Omega^2 < g/R$, si ha $V''(0) > 0$. Quando $\Omega^2 = g/R$, $V''(0) = 0$ e la derivata seconda non decide. Ma $\cos q + \frac12\sin^2q = 1 - \frac12(1 - \cos q)^2$, quindi
$$ V(q) - V(0) = \frac{g}{2R}(1 - \cos q)^2 , $$
che è positivo per $0 < \lvert q\rvert \le \pi$. Anche in questo caso il minimo è stretto.
:::

::: solution exr:lagm-lorentz
Scrivi $\mathbf{x} = (x_1, x_2, x_3)$. Allora $\partial L/\partial v_i = mv_i + eA_i$ e lungo una curva
$$ \frac{d}{dt}\frac{\partial L}{\partial v_i} = mx_i'' + e\frac{\partial A_i}{\partial t} + e\sum_j\frac{\partial A_i}{\partial x_j}x_j' , \qquad \frac{\partial L}{\partial x_i} = e\sum_j\frac{\partial A_j}{\partial x_i}x_j' - e\frac{\partial\phi}{\partial x_i} . $$
Quindi le equazioni di Lagrange sono
$$ mx_i'' = e\Bigl( -\frac{\partial\phi}{\partial x_i} - \frac{\partial A_i}{\partial t} \Bigr) + e\sum_jx_j'\Bigl( \frac{\partial A_j}{\partial x_i} - \frac{\partial A_i}{\partial x_j} \Bigr) . $$
La prima parentesi è la componente $E_i$ del campo elettrico. Per $i = 1$ la somma è
$$ x_2'\Bigl( \frac{\partial A_2}{\partial x_1} - \frac{\partial A_1}{\partial x_2} \Bigr) - x_3'\Bigl( \frac{\partial A_1}{\partial x_3} - \frac{\partial A_3}{\partial x_1} \Bigr) = x_2'B_3 - x_3'B_2 , $$
la prima componente di $\mathbf{x}' \times \mathbf{B}$. Le altre due si ottengono con una permutazione ciclica degli indici.
:::

::: solution exr:lagm-leave-sphere
Sia $\alpha$ l'angolo dalla sommità, quindi $\theta = \pi - \alpha$ nell'@eq:lagm-tension. Finché il punto si trova sulla sfera, si muove come un pendolo sferico. L'energia dà $\lvert\mathbf{x}'\rvert^2 = 2g\ell(1 - \cos\alpha)$. Allora
$$ \mathbf{R} = -m\bigl( 2g(1 - \cos\alpha) - g\cos\alpha \bigr)\frac{\mathbf{x}}{\ell} = mg(3\cos\alpha - 2)\frac{\mathbf{x}}{\ell} . $$
La sfera può spingere verso l'esterno, quindi perché il moto resti sulla sfera serve $3\cos\alpha \ge 2$. Il punto lascia la sfera quando $\cos\alpha = \frac23$, cioè a $48.19$ gradi dalla sommità. L'angolo non dipende da $m$, $g$ né da $\ell$.
:::

::: solution exr:lagm-coordinate-free
Sia $\tilde{v}^j = \sum_k(\partial\tilde{q}^j/\partial q^k)v^k$. Seguono due identità. Prima,
$$ \frac{\partial\tilde{v}^j}{\partial v^i} = \frac{\partial\tilde{q}^j}{\partial q^i} . $$
Seconda, lungo una curva
$$ \frac{d}{dt}\frac{\partial\tilde{q}^j}{\partial q^i} = \sum_k\frac{\partial^2\tilde{q}^j}{\partial q^k\,\partial q^i}(q^k)' = \frac{\partial\tilde{v}^j}{\partial q^i} \quad \text{in } v = q' . $$
La regola della catena per $L(q, v, t) = \tilde{L}(\tau(q), D\tau(q)v, t)$ dà
$$ \frac{\partial L}{\partial v^i} = \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{q}^j}{\partial q^i} , \qquad \frac{\partial L}{\partial q^i} = \sum_j\frac{\partial\tilde{L}}{\partial\tilde{q}^j}\frac{\partial\tilde{q}^j}{\partial q^i} + \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{v}^j}{\partial q^i} . $$
Deriva la prima formula lungo la curva e usa la seconda identità:
$$ \frac{d}{dt}\frac{\partial L}{\partial v^i} = \sum_j\Bigl( \frac{d}{dt}\frac{\partial\tilde{L}}{\partial\tilde{v}^j} \Bigr)\frac{\partial\tilde{q}^j}{\partial q^i} + \sum_j\frac{\partial\tilde{L}}{\partial\tilde{v}^j}\frac{\partial\tilde{v}^j}{\partial q^i} . $$
Sottrai $\partial L/\partial q^i$. Le somme con $\partial\tilde{v}^j/\partial q^i$ si cancellano e resta $\sum_j(\partial\tilde{q}^j/\partial q^i)\,\tilde{\mathcal{E}}_j$. Questa è l'@eq:lagm-covector. La matrice jacobiana di $\tau$ è invertibile, quindi tutti gli $\mathcal{E}_i$ si annullano esattamente quando tutti gli $\tilde{\mathcal{E}}_j$ si annullano.
:::

::: solution exr:lagm-rolling-disk
1. Le velocità ammissibili sono le combinazioni di
$$ X_1 = \frac{\partial}{\partial\varphi} , \qquad X_2 = r\cos\varphi\frac{\partial}{\partial x} + r\sin\varphi\frac{\partial}{\partial y} + \frac{\partial}{\partial\psi} . $$
I due campi sono indipendenti in ogni punto, quindi $\mathcal{D} = \operatorname{span}(X_1, X_2)$ è una distribuzione di rango $2$. La parentesi è
$$ X_3 = [X_1, X_2] = -r\sin\varphi\frac{\partial}{\partial x} + r\cos\varphi\frac{\partial}{\partial y} . $$
Non ha componente in $\partial/\partial\psi$ e nessuna in $\partial/\partial\varphi$, quindi appartiene a $\mathcal{D}$ solo se è nulla, e non è mai nulla. Quindi $\mathcal{D}$ non è involutiva e, per il @thm:frb-frobenius, non è integrabile.

2. I flussi di $X_1$ e $X_2$ sono moti ammissibili: il disco ruota sul posto, oppure rotola in avanti. Quindi $X_1f = 0$ e $X_2f = 0$ su $M$. Allora $X_3f = X_1(X_2f) - X_2(X_1f) = 0$. Allo stesso modo $X_4f = 0$ dato che
$$ X_4 = [X_1, X_3] = -r\cos\varphi\frac{\partial}{\partial x} - r\sin\varphi\frac{\partial}{\partial y} . $$
In ogni punto $X_1 = \partial/\partial\varphi$ e $X_2 + X_4 = \partial/\partial\psi$, e $X_3, X_4$ generano il piano di $\partial/\partial x$ e $\partial/\partial y$. Quindi i quattro campi generano lo spazio tangente, e $df = 0$. La varietà $M$ è connessa, quindi $f$ è costante. Gli stessi campi mostrano che nessuna equazione $f = c$ con $df \ne 0$ è preservata da tutti i moti ammissibili che vi iniziano. Altrimenti $X_1$ e $X_2$ sarebbero tangenti alla superficie $f = c$, e lo sarebbero anche le loro parentesi $X_3$ e $X_4$. Ma quattro vettori indipendenti non entrano negli spazi tangenti di dimensione $3$.
:::

::: solution exr:lagm-foucault
*Le equazioni.* A terra, con gli assi est, nord e verso l'alto, $\boldsymbol{\Omega} = \Omega(0, \cos\beta, \sin\beta)$. Le prime due componenti di $-2\,\boldsymbol{\Omega} \times \mathbf{y}'$ sono
$$ 2\Omega\sin\beta\,y_2' - 2\Omega\cos\beta\,y_3' , \qquad -2\Omega\sin\beta\,y_1' . $$
La pallina è su una sfera, quindi la sua altezza sopra il punto più basso è circa $(y_1^2 + y_2^2)/(2\ell)$. Quindi $y_3'$ è del secondo ordine nelle piccole quantità $y_1, y_2, y_1', y_2'$ e la trascuriamo. La tensione è $mg$ più termini del primo ordine. La sua componente orizzontale è $-mg\,y_i/\ell$ più termini del secondo ordine. Questo dà l'@eq:lagm-foucault.

*La soluzione.* Sia $\rho = \Omega\sin\beta$ e $z = y_1 + iy_2$. Le due equazioni sono $z'' + 2i\rho z' + \nu^2z = 0$. Poni $z = e^{-i\rho t}w$. Allora $z' = e^{-i\rho t}(w' - i\rho w)$ e $z'' = e^{-i\rho t}(w'' - 2i\rho w' - \rho^2w)$. I termini con $w'$ si cancellano, e
$$ w'' + \mu^2w = 0 , \qquad \mu = \sqrt{\nu^2 + \rho^2} , \qquad z = e^{-i\rho t}\bigl( c_1e^{i\mu t} + c_2e^{-i\mu t} \bigr) . $$
Il fattore $e^{-i\rho t}$ fa ruotare il piano con velocità angolare $-\rho = -\Omega\sin\beta$. Nel piano che ruota con esso, la pallina esegue il moto $w$, un'ellisse attorno all'origine con pulsazione $\mu$. Quando $w'(0)$ è un multiplo reale di $w(0)$, l'ellisse è un segmento e il pendolo oscilla in un piano che ruota con velocità angolare $-\Omega\sin\beta$. Se si parte da fermo, $w'(0) = i\rho w(0)$, e l'ellisse ha semiassi $\lvert w(0)\rvert$ e $\lvert w(0)\rvert\,\rho/\mu$. Per la Terra $\rho/\mu$ è così piccolo che l'ellisse sembra un segmento.
:::

::: solution exr:lagm-time-energy
$\partial L/\partial v = e^{\gamma t}v$ e $\partial L/\partial q = -e^{\gamma t}q$, quindi l'equazione è $q'' + \gamma q' + q = 0$, un oscillatore smorzato. La funzione energia è $E = e^{\gamma t}\bigl( \frac12v^2 + \frac12q^2 \bigr)$ e per il @thm:lagm-energy si ha $E' = -\partial L/\partial t = -\gamma L$.

Sia $E$ costante lungo un moto. Allora $L = 0$, quindi $q'^2 = q^2$ a ogni istante. Derivando ottieni $2q'q'' = 2qq'$, e con l'equazione ottieni $q'(-\gamma q' - 2q) = 0$. Se $q \ne 0$ a un certo istante, allora $q' = \pm q \ne 0$, quindi $\gamma q' = -2q$ e $\gamma = 2$. Ma $\gamma < 2$. Quindi $q = 0$ a ogni istante.

Infine, con $q'' = -\gamma q' - q$,
$$ \frac{d}{dt}\Bigl( \frac{\gamma}{2}e^{\gamma t}qq' \Bigr) = \frac{\gamma}{2}e^{\gamma t}\bigl( \gamma qq' + q'^2 + qq'' \bigr) = \frac{\gamma}{2}e^{\gamma t}(q'^2 - q^2) = \gamma L . $$
Quindi la derivata di $E + \frac{\gamma}{2}e^{\gamma t}qq'$ è $-\gamma L + \gamma L = 0$.
:::

::: solution exr:lagm-lagrange1788
1. Gli spostamenti consentiti dai vincoli sono i vettori $\mathbf{w} = (\delta\mathbf{x}_1, \dots, \delta\mathbf{x}_N) \in T_{\mathbf{x}}Q$. Il prodotto scalare in $\mathbb{R}^d$ è la somma dei prodotti scalari dei punti. Quindi la formula è $(m\mathbf{x}'' - \mathbf{F}) \cdot \mathbf{w} = 0$, che è l'@eq:lagm-dalembert.

2. Le derivate in $t$ e in $s$ commutano, quindi $(\delta\mathbf{x}_i)' = \delta(\mathbf{x}_i')$. La regola del prodotto dà
$$ \frac{d}{dt}\sum_im_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i = \sum_im_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i + \sum_im_i\mathbf{x}_i' \cdot \delta(\mathbf{x}_i') . $$
L'ultima somma è $\delta\bigl( \frac12\sum_im_i\lvert\mathbf{x}_i'\rvert^2 \bigr) = \delta T$.

3. Per la famiglia $q(t, s)$ sia $\delta q^k$ la derivata in $s$. Allora $\delta\mathbf{x} = \sum_k(\partial\mathbf{X}/\partial q^k)\,\delta q^k$ e, come nella dimostrazione della @prop:lagm-lagrange-equations, $\sum_im_i\mathbf{x}_i' \cdot \delta\mathbf{x}_i = \sum_k(\partial T/\partial v^k)\,\delta q^k$. Inoltre $\delta T = \sum_k\bigl( (\partial T/\partial q^k)\,\delta q^k + (\partial T/\partial v^k)(\delta q^k)' \bigr)$. Così la parte 2 diventa
$$ \sum_im_i\mathbf{x}_i'' \cdot \delta\mathbf{x}_i = \sum_k\Bigl( \frac{d}{dt}\frac{\partial T}{\partial v^k} - \frac{\partial T}{\partial q^k} \Bigr)\delta q^k . $$
Le forze danno $\sum_i\mathbf{F}_i \cdot \delta\mathbf{x}_i = -\delta U = -\sum_k(\partial U/\partial q^k)\,\delta q^k$. La formula di Lagrange afferma che i due membri sono uguali per ogni $\delta q$. I numeri $\delta q^k$ sono liberi a ogni istante, quindi per ogni $k$
$$ \frac{d}{dt}\frac{\partial T}{\partial v^k} - \frac{\partial T}{\partial q^k} + \frac{\partial U}{\partial q^k} = 0 . $$
Con $L = T - U$ e $\partial U/\partial v^k = 0$ queste sono le equazioni di Lagrange.
:::

::: solution exr:lagm-cycloid
1. La velocità è $a s'(1 + \cos s, \sin s)$, con quadrato della lunghezza $2a^2(1 + \cos s)s'^2 = 4a^2\cos^2(s/2)\,s'^2$. Questa è $\sigma'^2$ con $\sigma = 4a\sin(s/2)$. L'altezza è $y = 2a\sin^2(s/2) = \sigma^2/(8a)$. Quindi
$$ L = \tfrac12m\sigma'^2 - \frac{mg}{8a}\sigma^2 , \qquad \sigma'' = -\frac{g}{4a}\sigma . $$
Questo è un oscillatore armonico e ogni moto con $\lvert\sigma\rvert < 4a$ ha periodo $2\pi\sqrt{4a/g} = 4\pi\sqrt{a/g}$.

2. Considera la guancia destra $C(u) = \bigl( a(u - \sin u), a(3 + \cos u) \bigr)$. Parte dalla cuspide $C(0) = (0, 4a)$ e
$$ C'(u) = a(1 - \cos u, -\sin u) = 2a\sin(u/2)\bigl( \sin(u/2), -\cos(u/2) \bigr) . $$
La lunghezza dalla cuspide a $C(u)$ è $\int_0^u2a\sin(r/2)\,dr = 4a(1 - \cos(u/2))$. Quindi la parte libera del filo ha lunghezza $4a\cos(u/2)$, orientata secondo il versore tangente $\bigl( \sin(u/2), -\cos(u/2) \bigr)$. La pallina si trova in
$$ \begin{aligned} x &= a(u - \sin u) + 4a\cos(u/2)\sin(u/2) = a(u + \sin u) , \\ y &= a(3 + \cos u) - 4a\cos^2(u/2) = a(1 - \cos u) . \end{aligned} $$
Questa è la cicloide con $s = u$. L'altra guancia dà $s = -u$ per riflessione. La pallina si muove nella direzione $\bigl( \cos(u/2), \sin(u/2) \bigr)$, ortogonale al filo libero, per cui la tensione del filo è una reazione vincolare ideale. Il moto è quello della parte 1.
:::

::: solution exr:lagm-compute
Fai partire i due moti insieme, e fermati quando la lunghezza della differenza di $(\theta_1, \theta_2)$ supera $10^{-2}$. La funzione `SeparationTime` del pacchetto fa questo. I tempi sono

| passo $h$ | $0.01$ | $0.005$ | $0.001$ |
| --- | --- | --- | --- |
| da $(2.5, 2)$ | $20.55$ | $20.545$ | $20.542$ |
| da $(1, 1)$ | più di $40$ | più di $40$ | più di $40$ |

I tre valori della prima riga coincidono a meno di $0.01$, quindi il tempo non dipende dal passo. Da $(1, 1)$ l'energia è più bassa e la distanza cresce lentamente. Non raggiunge $10^{-2}$ fino a $t = 40$.
:::

::: solution exr:lagm-lean
La derivata di $v^2/2$ deriva dalla regola di derivazione delle potenze, mentre quella di $U(x)$ deriva dalla regola della catena. L'ultimo passo aggiunge $v \cdot (-U'(x)) + U'(x)\,v = 0$.

```lean
example (U U' x v : ℝ → ℝ) (hU : ∀ q, HasDerivAt U (U' q) q)
    (hx : ∀ t, HasDerivAt x (v t) t) (hv : ∀ t, HasDerivAt v (-U' (x t)) t) (t : ℝ) :
    HasDerivAt (fun s => v s ^ 2 / 2 + U (x s)) 0 t := by
  have hT := ((hv t).pow 2).div_const 2
  have hP := (hU (x t)).comp t (hx t)
  refine (hT.add hP).congr_deriv ?_
  push_cast
  ring
```
:::
