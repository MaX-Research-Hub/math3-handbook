---
title: Applicazioni continue su spazi compatti
source: content/N3-real-analysis/05-continuous-maps/04-mcont-compact.md
source_hash: "6bb14622"
translator: agent
reviewed_by: ""
---

Su un intervallo chiuso e limitato, N1 ha dimostrato tre teoremi per le funzioni continue: il teorema di Weierstrass, il teorema di Heine-Cantor, e la continuità dell'inversa di una biiezione continua. Ogni dimostrazione estraeva una sottosuccessione convergente. Il Capitolo 4 ha mostrato che gli insiemi compatti sono esattamente gli insiemi in cui questo funziona, quindi tutti e tre i teoremi valgono sugli spazi metrici compatti. Questa sezione dimostra il primo e il terzo, e la @sec:mcont-uniform dimostra il secondo.

::: theorem thm:mcont-compact-image (Immagini continue di insiemi compatti)
Sia $f \colon X \to Y$ continua e sia $K \subseteq X$ compatto. Allora $f(K)$ è compatto.
:::

::: proof
Sia $\mathcal{V}$ un ricoprimento aperto di $f(K)$. Per ogni $V \in \mathcal{V}$, la controimmagine $f^{-1}(V)$ è aperta per il @thm:mcont-open-preimage, e queste controimmagini ricoprono $K$. Poiché $K$ è compatto, un numero finito di esse, $f^{-1}(V_1), \dots, f^{-1}(V_m)$, ricopre $K$. Allora $V_1, \dots, V_m$ ricoprono $f(K)$.
:::

::: lean thm:mcont-compact-image
:::

Una dimostrazione con le successioni è altrettanto breve. Una successione in $f(K)$ ha la forma $f(x_n)$ con $x_n \in K$. Una sottosuccessione $x_{n_k}$ converge a un punto $x \in K$, e allora $f(x_{n_k}) \to f(x)$ per la @prop:mcont-sequential.

Il teorema dà nuovi insiemi compatti. La circonferenza $S$ è l'immagine dell'intervallo compatto $[0, 2\pi]$ tramite l'applicazione $t \mapsto (\cos t, \sin t)$. Il grafico di una funzione continua $g \colon [a, b] \to \mathbb{R}$ è l'immagine di $[a, b]$ tramite $t \mapsto (t, g(t))$. Entrambi sono compatti, senza bisogno del teorema di Heine-Borel. Un'immagine continua di $[0, 1]$ può anche essere grande: l'@exr:mcont-hilbert-curve costruisce un'applicazione continua da $[0, 1]$ al quadrato $[0, 1]^2$.

## Valore massimo e valore minimo

::: theorem thm:mcont-extreme-value (Teorema di Weierstrass)
Sia $K$ uno spazio metrico compatto non vuoto e sia $f \colon K \to \mathbb{R}$ continua. Allora $f$ è limitata ed esistono punti $p, q \in K$ tali che
$$ f(p) \le f(x) \le f(q) \quad \text{per ogni } x \in K . $$
:::

::: proof
Per il @thm:mcont-compact-image, l'insieme $f(K)$ è un sottoinsieme compatto di $\mathbb{R}$. È limitato e chiuso per la @prop:cpt-closed-bounded, e non è vuoto. Il suo estremo superiore $M$ è un limite di punti di $f(K)$, quindi appartiene a $f(K)$ per il @thm:mtop-closed-sequential. Dunque $M = f(q)$ per qualche $q \in K$. L'estremo inferiore si tratta nello stesso modo.
:::

::: lean thm:mcont-extreme-value
:::

Per $K = [a, b]$ questo è il teorema di Weierstrass di N1 (@thm:extreme-value). La @fig:mcont-extreme-value lo mostra per una funzione lineare su un insieme compatto del piano. Il massimo si trova dove l'ultima curva di livello della funzione incontra l'insieme.

::: figure fig:mcont-extreme-value {fig=n3-mcont-extreme-value width=0.55}
Un insieme compatto $K$ del piano, limitato dalla curva $r = 1 + 0.25 \cos 3\theta$, e la funzione $f(x, y) = x + y$. Le linee tratteggiate sono le curve di livello $x + y = c$. Le due linee piene sono le ultime che incontrano $K$, e toccano $K$ nei punti in cui $f$ è massima e minima.
:::

Il teorema richiede la compattezza. Su $(0, 1]$ la funzione $1/x$ non è limitata, e su $(0, 1)$ la funzione $x$ è limitata ma non ha valore massimo. Il teorema ha molte applicazioni, ed eccone tre.

::: corollary cor:mcont-nearest-point (Punti più vicini e distanze)
1. Sia $K$ un insieme compatto non vuoto di $X$ e sia $p \in X$. Allora esiste un punto $k \in K$ tale che $d(p, k) = d(p, K)$.
2. Un insieme compatto non vuoto $K$ ha due punti $x$ e $y$ con $d(x, y) = \operatorname{diam} K$.
3. Sia $K$ compatto e $F$ chiuso in $X$, entrambi non vuoti, con $K \cap F = \emptyset$. Allora esiste un $r > 0$ tale che $d(x, y) \ge r$ per ogni $x \in K$ e $y \in F$.
:::

::: proof
1. La funzione $x \mapsto d(p, x)$ è continua su $K$ per l'@ex:mcont-distance, quindi ha un valore minimo.
2. Il prodotto $K \times K$ è compatto per la @prop:cpt-product-two, e la distanza $d \colon K \times K \to \mathbb{R}$ è continua per l'@exr:mcont-distance-continuous. Dunque ha un valore massimo.
3. La funzione $x \mapsto d(x, F)$ è continua su $K$, e qui è positiva: $d(x, F) = 0$ porrebbe $x$ nella chiusura di $F$, che è $F$. Il suo valore minimo $r$ su $K$ è positivo, e $d(x, y) \ge d(x, F) \ge r$.
:::

::: lean cor:mcont-nearest-point
:::

Il punto 3 non vale per due insiemi chiusi. In $\mathbb{R}^2$ l'asse $x$ e l'iperbole $xy = 1$ sono chiusi e disgiunti, e i punti $(n, 0)$ e $(n, 1/n)$ distano $1/n$.

## Applicazioni inverse

L'applicazione dell'@ex:mcont-circle-bijection è una biiezione continua la cui inversa non è continua. Il suo dominio $[0, 2\pi)$ non è compatto, ed è questo il problema.

::: theorem thm:mcont-compact-bijection (Biiezioni continue da spazi compatti)
Sia $K$ uno spazio metrico compatto e sia $f \colon K \to Y$ una biiezione continua su uno spazio metrico $Y$. Allora $f$ è un omeomorfismo.
:::

::: proof
Mostriamo che $g = f^{-1}$ è continua con la (3) del @thm:mcont-open-preimage. Sia $F$ chiuso in $K$. Allora $F$ è compatto per la @prop:cpt-closed-subset, quindi $f(F)$ è compatto per il @thm:mcont-compact-image, ed è chiuso in $Y$ per la @prop:cpt-closed-bounded. Ma $f(F)$ è la controimmagine $g^{-1}(F)$. Dunque la controimmagine di ogni insieme chiuso tramite $g$ è chiusa, e $g$ è continua.
:::

::: lean thm:mcont-compact-bijection
:::

La dimostrazione mostra di più: un'applicazione continua da uno spazio compatto manda insiemi chiusi in insiemi chiusi (@exr:mcont-closed-map). Per $K = [a, b]$ il teorema fornisce una seconda dimostrazione del @thm:continuous-inverse sugli intervalli chiusi. Mostra anche che la parametrizzazione $t \mapsto (\cos t, \sin t)$ della circonferenza diventa un omeomorfismo quando si incollano gli estremi di $[0, 2\pi]$. La verifica che segue lo precisa.

::: check chk:mcont-compact
1. Trova il valore massimo e il valore minimo di $f(x, y) = x + y$ sul disco unitario chiuso, e i punti in cui sono assunti.
2. Sia $f \colon [0, 1] \to \mathbb{R}$ continua con $f(x) > 0$ per ogni $x$. Dimostra che esiste un $c > 0$ tale che $f(x) \ge c$ per ogni $x$. Vale anche su $(0, 1]$?
3. Considera su $[0, 2\pi)$ la metrica $d(s, t) = \min(|s - t|, 2\pi - |s - t|)$, per cui i punti vicini a $2\pi$ sono vicini a $0$. Dimostra che questo spazio è compatto, e che $t \mapsto (\cos t, \sin t)$ è un omeomorfismo da questo spazio a $S$.
:::
