---
title: Tre riflessioni in tre geometrie
source: content/G2-classical-geometry/12-erlangen/05-erl-three-reflections.md
source_hash: "71f8ac6a"
translator: agent
reviewed_by: ""
---

Questo volume ha dimostrato tre volte il teorema delle tre riflessioni: per il piano (@thm:ipl-three-reflections), per la sfera (@thm:sph-three-reflections) e per il piano iperbolico (@thm:hyb-three-reflections). Le tre dimostrazioni hanno la stessa struttura. Una riflessione riporta l'immagine di un punto base nel punto stesso, e il resto è un elemento dello stabilizzatore $\mathrm{O}(2)$, che richiede al massimo altre due riflessioni. La @sec:erl-homogeneous spiega il perché: i tre piani sono $G / \mathrm{O}(2)$ per tre gruppi $G$ con lo stesso $\mathrm{O}(2)$. In questa sezione una sola dimostrazione copre tutti e tre i casi.

Sia $V$ uno spazio vettoriale reale di dimensione $n$ con una forma bilineare simmetrica non degenere $B$ (@def:form-nondegenerate). Il gruppo $\mathrm{O}(B)$ è l'insieme delle applicazioni lineari $A$ di $V$ tali che $B(A x, A y) = B(x, y)$ per ogni $x$ e $y$. Un vettore $v$ è **anisotropo** quando $B(v, v) \ne 0$.

::: definition def:erl-form-reflection (Riflessione di una forma)
Sia $v$ anisotropo. La riflessione di $B$ rispetto a $v$ è l'applicazione lineare
$$r_v(x) = x - 2 \frac{B(x, v)}{B(v, v)} v.$$
Una **riflessione di una forma** è un'applicazione di questo tipo.
:::

::: lean def:erl-form-reflection
:::

L'applicazione $r_v$ manda $v$ in $-v$ e fissa ogni vettore di $v^{\perp} = \{x : B(x, v) = 0\}$. Poiché $B(v, v) \ne 0$, ogni $x$ si scrive come $\lambda v + x'$ con $\lambda = B(x, v) / B(v, v)$ e $x'$ in $v^{\perp}$. Quindi $r_v r_v$ è l'identità e $\det r_v = -1$. Sviluppiamo $B(r_v x, r_v y)$: i due termini intermedi danno $-4 B(x, v) B(y, v) / B(v, v)$ e l'ultimo termine dà $+4 B(x, v) B(y, v) / B(v, v)$. Quindi $r_v$ appartiene a $\mathrm{O}(B)$. Per il prodotto scalare $r_v$ è la riflessione di Householder (@def:householder-reflection), e su $S^2$ è la riflessione rispetto alla circonferenza massima con polo $v / |v|$ (@def:sph-reflection). Per la forma di Lorentz e $v$ di tipo spazio è la riflessione iperbolica della @def:hyb-reflection.

::: algorithm alg:erl-form-reflection (La matrice di una riflessione di una forma)
1. data la matrice simmetrica $G$ di $B$ in una base e le coordinate $v$ di un vettore, calcola $w = G v$ e $q = v^{\mathsf T} w$
2. se $q = 0$, segnala che $v$ è isotropo e non ha riflessione
3. restituisci la matrice $I - \frac{2}{q} v w^{\mathsf T}$
:::

La matrice del passo 3 manda $x$ in $x - 2 (w^{\mathsf T} x / q) v$, e $w^{\mathsf T} x = B(x, v)$. Tutte e tre le dimostrazioni precedenti usavano il lemma seguente, in tre forme: il @lem:ipl-bisector, il @lem:sph-swap e il @lem:hyb-swap.

::: lemma lem:erl-reflection-moves-vector (La riflessione che porta un vettore in un altro)
Siano $x$ e $y$ vettori con $B(x, x) = B(y, y)$ e $B(x - y, x - y) \ne 0$. Allora $r_{x - y}$ scambia $x$ e $y$.
:::

::: proof
Sia $v = x - y$. Allora $B(v, v) = B(x, x) - 2 B(x, y) + B(y, y) = 2 B(x, x) - 2 B(x, y) = 2 B(x, v)$. Quindi $r_v(x) = x - v = y$. Poiché $r_v r_v$ è l'identità, $r_v(y) = x$.
:::

::: lean lem:erl-reflection-moves-vector
:::

## La dimostrazione uniforme

::: theorem thm:erl-three-reflections (Tre riflessioni in tre geometrie) {lean="none: the proof needs the theorem of Cartan and Dieudonné, which Mathlib does not have"}
Sia $B$ una forma bilineare simmetrica non degenere su $\mathbb{R}^3$ di segnatura $(3, 0)$ o $(2, 1)$. Ogni elemento di $\mathrm{O}(B)$ è prodotto di al massimo tre riflessioni di $B$.
:::

::: proof
Per il @thm:form-real-classification esiste una base $e_1, e_2, e_3$ in cui $B$ ha matrice $J = \operatorname{diag}(1, 1, \varepsilon)$, con $\varepsilon = 1$ oppure $\varepsilon = -1$. Sul piano $e_3^{\perp}$, generato da $e_1$ ed $e_2$, $B$ è il prodotto scalare in entrambi i casi. Sia $A$ un elemento di $\mathrm{O}(B)$ e sia $w = A e_3$, quindi $B(w, w) = B(e_3, e_3) = \varepsilon$.

Passo 1. Se $w \ne e_3$, allora $v = w - e_3$ è anisotropo. Infatti $B(v, v) = 2 \varepsilon - 2 B(w, e_3)$. Per $\varepsilon = 1$ la forma è il prodotto scalare e la disuguaglianza di Cauchy-Schwarz dà $B(w, e_3)^2 \le 1$. Per $\varepsilon = -1$ il vettore $e_3$ è di tipo tempo e il @thm:hyb-reverse-cauchy-schwarz dà $B(w, e_3)^2 \ge 1$. In entrambi i casi l'uguaglianza vale solo per $w = \pm e_3$. Se $B(v, v) = 0$, allora $B(w, e_3) = \varepsilon$, quindi vale l'uguaglianza, $w = \pm e_3$, e $w = -e_3$ darebbe $B(w, e_3) = -\varepsilon$. Quindi $w = e_3$, che abbiamo escluso. Per il @lem:erl-reflection-moves-vector, $r_v(w) = e_3$, e $A_1 = r_v A$ fissa $e_3$. Se $w = e_3$, poniamo $A_1 = A$.

Passo 2. Per $y$ in $e_3^{\perp}$, $B(A_1 y, e_3) = B(A_1 y, A_1 e_3) = B(y, e_3) = 0$. Quindi $A_1$ manda il piano $e_3^{\perp}$ in sé e conserva il prodotto scalare su quel piano. Nella base $e_1, e_2, e_3$ la sua matrice è $\operatorname{diag}(Q, 1)$ con $Q$ in $\mathrm{O}(2)$, poiché la sua terza colonna è $e_3$ e $B(A_1 e_i, e_3) = 0$ per $i = 1, 2$.

Passo 3. Per la @prop:ipl-o2, $Q$ è una riflessione $S_\varphi$ o una rotazione $R_\theta = S_{\theta/2} S_0$. Per un versore $u$ di $e_3^{\perp}$ la riflessione $r_u$ di $B$ ha matrice $\operatorname{diag}(H_u, 1)$, dove $H_u$ è la riflessione di Householder di $\mathbb{R}^2$, e ogni $S_\varphi$ è una di queste $H_u$. Quindi $A_1$ è prodotto di al massimo due riflessioni $r_u$, e $A = r_v A_1$ di al massimo tre.
:::

La dimostrazione dà di più. Se $A$ fissa $e_3$, bastano al massimo due riflessioni, e il numero di riflessioni è pari esattamente quando $\det A = 1$.

**La sfera.** Per $\varepsilon = 1$, $\mathrm{O}(B) = \mathrm{O}(3)$ è il gruppo delle isometrie di $S^2$ (@thm:sph-isometries), e il teorema è il @thm:sph-three-reflections. Il passo 1 è la riflessione rispetto alla circonferenza massima che sta a metà fra $e_3$ e $w$.

**Il piano iperbolico.** Per $\varepsilon = -1$, $B$ è la forma di Lorentz. Sia $A$ in $\mathrm{O}^+(2,1)$. Allora $w$ sta in $\mathbf{H}^2$, $B(v, v) = 2 (\cosh d(w, e_3) - 1) > 0$ e $v$ è di tipo spazio. Anche i vettori $u$ del passo 3 sono di tipo spazio. Quindi tutte le riflessioni sono riflessioni iperboliche e il teorema è il @thm:hyb-three-reflections. Per $A$ fuori da $\mathrm{O}^+(2,1)$ il vettore $w$ sta sulla falda inferiore, $v$ è di tipo tempo e $r_v$ scambia le due falde.

**Il piano euclideo.** Il piano non è una quadrica di una forma non degenere, ma la dimostrazione funziona comunque attraverso la carta affine. Per $\varepsilon = \pm 1$, $J^2 = I$, e con il covettore $m = J v$ si ha $B(x, v) = m \cdot x$ e $B(v, v) = m^{\mathsf T} J m$. Quindi
$$r_v(x) = x - 2 \frac{m \cdot x}{m^{\mathsf T} J m} \, J m,$$
la riflessione che fissa il piano $m \cdot x = 0$. Questa formula ha senso anche per $\varepsilon = 0$, con $J = \operatorname{diag}(1, 1, 0)$, purché $m_1^2 + m_2^2 \ne 0$. Sulla carta $x = (u, 1)$ dà
$$(u, 1) \mapsto \Big( u - 2 \frac{m_1 u_1 + m_2 u_2 + m_3}{m_1^2 + m_2^2} (m_1, m_2), \ 1 \Big),$$
la riflessione di $\mathbb{R}^2$ rispetto alla retta $m_1 u_1 + m_2 u_2 + m_3 = 0$ (@def:ipl-reflection). Il covettore del passo 1 è $m = J(w - e_3) = (w_1, w_2, \varepsilon (w_3 - 1))$. Su $S^2$ e $\mathbf{H}^2$ si ha $w_1^2 + w_2^2 = \varepsilon (1 - w_3^2)$, quindi per $w_3 \ne -1$
$$m = \Big( w_1, \ w_2, \ -\frac{w_1^2 + w_2^2}{1 + w_3} \Big). \qquad (\ast)$$
Per $\varepsilon = 0$ un'isometria $u \mapsto Q u + t$ ha matrice con righe $(Q, t)$ e $(0, 1)$, e $w = (t, 1)$. Allora $(\ast)$ dà $m = (t, -|t|^2/2)$, la cui retta $t \cdot u = |t|^2 / 2$ è l'asse del segmento da $0$ a $t$. I passi 2 e 3 restano invariati, poiché le riflessioni rispetto a rette per il punto base hanno $m_3 = 0$ e non dipendono da $\varepsilon$. Quindi gli stessi tre passi dimostrano il @thm:ipl-three-reflections, e la formula $(\ast)$ per il primo specchio è una sola per i tre piani.

::: example ex:erl-milestone (Un'isometria in tre piani)
Siano $S$ la riflessione rispetto alla retta $x_2 = 0$, $R$ la rotazione di angolo $1$ attorno al punto base e $T$ la traslazione di distanza $1$ lungo la retta $x_2 = 0$. Quindi $T$ è la rotazione attorno a $e_2$ che manda $e_3$ in $(\sin 1, 0, \cos 1)$ su $S^2$, la traslazione di $(1, 0)$ in $\mathrm{E}^2$ e la traslazione iperbolica $B_1$ della @def:hyb-translation su $\mathbf{H}^2$. Sia $f = T R S$ in ogni piano, quindi $w = (\sin 1, 0, \cos 1)$, $(1, 0, 1)$ oppure $(\sinh 1, 0, \cosh 1)$. La formula $(\ast)$ dà il primo specchio
$$m_1 = (0.8415, 0, -0.4597), \qquad (1, 0, -0.5), \qquad (1.1752, 0, -0.5431).$$
Allora $A_1 = r_{m_1} f$ è la rotazione di angolo $\pi - 1$ attorno a $e_3$, quindi gli altri due specchi sono gli stessi in tutti e tre i piani: $m_2 = (-\cos \tfrac12, \sin \tfrac12, 0)$ e $m_3 = (0, 1, 0)$. La @fig:erl-three-reflections li mostra.
:::

::: figure fig:erl-three-reflections {fig=g2-erl-three-reflections width=1.0}
L'isometria $f = T R S$ dell'@ex:erl-milestone su $S^2$, in $\mathrm{E}^2$ e in $\mathbf{H}^2$ (rappresentata nel modello di Klein), con il triangolo $T_0$ e la sua immagine $f(T_0)$. Il primo specchio $m_1$ si trova a metà strada tra il punto base $o$ e $f(o)$. Gli specchi $m_2$ e $m_3$ passano per $o$ e hanno le stesse equazioni nelle tre figure.
:::

::: check chk:erl-three-reflections
1. Per il prodotto scalare su $\mathbb{R}^3$ e $v = (1, 1, 0)$, scrivi la matrice di $r_v$.
2. Per la forma di Lorentz, esiste una riflessione $r_v$ con $v = (1, 0, 1)$?
3. Nell'@ex:erl-milestone, verifica che $m_1 = (1, 0, -\tfrac12)$ è la retta $u_1 = \tfrac12$ in $\mathrm{E}^2$, e che la retta di $m_1$ in $\mathbf{H}^2$ è la corda $u_1 = \tanh \tfrac12$ del modello di Klein.
:::
