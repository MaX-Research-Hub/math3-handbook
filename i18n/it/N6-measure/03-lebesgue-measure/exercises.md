---
title: Esercizi
source: content/N6-measure/03-lebesgue-measure/exercises.md
source_hash: "5048f452"
translator: agent
reviewed_by: ""
---

::: exercise exr:omeas-rationals-cover {level=1}
Sia $q_1, q_2, \dots$ un elenco dei razionali in $[0, 1]$.

1. Ricopri i primi dieci con intervalli di lunghezza totale al massimo $0.01$ e spiega come continuare in modo che la lunghezza totale di tutti gli intervalli resti al massimo $0.01$.
2. Dimostra che gli irrazionali in $[0, 1]$ hanno misura esterna $1$.
:::

::: exercise exr:omeas-floor {level=1}
Sia $F(x) = \lfloor x \rfloor$. Calcola $\mu_F((0, \frac52])$, $\mu_F([0, 1))$ e $\mu_F(\{3\})$. Dimostra che $\mu_F(B)$ è il numero di interi in $B$ per ogni insieme di Borel $B$.
:::

::: exercise exr:omeas-simple-outer {level=2}
Sia $X = \{1, 2, 3\}$. Per ciascuna delle seguenti funzioni d'insieme, verifica che sia una misura esterna e trova tutti gli insiemi misurabili secondo Carathéodory.

1. $\mu^*(\emptyset) = 0$ e $\mu^*(E) = 1$ per $E \ne \emptyset$.
2. $\mu^*(\emptyset) = 0$, $\mu^*(E) = 1$ se $E$ ha uno o due punti, e $\mu^*(X) = 2$.
3. $\mu^*(E) = 1$ se $1 \in E$ e $\mu^*(E) = 0$ altrimenti.
:::

::: exercise exr:omeas-stieltjes-points {level=2}
Sia $F$ crescente e continua a destra, e poni $F(a-)$ per il limite di $F(x)$ al crescere di $x$ verso $a$.

1. Dimostra che $\mu_F(\{a\}) = F(a) - F(a-)$, $\mu_F((a, b)) = F(b-) - F(a)$ e $\mu_F([a, b]) = F(b) - F(a-)$.
2. Dimostra che $\mu_F$ non ha atomi esattamente quando $F$ è continua.
3. Dimostra che $\mu_F$ ha un insieme di atomi al più numerabile.
:::

::: exercise exr:omeas-left-continuous {level=2}
Sia $F(x) = 0$ per $x \le 0$ e $F(x) = 1$ per $x > 0$. Questa $F$ è crescente ma non continua a destra. Definisci $\mu_0((a, b]) = F(b) - F(a)$ sugli intervalli, come nella @def:omeas-stieltjes.

1. Scrivi $(0, 1]$ come unione disgiunta di intervalli $(a_j, b_j]$ con $\sum_j \mu_0((a_j, b_j]) \ne \mu_0((0, 1])$. Quindi $\mu_0$ non è una premisura.
2. Sia $\tilde F$ la funzione continua a destra uguale a $F$ ovunque tranne che in $0$. Quale misura è $\mu_{\tilde F}$?
:::

::: exercise exr:omeas-finite-union {level=2}
Sia $E \subseteq \mathbb{R}$ misurabile secondo Lebesgue con $m(E) < \infty$, e sia $\varepsilon > 0$. Dimostra che esiste un'unione finita $J$ di intervalli aperti con $m(E \triangle J) < \varepsilon$. Usa il @thm:omeas-regularity e il fatto che un sottoinsieme aperto di $\mathbb{R}$ è un'unione disgiunta numerabile di intervalli aperti.
:::

::: exercise exr:omeas-quantile-examples {level=2}
Trova la funzione quantile $G$ della @prop:omeas-quantile e verifica l'@eq:omeas-quantile per un insieme $B$ in ciascun caso.

1. $F$ è la funzione di ripartizione di un dado equilibrato, con salti di $\frac16$ in $1, 2, \dots, 6$.
2. $F$ è la funzione di Cantor su $[0, 1]$, con $F = 0$ per $x < 0$ e $F = 1$ per $x > 1$. Calcola $G(\frac12)$ e $G(\frac14)$, e dimostra che $G(u)$ appartiene all'insieme di Cantor per ogni $u \in (0, 1)$.
:::

::: exercise exr:omeas-dyadic-counts {level=2 compute=true}
Sia $A_k(K)$ l'area diadica esterna di un insieme $K \subseteq \mathbb{R}^2$, come nell'@alg:omeas-dyadic.

1. Dimostra che $A_k(K) \to m(K)$ per ogni insieme compatto $K$. Confronta con la @prop:omeas-jordan, che richiede anche i conteggi interni.
2. Esegui `DyadicCounts` da `examples/N6/outer` per il disco unitario. Per quali $k$ la differenza tra le aree esterna e interna scende per la prima volta sotto $0.01$?
3. Eseguilo per la striscia di Cantor «grassa» $S \times [0, 1]$ della @sec:omeas-rn per $k \le 10$. Come cambia l'errore $A_k - \frac12$ al crescere di $k$ di $2$? Confronta con il disco.
:::

::: exercise exr:omeas-lean {level=2 lean=true}
In Lean con Mathlib, `volume` è la misura di Lebesgue su `ℝ`. Dimostra:

1. `volume (Set.Icc (1 : ℝ) 3) = 2`;
2. `volume ({a} : Set ℝ) = 0` per ogni `a : ℝ`;
3. `volume (Set.Ioc (0 : ℝ) 1 ∪ Set.Ioc 2 4) = 3`.

Usa `Real.volume_Icc`, `Real.volume_Ioc`, `MeasureTheory.measure_singleton` e `MeasureTheory.measure_union`.
:::

::: exercise exr:omeas-lebesgue-original {level=3}
Sia $A \subseteq [a, b]$. Dimostra che $A$ è misurabile secondo Lebesgue esattamente quando vale l'@eq:omeas-lebesgue-original. Per l'implicazione difficile, prendi gli insiemi di Borel $G \supseteq A$ e $H \supseteq [a, b] \setminus A$ dentro $[a, b]$ con $m(G) = m^*(A)$ e $m(H) = m^*([a, b] \setminus A)$, e considera $G \cap H$.
:::

::: exercise exr:omeas-completion {level=3}
Sia $\mu_0$ una premisura σ-finita su un'algebra $\mathcal{A}$ di sottoinsiemi di $X$, sia $\mu^*$ la sua misura esterna data dall'@eq:omeas-induced-outer, e sia $\mu$ la misura su $\mathcal{M}_{\mu^*}$ data dal @thm:omeas-extension.

1. Sia $E \in \mathcal{M}_{\mu^*}$ con $\mu(E) < \infty$. Dimostra che esiste $B \in \sigma(\mathcal{A})$ con $E \subseteq B$ e $\mu(B \setminus E) = 0$.
2. Dimostra che ogni $E \in \mathcal{M}_{\mu^*}$ ha la forma $B \setminus N$, dove $B \in \sigma(\mathcal{A})$ e $N$ è un sottoinsieme di un insieme $Z \in \sigma(\mathcal{A})$ con $\mu(Z) = 0$.
3. Che cosa dice questo per $\mathcal{L}$ e gli insiemi di Borel?
:::

::: exercise exr:omeas-non-borel {level=3}
Sia $c$ la funzione di Cantor e $\varphi(x) = x + c(x)$ per $x \in [0, 1]$.

1. Dimostra che $\varphi$ è un'applicazione continua e strettamente crescente di $[0, 1]$ su $[0, 2]$, e che $m(\varphi(C)) = 1$ per l'insieme di Cantor $C$.
2. Dimostra che ogni insieme $P$ con $m^*(P) > 0$ contiene un sottoinsieme non misurabile secondo Lebesgue. Usa un insieme di Vitali $V$ e gli insiemi $P \cap (V + q)$.
3. Sia $W \subseteq \varphi(C)$ non misurabile e $A = \varphi^{-1}(W)$. Dimostra che $A$ è misurabile secondo Lebesgue ma non è un insieme di Borel.
:::

::: exercise exr:omeas-steinhaus {level=3}
Sia $E \subseteq \mathbb{R}$ misurabile secondo Lebesgue con $m(E) > 0$. Dimostra che l'insieme $E - E = \{ x - y : x, y \in E \}$ contiene un intervallo $(-\delta, \delta)$. Parti da un compatto $K \subseteq E$ e da un aperto $U \supseteq K$ con $0 < m(K)$ e $m(U) < 2 m(K)$.
:::

::: exercise exr:omeas-metric-outer {level=4}
Una misura esterna $\mu^*$ su $\mathbb{R}^n$ è una *misura esterna metrica* se $\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$ ogni volta che la distanza tra $A$ e $B$ è positiva. Dimostra che ogni insieme chiuso, e quindi ogni insieme di Borel, è misurabile secondo Carathéodory rispetto a una misura esterna metrica. Per un insieme chiuso $F$ e un insieme di prova $E$, usa gli insiemi $R_j = \{ x \in E \setminus F : \frac{1}{j+1} \le d(x, F) < \frac1j \}$.
:::

::: exercise exr:omeas-caratheodory-linear {level=4}
Per $E \subseteq \mathbb{R}^2$ e $\delta > 0$, poni $\Lambda_\delta(E)$ l'estremo inferiore di $\sum_j \operatorname{diam} U_j$ su tutti i ricoprimenti numerabili di $E$ con insiemi $U_j$ di diametro minore di $\delta$, e poni $\Lambda(E) = \lim_{\delta \to 0} \Lambda_\delta(E)$. Questa è la misura lineare di Carathéodory [@caratheodory1914].

1. Dimostra che $\Lambda$ è una misura esterna metrica, per cui i suoi insiemi misurabili contengono gli insiemi di Borel per l'@exr:omeas-metric-outer.
2. Dimostra che il segmento $[0, 1] \times \{0\}$ ha $\Lambda$ uguale a $1$.
3. Dimostra che il quadrato unitario ha $\Lambda$ uguale a $\infty$.
:::
