---
title: Flussi hamiltoniani e le loro sezioni
source: content/N10-dynamical-systems/12-area-preserving/01-apm-liouville.md
source_hash: "dd779073"
translator: agent
reviewed_by: ""
---

Un sistema hamiltoniano con $m$ gradi di libertà è $\mathbf{x}' = J \nabla H(\mathbf{x})$ su un aperto di $\mathbb{R}^{2m}$ (@eq:lyap-hamiltonian). Qui $\mathbf{x} = (\mathbf{q}, \mathbf{p})$ contiene le posizioni e gli impulsi, e
$$ J = \begin{pmatrix} 0 & I_m \\ -I_m & 0 \end{pmatrix} , \qquad \omega(\mathbf{u}, \mathbf{w}) = \mathbf{u}^{\mathsf T} J \mathbf{w} = \sum_{k=1}^{m} (u_{q_k} w_{p_k} - u_{p_k} w_{q_k}) $$ {#eq:apm-omega}
dove $J$ è la matrice della forma alternante standard $\omega$ di A2. Per $m = 1$ il campo $(H_p, -H_q)$ ha divergenza $H_{pq} - H_{qp} = 0$, quindi per il teorema di Liouville il flusso $\varphi_t$ conserva l'area (@prop:dep-volume). Lo stesso vale quando $H$ dipende anche da $t$ con periodo $\tau$. La dimostrazione del @thm:dep-liouville usa solo l'equazione variazionale, la cui matrice ha traccia $0$ in ogni istante, quindi l'applicazione di periodo $\mathbf{x}(0) \mapsto \mathbf{x}(\tau)$ ha determinante $1$.

Il rotore a colpi della @fig:apm-opening è un limite di sistemi di questo tipo, in cui la forza $K \sin\theta$ agisce con colpi brevi negli istanti interi. La sua applicazione di ritorno è
$$ T_K(\theta, r) = (\theta + r + K\sin\theta, \ r + K\sin\theta) . $$ {#eq:apm-standard}
È la composizione del colpo $(\theta, r) \mapsto (\theta, r + K\sin\theta)$ con il moto libero $(\theta, r) \mapsto (\theta + r, r)$. Tutte e due sono scorrimenti con determinante jacobiano $1$, quindi $T_K$ ha determinante $1$ in ogni punto. La @fig:apm-area segue due dischi con $T_{0.97}$.

::: figure fig:apm-area {fig=n10-apm-area panels=2 width=1.0}
Dischi e le loro immagini con $T_K$ per $K = 0.97$, sul piano. (a)~Il disco di raggio $0.4$ centrato in $(\pi - 1, 0)$ e le sue immagini con $T_K, \dots, T_K^5$. Ruotano in senso orario attorno a $(\pi, 0)$ e si inclinano. (b)~Il disco di raggio $0.3$ centrato in $(0.5, 0.2)$ e le sue immagini con $T_K, T_K^2, T_K^3$. Si allungano lungo una curva che passa per $(0, 0)$ e diventano un ago più di tre volte più lungo del disco. L'area di ogni immagine è uguale a quella del disco, con tre cifre esatte.
:::

::: definition def:apm-area-preserving (Applicazione che conserva l'area)
Sia $W \subseteq \mathbb{R}^2$ aperto. Un'applicazione $f \colon W \to \mathbb{R}^2$ di classe $C^1$ è un'**applicazione che conserva l'area** se è iniettiva e $\det Df(\mathbf{x}) = 1$ per ogni $\mathbf{x} \in W$. Un'applicazione del cilindro $\mathbb{S} \times I$, con $\mathbb{S} = \mathbb{R}/2\pi\mathbb{Z}$ in questo capitolo (e non $\mathbb{R}/\mathbb{Z}$ come nella @sec:orb-circle) e $I$ un intervallo, conserva l'area se la conserva un sollevamento $F$ a $\mathbb{R} \times I$, dove $F(\theta + 2\pi, r) = F(\theta, r) + (2\pi, 0)$.
:::

Per il teorema della funzione inversa $f$ è un diffeomorfismo di $W$ sull'aperto $f(W)$. Quindi il teorema del cambio di variabili (@thm:change-of-variables) dà $v(f(D)) = v(D)$ per ogni $D \subseteq W$ compatto misurabile secondo Jordan. L'applicazione $T_K$ conserva l'area nel piano, e poiché $T_K(\theta + 2\pi, r) = T_K(\theta, r) + (2\pi, 0)$ e $T_K(\theta, r + 2\pi) = T_K(\theta, r) + (2\pi, 2\pi)$, conserva l'area anche sul cilindro e sul toro.

## Sezioni di sistemi con due gradi di libertà

Per $m = 2$ il flusso conserva il volume in $\mathbb{R}^4$, e conserva l'energia $H$. Le orbite su un livello $H = E$ stanno in un insieme tridimensionale, e una sezione di Poincaré lo taglia in una superficie. La derivata del flusso conserva più del volume.

::: lemma lem:apm-flow-omega (Il flusso conserva $\omega$)
Sia $H$ di classe $C^2$ e sia $X(t) = D\varphi_t(\mathbf{x})$. Allora $X(t)^{\mathsf T} J X(t) = J$, cioè $\omega(X\mathbf{u}, X\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$ per tutti i vettori $\mathbf{u}$ e $\mathbf{w}$.
:::

::: proof
Per il @thm:dep-differentiable, $X' = JSX$ con $X(0) = I$, dove $S$ è la matrice hessiana di $H$ in $\varphi_t(\mathbf{x})$, che è simmetrica. Poiché $J^{\mathsf T} J = I$ e $J^2 = -I$,
$$ (X^{\mathsf T} J X)' = X^{\mathsf T} \big( S J^{\mathsf T} J + J J S \big) X = X^{\mathsf T} (S - S) X = 0 . $$
Quindi $X^{\mathsf T} J X$ resta uguale a $J$, il suo valore per $t = 0$.
:::

::: theorem thm:apm-poincare-section (Le sezioni di Poincaré conservano l'area)
Sia $H$ di classe $C^2$ su un aperto $W \subseteq \mathbb{R}^4$, sia $E$ un valore di $H$ e sia
$$ \Sigma = \{ \mathbf{x} \in W : q_1 = 0, \ H(\mathbf{x}) = E, \ \partial H / \partial p_1 (\mathbf{x}) > 0 \} . $$
Attorno a ogni suo punto $\Sigma$ è una superficie con coordinate $(q_2, p_2)$. Sia $U \subseteq \Sigma$ aperto e $\tau \colon U \to \mathbb{R}$ di classe $C^1$ con $P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$. Allora $P$, scritta nelle coordinate $(q_2, p_2)$, ha determinante jacobiano $1$.
:::

::: proof
Il teorema della funzione implicita risolve $H(0, q_2, p_1, p_2) = E$ rispetto a $p_1$ vicino a ogni punto di $\Sigma$, quindi $(q_2, p_2)$ sono coordinate. Un vettore $\mathbf{u}$ è tangente a $\Sigma$ quando $u_{q_1} = 0$ e $\nabla H \cdot \mathbf{u} = 0$. Per due vettori di questo tipo i termini con $k = 1$ nell'@eq:apm-omega si annullano, quindi $\omega(\mathbf{u}, \mathbf{w}) = u_{q_2} w_{p_2} - u_{p_2} w_{q_2}$. Questo è il determinante dei vettori delle coordinate $\bar{\mathbf{u}} = (u_{q_2}, u_{p_2})$ e $\bar{\mathbf{w}}$.

Sia $\mathbf{F} = J \nabla H$ il campo. La regola della catena dà $DP(\mathbf{x})\mathbf{u} = X\mathbf{u} + (D\tau(\mathbf{x})\mathbf{u}) \, \mathbf{F}$, con $X = D\varphi_{\tau(\mathbf{x})}(\mathbf{x})$ e $\mathbf{F}$ calcolato in $P(\mathbf{x})$. Per ogni vettore $\mathbf{v}$, $\omega(\mathbf{F}, \mathbf{v}) = \nabla H^{\mathsf T} J^{\mathsf T} J \mathbf{v} = \nabla H \cdot \mathbf{v}$. Il flusso conserva $H$, quindi $\nabla H \cdot X\mathbf{u} = \nabla H \cdot \mathbf{u} = 0$ per $\mathbf{u}$ tangente a $\Sigma$. Allora
$$ \omega(DP\mathbf{u}, DP\mathbf{w}) = \omega(X\mathbf{u}, X\mathbf{w}) + (D\tau \, \mathbf{w}) \, \omega(X\mathbf{u}, \mathbf{F}) + (D\tau \, \mathbf{u}) \, \omega(\mathbf{F}, X\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w}) , $$
per il @lem:apm-flow-omega e $\omega(\mathbf{F}, \mathbf{F}) = 0$. Se $N$ è la matrice di $DP$ nelle coordinate, il primo membro è $\det(N\bar{\mathbf{u}}, N\bar{\mathbf{w}}) = \det N \det(\bar{\mathbf{u}}, \bar{\mathbf{w}})$. Quindi $\det N = 1$.
:::

::: example ex:apm-oscillators (Due oscillatori)
Sia $H = \frac12 (p_1^2 + \nu_1^2 q_1^2) + \frac12 (p_2^2 + \nu_2^2 q_2^2)$ con $\nu_1, \nu_2 > 0$. Ogni coppia $(q_k, p_k)$ percorre un'ellisse con velocità angolare $\nu_k$, e un'orbita torna a $q_1 = 0$ con $p_1 > 0$ dopo il tempo $2\pi/\nu_1$. Sia $\beta = 2\pi\nu_2/\nu_1$. Allora
$$ P(q_2, p_2) = \Big( q_2 \cos\beta + \frac{p_2}{\nu_2} \sin\beta , \ -\nu_2 q_2 \sin\beta + p_2 \cos\beta \Big) , $$
con determinante $\cos^2\beta + \sin^2\beta = 1$. La sezione è il disco $\frac12 (p_2^2 + \nu_2^2 q_2^2) < E$, e $P$ fa scorrere i punti di ogni ellisse $p_2^2 + \nu_2^2 q_2^2 = c$ dell'angolo $\beta$. Se $\nu_2/\nu_1$ è razionale, ogni orbita di $P$ è periodica. Altrimenti ogni orbita è densa nella sua ellisse, come per le rotazioni del @thm:orb-irrational-rotation.
:::

I due oscillatori formano un sistema integrabile: un secondo integrale primo, $\frac12 (p_2^2 + \nu_2^2 q_2^2)$, taglia la sezione in curve invarianti. Un piccolo accoppiamento dei due oscillatori distrugge l'integrale. La @sec:apm-chaos mostra la sezione di un sistema di questo tipo accoppiato, dove in alcune regioni le curve invarianti sopravvivono e in altre lasciano il posto a un mare caotico.

::: check chk:apm-liouville
1. Scrivi $T_K$ come composizione di due scorrimenti, nell'ordine giusto, e trova l'inversa di ognuno.
2. $(x, y) \mapsto (2x, y/2)$ conserva l'area? Conserva le circonferenze di centro $0$?
3. Qual è l'applicazione di Poincaré dell'@ex:apm-oscillators quando $\nu_2 = 2\nu_1$?
:::
