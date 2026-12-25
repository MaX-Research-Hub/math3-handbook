---
title: Esercizi
source: content/F3-set-theory/08-cofinality-konig/exercises.md
source_hash: "b109dfe6"
translator: agent
reviewed_by: ""
---

::: exercise exr:cof-small-ordinals {level=1}
Trova la cofinalità di ciascun ordinale: $0$, $7$, $\omega + 3$, $\omega \cdot 2$, $\omega^2$, $\omega^\omega + \omega$, $\omega_1 + \omega$ e $\omega_1 \cdot 2$.
:::

::: exercise exr:cof-which-regular {level=1}
Indica quali di questi cardinali sono regolari e trova la cofinalità di ciascuno: $\aleph_0$, $\aleph_5$, $\aleph_\omega$, $\aleph_{\omega + 1}$, $\aleph_{\omega \cdot 2}$, $\aleph_{\omega_1}$ e $\aleph_{\omega_1 + 1}$.
:::

::: exercise exr:cof-cofinal-subsets {level=1}
Quali di questi sottoinsiemi di $\omega + \omega$ sono cofinali: $\{\omega\}$, l'insieme dei numeri pari, $\{\omega + n^2 : n < \omega\}$, $\{\omega + 1\}$ e $(\omega + \omega) \setminus \omega$?
:::

::: exercise exr:cof-finite-sums {level=1}
1. Calcola $\sum_i \kappa_i$ e $\prod_i \lambda_i$ per $\kappa = (1, 2, 3)$ e $\lambda = (2, 3, 4)$, e per $\kappa = (0, 0, 0)$ e $\lambda = (1, 1, 1)$.
2. Per $\kappa = \lambda = (2, 2)$, confronta $\sum_i \kappa_i$ con $\prod_i \lambda_i$.
3. Per $\kappa_n = \lambda_n = 1$ con $n < \omega$, confronta $\sum_n \kappa_n$ con $\prod_n \lambda_n$. Quale ipotesi del teorema di König non vale nei punti 2 e 3?
:::

::: exercise exr:cof-cof-cof {level=2}
Dimostra il punto 2 della @prop:cof-cof-cof: $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$. Componi un'applicazione cofinale strettamente crescente da $\operatorname{cf} \alpha$ ad $\alpha$ con una da $\operatorname{cf} \operatorname{cf} \alpha$ a $\operatorname{cf} \alpha$.
:::

::: exercise exr:cof-aleph-indices {level=2}
Trova $\operatorname{cf} \omega_{\omega + \omega}$, $\operatorname{cf} \omega_{\omega_1}$, $\operatorname{cf} \omega_{\omega_\omega}$ e $\operatorname{cf} \omega_{\omega_1 + 1}$.
:::

::: exercise exr:cof-konig-finite {level=2}
Dimostra per induzione sul numero di indici il teorema di König per famiglie finite di numeri naturali: se $\kappa_i < \lambda_i$ per $i < n$, allora $\sum_{i < n} \kappa_i < \prod_{i < n} \lambda_i$.
:::

::: exercise exr:cof-omega1-omega {level=2}
Trova $\operatorname{cf} (\omega_1 \cdot \omega)$ e $\operatorname{cf} (\omega \cdot \omega_1)$. Scrivi prima ciascun prodotto come estremo superiore.
:::

::: exercise exr:cof-compute {level=2 compute=true}
1. Usa `Cof` e `Seq` dell'@alg:cof-ordinal per trovare la cofinalità e i termini $\alpha[0], \dots, \alpha[3]$ di $\omega^2 \cdot 3$, $\omega^3 + \omega$, $\omega^5$ e $\omega^\omega$.
2. Dimostra che un ordinale $0 < \alpha < \omega^\omega$ ha cofinalità $\omega$ esattamente quando l'ultimo termine della sua forma normale ha un esponente positivo.
:::

::: exercise exr:cof-strong-limits {level=2}
1. Dimostra che $\aleph_1$ non è un cardinale limite forte.
2. Dimostra che $\beth_\omega$ è un cardinale limite forte singolare.
3. Dimostra che sotto $\mathsf{GCH}$, $\aleph_\omega$ è un cardinale limite forte.
:::

::: exercise exr:cof-successor-countable {level=3}
Dimostra che $\aleph_1$ è regolare con l'assioma della scelta numerabile al posto dell'assioma della scelta. Usa la @prop:cho-countable-union e indica dove la dimostrazione fa infinite scelte.
:::

::: exercise exr:cof-aleph-omega-power {level=3}
1. Dimostra che $\sum_{n < \omega} \aleph_n = \aleph_\omega$.
2. Applica il teorema di König a $\kappa_n = \aleph_n < \lambda_n = \aleph_{n + 1}$ e deduci che $\aleph_\omega < \aleph_\omega^{\aleph_0}$.
3. Confronta questa dimostrazione con quella del @thm:cof-power-cof.
:::

::: exercise exr:cof-continuum-values {level=3}
Dimostra che $2^{\aleph_0} \ne \aleph_{\omega + \omega}$. Poi trova ogni ordinale $\alpha$ per cui i risultati di questo capitolo dimostrano $2^{\aleph_0} \ne \aleph_\alpha$.
:::

::: exercise exr:cof-hausdorff-powers {level=3}
1. Usa il @thm:cof-hausdorff per dimostrare che $\aleph_n^{\aleph_0} = \aleph_n \cdot 2^{\aleph_0}$ per ogni $n < \omega$.
2. Deduci che $\aleph_n^{\aleph_0} = 2^{\aleph_0}$ quando $\aleph_n \le 2^{\aleph_0}$.
3. Sotto $\mathsf{GCH}$, confronta il punto 1 con la @prop:cof-gch-powers.
:::

::: exercise exr:cof-two-to-aleph-omega {level=3}
Dimostra che $\operatorname{cf} 2^{\aleph_\omega} > \aleph_\omega$. Deduci che $2^{\aleph_\omega} \ne \aleph_{\omega \cdot 2}$ e $2^{\aleph_\omega} \ne \aleph_{\omega_1}$.
:::

::: exercise exr:cof-konig-paper {level=4 source=konig1905}
Al congresso del 1904, König enunciò una forma più debole del @thm:cof-konig: se $\kappa_0 < \kappa_1 < \kappa_2 < \dots$ sono cardinali non nulli, allora $\sum_n \kappa_n < \prod_n \kappa_n$. Ricava questa forma dal @thm:cof-konig e indica dove la dimostrazione richiede $\kappa_0 \ne 0$. Usala per dimostrare $\aleph_\omega < \aleph_\omega^{\aleph_0}$. Poi leggi l'articolo di König del 1905 e confronta il suo ragionamento con la dimostrazione del @thm:cof-konig.
:::

::: exercise exr:cof-hausdorff-paper {level=4 source=hausdorff1908}
Hausdorff studiò la cofinalità degli ordini lineari, non solo degli ordinali. Per un ordine lineare $L$, sia $\operatorname{cf} L$ il minimo tipo d'ordine di un sottoinsieme cofinale ben ordinato di $L$.

1. Dimostra con la scelta che ogni ordine lineare ha un sottoinsieme cofinale ben ordinato.
2. Dimostra che $\operatorname{cf} L$ è $0$, $1$ oppure un cardinale regolare.
3. Trova $\operatorname{cf} \mathbb{Q}$, $\operatorname{cf} \mathbb{R}$ e la cofinalità dell'ordine $\mathbb{Q}$ seguito da $\omega_1$.
:::

::: exercise exr:cof-easton-paper {level=4 source=easton1970}
1. Dimostra in ZFC che la funzione $\kappa \mapsto 2^\kappa$ soddisfa le due condizioni dell'@rem:cof-easton.
2. Quali di queste scelte di $2^{\aleph_0}$ e $2^{\aleph_1}$ soddisfanno entrambe le condizioni: $(\aleph_2, \aleph_2)$; $(\aleph_3, \aleph_2)$; $(\aleph_{\omega_1}, \aleph_{\omega_1})$; $(\aleph_{\omega_1}, \aleph_{\omega_1 + 1})$?
:::
