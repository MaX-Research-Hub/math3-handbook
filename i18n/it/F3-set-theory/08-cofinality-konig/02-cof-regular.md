---
title: Cardinali regolari e singolari
source: content/F3-set-theory/08-cofinality-konig/02-cof-regular.md
source_hash: "9ee94c22"
translator: agent
reviewed_by: ""
---

Per la @prop:cof-cof-cof, la cofinalità di un cardinale infinito $\kappa$ è un cardinale infinito minore o uguale a $\kappa$. I cardinali uguali alla propria cofinalità sono quelli che non si raggiungono con un cammino più breve.

::: definition def:cof-regular (Cardinale regolare)
Un cardinale infinito $\kappa$ è un **cardinale regolare** se $\operatorname{cf} \kappa = \kappa$.
:::

::: lean def:cof-regular
:::

::: definition def:cof-singular (Cardinale singolare)
Un cardinale infinito $\kappa$ è un **cardinale singolare** se $\operatorname{cf} \kappa < \kappa$.
:::

::: lean def:cof-singular
:::

Il punto 3 dell'@ex:cof-small dice che $\aleph_0$ è regolare. Per la @prop:cof-cof-cof, $\operatorname{cf} \alpha$ è un cardinale regolare per ogni limite $\alpha$. In un cardinale regolare, ogni sottoinsieme piccolo è limitato.

::: lemma lem:cof-bounded (I sottoinsiemi piccoli sono limitati)
Sia $\kappa$ un cardinale infinito. Ogni sottoinsieme $X \subseteq \kappa$ con $|X| < \operatorname{cf} \kappa$ è limitato in $\kappa$: esiste un $\beta < \kappa$ che sta sopra ogni elemento di $X$.
:::

::: proof
Se $X$ fosse cofinale, il suo tipo d'ordine sarebbe almeno $\operatorname{cf} \kappa$. Allora $|X| \ge \operatorname{cf} \kappa$, poiché $\operatorname{cf} \kappa$ è un cardinale (@prop:cof-cof-cof). Quindi $X$ non è cofinale, ed esiste un $\beta < \kappa$ tale che $\gamma < \beta$ per ogni $\gamma \in X$.
:::

::: lean lem:cof-bounded
:::

D'ora in poi supponiamo l'assioma della scelta.

::: theorem thm:cof-successor-regular (I cardinali successori sono regolari)
Per ogni cardinale infinito $\kappa$, il cardinale successore $\kappa^+$ è regolare.
:::

::: proof
Sia $X \subseteq \kappa^+$ cofinale e supponiamo che $|X| \le \kappa$. L'ordinale $\kappa^+$ è un limite, quindi ogni $\beta < \kappa^+$ sta sotto qualche $\gamma \in X$, e $\kappa^+ = \bigcup_{\gamma \in X} \gamma$. Ogni $\gamma \in X$ è un ordinale minore di $\kappa^+$, quindi $|\gamma| \le \kappa$. La stima per l'unione (@thm:crd-union-bound) e il @thm:crd-hessenberg danno $\kappa^+ \le |X| \cdot \kappa \le \kappa \cdot \kappa = \kappa$. Questo è falso. Quindi ogni sottoinsieme cofinale di $\kappa^+$ ha cardinalità $\kappa^+$, e $\operatorname{cf} \kappa^+ = \kappa^+$.
:::

::: lean thm:cof-successor-regular
:::

La dimostrazione usa la scelta nella stima per l'unione: sceglie un'iniezione da ogni $\gamma \in X$ in $\kappa$. Quindi $\aleph_{\alpha + 1}$ è regolare per ogni ordinale $\alpha$. Per un indice limite, la cofinalità dell'aleph è quella dell'indice.

::: proposition prop:cof-aleph-omega (Cofinalità di un aleph limite)
Per ogni ordinale limite $\alpha$, $\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$. In particolare $\operatorname{cf} \aleph_\omega = \aleph_0$, e $\aleph_\omega$ è singolare.
:::

::: proof
Per un limite $\alpha$, l'ordinale iniziale $\omega_\alpha$ è l'estremo superiore degli $\omega_\xi$ con $\xi < \alpha$. Sia $X$ un sottoinsieme cofinale di $\alpha$ di tipo $\operatorname{cf} \alpha$. L'applicazione $\xi \mapsto \omega_\xi$ è strettamente crescente, quindi $\{\omega_\xi : \xi \in X\}$ ha lo stesso tipo ed è cofinale in $\omega_\alpha$. Quindi $\operatorname{cf} \omega_\alpha \le \operatorname{cf} \alpha$.

Per il viceversa, sia $Y$ un sottoinsieme cofinale di $\omega_\alpha$ di tipo $\operatorname{cf} \omega_\alpha$. Per $y \in Y$, sia $h(y)$ il più piccolo $\xi$ tale che $y < \omega_\xi$, che è minore di $\alpha$. Sia $\xi < \alpha$. Qualche $y \in Y$ soddisfa $y \ge \omega_\xi$, e allora $h(y) > \xi$. Quindi $h$ è cofinale in $\alpha$, e il @lem:cof-any-map dà $\operatorname{cf} \alpha \le \operatorname{cf} \omega_\alpha$.
:::

::: lean prop:cof-aleph-omega
:::

Quindi $\aleph_\omega$, $\aleph_{\omega \cdot 2}$ e $\aleph_{\omega^2}$ sono singolari, di cofinalità $\aleph_0$. Anche il cardinale $\aleph_{\omega_1}$ è singolare, di cofinalità $\aleph_1$. La @fig:cof-regular-singular mostra i cardinali fino ad $\aleph_{\omega + 1}$.

::: figure fig:cof-regular-singular {fig=f3-cof-regular-singular width=0.85}
I cardinali $\aleph_0, \aleph_1, \aleph_2, \aleph_3, \dots, \aleph_\omega, \aleph_{\omega+1}$ con le loro cofinalità. Il cardinale $\aleph_0$ e i cardinali successori sono regolari. Il punto cavo $\aleph_\omega$ è singolare, con cofinalità $\aleph_0$.
:::

::: remark rem:cof-weakly-inaccessible (Cardinali limite regolari)
Sia $\alpha$ un limite e supponiamo che $\aleph_\alpha > \aleph_0$ sia regolare. Allora $\aleph_\alpha = \operatorname{cf} \alpha \le \alpha \le \aleph_\alpha$, quindi $\alpha = \aleph_\alpha$. Un cardinale così è debolmente inaccessibile. Se ZFC è coerente, allora ZFC non dimostra che ne esiste uno. Qui non lo dimostriamo.
:::

::: check chk:cof-regular
1. $\aleph_{17}$ è regolare? $\aleph_{\omega + 5}$? $\aleph_{\omega^2}$?
2. Trova $\operatorname{cf} \aleph_{\omega_1 + \omega}$.
3. Dove la dimostrazione del @thm:cof-successor-regular usa l'assioma della scelta?
:::
