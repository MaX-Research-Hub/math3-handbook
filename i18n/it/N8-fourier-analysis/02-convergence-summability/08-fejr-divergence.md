---
title: Divergenza
source: content/N8-fourier-analysis/02-convergence-summability/08-fejr-divergence.md
source_hash: "dccfe26e"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce a mano una funzione continua la cui serie diverge in $0$. Segue Fejér [@fejer1910]; il primo esempio è di du Bois-Reymond [@duboisreymond1876].

Aggiungiamo blocchi piccoli nella norma del sup ma con somme parziali grandi in $0$. Ogni blocco è costruito da
$$ Q_n(\theta) = \sum_{k=1}^{n} \frac{\sin k\theta}{k} , $$
la somma parziale del dente di sega di A2, *Algebra lineare avanzata*.

::: lemma lem:fejr-sine-sums (Le somme di seni sono limitate) {lean="none: a bound on a trigonometric sum by a careful estimate; Mathlib has no such bound"}
Per ogni $n \ge 1$ e ogni $\theta$ reale, $|Q_n(\theta)| \le 1 + \pi$.
:::

::: proof
$Q_n$ è dispari, ha periodo $2\pi$, e si annulla in $0$ e $\pi$, quindi sia $0 < \theta < \pi$. Sia $m$ il più piccolo intero con $m \ge \frac{1}{\theta}$; allora $m \ge 1$, e ogni $k < m$ soddisfa $k < \frac1\theta$.

La testa. Per $k < m$, $|\sin k\theta| \le k\theta$, quindi ogni termine ha valore assoluto al più $\theta$. Ci sono $m - 1 < \frac{1}{\theta}$ termini di questo tipo, quindi la loro somma è al più $1$.

La coda. Per $k \ge m$ sia $T_k = \sum_{j=m}^{k} \sin j\theta$. La formula di Werner dà $2 \sin \frac{\theta}{2} \sin j\theta = \cos (j - \frac12)\theta - \cos (j + \frac12)\theta$, quindi la somma si cancella a catena, e con $\sin \frac{\theta}{2} \ge \frac{\theta}{\pi}$,
$$ |T_k| = \Big| \frac{\cos (m - \frac12)\theta - \cos (k + \frac12)\theta}{2 \sin \frac{\theta}{2}} \Big| \le \frac{1}{\sin \frac{\theta}{2}} \le \frac{\pi}{\theta} . $$
La sommazione per parti, con $\sin k\theta = T_k - T_{k-1}$ e $T_{m-1} = 0$, dà per $n \ge m$
$$ \sum_{k=m}^{n} \frac{\sin k\theta}{k} = \sum_{k=m}^{n-1} T_k \Big( \frac1k - \frac{1}{k + 1} \Big) + \frac{T_n}{n} . $$
I pesi $\frac1k - \frac{1}{k+1}$ sono positivi e, sommati a $\frac1n$, danno $\frac1m$. Quindi la coda è al più $\frac{\pi}{\theta m} \le \pi$.
:::

## I blocchi

Per interi $m > n \ge 1$ sia
$$ B_{m,n}(\theta) = 2 \sin (m\theta) \, Q_n(\theta) = \sum_{k=1}^{n} \frac{\cos (m - k)\theta - \cos (m + k)\theta}{k} , $$ {#eq:fejr-block}
dove la seconda forma deriva da $2 \sin m\theta \sin k\theta = \cos (m - k)\theta - \cos (m + k)\theta$. Seguono tre fatti.

1. $|B_{m,n}| \le 2(1 + \pi)$ ovunque, per il @lem:fejr-sine-sums, e $B_{m,n}(0) = 0$.
2. Le frequenze di $B_{m,n}$ soddisfano $m - n \le |j| \le m + n$. Quindi $S_N B_{m,n} = 0$ per $N < m - n$, e $S_N B_{m,n} = B_{m,n}$ per $N \ge m + n$.
3. $S_m B_{m,n}$ conserva i termini $\cos (m - k)\theta$, di frequenza minore di $m$, ed elimina i termini $\cos (m + k)\theta$. Quindi
$$ S_m B_{m,n}(0) = \sum_{k=1}^{n} \frac1k \ge \log (n + 1) , $$
confrontando la somma con $\int_1^{n+1} \frac{dx}{x}$.

::: theorem thm:fejr-divergent (La funzione continua di Fejér con serie divergente) {lean="none: Fejér's construction of a continuous function with a divergent Fourier series is not in Mathlib"}
Sia $n_q = 2^{q^3}$ e $m_q = 2 n_q$ per $q \ge 1$, e
$$ f(\theta) = \sum_{q=1}^{\infty} \frac{1}{q^2} B_{m_q, n_q}(\theta) . $$
Allora $f$ è continua sulla circonferenza, $f(0) = 0$, e $S_{m_q} f(0) \ge q \log 2$ per ogni $q$. Quindi la serie di Fourier di $f$ diverge in $0$.
:::

::: proof
Per il fatto 1 il $q$-esimo termine ha valore assoluto al più $\frac{2(1 + \pi)}{q^2}$, e $\sum \frac{1}{q^2} < \infty$. Per il criterio di Weierstrass la serie converge uniformemente, quindi $f$ è continua, e $f(0) = 0$ poiché ogni blocco si annulla in $0$.

La convergenza uniforme permette di prendere i coefficienti termine per termine: $\hat f(j) = \sum_q \frac{1}{q^2} \hat B_q(j)$, dove $B_q = B_{m_q, n_q}$. Per il fatto 2 le frequenze di $B_q$ soddisfano $n_q \le |j| \le 3 n_q$. Queste strisce sono disgiunte, poiché $3 n_q < n_{q+1}$ equivale a $3 < 2^{3q^2 + 3q + 1}$, che è vero per $q \ge 1$. Quindi al più un blocco contribuisce a ogni $\hat f(j)$, e $S_N f = \sum_q \frac{1}{q^2} S_N B_q$, una somma con un numero finito di termini non nulli.

Fissa $q$ e prendi $N = m_q = 2 n_q$. Per $p < q$ la striscia di $B_p$ termina in $3 n_p < n_q \le N$, quindi $S_N B_p = B_p$, che si annulla in $0$. Per $p > q$ la striscia di $B_p$ inizia in $n_p > 3 n_q > N$, quindi $S_N B_p = 0$. Resta solo $p = q$, e per il fatto 3
$$ S_{m_q} f(0) = \frac{1}{q^2} \sum_{k=1}^{n_q} \frac1k \ge \frac{\log (n_q + 1)}{q^2} \ge \frac{q^3 \log 2}{q^2} = q \log 2 . $$
:::

La @fig:fejr-divergence mostra le somme parziali di $f$ in $0$. Tra $N = n_q$ e $N = 3 n_q$ il blocco $q$ le solleva da $0$ fino al picco $\frac{1}{q^2} \sum_{k \le n_q} \frac1k$ e poi le riporta giù. I picchi crescono lentamente; il quarto richiede $N = 2^{65}$. Eppure $\sigma_N f(0) \to 0$, per il teorema di Fejér.

::: figure fig:fejr-divergence {fig=n8-fejr-divergence width=0.95}
(a) Le somme parziali $S_N f(0)$ della funzione di Fejér in funzione di $\log_2 N$, per $N$ fino a $2^{66}$. Ogni blocco produce un picco su $[q^3, q^3 + \log_2 3]$. (b) I picchi $S_{m_q} f(0)$ per $q = 1, \dots, 8$, che valgono $1.5$, $1.53$, $2.14$ e $2.81$ per $q \le 4$, insieme alla minorazione $q \log 2$.
:::

## Le somme parziali come operatori

Su $L^1(\mathbb{T})$, come su $C(\mathbb{T})$, $S_N$ ha norma $L_N$: $\lVert D_N * f \rVert_1 \le L_N \lVert f \rVert_1$ per il teorema di Tonelli, e $S_N F_M = \sigma_M D_N \to D_N$ uniformemente per $M \to \infty$, con $\lVert F_M \rVert_1 = 1$. Poiché $L_N \to \infty$, il teorema di Banach-Steinhaus (@thm:omap-banach-steinhaus) dà una funzione $f \in L^1(\mathbb{T})$ le cui somme parziali non convergono in $L^1$. In $L^2$ convergono sempre: $S_N f$ è la proiezione ortogonale di $f$ sullo spazio generato da $e^{in\theta}$ con $|n| \le N$, e il sistema è completo (@thm:hilb-trig-complete). Per $1 < p < \infty$ convergono anche in $L^p$: è una conseguenza del teorema di M. Riesz, che il Capitolo 6 enuncia.

## Quasi ovunque

::: remark rem:fejr-kolmogorov (L'esempio di Kolmogorov, enunciato)
Esiste una $f \in L^1(\mathbb{T})$ la cui serie di Fourier diverge quasi ovunque. Andrey Kolmogorov la trovò nel 1923, ancora studente [@kolmogorov1923], e nel 1926 migliorò il risultato ottenendo una serie divergente in ogni punto. Il libro di Katznelson dà una dimostrazione [@katznelson2004, Capitolo II].
:::

::: remark rem:fejr-carleson (Il teorema di Carleson, enunciato)
Se $f \in L^2(\mathbb{T})$, allora $S_N f \to f$ quasi ovunque. Questo era il problema di Lusin, e Lennart Carleson lo risolse nel 1966 [@carleson1966]. In particolare la serie di Fourier di ogni funzione continua converge quasi ovunque.
:::

::: check chk:fejr-divergence
1. Scrivi $B_{3,1}$ e $B_{4,2}$ come somme di coseni, e calcola $S_3 B_{3,1}(0)$ e $S_4 B_{4,2}(0)$.
2. Perché le strisce dei blocchi devono essere disgiunte nella dimostrazione del @thm:fejr-divergent?
3. La funzione di Kolmogorov è integrabile. Perché il teorema di Carleson non le si applica?
:::
