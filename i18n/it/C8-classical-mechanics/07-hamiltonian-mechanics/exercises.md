---
title: Esercizi
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/exercises.md
source_hash: "51a60719"
translator: agent
reviewed_by: ""
---

::: exercise exr:hmec-polar {level=1}
Un punto di massa $m$ si muove nel piano con energia potenziale $U(r)$. Parti da $L$ in coordinate polari. Trova $p_r$, $p_\theta$ e $H$, e scrivi le equazioni di Hamilton. Quale momento è costante?
:::

::: exercise exr:hmec-shifted-quadratic {level=1}
Sia $a > 0$. Trova la trasformata di Legendre di $f(v) = \frac12av^2 + bv$ su $\mathbb{R}$. Trasforma di nuovo il risultato e confronta.
:::

::: exercise exr:hmec-natural {level=1}
Dalla funzione energia $E = \sum v^i\,\partial L/\partial v^i - L$ dimostra che $H = T + U$ per un sistema naturale. Poi trova $E$ per $L = T_2 + T_1 - U$, dove $T_2$ è una forma quadratica in $v$ e $T_1$ è lineare in $v$.
:::

::: exercise exr:hmec-half-time {level=1}
Per il pendolo smorzato $q' = p$, $p' = -\sin q - 0.2p$, dopo quale tempo l'area di una regione di stati è la metà del suo valore iniziale? La risposta dipende dalla regione?
:::

::: exercise exr:hmec-involution {level=2}
Sia $f \colon \mathbb{R} \to \mathbb{R}$ di classe $C^2$ con $f'' > 0$, e la $f'$ assuma ogni valore reale. Definisci $g(p) = pv - f(v)$ con $f'(v) = p$. Dimostra derivando che $g'(p) = v$ e $g''(p) = 1/f''(v)$. Poi dimostra che la stessa formula, applicata a $g$, restituisce $f$.
:::

::: exercise exr:hmec-charge {level=2}
Scrivi le equazioni di Hamilton per l'@eq:hmec-magnetic, con potenziali che possono dipendere da $t$. Dimostra che danno $m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$.
:::

::: exercise exr:hmec-levels {level=2}
Descrivi gli insiemi $\{\frac12p^2 - \cos q = E\}$ sul cilindro $T^*S^1$ per ogni $E$ reale. Quante orbite contiene ognuno di loro?
:::

::: exercise exr:hmec-linear {level=2}
Sia $S$ una matrice simmetrica costante $2n \times 2n$. Trova $H$ tale che le equazioni di Hamilton siano $\mathbf{x}' = JS\mathbf{x}$. Dimostra che $\operatorname{tr}(JS) = 0$, e che il flusso $e^{tJS}$ ha determinante $1$.
:::

::: exercise exr:hmec-linear-term {level=2}
Sia $L = \frac12\lvert v\rvert^2 + A(q) \cdot v$ su $\mathbb{R}^n$ con un'applicazione liscia $A \colon \mathbb{R}^n \to \mathbb{R}^n$. Trova l'applicazione di Legendre e $H$. Dimostra che $q'' = (DA^{\mathsf T} - DA)q'$ lungo i moti. Quali sono i moti se $A = \nabla\chi$?
:::

::: exercise exr:hmec-scaling {level=2}
Sia $H = \frac12(p^2 + \nu^2q^2)$ con $\nu > 0$. Trova $a > 0$ tale che $F(q, p) = (aq, p/a)$ trasporti i moti di $H$ in quelli di $\frac12\nu(q^2 + p^2)$. Trova l'area interna all'orbita di energia $E$, e confrontala con il periodo.
:::

::: exercise exr:hmec-equations {level=3}
Dimostra le parti 1 e 3 del @thm:hmec-hamilton-equations con i differenziali. Calcola $dH$ nelle variabili $(t, q, v)$ a partire da $H = \sum p_iv^i - L$, dove $p_i$ indica $\partial L/\partial v^i$. Poi confrontalo con $dH$ nelle variabili $(t, q, p)$.
:::

::: exercise exr:hmec-recurrence {level=3}
Dimostra il @thm:hmec-poincare-recurrence per il toro $D = \mathbb{R}^d/\mathbb{Z}^d$ di volume $1$, e per un'applicazione iniettiva $\Phi \colon D \to D$ di classe $C^1$ con $\lvert \det D\Phi\rvert = 1$. Poi sia $\Phi(x) = x + \alpha$ una traslazione. Dimostra che per ogni $x$ esistono $k_1 < k_2 < \cdots$ con $\Phi^{k_i}(x) \to x$.
:::

::: exercise exr:hmec-liouville {level=3}
Sia $H(t, q, p)$ liscio su $\mathbb{R} \times G$ con $G \subseteq \mathbb{R}^{2n}$ un insieme aperto. Sia $X(t)$ la derivata di $\Phi_{t,s}$ in un punto $z$. Scrivi l'equazione variazionale (@def:dep-variational) con la matrice $S(t)$ delle derivate seconde di $H$. Dimostra che $X^{\mathsf T}JX = J$ e $\det X = 1$, e deduci la parte 2 del @thm:hmec-liouville per insiemi compatti di Jordan misurabili.
:::

::: exercise exr:hmec-damped {level=3}
Dimostra la @prop:hmec-damped in una forma più forte. Sia $X(t) = D\Phi_t(z)$ per il sistema @eq:hmec-damped. Dimostra che $X^{\mathsf T}JX = e^{-ct}J$, cioè $\Phi_t^*\,\omega = e^{-ct}\omega$. Deduci il fattore per il volume.
:::

::: exercise exr:hmec-liouville1838 {level=4 source=liouville1838}
Liouville studiò un'equazione $x^{(n)} = P(t, x, x', \dots, x^{(n-1)})$ di ordine $n$. La sua soluzione $x(t; a_1, \dots, a_n)$ contiene $n$ costanti. Sia $u(t)$ il determinante con elementi $\partial x^{(i-1)}/\partial a_k$ nella riga $i$ e colonna $k$.

1. Dimostra che $u' = u\,\partial P/\partial x^{(n-1)}$, dove la derivata di $P$ è presa lungo la soluzione.
2. Dimostra che $u$ è costante se $P$ non contiene $x^{(n-1)}$, e che $u = 1$ se le costanti sono i valori di $x, x', \dots, x^{(n-1)}$ in un istante $t_0$.
3. Sia $mq'' = F(t, q)$ sulla retta. Deduci che i moti conservano l'area nel piano di $q$ e $p = mq'$.
:::

::: exercise exr:hmec-poincare1890 {level=4 source=poincare1890}
Nella sua memoria sul problema dei tre corpi Poincaré chiama un insieme di stati eccezionale se ha volume $0$. Prendi $D$ e $\Phi$ come nel @thm:hmec-poincare-recurrence, e sia $K \subseteq D$ un cubo chiuso. Sia $A$ l'insieme dei punti $x \in K$ con $\Phi^k(x) \notin K$ per ogni $k \ge 1$.

1. Dimostra che gli insiemi $A, \Phi(A), \Phi^2(A), \dots$ sono a due a due disgiunti.
2. Dimostra che ogni sottoinsieme compatto di Jordan misurabile di $A$ ha volume $0$.
3. Sia $h \ge 1$. Dimostra la stessa cosa per l'insieme dei punti $x \in K$ che soddisfano $\Phi^k(x) \notin K$ per ogni $k \ge h$.
:::

::: exercise exr:hmec-compute {level=2 compute=true}
Trasporta $2000$ punti della circonferenza di centro $(0, 1.4)$ e raggio $0.5$ con il flusso di $q' = p$, $p' = -\sin q$ fino al tempo $5$. Calcola l'area del poligono e verifica che coincide con $\pi/4$ a $10^{-4}$ vicino. Poi aggiungi il termine di attrito $-0.2p$ e confronta con $e^{-1}\pi/4$.
:::

::: exercise exr:hmec-lean {level=2 lean=true}
In Mathlib il gruppo `Matrix.symplecticGroup` è costituito dalle matrici $A$ tali che $AJA^{\mathsf T} = J$. Dimostra in Lean che il determinante di una matrice reale di questo tipo è invertibile. Per matrici $2 \times 2$ con $A^{\mathsf T}JA = J$, dimostra che il determinante è $1$.
:::
