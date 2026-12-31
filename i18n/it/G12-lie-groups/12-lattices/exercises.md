---
title: Esercizi
source: content/G12-lie-groups/12-lattices/exercises.md
source_hash: "6974744f"
translator: agent
reviewed_by: ""
---

::: exercise exr:mahl-points {level=1}
Trova il punto di $\mathcal{F}$ per i reticoli con le basi (a) $(1, 0)$, $(0, 1)$; (b) $(3, 1)$, $(1, 2)$; (c) $(3, 0)$, $(1, 1)$; (d) $(2, 0)$, $(1, \sqrt3)$. (La forma di un reticolo non dipende dal suo covolume.)
:::

::: exercise exr:mahl-reduce {level=1}
Riduci la base $(13, 5)$, $(8, 3)$ con l'@alg:mahl-reduce. Quale reticolo è, e come puoi riconoscerlo senza l'algoritmo?
:::

::: exercise exr:mahl-not-lattice {level=1}
Sia $\Gamma \subset SL(2, \mathbb{R})$ il gruppo delle matrici $\begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$ con $m \in \mathbb{Z}$. Dimostra che $\Gamma$ è discreto, ma non è un reticolo in $SL(2, \mathbb{R})$.
:::

::: exercise exr:mahl-hexagonal {level=1}
Sia $\tau \in \mathcal{F}$.

1. Dimostra che il reticolo $\mathbb{Z} + \mathbb{Z}\tau$ ha $2$, $4$ o $6$ vettori minimi, e trova quando capita ogni caso.
2. Dimostra che un elemento di $SL(2, \mathbb{Z})$ diverso da $\pm I$ fissa $\tau$ solo se $\tau = i$ oppure $\tau$ è un vertice di $\mathcal{F}$.
3. Quanti vettori minimi hanno i reticoli in $X_2$ con $\ell$ massima?
:::

::: exercise exr:mahl-cocompact {level=2}
Sia $\Gamma$ un sottogruppo discreto di un gruppo di Lie $G$ tale che $G/\Gamma$ sia compatto. Dimostra che $G$ è unimodulare e che $\Gamma$ è un reticolo in $G$. (Prendi $u \ge 0$ in $C_c(G)$ con $\sum_\gamma u(g\gamma) = 1$ per ogni $g$. Per una misura di Haar a destra $\nu$, mostra che $\int u \, d\nu$ è lo stesso numero per tutte le $u$ di questo tipo.)
:::

::: exercise exr:mahl-finite-index {level=2}
Sia $G$ un gruppo di Lie unimodulare la cui topologia ha una base numerabile, sia $\Gamma$ un sottogruppo discreto e sia $\Gamma' \subseteq \Gamma$ un sottogruppo di indice finito $m$. Dimostra che $\operatorname{covol}(\Gamma') = m\operatorname{covol}(\Gamma)$. Quindi $\Gamma'$ è un reticolo esattamente quando lo è $\Gamma$.
:::

::: exercise exr:mahl-unipotent {level=2}
Sia $N$ il gruppo delle matrici triangolari superiori reali $n \times n$ con tutti $1$ sulla diagonale. Dimostra che le matrici in $N$ a elementi interi formano un reticolo cocompatto in $N$.
:::

::: exercise exr:mahl-short {level=2}
Dimostra di nuovo l'@eq:mahl-short usando l'area di una parte di $\mathcal{F}$. Poi mostra che per $1 \le r \le (4/3)^{1/4}$
$$ \lambda_1(\ell < r) = \frac6\pi\Big( \arcsin x_0 + r^2\big( \tfrac12 - x_0 \big) \Big) , \qquad x_0 = \sqrt{1 - r^{-4}} . $$ {#eq:mahl-short-long}
:::

::: exercise exr:mahl-bounded-basis {level=2}
Dimostra che un insieme $M \subseteq X_n$ ha chiusura compatta esattamente quando esiste un numero $R$ tale che ogni $\Lambda \in M$ abbia una base i cui vettori hanno tutti lunghezza al più $R$.
:::

::: exercise exr:mahl-forms {level=2}
1. Sia $p$ un numero primo con resto $3$ nella divisione per $4$. Dimostra che $x^2 + y^2 = pz^2$ non ha soluzioni intere diverse da $(0, 0, 0)$.
2. Trova una soluzione di $x^2 + y^2 = 5z^2$ con $z = 1$. Che cosa dice il @thm:mahl-anisotropic per le forme $x^2 + y^2 - 7z^2$ e $x^2 + y^2 - 5z^2$?
:::

::: exercise exr:mahl-quadratic {level=2}
Sia $\alpha$ una radice irrazionale di $aX^2 - bX + c$ con $a \ne 0$, $b$, $c$ interi, e sia $\alpha'$ l'altra radice. Sia $Q(m, q) = am^2 + bmq + cq^2$.

1. Dimostra che $Q(m, q) = a(m + q\alpha)(m + q\alpha')$ e che è $\ne 0$ per interi $(m, q) \ne (0, 0)$.
2. Trova una matrice $M = \begin{pmatrix} 1 & 0 \\ \beta & 1 \end{pmatrix}\begin{pmatrix} 1 & \alpha \\ 0 & 1 \end{pmatrix}$ tale che $M^{-1}g_tM$ conservi $Q$ per ogni $t$.
3. Concludi dal @thm:mahl-anisotropic che $\alpha$ è mal approssimabile.
:::

::: exercise exr:mahl-sol {level=3}
Sia $G = \mathbb{R}^2 \rtimes \mathbb{R}$ con il prodotto $(v, s)(w, t) = (v + g_sw, s + t)$, dove $g_s = \operatorname{diag}(e^s, e^{-s})$. Sia $S = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$. Scegli $P$ e $T > 0$ con $PSP^{-1} = g_T$, e mostra che $\Gamma = \{ (Pm, kT) : m \in \mathbb{Z}^2, k \in \mathbb{Z} \}$ è un reticolo cocompatto in $G$. Confronta con l'@ex:mahl-axb-none.
:::

::: exercise exr:mahl-cusp-measure {level=3}
Sia $n \ge 2$. Dimostra che esistono numeri $0 < c < C$ con $cr^n \le \lambda_1(\ell < r) \le Cr^n$ per $0 < r \le 1$. Concludi che $X_n$ non è compatto. (Mostra prima che $a_1^n = \prod_i t_i^{n - i}$. Per la disuguaglianza inferiore usa la parte di $\mathfrak{S}$ con $\frac12 \le t_i \le 1$ per $i \ge 2$.)
:::

::: exercise exr:mahl-free {level=3}
Sia $U = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ e $L = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$, e sia $F$ il gruppo generato da $U$ e $L$.

1. Dimostra che $F$ è un gruppo libero con generatori liberi $U$ e $L$. (Guarda gli insiemi $|x| > |y|$ e $|x| < |y|$ nel piano.)
2. Dimostra che $F$ è l'insieme delle matrici in $SL(2, \mathbb{Z})$ con elementi pari fuori dalla diagonale e con elementi diagonali di resto $1$ nella divisione per $4$.
3. Concludi che $F$ è un reticolo in $SL(2, \mathbb{R})$.
:::

::: exercise exr:mahl-density {level=4 source=siegel1945b}
Sia $n \ge 2$. Usa il @thm:mahl-siegel-formula e il criterio di Mahler per mostrare che almeno un reticolo in $\mathbb{R}^n$ ha un impacchettamento di palle uguali attorno ai suoi punti con densità almeno $2\zeta(n)/2^n$. Confronta per $n = 2$ con il reticolo esagonale.
:::

::: exercise exr:mahl-matrix {level=4 source=dani1985}
Sia $A$ una matrice reale $m \times n$. $A$ si chiama mal approssimabile se esiste $c > 0$ tale che $|Aq + p|^m|q|^n \ge c$ per ogni $q \in \mathbb{Z}^n \setminus \{0\}$ e $p \in \mathbb{Z}^m$. Sia
$$ \Lambda_A = \begin{pmatrix} I & A \\ 0 & I \end{pmatrix}\mathbb{Z}^{m + n} , \qquad g_t = \begin{pmatrix} e^{t/m}I & 0 \\ 0 & e^{-t/n}I \end{pmatrix} . $$ {#eq:mahl-matrix-flow}
Dimostra che $\{ g_t\Lambda_A : t \ge 0 \}$ ha chiusura compatta in $X_{m + n}$ esattamente quando $A$ è mal approssimabile.
:::

::: exercise exr:mahl-law {level=2 compute=true}
Scegli $100000$ reticoli casuali con l'@alg:mahl-sample. Confronta la quota con $\ell < r$ con la probabilità esatta per $r = 0.5$, $1$, $1.02$ e $1.05$.
:::

::: exercise exr:mahl-lean {level=1 lean=true}
Dimostra in Lean che gli interi con $x^2 + y^2 = 3z^2$ sono tutti $0$.
:::

::: lean exr:mahl-lean
:::
