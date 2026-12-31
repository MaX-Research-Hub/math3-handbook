---
title: Il teorema di Rauch
source: content/G8-riemannian-geometry/09-comparison-theorems/03-rtop-rauch.md
source_hash: "210c4ac6"
translator: agent
reviewed_by: ""
---

Il confronto dell'hessiana è un enunciato su una varietà e una costante. Il teorema di Rauch confronta due varietà. Indichiamo con $K(\sigma)$ la curvatura di un piano $\sigma$, e contrassegniamo la seconda varietà con una tilde.

## Il confronto dei campi di Jacobi

::: theorem thm:rtop-rauch (Rauch)
Siano $M$ e $\tilde{M}$ varietà riemanniane di dimensioni $n, \tilde{n} \ge 2$, che possono essere diverse. Siano $\gamma \colon [0, b) \to M$ e $\tilde\gamma \colon [0, b) \to \tilde{M}$ geodetiche di velocità unitaria con
$$ K(\sigma) \le K(\tilde\sigma) \qquad \text{per ogni piano } \sigma \ni \gamma'(t) , \ \tilde\sigma \ni \tilde\gamma'(t) \text{ e ogni } t . $$ {#eq:rtop-order}
Supponi che $\tilde\gamma$ non abbia punti coniugati di $\tilde\gamma(0)$ per $0 < t < b$. Siano $J \ne 0$ e $\tilde{J}$ campi di Jacobi normali lungo $\gamma$ e $\tilde\gamma$ con $J(0) = 0$, $\tilde{J}(0) = 0$ e $|J'(0)| = |\tilde{J}'(0)|$. Allora su $(0, b)$
$$ |J| \ge |\tilde{J}| > 0 , \qquad \frac{|J|}{|\tilde{J}|} \text{ è crescente} . $$ {#eq:rtop-rauch}
In particolare $\gamma$ non ha punti coniugati di $\gamma(0)$ per $0 < t < b$.
:::

Questo è il **teorema di confronto di Rauch**: nella varietà con la curvatura minore le geodetiche si allontanano più in fretta. La parte tangenziale di un campo di Jacobi con $J(0) = 0$ è $t \langle J'(0), \gamma' \rangle \gamma'$ in ogni varietà (@eq:jac-tangential). Quindi la prima disuguaglianza vale anche per campi non normali, purché $\langle J'(0), \gamma' \rangle$ sia lo stesso in tutte e due le varietà.

::: proof
*Piano: poni la curvatura maggiore lungo $\gamma$ tra le due varietà, e usa tutte e due le parti della dimostrazione del @thm:rtop-hessian.*

Possiamo supporre che $|J'(0)| = 1$. I piani che contengono $\gamma'(t)$ appartengono ai versori $e \perp \gamma'(0)$, con trasporto parallelo lungo $\gamma$. Quindi la curvatura massima $\kappa(t)$ di questi piani è il massimo di una funzione continua su un compatto che non dipende da $t$, e $\kappa$ è continua. Per l'@eq:rtop-order si ha $\kappa(t) \le K(\tilde\sigma)$ per ogni $\tilde\sigma \ni \tilde\gamma'(t)$. Come nell'@eq:rtop-length
$$ |J|'' + \kappa |J| \ge 0 \qquad \text{dove } J \ne 0 . $$
Sia $0 < t_0 < b$ e sia $E$ il campo parallelo lungo $\tilde\gamma$ con $E(t_0) = \tilde{J}(t_0) / |\tilde{J}(t_0)|$. Poiché $\tilde\gamma$ non ha punti coniugati, $\tilde{U}$ è definito su $(0, b)$. Sia $u = \langle \tilde{U} E, E \rangle$. Per l'@eq:rtop-riccati si ha $u' + u^2 \le -\kappa$. Quindi $f = t \exp \int_0^t (u - \frac1s) \, ds$ è positiva con $f'' + \kappa f \le 0$ e $f'(0) = 1$. Per il @lem:rtop-sturm, con $\kappa$ al posto di tutte e due le funzioni $K$ e $\kappa$, ottieni $|J| \ge f > 0$ su $(0, b)$. In $t_0$
$$ \frac{|\tilde{J}|'}{|\tilde{J}|} = \langle \tilde{U} E, E \rangle = \frac{f'}{f} \le \frac{|J|'}{|J|} . $$
Questo vale per ogni $t_0$. Quindi la derivata di $\log \frac{|J|}{|\tilde{J}|}$ non è negativa. Poiché $\frac{|J|}{|\tilde{J}|} \to 1$ per $t \to 0$, la tesi segue.
:::

::: corollary cor:rtop-conjugate-distance (Il primo punto coniugato)
Sia $n \ge 2$, e sia $\gamma \colon [0, T] \to M$ una geodetica di velocità unitaria.

1. Se $K \le b$ con $b > 0$, allora non c'è alcun punto coniugato di $\gamma(0)$ su $\gamma$ per $0 < t < \frac{\pi}{\sqrt{b}}$.
2. Se $K \ge a > 0$ e $T \ge \frac{\pi}{\sqrt{a}}$, allora ce n'è uno con $0 < t \le \frac{\pi}{\sqrt{a}}$.
:::

::: proof
1. Confronta $\gamma$ con una geodetica della sfera di curvatura $b$. Lì $|\tilde{J}| = \mathrm{sn}_b > 0$ su $(0, D_b)$.

2. Supponi che non ci sia alcun punto coniugato per $0 < t < D_a$. Confronta una geodetica della sfera di curvatura $a$, nel ruolo di prima varietà, con $\gamma$. Un campo di Jacobi normale $\tilde{J}$ lungo $\gamma$ con $|\tilde{J}'(0)| = 1$ soddisfa $|\tilde{J}| \le \mathrm{sn}_a$ su $(0, D_a)$. Quindi $\tilde{J}(D_a) = 0$.
:::

In dimensione $1$ non ci sono campi normali né punti coniugati, quindi la parte 2 richiede $n \ge 2$.

## Lunghezze delle curve

Un campo di Jacobi con $J(0) = 0$ è la derivata di $\exp_p$ (@prop:jac-dexp). Quindi il teorema di Rauch confronta le applicazioni esponenziali di due varietà (@fig:rtop-rauch).

::: corollary cor:rtop-ball (Confronto con un modello su una palla)
Sia $M$ completa e connessa, $n \ge 2$, $K \le k$ e $0 < \rho \le \min(\operatorname{inj}(p), D_k)$. Sia $M_k^n$ lo spazio modello di curvatura $k$, $o \in M_k^n$, e $I \colon T_pM \to T_oM_k^n$ un'isometria lineare. Allora $\Phi = \exp_o \circ I \circ \exp_p^{-1}$ è un diffeomorfismo da $B_\rho(p)$ a $B_\rho(o)$ con
$$ |d\Phi(X)| \le |X| \qquad \text{per ogni } X . $$ {#eq:rtop-short}
Se una cerniera in $p$ ha lati $a, b < \rho$, l'angolo $\alpha$ e una distanza terminale $d$ con $a + b + d < 2\rho$, allora $d \ge \operatorname{side}_k(a, b, \alpha)$.
:::

::: proof
Sia $x = \exp_p v \ne p$ e $X \in T_xM$. Per il lemma di Gauss tutte e due le applicazioni esponenziali conservano la parte radiale di un vettore e l'ortogonalità tra questa e il resto. Quindi sia $X$ ortogonale a $\gamma'$, dove $\gamma$ è la geodetica di velocità unitaria da $p$ a $x$. Allora $X = J(|v|)$ per un campo di Jacobi normale $J$ con $J(0) = 0$, e $d\Phi(X) = \tilde{J}(|v|)$ con $\tilde{J}(0) = 0$ e $\tilde{J}'(0) = I J'(0)$. Ora usa il @thm:rtop-rauch.

Un punto $x$ su una curva minima tra gli estremi della cerniera soddisfa $d(p, x) \le \frac12 (a + b + d) < \rho$, per la disuguaglianza triangolare su ognuna delle due parti della curva. Quindi $\Phi$ manda questa curva su una curva non più lunga di $d$. Unisce gli estremi di una cerniera in $M_k^n$ con gli stessi lati e lo stesso angolo. Questa cerniera sta in una copia totalmente geodetica di $M_k^2$, quindi la distanza tra i suoi estremi è $\operatorname{side}_k(a, b, \alpha)$.
:::

::: figure fig:rtop-rauch {fig=g8-rtop-rauch width=1.0}
Le immagini dell'arco $|v| = 1.2$ con angolo $1.2$ nel piano tangente con le applicazioni esponenziali di due superfici. (a) Il paraboloide $z = \frac12 (x^2 + y^2)$ nel suo punto più basso, dove $0 < K \le 1$. L'arco ha lunghezza $1.2439$. (b) La sfera unitaria. L'arco ha lunghezza $1.1184$, e nel piano tangente ha $1.44$.
:::

Per $K \ge k$ lo stesso ragionamento dà $|d\Phi(X)| \ge |X|$. Ma allora ottieni una maggiorazione per $d$ solo se la curva minima nel modello proviene da una curva nella palla. Il teorema di Toponogov non ha questa restrizione.

## La variante di Berger

Il teorema di Rauch tratta geodetiche uscenti da un punto. Per geodetiche che partono parallele tra loro, servono gli altri dati iniziali del @lem:rtop-sturm.

::: proposition prop:rtop-berger (Berger)
Siano $\gamma$ e $\tilde\gamma$ geodetiche che soddisfano l'@eq:rtop-order. Siano $J \ne 0$ e $\tilde{J}$ campi di Jacobi normali lungo queste geodetiche con $J'(0) = 0$, $\tilde{J}'(0) = 0$ e $|J(0)| = |\tilde{J}(0)|$. Supponi che nessun campo di Jacobi normale $\tilde{V} \ne 0$ lungo $\tilde\gamma$ con $\tilde{V}'(0) = 0$ abbia uno zero in $(0, b)$. Allora $|J| \ge |\tilde{J}| > 0$ su $(0, b)$, e $\frac{|J|}{|\tilde{J}|}$ è crescente.
:::

L'ultima ipotesi dice che l'ipersuperficie di tutti i $\exp(v)$ con $v \perp \tilde\gamma'(0)$ piccolo non ha un punto focale su $\tilde\gamma$ prima di $b$ (@def:jac-focal). La sua seconda forma fondamentale è $0$ in $\tilde\gamma(0)$.

::: proof
In un riferimento ortonormale parallelo, sia $B$ la matrice dei campi di Jacobi normali lungo $\tilde\gamma$ con $B(0) = 1$ e $B'(0) = 0$. È invertibile su $[0, b)$. La costante $B'^{\mathsf{T}} B - B^{\mathsf{T}} B'$ del @lem:jac-wronskian è $0$. Quindi $\tilde{U} = B' B^{-1}$ è simmetrico con $\tilde{U}(0) = 0$, e soddisfa l'@eq:jac-radial con la curvatura lungo $\tilde\gamma$, con lo stesso calcolo. Ora ripeti la dimostrazione del @thm:rtop-rauch con questo $\tilde{U}$ e $f = \exp \int_0^t u \, ds$, per cui $f(0) = 1$ e $f'(0) = 0$.
:::

::: example ex:rtop-parallel (Curve a distanza costante)
Sia $c \colon [0, L] \to M$ una geodetica di velocità unitaria e $E \perp c'$ un campo unitario parallelo lungo $c$. Considera le curve $c_t(s) = \exp(tE(s))$. Per $s$ fisso, il campo $J = \partial_s c_t(s)$ lungo $t \mapsto c_t(s)$ ha $J(0) = c'(s)$ e $J'(0) = \nabla_{c'} E = 0$, ed è normale. In $M_k^2$ la sua lunghezza è $\mathrm{cs}_k(t)$. Quindi per $K \le k$ ottieni $L(c_t) \ge \mathrm{cs}_k(t) L$ per $t < \frac12 D_k$. Per $K \ge k$ ottieni $L(c_t) \le \mathrm{cs}_k(t) L$, ma solo fino al primo punto focale.

Sullo sferoide della @fig:svar-synge si ha $0.36 \le K \le \frac{1}{0.36}$. Il suo equatore ha lunghezza $2\pi$, e la curva alla distanza $0.4$ ha lunghezza $5.153$. Questo è compreso tra $2\pi \cos\frac{0.4}{0.6} = 4.938$ e $2\pi \cos(0.6 \cdot 0.4) = 6.103$.
:::

::: check chk:rtop-rauch
1. Sia $K \le 0$. Che cosa dice il @thm:rtop-rauch su $|J|$, in confronto con $\mathbb{R}^n$?
2. Quale varietà nel teorema non deve avere punti coniugati? Confronta $S^2$ con $\mathbb{R}^2$ per vedere che l'altra scelta non sarebbe sufficiente.
3. Nel @cor:rtop-conjugate-distance, trova tutti e due i limiti per $\mathbb{C}P^n$, $n \ge 2$. Quali distanze compaiono davvero?
:::
