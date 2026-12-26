---
title: "Collegamento: le funzioni olomorfe come spazio di Fréchet"
source: content/N7-functional-analysis/12-schwartz-distributions/08-lcvx-link-n5.md
source_hash: "0f268aaf"
translator: agent
reviewed_by: ""
---

Questa sezione usa N5. Il Capitolo 10 di N5 ha dato una metrica alle funzioni olomorfe su un insieme aperto e ha dimostrato il teorema di Montel. Qui quello spazio diventa uno spazio di Fréchet senza norma. Nient'altro in questo libro dipende da questa sezione.

## Le seminorme della convergenza compatta {#sec:lcvx-holomorphic link=N5}

Sia $U \subseteq \mathbb{C}$ un insieme aperto non vuoto e sia $H(U)$ lo spazio delle funzioni olomorfe su $U$, come in N5. Sia $(K_n)$ un'esaustione di $U$ con compatti (@def:rmt-exhaustion): ogni $K_n$ è compatto e contenuto nell'interno di $K_{n+1}$, e l'unione è $U$. Allora ogni compatto di $U$ è contenuto in qualche $K_n$. Poni
$$ p_n(f) = \sup_{z \in K_n} |f(z)| \qquad (f \in H(U)) . $$
Ogni $p_n$ è una seminorma e la famiglia è separante. Per la @def:cif-locally-uniform, $p_n(f_k - f) \to 0$ per ogni $n$ esattamente quando $f_k \to f$ localmente uniformemente su $U$.

::: proposition prop:lcvx-holomorphic-frechet (Le funzioni olomorfe formano uno spazio di Fréchet) {lean="none: Mathlib has no theorem of Montel for holomorphic functions and no metric on their space"}
Sia $U \subseteq \mathbb{C}$ un insieme aperto non vuoto, con $H(U)$ e $p_n$ come prima.

1. $H(U)$ con le seminorme $p_n$ è uno spazio di Fréchet. La sua metrica @eq:lcvx-metric è la metrica @eq:rmt-metric di N5.
2. Sia $B \subseteq H(U)$ chiuso e limitato nel senso che ogni $p_n$ è limitata su $B$. Allora $B$ è compatto.
3. Nessuna norma su $H(U)$ induce la sua topologia.
:::

::: proof
Parte 1. Le due metriche hanno la stessa formula. Sia $p_n(f_k - f_j) \to 0$ per ogni $n$. Allora $(f_k)$ converge uniformemente su ogni $K_n$ a una funzione $f$, quindi localmente uniformemente su $U$. Per il teorema di Weierstrass (@thm:cif-weierstrass), $f$ è olomorfa, dunque $f \in H(U)$ e $f_k \to f$ in $H(U)$.

Parte 2. L'insieme $B$ è localmente limitato. Per il teorema di Montel (@thm:rmt-montel), ogni successione in $B$ ha una sottosuccessione che converge localmente uniformemente, e il suo limite appartiene a $B$ poiché $B$ è chiuso. Nello spazio metrico $H(U)$ questo significa che $B$ è compatto.

Parte 3. Supponi che una norma $\lVert \cdot \rVert$ induca la topologia. Ogni $p_n$ è continua rispetto a questa norma, quindi $p_n \le C_n \lVert \cdot \rVert$ per la @prop:lcvx-continuity. Allora la palla unitaria chiusa della norma è limitata e chiusa, ed è compatta per la parte 2. Per il @cor:nsp-compact-ball, $H(U)$ sarebbe di dimensione finita. Ma le funzioni $1, z, z^2, \ldots$ sono linearmente indipendenti in $H(U)$.
:::

Quindi $H(U)$ è uno spazio di Fréchet con la metrica @eq:rmt-metric, come annunciava il Capitolo 10 di N5.

## Spazi di Montel {#sec:lcvx-montel link=N5}

Uno spazio di Fréchet in cui ogni insieme chiuso e limitato è compatto si chiama spazio di Montel. La parte 2 dice che $H(U)$ lo è. Per il @cor:nsp-compact-ball, uno spazio normato di dimensione infinita non lo è mai, ed è questo il motivo della parte 3.

::: check chk:lcvx-link-n5
1. Per $U = \mathbb{C}$ e $K_n = \{ |z| \le n \}$, calcola $p_n(e^z)$ e $p_n(z^k)$.
2. L'insieme $\{ z^k : k \ge 1 \}$ è limitato in $H(\mathbb{C})$? È limitato in $H(D)$ per il disco unitario $D$?
3. La successione $f_k(z) = z^k$ converge in $H(D)$? Trova il limite.
:::
