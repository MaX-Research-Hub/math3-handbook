---
title: Esercizi
source: content/N9-partial-differential-equations/02-transport-characteristics/exercises.md
source_hash: "ba56c02d"
translator: agent
reviewed_by: ""
---

::: exercise exr:pfo-gauss-shift {level=1}
Risolvi $u_t + 3u_x = 0$ con $u(x, 0) = e^{-x^2}$. Dove si trova il massimo al tempo $t = 2$, e quanto vale?
:::

::: exercise exr:pfo-growth-line {level=1}
Risolvi $u_x + 2u_y = u$ sul piano con $u(x, 0) = x$. Verifica la soluzione sostituendola nell'equazione.
:::

::: exercise exr:pfo-linear-field {level=1}
Trova le curve caratteristiche di $u_t + xu_x = 0$ e disegnale nel piano $(x, t)$. Risolvi l'equazione con $u(x, 0) = g(x)$, $g \in C^1(\mathbb{R})$. Quanto vale $\lim_{t \to \infty} u(x, t)$ per $x$ fisso?
:::

::: exercise exr:pfo-tanh {level=1}
Sia $u_t + uu_x = 0$ con $u(x, 0) = -\tanh x$. Trova il tempo di rottura e il punto in cui la soluzione si rompe.
:::

::: exercise exr:pfo-hyperbolas {level=2}
Considera $xu_x - yu_y = 0$ con $u(x, x) = x^2$.

1. Trova le caratteristiche e risolvi il problema nel quadrante aperto $x > 0$, $y > 0$. Dimostra che la soluzione lì è unica.
2. Dimostra che $u = xy$ e $u = xy + \min(xy, 0)^2$ sono due soluzioni $C^1$ su tutto il piano. Perché questo non è in contraddizione con la parte 1?
:::

::: exercise exr:pfo-source {level=2}
Completa la dimostrazione della @prop:pfo-source: dimostra che la funzione dell'@eq:pfo-source-solution è di classe $C^1$ su $\mathbb{R}^n \times [0, \infty)$ e soddisfa l'@eq:pfo-source.
:::

::: exercise exr:pfo-quasilinear-line {level=2}
Risolvi $uu_x + u_y = 1$ con $u(x, x) = \frac x2$. In quale punto della retta $y = x$ i dati sono caratteristici? Trova il più grande $c$ tale che la tua formula dia una soluzione per $y < c$.
:::

::: exercise exr:pfo-only-zero {level=2}
Sia $u$ di classe $C^1$ sul disco chiuso $x^2 + y^2 \le 1$ con $xu_x + yu_y = -u$. Dimostra che $u = 0$. Quali funzioni risolvono l'equazione nel disco privato del suo centro?
:::

::: exercise exr:pfo-square-integral {level=2}
Sia $b$ come nel @thm:pfo-transport con $\operatorname{div} b = 0$, e sia $u$ la soluzione per un $g \in C^1(\mathbb{R}^n)$ a supporto compatto. Dimostra che $\int_{\mathbb{R}^n} u(x, t)^2 \, dx$ non dipende da $t$. Per quali funzioni continue $h$ funziona la tua dimostrazione per $\int h(u) \, dx$?
:::

::: exercise exr:pfo-characteristic-data {level=3}
Sia $a \in \mathbb{R}^2$ con $a \ne 0$, sia $c \in \mathbb{R}$ e sia $L = \{x_0 + sa : s \in \mathbb{R}\}$. Sia data una funzione $C^1$ $g(s)$. Considera le soluzioni $C^1$ di $a \cdot \nabla u + cu = 0$ su $\mathbb{R}^2$ con $u(x_0 + sa) = g(s)$ per ogni $s$. Dimostra che ce ne sono infinite se $g' + cg = 0$, e nessuna altrimenti.
:::

::: exercise exr:pfo-cube-root {level=3}
Sia $u_t + uu_x = 0$ con $g \in C^3(\mathbb{R})$ limitata, e sia $T = -1/\min g'$ finito e positivo. Supponi che $g'(\xi) = -\frac1T$ solo in punti isolati, che $\xi_0$ sia uno di essi e che $g'''(\xi_0) > 0$. Sia $x^* = \xi_0 + Tg(\xi_0)$.

1. Dimostra che $\Phi_T'(\xi_0) = \Phi_T''(\xi_0) = 0$ e $\Phi_T'''(\xi_0) = Tg'''(\xi_0)$, e che $\Phi_T$ è una biiezione di $\mathbb{R}$. Così $u(x, T) = g(\Phi_T^{-1}(x))$ è definita.
2. Dimostra che per $x \to x^*$,
$$ u(x, T) - g(\xi_0) = -\frac1T \Big( \frac{6 (x - x^*)}{T g'''(\xi_0)} \Big)^{1/3} (1 + o(1)) . $$
3. Calcola questo per $g(x) = \frac{1}{1 + x^2}$, e calcola il profilo di $g(x) = \sin x$ vicino a $x = \pi$ nello stesso modo.
:::

::: exercise exr:pfo-two-transports {level=3}
Sia $c > 0$ e sia $u \in C^2(\mathbb{R} \times [0, \infty))$ tale che $u_{tt} = c^2 u_{xx}$, con $u(x, 0) = g(x)$ e $u_t(x, 0) = h(x)$, dove $g \in C^2(\mathbb{R})$ e $h \in C^1(\mathbb{R})$.

1. Dimostra che $v = u_t + cu_x$ soddisfa un'equazione di trasporto, e trova $v$.
2. Risolvi $u_t + cu_x = v$ con la @prop:pfo-source, e dimostra che
$$ u(x, t) = \frac{g(x + ct) + g(x - ct)}{2} + \frac{1}{2c} \int_{x - ct}^{x + ct} h(y) \, dy . $$
:::

::: exercise exr:pfo-population {level=3}
Dimostra le parti 3 e 4 della @prop:pfo-population. Per la parte 4, poni $v = u - c_1 e^{r_0 t}w_0(a)$, dimostra che $D(t) = v(0, t)$ soddisfa $D(t) \ge \int_0^t \beta(a) S(a) D(t - a) \, da$, e stima $\max(-D, 0)$.
:::

::: exercise exr:pfo-spread {level=3}
Sia $0 < \lambda < 1$ e siano $U_j^k$ calcolati con lo schema upwind da $U_j^0 = 1$ per $j \le 0$ e $U_j^0 = 0$ per $j > 0$. Sia $w_m = \binom km \lambda^m (1 - \lambda)^{k-m}$, sia $N = k\lambda$ un intero e sia $\sigma^2 = k\lambda(1 - \lambda)$.

1. Dimostra che $U_j^k = \sum_{m \ge j} w_m$ e che $\sum_m w_m e^{(m - N)s} = \big( \lambda e^{(1 - \lambda)s} + (1 - \lambda)e^{-\lambda s} \big)^k$ per $s \in \mathbb{R}$. Concludi che $\sum_m (m - N)^2 w_m = \sigma^2$ e $\sum_m (m - N)^4 w_m \le 3\sigma^4 + \sigma^2$.
2. Siano $u_j = 1$ per $j \le N$ e $u_j = 0$ per $j > N$ i valori esatti. Dimostra che $h \sum_j |U_j^k - u_j| = h \sum_m |m - N| w_m$.
3. Dimostra che questo errore è al più $\sqrt{(1 - \lambda)bt_k h}$, e almeno la metà di questo numero se $\sigma \ge 1$.
:::

::: exercise exr:pfo-lagrange1779 {level=4 source=lagrange1779}
Lagrange risolse l'equazione $Pu_x + Qu_y = R$, dove $P, Q, R$ sono funzioni di classe $C^1$ di $(x, y, u)$ con $(P, Q) \ne (0, 0)$, con due integrali primi, cioè due funzioni $\varphi, \psi$ di $(x, y, z)$ di classe $C^1$ con
$$ P\varphi_x + Q\varphi_y + R\varphi_z = 0 , \qquad P\psi_x + Q\psi_y + R\psi_z = 0 . $$

1. Sia $G \in C^1(\mathbb{R}^2)$ e $W(x, y, z) = G(\varphi, \psi)$. Sia $u$ una funzione $C^1$ tale che $W(x, y, u(x, y)) = 0$ e $W_z \ne 0$ in questi punti. Dimostra che $u$ risolve l'equazione.
2. Sia $u$ una soluzione $C^1$. Dimostra che le funzioni $\varphi(x, y, u(x, y))$ e $\psi(x, y, u(x, y))$ di $(x, y)$ hanno determinante jacobiano $0$. Quindi nessuna delle due varia indipendentemente dall'altra.
3. Risolvi $xu_x + yu_y = 2xy$ per $x > 0$ con gli integrali $\varphi = \frac yx$ e $\psi = z - xy$. Dimostra di aver trovato tutte le soluzioni $C^1$ lì.
:::

::: exercise exr:pfo-courant1928 {level=4 source=courant1928}
Considera $u_t + bu_x = 0$ con $b > 0$ e schemi della forma
$$ U_j^{k+1} = \alpha U_{j-1}^k + \beta U_j^k + \gamma U_{j+1}^k , \qquad U_j^0 = g(jh) , $$
dove $\alpha, \beta, \gamma$ dipendono solo da $\lambda = \frac{b\tau}{h}$, e $\lambda$ è fisso mentre $h \to 0$.

1. Sia $\lambda > 1$. Per ciascuno di questi schemi e per ogni $t > 0$, trova un $g \in C^\infty(\mathbb{R})$ a supporto compatto e una successione $h_i \to 0$ tali che i valori calcolati in $(0, t)$ non convergano a $u(0, t)$.
2. Sia $0 < \lambda \le 1$. Dimostra che lo schema centrato non ha una maggiorazione $\sup_j |U_j^k| \le C \sup_j |U_j^0|$ con una costante $C$ che non dipende né da $k$ né dai dati. Quindi la condizione $\lambda \le 1$ non garantisce la stabilità.
3. Sia $0 < \lambda \le 1$ e sia $g$ limitata e uniformemente continua. Dimostra che lo schema upwind converge uniformemente: $\sup_j |U_j^k - u(jh, t_k)| \to 0$ per $h \to 0$, uniformemente per $t_k \le t_{\max}$.
:::

::: exercise exr:pfo-order {level=2 compute=true}
Programma lo schema upwind con $b = 1$ su un intervallo che contiene il profilo mobile. Per $\lambda = 0.8$ e $\lambda = 0.5$ e $h = \frac{1}{20}, \frac{1}{40}, \dots, \frac{1}{320}$ calcola per $t = 1$ l'errore massimo per $g(x) = e^{-4x^2}$. Calcola anche $h \sum_j |U_j - u_j|$ per il gradino $g = 1$ per $x \le 0$, $g = 0$ per $x > 0$. Di quale fattore si riduce ogni errore quando si dimezza $h$? Confronta con il @thm:pfo-upwind e con l'@exr:pfo-spread.
:::

::: exercise exr:pfo-lean {level=2 lean=true}
Enuncia e dimostra in Lean con Mathlib: se $g \colon \mathbb{R} \to \mathbb{R}$ è derivabile e $u(x, t) = g(x - bt)$, allora $u_t + bu_x = 0$ in ogni punto.
:::

## Approfondimenti

- Spiega a un compagno di classe perché $g(x - bt)$ si trasla verso destra per $b > 0$, senza usare una formula per $g$. Poi fatti spiegare perché la soluzione di $u_t + uu_x = 0$ cambia forma anche se ogni valore resta costante.
- Un bollettino sul traffico dice che la coda retrocede mentre ogni automobile avanza. Quale delle equazioni di questo capitolo può descrivere questo fatto? Quale deve essere il segno di $a(u)$?
- Il rapporto incrementale centrato approssima $u_x$ meglio di quello unilaterale, ma lo schema costruito così non funziona. Come spiegheresti a un ingegnere che cos'altro serve oltre alla precisione?
- Progetto: scrivi la legge di conservazione per automobili con densità $\rho$ e velocità $v(\rho) = 1 - \rho$ su una strada lunga. Scegli una densità iniziale liscia che cresce fino a una regione densa. Prevedi il tempo di rottura con il @thm:pfo-breaking, disegna le caratteristiche e confronta con un calcolo con uno schema upwind che sceglie il lato secondo il segno della velocità $a(\rho)$.
