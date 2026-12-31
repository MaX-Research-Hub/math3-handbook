---
title: Soluzioni
source: content/C8-classical-mechanics/04-small-oscillations/solutions.md
source_hash: "3a8c234c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sosc-opening
1. Qui $U = \frac14(q^2 - 1)^2$ e $U' = q(q^2 - 1)$, quindi gli equilibri sono $0$, $1$ e $-1$. Vale $U'' = 3q^2 - 1$. In $\pm1$ vale $2$, quindi si tratta di minimi stretti e stabili. In $0$ vale $-1$, quindi $0$ è instabile per la @prop:sosc-maximum-unstable.
2. No. L'energia potenziale è costante sul tavolo, quindi il minimo non è stretto. Una piccola spinta dà $q = a + bt$ e la pallina lascia ogni intorno limitato. L'attrito la fermerebbe, ma un sistema naturale non ha attrito.
3. Qui $p = v$, quindi $V = qv$. L'equazione è $q'' = \sin q$, quindi $\dot{V} = v^2 + q\sin q$. Questa è positiva per $\lvert q\rvert < \pi$ e $(q, v) \ne (0, 0)$.
:::

::: answer chk:sosc-linearization
1. $T = \frac12m(1 + 4k^2x^2)x'^2$ e $U = mgkx^2$. Quindi $T_0 = m$ e $U_0 = 2mgk$, e la pulsazione è $\sqrt{U_0/T_0} = \sqrt{2gk}$.
2. Per l'@eq:sosc-congruence tutti e due i numeri sono moltiplicati per lo stesso fattore $J^2$ quando la coordinata cambia, quindi il rapporto $U_0/T_0$ resta lo stesso.
3. Niente. Qui $U_0 = 0$, e il @pit:sosc-flat dà un sistema stabile e uno instabile con questa $L_2$.
:::

::: answer chk:sosc-normal-modes
1. $(2 - \lambda)^2 - 1 = 0$ dà $\lambda_1 = 1$ con la forma $(1, -1)$ e $\lambda_2 = 3$ con la forma $(1, 1)$.
2. $q(t) = (a + bt)s_1 + A\cos(2t - \delta)\,s_2$ con numeri $a$, $b$, $A$, $\delta$. Il moto è periodico esattamente quando $b = 0$.
3. Le matrici sono simmetriche, quindi $s_j \cdot U_0s_k = s_k \cdot U_0s_j$. Il primo membro è $\lambda_k\,s_j \cdot T_0s_k$, e il secondo è $\lambda_j\,s_k \cdot T_0s_j = \lambda_j\,s_j \cdot T_0s_k$. Quindi $(\lambda_k - \lambda_j)\,s_j \cdot T_0s_k = 0$ e il primo fattore non è $0$.
:::

::: answer chk:sosc-examples
1. In secondi la pulsazione è $0.765367\sqrt{g/\ell}$. Quindi il periodo è $2\pi/(0.765367\sqrt{9.81}) \approx 2.62$ s.
2. No. La condizione iniziale $(A, A)$ è un multiplo della prima forma, quindi si muove solo il primo modo. Tutti e due i pendoli oscillano con ampiezza costante $A$ e la molla non si allunga mai.
3. $U_2 = \frac12k\sum(q_{j+1} - q_j)^2$ è $0$ solo se tutte le differenze sono $0$. Allora tutti i $q_j$ sono uguali a $q_0 = 0$. Quindi $U_0$ è definita positiva e tutte le radici sono positive.
:::

::: answer chk:sosc-rayleigh
1. $R(1, 1) = (2 + 1)/(2 + 1 + 1 + 1) = \frac35$, quindi $\nu_1 \le \sqrt{3/5} = 0.774597$. Il valore esatto è $0.765367$.
2. La nuova molla tra le masse $i$ e $j$ aggiunge $k'(q_i - q_j)^2$ a $q \cdot U_0q$. Questa forma è semidefinita positiva, quindi per la @prop:sosc-stiffer nessuna pulsazione diminuisce. Un modo con $q_i = q_j$ mantiene la sua pulsazione.
3. Nessuna. Con $q_1 = 0$ l'equazione è $(2 - r\lambda)(1 - \lambda) - 1 = r\lambda^2 - (2 + r)\lambda + 1 = 0$. Il primo membro vale $1$ in $\lambda = 0$, vale $-1$ in $\lambda = 1$ e vale $1$ in $\lambda = 1 + \frac2r = \frac{11}{3}$.
:::

::: answer chk:sosc-forced
1. $f_1 = \sqrt2$ e $f_2 = 0$. Quindi la sola risonanza è per $\Omega = 1$. Il secondo modo non sente la forza.
2. La prima forma è $s_1 = (1, 1, 1)/\sqrt{2 + r}$, quindi $f_1 = 1/\sqrt{2 + r}$. L'equazione $y_1'' = f_1\cos\Omega t$ dà $y_1 = -f_1\cos(\Omega t)/\Omega^2 + a + bt$. La risposta alla forza è un moto limitato di tutta la molecola per ogni $\Omega > 0$. La parte $a + bt$ deriva dalle condizioni iniziali.
3. Per l'@eq:sosc-amplitude l'ampiezza è $1/\sqrt{(1 - \Omega^2)^2 + 0.01\,\Omega^2}$. Per $\Omega = 1$ vale $10$. Vicino a $\Omega = 0$ è vicina a $1$.
:::

::: answer chk:sosc-parametric
1. Le soluzioni con condizioni iniziali $(1, 0)$ e $(0, 1)$ sono $\cos\nu t$ e $\sin(\nu t)/\nu$. Quindi
$$ M = \begin{pmatrix} \cos\nu\tau & \sin(\nu\tau)/\nu \\ -\nu\sin\nu\tau & \cos\nu\tau \end{pmatrix} , \qquad \det M = \cos^2\nu\tau + \sin^2\nu\tau = 1 . $$
2. Metà del periodo, $1.5$ s. Il coefficiente deve variare con pulsazione doppia di quella dell'oscillazione.
3. La stima è $\Omega = \sqrt{2g\ell}/d = \sqrt{2 \cdot 9.81 \cdot 0.2}/0.003 \approx 660$ radianti al secondo. Corrisponde a $660 \cdot 60/(2\pi) \approx 6300$ giri al minuto. Qui $d/\ell = 0.015$ è piccolo, quindi la condizione limite è una buona approssimazione per l'equazione lineare.
:::

## Esercizi

::: solution exr:sosc-two-masses
L'energia potenziale è $\frac12k\bigl( q_1^2 + (q_2 - q_1)^2 + q_2^2 \bigr)$. Quindi $T_0 = mI$ e $U_0 = k\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$. Con $\mu = m\lambda/k$ l'equazione è $(2 - \mu)^2 - 1 = 0$, quindi $\mu = 1$ oppure $\mu = 3$.

Le pulsazioni proprie sono $\sqrt{k/m}$ con forma $(1, 1)$ e $\sqrt{3k/m}$ con forma $(1, -1)$. Nel primo modo la molla centrale mantiene la sua lunghezza. Nel secondo le masse si muovono l'una contro l'altra.
:::

::: solution exr:sosc-free-chain
Questo è l'@ex:sosc-co2 con $r = 1$. In unità di $k/m$ le radici sono $0$, $1$ e $1 + 2 = 3$. Le forme sono $(1, 1, 1)$, $(1, 0, -1)$ e $(1, -2, 1)$.

Verifica dell'ultima: $U_0(1, -2, 1) = (3, -6, 3) = 3\,(1, -2, 1)$. Il modo nullo è $(1, 1, 1)$, un moto di tutta la catena lungo la retta.
:::

::: solution exr:sosc-peak
Per l'@eq:sosc-amplitude l'ampiezza è $1/\sqrt{(1 - \Omega^2)^2 + 0.01\,\Omega^2}$. Si ottiene

| $\Omega$ | $0.9$ | $1$ | $1.1$ | $2$ |
| --- | --- | --- | --- | --- |
| ampiezza | $4.76$ | $10$ | $4.22$ | $0.333$ |

L'ampiezza massima si ha per $\Omega = \sqrt{1 - 0.005} = 0.997497$. Lì $(1 - \Omega^2)^2 = 0.000025$ e $0.01\,\Omega^2 = 0.00995$, quindi l'ampiezza è $1/\sqrt{0.009975} = 10.0125$. Il picco è un po' a sinistra di $1$ e un po' più alto di $10$.
:::

::: solution exr:sosc-well
$U = \frac12q^2 + \frac1q$ e $U' = q - \frac{1}{q^2}$, che è $0$ per $q > 0$ soltanto in $q = 1$. Lì $U'' = 1 + \frac{2}{q^3} = 3 > 0$. Quindi $1$ è un minimo stretto, ed è stabile per il @thm:sosc-lagrange-dirichlet. Con $T_0 = 1$ e $U_0 = 3$ la pulsazione è $\sqrt3$.
:::

::: solution exr:sosc-equilibria
Una curva costante $q(t) = p$ ha $q' = 0$ e $q'' = 0$. Allora il primo membro dell'@eq:lagm-natural-equations è $0$. Quindi la curva è un moto esattamente quando $\partial U/\partial q^i(p) = 0$ per ogni $i$, cioè quando $dU(p) = 0$.

In una carta il campo è $Z(q, v) = (v, a(q, v))$, dove $a(q, v)$ è la soluzione dell'@eq:lagm-natural-equations per le accelerazioni. Se $Z(q, v) = 0$, allora $v = 0$ e $a(q, 0) = 0$. Per $v = 0$ le equazioni dicono $\sum_jg_{ij}(q)\,a^j(q, 0) = -\partial U/\partial q^i(q)$. La matrice $(g_{ij})$ è invertibile, quindi $a(q, 0) = 0$ esattamente quando $dU(q) = 0$.
:::

::: solution exr:sosc-double
Vicino a $(0, 0)$ poni $\cos\Delta = 1$ e $\sin\theta_i = \theta_i$ e trascura i termini con $\sin\Delta\,\theta_i'^2$, che sono del terzo ordine. Le equazioni diventano $2\theta_1'' + \theta_2'' = -2\theta_1$ e $\theta_1'' + \theta_2'' = -\theta_2$. Queste sono le matrici dell'@eq:sosc-double-matrices, e $\lambda^2 - 4\lambda + 2 = 0$ dà $\nu^2 = 2 \mp \sqrt2$.

In $(0, \pi)$ poni $\theta_2 = \pi + \phi$. Ora $\cos\Delta = -1$ e $\sin\theta_2 = -\phi$ al primo ordine. Le equazioni diventano $2\theta_1'' - \phi'' = -2\theta_1$ e $-\theta_1'' + \phi'' = \phi$, quindi
$$ T_0 = \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 2 & 0 \\ 0 & -1 \end{pmatrix} , \qquad \det(U_0 - \lambda T_0) = (2 - 2\lambda)(-1 - \lambda) - \lambda^2 = \lambda^2 - 2 . $$
Le radici sono $\lambda = \pm\sqrt2$. Per $s = (u, w)$ la seconda riga dà $-w = \lambda(w - u)$, quindi $w/u = \lambda/(1 + \lambda)$. Questo vale $2 - \sqrt2$ per $\sqrt2$ e $2 + \sqrt2$ per $-\sqrt2$.

Sia $\kappa = 2^{1/4}$. Ogni moto del sistema linearizzato è $A\cos(\kappa t - \delta)\,(1, 2 - \sqrt2) + (ae^{\kappa t} + be^{-\kappa t})\,(1, 2 + \sqrt2)$. Un modo è un'oscillazione. L'altra parte cresce per ogni condizione iniziale con $a \ne 0$.
:::

::: solution exr:sosc-beat-period
L'ampiezza del primo pendolo al tempo $t$ è $A\lvert\cos\frac12(\nu_2 - \nu_1)t\rvert$. Un cambio di segno del fattore lento non modifica l'escursione del pendolo. La funzione $\lvert\cos x\rvert$ ha periodo $\pi$, quindi l'ampiezza ha periodo $T$ con $\frac12(\nu_2 - \nu_1)T = \pi$, cioè $T = 2\pi/(\nu_2 - \nu_1)$. Lo stesso vale per $\lvert\sin x\rvert$ e per il secondo pendolo.

Poiché $\nu_2^2 - \nu_1^2 = 2\eta$, si ha $\nu_2 - \nu_1 = 2\eta/(\nu_1 + \nu_2)$. Quindi $T = \pi(\nu_1 + \nu_2)/\eta$. Per $\eta \to 0$, $\nu_2$ tende a $\nu_1 = \sqrt{g/\ell}$ e il rapporto tra $T$ e $2\pi\sqrt{g/\ell}/\eta$ tende a $1$. Per $g/\ell = 1$ e $\eta = 0.1$ i due valori sono $65.83$ e $62.83$.
:::

::: solution exr:sosc-co2-modes
Per $s = (u_1, u_2, u_3)$ le equazioni $U_0s = \lambda T_0s$ sono
$$ (1 - \lambda)u_1 = u_2 , \qquad (2 - r\lambda)u_2 = u_1 + u_3 , \qquad (1 - \lambda)u_3 = u_2 . $$
La prima e la terza danno $(1 - \lambda)(u_1 - u_3) = 0$.

Se $\lambda = 1$, allora $u_2 = 0$ e $u_3 = -u_1$. Questa è la forma $(1, 0, -1)$.

Se $\lambda \ne 1$, allora $u_1 = u_3$ e non è $0$, altrimenti $s = 0$. Prendi $u_1 = 1$. Allora $u_2 = 1 - \lambda$ e $(2 - r\lambda)(1 - \lambda) = 2$, cioè $\lambda(r\lambda - r - 2) = 0$. La radice $\lambda = 0$ ha forma $(1, 1, 1)$ e $\lambda = 1 + \frac2r$ ha forma $(1, -\frac2r, 1)$.

Quando $r \to \infty$, i primi due modi restano quelli che sono. La terza radice tende a $1$ e la sua forma a $(1, 0, 1)$. Così l'atomo pesante centrale resta fermo, e ogni atomo esterno oscilla sulla sua molla come contro un muro, con pulsazione $1$.
:::

::: solution exr:sosc-stiffer
1. Sia $R'$ il quoziente per $(T_0, U_0')$. Per ogni $x \ne 0$ si ha $x \cdot U_0'x \ge x \cdot U_0x$, quindi $R'(x) \ge R(x)$. Allora per ogni sottospazio $S$ il massimo di $R'$ su $S$ è almeno il massimo di $R$ su $S$. Prendi il minimo su tutti gli $S$ di dimensione $k$. Per l'@eq:sosc-minmax, $\lambda_k' \ge \lambda_k$.

2. La matrice $T_0'$ è definita positiva, essendo la somma di una matrice definita positiva e di una semidefinita positiva. Per $x \ne 0$ si ha $x \cdot T_0'x \ge x \cdot T_0x > 0$ e $x \cdot U_0x \ge 0$, quindi $R'(x) \le R(x)$. Ancora, l'@eq:sosc-minmax dà $\lambda_k' \le \lambda_k$.

Per l'esempio prendi $U_0 = -1$, $T_0 = 1$ e $T_0' = 2$. Allora $\lambda_1 = -1$ e $\lambda_1' = -\frac12 > \lambda_1$.
:::

::: solution exr:sosc-two-forms
Siano $e = (e_1, e_2)$ e $f = (f_1, f_2)$ una base in cui tutte e due le forme sono diagonali. Le matrici delle forme sono $\frac12\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ e $\frac12\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$. Diagonale significa che i prodotti di $e$ e $f$ in tutte e due le forme sono $0$:
$$ e_1f_1 - e_2f_2 = 0 , \qquad e_2f_1 + e_1f_2 = 0 . $$
Queste sono due equazioni lineari in $(f_1, f_2)$ con determinante $e_1^2 + e_2^2 > 0$. Quindi $f = 0$, il che non è possibile per un vettore di base. Nessuna delle due forme è definita positiva, quindi il @thm:sosc-normal-modes non si applica.
:::

::: solution exr:sosc-normal-modes
La matrice $T_0$ è definita positiva, quindi $T_0 = CC^{\mathsf T}$ con una matrice invertibile $C$. La matrice $A = C^{-1}U_0C^{-\mathsf T}$ è simmetrica, poiché lo è $U_0$. Per il @thm:spectral-real esistono autovalori reali $\lambda_1 \le \dots \le \lambda_n$ e una base ortonormale $x_1, \dots, x_n$ con $Ax_k = \lambda_kx_k$. Poni $s_k = C^{-\mathsf T}x_k$. Queste colonne formano una base, poiché $C^{-\mathsf T}$ è invertibile.

Verifichiamo l'@eq:sosc-orthogonal. Intanto $s_j \cdot T_0s_k = (C^{\mathsf T}s_j) \cdot (C^{\mathsf T}s_k) = x_j \cdot x_k$, che vale $1$ per $j = k$ e $0$ altrimenti. Inoltre $U_0 = CAC^{\mathsf T}$, quindi $U_0s_k = CAx_k = \lambda_kCx_k = \lambda_kCC^{\mathsf T}s_k = \lambda_kT_0s_k$.

Le radici: $U_0 - \lambda T_0 = C(A - \lambda I)C^{\mathsf T}$, quindi $\det(U_0 - \lambda T_0) = (\det C)^2\det(A - \lambda I)$. Gli zeri del primo membro sono gli autovalori di $A$ con le loro molteplicità.

Sia $q = \sum_ky_ks_k$. Allora $q' \cdot T_0q' = \sum_{j,k}y_j'y_k'\,s_j \cdot T_0s_k = \sum_k(y_k')^2$, e $q \cdot U_0q = \sum_{j,k}y_jy_k\lambda_k\,s_j \cdot T_0s_k = \sum_k\lambda_ky_k^2$. Questa è l'@eq:sosc-diagonal. L'equazione $T_0q'' + U_0q = 0$ diventa $\sum_k(y_k'' + \lambda_ky_k)\,T_0s_k = 0$. Le colonne $T_0s_k$ sono linearmente indipendenti, quindi ogni parentesi è $0$.

Se $U_0$ è definita positiva, allora $\lambda_k = s_k \cdot U_0s_k > 0$.
:::

::: solution exr:sosc-lagrange-dirichlet
Scegli una carta attorno a $p$ e un intorno aperto $W$ di $p$ nel suo dominio tale che $U(q) > U(p)$ per ogni $q \in W$, $q \ne p$. Esiste poiché $p$ è un minimo locale stretto. Per la @prop:sosc-equilibria il punto $(p, 0)$ è un equilibrio di $Z$, poiché un minimo locale è un punto critico. Sull'insieme aperto $W \times \mathbb{R}^n$ poni $V = E - U(p)$, come nell'@eq:sosc-lyapunov. Verifichiamo le due condizioni della @def:lyap-function.

1. $V(p, 0) = 0$. Sia $(q, v) \ne (p, 0)$. Se $q \ne p$, allora $U(q) - U(p) > 0$ e $T \ge 0$. Se $q = p$, allora $v \ne 0$ e $T(p, v) > 0$, poiché l'energia cinetica è definita positiva. Quindi $V(q, v) > 0$.
2. L'energia è costante lungo ogni moto (@thm:lagm-energy), quindi $\dot{V} = 0 \le 0$.

Quindi $V$ è una funzione di Ljapunov in $(p, 0)$ e per il @thm:lyap-stability l'equilibrio è stabile.

Il minimo stretto è usato nella condizione 1. Se $U(q) = U(p)$ per punti $q \ne p$ vicini quanto si vuole a $p$, allora $V(q, 0) = 0$ lì e la condizione non è soddisfatta. Un intorno è sufficiente, poiché la definizione di funzione di Ljapunov richiede un insieme aperto attorno all'equilibrio e non tutto lo spazio. Il teorema garantisce allora che un moto con condizione iniziale vicina a $(p, 0)$ resti in una piccola palla per ogni $t \ge 0$.
:::

::: solution exr:sosc-chain
Sia $\theta = j\pi/(n + 1)$ e $u_i = \sin i\theta$ per $i = 0, \dots, n + 1$. Allora $u_0 = 0$ e $u_{n+1} = \sin j\pi = 0$, come richiedono gli estremi fissi. Per $1 \le i \le n$ la formula $\sin(i - 1)\theta + \sin(i + 1)\theta = 2\cos\theta\sin i\theta$ dà
$$ k(-u_{i-1} + 2u_i - u_{i+1}) = 2k(1 - \cos\theta)\,u_i = 4k\sin^2\tfrac{\theta}{2}\;u_i . $$
Quindi la colonna $s = (u_1, \dots, u_n)$ soddisfa $U_0s = \lambda\,ms$ con $\lambda = 4\frac km\sin^2\frac{\theta}{2}$. Non è $0$, poiché $u_1 = \sin\theta > 0$ per $0 < \theta < \pi$. La radice quadrata di $\lambda$ è l'@eq:sosc-chain-frequencies.

Per $j = 1, \dots, n$ gli angoli $\theta/2$ sono distinti e appartengono a $(0, \frac{\pi}{2})$, dove il seno cresce. Abbiamo quindi $n$ radici distinte. Il polinomio @eq:sosc-secular ha grado $n$, quindi queste sono tutte.

Due forme appartengono a radici diverse, quindi $s_j \cdot T_0s_k = 0$ per $j \ne k$, per la terza domanda del @chk:sosc-normal-modes. Qui $T_0 = mI$, quindi $s_j \cdot s_k = 0$.
:::

::: solution exr:sosc-interlace
Scegli una base di $H$. In essa le restrizioni di $T_2$ e $U_2$ hanno matrici simmetriche di dimensione $n - 1$, e la prima è definita positiva. Quindi valgono il @thm:sosc-normal-modes e la @prop:sosc-minmax su $H$, e il quoziente lì è la restrizione di $R$. Siano $s_1', \dots, s_{n-1}' \in H$ le forme su $H$.

La prima formula su $H$ dice che $\lambda_k'$ è il minimo di $\max_SR$ sugli $S \subseteq H$ di dimensione $k$. Questi sono alcuni degli sottospazi di $\mathbb{R}^n$ di dimensione $k$, quindi $\lambda_k' \ge \lambda_k$. La seconda formula su $H$ ha sottospazi di dimensione $(n - 1) - k + 1 = n - k$. Quindi $\lambda_k'$ è il massimo di $\min_SR$ sugli $S \subseteq H$ di dimensione $n - k$. Su tutti gli $S \subseteq \mathbb{R}^n$ di dimensione $n - k = n - (k + 1) + 1$ il massimo è $\lambda_{k+1}$. Quindi $\lambda_k' \le \lambda_{k+1}$.

Sia $s_k \in H$. Da $U_0s_k = \lambda_kT_0s_k$ si ricava $h \cdot U_0s_k = \lambda_k\,h \cdot T_0s_k$ per ogni $h \in H$. Questa è l'equazione di un modo per le forme ristrette, con forma $s_k$ e lo stesso $\lambda_k$.

Siano ora tutti i $\lambda_i$ distinti e supponi $\lambda_k' = \lambda_k$. Lo spazio generato da $s_1', \dots, s_k'$ ha dimensione $k$ e lo spazio generato da $s_k, \dots, s_n$ ha dimensione $n - k + 1$. La somma è $n + 1$, quindi esiste un vettore comune $x \ne 0$. Allora $R(x) \le \lambda_k' = \lambda_k$. Scrivi $x = \sum_{i \ge k}y_is_i$. Allora $R(x)$ è una media dei numeri $\lambda_i$, $i \ge k$, con pesi $y_i^2$. È al più il minore di essi solo se $y_i = 0$ per $i > k$. Quindi $x$ è un multiplo di $s_k$ e $s_k \in H$.

Supponi $\lambda_k' = \lambda_{k+1}$. Lo spazio generato da $s_k', \dots, s_{n-1}'$ ha dimensione $n - k$, e lo spazio generato da $s_1, \dots, s_{k+1}$ ha dimensione $k + 1$. Un vettore comune $x \ne 0$ soddisfa $R(x) \ge \lambda_{k+1}$ ed è una media di $\lambda_1, \dots, \lambda_{k+1}$. Quindi $x$ è un multiplo di $s_{k+1}$ e $s_{k+1} \in H$. Se nessuna forma appartiene a $H$, tutte e due le uguaglianze sono impossibili.
:::

::: solution exr:sosc-rayleigh1877
1. Con $u = 2\lvert x\rvert/l$ i due integrali sono
$$ \int y^2\,dx = l\int_0^1(1 - u^n)^2\,du = l\Bigl( 1 - \frac{2}{n + 1} + \frac{1}{2n + 1} \Bigr) = \frac{2n^2\,l}{(n + 1)(2n + 1)} , $$
$$ \int y_x^2\,dx = l \cdot \frac{4n^2}{l^2}\int_0^1u^{2n-2}\,du = \frac{4n^2}{(2n - 1)\,l} . $$
Il quadrato della pulsazione è $F\int y_x^2\,dx$ diviso per $\rho\int y^2\,dx$, che dà la formula.

2. Sia $h(n) = 2(2n^2 + 3n + 1)/(2n - 1)$. Il numeratore di $h'$ è $2$ volte $(4n + 3)(2n - 1) - 2(2n^2 + 3n + 1) = 4n^2 - 4n - 5$. Per $n \ge 1$ cambia segno da meno a più in $n = \frac12(1 + \sqrt6) = 1.72474$, quindi il minimo è lì. Per questo valore di $n$ il rapporto tra le derivate dà $h = 2(4n + 3)/2 = 4n + 3 = 5 + 2\sqrt6 = 9.8990$. I fattori per $n = 1$ e $n = 2$ sono $12$ e $10$, e $\pi^2 = 9.8696$. Tutte le stime sono troppo alte, e la migliore lo è dello $0.3$ percento.

3. Sia $y$ continua con derivata continua a tratti, e $y(\pm l/2) = 0$. Poni $c(x) = \cos(\pi x/l)$ e $y = cw$ su $(-l/2, l/2)$. Allora $y' = cw' + c'w$, e poiché $c'' = -(\pi/l)^2c$,
$$ (y')^2 = c^2(w')^2 + \bigl( cc'w^2 \bigr)' - cc''w^2 = c^2(w')^2 + \bigl( cc'w^2 \bigr)' + \Bigl( \frac{\pi}{l} \Bigr)^2y^2 . $$
Si ha $cc'w^2 = -\frac{\pi}{l}\tan\frac{\pi x}{l}\;y^2$. Vicino a un estremo, $\lvert y\rvert$ è al più una costante per la distanza dall'estremo, e la tangente è al più una costante divisa per questa distanza. Quindi $cc'w^2 \to 0$ a tutti e due gli estremi. Integra su $[-l/2 + \delta, l/2 - \delta]$ e fai tendere $\delta \to 0$. Il risultato è $\int(y')^2\,dx \ge (\pi/l)^2\int y^2\,dx$. Quindi il fattore è almeno $\pi^2$, ed è $\pi^2$ per $y = \cos(\pi x/l)$.
:::

::: solution exr:sosc-kapitza1951
1. Integra due volte $\xi'' = \frac{d\,\Omega^2}{\ell}\cos\Omega t\,\sin\bar{q}$ con $\bar{q}$ fisso. La soluzione periodica di media $0$ è $\xi = -\frac d\ell\cos\Omega t\,\sin\bar{q}$. È piccola quando $d/\ell$ è piccolo.

2. Sostituisci $\sin q \approx \sin\bar{q} + \xi\cos\bar{q}$ nell'equazione. Le medie di $\cos\Omega t$ e di $\xi$ sono $0$, e la media di $\cos^2\Omega t$ è $\frac12$. Quindi la media di $-\frac g\ell(\sin\bar{q} + \xi\cos\bar{q})$ è $-\frac g\ell\sin\bar{q}$, e la media di $\frac{d\,\Omega^2}{\ell}\cos\Omega t\,(\sin\bar{q} + \xi\cos\bar{q})$ è $-\frac{d^2\Omega^2}{2\ell^2}\sin\bar{q}\cos\bar{q}$. La somma dà l'equazione per $\bar{q}$.

3. Il potenziale è
$$ V(\bar{q}) = -\frac g\ell\cos\bar{q} + \frac{d^2\Omega^2}{4\ell^2}\sin^2\bar{q} , \qquad V'(\bar{q}) = \sin\bar{q}\,\Bigl( \frac g\ell + \frac{d^2\Omega^2}{2\ell^2}\cos\bar{q} \Bigr) . $$
Gli equilibri sono $0$, $\pi$ e, se $d^2\Omega^2 > 2g\ell$, gli angoli con $\cos\bar{q} = -2g\ell/(d^2\Omega^2)$. La derivata seconda è $V'' = \frac g\ell\cos\bar{q} + \frac{d^2\Omega^2}{2\ell^2}\cos2\bar{q}$. In $0$ è positiva, quindi la posizione più bassa è stabile.

In $\pi$ vale $\frac{d^2\Omega^2}{2\ell^2} - \frac g\ell$. Quindi la posizione verticale è stabile per $d^2\Omega^2 > 2g\ell$ e instabile per $d^2\Omega^2 < 2g\ell$. Per $d^2\Omega^2 = 2g\ell$ si ha $V' = \frac g\ell\sin\bar{q}\,(1 + \cos\bar{q})$. È positiva prima di $\pi$ e negativa dopo, quindi $\pi$ è un massimo stretto e instabile. Questa è la condizione della @prop:sosc-kapitza. Negli angoli intermedi poni $B = \frac{d^2\Omega^2}{2\ell^2}$. Allora $\frac g\ell = -B\cos\bar{q}$ e $V'' = B(-\cos^2\bar{q} + 2\cos^2\bar{q} - 1) = -B\sin^2\bar{q} < 0$, quindi questi equilibri sono instabili.

Sono i punti più alti delle pareti della buca attorno a $\pi$. Sia $\psi$ l'angolo tale che $\cos\psi = 2g\ell/(d^2\Omega^2)$, con $0 < \psi < \frac\pi2$. Un'asta che parte da ferma nel moto lento, con un'inclinazione inferiore a $\psi$ rispetto alla posizione verticale, oscilla attorno a questa posizione. Con un'inclinazione maggiore cade.

4. Due passaggi non sono dimostrati. Abbiamo trascurato i termini più piccoli nell'equazione per $\xi$ e abbiamo sostituito i termini rapidi con le loro medie su un periodo. Per rendere tutto esatto bisogna stimare la differenza tra $q$ e $\bar{q}$ su tempi lunghi. Il Capitolo 11 tratta questa questione.
:::

::: solution exr:sosc-compute
Chiama `Inverted(0.1, w, 2000)` per le $21$ pulsazioni. La tabella ne mostra una ogni due fino a $14$, poi quelle intorno alla soglia e l'ultima.

| $\Omega$ | $10$ | $11$ | $12$ | $13$ | $14$ | $14.5$ | $15$ | $20$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{tr}M$ | $2.206$ | $2.134$ | $2.080$ | $2.038$ | $2.005$ | $1.991$ | $1.979$ | $1.901$ |

La prima pulsazione con $\lvert\operatorname{tr}M\rvert < 2$ è $14.5$. La formula deriva dall'@eq:sosc-kapitza-trace, poiché $\kappa\alpha^2 = g/(\ell\Omega^2) = 1/\Omega^2$. Dà $2.197$ per $\Omega = 10$, $2.004$ per $14$, $1.990$ per $14.5$ e $1.901$ per $20$. Quindi è troppo bassa di circa $0.008$ per $\Omega = 10$, e molto più precisa vicino alla soglia.
:::

::: solution exr:sosc-lean
Il primo enunciato è un lemma di Mathlib. Per il secondo, prendi il prodotto scalare di $U_0x = \lambda T_0x$ con $x$. Allora $\lambda\,(x \cdot T_0x) = x \cdot U_0x > 0$ e $x \cdot T_0x > 0$, quindi $\lambda > 0$.

```lean
import Mathlib.Analysis.Matrix.PosDef

open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (A : Matrix n n ℝ) (hA : A.PosDef) (i : n) :
    0 < hA.isHermitian.eigenvalues i :=
  hA.eigenvalues_pos i

example {n : Type*} [Fintype n] (T U : Matrix n n ℝ) (hT : T.PosDef) (hU : U.PosDef)
    (x : n → ℝ) (hx : x ≠ 0) (c : ℝ) (h : U *ᵥ x = c • (T *ᵥ x)) : 0 < c := by
  have h1 := hU.dotProduct_mulVec_pos hx
  have h2 := hT.dotProduct_mulVec_pos hx
  rw [h, dotProduct_smul, smul_eq_mul] at h1
  exact pos_of_mul_pos_left h1 h2.le
```
:::
