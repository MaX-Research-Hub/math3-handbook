---
title: Spazi completi
source: content/N3-real-analysis/03-complete-spaces/02-cmpl-complete.md
source_hash: "cb6f34f9"
translator: agent
reviewed_by: ""
---

::: definition def:cmpl-complete (Spazio metrico completo)
Uno spazio metrico $X$ è uno **spazio metrico completo**, o è **completo**, quando ogni successione di Cauchy in $X$ converge a un punto di $X$.
:::

::: lean def:cmpl-complete
:::

Le parole «di $X$» hanno importanza. La successione delle approssimazioni decimali di $\sqrt 2$ converge in $\mathbb{R}$, ma non ha limite in $\mathbb{Q}$, quindi $\mathbb{Q}$ non è completo. Per la @prop:cmpl-cauchy-bounded, uno spazio è completo esattamente quando le sue successioni di Cauchy coincidono con le successioni convergenti.

La retta reale è completa. Questo è il criterio di Cauchy di N1 (@thm:cauchy-criterion), e N1 lo deriva dall'assioma di completezza (@def:reals-complete-field) tramite il teorema di Bolzano-Weierstrass. Vale anche il viceversa: un campo ordinato con la proprietà archimedea in cui ogni successione di Cauchy converge soddisfa l'assioma di completezza (@exr:cmpl-nested-intervals). Quindi per i numeri reali, la completezza nel senso degli spazi metrici coincide con la completezza di N1. Uno spazio discreto è completo, per il punto 2 dell'@ex:cmpl-cauchy-examples.

::: proposition prop:cmpl-rm-complete (Lo spazio $\mathbb{R}^m$ è completo)
Lo spazio $\mathbb{R}^m$ è completo rispetto a ciascuna delle metriche $d_1$, $d_2$ e $d_\infty$.
:::

::: proof
Le tre metriche hanno le stesse successioni di Cauchy e le stesse successioni convergenti, quindi basta considerare $d_\infty$. Sia $(x_n)$ una successione di Cauchy per $d_\infty$, con coordinate $x_n = (x_{n,1}, \dots, x_{n,m})$. Per ogni $k$ si ha $|x_{n,k} - x_{l,k}| \le d_\infty(x_n, x_l)$, dunque le $k$-esime coordinate formano una successione di Cauchy di numeri reali. Per il criterio di Cauchy questa successione ha un limite $y_k$. Sia $y = (y_1, \dots, y_m)$. Per $\varepsilon > 0$ dato, per ogni $k$ esiste un $N_k$ tale che $|x_{n,k} - y_k| < \varepsilon$ per $n \ge N_k$. Per $n \ge \max(N_1, \dots, N_m)$ si ottiene $d_\infty(x_n, y) < \varepsilon$. Quindi $x_n \to y$.
:::

::: lean prop:cmpl-rm-complete
:::

Il massimo su un numero finito di coordinate è il passaggio che non funziona per le successioni, e la @sec:cmpl-function-spaces tratta gli spazi di successioni e di funzioni con un ragionamento diverso.

## Sottospazi chiusi

Molti spazi completi sono sottoinsiemi di uno spazio completo più grande. Il teorema seguente indica quali sottoinsiemi ereditano la proprietà.

::: theorem thm:cmpl-closed-subspace (Sottospazi completi)
Sia $Y$ un sottoinsieme di uno spazio metrico $X$, munito della metrica indotta.

1. Se $Y$ è completo, allora $Y$ è un insieme chiuso di $X$.
2. Se $X$ è completo e $Y$ è un insieme chiuso di $X$, allora $Y$ è completo.

Quindi un sottoinsieme di uno spazio completo è completo esattamente quando è chiuso.
:::

::: proof
Per il punto 1, sia $y_n \in Y$ e $y_n \to x$ in $X$. Per la @prop:cmpl-cauchy-bounded la successione $(y_n)$ è una successione di Cauchy. Le distanze in $Y$ sono le distanze in $X$, quindi è una successione di Cauchy di $Y$ e ha un limite $y \in Y$. Allora converge a $y$ anche in $X$, e i limiti in $X$ sono unici, quindi $x = y \in Y$. Per il @thm:mtop-closed-sequential, $Y$ è chiuso.

Per il punto 2, sia $(y_n)$ una successione di Cauchy di $Y$. È una successione di Cauchy anche in $X$, quindi ha un limite $x$ in $X$. Poiché $Y$ è chiuso, il @thm:mtop-closed-sequential dà $x \in Y$. Quindi $(y_n)$ converge in $Y$.
:::

::: lean thm:cmpl-closed-subspace
:::

Il punto 1 vale in ogni spazio metrico $X$, completo oppure no. Afferma che uno spazio completo è chiuso in ogni spazio che lo contiene con le stesse distanze. Il punto 2 fornisce in una volta molti spazi completi.

::: example ex:cmpl-complete-examples (Sottospazi completi e non completi)
1. Gli insiemi $[a, b]$, $[0, \infty)$, $\mathbb{Z}$ e $\{0\} \cup \{ 1/n : n \ge 1 \}$ sono insiemi chiusi di $\mathbb{R}$, quindi sono completi.
2. Gli insiemi $(0, 1]$ e $\{ 1/n : n \ge 1 \}$ non sono chiusi in $\mathbb{R}$, quindi non sono completi. La successione $1/n$ è una successione di Cauchy in ciascuno dei due, senza limite al loro interno.
3. L'insieme $\mathbb{Q}$ non è chiuso in $\mathbb{R}$, e l'insieme $\mathbb{R} \setminus \mathbb{Q}$ dei numeri irrazionali non lo è nemmeno. Nessuno dei due è completo con la distanza usuale.
4. La palla unitaria chiusa $\{ x : x_1^2 + \dots + x_m^2 \le 1 \}$ e la sfera $\{ x : x_1^2 + \dots + x_m^2 = 1 \}$ sono insiemi chiusi di $\mathbb{R}^m$, quindi sono completi.
:::

## La completezza non è una proprietà degli insiemi aperti

Due metriche con gli stessi insiemi aperti possono non concordare sulla completezza. Su $\mathbb{R}$, la metrica $d(x, y) = |\arctan x - \arctan y|$ è equivalente alla metrica usuale. La metrica usuale rende $\mathbb{R}$ completo, mentre rispetto a $d$ la successione $x_n = n$ è una successione di Cauchy senza limite (punto 4 dell'@ex:cmpl-cauchy-examples). Nel verso opposto, $(0, 1)$ non è completo con la metrica usuale, e l'@exr:cmpl-open-interval fornisce una metrica equivalente su $(0, 1)$ per cui esso è completo.

Quindi la completezza è una proprietà della metrica, e gli insiemi aperti non la determinano. G1 chiama topologica una proprietà che dipende solo dagli insiemi aperti, e la completezza non lo è. Metriche confrontabili hanno però le stesse successioni di Cauchy e le stesse successioni convergenti. Quindi se $d$ e $d'$ soddisfano l'@eq:ms-comparable, allora $X$ è completo rispetto a $d$ esattamente quando è completo rispetto a $d'$.

::: check chk:cmpl-complete
1. Quali di questi sottoinsiemi di $\mathbb{R}$ sono completi: $[1, \infty)$, $\mathbb{N}$, $\{ 1 + 1/n : n \ge 1 \}$, $\mathbb{Q} \cap [0, 1]$?
2. L'insieme $\{ (x, y) : xy = 1 \}$ è completo rispetto alla metrica $d_2$ del piano? Il disco aperto?
3. Sia $Y$ un sottoinsieme finito di uno spazio metrico. Dimostra in due modi che $Y$ è completo.
:::
