---
title: Calore e onde su un aperto limitato
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/06-psv-evolution.md
source_hash: "c2ab9b23"
translator: agent
reviewed_by: ""
---

Sia $U$ limitato, aperto e non vuoto, con i $\lambda_k$ e le $\varphi_k$ del @thm:psv-eigenfunctions. Mettiamo $U$ nel ghiaccio: $u_t = \Delta u$ in $U$ per $t > 0$, con $u = 0$ su $\partial U$ e dato iniziale $g \in L^2(U)$. I prodotti sono $e^{-\lambda_k t} \varphi_k(x)$, e la serie è
$$ u(x, t) = \sum_{k=1}^\infty c_k \, e^{-\lambda_k t} \varphi_k(x) , \qquad c_k = \langle g, \varphi_k \rangle . $$ {#eq:psv-heat-series}
Serve una stima delle derivate delle $\varphi_k$ all'interno di $U$. La dà il passaggio a $U \times \mathbb{R}$.

::: lemma lem:psv-interior (Stima interna) {lean="none: Mathlib has no interior elliptic regularity for weak eigenfunctions"}
Sia $K \subset U$ compatto, $0 < \varepsilon < \mathrm{dist}(K, \partial U)$, e sia $\partial^\alpha$ una derivata in $x$. Esiste una costante $C$ tale che per ogni somma finita $f = \sum b_k \varphi_k$
$$ \max_K |\partial^\alpha f| \le C \Big( \sum b_k^2 \, e^{2\varepsilon\sqrt{\lambda_k}} \Big)^{1/2} . $$
:::

::: proof
La funzione $h(x, s) = \sum b_k e^{\sqrt{\lambda_k} s} \varphi_k(x)$ è armonica in $U \times \mathbb{R}$ e $h(x, 0) = f(x)$. Sia $\rho_\varepsilon$ un mollificatore radiale su $\mathbb{R}^{n+1}$ che vale $0$ fuori dalla palla di raggio $\varepsilon$. Per $x$ vicino a $K$ vale $f(x) = \int h(y, s) \rho_\varepsilon(x - y, -s) \, dy \, ds$ per l'@eq:plp-mollified. La derivata $\partial^\alpha$ agisce su $\rho_\varepsilon$. Per la disuguaglianza di Cauchy-Schwarz, $|\partial^\alpha f(x)|^2$ è al più una costante moltiplicata per $\int_{-\varepsilon}^{\varepsilon} \int_U h^2 \, dy \, ds$. L'integrale interno è $\sum b_k^2 e^{2\sqrt{\lambda_k} s} \le \sum b_k^2 e^{2\varepsilon\sqrt{\lambda_k}}$.
:::

::: proposition prop:psv-heat-general (Calore su un aperto limitato) {lean="none: needs the Dirichlet eigenfunctions of a bounded open set, which Mathlib does not have"}
Sia $g \in L^2(U)$.

1. La serie dell'@eq:psv-heat-series e tutte le sue serie derivate convergono uniformemente sui sottoinsiemi compatti di $U \times (0, \infty)$. Quindi lì $u$ è di classe $C^\infty$, e $u_t = \Delta u$.
2. Per ogni $t > 0$ la funzione $u(\cdot, t)$ appartiene a $V(U)$, con $D(u, u) \le \frac{\lVert g \rVert^2}{2et}$. Per $t \to 0$, $u(\cdot, t) \to g$ in $L^2(U)$.
3. $\lVert u(\cdot, t) \rVert \le e^{-\lambda_1 t} \lVert g \rVert$ per ogni $t > 0$.
4. Sia $v \in C^2(U \times (0, \infty))$ con $v_t = \Delta v$, $v(\cdot, t) \in V(U)$ per $t > 0$, e $v(\cdot, t) \to g$ in $L^2(U)$ per $t \to 0$. Sia $D(v(\cdot, t), v(\cdot, t))$ limitato sui sottoinsiemi compatti di $(0, \infty)$. Allora $v = u$.
:::

Quindi i valori nulli al bordo valgono nel senso di $V(U)$, e il dato iniziale nel senso di $L^2(U)$. Per un insieme con bordo irregolare, o per dati con salti, non si può pretendere di più.

::: proof
*Parte 1.* Una derivata $\partial_t^j \partial^\alpha$ dei termini con $N < k \le M$ è $\partial^\alpha$ di una somma finita con $b_k = c_k (-\lambda_k)^j e^{-\lambda_k t}$. Per $t \ge \tau > 0$ il lemma la stima su $K$ con
$$ C \Big( \sum_{k > N} c_k^2 \, \lambda_k^{2j} e^{-2\lambda_k \tau + 2\varepsilon\sqrt{\lambda_k}} \Big)^{1/2} . $$
I fattori dopo $c_k^2$ sono limitati, poiché $\lambda_k \to \infty$, e $\sum c_k^2 < \infty$. Quindi la stima tende a $0$ per $N \to \infty$, e si può derivare termine per termine.

*Parti 2 e 3.* Vale $\lambda e^{-2\lambda t} \le \frac{1}{2et}$ per ogni $\lambda > 0$. Quindi $\sum \lambda_k c_k^2 e^{-2\lambda_k t} \le \frac{1}{2et} \sum c_k^2$, e si applica la parte 3 del @thm:psv-eigenfunctions. Inoltre, $\lVert u(\cdot, t) - g \rVert^2 = \sum c_k^2 (1 - e^{-\lambda_k t})^2$. Ogni termine tende a $0$ ed è al più $c_k^2$, quindi la somma tende a $0$. Infine $\sum c_k^2 e^{-2\lambda_k t} \le e^{-2\lambda_1 t} \sum c_k^2$.

*Parte 4.* Sia $a_k(t) = \langle v(\cdot, t), \varphi_k \rangle$. Per una funzione test $\psi$ su $U$ e $0 < t_1 < t_2$ si può derivare sotto il segno di integrale, poiché $\psi$ è nulla all'esterno di un insieme compatto. Con l'@eq:psv-gradient ottieni
$$ \langle v(\cdot, t_2), \psi \rangle - \langle v(\cdot, t_1), \psi \rangle = \int_{t_1}^{t_2} \int_U v \, \Delta\psi \, dx \, dt = -\int_{t_1}^{t_2} D(v(\cdot, t), \psi) \, dt . $$
Fai tendere $\psi$ a $\varphi_k$ in $V(U)$. Allora $D(v(\cdot, t), \psi)$ tende a $D(v(\cdot, t), \varphi_k) = \lambda_k a_k(t)$, uniformemente per $t_1 \le t \le t_2$, perché lì $D(v, v)$ è limitato. Quindi $a_k(t_2) - a_k(t_1) = -\lambda_k \int_{t_1}^{t_2} a_k \, dt$, e $a_k(t) = a_k(0^+) e^{-\lambda_k t}$. Per $t \to 0$ vale $a_k(t) \to \langle g, \varphi_k \rangle = c_k$. Quindi $v$ e $u$ hanno gli stessi coefficienti per ogni $t$.
:::

## Un sistema lineare di dimensione infinita

Un sistema lineare $c' = Ac$ in $\mathbb{R}^N$ ha soluzione $e^{tA} c(0)$, e in una base di autovettori si scompone in $c_k' = -\lambda_k c_k$. L'equazione del calore è la stessa con infinite coordinate. Le coordinate di $u(\cdot, t)$ nella base $\varphi_1, \varphi_2, \dots$ sono $c_k(t) = c_k e^{-\lambda_k t}$. Per questo si scrive
$$ u(\cdot, t) = e^{t\Delta} g , \qquad e^{t\Delta} \varphi_k = e^{-\lambda_k t} \varphi_k , \qquad e^{(s+t)\Delta} = e^{s\Delta} e^{t\Delta} \quad (s, t \ge 0) . $$ {#eq:psv-semigroup}
C'è una novità. I numeri $-\lambda_k$ non sono limitati inferiormente, quindi $e^{t\Delta}$ è un operatore limitato solo per $t \ge 0$. Il calore non può andare all'indietro nel tempo.

Per $t$ grande prevale il primo termine. Se $U$ è connesso e $c_1 \ne 0$, allora $e^{\lambda_1 t} u(\cdot, t) \to c_1 \varphi_1$ in $L^2(U)$, qualunque sia il dato iniziale. Quindi $\lambda_1$ è il tasso con cui $U$ si raffredda.

Le onde funzionano allo stesso modo. Sia $c = 1$, $g \in V(U)$ e $h \in L^2(U)$, con coefficienti $a_k$ e $b_k$. La serie $u = \sum \big( a_k \cos \sqrt{\lambda_k} t + \frac{b_k}{\sqrt{\lambda_k}} \sin \sqrt{\lambda_k} t \big) \varphi_k$ converge in $V(U)$, e la sua serie derivata in $t$ converge in $L^2(U)$, per ogni $t$. Ogni coordinata soddisfa $a'' = -\lambda_k a$. L'energia
$$ \tfrac12 \lVert u_t \rVert^2 + \tfrac12 D(u, u) = \tfrac12 \sum_{k=1}^\infty ( \lambda_k a_k^2 + b_k^2 ) $$
non dipende da $t$. Quindi un'onda non decade, e in generale $u$ non è più regolare dei suoi dati.

::: check chk:psv-evolution
1. Quale termine dell'@eq:psv-heat-series determina il tasso di decadimento se $\langle g, \varphi_1 \rangle = 0$?
2. La parte 3 della @prop:psv-heat-general è ottimale?
3. Perché la dimostrazione della parte 1 non vale per $t = 0$?
:::
