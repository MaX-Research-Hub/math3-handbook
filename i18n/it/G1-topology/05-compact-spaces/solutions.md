---
title: Soluzioni
source: content/G1-topology/05-compact-spaces/solutions.md
source_hash: "5a0838c5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tcpt-covers
1. Tutti e due sono compatti. Lo spazio di Sierpiński è finito. Nella topologia cofinita ogni sottoinsieme è compatto, come mostrato nel testo.
2. Gli insiemi $(n - 1/2, n + 1/2)$ con $n \in \mathbb{Z}$ sono aperti e ricoprono $\mathbb{Z}$, e ognuno contiene un solo intero. Nessuna loro parte finita ricopre $\mathbb{Z}$.
3. Ogni parte finita della famiglia ha come intersezione $F_n$ per l'indice massimo $n$, e $F_n$ non è vuoto. Quindi la famiglia ha la proprietà dell'intersezione finita, e il @thm:tcpt-fip dà un punto comune.
:::

::: answer chk:tcpt-hausdorff
1. Lo spazio $\mathbb{Q}$ è uno spazio metrico, quindi è uno spazio di Hausdorff. Lo spazio di Sierpiński non lo è: l'unico insieme aperto contenente $0$ è l'intero spazio. Nella topologia conumerabile su $\mathbb{R}$ due insiemi aperti non vuoti hanno complementari numerabili, quindi si incontrano, e lo spazio non è di Hausdorff.
2. L'applicazione $t \mapsto q(t, 1)$ è continua su $[-1, 1]$, quindi $K$ è compatto per il @thm:tcpt-image. Ogni intorno di $0_2$ contiene $q(t, 2) = q(t, 1)$ per $t \ne 0$ abbastanza piccolo, e quindi incontra $K$. Ma $0_2 \notin K$.
3. L'applicazione $t \mapsto (\cos 2\pi t, \sin 2\pi t)$. Lo spazio $[0, 1)$ non è compatto, e l'applicazione inversa non è continua in $(1, 0)$.
:::

::: answer chk:tcpt-products
1. La circonferenza $S^1$ è chiusa e limitata in $\mathbb{R}^2$, quindi è compatta, e lo è anche $[0, 1]$. Usa il @thm:tcpt-finite-product.
2. L'insieme $[0, 1] \times \mathbb{R}$ non è compatto, poiché non è limitato. Il secondo insieme è chiuso e contenuto nel quadrato $[-1, 1]^2$, quindi è compatto.
3. Sia $C \subseteq X \times Y$ chiuso, e sia $y \notin \pi(C)$, dove $\pi$ è la proiezione su $Y$. Allora l'insieme aperto $(X \times Y) \setminus C$ contiene $X \times \{ y \}$. Il lemma del tubo, con i fattori scambiati, dà un aperto $W \ni y$ con $X \times W$ disgiunto da $C$. Quindi $W$ non incontra $\pi(C)$, e $\pi(C)$ è chiuso.
:::

::: answer chk:tcpt-variants
1. Sia $F$ chiuso in uno spazio numerabilmente compatto $X$ e siano $U_1, U_2, \dots$ insiemi aperti di $X$ che ricoprono $F$. Aggiungi $X \setminus F$ e prendi un ricoprimento finito di $X$.
2. Con la topologia discreta, no: l'insieme $\mathbb{N}$ non ha punti di accumulazione. Con la topologia cofinita, sì: ogni punto è punto di accumulazione di ogni insieme infinito, poiché un suo intorno aperto contiene tutti i punti tranne un numero finito.
3. Ogni intorno aperto di $\omega_1$ contiene un intervallo $(\alpha, \omega_1]$, che contiene ordinali numerabili, quindi $\omega_1$ è un punto di accumulazione. Una successione $(\alpha_n)$ di ordinali numerabili ha estremo superiore numerabile $\gamma$, come nella dimostrazione della @prop:tcpt-omega-one. Allora $(\gamma, \omega_1]$ è un intorno aperto di $\omega_1$ che non contiene nessun termine della successione.
:::

::: answer chk:tcpt-local
1. Sì. Per $x \in [0, 1)$ l'aperto $[0, (x + 1)/2)$ del sottospazio contiene $x$ ed è contenuto nel compatto $[0, (x + 1)/2]$, e il punto $2$ è isolato.
2. È omeomorfo a $[0, 1]$, con $\infty \mapsto 1$, per la parte 3 del @thm:tcpt-one-point. L'@exr:tcpt-interval-circle chiede i dettagli.
3. Due numeri $m$ e $n$ hanno gli aperti $\{ m \}$ e $\{ n \}$. Un numero $n$ e il punto $\infty$ hanno gli aperti $\{ n \}$ e $\mathbb{N}^* \setminus \{ n \}$; il secondo è aperto, poiché $\{ n \}$ è chiuso e compatto.
:::

::: answer chk:tcpt-proper
1. La prima è propria: la controimmagine di un compatto $K \subseteq [0, R]$ è un sottoinsieme chiuso del disco di raggio $\sqrt{R}$. La seconda non lo è: la controimmagine di $\{ 0 \}$ è una retta.
2. Se $f \colon X \to Y$ e $g \colon Y \to Z$ sono proprie e $K \subseteq Z$ è compatto, allora $(g \circ f)^{-1}(K) = f^{-1}(g^{-1}(K))$, e $g^{-1}(K)$ è compatto.
3. La controimmagine di $K$ tramite un omeomorfismo $h$ è l'immagine di $K$ tramite l'applicazione continua $h^{-1}$, quindi è compatta per il @thm:tcpt-image.
:::

## Esercizi

::: solution exr:tcpt-which
1. Compatto, poiché uno spazio finito ha un numero finito di aperti.
2. Non compatto: non è chiuso in $\mathbb{R}^2$, e un sottoinsieme compatto di uno spazio di Hausdorff è chiuso.
3. Compatto: è chiuso e limitato in $\mathbb{R}^3$.
4. Non compatto. Se l'insieme è numerabile, la topologia è discreta. Se è non numerabile, prendi punti distinti $a_1, a_2, \dots$ e sia $U_n$ il complementare dell'insieme di tutti gli $a_m$ con $m \ne n$. Questi insiemi sono aperti e ricoprono lo spazio, e $a_n$ appartiene solo a $U_n$.
5. Non compatto, come mostrato nella @sec:tcpt-covers.
6. Compatto. Un intorno aperto di $0$ nella retta di Sorgenfrey contiene un intervallo $[0, \varepsilon)$, quindi contiene tutti tranne un numero finito dei punti $1/n$; un numero finito di altri aperti contiene il resto.
7. Compatto, poiché ogni sottoinsieme di uno spazio cofinito è compatto.
:::

::: solution exr:tcpt-no-subcover
Per $\mathbb{R}$, gli intervalli $(-n, n)$. Per il disco aperto, i dischi di raggio $1 - 1/n$ centrati in $0$. Per $\mathbb{Q} \cap [0, 1]$, gli insiemi dei punti $q$ con $|q - 1/\sqrt{2}| > 1/n$: la loro unione è l'intero insieme, poiché $1/\sqrt{2}$ è irrazionale, e ogni unione finita lascia fuori i razionali vicini a $1/\sqrt{2}$. Per $[0, \omega_1)$, gli insiemi $[0, \alpha)$ con $\alpha < \omega_1$.
:::

::: solution exr:tcpt-interval-circle
Lo spazio $(0, 1)$ è di Hausdorff localmente compatto. L'applicazione $t \mapsto (\cos 2\pi t, \sin 2\pi t)$ è un omeomorfismo da $(0, 1)$ su $S^1 \setminus \{ (1, 0) \}$: è una biiezione continua, e la sua inversa è continua, poiché è data da una funzione argomento a valori in $(0, 1)$. La circonferenza è compatta e di Hausdorff, quindi la parte 3 del @thm:tcpt-one-point dà $(0, 1)^* \cong S^1$. Allo stesso modo, l'identità di $[0, 1)$ è un omeomorfismo su $[0, 1] \setminus \{ 1 \}$, quindi $[0, 1)^* \cong [0, 1]$.
:::

::: solution exr:tcpt-tube-proof
Gli insiemi $V_y$ ricoprono $Y$, quindi un numero finito di questi, $V_{y_1}, \dots, V_{y_k}$, ricopre $Y$. Sia $W = U_{y_1} \cap \dots \cap U_{y_k}$, un intorno aperto di $x$. Sia $(a, b) \in W \times Y$. Allora $b \in V_{y_i}$ per qualche $i$, e $a \in U_{y_i}$, quindi $(a, b) \in U_{y_i} \times V_{y_i} \subseteq N$. Quindi $W \times Y \subseteq N$.
:::

::: solution exr:tcpt-two-compact
Per ogni $y \in L$, il @thm:tcpt-compact-closed dà insiemi aperti disgiunti $U_y \supseteq K$ e $V_y \ni y$. Un numero finito di insiemi $V_{y_1}, \dots, V_{y_k}$ ricopre $L$. Sia $V$ la loro unione e $U = U_{y_1} \cap \dots \cap U_{y_k}$.
:::

::: solution exr:tcpt-intersection
1. Tutti e due gli insiemi sono chiusi, quindi la loro intersezione $C$ è chiusa. È un sottoinsieme chiuso del compatto $K$, quindi è compatto per il @thm:tcpt-closed-subset nello spazio $K$.
2. Sia $K_i = q([-1, 1] \times \{ i \})$ per $i = 1, 2$. Tutti e due sono compatti come immagini continue di $[-1, 1]$. La loro intersezione è $q(([-1, 0) \cup (0, 1]) \times \{ 1 \})$, che è omeomorfa a $[-1, 0) \cup (0, 1]$ e non è compatta.
:::

::: solution exr:tcpt-order-max
Supponi che $f(X)$ non abbia un massimo. Allora ogni $x \in X$ ha un $y \in f(X)$ con $f(x) < y$, quindi gli aperti $f^{-1}((-\infty, y))$ con $y \in f(X)$ ricoprono $X$. Un numero finito di questi ricopre $X$, per $y_1, \dots, y_n$. Sia $y_j$ il più grande di questi. Allora $f(x) < y_j$ per ogni $x$, il che è falso per un punto $x$ con $f(x) = y_j$.
:::

::: solution exr:tcpt-product-factors
La proiezione $X \times Y \to X$ è continua e suriettiva, quindi $X$ è compatto per il @thm:tcpt-image. Che la proiezione sia chiusa è la parte 3 del @chk:tcpt-products, con i fattori scambiati. L'iperbole $\{ (x, y) : x y = 1 \}$ è chiusa, e la sua proiezione sul primo fattore è $\mathbb{R} \setminus \{ 0 \}$, che non è chiusa.
:::

::: solution exr:tcpt-lean
```lean
example {X : Type*} [TopologicalSpace X] [CompactSpace X] (s : Set X) (hs : IsClosed s) :
    IsCompact s :=
  hs.isCompact

example {X : Type*} [TopologicalSpace X] [T2Space X] (s : Set X) (hs : IsCompact s) :
    IsClosed s :=
  hs.isClosed
```
:::

::: solution exr:tcpt-omega-one-closed
1. Sia $B$ l'insieme degli ordinali $\beta \le \omega_1$ tali che un numero finito di insiemi di $\mathcal{U}$ ricopra $[\beta, \omega_1]$. Un insieme di $\mathcal{U}$ contiene $\omega_1$ e contiene un intervallo $(\alpha, \omega_1]$, quindi $\alpha + 1 \in B$. Sia $\beta$ l'elemento minimo di $B$ e supponi $\beta > 0$. Un insieme $U \in \mathcal{U}$ contiene $\beta$. Se $\beta$ è un ordinale limite, allora $U$ contiene un intervallo $(\alpha, \beta]$ con $\alpha < \beta$, e allora $\alpha + 1 < \beta$ appartiene a $B$. Se $\beta = \alpha + 1$, allora un insieme di $\mathcal{U}$ contiene $\alpha$, e $\alpha \in B$. Tutti e due i casi contraddicono la scelta di $\beta$, quindi $\beta = 0$.
2. Lo spazio $[0, \omega_1]$ è compatto, la sua topologia d'ordine è di Hausdorff, e $[0, \omega_1)$ è il sottospazio senza il punto $\omega_1$. Vale la parte 3 del @thm:tcpt-one-point, poiché $[0, \omega_1)$ è localmente compatto. Ogni punto $\alpha$ appartiene all'aperto $[0, \alpha + 1)$, che è contenuto nel compatto $[0, \alpha]$ per la parte 1 con $\alpha$ al posto di $\omega_1$.
3. Una successione in $[0, \omega_1]$ assume il valore $\omega_1$ infinite volte, e allora ha una sottosuccessione costante, oppure ha una sottosuccessione in $[0, \omega_1)$, che ha una sottosuccessione convergente per la @prop:tcpt-omega-one.
:::

::: solution exr:tcpt-q-star
La parte 1 del @thm:tcpt-one-point mostra che $\mathbb{Q}^*$ è compatto. Sia $U$ un intorno aperto di $0$ e $\mathbb{Q}^* \setminus K$ un intorno aperto di $\infty$, con $K$ compatto. Un sottoinsieme compatto di $\mathbb{Q}$ ha interno vuoto in $\mathbb{Q}$, per il ragionamento della @sec:tcpt-local. Quindi $U \not\subseteq K$, e i due aperti si incontrano. La parte 2 della dimostrazione non vale più, poiché $0$ non ha un intorno compatto.
:::

::: solution exr:tcpt-closed-fibres
L'insieme $X \setminus U_y$ è chiuso, quindi $f(X \setminus U_y)$ è chiuso, e $V_y$ è aperto. Contiene $y$, poiché $f^{-1}(y) \subseteq U_y$. Poi $f^{-1}(V_y) \subseteq U_y$. Un numero finito di insiemi $V_{y_1}, \dots, V_{y_k}$ ricopre $K$. Allora $f^{-1}(K)$ è contenuto in $U_{y_1} \cup \dots \cup U_{y_k}$, unione finita di insiemi di $\mathcal{U}$.
:::

::: solution exr:tcpt-compact-nbhds
Sia $U$ aperto e $K$ compatto con $x \in U \subseteq K$. L'insieme $K$ è uno spazio compatto di Hausdorff, e il punto $x$ e l'insieme $K \setminus (U \cap W)$ sono disgiunti. Il secondo insieme è chiuso in $K$, quindi compatto. Per il @thm:tcpt-compact-closed in $K$ esistono insiemi disgiunti $A \ni x$ e $B \supseteq K \setminus (U \cap W)$, aperti in $K$. Sia $V = A \cap U \cap W$, che è aperto in $X$. La sua chiusura è contenuta in $K$, poiché $K$ è chiuso, e non incontra $B$, poiché $K \setminus B$ è chiuso in $K$ e contiene $A$. Quindi $\overline{V} \subseteq K \setminus B \subseteq U \cap W \subseteq W$, e $\overline{V}$ è compatto come sottoinsieme chiuso di $K$.
:::

::: solution exr:tcpt-not-sequential
Sia $S = \{ n_2, n_4, n_6, \dots \}$. Allora $x_{n_k}(S) = 1$ per $k$ pari e $x_{n_k}(S) = 0$ per $k$ dispari, poiché gli indici $n_k$ sono distinti. La proiezione sulla coordinata $S$ è continua, quindi se $x_{n_k} \to x$, allora $x_{n_k}(S) \to x(S)$ nello spazio discreto $\{ 0, 1 \}$. Ma questa successione assume tutti e due i valori infinite volte, quindi non converge.
:::

::: solution exr:tcpt-bicompact
L'articolo chiama bicompatto uno spazio in cui ogni ricoprimento aperto ha un sottoricoprimento finito. Uno spazio bicompatto è compatto per punti di accumulazione per il @thm:tcpt-variants. Viceversa, supponi che $X$ sia uno spazio di Hausdorff con una base numerabile $\mathcal{B}$ che è compatto per punti di accumulazione, e sia $\mathcal{U}$ una ricoprimento aperto. Per ogni $B \in \mathcal{B}$ che è contenuto in qualche insieme di $\mathcal{U}$, scegline uno. Gli insiemi scelti formano un sottoricoprimento numerabile, poiché ogni punto $x \in U \in \mathcal{U}$ ha un insieme della base $B$ con $x \in B \subseteq U$. Per la parte 3 del @thm:tcpt-variants, $X$ è numerabilmente compatto, quindi da questo ricoprimento numerabile se ne estrae uno finito.
:::

::: solution exr:tcpt-alexandroff
Lo spazio $X$ è un sottospazio dello spazio metrico $X^*$, quindi è metrizzabile. Ogni $x \in X$ ha $d(x, \infty) > 0$, quindi appartiene a qualche $K_n$. L'insieme $K_n$ è chiuso in $X^*$, poiché $d(\cdot, \infty)$ è continua, quindi è compatto. Uno spazio discreto non numerabile è localmente compatto e metrizzabile. La sua compattificazione a un punto è compatta e ha un numero non numerabile di punti isolati, quindi non è separabile; ma uno spazio metrico compatto è separabile (@prop:cpt-separable). Quindi non è metrizzabile.
:::
