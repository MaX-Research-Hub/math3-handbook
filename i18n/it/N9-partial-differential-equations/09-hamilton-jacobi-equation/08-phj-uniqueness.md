---
title: Quale soluzione
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/08-phj-uniqueness.md
source_hash: "51cbdea6"
translator: agent
reviewed_by: ""
---

La formula di Hopf-Lax dà una funzione lipschitziana che assume il dato iniziale e soddisfa l'equazione quasi ovunque. È l'unica?

::: example ex:phj-two-solutions (Due soluzioni con dato iniziale 0)
Sia $n = 1$, $H(p) = \frac12 p^2$ e $g = 0$. La formula di Hopf-Lax dà $u = 0$. Ma la funzione
$$ v(x, t) = \min\big( 0, \; |x| - \tfrac t2 \big) $$ {#eq:phj-second}
è anche lei lipschitziana con $v(x, 0) = 0$. Per $|x| > \frac t2$ vale $0$. Per $0 < |x| < \frac t2$ vale $v_t = -\frac12$ e $v_x = \pm 1$, quindi $v_t + \frac12 (v_x)^2 = 0$. Quindi l'equazione è soddisfatta quasi ovunque. La @fig:phj-two-solutions mostra entrambe le funzioni.
:::

::: figure fig:phj-two-solutions {fig=n9-phj-two-solutions width=0.95}
Due soluzioni lipschitziane di $u_t + \frac12 (u_x)^2 = 0$ quasi ovunque, con dato iniziale $0$. (a) Nel piano $(x, t)$, $v = \min(0, |x| - \frac t2)$ è negativa nel cuneo in ombra $|x| < \frac t2$. Le linee sottili sono le caratteristiche e i numeri sono le pendenze $v_x$. (b) I grafici al tempo $t = 2$. La soluzione di Hopf-Lax è $0$. Il grafico di $v$ ha un punto angoloso in $x = 0$ rivolto verso il basso.
:::

Confrontiamo i punti angolosi. La soluzione $-|x| - \frac t2$ ha un punto angoloso rivolto verso l'alto, dove le caratteristiche arrivano da entrambi i lati. Il punto angoloso di $v$ è rivolto verso il basso. Le caratteristiche ne escono, e niente nel dato iniziale dice che cosa trasportano. La condizione che segue vieta questi punti angolosi.

::: definition def:phj-semiconcave (Funzione semiconcava)
Una funzione continua $f \colon \mathbb{R}^n \to \mathbb{R}$ è **semiconcava** con costante $C \ge 0$ se
$$ f(x + z) - 2f(x) + f(x - z) \le C|z|^2 \qquad \text{per ogni } x, z \in \mathbb{R}^n . $$ {#eq:phj-semiconcave}
:::

::: lean def:phj-semiconcave
:::

Se $f$ è di classe $C^2$, questo significa che tutti gli autovalori di $D^2f$ sono al più $C$. Un punto angoloso rivolto verso l'alto è ammesso, e $-|x|$ ha costante $0$. La funzione $|x|$ non è semiconcava, poiché in $x = 0$ il primo membro è $2|z|$.

Serve un'altra ipotesi su $H$. Una funzione $H \in C^2(\mathbb{R}^n)$ è [uniformemente convessa]{.idx} con costante $\theta > 0$ se $w \cdot D^2H(p)w \ge \theta|w|^2$ per ogni $p, w \in \mathbb{R}^n$. Allora $H(p) \ge H(0) + DH(0) \cdot p + \frac\theta2 |p|^2$ per la formula di Taylor, quindi $H$ è convessa e superlineare.

::: proposition prop:phj-semiconcave (La soluzione di Hopf-Lax è semiconcava) {lean="none: needs the Hopf-Lax formula with a uniformly convex Hamiltonian, which Mathlib does not have"}
Sia $H \in C^2(\mathbb{R}^n)$ uniformemente convessa con costante $\theta$, sia $g$ lipschitziana e sia $u$ la funzione dell'@eq:phj-hopf-lax. Allora per $t > 0$ la funzione $u(\cdot, t)$ è semiconcava con costante $\frac{1}{\theta t}$.
:::

::: proof
Sia $\bar p = \frac12 (p_1 + p_2)$. La formula di Taylor in $\bar p$ dà $H(p_i) \ge H(\bar p) + DH(\bar p) \cdot (p_i - \bar p) + \frac\theta2 |p_i - \bar p|^2$. La media delle due disuguaglianze è
$$ H(\bar p) \le \tfrac12 H(p_1) + \tfrac12 H(p_2) - \tfrac\theta8 |p_1 - p_2|^2 . $$ {#eq:phj-midpoint}
Ora siano $q_1, q_2 \in \mathbb{R}^n$ e $\bar q = \frac12 (q_1 + q_2)$, e sia $p_i$ un punto di massimo per $L(q_i)$. Poiché $p_1 \cdot q_1 + p_2 \cdot q_2 = 2\bar p \cdot \bar q + \frac12 (p_1 - p_2) \cdot (q_1 - q_2)$,
$$ \begin{aligned} \tfrac12 L(q_1) + \tfrac12 L(q_2) &= \tfrac12 (p_1 \cdot q_1 + p_2 \cdot q_2) - \tfrac12 H(p_1) - \tfrac12 H(p_2) \\ &\le \bar p \cdot \bar q - H(\bar p) + \tfrac14 (p_1 - p_2) \cdot (q_1 - q_2) - \tfrac\theta8 |p_1 - p_2|^2 \\ &\le L(\bar q) + \tfrac{1}{8\theta} |q_1 - q_2|^2 . \end{aligned} $$
L'ultimo passaggio usa $\frac14 ab \le \frac\theta8 a^2 + \frac{1}{8\theta} b^2$.

Sia $y$ un punto di minimo per $u(x, t)$. Usiamo lo stesso $y$ per $x + z$ e $x - z$, con $q_1 = \frac{x + z - y}{t}$, $q_2 = \frac{x - z - y}{t}$ e $\bar q = \frac{x - y}{t}$:
$$ u(x + z, t) - 2u(x, t) + u(x - z, t) \le t \big( L(q_1) - 2L(\bar q) + L(q_2) \big) \le \frac{t}{4\theta} \Big| \frac{2z}{t} \Big|^2 = \frac{|z|^2}{\theta t} . $$
:::

La costante è ottimale: per $H = \frac12 p^2$ e $g = |x|$ abbiamo trovato $u = \frac{x^2}{2t}$ vicino a $x = 0$, con $u_{xx} = \frac1t$. Non dipende da $g$.

::: theorem thm:phj-unique (Unicità) {lean="none: needs the Hopf-Lax formula and the semiconcavity estimate, which Mathlib does not have"}
Sia $H \in C^2(\mathbb{R}^n)$ uniformemente convessa e sia $g \colon \mathbb{R}^n \to \mathbb{R}$ lipschitziana. Esiste una e una sola funzione lipschitziana $u$ su $\mathbb{R}^n \times [0, \infty)$ con queste tre proprietà:

1. $u(x, 0) = g(x)$ per ogni $x$;
2. $u_t + H(\nabla u) = 0$ in quasi ogni punto di $\mathbb{R}^n \times (0, \infty)$;
3. esiste una costante $C$ tale che $u(\cdot, t)$ è semiconcava con costante $C(1 + \frac1t)$ per ogni $t > 0$.

È la funzione dell'@eq:phj-hopf-lax.
:::

::: proof
La funzione dell'@eq:phj-hopf-lax ha queste proprietà, per il @thm:phj-hopf-lax, la @prop:phj-rademacher e la @prop:phj-semiconcave. Ora siano $u$ e $v$ due funzioni con le proprietà, con una costante di Lipschitz comune $K$ e una costante comune $C$ nella proprietà 3. Sia $w = u - v$. Questa funzione soddisfa un'equazione di trasporto lineare, e il coefficiente ha una divergenza limitata dall'alto. Questa maggiorazione controlla un integrale di $w$ su un cono.

Passo 1: un'equazione lineare per $w$. In quasi ogni punto $u$ e $v$ sono differenziabili e soddisfano l'equazione. Vale
$$ w_t = -\big( H(\nabla u) - H(\nabla v) \big) = -b \cdot \nabla w , \qquad b = \int_0^1 DH\big( r\nabla u + (1 - r)\nabla v \big) \, dr , $$
poiché la derivata di $H(r\nabla u + (1 - r)\nabla v)$ rispetto a $r$ è $DH(\dots) \cdot \nabla w$. Poiché $|\nabla u|, |\nabla v| \le K$, $|b| \le R$ con $R = 1 + \max_{|p| \le K} |DH(p)|$.

Passo 2: regolarizzazione. Sia $\varphi_\varepsilon$ un mollificatore in $x$ e sia $u^\varepsilon(x, t) = \int \varphi_\varepsilon(y)u(x - y, t) \, dy$. Per $t > 0$ ha queste proprietà, e le ha anche $v^\varepsilon$.

- $u^\varepsilon$ è liscia in $x$, con $|\nabla u^\varepsilon| \le K$. Le sue derivate in $x$ sono continue in $(x, t)$, poiché si può derivare $\varphi_\varepsilon$.
- $D^2u^\varepsilon \le C(1 + \frac1t)I$, nel senso che tutti gli autovalori sono al più questa quantità. Infatti la media $u^\varepsilon(\cdot, t)$ eredita da $u(\cdot, t)$ l'@eq:phj-semiconcave con la stessa costante. Qui si usa la semiconcavità.
- Per quasi ogni $t$, $\nabla u^\varepsilon(x, t) \to \nabla u(x, t)$ per quasi ogni $x$ per $\varepsilon \to 0$. Per il teorema di Fubini, $u$ è, per quasi ogni $t$, differenziabile in $(x, t)$ per quasi ogni $x$. Per un $t$ di questo tipo i rapporti incrementali di $u(\cdot, t)$ sono limitati da $K$, quindi per la convergenza dominata vale $\nabla u^\varepsilon = \varphi_\varepsilon * \nabla u$. Questa tende a $\nabla u$ in ogni punto di Lebesgue, quindi quasi ovunque (@prop:ldiff-approximate-identity).

Sia $b_\varepsilon = \int_0^1 DH(r\nabla u^\varepsilon + (1 - r)\nabla v^\varepsilon) \, dr$. Allora $|b_\varepsilon| \le R$ e $b_\varepsilon \to b$ ovunque entrambi i gradienti convergono, poiché $DH$ è continua e limitata per $|p| \le K$. Poiché $H$ è di classe $C^2$, possiamo derivare sotto il segno di integrale (@lem:li-differentiate-under):
$$ \operatorname{div} b_\varepsilon = \int_0^1 \operatorname{tr}(AM) \, dr , \qquad A = D^2H(r\nabla u^\varepsilon + (1 - r)\nabla v^\varepsilon) , \quad M = rD^2u^\varepsilon + (1 - r)D^2v^\varepsilon . $$
Sia $m = C(1 + \frac1t)$. Le matrici $A$ e $mI - M$ non hanno autovalori negativi: $A$ perché $H$ è convessa, e $mI - M$ per la maggiorazione precedente. La traccia del prodotto di due matrici di questo tipo non è negativa. Quindi $\operatorname{tr}(AM) \le m\operatorname{tr}A \le mn\Lambda$, dove $\Lambda$ è il più grande autovalore di $D^2H(p)$ per $|p| \le K$. È finita perché $H$ è di classe $C^2$. Con $C_1 = Cn\Lambda$ vale
$$ \operatorname{div} b_\varepsilon \le C_1 \big( 1 + \tfrac1t \big) . $$ {#eq:phj-divergence}

Passo 3: un integrale su un cono. Sia $\phi \in C^1(\mathbb{R})$ con $\phi \ge 0$ e sia $W = \phi(w)$. È lipschitziana sugli insiemi limitati e, per la regola della catena, $W_t + b \cdot \nabla W = 0$ quasi ovunque. Fissa $x_0$ e $t_0 > 0$. Il peso $\psi(x, t) = \max( 0, R(t_0 - t) - |x - x_0| )$ è $0$ fuori dal cono $|x - x_0| < R(t_0 - t)$. È lipschitziano e all'interno del cono $\psi_t = -R$ e $|\nabla\psi| = 1$ per $x \ne x_0$. Quindi $\psi_t + R|\nabla\psi| = 0$ quasi ovunque. Sia $e(t) = \int \psi(x, t)W(x, t) \, dx$ per $0 \le t \le t_0$. La funzione $\psi W$ è lipschitziana ed è $0$ fuori da un insieme limitato. Quindi $e$ è lipschitziana. Per quasi ogni $t$ i rapporti incrementali di $\psi W$ rispetto a $t$ convergono per quasi ogni $x$ e sono limitati, quindi per la convergenza dominata $e'(t) = \int (\psi_tW + \psi W_t) \, dx$. Inserisci $W_t = -b_\varepsilon \cdot \nabla W + (b_\varepsilon - b) \cdot \nabla W$. Per $t$ fissato la funzione lipschitziana $\psi Wb_\varepsilon$ ha supporto compatto, quindi l'integrale della sua divergenza è $0$: integra ogni termine prima rispetto alla propria variabile e usa il @thm:ldiff-ftc. Quindi $-\int \psi b_\varepsilon \cdot \nabla W = \int W(\psi \operatorname{div} b_\varepsilon + b_\varepsilon \cdot \nabla\psi)$ e
$$ e'(t) = \int W(\psi_t + b_\varepsilon \cdot \nabla\psi) \, dx + \int \psi W \operatorname{div} b_\varepsilon \, dx + \int \psi (b_\varepsilon - b) \cdot \nabla W \, dx . $$
Il primo integrale è al più $\int W(\psi_t + R|\nabla\psi|) = 0$, poiché $W \ge 0$. Il secondo è al più $C_1(1 + \frac1t)e(t)$ per l'@eq:phj-divergence, poiché $\psi W \ge 0$.

Passo 4: il limite $\varepsilon \to 0$. Per quasi ogni $t$ il terzo integrale tende a $0$ per $\varepsilon \to 0$, per la convergenza dominata. La funzione integranda tende a $0$ per quasi ogni $x$ e il suo valore assoluto è al più $2R \, \psi|\nabla W|$, una funzione limitata con supporto limitato. Gli altri termini non dipendono più da $\varepsilon$. Quindi
$$ e'(t) \le C_1 \big( 1 + \tfrac1t \big) e(t) \qquad \text{per quasi ogni } t \in (0, t_0) . $$ {#eq:phj-gronwall}

Passo 5: $w = 0$. Il fattore $\frac1t$ non è integrabile in $0$, quindi ci serve $e = 0$ per $t$ piccolo. Poiché $w(x, 0) = 0$ e $w$ ha costante di Lipschitz $2K$, $|w(x, t)| \le 2Kt$. Sia $0 < \sigma < t_0$ e prendi $\phi(w) = \max(0, |w| - 2K\sigma)^2$. Allora $W = 0$ per $t \le \sigma$ e $e(\sigma) = 0$. Per $\sigma \le t \le t_0$ sia $c = C_1(1 + \frac1\sigma)$. Per l'@eq:phj-gronwall la funzione lipschitziana $e^{-ct}e(t)$ ha derivata al più $0$ quasi ovunque, quindi non cresce e $e(t) \le 0$. Quindi $W = 0$ nel cono, dove vale $|w| \le 2K\sigma$. Questo vale per ogni $\sigma$ piccolo, quindi $w = 0$ nel cono. Il punto $(x_0, t_0)$ è arbitrario e i coni ricoprono $\mathbb{R}^n \times (0, \infty)$.
:::

Le ipotesi su $H$ hanno ruoli diversi. La minorazione di $D^2H$ con $\theta$ rende semiconcava la soluzione. Per il confronto tra due soluzioni di questo tipo bastano $D^2H \ge 0$ e la maggiorazione con $\Lambda$. Per $H$ non convessa, Crandall e Lions hanno definito le soluzioni di viscosità [@crandalllions1983]. N17 le presenta.

Il problema dell'@eq:phj-cauchy è ora ben posto nel senso della @def:pcl-well-posed. Per dati lipschitziani limitati esiste una e una sola soluzione di questa classe, e dipende continuamente da $g$ nella distanza $\sup |g - g_1|$ (@exr:phj-stability).

::: check chk:phj-uniqueness
1. La funzione $\min(x, -2x)$ è semiconcava su $\mathbb{R}$? E $\cos x$? Indica le costanti.
2. In quali punti la funzione $v$ dell'@ex:phj-two-solutions viola l'@eq:phj-semiconcave per ogni $C$?
:::
