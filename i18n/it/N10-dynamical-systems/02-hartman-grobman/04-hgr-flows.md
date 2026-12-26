---
title: Flussi vicino a un equilibrio iperbolico
source: content/N10-dynamical-systems/02-hartman-grobman/04-hgr-flows.md
source_hash: "81cfd333"
translator: agent
reviewed_by: ""
---

N4 enuncia senza dimostrazione il teorema di Hartman-Grobman per i flussi (@thm:lzn-hartman-grobman). Il teorema per le applicazioni lo dimostra, attraverso l'applicazione al tempo uno. L'idea è questa: la coniugazione per l'applicazione al tempo uno è unica, e il flusso trasforma una coniugazione in un'altra, quindi il flusso la lascia fissa.

::: theorem thm:hgr-flows (Teorema di Hartman-Grobman per i flussi)
Sia $\mathbf{p}$ un equilibrio iperbolico di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ con $\mathbf{f}$ di classe $C^1$, sia $B = D\mathbf{f}(\mathbf{p})$ e sia $\varphi_t$ il flusso. Esistono intorni aperti $U$ di $\mathbf{p}$ e $V$ di $\mathbf{0}$ e un omeomorfismo $h \colon U \to V$ con $h(\mathbf{p}) = \mathbf{0}$ e $h(\varphi_t(\mathbf{x})) = e^{tB} h(\mathbf{x})$ quando $\varphi_s(\mathbf{x}) \in U$ per ogni $s$ compreso tra $0$ e $t$.
:::

::: proof
Porta $\mathbf{p}$ in $\mathbf{0}$ e scrivi $\mathbf{f}(\mathbf{x}) = B\mathbf{x} + F(\mathbf{x})$. Sia $\tilde F$ il troncamento della @prop:hgr-cutoff con una costante di Lipschitz $\delta$ da scegliere più avanti, e d'ora in poi sia $\varphi_t$ il flusso di $\mathbf{x}' = B\mathbf{x} + \tilde F(\mathbf{x})$. È definito per ogni $t$, poiché il secondo membro ha crescita lineare.

*L'applicazione al tempo uno è una piccola perturbazione di $e^B$.* La variazione delle costanti scrive la soluzione come
$$ \varphi_t(\mathbf{x}) = e^{tB} \mathbf{x} + \int_0^t e^{(t - \sigma) B} \tilde F(\varphi_\sigma(\mathbf{x})) \, d\sigma . $$ {#eq:hgr-voc}
Quindi $\varphi_1 = e^B + R$, dove $R$ è l'integrale in $t = 1$. Sia $\beta = \lVert B \rVert$. La limitatezza di $\tilde F$ dà $\lVert R \rVert_\infty \le e^{\beta} \lVert \tilde F \rVert_\infty$. La disuguaglianza di Grönwall (@thm:dep-gronwall) mostra che $\varphi_\sigma$ ha costante di Lipschitz $e^{\sigma(\beta + \delta)}$, quindi $R$ ha costante di Lipschitz $\delta e^{2\beta + \delta}$. Questa è piccola quanto vuoi se $\delta$ è piccolo.

*$e^B$ è iperbolico.* Per la @prop:hgr-time-one i suoi autovalori $e^{\mu}$ soddisfano $|e^\mu| = e^{\operatorname{Re} \mu} \ne 1$.

*La coniugazione.* Scegli $\delta$ così piccolo che il @lem:hgr-unique valga per $e^B$ e la coppia $(R, 0)$. Il lemma dà uno e un solo $h = I + u$ con $u$ limitato e continuo e $h \circ \varphi_1 = e^B \circ h$. La dimostrazione del @thm:hgr-hartman-grobman mostra che $h$ è un omeomorfismo con $h(\mathbf{0}) = \mathbf{0}$.

*Il flusso fissa la coniugazione.* Per un reale $s$ fissato sia $h_s = e^{-sB} \circ h \circ \varphi_s$. Le applicazioni di un flusso commutano tra loro, e $e^{-sB}$ commuta con $e^B$, quindi
$$ h_s \circ \varphi_1 = e^{-sB} \circ h \circ \varphi_1 \circ \varphi_s = e^{-sB} e^{B} \circ h \circ \varphi_s = e^B \circ h_s . $$
Inoltre $h_s - I$ è limitato e continuo, poiché per l'@eq:hgr-voc
$$ h_s(\mathbf{x}) - \mathbf{x} = e^{-sB} \big( \varphi_s(\mathbf{x}) - e^{sB} \mathbf{x} \big) + e^{-sB} u(\varphi_s(\mathbf{x})) $$
è una somma di due termini limitati e continui. Per l'unicità $h_s = h$, cioè $h \circ \varphi_s = e^{sB} \circ h$ per ogni $s$.

*Ritorno a $\mathbf{f}$.* Sia $U$ la palla su cui $\tilde F = F$, e $V = h(U)$. Una soluzione del sistema originale che resta in $U$ tra gli istanti $0$ e $t$ è una soluzione del sistema troncato, quindi l'identità vale anche per lei.
:::

Ogni passo della dimostrazione usa un risultato precedente. La variazione delle costanti e la disuguaglianza di Grönwall limitano l'applicazione al tempo uno, il @lem:hgr-unique dà la coniugazione, e l'unicità trasforma una coniugazione di un'applicazione in una coniugazione dell'intero flusso. Un'altra strada usa una media: $\int_0^1 e^{-sB} \circ k \circ \varphi_s \, ds$ è una coniugazione del flusso per ogni coniugazione $k$ dell'applicazione al tempo uno. L'unicità rende inutile questa media.

## Un esempio svolto

Per il sistema $x' = -x$, $y' = y + x^2$ della @fig:hgr-time-one la coniugazione si può scrivere in modo esplicito. La soluzione con $\varphi_0 = (x_0, y_0)$ è
$$ x(t) = x_0 e^{-t}, \qquad y(t) = \Big( y_0 + \frac{x_0^2}{3} \Big) e^{t} - \frac{x_0^2}{3} e^{-2t} . $$
La quantità $y + x^2/3$ valutata lungo la soluzione è uguale a $(y_0 + x_0^2/3) e^t$. Quindi l'applicazione $h(x, y) = (x, y + x^2/3)$ soddisfa $h(\varphi_t(x, y)) = e^{tB} h(x, y)$ con $B = \operatorname{diag}(-1, 1)$, su tutto il piano. È un diffeomorfismo, quindi più liscia di quanto promette il teorema. Manda la curva $y = -x^2/3$, sulla quale le soluzioni tendono all'origine, sull'asse $x$, che è il sottospazio stabile di $B$.

L'applicazione al tempo uno di questo sistema è $\varphi_1(x, y) = (x/e, \, e y + \frac{e - e^{-2}}{3} x^2)$. La stessa $h$ la coniuga a $\operatorname{diag}(1/e, e)$, come prevede la dimostrazione.

::: check chk:hgr-flows
1. Perché $h_s(\mathbf{0}) = \mathbf{0}$ è coerente con $h(\mathbf{0}) = \mathbf{0}$?
2. Trova una coniugazione $h(x, y) = (x, y + c x^2)$ tra il flusso di $x' = -x$, $y' = 2y + x^2$ e la sua parte lineare.
3. La dimostrazione del @thm:hgr-flows usa il fatto che $\varphi_1$ è un'applicazione al tempo uno in qualche altro punto, oltre al passo in cui le applicazioni commutano?
:::
