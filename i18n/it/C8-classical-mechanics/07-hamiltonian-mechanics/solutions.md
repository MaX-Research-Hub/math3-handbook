---
title: Soluzioni
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/solutions.md
source_hash: "df6ff5b5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hmec-opening
1. $p = m\ell^2v + b$. L'inversa è $v = (p - b)/(m\ell^2)$, che è liscia. Quindi $L$ è iperregolare.
2. $p = mv/\sqrt{1 - v^2/c_0^2}$. La sua derivata $m(1 - v^2/c_0^2)^{-3/2}$ è positiva, e $p \to \pm\infty$ per $v \to \pm c_0$. Quindi l'applicazione è una biiezione su $\mathbb{R}$. Da $p^2(1 - v^2/c_0^2) = m^2v^2$ ottieni $v = p/\sqrt{m^2 + p^2/c_0^2}$.
3. Con $p_x = mx'$ e $p_y = my'$ si ha $r' = (xx' + yy')/r$ e $r^2\theta' = xy' - yx'$. Quindi $p_r = (xp_x + yp_y)/r$ e $p_\theta = xp_y - yp_x$.
:::

::: answer chk:hmec-legendre
1. $\sinh v = p$ dà $v = \operatorname{arsinh}p$ e $\cosh v = \sqrt{1 + p^2}$. Quindi $g(p) = p\operatorname{arsinh}p - \sqrt{1 + p^2}$.
2. La trasformata di $\frac14v^4$ è $\frac34\lvert p\rvert^{4/3}$ per l'@ex:hmec-quartic. Per $v = 2$ l'uguaglianza vale solo in $p = f'(2) = 8$, dove tutti e due i membri valgono $16$.
3. Per $p > 0$ il massimo è in $v = \ln p$, con valore $p\ln p - p$. Per $p = 0$ l'estremo superiore è $0$, ma non è raggiunto. Per $p < 0$ è $+\infty$, come mostra il limite per $v \to -\infty$. La crescita non vale: $e^v/\lvert v\rvert \to 0$ per $v \to -\infty$.
:::

::: answer chk:hmec-equations
1. $q' = p$ e $p' = -\nu^2q$ danno $q = a\cos\nu t$ e $p = -a\nu\sin\nu t$. Lo stato si muove sull'ellisse $\nu^2q^2 + p^2 = \nu^2a^2$. Per $p > 0$ la coordinata $q$ cresce, quindi il moto è in senso orario.
2. Per l'@ex:hmec-quartic e la parte 3 della @prop:hmec-legendre-involution, $L = \frac14v^4 - U(q)$. Non è regolare, poiché $W = 3v^2$ vale $0$ in $v = 0$. Quindi la @def:hmec-hamiltonian-function non la copre.
3. No. Lungo ogni soluzione $H$ è costante. Se la soluzione da $z$ tende a $z_*$, allora $H(z) = H(z_*)$ poiché $H$ è continua. Se questo vale per ogni $z$ vicino a $z_*$, allora $H$ è costante vicino a $z_*$ e tutti gli stati lì sono a riposo. Quindi non tendono a $z_*$.
:::

::: answer chk:hmec-symplectic
1. $q' = q$ e $p' = -p$, quindi $X_H = q\,\partial_q - p\,\partial_p$ e il flusso è $(q, p) \mapsto (e^tq, e^{-t}p)$. Le curve sono i rami delle iperboli $qp = \text{const}$, i quattro semiassi e lo stato di quiete $(0, 0)$.
2. $F^*(dq \wedge dp) = d(-p) \wedge dq = dq \wedge dp$. La funzione $H'$ deve soddisfare $H'(-p, q) = \frac12(p^2 + \nu^2q^2)$. Quindi $H'(q, p) = \frac12(q^2 + \nu^2p^2)$.
3. $\nabla F = u_3e_3$, quindi $X_H(u) = u_3\,e_3 \times u$. I due poli e tutti i punti dell'equatore $u_3 = 0$ sono fermi. I due emisferi ruotano in sensi opposti.
:::

::: answer chk:hmec-liouville
1. $q' = p$ e $p' = 0$, quindi $\Phi_t(q, p) = (q + tp, p)$. Il quadrato va nel parallelogramma con vertici $(0, 0)$, $(1, 0)$, $(1 + t, 1)$ e $(t, 1)$. La sua area è $1$.
2. $c = b/m = 0.3$, quindi il fattore è $e^{-3} \approx 0.050$.
3. Sì. Un'applicazione lineare $M$ trasforma la forma in $\det M\,dq \wedge dp$, e qui $\det M = 1$. Per $n = 1$ conservare l'area orientata e conservare $\omega$ sono la stessa cosa.
:::

::: answer chk:hmec-recurrence
1. No. La regione $D$ sarebbe una retta, oppure un insieme come $(0, \infty)$ che l'applicazione manda in sé, e questi non sono limitati.
2. Per $x \in (\frac12, 1)$ tutte le iterazioni $x/2^k$ con $k \ge 1$ sono minori di $\frac12$. L'ipotesi sul volume non vale, poiché $\lvert\det D\Phi\rvert = \frac12$.
3. $V/a^d = 1/0.01 = 100$, quindi $1 \le k \le 100$.
:::

::: answer chk:hmec-examples
1. $16m\ell^2\nu = 50.08$, quindi circa $50.1$ nell'unità kg m$^2$/s, che coincide con joule per secondo.
2. $L = \frac12m(r'^2 + r^2\theta'^2 + r^2\sin^2\theta\,\varphi'^2)$. Quindi $H = \dfrac{1}{2m}\Bigl( p_r^2 + \dfrac{p_\theta^2}{r^2} + \dfrac{p_\varphi^2}{r^2\sin^2\theta} \Bigr)$.
3. $H = \frac12\bigl( p_x^2 + (p_y - x)^2 + p_z^2 \bigr)$ non contiene $y$, quindi $p_y' = 0$. Poiché $p_y = y' + x$, si ha $y' = p_y - x$. In $x = p_y$ la velocità non ha componente secondo $y$. Quindi $p_y$ è la prima coordinata del centro della circonferenza, qui $1$.
:::

## Esercizi

::: solution exr:hmec-polar
$L = \frac12m(r'^2 + r^2\theta'^2) - U(r)$ dà $p_r = mr'$ e $p_\theta = mr^2\theta'$. Con $r' = p_r/m$ e $\theta' = p_\theta/(mr^2)$,
$$ H = p_rr' + p_\theta\theta' - L = \frac{p_r^2}{2m} + \frac{p_\theta^2}{2mr^2} + U(r) . $$
Le equazioni di Hamilton sono
$$ r' = \frac{p_r}{m} , \qquad \theta' = \frac{p_\theta}{mr^2} , \qquad p_r' = \frac{p_\theta^2}{mr^3} - U'(r) , \qquad p_\theta' = 0 . $$
Il momento $p_\theta$ è costante.
:::

::: solution exr:hmec-shifted-quadratic
$f'(v) = av + b = p$ dà $v = (p - b)/a$. Allora
$$ g(p) = pv - \tfrac12av^2 - bv = (p - b)v - \tfrac12av^2 = \frac{(p - b)^2}{2a} . $$
Per la seconda trasformata si risolve $g'(p) = (p - b)/a = v$, quindi $p = av + b$. Il valore è $pv - g(p) = av^2 + bv - \frac12av^2 = \frac12av^2 + bv = f(v)$.
:::

::: solution exr:hmec-natural
Per una forma quadratica $T_2 = \frac12\sum W_{ij}v^iv^j$ si ha $\sum v^i\,\partial T_2/\partial v^i = 2T_2$, e per una forma lineare $\sum v^i\,\partial T_1/\partial v^i = T_1$. Per un sistema naturale $E = 2T - (T - U) = T + U$, e $H$ è questa funzione nelle variabili $(q, p)$. Per $L = T_2 + T_1 - U$ si ottiene
$$ E = 2T_2 + T_1 - (T_2 + T_1 - U) = T_2 + U . $$
Il termine lineare non compare in $E$. Ma cambia i momenti, e quindi cambia $H(q, p)$.
:::

::: solution exr:hmec-half-time
La divergenza è $-0.2$, quindi l'area è $e^{-0.2t}$ volte quella iniziale. È la metà al tempo $t = 5\ln2 \approx 3.47$. Il fattore è lo stesso per ogni regione, per la @prop:hmec-damped con $n = 1$ e $c = 0.2$.
:::

::: solution exr:hmec-involution
Poiché $f'' > 0$, $f'$ è strettamente crescente e assume ogni valore reale. Quindi $f'(v) = p$ ha esattamente una soluzione $v(p)$, e $v$ è di classe $C^1$ con $v'(p) = 1/f''(v(p))$ per il teorema della funzione inversa. Allora
$$ g'(p) = v + pv'(p) - f'(v)v'(p) = v , \qquad g''(p) = v'(p) = \frac{1}{f''(v)} > 0 . $$
La funzione $g'$ assume ogni valore reale $v$, precisamente in $p = f'(v)$. Quindi la formula può essere usata per $g$. Il suo valore in $v$ è $vp - g(p)$ con $g'(p) = v$, cioè con $p = f'(v)$. Questo dà $vp - (pv - f(v)) = f(v)$.
:::

::: solution exr:hmec-charge
Scrivi $v_i = (p_i - eA_i)/m$. La prima metà delle equazioni di Hamilton è $x_i' = \partial H/\partial p_i = v_i$. La seconda metà è
$$ p_i' = -\frac{\partial H}{\partial x_i} = e\sum_jv_j\frac{\partial A_j}{\partial x_i} - e\frac{\partial\phi}{\partial x_i} . $$
Lungo il moto $\frac{d}{dt}A_i = \partial A_i/\partial t + \sum_jv_j\,\partial A_i/\partial x_j$. Da $mv_i = p_i - eA_i$,
$$ mv_i' = e\Bigl( -\frac{\partial\phi}{\partial x_i} - \frac{\partial A_i}{\partial t} \Bigr) + e\sum_jv_j\Bigl( \frac{\partial A_j}{\partial x_i} - \frac{\partial A_i}{\partial x_j} \Bigr) . $$
La prima parentesi è la componente $E_i$ del campo elettrico. Per $i = 1$ la somma è $v_2(\partial_1A_2 - \partial_2A_1) - v_3(\partial_3A_1 - \partial_1A_3) = v_2B_3 - v_3B_2$, la prima componente di $\mathbf{v} \times \mathbf{B}$. Le altre due si ottengono con un cambio ciclico degli indici.
:::

::: solution exr:hmec-levels
Poiché $\frac12p^2 \ge 0$ e $-\cos q \ge -1$, si distinguono questi casi.

- Per $E < -1$ l'insieme è vuoto.
- Per $E = -1$ è lo stato di quiete $(0, 0)$, che è un'orbita.
- Per $-1 < E < 1$ è una curva chiusa attorno a $(0, 0)$, con $\lvert q\rvert \le \arccos(-E)$. Non c'è nessuno stato di quiete, quindi è un'orbita, un'oscillazione.
- Per $E = 1$ è lo stato di quiete $(\pi, 0)$ insieme alle due curve $p = \pm2\cos(q/2)$, $\lvert q\rvert < \pi$. Sono tre orbite. Complessivamente formano una figura a otto disegnata attorno al cilindro.
- Per $E > 1$ è dato dai due grafici $p = \pm\sqrt{2(E + \cos q)}$, due curve chiuse attorno al cilindro. Sono due orbite, le rotazioni nei due sensi.
:::

::: solution exr:hmec-linear
Sia $H(\mathbf{x}) = \frac12\mathbf{x} \cdot S\mathbf{x}$. Poiché $S$ è simmetrica, $\nabla H = S\mathbf{x}$, e $\mathbf{x}' = J\nabla H = JS\mathbf{x}$. La traccia di una matrice e quella della sua trasposta sono uguali, quindi
$$ \operatorname{tr}(JS) = \operatorname{tr}\bigl( (JS)^{\mathsf T} \bigr) = \operatorname{tr}(SJ^{\mathsf T}) = -\operatorname{tr}(SJ) = -\operatorname{tr}(JS) . $$
Quindi $\operatorname{tr}(JS) = 0$, e $\det e^{tJS} = e^{t\operatorname{tr}(JS)} = 1$ per l'@eq:dep-det-exp.
:::

::: solution exr:hmec-linear-term
$p = v + A(q)$, con l'inversa liscia $v = p - A(q)$. Quindi $L$ è iperregolare e
$$ H = p \cdot v - \tfrac12\lvert v\rvert^2 - A \cdot v = \tfrac12\lvert v\rvert^2 = \tfrac12\lvert p - A(q)\rvert^2 . $$
Le equazioni di Lagrange sono $\frac{d}{dt}(q' + A(q)) = \nabla_q(A(q) \cdot v)$ con $v = q'$. Il primo membro è $q'' + DA\,q'$, e il secondo è $DA^{\mathsf T}q'$. Quindi $q'' = (DA^{\mathsf T} - DA)q'$. Se $A = \nabla\chi$, allora $DA$ è l'hessiana di $\chi$, che è simmetrica. Quindi $q'' = 0$, e i moti sono moti rettilinei uniformi.
:::

::: solution exr:hmec-scaling
$F^*(dq \wedge dp) = d(aq) \wedge d(p/a) = dq \wedge dp$, quindi $F$ conserva $\omega$ per ogni $a$. Sia $H'(q, p) = \frac12\nu(q^2 + p^2)$. Allora $H' \circ F = \frac12(\nu a^2q^2 + \nu p^2/a^2)$, e ciò coincide con $H$ per $a = \sqrt\nu$. Per la parte 2 della @prop:hmec-coordinates, $F$ trasforma i moti di $H$ in quelli di $H'$. L'orbita di $H'$ con energia $E$ è la circonferenza di raggio $\sqrt{2E/\nu}$, con area $2\pi E/\nu$. Poiché $F$ conserva l'area, l'orbita di $H$ ha anch'essa area $2\pi E/\nu$ al suo interno. Il periodo è $2\pi/\nu$, la derivata dell'area rispetto a $E$.
:::

::: solution exr:hmec-equations
Nelle variabili $(t, q, v)$, con $p_i = \partial L/\partial v^i$,
$$ dH = \sum_i\Bigl( v^i\,dp_i + p_i\,dv^i - \frac{\partial L}{\partial q^i}dq^i - \frac{\partial L}{\partial v^i}dv^i \Bigr) - \frac{\partial L}{\partial t}dt = \sum_i\Bigl( v^i\,dp_i - \frac{\partial L}{\partial q^i}dq^i \Bigr) - \frac{\partial L}{\partial t}dt . $$
Poiché $L$ è iperregolare, $(t, q, p)$ sono anch'esse coordinate, e in esse
$$ dH = \sum_i\Bigl( \frac{\partial H}{\partial p_i}dp_i + \frac{\partial H}{\partial q^i}dq^i \Bigr) + \frac{\partial H}{\partial t}dt . $$
I differenziali delle coordinate sono indipendenti. Quindi $\partial H/\partial p_i = v^i$, $\partial H/\partial q^i = -\partial L/\partial q^i$ e $\partial H/\partial t = -\partial L/\partial t$.

Parte 1: lungo $(q, p)(t) = \mathbb{F}L(q, q')$ si ha $v = q'$, quindi $q'^i = \partial H/\partial p_i$ vale sempre. L'equazione $p_i' = -\partial H/\partial q^i$ dice $\frac{d}{dt}\partial L/\partial v^i = \partial L/\partial q^i$, che è l'equazione di Lagrange. Parte 3: sostituisci una soluzione nella seconda formula per $dH$. Allora $dH/dt = \sum(q'^ip_i' - p_i'q'^i) + \partial H/\partial t = \partial H/\partial t$.
:::

::: solution exr:hmec-recurrence
Sia $U$ un sottoinsieme aperto non vuoto del toro, e sia $K \subseteq U$ un cubo chiuso di lato $a < 1$. Le immagini $K, \Phi(K), \dots, \Phi^N(K)$ hanno tutte volume $a^d$. Per vederlo, dividi $K$ in un numero finito di cubetti piccoli le cui immagini stanno nelle carte, e usa il @thm:change-of-variables e la @prop:volume-additive. Se $N + 1 > 1/a^d$, le immagini non possono essere a due a due disgiunte, poiché il toro ha volume $1$. Quindi $\Phi^i(x') = \Phi^j(x)$ con $i < j \le N$ e $x, x' \in K$. Poiché $\Phi^i$ è iniettiva, $\Phi^{j-i}(x) \in K$. Questo è la parte 1. Le potenze $\Phi^m$ soddisfano le stesse ipotesi. Quindi le palle annidate nella dimostrazione della parte 2 possono essere scelte nello stesso modo, e sono sottoinsiemi compatti del toro. Questo dà $y \in U$ e $k_1 < k_2 < \cdots$ con $\Phi^{k_i}(y) \to y$.

Per $\Phi(x) = x + \alpha$ si ha $\Phi^k(x) - x = k\alpha$ sul toro, per ogni $x$. Da $\Phi^{k_i}(y) \to y$ segue $k_i\alpha \to 0$ sul toro. Quindi $\Phi^{k_i}(x) = x + k_i\alpha \to x$ per ogni $x$, con gli stessi numeri $k_i$.
:::

::: solution exr:hmec-liouville
Le equazioni di Hamilton sono $z' = J\nabla H(t, z)$. La derivata del secondo membro rispetto a $z$ è $JS(t)$, con $S(t)$ l'hessiana di $H(t, \cdot)$ nel punto $\Phi_{t,s}(z)$. Per il @thm:dep-differentiable, $X' = JS(t)X$ e $X(s) = I$. Si usano $J^{\mathsf T} = -J$, $J^2 = -I$ e $S^{\mathsf T} = S$:
$$ (X^{\mathsf T}JX)' = X^{\mathsf T}SJ^{\mathsf T}JX + X^{\mathsf T}JJSX = X^{\mathsf T}SX - X^{\mathsf T}SX = 0 . $$
Quindi $X^{\mathsf T}JX$ conserva il suo valore iniziale $J$. Prendendo i determinanti, $(\det X)^2\det J = \det J$ con $\det J \ne 0$, quindi $\det X = \pm1$. La funzione $\det X(t)$ è continua e vale $1$ in $t = s$, quindi vale $1$.

L'applicazione $\Phi_{t,s}$ è un diffeomorfismo dell'insieme aperto $P_{t,s}$ su $P_{s,t}$. Per un insieme compatto $D \subseteq P_{t,s}$ di Jordan misurabile, il @thm:change-of-variables con $f = 1$ dà $\operatorname{vol}\Phi_{t,s}(D) = \int_D\lvert\det D\Phi_{t,s}\rvert = \operatorname{vol}D$.
:::

::: solution exr:hmec-damped
Sia $H = \lvert p\rvert^2/(2m) + U(q)$, e sia $R = \begin{pmatrix} 0 & 0 \\ 0 & I \end{pmatrix}$ la proiezione sui momenti. Il sistema è $z' = J\nabla H - cRz$, quindi $X' = (JS - cR)X$ con $S$ l'hessiana di $H$. Come nella soluzione precedente, i termini con $S$ si cancellano, e
$$ (X^{\mathsf T}JX)' = -c\,X^{\mathsf T}(RJ + JR)X . $$
Calcoliamo $RJ = \begin{pmatrix} 0 & 0 \\ -I & 0 \end{pmatrix}$ e $JR = \begin{pmatrix} 0 & I \\ 0 & 0 \end{pmatrix}$, quindi $RJ + JR = J$. Quindi $Z = X^{\mathsf T}JX$ soddisfa $Z' = -cZ$ e $Z(0) = J$, da cui $Z = e^{-ct}J$. Poiché $\omega(a, b) = a \cdot Jb$, questo dà $\Phi_t^*\,\omega = e^{-ct}\omega$.

Le matrici hanno dimensione $2n$, quindi i determinanti danno $(\det X)^2 = e^{-2nct}$. Poiché $\det X$ è continuo, non è mai $0$ e vale $1$ in $t = 0$, ottieni $\det X = e^{-nct}$. Per il @thm:change-of-variables il volume di $\Phi_t(D)$ è $e^{-nct}\operatorname{vol}(D)$.
:::

::: solution exr:hmec-liouville1838
1. Sia $\rho_i$ la riga $i$, con elementi $\partial x^{(i-1)}/\partial a_k$. La derivata di un determinante è la somma degli $n$ determinanti in cui una riga è sostituita dalla sua derivata. Per $i < n$ si ha $\rho_i' = \rho_{i+1}$, quindi questo determinante ha due righe uguali e vale $0$. Si deriva l'equazione $x^{(n)} = P$ rispetto ad $a_k$. Si ottiene
    $$ \rho_n' = \sum_{j=1}^n\frac{\partial P}{\partial x^{(j-1)}}\,\rho_j . $$
    I termini con $j < n$ danno determinanti con due righe proporzionali. Resta solo $j = n$, e $u' = u\,\partial P/\partial x^{(n-1)}$.
2. Se $P$ non contiene $x^{(n-1)}$, allora $u' = 0$. Se $a_k = x^{(k-1)}(t_0)$, la matrice è l'identità in $t_0$, quindi $u(t_0) = 1$, e $u = 1$ a ogni istante.
3. Qui $n = 2$ e $P = F(t, q)/m$ non contiene $q'$. Prendi i valori iniziali di $q$ e $q'$ come costanti. Per la parte 2 la derivata dell'applicazione dai valori iniziali $(q, q')$ allo stato $(q, q')$ al tempo $t$ ha determinante $1$. Il passaggio da $q'$ a $p = mq'$ moltiplica tutte le aree per $m$, sia all'inizio sia al tempo $t$. Quindi l'applicazione nel piano delle $q$ e delle $p$ ha anch'essa determinante $1$, e conserva l'area per il @thm:change-of-variables.
:::

::: solution exr:hmec-poincare1890
1. Supponi che $\Phi^i(x) = \Phi^j(z)$ con $x, z \in A$ e $i < j$. Poiché $\Phi^i$ è iniettiva, $x = \Phi^{j-i}(z)$. Ma $x \in K$ e $j - i \ge 1$, quindi $z$ non sta in $A$. Questa è una contraddizione.
2. Sia $C \subseteq A$ compatto e di Jordan misurabile con volume $\kappa$. Gli insiemi $C, \Phi(C), \dots, \Phi^N(C)$ sono a due a due disgiunti per la parte 1. Ognuno ha volume $\kappa$ per il @thm:change-of-variables. Stanno in una scatola di volume $V$, quindi $(N + 1)\kappa \le V$ per ogni $N$. Quindi $\kappa = 0$.
3. Usa l'applicazione $\Phi^h$ al posto di $\Phi$. Un punto $x$ del nuovo insieme soddisfa $(\Phi^h)^k(x) \notin K$ per ogni $k \ge 1$. Quindi il nuovo insieme è contenuto nell'insieme $A$ relativo a $\Phi^h$, e la parte 2 si applica.

I punti di $K$ che tornano solo un numero finito di volte sono l'unione degli insiemi della parte 3 su tutti gli $h$. Per dire che questa unione ha volume $0$ in un senso utile, serve una misura additiva sulle successioni di insiemi, come in N6.
:::

::: solution exr:hmec-compute
La chiamata `PhaseArea(Circle(Point{0, 1.4}, 0.5), Flow(Pendulum(0), 5, 500), 2000, 0)` del pacchetto dà l'area $0.785394$. Differisce da $\pi/4 = 0.785398$ per meno di $10^{-5}$. Il bordo ha lunghezza $6.82$ a questo istante, e la distanza massima tra due punti vicini è $0.008$. La maggior parte dell'errore deriva dal poligono, non dal metodo di Runge-Kutta.

Con `Pendulum(0.2)` e $8000$ punti l'area è $0.288932$. Ciò coincide con $e^{-1}\pi/4$ nelle cifre stampate.
:::

::: solution exr:hmec-lean
Prendi i determinanti in $AJA^{\mathsf T} = J$. Poiché $\det J$ è invertibile, $(\det A)^2 = 1$. Per matrici $2 \times 2$ l'elemento nella prima riga e seconda colonna di $A^{\mathsf T}JA = J$ è $ad - bc = 1$. Mathlib contiene anche l'enunciato generale $\det A = 1$, come `SymplecticGroup.det_eq_one`.

```lean
open Matrix

/-- A symplectic matrix has an invertible determinant. -/
theorem unit_det {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix (n ⊕ n) (n ⊕ n) ℝ) (hA : A ∈ symplecticGroup n ℝ) :
    IsUnit A.det := by
  have h := congrArg det (SymplecticGroup.mem_iff.mp hA)
  rw [det_mul, det_mul, det_transpose] at h
  have hJ : IsUnit (J n ℝ).det := isUnit_det_J n ℝ
  have h1 : A.det * A.det = 1 := by
    apply mul_right_cancel₀ hJ.ne_zero
    linarith
  exact IsUnit.of_mul_eq_one _ h1

/-- For one degree of freedom the determinant is 1. -/
theorem det_two (a b c d : ℝ)
    (h : !![a, b; c, d]ᵀ * !![0, 1; -1, 0] * !![a, b; c, d] = !![0, 1; -1, 0]) :
    a * d - b * c = 1 := by
  have h01 := congrFun (congrFun h 0) 1
  simp [Matrix.mul_apply, Fin.sum_univ_two] at h01
  linarith

/-- The general case is in Mathlib. -/
theorem det_one {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix (n ⊕ n) (n ⊕ n) ℝ) (hA : A ∈ symplecticGroup n ℝ) :
    A.det = 1 :=
  SymplecticGroup.det_eq_one hA
```
:::
