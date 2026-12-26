---
title: Quantità conservate
source: content/N9-partial-differential-equations/02-transport-characteristics/05-pfo-continuity.md
source_hash: "3decfefd"
translator: agent
reviewed_by: ""
---

L'equazione di trasporto trasporta valori: il numero $u$ resta lo stesso lungo la traiettoria di una particella. Una densità si comporta diversamente. Se le particelle si accumulano, la densità aumenta, anche se non viene aggiunta nessuna particella. La quantità che resta costante è la massa totale.

Sia $\rho(x, t)$ la densità di una sostanza che si muove con velocità $b(x)$. La legge di bilancio di N2 dà l'[[continuity-equation|equazione di continuità]]
$$ \rho_t + \operatorname{div}(\rho b) = 0 . $$ {#eq:pfo-continuity}
Per la regola del prodotto vale $\rho_t + b \cdot \nabla \rho = -(\operatorname{div} b) \rho$. Quindi è un'equazione di trasporto con una sorgente, e le due equazioni coincidono se e solo se $(\operatorname{div} b) \rho = 0$. Lungo la traiettoria di una particella, $z(t) = \rho(\varphi_t(\xi), t)$ soddisfa
$$ z' = -(\operatorname{div} b)(\varphi_t(\xi)) \, z . $$ {#eq:pfo-density-ode}
Un flusso che si espande rende la densità minore.

La [[liouville-formula|formula di Liouville]] dà alla soluzione una forma geometrica. Sia $J_t(\xi) = \det D\varphi_t(\xi)$ il determinante jacobiano del flusso. Indica di quanto un piccolo volume in $\xi$ si è espanso al tempo $t$, e
$$ J_t(\xi) = \exp \int_0^t (\operatorname{div} b)(\varphi_s(\xi)) \, ds > 0 . $$ {#eq:pfo-jacobian}

::: proposition prop:pfo-continuity (La densità trasportata da un flusso) {lean="none: needs the Liouville formula for the Jacobian of a flow, which Mathlib does not have"}
Sia $b \colon \mathbb{R}^n \to \mathbb{R}^n$ di classe $C^2$, supponi che ogni soluzione massimale di $x' = b(x)$ esista per ogni tempo, e sia $\rho_0 \in C^1(\mathbb{R}^n)$. Allora l'@eq:pfo-continuity ha una e una sola soluzione $\rho$ di classe $C^1$ su $\mathbb{R}^n \times [0, \infty)$ con $\rho(x, 0) = \rho_0(x)$, vale a dire
$$ \rho(x, t) = \rho_0\big( \varphi_{-t}(x) \big) \, J_{-t}(x) , \qquad J_{-t}(x) = \det D\varphi_{-t}(x) . $$ {#eq:pfo-density}
Se $A \subseteq \mathbb{R}^n$ è misurabile e $\rho_0$ è integrabile su $A$, allora
$$ \int_{\varphi_t(A)} \rho(x, t) \, dx = \int_A \rho_0(\xi) \, d\xi \qquad (t \ge 0) . $$ {#eq:pfo-mass}
:::

::: proof
Unicità. Sia $\rho$ una soluzione. Per l'@eq:pfo-density-ode e l'@eq:pfo-jacobian
$$ \rho(\varphi_t(\xi), t) = \rho_0(\xi) \exp \Big( -\int_0^t (\operatorname{div} b)(\varphi_s(\xi)) \, ds \Big) = \frac{\rho_0(\xi)}{J_t(\xi)} . $$ {#eq:pfo-density-along}
Poiché $\varphi_{-t} \circ \varphi_t$ è l'identità, la regola della catena dà $J_{-t}(\varphi_t(\xi)) J_t(\xi) = 1$. Con $x = \varphi_t(\xi)$ questo è l'@eq:pfo-density.

Esistenza. Per il @cor:dep-ck con $k = 2$, l'applicazione $(t, \xi) \mapsto \varphi_t(\xi)$ è di classe $C^2$. Quindi $J_{-t}(x)$, un polinomio nelle derivate prime, è di classe $C^1$ in $(x, t)$, e la funzione dell'@eq:pfo-density è di classe $C^1$. Assume il valore $\rho_0$ per $t = 0$ e soddisfa l'@eq:pfo-density-along. Deriva l'@eq:pfo-density-along rispetto a $t$: nel punto $(\varphi_t(\xi), t)$ ottieni $\rho_t + b \cdot \nabla \rho = -(\operatorname{div} b) \rho$. Ogni punto con $t \ge 0$ ha questa forma.

Massa. L'applicazione $\varphi_t$ è un diffeomorfismo di classe $C^1$ di $\mathbb{R}^n$ con $J_t > 0$. Per il @thm:cvar-change-of-variables e l'@eq:pfo-density-along,
$$ \int_{\varphi_t(A)} \rho(x, t) \, dx = \int_A \rho(\varphi_t(\xi), t) \, J_t(\xi) \, d\xi = \int_A \rho_0(\xi) \, d\xi . $$
:::

Perché $b$ è di classe $C^2$ qui, mentre nel @thm:pfo-transport basta $C^1$? La soluzione contiene una derivata del flusso. Se $b$ è solo di classe $C^1$, allora $J_t$ è continua ma potrebbe non avere derivata rispetto a $x$, e allora $\rho$ può non essere di classe $C^1$. La formula dell'@eq:pfo-mass vale comunque per la $\rho$ dell'@eq:pfo-density.

L'insieme $A$ si muove con le particelle. Quindi l'@eq:pfo-mass dice che la massa di una nube non cambia mentre la sua forma cambia.

::: example ex:pfo-compress (Un flusso che comprime)
Sia $n = 1$ e $b(x) = -x$. Ogni particella si muove verso $0$, con $\varphi_t(\xi) = e^{-t}\xi$ e $J_t = e^{-t}$. Quindi
$$ \rho(x, t) = e^{t} \rho_0(e^{t} x) . $$
L'equazione di trasporto con la stessa $b$ ha soluzione $u(x, t) = g(e^t x)$, senza il fattore. Nella @fig:pfo-density la densità iniziale è $\rho_0(x) = e^{-x^2}$. La nube tra $-1$ e $1$ si restringe all'intervallo da $-e^{-t}$ a $e^{-t}$, e la sua massa resta $\int_{-1}^{1} e^{-x^2} dx = 1.4936$.
:::

::: figure fig:pfo-density {fig=n9-pfo-density width=0.9}
La densità $\rho = e^t \rho_0(e^t x)$ dell'@ex:pfo-compress per $t = 0$, $0.5$ e $1$. Le regioni in ombra rappresentano la massa delle particelle che partono da $[-1, 1]$. Ogni regione ha area $1.4936$.
:::

Se $\operatorname{div} b = 0$, allora $J_t = 1$: il flusso conserva i volumi (@prop:dep-volume), e la densità e il valore $u$ soddisfano la stessa equazione. Un flusso di questo tipo si chiama incomprimibile. La rotazione con taglio dell'@ex:pfo-shear lo è. Lì ogni integrale $\int h(u(x, t)) \, dx$ su $\mathbb{R}^n$ è costante nel tempo, quando esiste (@exr:pfo-square-integral).

::: check chk:pfo-continuity
1. Sia $b(x) = x$ su $\mathbb{R}^3$. Calcola $J_t$ e risolvi l'@eq:pfo-continuity.
2. Sia $n = 1$ e sia $\rho$ una soluzione con $\rho_0 > 0$. Dimostra che $\int_{\varphi_t(\xi_1)}^{\varphi_t(\xi_2)} \rho \, dx$ è costante, usando l'@eq:pfo-continuity e la derivata di un integrale con estremi mobili.
3. Il campo $b(x) = (x_2, -\sin x_1)$ su $\mathbb{R}^2$ è incomprimibile?
:::
