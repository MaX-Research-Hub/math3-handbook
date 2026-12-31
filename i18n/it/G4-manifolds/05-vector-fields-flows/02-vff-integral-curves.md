---
title: Curve integrali
source: content/G4-manifolds/05-vector-fields-flows/02-vff-integral-curves.md
source_hash: "d26d2b23"
translator: agent
reviewed_by: ""
---

Una linea di flusso di un campo in $\mathbb{R}^n$ è una curva la cui velocità è il campo in ognuno dei suoi punti (@def:flow-line). La stessa definizione funziona su una varietà, con la velocità della @def:tgt-velocity.

::: definition def:vff-integral-curve (Curva integrale)
Sia $X$ un campo vettoriale liscio su $M$. Una **curva integrale** di $X$ è una curva liscia $\gamma \colon J \to M$ su un intervallo aperto $J \subseteq \mathbb{R}$ tale che
$$ \gamma'(t) = X_{\gamma(t)} \qquad \text{per ogni } t \in J . $$ {#eq:vff-integral-curve}
Se $0 \in J$, il punto $\gamma(0)$ è il suo punto iniziale.
:::

::: lean def:vff-integral-curve
:::

In una carta $(U, (x^i))$ scrivi $\hat{\gamma}^i = x^i \circ \gamma$ per le coordinate della curva e $\hat{X}^i = X^i \circ \varphi^{-1}$ per le componenti del campo come funzioni su $\varphi(U)$. Per la @def:tgt-velocity, $\gamma'(t) = \sum_i (\hat{\gamma}^i)'(t) \, \partial/\partial x^i$. Quindi finché la curva resta in $U$, l'@eq:vff-integral-curve è il sistema di equazioni differenziali
$$ (\hat{\gamma}^i)'(t) = \hat{X}^i\big( \hat{\gamma}^1(t), \dots, \hat{\gamma}^n(t) \big) , \qquad i = 1, \dots, n . $$ {#eq:vff-ode}
Una curva integrale con punto iniziale $p$ è una soluzione del problema ai valori iniziali dell'@eq:vff-ode con $\hat{\gamma}(0) = \varphi(p)$, nel senso di N1 (@def:solution-ivp).

::: example ex:vff-latitude (Circoli di latitudine)
Le curve integrali del campo di rotazione $Z = (-y, x, 0)$ dell'@ex:vff-sphere-rotation sono i paralleli. Per un punto $p = (r\cos\alpha, r\sin\alpha, z_0)$ di $S^2$ con $r \ge 0$, la curva
$$ \gamma(t) = \big( r\cos(\alpha + t), \ r\sin(\alpha + t), \ z_0 \big) $$
sta su $S^2$ e ha velocità $(-r\sin(\alpha + t), r\cos(\alpha + t), 0) = Z_{\gamma(t)}$. La sua velocità come curva in $S^2$ è la sua velocità in $\mathbb{R}^3$, per la @prop:sie-tangent-subspace. Ai poli $r = 0$, la curva integrale è costante, come in ogni zero di un campo. Il riquadro (a) della @fig:vff-sphere-rotation disegna il campo lungo cinque paralleli.
:::

::: figure fig:vff-sphere-rotation {fig=g4-vff-sphere-rotation width=1.0}
(a) Il campo di rotazione $(-y, x, 0)$ su $S^2$ lungo cinque paralleli, con le sue curve integrali. I poli sono zeri del campo. (b) Il flusso di questo campo al tempo $\pi/3$ sposta un quadratino della sfera lungo i paralleli. È la rotazione di $\pi/3$ attorno all'asse $z$.
:::

## Esistenza e unicità

I teoremi di N3 danno le soluzioni dell'@eq:vff-ode. Richiedono una condizione di Lipschitz su tutto $\mathbb{R}^n$, quindi prima tronchiamo il campo.

::: lemma lem:vff-cutoff (Troncamento di un campo) {lean="none: this library has not stated it yet"}
Sia $F \colon W \to \mathbb{R}^n$ liscia su un insieme aperto $W \subseteq \mathbb{R}^n$, e sia $\bar{B}$ una palla chiusa in $W$. Esiste un'applicazione liscia $\tilde{F} \colon \mathbb{R}^n \to \mathbb{R}^n$ che coincide con $F$ su $\bar{B}$, è nulla fuori da un compatto di $W$, ed è [[lipschitz-map|Lipschitz]] su $\mathbb{R}^n$.
:::

::: proof
Prendi una palla chiusa più grande $\bar{B}'$ in $W$ con lo stesso centro, e una funzione liscia $\beta$ che vale $1$ su $\bar{B}$ e $0$ fuori da $\bar{B}'$, come nella dimostrazione del @lem:tgt-bump. Poni $\tilde{F} = \beta F$ su $W$ e $\tilde{F} = 0$ fuori da $W$. La sua derivata è continua e si annulla fuori da $\bar{B}'$, quindi è limitata da qualche $L$. Per la disuguaglianza del valore medio di N2, $|\tilde{F}(\mathbf{x}) - \tilde{F}(\mathbf{y})| \le L |\mathbf{x} - \mathbf{y}|$.
:::

::: theorem thm:vff-integral-curves (Curve integrali)
Sia $X$ un campo vettoriale liscio su $M$ e sia $p \in M$.

1. Esiste un $\varepsilon > 0$ e una curva integrale $\gamma \colon (-\varepsilon, \varepsilon) \to M$ di $X$ con $\gamma(0) = p$.
2. Due curve integrali di $X$ che coincidono in un instante coincidono sull'intersezione dei loro domini.
3. Esiste esattamente una curva integrale $\gamma_p \colon J_p \to M$ con $\gamma_p(0) = p$ il cui dominio $J_p$ contiene il dominio di ogni curva integrale che parte da $p$. Ognuna di queste curve è una restrizione di $\gamma_p$.
:::

::: proof
1. Prendi una carta $(U, \varphi)$ in $p$ e una palla chiusa $\bar{B}$ attorno a $\varphi(p)$ in $\varphi(U)$. Tronca il campo $\hat{X} = (\hat{X}^1, \dots, \hat{X}^n)$ con il @lem:vff-cutoff, ottenendo un'applicazione di Lipschitz $\tilde{X}$ che coincide con $\hat{X}$ su $\bar{B}$. Per il @thm:cmap-picard-lindelof su $[0, 1]$, e su $[-1, 0]$ dopo la sostituzione $t \mapsto -t$, il problema $\mathbf{y}' = \tilde{X}(\mathbf{y})$, $\mathbf{y}(0) = \varphi(p)$, ha una soluzione su $[-1, 1]$. È continua, quindi resta nella palla aperta $B$ per $|t| < \varepsilon$, per qualche $\varepsilon > 0$. Lì risolve l'@eq:vff-ode. La soluzione è di classe $C^1$, quindi $\hat{X}(\mathbf{y}(t))$ è di classe $C^1$, quindi $\mathbf{y}$ è di classe $C^2$, e così via: $\mathbf{y}$ è liscia. La curva $\gamma = \varphi^{-1} \circ \mathbf{y}$ è la curva integrale che cerchiamo.
2. Siano $\gamma_1$ e $\gamma_2$ curve integrali su $J_1$ e $J_2$ che coincidono nell'istante $t_0$. Sia $S$ l'insieme dei $t \in J_1 \cap J_2$ con $\gamma_1(t) = \gamma_2(t)$. Contiene $t_0$. È chiuso in $J_1 \cap J_2$, poiché $M$ è di Hausdorff. È aperto: se $\gamma_1(t_1) = \gamma_2(t_1) = q$, prendi una carta in $q$ e un campo troncato $\tilde{X}$ come al punto 1. Intorno a $t_1$ tutte e due le curve restano nella palla dove $\tilde{X} = \hat{X}$, quindi tutte e due risolvono $\mathbf{y}' = \tilde{X}(\mathbf{y})$ con lo stesso valore in $t_1$. L'unicità nel @thm:cmap-picard-lindelof dà $\gamma_1 = \gamma_2$ intorno a $t_1$. L'intervallo $J_1 \cap J_2$ è connesso, quindi $S = J_1 \cap J_2$.
3. Sia $J_p$ l'unione dei domini di tutte le curve integrali che partono da $p$. È un intervallo aperto, come unione di intervalli aperti che contengono $0$. Per $t \in J_p$, poni $\gamma_p(t) = \gamma(t)$ per una qualsiasi di questi curve $\gamma$ il cui dominio contiene $t$. Per la parte 2 il valore non dipende dalla scelta di $\gamma$. Intorno a ogni $t$, $\gamma_p$ coincide con una curva integrale, quindi è una curva integrale.
:::

::: lean thm:vff-integral-curves
:::

La curva $\gamma_p$ è la **curva integrale massimale** di $X$ che parte da $p$. Massimale significa che non si può prolungare a una curva integrale su un intervallo più grande. In N2 una linea di flusso è richiesta solo di classe $C^1$, ma per l'argomento della parte 1 le linee di flusso di un campo liscio sono lisce.

## Flussi lineari sul toro

Sul toro le curve integrali di un campo costante sono rette nelle carte angolari. Il loro comportamento dipende dalla pendenza, come nella @fig:vff-kronecker.

::: proposition prop:vff-kronecker (Flussi di Kronecker) {lean="none: this library has not stated it yet"}
Sia $\alpha \in \mathbb{R}$ e sia $X = \partial/\partial u + \alpha \, \partial/\partial v$ sul toro $T^2$ dell'@eq:smf-torus. La curva integrale massimale per $\mathbf{x}(u_0, v_0)$ è
$$ \gamma(t) = \mathbf{x}(u_0 + t, \ v_0 + \alpha t) , \qquad t \in \mathbb{R} . $$ {#eq:vff-kronecker}

1. Se $\alpha = a/b$ con interi $a$ e $b > 0$, allora $\gamma(t + 2\pi b) = \gamma(t)$ per ogni $t$, e l'immagine di $\gamma$ è una curva chiusa.
2. Se $\alpha$ è irrazionale, allora $\gamma$ è iniettiva e la sua immagine è densa in $T^2$.
:::

::: proof
In una carta angolare che contiene $(u_0 + t, v_0 + \alpha t)$, la curva ha coordinate $u_0 + t$ e $v_0 + \alpha t$, le cui derivate sono $1$ e $\alpha$, le componenti di $X$. Quindi $\gamma$ è una curva integrale, definita su tutto $\mathbb{R}$, ed è massimale.

1. All'istante $t + 2\pi b$ gli angoli sono cresciuti di $2\pi b$ e $2\pi a$, e $\mathbf{x}$ ha periodo $2\pi$ in ogni angolo.
2. Il toro di rotazione è diffeomorfo a $S^1 \times S^1 \subseteq \mathbb{C}^2$ con $\mathbf{x}(u, v) \mapsto (e^{iu}, e^{iv})$. Con questa applicazione, $\gamma(2\pi s)$ diventa $(e^{iu_0} e^{2\pi i s}, e^{iv_0} e^{2\pi i \alpha s})$. Questa è la retta densa della @prop:sie-dense-line, moltiplicata per il punto costante $(e^{iu_0}, e^{iv_0})$. La moltiplicazione per un punto costante è un omeomorfismo di $S^1 \times S^1$, quindi conserva tutte e due le proprietà.
:::

Un flusso di questo tipo è un **flusso di Kronecker**, oppure un **flusso lineare sul toro**. Per $\alpha = 2/3$ la curva si chiude dopo che $u$ ha compiuto tre giri e $v$ due. Per $\alpha = \sqrt{2}$ non si chiude mai, e al crescere di $t$ si avvicina a ogni punto del toro.

::: figure fig:vff-kronecker {fig=g4-vff-kronecker width=1.0}
Curve integrali di $\partial/\partial u + \alpha \, \partial/\partial v$ sul toro con i raggi $2$ e $0.75$. (a) $\alpha = 2/3$, per $0 \le t \le 6\pi$: la curva si chiude. (b) $\alpha = \sqrt{2}$, per $0 \le t \le 60$: la curva non si chiude e i suoi giri si distribuiscono sulla superficie.
:::

## Curve che sfuggono

Una curva integrale può non esistere per tutti i tempi. Su $M = \mathbb{R}$, prendi il campo $X = x^2 \, \partial/\partial x$. Le sue curve integrali risolvono $x' = x^2$. Per $x_0 \ne 0$ la soluzione con $x(0) = x_0$ è
$$ x(t) = \frac{x_0}{1 - x_0 t} , $$ {#eq:vff-escape}
dato che la sua derivata è $x_0^2/(1 - x_0 t)^2 = x(t)^2$. Per $x_0 > 0$ è definita su $(-\infty, 1/x_0)$ e $x(t) \to \infty$ per $t \to 1/x_0$. Non può essere prolungata oltre $1/x_0$, poiché non è limitata in un intorno di quel tempo. Per $x_0 < 0$ è definita su $(1/x_0, \infty)$, e per $x_0 = 0$ è la curva costante su $\mathbb{R}$. La @fig:vff-escape disegna queste curve.

::: figure fig:vff-escape {fig=g4-vff-escape width=0.7}
Le curve integrali massimali $x(t) = x_0/(1 - x_0 t)$ di $x^2 \, \partial/\partial x$ su $\mathbb{R}$, per $x_0 = -2, -1, -\frac12, 0, \frac12, 1, 2$. Le curve con $x_0 > 0$ raggiungono l'infinito agli istanti tratteggiati $t = 1/x_0$. Le curve con $x_0 < 0$ vengono da $-\infty$ in $t = 1/x_0 < 0$ e tendono a $0$.
:::

Il campo $x^2 \, \partial/\partial x$ è liscio su tutto $\mathbb{R}$, ma cresce così in fretta che le sue curve lasciano ogni insieme limitato in tempo finito. La varietà $\mathbb{R}$ non è compatta, e la @sec:vff-complete mostra che questa è la ragione.

::: check chk:vff-integral-curves
1. Trova le curve integrali di $\partial/\partial x + y \, \partial/\partial y$ su $\mathbb{R}^2$.
2. L'immagine della curva @eq:vff-kronecker con $\alpha = -3/4$ è chiusa? Dopo quanto tempo ritorna al punto iniziale?
3. Su $\mathbb{R}$, trova la curva integrale massimale di $x^2 \, \partial/\partial x$ per $x_0 = -1$, e il suo dominio.
:::
