---
title: Funzioni sulla circonferenza
source: content/N8-fourier-analysis/01-fourier-series/02-fser-circle.md
source_hash: "29fa7615"
translator: agent
reviewed_by: ""
---

## La circonferenza e la sua misura

Sia $\mathbb{T} = \mathbb{R} / 2\pi\mathbb{Z}$, la retta reale con due numeri identificati quando differiscono di un multiplo di $2\pi$. L'applicazione $\theta \mapsto e^{i \theta}$ identifica $\mathbb{T}$ con il gruppo moltiplicativo della circonferenza $\{z \in \mathbb{C} : |z| = 1\}$ di N6. Una funzione su $\mathbb{T}$ è la stessa cosa di una [[periodic-function|funzione su $\mathbb{R}$ di periodo $2\pi$]], e usiamo entrambi i punti di vista. La @fig:fser-circle mostra una funzione in entrambi.

::: figure fig:fser-circle {fig=n8-fser-circle width=0.9}
La funzione $f(\theta) = 1 + 0.5 \cos \theta + 0.3 \sin 2\theta$. A sinistra: su $[-\pi, \pi]$, dove i valori agli estremi coincidono, $f(-\pi) = f(\pi) = 0.5$. A destra: sulla circonferenza, disegnata come raggio $1 + 0.4 f(\theta)$ nella direzione $e^{i \theta}$. I due estremi dell'intervallo diventano un solo punto della circonferenza.
:::

Una funzione $f$ su $\mathbb{T}$ è continua quando è continua come funzione periodica su $\mathbb{R}$. Per una funzione su $[-\pi, \pi]$ ciò richiede la continuità sull'intervallo e che $f(-\pi) = f(\pi)$. Lo spazio delle funzioni continue su $\mathbb{T}$ è $C(\mathbb{T})$, con la norma $\lVert f \rVert_\infty = \sup |f|$. Una funzione è di classe $C^k$ su $\mathbb{T}$ quando la sua prolungamento periodico ha $k$ derivate continue su $\mathbb{R}$.

La misura su $\mathbb{T}$ è $d\theta / 2\pi$: un insieme $E \subseteq [-\pi, \pi)$ ha misura $m(E)/2\pi$, quindi tutta la circonferenza ha misura $1$. Per la @prop:rmk-haar-examples, la lunghezza d'arco è una misura di Haar sul gruppo della circonferenza (vedi la @fig:rmk-haar-circle), e la nostra misura è la lunghezza d'arco divisa per $2\pi$. È quindi invariante per rotazione. Per gli integrali questo significa che qualunque intervallo di lunghezza $2\pi$ dà lo stesso valore:
$$ \frac{1}{2\pi} \int_{a}^{a + 2\pi} f(\theta) \, d\theta = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta , \qquad \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - a) \, d\theta = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) \, d\theta , $$ {#eq:fser-shift}
per $f$ integrabile su $[-\pi, \pi]$ ed prolungata con periodo $2\pi$. Per la prima uguaglianza, scrivi $a = 2\pi k + b$ con $-\pi \le b < \pi$, così l'integrale è su $[b, b + 2\pi]$. La parte su $[\pi, b + 2\pi]$ è uguale alla parte su $[-\pi, b]$, per la sostituzione $\theta \mapsto \theta - 2\pi$. La seconda segue dalla prima per la sostituzione $\theta \mapsto \theta + a$.

## Gli spazi $L^p(\mathbb{T})$

Per $1 \le p < \infty$, $L^p(\mathbb{T})$ è lo spazio delle funzioni misurabili di periodo $2\pi$ tali che
$$ \lVert f \rVert_p = \Big( \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^p \, d\theta \Big)^{1/p} < \infty , $$
con le funzioni uguali quasi ovunque identificate. $L^\infty(\mathbb{T})$ usa l'estremo superiore essenziale. Come spazi di funzioni su $[-\pi, \pi]$ questi sono gli spazi $L^p[-\pi, \pi]$ di N6. Solo la norma porta il fattore $\frac{1}{2\pi}$, quindi ciascuno è uno spazio di Banach, e $C(\mathbb{T})$ è denso in ciascuno per $p < \infty$.

Poiché la misura ha massa $1$, le norme crescono con $p$ (@prop:lsp-inclusions):
$$ \lVert f \rVert_1 \le \lVert f \rVert_2 \le \lVert f \rVert_\infty . $$
Quindi $L^\infty(\mathbb{T}) \subseteq L^2(\mathbb{T}) \subseteq L^1(\mathbb{T})$. Lo spazio $L^2(\mathbb{T})$ ha il prodotto scalare $\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$. Per il @thm:hilb-trig-complete, le funzioni $e_n(\theta) = e^{i n \theta}$, $n \in \mathbb{Z}$, ne formano un sistema ortonormale completo.

## Traslazione

Per $a \in \mathbb{R}$ e $f$ su $\mathbb{T}$, la traslata $f(\theta - a)$ è ancora una funzione su $\mathbb{T}$. Per l'@eq:fser-shift ha la stessa norma in ogni $L^p(\mathbb{T})$.

::: lemma lem:fser-translation (Continuità della traslazione sulla circonferenza) {lean="none: Mathlib has no continuity of translation in Lp of the circle"}
Sia $1 \le p < \infty$ e $f \in L^p(\mathbb{T})$. Allora $\lVert f(\cdot - a) - f \rVert_p \to 0$ per $a \to 0$.
:::

::: proof
Sia $F$ uguale alla funzione periodica $f$ su $[-2\pi, 2\pi]$ e $0$ all'esterno. Allora $F \in L^p(\mathbb{R})$, poiché $\int |F|^p = 2 \int_{-\pi}^{\pi} |f|^p$. Sia $|a| \le \pi$. Per $\theta \in [-\pi, \pi]$ il punto $\theta - a$ appartiene a $[-2\pi, 2\pi]$, quindi $f(\theta - a) = F(\theta - a)$ e $f(\theta) = F(\theta)$. Posto $\tau_h F(x) = F(x + h)$ come in N6,
$$ \lVert f(\cdot - a) - f \rVert_p^p = \frac{1}{2\pi} \int_{-\pi}^{\pi} |F(\theta - a) - F(\theta)|^p \, d\theta \le \frac{1}{2\pi} \lVert \tau_{-a} F - F \rVert_{L^p(\mathbb{R})}^p . $$
Il secondo membro tende a $0$ per $a \to 0$, per la @prop:lsp-translation.
:::

::: pitfall
Il lemma non vale per $p = \infty$. Sia $f$ l'onda quadra e $0 < a < \pi$. Su $(0, a)$ la traslazione $f(\theta - a)$ vale $-1$ mentre $f(\theta) = 1$, quindi $\lVert f(\cdot - a) - f \rVert_\infty = 2$ per ogni $a$ di questo tipo.
:::

::: check chk:fser-circle
1. Quale tra $\theta^2$, $e^\theta$, $\cos(\theta / 2)$ e $|\sin \theta|$, date su $[-\pi, \pi]$, si estende a una funzione continua su $\mathbb{T}$?
2. Calcola $\lVert f \rVert_1$, $\lVert f \rVert_2$ e $\lVert f \rVert_\infty$ per l'onda quadra e per l'onda triangolare $|\theta|$.
3. Per l'onda quadra e $0 < a < \pi$, calcola $\lVert f(\cdot - a) - f \rVert_1$. Verifica che tende a $0$ per $a \to 0$.
:::
