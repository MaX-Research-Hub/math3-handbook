---
title: Lo spazio H(U)
source: content/N5-complex-analysis/10-riemann-mapping/01-rmt-space.md
source_hash: "e8f891a9"
translator: agent
reviewed_by: ""
---

Il teorema di Montel parla di insiemi compatti di funzioni olomorfe, quindi ci serve anzitutto di una metrica sulle funzioni di un insieme aperto. Il Capitolo 4 ha usato la convergenza localmente uniforme: la convergenza uniforme su ogni compatto (@def:cif-locally-uniform). Questa sezione trova una metrica le cui successioni convergenti sono esattamente quelle che convergono localmente uniformemente. In tutto il capitolo $U \subseteq \mathbb{C}$ è aperto, $C(U)$ è l'insieme delle funzioni continue $U \to \mathbb{C}$ e $H(U) \subseteq C(U)$ è l'insieme delle funzioni olomorfe su $U$. Per un compatto $K$ e una funzione $f$ su $K$ scriviamo $\lVert f \rVert_K = \max_{z \in K} |f(z)|$.

## Le esaustioni

::: definition def:rmt-exhaustion (Esaustione con compatti)
Un'*esaustione* dell'aperto $U$ è una successione di compatti $K_1, K_2, \dots$ con unione $U$ tale che ogni $K_n$ sta nell'interno di $K_{n+1}$.
:::

::: lean def:rmt-exhaustion
:::

Ogni insieme aperto $U \ne \mathbb{C}$ ammette un'esaustione. Poni
$$ K_n = \{ z \in \mathbb{C} : |z| \le n , \ \operatorname{dist}(z, \mathbb{C} \setminus U) \ge 1/n \} . $$ {#eq:rmt-exhaustion}
La distanza dal chiuso $\mathbb{C} \setminus U$ è una funzione continua di $z$, quindi $K_n$ è chiuso. È limitato, dunque è compatto (@thm:cpt-heine-borel), e sta in $U$. L'insieme $\{ |z| < n + 1 , \ \operatorname{dist}(z, \mathbb{C} \setminus U) > 1/(n + 1) \}$ è aperto, contiene $K_n$ e sta in $K_{n+1}$. Ogni $z \in U$ ha distanza positiva da $\mathbb{C} \setminus U$, quindi $z \in K_n$ per $n$ sufficientemente grande. Per $U = \mathbb{C}$ prendi $K_n = \bar D(0, n)$. La @fig:rmt-exhaustion mostra gli insiemi per il piano tagliato.

::: figure fig:rmt-exhaustion {fig=n5-rmt-exhaustion width=0.5}
Gli insiemi $K_2$, $K_3$ e $K_5$ dell'@eq:rmt-exhaustion per il piano tagliato $U = \mathbb{C} \setminus (-\infty, 0]$. Ciascuno è un disco chiuso privato di un canale lungo il semiasse e di un piccolo disco attorno a $0$.
:::

Un'esaustione cattura ogni compatto. Se $K \subseteq U$ è compatto, allora gli interni degli insiemi $K_n$ formano un ricoprimento aperto di $K$, che ammette un sottoricoprimento finito. Gli interni crescono, quindi $K$ sta nell'interno di un $K_n$.

## La metrica

::: proposition prop:rmt-metric (La metrica della convergenza localmente uniforme) {lean="none: needs the comparison of the metric of an exhaustion with locally uniform convergence; the proof is long"}
Sia $(K_n)$ un'esaustione di $U$. Per $f, g \in C(U)$ poni
$$ \rho(f, g) = \sum_{n = 1}^{\infty} 2^{-n} \min \big( 1, \lVert f - g \rVert_{K_n} \big) . $$ {#eq:rmt-metric}
Allora $\rho$ è una metrica su $C(U)$, e $\rho(f_k, f) \to 0$ esattamente per $f_k \to f$ localmente uniformemente su $U$.
:::

::: proof
La serie converge, poiché i suoi termini sono al più $2^{-n}$. Se $\rho(f, g) = 0$, allora $f = g$ su ogni $K_n$, quindi su $U$. La simmetria è chiara. Per la disuguaglianza triangolare, osserva che $\min(1, s + t) \le \min(1, s) + \min(1, t)$ per $s, t \ge 0$ e applicala a ogni termine.

Supponi che $f_k \to f$ localmente uniformemente. Sia $\varepsilon > 0$ e scegli $N$ con $2^{-N} < \varepsilon/2$. I termini con $n > N$ hanno somma minore di $\varepsilon/2$. Ciascuno dei primi $N$ termini tende a $0$, poiché $K_n$ è compatto. Quindi $\rho(f_k, f) < \varepsilon$ per $k$ sufficientemente grande.

Viceversa, supponi $\rho(f_k, f) \to 0$ e sia $K \subseteq U$ compatto. Allora $K \subseteq K_n$ per qualche $n$, e $2^{-n} \min(1, \lVert f_k - f \rVert_{K_n}) \le \rho(f_k, f)$. Quindi $\lVert f_k - f \rVert_K \le \lVert f_k - f \rVert_{K_n} \to 0$.
:::

La metrica dipende dall'esaustione, ma le sue successioni convergenti no, per la @prop:rmt-metric. Quindi tutte queste metriche hanno gli stessi insiemi chiusi e gli stessi compatti. D'ora in poi $C(U)$ e $H(U)$ sono muniti di una metrica di questo tipo.

::: theorem thm:rmt-complete (Completezza)
Lo spazio metrico $C(U)$ è completo e $H(U)$ è un sottoinsieme chiuso. Quindi anche $H(U)$ è completo.
:::

::: proof
Sia $(f_k)$ una successione di Cauchy per $\rho$. Per ogni $n$ e ogni $\varepsilon \in (0, 1)$ esiste $N$ tale che $\rho(f_k, f_l) < 2^{-n} \varepsilon$ per $k, l \ge N$, e allora $\lVert f_k - f_l \rVert_{K_n} < \varepsilon$. Quindi le restrizioni a $K_n$ formano una successione di Cauchy per la norma sup. Per ogni $z \in U$ i numeri $f_k(z)$ formano una successione di Cauchy, con limite $f(z)$. Facendo tendere $l$ a $\infty$ in $\lVert f_k - f_l \rVert_{K_n} < \varepsilon$ si ottiene $\lVert f_k - f \rVert_{K_n} \le \varepsilon$ per $k \ge N$. Quindi $f_k \to f$ uniformemente su ogni $K_n$. Ogni punto di $U$ sta nell'interno di qualche $K_n$, dove $f$ è limite uniforme di funzioni continue, quindi $f$ è continua. Ogni compatto sta in qualche $K_n$, quindi $f_k \to f$ localmente uniformemente e $\rho(f_k, f) \to 0$ per la @prop:rmt-metric. Dunque $C(U)$ è completo (@def:cmpl-complete).

Se $f_k \in H(U)$ e $f_k \to f$ in $C(U)$, allora $f$ è olomorfa per il teorema di Weierstrass (@thm:cif-weierstrass). Quindi $H(U)$ è chiuso, e un sottoinsieme chiuso di uno spazio completo è completo.
:::

::: lean thm:rmt-complete
:::

Per lo stesso teorema di Weierstrass, l'applicazione $f \mapsto f'$ è continua da $H(U)$ a $H(U)$: se $f_k \to f$ localmente uniformemente, allora $f_k' \to f'$ localmente uniformemente. In particolare $f \mapsto f'(a)$ è una funzione continua su $H(U)$ per ogni $a \in U$. Nella dimostrazione del teorema di rappresentazione conforme renderemo massimo $|f'(a)|$ su un insieme di funzioni, e questa continuità è la prima metà di ciò che serve. La seconda metà è la compattezza, oggetto della sezione successiva.

::: check chk:rmt-space
Sia $U = \mathbb{D}$ e $K_n = \bar D(0, 1 - 1/(n + 1))$. Calcola $\rho(z^m, 0)$ con un errore minore di $2^{-10}$ per $m = 1$ e stabilisci se $\rho(z^m, 0) \to 0$ per $m \to \infty$.
:::
