---
title: Tutte le soluzioni
source: content/T1-elementary-number-theory/08-pell/04-pell-all.md
source_hash: "bd43da7b"
translator: agent
reviewed_by: ""
---

Le soluzioni positive sono ordinate per grandezza, quindi ce n'è una minima.

::: definition def:pell-fundamental (Soluzione fondamentale)
La **soluzione fondamentale** di $x^2 - d y^2 = 1$ è la sua soluzione positiva $(x_1, y_1)$ con $y_1$ minimo. Si chiama soluzione fondamentale anche il numero $\varepsilon = x_1 + y_1 \sqrt d$.
:::

Per il @lem:pell-sizes, $\varepsilon$ è il più piccolo numero di $\mathbb{Z}[\sqrt d]$ che ha norma 1 ed è maggiore di 1. Per il @thm:pell-from-cf, $(x_1, y_1) = (p_{k-1}, q_{k-1})$ se la lunghezza del periodo $k$ è pari, e $(p_{2k-1}, q_{2k-1})$ se $k$ è dispari. La tabella ne elenca alcune.

| $d$ | $\sqrt d$ | $k$ | $(x_1, y_1)$ |
| --- | ------ | --- | ------ |
| 2 | $[1; \overline{2}]$ | 1 | $(3, 2)$ |
| 3 | $[1; \overline{1, 2}]$ | 2 | $(2, 1)$ |
| 7 | $[2; \overline{1, 1, 1, 4}]$ | 4 | $(8, 3)$ |
| 13 | $[3; \overline{1, 1, 1, 1, 6}]$ | 5 | $(649, 180)$ |
| 29 | $[5; \overline{2, 1, 1, 2, 10}]$ | 5 | $(9801, 1820)$ |
| 61 | $[7; \overline{1, 4, 3, 1, 2, 2, 1, 3, 4, 1, 14}]$ | 11 | $(1766319049, 226153980)$ |

::: theorem thm:pell-all-solutions (Tutte le soluzioni sono potenze)
Sia $\varepsilon$ la soluzione fondamentale. Le soluzioni intere di $x^2 - d y^2 = 1$ sono esattamente le coppie $(x, y)$ con
$$
x + y\sqrt d = \pm \varepsilon^n, \qquad n \in \mathbb{Z} .
$$
Coppie distinte $(\pm 1, n)$ danno soluzioni distinte, e le soluzioni positive sono quelle con segno $+$ e $n \geq 1$.
:::

::: proof
Ogni $\pm\varepsilon^n$ ha norma $(\pm 1)^2 N(\varepsilon)^n = 1$ per la @prop:pell-composition, e appartiene a $\mathbb{Z}[\sqrt d]$ poiché vi appartiene anche $\varepsilon^{-1} = \varepsilon'$. Viceversa, sia $\alpha = x + y\sqrt d$ con norma 1. Sostituendo $\alpha$ con $-\alpha$ se necessario, puoi supporre $\alpha > 0$. Poiché $\varepsilon > 1$, le potenze $\varepsilon^n$ crescono all'infinito per $n \to \infty$ e decrescono verso 0 per $n \to -\infty$. Esiste quindi un unico $n$ tale che $\varepsilon^n \leq \alpha < \varepsilon^{n+1}$. Allora $\beta = \alpha \varepsilon^{-n}$ ha norma 1 e $1 \leq \beta < \varepsilon$. Un $\beta > 1$ sarebbe una soluzione più piccola di $\varepsilon$, il che è impossibile, quindi $\beta = 1$ e $\alpha = \varepsilon^n$.

I numeri $\pm\varepsilon^n$ sono tutti distinti, poiché quelli positivi crescono strettamente con $n$. Per il @lem:pell-sizes le soluzioni positive sono quelle maggiori di 1, cioè $\varepsilon^n$ con $n \geq 1$.
:::

Quindi il gruppo delle soluzioni è $\{\pm 1\} \times \{\varepsilon^n\}$, il prodotto di un gruppo d'ordine 2 per un gruppo ciclico infinito. Per $d = 2$, ogni soluzione è $\pm(3 + 2\sqrt 2)^n$, e la @fig:pell-composition mostra l'orbita di 1.

## La ricorrenza

Scrivi $\varepsilon^n = x_n + y_n \sqrt d$ per $n \geq 0$, così $(x_0, y_0) = (1, 0)$ e $(x_1, y_1)$ è la soluzione fondamentale. Moltiplicando per $\varepsilon$ si ottiene il passo da $n$ a $n + 1$.

::: proposition prop:pell-recurrence (La ricorrenza per le soluzioni)
Per $n \geq 1$,
$$
x_{n+1} = x_1 x_n + d y_1 y_n, \qquad y_{n+1} = y_1 x_n + x_1 y_n ,
$$
e tutte e due le successioni soddisfano $u_{n+1} = 2x_1 u_n - u_{n-1}$.
:::

::: proof
La prima relazione è $\varepsilon^{n+1} = \varepsilon \cdot \varepsilon^n$ sviluppata. Per la seconda, $\varepsilon + \varepsilon' = 2x_1$ e $\varepsilon \varepsilon' = 1$, quindi $\varepsilon^2 = 2x_1 \varepsilon - 1$. Moltiplicando per $\varepsilon^{n-1}$ ottieni $\varepsilon^{n+1} = 2x_1 \varepsilon^n - \varepsilon^{n-1}$, e confrontando le parti con e senza $\sqrt d$ si ricava la ricorrenza per $x_n$ e per $y_n$.
:::

Per $d = 2$ la ricorrenza è $u_{n+1} = 6u_n - u_{n-1}$. Dà $x_n = 1, 3, 17, 99, 577, \dots$ e $y_n = 0, 2, 12, 70, 408, \dots$. I termini crescono come $\varepsilon^n$, quindi le soluzioni sono rade: ce ne sono circa $\log N/\log \varepsilon$ al di sotto di $N$.

::: example ex:pell-triangular (Numeri quadrati triangolari)
Quando il numero triangolare $n(n+1)/2$ è un quadrato $m^2$? Moltiplica $n(n+1) = 2m^2$ per 4 e aggiungi 1: $(2n+1)^2 - 8m^2 = 1$. Qui $\sqrt 8 = [2; \overline{1, 4}]$, quindi $k = 2$ e la soluzione fondamentale è $(p_1, q_1) = (3, 1)$. Le soluzioni $(3 + \sqrt 8)^j$ sono $(3, 1)$, $(17, 6)$, $(99, 35)$, $(577, 204)$, e danno $n = 1, 8, 49, 288$ con $m = 1, 6, 35, 204$. Quindi $1$, $36$, $1225$ e $41616$ sono contemporaneamente quadrati e triangolari.
:::

::: check chk:pell-all
1. Elenca le prime quattro soluzioni positive di $x^2 - 3y^2 = 1$ con la ricorrenza.
2. $(-3, 2)$ è una soluzione per $d = 2$? Scrivila come $\pm\varepsilon^n$.
3. Dimostra che $y_n$ è pari per ogni $n$ quando $d = 2$.
:::
