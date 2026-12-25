---
title: Soluzioni
source: content/F3-set-theory/08-cofinality-konig/solutions.md
source_hash: "db727f24"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cof-cofinality
1. $\operatorname{cf} (\omega \cdot 3 + 2) = 1$, poiché è un successore. $\operatorname{cf} \omega^2 = \omega$, con l'insieme cofinale degli $\omega \cdot n$. $\operatorname{cf} (\omega^\omega + \omega^2) = \omega$, con l'insieme cofinale degli $\omega^\omega + \omega \cdot n$.
2. I sottoinsiemi che contengono $\omega$.
3. Entrambi sono cofinali: sopra ogni numero ci sono un numero pari e un numero primo.
:::

::: answer chk:cof-regular
1. $\aleph_{17}$ e $\aleph_{\omega + 5}$ sono cardinali successori, quindi sono regolari. $\operatorname{cf} \aleph_{\omega^2} = \operatorname{cf} \omega^2 = \omega$, quindi $\aleph_{\omega^2}$ è singolare.
2. $\operatorname{cf} \aleph_{\omega_1 + \omega} = \operatorname{cf} (\omega_1 + \omega) = \omega$.
3. Nella stima per l'unione, che sceglie un'iniezione da ogni $\gamma \in X$ in $\kappa$.
:::

::: answer chk:cof-konig
1. Nella colonna $0$ il valore segnato è $0$, quindi $d(0) = 1$. Nella colonna $1$ il valore segnato è $0$, quindi $d(1) = 1$. Quindi $d = (1, 1)$.
2. La somma è $6$ e il prodotto è $24$.
3. Sceglie $d(i) \in L_i \setminus D_i$, usa il fatto che il prodotto $P$ non è vuoto e confronta $|S|$ con $|P|$.
:::

::: answer chk:cof-corollaries
1. Per il @cor:cof-cof-power, $\operatorname{cf} 2^{\aleph_1} > \aleph_1$. Per la @prop:cof-aleph-omega, $\operatorname{cf} \aleph_{\omega_1} = \operatorname{cf} \omega_1 = \aleph_1$.
2. No: $\operatorname{cf} \aleph_{\omega_1} = \aleph_1 > \aleph_0$.
3. Il @thm:cof-power-cof, con $\operatorname{cf} \aleph_\omega = \aleph_0$.
:::

::: answer chk:cof-continuum
1. Sì: $\mathsf{CH}$ è il caso $\kappa = \aleph_0$ della $\mathsf{GCH}$.
2. La prima soddisfa entrambe le condizioni: non decresce mai e $\aleph_{n + 2}$ è regolare e sta sopra $\aleph_n$. La seconda decresce, quindi non soddisfa la prima condizione.
3. $\aleph_{\omega + 1}$.
:::

::: answer chk:cof-gch
1. $\aleph_\omega^{\aleph_0} = \aleph_{\omega + 1}$ per il punto 2. $\aleph_\omega^{\aleph_\omega} = \aleph_{\omega + 1}$ per il punto 1. $\aleph_1^{\aleph_0} = \aleph_1$ e $\aleph_{\omega_1}^{\aleph_0} = \aleph_{\omega_1}$ per il punto 3, poiché $\aleph_0$ è minore di entrambe le cofinalità.
2. No: $2^{\aleph_0} \ge \aleph_1$.
3. $\aleph_2^{\aleph_0} = \aleph_2 \cdot \aleph_1^{\aleph_0}$, e $\aleph_1^{\aleph_0} = \aleph_1 \cdot 2^{\aleph_0} = 2^{\aleph_0}$. Quindi $\aleph_2^{\aleph_0} = \aleph_2 \cdot 2^{\aleph_0}$.
:::

## Soluzioni degli esercizi

::: solution exr:cof-small-ordinals
$0$, $1$, $1$, $\omega$, $\omega$, $\omega$, $\omega$ e $\omega_1$. Per $\omega_1 \cdot 2 = \omega_1 + \omega_1$, un sottoinsieme $X$ è cofinale esattamente quando l'insieme degli $\xi$ tali che $\omega_1 + \xi \in X$ è cofinale in $\omega_1$. Quindi $\operatorname{cf} (\omega_1 \cdot 2) = \operatorname{cf} \omega_1 = \omega_1$.
:::

::: solution exr:cof-which-regular
I cardinali $\aleph_0$, $\aleph_5$, $\aleph_{\omega + 1}$ e $\aleph_{\omega_1 + 1}$ sono regolari. I cardinali $\aleph_\omega$ e $\aleph_{\omega \cdot 2}$ sono singolari, di cofinalità $\aleph_0$. Il cardinale $\aleph_{\omega_1}$ è singolare, di cofinalità $\aleph_1$.
:::

::: solution exr:cof-cofinal-subsets
Solo $\{\omega + n^2 : n < \omega\}$ e $(\omega + \omega) \setminus \omega$ sono cofinali. L'elemento $\omega + 2$ sta sopra $\{\omega\}$ e $\{\omega + 1\}$, e $\omega$ sta sopra ogni numero pari.
:::

::: solution exr:cof-finite-sums
1. $6 < 24$, e $0 < 1$.
2. Entrambi valgono $4$.
3. La somma è $\aleph_0$ e il prodotto è $1$, quindi la somma è maggiore. Nei punti 2 e 3, $\kappa_i < \lambda_i$ non vale.
:::

::: solution exr:cof-cof-cof
Siano $\theta = \operatorname{cf} \alpha$ e $\eta = \operatorname{cf} \theta$, e siano $f : \theta \to \alpha$ e $g : \eta \to \theta$ strettamente crescenti e cofinali. L'applicazione $f \circ g : \eta \to \alpha$ è strettamente crescente. È cofinale: per ogni $\beta < \alpha$, qualche $\xi < \theta$ soddisfa $f(\xi) \ge \beta$, e qualche $\zeta < \eta$ soddisfa $g(\zeta) \ge \xi$, quindi $f(g(\zeta)) \ge f(\xi) \ge \beta$. Quindi $\theta \le \eta$. Inoltre $\eta \le \theta$, poiché $\operatorname{cf} \theta \le \theta$. Quindi $\eta = \theta$.
:::

::: solution exr:cof-aleph-indices
Per la @prop:cof-aleph-omega: $\operatorname{cf} \omega_{\omega + \omega} = \operatorname{cf} (\omega + \omega) = \omega$, e $\operatorname{cf} \omega_{\omega_1} = \operatorname{cf} \omega_1 = \omega_1$. Inoltre $\operatorname{cf} \omega_{\omega_\omega} = \operatorname{cf} \omega_\omega = \omega$. Il cardinale $\omega_{\omega_1 + 1}$ è un successore, quindi è regolare, e la sua cofinalità è $\omega_{\omega_1 + 1}$.
:::

::: solution exr:cof-konig-finite
Per $n = 0$ la somma è $0$ e il prodotto è $1$. Supponiamo che $\sum_{i < n} \kappa_i \le P - 1$, dove $P = \prod_{i < n} \lambda_i \ge 1$. Allora $\kappa_n \le \lambda_n - 1$, quindi
$$\sum_{i \le n} \kappa_i \le P + \lambda_n - 2 \le P \lambda_n - 1,$$
poiché $P \lambda_n - P - \lambda_n + 1 = (P - 1)(\lambda_n - 1) \ge 0$.
:::

::: solution exr:cof-omega1-omega
$\omega_1 \cdot \omega$ è l'estremo superiore degli $\omega_1 \cdot n$, che formano un insieme cofinale di tipo $\omega$. Quindi la sua cofinalità è $\omega$. Inoltre, $\omega \cdot \omega_1$ è l'estremo superiore degli $\omega \cdot \xi$ con $\xi < \omega_1$. Ciascuno di questi è numerabile, quindi sta sotto $\omega_1$. Quindi $\omega \cdot \omega_1 = \omega_1$, e la sua cofinalità è $\omega_1$.
:::

::: solution exr:cof-compute
1. Ciascuno ha cofinalità $\omega$. Per $\omega^2 \cdot 3$: $\omega^2 \cdot 2$, $\omega^2 \cdot 2 + \omega$, $\omega^2 \cdot 2 + \omega \cdot 2$, $\omega^2 \cdot 2 + \omega \cdot 3$. Per $\omega^3 + \omega$: $\omega^3$, $\omega^3 + 1$, $\omega^3 + 2$, $\omega^3 + 3$. Per $\omega^5$: $0$, $\omega^4$, $\omega^4 \cdot 2$, $\omega^4 \cdot 3$. Per $\omega^\omega$: $1$, $\omega$, $\omega^2$, $\omega^3$.
2. Sotto $\omega^\omega$ gli esponenti sono numeri naturali. Se l'ultimo esponente è $0$, allora $\alpha$ è un successore e la sua cofinalità è $1$. Se è positivo, allora $\alpha$ è un limite e l'@alg:cof-ordinal dà una successione cofinale di tipo $\omega$.
:::

::: solution exr:cof-strong-limits
1. $\aleph_0 < \aleph_1$, e $2^{\aleph_0} \ge \aleph_1$.
2. La Sezione 8.6 mostra che $\beth_\omega$ è un limite forte. I $\beth_n$ sono cofinali in $\beth_\omega$, quindi $\operatorname{cf} \beth_\omega = \omega < \beth_\omega$.
3. Ogni $\lambda < \aleph_\omega$ è al più un qualche $\aleph_n$, e $2^{\aleph_n} = \aleph_{n + 1} < \aleph_\omega$.
:::

::: solution exr:cof-successor-countable
Supponiamo che $X \subseteq \omega_1$ sia numerabile e cofinale. Allora $\omega_1 = \bigcup_{\gamma \in X} \gamma$, e ogni $\gamma \in X$ è un ordinale numerabile. Per la @prop:cho-countable-union, questa unione numerabile di insiemi numerabili è numerabile. Ma $\omega_1$ non è numerabile. La dimostrazione della @prop:cho-countable-union usa la scelta numerabile per scegliere, per ogni $\gamma \in X$, un'enumerazione di $\gamma$.
:::

::: solution exr:cof-aleph-omega-power
1. La somma è al più $\aleph_0 \cdot \aleph_\omega = \aleph_\omega$. È almeno $|\bigcup_n \omega_n| = \aleph_\omega$.
2. Il teorema di König dà $\aleph_\omega = \sum_n \aleph_n < \prod_n \aleph_{n + 1} \le \prod_n \aleph_\omega = \aleph_\omega^{\aleph_0}$.
3. È la dimostrazione del @thm:cof-power-cof per $\kappa = \aleph_\omega$, con i pezzi $\omega_n$ della @fig:cof-konig-pieces.
:::

::: solution exr:cof-continuum-values
$\operatorname{cf} \aleph_{\omega + \omega} = \operatorname{cf} (\omega + \omega) = \omega$, e $\operatorname{cf} 2^{\aleph_0} > \omega$. In generale, i risultati dimostrano $2^{\aleph_0} \ne \aleph_\alpha$ per $\alpha = 0$ e per ogni limite $\alpha$ con $\operatorname{cf} \alpha = \omega$. Per un successore $\alpha$, o per un limite $\alpha$ di cofinalità non numerabile, l'@rem:cof-easton dà un modello in cui $2^{\aleph_0} = \aleph_\alpha$.
:::

::: solution exr:cof-hausdorff-powers
1. Per induzione su $n$. Per $n = 0$, $\aleph_0^{\aleph_0} = 2^{\aleph_0} = \aleph_0 \cdot 2^{\aleph_0}$. Poi $\aleph_{n + 1}^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n^{\aleph_0} = \aleph_{n + 1} \cdot \aleph_n \cdot 2^{\aleph_0} = \aleph_{n + 1} \cdot 2^{\aleph_0}$.
2. Il prodotto di due cardinali infiniti è il maggiore dei due (@prop:crd-max).
3. Sotto $\mathsf{GCH}$, $\aleph_n \cdot 2^{\aleph_0} = \aleph_n \cdot \aleph_1$. Questo vale $\aleph_1$ per $n = 0$ e $\aleph_n$ per $n \ge 1$, come afferma il punto 1 o il punto 3 della @prop:cof-gch-powers.
:::

::: solution exr:cof-two-to-aleph-omega
Il @cor:cof-cof-power con $\kappa = \aleph_\omega$ dà $\operatorname{cf} 2^{\aleph_\omega} > \aleph_\omega$. Ma $\operatorname{cf} \aleph_{\omega \cdot 2} = \aleph_0$ e $\operatorname{cf} \aleph_{\omega_1} = \aleph_1$, ed entrambi sono al più $\aleph_\omega$.
:::

::: solution exr:cof-konig-paper
Poni $\lambda_n = \kappa_{n + 1}$. Allora $\kappa_n < \lambda_n$, e il @thm:cof-konig dà $\sum_n \kappa_n < \prod_n \kappa_{n + 1}$. Poiché $\kappa_0 \ge 1$, l'applicazione che aggiunge l'elemento $0$ nella posizione $0$ è un'iniezione di $\prod_n \kappa_{n + 1}$ in $\prod_n \kappa_n$. Se $\kappa_0 = 0$, il prodotto $\prod_n \kappa_n$ è $0$. Per $\kappa_n = \aleph_n$, la forma debole dà $\aleph_\omega = \sum_n \aleph_n < \prod_n \aleph_n \le \aleph_\omega^{\aleph_0}$. La parte di lettura non ha una risposta fissa.
:::

::: solution exr:cof-hausdorff-paper
1. Con la scelta, prendi un buon ordinamento di $L$. Per ricorsione, sia $x_\xi$ l'elemento minimo, nel buon ordinamento, tra quelli che nell'ordine di $L$ stanno sopra ogni $x_\eta$ con $\eta < \xi$, e fermati quando non ce ne sono più. Gli $x_\xi$ crescono in $L$, e quando la ricorsione si ferma, nessun elemento di $L$ sta sopra tutti questi.
2. Le dimostrazioni del @lem:cof-any-map e della @prop:cof-cof-cof funzionano per $L$ al posto di $\alpha$.
3. $\operatorname{cf} \mathbb{Q} = \operatorname{cf} \mathbb{R} = \omega$, con l'insieme cofinale $\omega$; un insieme finito è limitato. La cofinalità di $\mathbb{Q}$ seguito da $\omega_1$ è $\omega_1$, poiché un sottoinsieme cofinale deve essere cofinale nella parte $\omega_1$.
:::

::: solution exr:cof-easton-paper
1. Se $\kappa \le \lambda$, un insieme di cardinalità $\lambda$ contiene un insieme di cardinalità $\kappa$, quindi $2^\kappa \le 2^\lambda$. La seconda condizione è il @cor:cof-cof-power.
2. $(\aleph_2, \aleph_2)$ soddisfa entrambe. $(\aleph_3, \aleph_2)$ decresce. In $(\aleph_{\omega_1}, \aleph_{\omega_1})$, il valore in $\aleph_1$ ha cofinalità $\aleph_1$, che non sta sopra $\aleph_1$. $(\aleph_{\omega_1}, \aleph_{\omega_1 + 1})$ soddisfa entrambe: $\operatorname{cf} \aleph_{\omega_1} = \aleph_1 > \aleph_0$, e $\aleph_{\omega_1 + 1}$ è regolare.
:::
