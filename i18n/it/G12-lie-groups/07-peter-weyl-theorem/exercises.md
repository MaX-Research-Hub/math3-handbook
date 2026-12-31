---
title: Esercizi
source: content/G12-lie-groups/07-peter-weyl-theorem/exercises.md
source_hash: "c8020cfb"
translator: agent
reviewed_by: ""
---

::: exercise exr:pewe-circle {level=1}
Scrivi il @thm:pewe-peter-weyl, il @thm:pewe-plancherel e il @cor:pewe-class-functions per $G = U(1)$ come enunciati su funzioni di periodo $2\pi$.
:::

::: exercise exr:pewe-su2-entries {level=1}
Su $SU(2)$ poni $a = \cos\eta \, e^{i\xi}$ e $b = \sin\eta \, e^{i\zeta}$ con $0 \le \eta \le \frac\pi2$. Allora $\mu_G$ è $\frac1{4\pi^2}\sin 2\eta \, d\eta \, d\xi \, d\zeta$. Verifica l'@eq:pewe-orthogonality per le quattro entries $a$, $-\bar b$, $b$, $\bar a$ mediante questi integrali.
:::

::: exercise exr:pewe-tensor {level=1}
Dimostra che $\mathcal{M}(V \otimes W)$ è lo spazio generato dai prodotti $\varphi\psi$ con $\varphi \in \mathcal{M}(V)$ e $\psi \in \mathcal{M}(W)$. Trova una base di $\mathcal{M}(\mathbb{C}^2 \otimes \mathbb{C}^2)$ per $SU(2)$.
:::

::: exercise exr:pewe-character-convolution {level=1}
Siano $V, V' \in \widehat G$. Calcola $\chi_V * \chi_{V'}$. Trova tutte le $f$ nello spazio generato dai caratteri con $f * f = f$.
:::

::: exercise exr:pewe-abelian {level=2}
Supponi che tutte le rappresentazioni irriducibili del gruppo compatto $G$ abbiano dimensione $1$. Dimostra che $G$ è abeliano.
:::

::: exercise exr:pewe-finite {level=2}
Sia $G$ un gruppo finito con $N$ elementi e $c$ classi di coniugio. Dimostra che $\sum_{V \in \widehat G} d_V^2 = N$ e che $\widehat G$ ha $c$ elementi. Trova le $d_V$ per il gruppo delle permutazioni di tre elementi.
:::

::: exercise exr:pewe-cp2 {level=2}
Sia $H \cong U(2)$ il sottogruppo di $SU(3)$ che fissa la retta $\mathbb{C}\mathbf{e}_3$, cosicché $\mathbb{CP}^2 = SU(3)/H$. Sia $\mathcal{P}_k$ lo spazio dei polinomi su $\mathbb{C}^3$ omogenei di grado $k$ in $z$ e di grado $k$ in $\bar z$, e sia $\mathcal{H}_k$ il sottospazio delle $p \in \mathcal{P}_k$ con $\sum_i \frac{\partial^2p}{\partial z_i\partial\bar z_i} = 0$.

1. Dimostra che $\mathcal{P}_k = \mathcal{H}_k \oplus |z|^2\mathcal{P}_{k-1}$ e che $\dim\mathcal{H}_k = (k + 1)^3$.
2. Dimostra che $\dim\mathcal{P}_k^H = k + 1$.
3. Concludi che $L^2(\mathbb{CP}^2)$ è la somma ortogonale degli spazi $\mathcal{H}_k$ e che ognuno di essi è irriducibile.
:::

::: exercise exr:pewe-random-angle {level=2}
A ogni passo l'asse è uniforme e l'angolo è indipendente da esso con densità $w$ su $[0, \pi]$. Trova i fattori $r_l$. Quali sono essi per un angolo uniforme? Confronta la limitazione con l'@ex:pewe-quarter. Per quali $w$ tutti gli $r_l$ con $l \ge 1$ sono uguali a $0$?
:::

::: exercise exr:pewe-countable {level=2}
Sia $G$ un gruppo di Lie compatto. Usa una rappresentazione fedele per trovare un insieme numerabile di funzioni denso in $C(G)$. Concludi che $L^2(G)$ ha un sistema ortonormale completo numerabile.
:::

::: exercise exr:pewe-infinite-torus {level=2}
Sia $G$ il prodotto di infiniti cerchi numerabili. Trova $\widehat G$ e dimostra che $G$ non ha rappresentazioni fedeli.
:::

::: exercise exr:pewe-even {level=2}
Sia $\rho \colon SU(2) \to SO(3)$ il rivestimento doppio. Dimostra che l'applicazione $\varphi \mapsto \varphi \circ \rho$ è una biiezione da $\mathcal{R}(SO(3))$ all'insieme di tutte le $\psi \in \mathcal{R}(SU(2))$ con $\psi(-g) = \psi(g)$, le funzioni pari su $S^3$. Quali $V_m$ compaiono in quelle dispari?
:::

::: exercise exr:pewe-limit {level=3}
Sia $G$ un gruppo compatto. Dimostra che esistono sottogruppi normali chiusi $N_1 \supseteq N_2 \supseteq \cdots$ tali che ogni $G/N_j$ sia isomorfo a un gruppo di Lie compatto e $\bigcap_j N_j = \{e\}$. Dimostra che l'applicazione $g \mapsto (gN_1, gN_2, \dots)$ è un isomorfismo di $G$ sul gruppo di tutte le successioni $(x_j)$ con $x_j \in G/N_j$ per cui $x_{j+1}$ tende a $x_j$ per ogni $j$.
:::

::: exercise exr:pewe-uniform {level=3}
Una successione $x_1, x_2, \dots$ in un gruppo compatto $G$ è uniformemente distribuita se $\frac1N\sum_{n \le N} f(x_n) \to \int_G f \, dg$ per ogni $f \in C(G)$. Dimostra che questo vale esattamente per $\frac1N\sum_{n \le N} \varphi(x_n) \to 0$ per ogni coefficiente matriciale $\varphi$ di ogni rappresentazione irriducibile non banale. Per quali $x \in U(1)$ la successione $x, x^2, x^3, \dots$ è uniformemente distribuita?
:::

::: exercise exr:pewe-dense {level=3}
1. Dimostra che le potenze di un elemento di $SU(2)$ non sono mai dense in $SU(2)$.
2. Siano $a = \frac15(3 + 4i)$ e $b = \frac15(3 + 4j)$ come quaternioni unitari. Dimostra che $(3 + 4i)^n - (3 + 4i)$ ha coordinate divisibili per $5$ per $n \ge 1$, quindi $a^n \ne 1$. Dimostra che i prodotti delle potenze di $a$ e $b$ sono densi in $SU(2)$.
:::

::: exercise exr:pewe-tannaka {level=4 source=tannaka1939}
Le rappresentazioni di un gruppo compatto $G$ determinano $G$. Per ogni rappresentazione $V$ di $G$ sia data un'applicazione lineare $u_V \colon V \to V$ tale che

- $Su_V = u_{V'}S$ per ogni applicazione $G$-equivariante $S \colon V \to V'$,
- $u_{V \otimes V'} = u_V \otimes u_{V'}$, $u_{\overline V} = \overline{u_V}$, e $u_{\mathbb{C}} = 1$ per la rappresentazione banale.

Dimostra che esiste un unico $g \in G$ tale che $u_V = g|_V$ per ogni $V$. Inizia con una sola $V$: se $u_V$ non appartiene all'immagine $\rho(G)$ di $G$, separa $\rho(G)$ da $\rho(G)u_V$ mediante un polinomio nelle entries e nei loro coniugati.
:::

::: exercise exr:pewe-planes {level=4 source=rosenthal1994}
In $\mathbb{R}^n$ scegli un piano casuale uniforme e ruota di un angolo fisso $\theta \in (0, \pi]$ in tale piano, con probabilità $\frac12$ in ognuna delle due direzioni. Ripeti l'operazione in modo indipendente. Sia $T_m$ la traccia del prodotto dopo $m$ passi e sia $a = 1 - \cos\theta$.

1. Dimostra che la media di $T_m$ è $n(1 - \frac{2a}n)^m$.
2. Trova la media di $T_m^2$ a partire dalle parti $\mathbb{C}$, $\Lambda^2$ e le matrici simmetriche di traccia $0$ di $\mathbb{C}^n \otimes \mathbb{C}^n$.
3. Sia $c > 0$ e sia $m$ la parte intera di $\frac{n(\log n - c)}{2a}$. Dimostra che per $n \to \infty$ il limite inferiore della distanza $d_{TV}$ della legge da $\mu_{SO(n)}$ è almeno $1 - 8e^{-2c}$. Quindi sono necessari circa $\frac{n\log n}{2(1 - \cos\theta)}$ passi.
:::

::: exercise exr:pewe-sixty {level=2 compute=true}
Supponi che ogni rotazione abbia angolo $60^\circ$. Calcola i primi $12$ fattori $r_l$ e la limitazione $\frac12\sqrt{B_n}$ per $n = 1, \dots, 10$. Dopo quante rotazioni la distanza è al massimo $0.05$ secondo la limitazione? Confronta con le rotazioni di $90^\circ$.
:::

::: exercise exr:pewe-lean {level=1 lean=true}
Sia $G$ un gruppo finito con una rappresentazione $\rho$ su uno spazio complesso $V$ in cui solo $0$ è fissata da tutte le $g$. Dimostra in Lean che $\sum_g f(\rho(g)v) = 0$ per ogni forma lineare $f$ e ogni $v \in V$.
:::

::: lean exr:pewe-lean
:::
