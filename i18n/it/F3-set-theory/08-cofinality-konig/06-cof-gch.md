---
title: Potenze sotto l'ipotesi del continuo generalizzata
source: content/F3-set-theory/08-cofinality-konig/06-cof-gch.md
source_hash: "8e695b9d"
translator: agent
reviewed_by: ""
---

Sotto $\mathsf{GCH}$, ogni potenza $\kappa^\lambda$ di cardinali infiniti ha un valore che la cofinalità di $\kappa$ determina. Prima diamo un nome ai cardinali che non si raggiungono con le potenze di cardinali più piccoli.

::: definition def:cof-strong-limit (Cardinale limite forte)
Un cardinale infinito $\kappa$ è un **cardinale limite forte** se $2^\lambda < \kappa$ per ogni cardinale $\lambda < \kappa$.
:::

::: lean def:cof-strong-limit
:::

Il cardinale $\aleph_0$ è un limite forte, poiché $2^n$ è finito per ogni $n$. Il numero beth $\beth_\omega$ è un limite forte (@def:crd-beth). Ogni $\lambda < \beth_\omega$ è inferiore a qualche $\beth_n$, e allora $2^\lambda \le 2^{\beth_n} = \beth_{n + 1} < \beth_\omega$. Un limite forte è un cardinale limite, poiché $2^\lambda \ge \lambda^+$. Sotto $\mathsf{GCH}$, $2^\lambda = \lambda^+$, quindi ogni cardinale limite è un limite forte.

::: proposition prop:cof-gch-powers (Potenze sotto GCH)
Supponi $\mathsf{GCH}$. Siano $\kappa$ e $\lambda$ cardinali infiniti.

1. Se $\kappa \le \lambda$, allora $\kappa^\lambda = \lambda^+$.
2. Se $\operatorname{cf} \kappa \le \lambda < \kappa$, allora $\kappa^\lambda = \kappa^+$.
3. Se $\lambda < \operatorname{cf} \kappa$, allora $\kappa^\lambda = \kappa$.
:::

::: proof
1. $2^\lambda \le \kappa^\lambda \le (2^\kappa)^\lambda = 2^{\kappa \cdot \lambda} = 2^\lambda$, e $2^\lambda = \lambda^+$.
2. Per il @thm:cof-power-cof e il punto 1, $\kappa < \kappa^{\operatorname{cf} \kappa} \le \kappa^\lambda \le \kappa^\kappa = \kappa^+$.
3. Qui $\lambda < \kappa$. Ogni funzione $f : \lambda \to \kappa$ ha un'immagine di cardinalità al più $\lambda < \operatorname{cf} \kappa$. Per il @lem:cof-bounded, l'immagine è contenuta in qualche $\alpha < \kappa$. Quindi l'insieme delle funzioni da $\lambda$ a $\kappa$ è l'unione, per $\alpha < \kappa$, degli insiemi delle funzioni da $\lambda$ ad $\alpha$. Per $\alpha < \kappa$, sia $\mu = \max(|\alpha|, \lambda)$, un cardinale infinito inferiore a $\kappa$. Allora $|\alpha|^\lambda \le \mu^\mu = 2^\mu = \mu^+ \le \kappa$. La stima per l'unione dà $\kappa^\lambda \le \kappa \cdot \kappa = \kappa$, e $\kappa \le \kappa^\lambda$.
:::

::: lean prop:cof-gch-powers
:::

La @fig:cof-gch-table elenca le potenze per cinque cardinali. Solo il cardinale singolare $\aleph_\omega$ ha una riga in cui si applica il punto 2.

::: figure fig:cof-gch-table {fig=f3-cof-gch-table width=0.7}
Le potenze $\kappa^\lambda$ sotto $\mathsf{GCH}$, con $\kappa$ nelle righe e $\lambda$ nelle colonne. Sulla diagonale e al di sopra, $\kappa^\lambda = \lambda^+$. Sotto la diagonale, $\kappa^\lambda = \kappa$, eccetto nelle celle colorate della riga $\aleph_\omega$, dove $\operatorname{cf} \aleph_\omega \le \lambda$ e $\kappa^\lambda = \aleph_{\omega + 1}$.
:::

Senza $\mathsf{GCH}$, le potenze di aleph successori si riducono comunque a potenze più piccole. Questa è la formula di Hausdorff.

::: theorem thm:cof-hausdorff (Formula di Hausdorff)
Per tutti gli ordinali $\alpha$ e $\beta$,
$$\aleph_{\alpha + 1}^{\aleph_\beta} = \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}.$$
:::

::: proof
Il membro di destra è al più quello di sinistra, poiché entrambi i fattori sono al più $\aleph_{\alpha + 1}^{\aleph_\beta}$, e un prodotto di cardinali infiniti è il loro massimo (@prop:crd-max). Per il viceversa, ci sono due casi.

Se $\beta \ge \alpha + 1$, allora $2 \le \aleph_\alpha < \aleph_{\alpha + 1} \le 2^{\aleph_\beta}$. Quindi $\aleph_{\alpha + 1}^{\aleph_\beta} \le (2^{\aleph_\beta})^{\aleph_\beta} = 2^{\aleph_\beta} \le \aleph_\alpha^{\aleph_\beta}$.

Se $\beta \le \alpha$, allora $\aleph_\beta < \aleph_{\alpha + 1} = \operatorname{cf} \aleph_{\alpha + 1}$, per il @thm:cof-successor-regular. Come nel punto 3 della @prop:cof-gch-powers, ogni funzione da $\omega_\beta$ a $\omega_{\alpha + 1}$ ha la sua immagine in qualche $\gamma < \omega_{\alpha + 1}$, e $|\gamma| \le \aleph_\alpha$. La stima per l'unione dà $\aleph_{\alpha + 1}^{\aleph_\beta} \le \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}$.
:::

::: lean thm:cof-hausdorff
:::

Ad esempio, $\aleph_1^{\aleph_0} = \aleph_1 \cdot \aleph_0^{\aleph_0} = \aleph_1 \cdot 2^{\aleph_0} = 2^{\aleph_0}$. Per induzione, $\aleph_n^{\aleph_0} = \aleph_n \cdot 2^{\aleph_0}$ per ogni $n < \omega$ (@exr:cof-hausdorff-powers).

::: check chk:cof-gch
1. Sotto $\mathsf{GCH}$, trova $\aleph_\omega^{\aleph_0}$, $\aleph_\omega^{\aleph_\omega}$, $\aleph_1^{\aleph_0}$ e $\aleph_{\omega_1}^{\aleph_0}$.
2. $\aleph_1$ è un cardinale limite forte?
3. Usa la formula di Hausdorff per dimostrare che $\aleph_2^{\aleph_0} = \aleph_2 \cdot 2^{\aleph_0}$.
:::
