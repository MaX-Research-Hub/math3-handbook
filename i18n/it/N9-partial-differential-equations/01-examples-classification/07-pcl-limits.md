---
title: Che cosa nascondono i dati analitici
source: content/N9-partial-differential-equations/01-examples-classification/07-pcl-limits.md
source_hash: "14dc185f"
translator: agent
reviewed_by: ""
---

Il teorema di Cauchy-Kovalevskaya richiede una superficie non caratteristica, dati analitici e soluzioni analitiche. Questa sezione esamina ciascuno di questi requisiti.

## Una superficie caratteristica

La retta $t = 0$ è caratteristica per l'equazione del calore. L'equazione $u_t = u_{xx}$ determina tutte le derivate di $u$ rispetto a $t$ per $t = 0$, poiché $\partial_t^k u = \partial_x^{2k} u$. C'è quindi una sola serie di potenze formale in $t$. Kovalevskaya dimostrò che può divergere [@kovalevskaya1875].

::: proposition prop:pcl-heat-diverges (Una serie divergente per l'equazione del calore) {lean="none: needs the radius of convergence of a power series in two variables built from the heat equation; Mathlib has no such formal solution"}
Sia $u_0(x) = \frac{1}{1 + x^2}$. La serie
$$ \sum_{k=0}^{\infty} \frac{t^k}{k!} u_0^{(2k)}(x) $$ {#eq:pcl-heat-series}
diverge per ogni $x$ reale e ogni $t \ne 0$. Quindi nessuna funzione $u$ analitica reale vicino a un punto $(x, 0)$ soddisfa $u_t = u_{xx}$ con $u(x, 0) = u_0(x)$.
:::

::: proof
Dimostriamo la divergenza in $x = 0$; l'@exr:pcl-heat-diverges tratta gli altri punti. Per $|x| < 1$ vale $u_0(x) = \sum_k (-1)^k x^{2k}$, quindi $u_0^{(2k)}(0) = (-1)^k (2k)!$. I termini dell'@eq:pcl-heat-series in $x = 0$ sono $c_k = (-1)^k t^k \frac{(2k)!}{k!}$. Il quoziente di due termini consecutivi ha modulo
$$ \Big| \frac{c_{k+1}}{c_k} \Big| = |t| \frac{(2k + 2)(2k + 1)}{k + 1} = |t| (4k + 2) , $$
che tende a $\infty$. Quindi $|c_k| \to \infty$ e la serie diverge.

Per l'ultima affermazione, supponi che $u$ sia analitica reale in un intorno di $(x, 0)$ e risolva il problema. Deriva l'equazione $k$ volte. Allora $\partial_t^k u = \partial_x^{2k} u$, quindi la serie di Taylor di $t \mapsto u(x, t)$ in $0$ è l'@eq:pcl-heat-series, e converge per $t$ abbastanza piccolo. Questo è assurdo.
:::

La dimostrazione del @thm:pcl-kovalevskaya mostra dove sta il problema. L'operatore $L = \partial_x^2$ deriva due volte, quindi $k$ applicazioni costano fino a un fattore $(2k)!$, e la divisione per $k!$ non lo ripaga. Il Capitolo 5 risolve l'equazione del calore con questi dati per ogni $t > 0$.

## Dati non analitici

Per il teorema di Weierstrass ogni funzione continua $g$ su un intervallo compatto è limite uniforme di una successione di polinomi $g_n$, e il problema di Hadamard ha soluzione per ogni $g_n$. Ma la @prop:pcl-hadamard mostra che queste soluzioni possono non convergere. Quindi il teorema per dati analitici non dà un teorema per dati lisci.

Un'equazione differenziale ordinaria lineare $u' + b(x) u = f(x)$ ha soluzione per ogni $f$ continua. Hans Lewy scoprì nel 1957 che un'equazione lineare a coefficienti polinomiali può non avere soluzioni.

::: remark rem:pcl-lewy (L'enunciato dell'equazione di Lewy)
Esiste una funzione $f \in C^\infty(\mathbb{R}^3)$ tale che l'equazione
$$ -u_x - i u_y + 2i (x + iy) u_t = f(x, y, t) $$
non ha soluzione di classe $C^2$ su nessun sottoinsieme aperto non vuoto di $\mathbb{R}^3$ [@lewy1957]. Se $f$ è analitica reale, esiste una soluzione vicino a ogni punto, per il teorema di Cauchy-Kovalevskaya: il coefficiente di $u_x$ è $-1$, quindi le superfici $x = \text{const}$ non sono caratteristiche.
:::

## Soluzioni non analitiche

Può esistere una seconda soluzione con gli stessi dati, solo liscia? Per una superficie non caratteristica la risposta è no.

::: remark rem:pcl-holmgren (Unicità di Holmgren, enunciato)
Sia $L$ un operatore lineare di ordine $m$ a coefficienti analitici reali su un aperto $U \subseteq \mathbb{R}^n$. Sia $S \subset U$ una superficie di classe $C^\infty$ non caratteristica in un punto $P$. Sia $u$ di classe $C^m$ in un intorno di $P$ con $Lu = 0$, e siano $u$ e tutte le sue derivate di ordine minore di $m$ uguali a $0$ su $S$. Allora $u = 0$ in un intorno di $P$. Holmgren dimostrò questo risultato nel 1901 [@holmgren1901]. Le dimostrazioni si trovano in [@john1982, Capitolo 3] e [@hormander1983, Capitolo VIII].
:::

Quindi il problema di Hadamard ha al più una soluzione di classe $C^2$. Ha la seconda proprietà della @def:pcl-well-posed, ma non la prima e la terza. Per l'equazione del calore il teorema di Holmgren non dice niente sulla retta $t = 0$, che è caratteristica. Il Capitolo 5 costruisce una soluzione liscia dell'equazione del calore su $\mathbb{R} \times \mathbb{R}$ nulla per $t \le 0$ ma non per $t > 0$.

| Problema | Esistenza | Unicità | Dipendenza continua |
| --- | --- | --- | --- |
| non caratteristico, coefficienti e dati analitici | vicino alla superficie | sì | il teorema non la dà |
| Laplace, dati di Cauchy in $C^\infty$ | può mancare | sì, per Holmgren | no |
| calore, dati limitati e continui per $t = 0$ | per $t > 0$ | per soluzioni limitate | sì |

L'ultima riga è dimostrata nel Capitolo 5. Dei dati misurati non sappiamo mai se sono analitici, quindi i capitoli successivi trattano ogni tipo con un metodo proprio.

::: check chk:pcl-limits
1. Per $u_t = u_{xx}$ e $u_0(x) = e^{-x}$, la serie dell'@eq:pcl-heat-series converge? Qual è la sua somma?
2. Quale ipotesi del teorema di Cauchy-Kovalevskaya non è soddisfatta per $u_t = u_{xx}$ sulla retta $t = 0$?
3. Quale ipotesi non è soddisfatta nell'equazione di Lewy quando non ha soluzione?
:::
