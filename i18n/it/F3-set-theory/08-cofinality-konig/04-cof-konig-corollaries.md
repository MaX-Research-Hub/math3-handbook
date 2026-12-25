---
title: Conseguenze del teorema di König
source: content/F3-set-theory/08-cofinality-konig/04-cof-konig-corollaries.md
source_hash: "e9b7e790"
translator: agent
reviewed_by: ""
---

Un cardinale singolare è un'unione di pezzi più piccoli di lui, e il numero dei pezzi è minore del cardinale stesso. Il teorema di König trasforma questo fatto in una disuguaglianza tra potenze. La @fig:cof-konig-pieces mostra i pezzi di $\aleph_\omega$.

::: figure fig:cof-konig-pieces {fig=f3-cof-konig-pieces width=0.75}
Il cardinale $\aleph_\omega$ come unione dei pezzi $A_n = \omega_n$ per $n < \omega$. Ci sono $\omega$ pezzi e ogni pezzo ha grandezza $\aleph_n < \aleph_\omega$. Le larghezze mostrano solo l'ordine dei pezzi, non le loro grandezze.
:::

::: theorem thm:cof-power-cof (Un cardinale è minore della sua potenza per la cofinalità)
Per ogni cardinale infinito $\kappa$, $\kappa < \kappa^{\operatorname{cf} \kappa}$.
:::

::: proof
Sia $\theta = \operatorname{cf} \kappa$ e sia $f : \theta \to \kappa$ cofinale. L'ordinale $\kappa$ è un limite, quindi ogni $\beta < \kappa$ sta sotto qualche $f(\xi)$, e $\kappa = \bigcup_{\xi < \theta} f(\xi)$. Manda ogni $\beta < \kappa$ alla coppia $(\xi, \beta)$, dove $\xi$ è il minimo indice tale che $\beta < f(\xi)$. Questa è un'iniezione di $\kappa$ nell'unione disgiunta degli insiemi $f(\xi)$. Quindi
$$\kappa \le \sum_{\xi < \theta} |f(\xi)| < \prod_{\xi < \theta} \kappa = \kappa^\theta.$$
La disuguaglianza stretta è il teorema di König, poiché $|f(\xi)| < \kappa$ per ogni $\xi$.
:::

::: lean thm:cof-power-cof
:::

Per un $\kappa$ regolare, il teorema dice $\kappa < \kappa^\kappa = 2^\kappa$, che è il teorema di Cantor. Per un $\kappa$ singolare è nuovo: per esempio $\aleph_\omega < \aleph_\omega^{\aleph_0}$.

::: corollary cor:cof-cof-power (La cofinalità di una potenza)
Sia $\kappa$ un cardinale infinito e sia $\lambda \ge 2$. Allora $\operatorname{cf} \lambda^\kappa > \kappa$. In particolare $\operatorname{cf} 2^\kappa > \kappa$.
:::

::: proof
Sia $\mu = \lambda^\kappa$. Allora $\mu \ge 2^\kappa > \kappa$, quindi $\mu$ è infinito. Supponiamo che $\operatorname{cf} \mu \le \kappa$. Allora il @thm:cof-power-cof, la @prop:crd-power-laws e il @thm:crd-hessenberg danno
$$\mu < \mu^{\operatorname{cf} \mu} \le \mu^\kappa = (\lambda^\kappa)^\kappa = \lambda^{\kappa \cdot \kappa} = \lambda^\kappa = \mu.$$
Questo è falso, quindi $\operatorname{cf} \mu > \kappa$.
:::

::: lean cor:cof-cof-power
:::

::: corollary cor:cof-continuum-not-aleph-omega (Il continuo non è aleph omega)
$2^{\aleph_0} \ne \aleph_\omega$.
:::

::: proof
Per il @cor:cof-cof-power, $\operatorname{cf} 2^{\aleph_0} > \aleph_0$. Per la @prop:cof-aleph-omega, $\operatorname{cf} \aleph_\omega = \aleph_0$.
:::

::: lean cor:cof-continuum-not-aleph-omega
:::

La stessa dimostrazione mostra che $2^{\aleph_0}$ non è $\aleph_\alpha$ per alcun $\alpha$ limite di cofinalità $\omega$, come $\omega \cdot 2$ o $\omega^2$ (@exr:cof-continuum-values). Il teorema di Cantor esclude $\aleph_0$. La Sezione 8.5 dice che ZFC non esclude nessun altro aleph.

::: check chk:cof-corollaries
1. Dimostra che $2^{\aleph_1} \ne \aleph_{\omega_1}$.
2. Il teorema di König esclude $2^{\aleph_0} = \aleph_{\omega_1}$?
3. Quale risultato dà $\aleph_\omega < \aleph_\omega^{\aleph_0}$?
:::
