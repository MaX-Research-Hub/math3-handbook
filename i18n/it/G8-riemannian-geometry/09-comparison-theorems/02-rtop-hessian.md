---
title: Confronto di Sturm e hessiana
source: content/G8-riemannian-geometry/09-comparison-theorems/02-rtop-hessian.md
source_hash: "adc9319b"
translator: agent
reviewed_by: ""
---

## Due equazioni del secondo ordine

::: lemma lem:rtop-sturm (Confronto di Sturm)
Siano $K \ge \kappa$ funzioni continue su $[0, b)$, dove $0 < b \le \infty$. Siano $f$ e $g$ continue su $[0, b)$ con gli stessi dati iniziali: per $t \to 0$, oppure $f, g \to 0$ e $f', g' \to 1$, oppure $f, g \to 1$ e $f', g' \to 0$. Supponi che su $(0, b)$

1. $f$ è positiva e di classe $C^2$ con $f'' + Kf \le 0$;
2. $g$ è di classe $C^2$ con $g'' + \kappa g \ge 0$ in un intorno di ogni $t$ con $g(t) > 0$.

Allora su $(0, b)$
$$ g \ge f > 0 , \qquad \frac{f}{g} \text{ è decrescente} , \qquad \frac{f'}{f} \le \frac{g'}{g} . $$ {#eq:rtop-sturm}
La disuguaglianza finale è stretta in $t$ se $K > \kappa$ in qualche punto di $(0, t)$.
:::

Una funzione decrescente può essere costante su un intervallo.

::: proof
*Idea: la funzione $f'g - fg'$ non può crescere.*

Per i dati iniziali, $g > 0$ su qualche intervallo $(0, b_1)$. Prendi il più grande $b_1 \le b$. Su $(0, b_1)$ poni $W = f'g - fg'$. Allora
$$ W' = f''g - fg'' \le -Kfg + \kappa fg \le 0 , $$ {#eq:rtop-wronskian}
e $W(t) \to 0$ per $t \to 0$, per tutti e due i tipi di dati iniziali. Quindi $W \le 0$. Questa è la disuguaglianza finale dell'@eq:rtop-sturm, e dà $(\frac{f}{g})' = \frac{W}{g^2} \le 0$. Per $t \to 0$ il rapporto $\frac{f}{g}$ tende a $1$, quindi $f \le g$ su $(0, b_1)$. Se $b_1 < b$, allora $g(b_1) \ge f(b_1) > 0$ per continuità, e $b_1$ non era il più grande. Quindi $b_1 = b$. Se $K > \kappa$ in un punto, allora lì $W' < 0$, e $W < 0$ da lì in poi.
:::

Quindi la soluzione con il $K$ più grande è più piccola ed è la prima a raggiungere $0$ (@fig:rtop-sturm). Se $f'' + Kf = 0$ e $g'' + \kappa g = 0$ con $f(0) = g(0) = 0$, allora $g$ non ha zeri prima del primo zero di $f$. Questo è il teorema classico di Sturm. Usiamo il lemma per le lunghezze dei campi di Jacobi e per funzioni analoghe lungo una geodetica, e chiamiamo questo **confronto di Sturm lungo una geodetica**.

::: figure fig:rtop-sturm {fig=g8-rtop-sturm width=1.0}
(a) La soluzione di $f'' + Kf = 0$ con $f(0) = 0$, $f'(0) = 1$ per $K(t) = \frac34 + \frac14 \sin 3t$ (linea spessa). Poiché $\frac12 \le K \le 1$, la soluzione sta tra $\sin t$ (sotto) e $\sqrt2 \sin\frac{t}{\sqrt2}$ (sopra). Il suo primo zero $3.6446$ è compreso tra $\pi$ e $\sqrt2 \, \pi$. (b) I rapporti $\frac{f'}{f}$ delle tre funzioni seguono lo stesso ordine.
:::

## L'hessiana della distanza

Sia $M$ completa e connessa, $n \ge 2$, $p \in M$ e $r(x) = d(p, x)$. Per il @thm:svar-cut-domain, $r = |\exp_p^{-1}|$ è liscia su $M \setminus (\operatorname{Cut}(p) \cup \{p\})$. Per il lemma di Gauss, il suo gradiente è la velocità $\partial_r$ delle geodetiche di velocità unitaria da $p$. Poiché $\nabla_{\partial_r} \partial_r = 0$, vale $\operatorname{Hess} r(\partial_r, \cdot) = 0$. Per $w \perp \partial_r$ in $\gamma(t)$, il testo dopo la @prop:jac-radial mostra che $\nabla_w \partial_r = U(t) w$, quindi
$$ \operatorname{Hess} r(w, w) = \langle U(t) w, w \rangle . $$ {#eq:rtop-hess-u}
In $M_k^2$ si ha $U = \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$. Il teorema seguente è il **teorema di confronto dell'hessiana**. Una disuguaglianza tra forme bilineari simmetriche significa che vale per ogni coppia $(w, w)$.

::: theorem thm:rtop-hessian (Confronto dell'hessiana)
Sia $M$ completa e connessa, $n \ge 2$, $p \in M$, $r = d(p, \cdot)$ e $k \in \mathbb{R}$.

1. Se $K \ge k$, allora su $M \setminus (\operatorname{Cut}(p) \cup \{p\})$ si ha $r < D_k$ e
$$ \operatorname{Hess} r \le \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)} \, (g - dr^2) . $$ {#eq:rtop-hess-upper}
2. Se $K \le k$, allora nei punti di $M \setminus (\operatorname{Cut}(p) \cup \{p\})$ con $r < D_k$
$$ \operatorname{Hess} r \ge \frac{\mathrm{cs}_k(r)}{\mathrm{sn}_k(r)} \, (g - dr^2) . $$ {#eq:rtop-hess-lower}

In $\gamma(t)$, dove $\gamma$ è la geodetica di velocità unitaria da $p$, basta che la limitazione di $K$ valga per i piani che contengono $\gamma'(s)$, $0 \le s \le t$. Se è stretta per tutti questi piani in un $s \in (0, t)$, allora l'@eq:rtop-hess-upper e l'@eq:rtop-hess-lower sono strette per $w \perp \gamma'(t)$, $w \ne 0$.
:::

::: proof
Tutti e due i membri sono $0$ se un argomento è $\partial_r$. Quindi sia $\gamma = \gamma_\xi$, $0 < t_0 < c(\xi)$, e sia $w \perp \gamma'(t_0)$ un versore. Fino a $c(\xi)$ non ci sono punti coniugati (@thm:svar-cut-characterization), quindi $U$ è definito su $(0, c(\xi))$.

*1.* Sia $E$ il campo parallelo lungo $\gamma$ con $E(t_0) = w$, e $u = \langle UE, E \rangle$. Per l'@eq:jac-radial e la disuguaglianza di Cauchy-Schwarz
$$ u' = -|UE|^2 - K(E, \gamma') \le -u^2 - K(E, \gamma') . $$ {#eq:rtop-riccati}
Per la @prop:jac-radial, $u = \frac{1}{t} + O(t)$. Quindi $f(t) = t \exp \int_0^t (u(s) - \frac{1}{s}) \, ds$ è definita e positiva su $(0, c(\xi))$. Soddisfa $f' = uf$, quindi $f \to 0$ e $f' \to 1$ per $t \to 0$, e $f'' = (u' + u^2) f \le -K(E, \gamma') f$. Confronta $f$ con $\mathrm{sn}_k$ con il @lem:rtop-sturm, con $\kappa = k$. Ottieni $\mathrm{sn}_k \ge f > 0$ su $(0, c(\xi))$, quindi $c(\xi) \le D_k$. Inoltre $u = \frac{f'}{f} \le \frac{\mathrm{cs}_k}{\mathrm{sn}_k}$. In $t_0$ questa è la tesi.

*2.* Sia $J$ il campo di Jacobi normale con $J(0) = 0$ e $J(t_0) = w$. Non ha zeri in $(0, c(\xi))$. Lì $|J|' = \frac{\langle J, J' \rangle}{|J|}$ e
$$ |J|'' = \frac{|J'|^2 |J|^2 - \langle J, J' \rangle^2}{|J|^3} - \frac{\langle R(J, \gamma')\gamma', J \rangle}{|J|} \ge -K(J, \gamma') \, |J| \ge -k|J| . $$ {#eq:rtop-length}
Confronta $\mathrm{sn}_k$ con $\frac{|J|}{|J'(0)|}$ con il @lem:rtop-sturm, con $\kappa = K(J, \gamma')$, sulla parte di $(0, c(\xi))$ inferiore a $D_k$. Poiché $J' = UJ$, il lemma dà
$$ \frac{\mathrm{cs}_k}{\mathrm{sn}_k} \le \frac{|J|'}{|J|} = \frac{\langle UJ, J \rangle}{|J|^2} . $$
In $t_0$ questa è la tesi. In tutte e due le parti, l'ultima frase del @lem:rtop-sturm dà la disuguaglianza stretta.
:::

La funzione $\mathrm{md}_k \circ r$ è migliore di $r$, perché tratta tutte le direzioni nello stesso modo. Per l'@eq:rtop-md, la sua hessiana è $\mathrm{sn}_k(r) \operatorname{Hess} r + \mathrm{cs}_k(r) \, dr^2$. Quindi per $K \ge k$, su $M \setminus \operatorname{Cut}(p)$,
$$ \operatorname{Hess}(\mathrm{md}_k \circ r) \le \mathrm{cs}_k(r) \, g . $$ {#eq:rtop-md-hessian}
In $p$ vale per continuità, poiché lì $r^2$ è liscia e $\mathrm{md}_k(r)$ è una funzione liscia di $r^2$. Per $K \le k$ e $r < D_k$ vale la disuguaglianza opposta.

::: example ex:rtop-paraboloid-circle (Una circonferenza su un paraboloide)
Su $z = \frac12 (x^2 + y^2)$ sia $p$ il punto più basso. La curva $z = \frac12$ è la circonferenza di raggio $1$ attorno all'asse, e i suoi punti hanno distanza $r = \frac12(\sqrt2 + \operatorname{arsinh} 1) = 1.14779$ da $p$ (@ex:svar-paraboloid). In una metrica $dr^2 + f(r)^2 d\theta^2$ i campi di Jacobi dal centro sono $f(r)$ volte un campo parallelo, quindi $\operatorname{Hess} r = \frac{f'}{f}$ sulla tangente di una circonferenza. Qui $f$ è la distanza dall'asse, e $\frac{f'}{f} = \frac{1}{\sqrt2} = 0.70711$. Poiché $0 < K \le 1$, questo numero deve stare tra $\cot r = 0.45018$ e $\frac1r = 0.87124$.
:::

::: check chk:rtop-hessian
1. Quale parte del @thm:rtop-hessian vale su $\mathbb{C}P^n$ con $1 \le K \le 4$, per quale $k$, e fino a quale $r$?
2. Perché $r < D_k$ è un'ipotesi nella parte 2 e non nella parte 1?
3. Sia $K \ge 0$. Dimostra che $\frac12 r^2$ ha $\operatorname{Hess}(\frac12 r^2) \le g$ lontano dal luogo di taglio. Quando c'è uguaglianza?
:::
