---
title: "Collegamento: Problemi di Sturm-Liouville"
source: content/N7-functional-analysis/10-compact-spectral-theorem/08-cst-link-n4.md
source_hash: "e6ff7b81"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 di N4 ha studiato i problemi regolari di Sturm-Liouville (@def:strm-regular)
$$ L y = -(p y')' + q y = \lambda w y \quad \text{su } [a, b] , $$
con le condizioni separate @eq:strm-conditions, e ha dimostrato che le autofunzioni sono complete (@thm:strm-expansion). N4 aveva promesso una dimostrazione tramite il teorema spettrale. Questa sezione la dà e dimostra la formula min-max @eq:strm-minmax. In questa sezione tutte le funzioni sono reali. I capitoli successivi non dipendono da questa sezione.

## L'operatore di Green {#sec:cst-green-operator link=N4}

Come in N4, supponi che $\lambda_1 > 0$: lo ottieni sommando a $q$ una funzione $c w$. Allora $0$ non è un autovalore, e il problema $L y = w f$ con le condizioni ha la funzione di Green $G(t, s) = G(s, t)$, continua su $[a, b]^2$. N4 indicava con $K$ l'operatore di Green @eq:strm-green-operator. Qui scriviamo $T_G f(t) = \int_a^b G(t, s) f(s) w(s) \, ds$, poiché $K$ è l'operatore della corda.

Sia $L^2_w$ lo spazio $L^2[a, b]$ con il prodotto scalare $\langle f, g \rangle_w = \int_a^b f g w$. Poiché $w > 0$ è continua, $L^2_w$ è uno spazio di Hilbert. L'applicazione $f \mapsto \sqrt{w} f$ è unitaria da $L^2_w$ su $L^2[a, b]$, e trasforma $T_G$ nell'operatore integrale con nucleo continuo $\sqrt{w(t)} G(t, s) \sqrt{w(s)}$. Quindi $T_G$ è compatto su $L^2_w$ (@prop:cst-hs-compact), ed è autoaggiunto poiché $G$ è simmetrica (@prop:strm-green-compact). Per la stessa proposizione, $T_G \varphi = \mu \varphi$ con $\mu \ne 0$ vale esattamente quando $\varphi$ è un'autofunzione relativa a $\lambda = 1/\mu$. Le autofunzioni in $L^2_w$ sono continue, poiché $T_G f$ è continua per ogni $f$.

Il nucleo di $T_G$ è $\{0\}$. Sia $T_G f = 0$, e sia $y$ di classe $C^2$ con le condizioni @eq:strm-conditions. Allora $g = L y / w$ è continua e $y = T_G g$, quindi $\langle y, f \rangle_w = \langle g, T_G f \rangle_w = 0$. Tra queste $y$ ci sono le funzioni di classe $C^2$ che si annullano vicino ad $a$ e $b$, che sono dense in $L^2_w$. Quindi $f = 0$.

::: proposition prop:cst-sturm-liouville (Problemi di Sturm-Liouville e il teorema spettrale) {lean="none: Mathlib has no regular Sturm-Liouville problems and no Green function for them"}
Considera un problema regolare di Sturm-Liouville con $\lambda_1 > 0$, con autovalori $\lambda_1 < \lambda_2 < \cdots$ e autofunzioni $\varphi_k$ con $\lVert \varphi_k \rVert_w = 1$. Allora:

1. le $\varphi_k$ formano un sistema ortonormale completo di $L^2_w$, e $\lambda_k \to \infty$;
2. se $y$ è di classe $C^2$ e soddisfa l'@eq:strm-conditions, allora $\sum_k \langle \varphi_k, y \rangle_w \varphi_k$ converge a $y$ assolutamente e uniformemente su $[a, b]$.
:::

::: proof
Per la parte 1 applica il @cor:cst-eigenbasis a $T_G$ su $L^2_w$, con $\ker T_G = \{0\}$. I suoi autovalori sono i $\mu_k = 1/\lambda_k$, tutti semplici come ha dimostrato N4, e $\mu_k \to 0$. Per la parte 2 sia $g = L y / w$, così che $y = T_G g$ e $\langle \varphi_k, y \rangle_w = \mu_k \langle \varphi_k, g \rangle_w$. Con $g_t = G(t, \cdot)$, $\langle \varphi_k, g_t \rangle_w = (T_G \varphi_k)(t) = \mu_k \varphi_k(t)$. Quindi la dimostrazione della parte 1 del @thm:cst-hilbert-schmidt-solution vale parola per parola anche in $L^2_w$, e dà la convergenza assoluta e uniforme di $\sum_k \mu_k \langle \varphi_k, g \rangle_w \varphi_k$ a $T_G g = y$.
:::

Questo è il @thm:strm-expansion, ora per ogni $f \in L^2_w$ nella parte 1. Il problema $L y - \lambda w y = w f$ è $y - \lambda T_G y = T_G f$, e per il @thm:cst-spectral in $L^2_w$ ha soluzione se $\lambda$ non è un autovalore. Se $\lambda = \lambda_k$, ha soluzione esattamente quando $\langle \varphi_k, T_G f \rangle_w = \mu_k \langle \varphi_k, f \rangle_w$ è $0$, cioè quando $f$ è ortogonale a $\varphi_k$ in $L^2_w$. Questa è la @prop:bvp-solvability, il caso del @thm:bvp-alternative, letta come la @prop:fred-solvability.

## Un esempio

Per $-y'' + y = \lambda y$ su $[0, 1]$ con $y(0) = y(1) = 0$, la funzione di Green è
$$ G(t, s) = \frac{\sinh(\min(t, s)) \, \sinh(1 - \max(t, s))}{\sinh 1} $$
per l'@exr:bvp-green-helmholtz. Le autofunzioni sono di nuovo $\sqrt2 \sin(n \pi t)$, con $\lambda_n = 1 + n^2 \pi^2$, quindi $T_G$ ha gli autovalori $1/(1 + n^2 \pi^2)$. La @fig:cst-green mostra $G(\cdot, s)$ per tre valori di $s$.

::: figure fig:cst-green {fig=n7-cst-green width=0.6}
La funzione di Green $G(t, s)$ di $-y'' + y$ su $[0, 1]$ con $y(0) = y(1) = 0$, come funzione di $t$ per $s = 0.25, 0.5, 0.75$ (tratto pieno), e il nucleo $\min(t, s) - t s$ di $K$ per $s = 0.5$ (tratteggiato). Ogni curva ha un punto angoloso in $t = s$.
:::

## La formula min-max

Ora siano le condizioni $y(a) = y(b) = 0$, e sia $\mathcal{D}$ lo spazio delle funzioni continue, a tratti di classe $C^1$, su $[a, b]$ che si annullano in $a$ e $b$. Il quoziente di Rayleigh (@thm:strm-rayleigh) è $R[y] = D(y, y) / \langle y, y \rangle_w$, dove
$$ D(y, z) = \int_a^b (p y' z' + q y z) . $$
Per $y \in \mathcal{D}$, un'integrazione per parti dà $D(\varphi_k, y) = \lambda_k \langle \varphi_k, y \rangle_w$. Quindi le funzioni $\varphi_k / \sqrt{\lambda_k}$ sono ortonormali rispetto a $D$, e la disuguaglianza di Bessel per $D$ dà
$$ \sum_k \lambda_k \, \langle \varphi_k, y \rangle_w^2 \le D(y, y) , \qquad y \in \mathcal{D} . $$ {#eq:cst-energy-bessel}
Qui $D$ è un prodotto scalare su $\mathcal{D}$, poiché $D(y, y) \ge \lambda_1 \lVert y \rVert_w^2 > 0$ per $y \ne 0$ per il @thm:strm-rayleigh. Passare da $q$ a $q + c w$ aumenta $R$ e ogni $\lambda_k$ di $c$, quindi l'@eq:strm-minmax non ne dipende.

::: proposition prop:cst-strm-minmax (La formula min-max di N4) {lean="none: Mathlib has no regular Sturm-Liouville problems, so their eigenvalues are not in Lean"}
Le condizioni del problema siano $y(a) = y(b) = 0$. Allora vale l'@eq:strm-minmax: $\lambda_k$ è il minimo, al variare dei sottospazi $E \subseteq \mathcal{D}$ di dimensione $k$, del massimo di $R[y]$ su $E \setminus \{0\}$.
:::

::: proof
Sia $E \subseteq \mathcal{D}$ di dimensione $k$. Le $k - 1$ condizioni lineari $\langle \varphi_j, y \rangle_w = 0$, $j < k$, lasciano qualche $y \in E$ con $y \ne 0$. Per questa $y$, l'@eq:cst-energy-bessel e l'identità di Parseval in $L^2_w$ danno $D(y, y) \ge \lambda_k \sum_{j \ge k} \langle \varphi_j, y \rangle_w^2 = \lambda_k \lVert y \rVert_w^2$. Quindi il massimo su $E$ è almeno $\lambda_k$. Sullo spazio generato da $\varphi_1, \dots, \varphi_k$, $R[y] = \sum_{j \le k} \lambda_j c_j^2 / \sum_{j \le k} c_j^2 \le \lambda_k$ con $c_j = \langle \varphi_j, y \rangle_w$, e l'uguaglianza vale in $\varphi_k$.
:::

Così sono mantenute le promesse dei Capitoli 7 e 8 di N4.

::: check chk:cst-link-n4
1. Trova gli autovalori di $T_G$ per $-y'' = \lambda y$ su $[0, 2]$ con $y(0) = y(2) = 0$.
2. Prendi $E$ generato da $y = t (1 - t)$ nella @prop:cst-strm-minmax per $-y'' + y = \lambda y$ su $[0, 1]$. Quale maggiorazione di $\lambda_1$ ottieni, e come si confronta con $1 + \pi^2$?
:::
