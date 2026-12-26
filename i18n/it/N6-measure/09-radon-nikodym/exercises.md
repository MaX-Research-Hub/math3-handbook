---
title: Esercizi
source: content/N6-measure/09-radon-nikodym/exercises.md
source_hash: "843e2f37"
translator: agent
reviewed_by: ""
---

::: exercise exr:radn-hahn-line {level=1}
Sia $\nu = f \cdot m$ su $[0, 3]$ con $f(x) = x - 1$. Trova una decomposizione di Hahn di $\nu$, e le masse $\nu^+([0, 3])$, $\nu^-([0, 3])$ e $|\nu|([0, 3])$.
:::

::: exercise exr:radn-dirac-lebesgue {level=1}
Su $\mathcal{B}(\mathbb{R})$, vale $\delta_0 \ll m$? Vale $m \ll \delta_0$? Le misure $\delta_0$ e $m$ sono mutuamente singolari?
:::

::: exercise exr:radn-twice {level=1}
Sia $\mu$ σ-finita. Trova $\frac{d(2\mu)}{d\mu}$ e $\frac{d\mu}{d(2\mu)}$.
:::

::: exercise exr:radn-variation-sup {level=2}
Sia $\nu$ una misura con segno. Dimostra che $|\nu|(A)$ è il valore massimo di $\sum_{i=1}^{k} |\nu(A_i)|$ sulle partizioni di $A$ in insiemi misurabili $A_1, \dots, A_k$. Per $\nu = f \cdot \mu$, deduci che questo valore massimo è $\int_A |f| \, d\mu$.
:::

::: exercise exr:radn-chain-three {level=2}
Su $(0, \infty)$ sia $\mu = m$, $\nu(A) = \int_A e^{-x} \, dx$ e $\lambda(A) = \int_A x e^{-x} \, dx$. Usa la @prop:radn-chain-rule per trovare $\frac{d\lambda}{d\nu}$. Poi dimostra che $\frac{d\mu}{d\nu} = 1 / \frac{d\nu}{d\mu}$.
:::

::: exercise exr:radn-dirac-plus-lebesgue {level=2}
Trova la decomposizione di Lebesgue di $\delta_0 + m$ rispetto a $m$. Poi dimostra che $m \ll \delta_0 + m$, e trova $\frac{dm}{d(\delta_0 + m)}$.
:::

::: exercise exr:radn-partition {level=2}
Sia $\Omega = \{1, \dots, 6\}$ con la probabilità uniforme, $f(\omega) = \omega^2$, e $\mathcal{G}$ la σ-algebra generata da $\{1, 2, 3\}$ e $\{4, 5, 6\}$. Trova $\mathbb{E}[f \mid \mathcal{G}]$, e verifica la @prop:radn-tower con $\mathcal{H} = \{\emptyset, \Omega\}$.
:::

::: exercise exr:radn-hahn-proof {level=3}
Dimostra il passo che la dimostrazione del @thm:radn-hahn dà per scontato: una misura con segno è limitata. Supponi che $\sup_A \nu(A) = \infty$, e costruisci insiemi disgiunti $D_1, D_2, \dots$ con $|\nu(D_k)| \ge 1$.
:::

::: exercise exr:radn-jordan-proof {level=3}
Dimostra l'unicità nel @thm:radn-jordan: se $\nu = \lambda_1 - \lambda_2$ con misure finite $\lambda_1 \perp \lambda_2$, allora $\lambda_1 = \nu^+$ e $\lambda_2 = \nu^-$.
:::

::: exercise exr:radn-rn-proof {level=3}
Completa la dimostrazione del @thm:radn-radon-nikodym. Dimostra che due derivate sono uguali quasi ovunque rispetto a $\mu$, e dimostra il caso di una misura con segno $\nu \ll \mu$.
:::

::: exercise exr:radn-epsilon-delta-proof {level=3}
Dimostra il @thm:radn-epsilon-delta. Poi mostra che non vale per la misura $\nu(A) = \int_A \frac{dx}{x}$ su $(0, 1)$, e indica quale passo della dimostrazione non funziona.
:::

::: exercise exr:radn-radon1913 {level=4 source=radon1913}
La memoria di Radon [@radon1913] dimostrò che una funzione d'insieme assolutamente continua su $\mathbb{R}^n$ ammette una densità. Sia $\nu$ una misura di Borel finita su $[0, 1]$, e $K > 0$. Dimostra che $\nu(I) \le K m(I)$ per ogni intervallo $I \subseteq [0, 1]$ esattamente quando $\nu = g \cdot m$ con $0 \le g \le K$.
:::

::: exercise exr:radn-nikodym1930 {level=4 source=nikodym1930}
Nikodym [@nikodym1930] dimostrò il teorema per spazi di misura astratti. Sia $\mu$ una misura finita, e sia $\nu \ll \mu$ una qualsiasi misura, non necessariamente σ-finita. Dimostra che $\nu = g \cdot \mu$ per una funzione misurabile $g : X \to [0, \infty]$. Usa gli insiemi su cui $\nu$ è σ-finita.
:::

::: exercise exr:radn-compute {level=2 compute=true}
Con il pacchetto Go `radon`, che implementa l'@alg:radn-dyadic, prendi $\mu = m$ su $[0, 1]$, e trova i rapporti ai livelli $n = 4$, $8$, $16$ e $24$.

1. Per $\nu$ con $F(x) = x^2$, nei punti $x = 0.3$ e $x = 0.5$. Quali limiti ti aspetti?
2. Per la misura di Cantor, con $F = c$, nei punti $x = 0.5$ e $x = \frac14$.
:::

::: exercise exr:radn-lean {level=2 lean=true}
In Lean con Mathlib, sia `μ : Measure α`. Dimostra che `μ.withDensity 1 = μ` con `MeasureTheory.withDensity_one`, e che la misura con densità costante $2$ è `2 • μ`.
:::
