---
title: Soluzioni regolari
source: content/N9-partial-differential-equations/11-fourier-fundamental/06-pfs-regularity.md
source_hash: "d9c4f3d7"
translator: agent
reviewed_by: ""
---

## Quando ogni soluzione è regolare

Il lemma di Weyl (@thm:plp-weyl) dice che una funzione localmente integrabile che risolve $\Delta u = 0$ in senso debole è regolare. L'equazione delle onde $u_{tt} = u_{xx}$ ha come soluzione debole $F(x - t)$ per ogni $F$ localmente integrabile, con tutte le sue discontinuità. La soluzione fondamentale mostra la differenza.

::: definition def:pfs-hypoelliptic (Operatore ipoellittico) {lean="none: Mathlib has distributions but no operator P(D) on distributions with constant coefficients and no notion of a smooth distribution"}
L'operatore $P(\partial)$ su $\mathbb{R}^n$ è un **operatore ipoellittico** se vale questa proprietà. Sia $U \subseteq \mathbb{R}^n$ aperto e $u \in \mathcal{D}'(U)$. Se $P(\partial)u$ è una funzione regolare su $U$, allora $u$ è una funzione regolare su $U$.
:::

::: theorem thm:pfs-hypoelliptic (Una soluzione fondamentale regolare rende regolari tutte le soluzioni) {lean="none: Mathlib has no hypoelliptic operators and no convolution of distributions"}
Supponi che $P(\partial)$ abbia una soluzione fondamentale $E$ che è una funzione regolare su $\mathbb{R}^n \setminus \{ 0 \}$. Allora $P(\partial)$ è ipoellittico.

Viceversa, se $P(\partial)$ è ipoellittico, allora ogni sua soluzione fondamentale è regolare su $\mathbb{R}^n \setminus \{ 0 \}$.
:::

::: proof
Il viceversa è la definizione con $U = \mathbb{R}^n \setminus \{ 0 \}$, dove $P(\partial)E = 0$.

Per la prima affermazione sia $u \in \mathcal{D}'(U)$ e $P(\partial)u = f$ con $f \in C^\infty(U)$. Fissa $x_0 \in U$. Tagliamo $E$ vicino a $0$, e otteniamo una distribuzione $Q$ che risolve l'equazione a meno di un errore regolare, e scriviamo $u$ vicino a $x_0$ con $Q$ e con l'errore.

*Passo 1: taglio di $E$.* Scegli $\rho > 0$ tale che la palla chiusa di raggio $3\rho$ centrata in $x_0$ stia in $U$. Sia $\theta \in C_c^\infty(\mathbb{R}^n)$ uguale a $1$ per $|x| \le \frac\rho2$ e a $0$ per $|x| \ge \rho$, e sia $Q = \theta E$. Per la regola del prodotto $P(\partial)Q - \theta P(\partial)E$ è una somma di termini con una derivata di $\theta$ di ordine almeno $1$. Queste derivate sono $0$ per $|x| < \frac\rho2$ e per $|x| > \rho$, ed $E$ è regolare in mezzo. Poiché $\theta\delta = \delta$,
$$ P(\partial)Q = \delta - R , \qquad R \in C_c^\infty(\mathbb{R}^n) , \quad R(x) = 0 \text{ per } |x| \ge \rho . $$ {#eq:pfs-parametrix}

*Passo 2: applica $u$ a una funzione test.* Sia $\varphi$ una funzione test con supporto nella palla aperta $B(x_0, \rho)$. Poni $\psi(y) = \langle Q, \varphi(y + \cdot) \rangle$ e $\varphi_R(y) = \int R(z) \varphi(y + z) \, dz$. Per il @lem:pfs-testing $\psi$ è regolare e $P(-\partial)\psi = \varphi - \varphi_R$. I supporti di $\psi$ e $\varphi_R$ stanno nella palla chiusa $B$ di raggio $2\rho$ centrata in $x_0$. Quindi entrambe sono funzioni test su $U$, e $\langle u, \varphi \rangle = \langle u, P(-\partial)\psi \rangle + \langle u, \varphi_R \rangle = \langle f, \psi \rangle + \langle u, \varphi_R \rangle$.

*Passo 3: togli le operazioni da $\varphi$.* Sia $\chi \in C_c^\infty(U)$ uguale a $1$ su un intorno di $B$. Allora $f_1 = \chi f \in C_c^\infty(\mathbb{R}^n)$ e $u_1 = \chi u$ è una distribuzione su $\mathbb{R}^n$ a supporto compatto. Nel Passo 2 possiamo sostituire $f$ con $f_1$ e $u$ con $u_1$. Sia $Q$ sia $u_1$ hanno supporto compatto, quindi sono temperate. Per $T$ temperata e $g, \varphi \in C_c^\infty(\mathbb{R}^n)$, la @prop:tdis-convolution-smooth dice che $T * g$ è una funzione regolare con $\int (T * g) \, \varphi \, dx = \langle T, \tilde g * \varphi \rangle$. Qui $\tilde g(z) = g(-z)$, quindi $(\tilde g * \varphi)(y) = \int g(z) \varphi(y + z) \, dz$. Con $T = u_1$ e $g = R$ ottieni $\langle u, \varphi_R \rangle = \int (u_1 * R) \varphi \, dx$. Con $T = Q$ e $g = f_1$ vale
$$ \langle f, \psi \rangle = \int f_1(y) \langle Q, \varphi(y + \cdot) \rangle \, dy = \Big\langle Q, \int f_1(y) \varphi(y + \cdot) \, dy \Big\rangle = \int (Q * f_1) \, \varphi \, dx . $$
Lo scambio al centro è la stessa proposizione applicata alla distribuzione riflessa di $Q$.

*Passo 4: la conclusione.* Sulla palla $B(x_0, \rho)$ abbiamo trovato $u = Q * f_1 + u_1 * R$. Entrambi i termini sono funzioni regolari. Poiché $x_0 \in U$ era arbitrario, e queste funzioni coincidono dove le loro palle si intersecano, $u$ è una funzione regolare su $U$.
:::

Una distribuzione $Q$ che soddisfa l'@eq:pfs-parametrix si chiama *parametrice*. Inverte l'operatore a meno di un errore regolare.

## Tre operatori

*Il laplaciano.* Per $n \ge 2$ la funzione $\Phi$ è regolare lontano da $0$. Quindi $\Delta$ è ipoellittico. In particolare una distribuzione $u$ su $U$ con $\Delta u = 0$ è una funzione armonica. Questo è di nuovo il lemma di Weyl, ora per tutte le distribuzioni.

*L'operatore del calore.* La funzione $E$ dell'@eq:pfs-heat è regolare per $t \ne 0$. Vicino a un punto $(x_0, 0)$ con $x_0 \ne 0$, ogni derivata di $K_t(x)$ è al più $Ct^{-N} e^{-|x|^2/(4t)}$ per $t > 0$ piccolo, con opportuni $C$ e $N$. Questo tende a $0$ per $t \to 0$, uniformemente per $|x| \ge \frac{|x_0|}{2}$. Quindi tutte le derivate di $E$ si incollano in modo continuo con $0$, ed $E$ è regolare lontano dall'origine. Ogni distribuzione che risolve l'equazione del calore su un aperto di $\mathbb{R}^n \times \mathbb{R}$ è lì una funzione regolare.

*L'operatore delle onde.* Il supporto di $W$ contiene la superficie $|x| = t$, e lì $W$ non è regolare. Per il viceversa del @thm:pfs-hypoelliptic $\Box$ non è ipoellittico.

::: example ex:pfs-cauchy-riemann (L'operatore di Cauchy-Riemann)
Sia $L = \partial_x + i\partial_y$ su $\mathbb{R}^2$. Una funzione $u$ di classe $C^1$ soddisfa $Lu = 0$ se e solo se è olomorfa in $z = x + iy$. Vale $L(\partial_x - i\partial_y) = \Delta$, e $\Delta\big( \frac{1}{2\pi} \log|z| \big) = \delta$ per il @thm:lcvx-fundamental-laplace. Quindi $E = (\partial_x - i\partial_y) \, \frac{1}{2\pi} \log|z| = \frac{x - iy}{2\pi(x^2 + y^2)} = \frac{1}{2\pi(x + iy)}$ soddisfa $LE = \delta$. Le derivate sono quelle della funzione, come nel Capitolo 4, perché $\log|z|$ e le sue derivate prime sono localmente integrabili. $E$ è regolare lontano da $0$. Quindi $L$ è ipoellittico, e ogni distribuzione che soddisfa le equazioni di Cauchy-Riemann è una funzione olomorfa. L'operatore di trasporto $\partial_x + \partial_y$ ha lo stesso ordine e non è ipoellittico: ogni funzione di $x - y$ è una soluzione.
:::

::: check chk:pfs-regularity
1. $\frac{d^2}{dx^2} + 1$ è ipoellittico su $\mathbb{R}$? Considera $H(x) \sin x$.
2. Sia $n = 3$ e $k > 0$. Ogni distribuzione con $\Delta u + k^2 u = 0$ su un aperto è una funzione regolare?
3. La funzione $u = 1$ per $t > 0$ e $u = 0$ per $t < 0$ soddisfa $u_t = \Delta u$ per $t \ne 0$. Questo contraddice il teorema?
:::
