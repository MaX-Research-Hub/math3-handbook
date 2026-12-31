---
title: Gli autovalori
source: content/D3-graph-theory/11-strongly-regular/02-srg-eigenvalues.md
source_hash: "e2c433c8"
translator: agent
reviewed_by: ""
---

La definizione conta le passeggiate di lunghezza 2. La matrice di adiacenza le conta anch'essa (@thm:walks), quindi la definizione diventa una sola equazione tra matrici.

::: theorem thm:srg-matrix-equation (L'equazione matriciale)
Un grafo $G$ che non è né completo né privo di archi è fortemente regolare con parametri $(n, k, a, c)$ se e solo se la sua matrice di adiacenza $A$ soddisfa
$$ A^2 = kI + aA + c(J - I - A) . $$ {#eq:srg-matrix}
:::

::: proof
L'elemento di $A^2$ in posizione $(u, v)$ è il numero di passeggiate di lunghezza 2 da $u$ a $v$. Per $u = v$ è il grado di $u$. Per $u \ne v$ è il numero di vicini comuni di $u$ e $v$. La matrice $J - I - A$ è la matrice di adiacenza del complemento. Quindi al secondo membro l'elemento in posizione $(u, u)$ è $k$, l'elemento in una coppia adiacente è $a$ e l'elemento in una coppia non adiacente è $c$. I due membri coincidono esattamente quando valgono le tre condizioni della @def:srg-strongly-regular.
:::

::: lean thm:srg-matrix-equation
:::

Poiché $G$ è $k$-regolare, $A\mathbf 1 = k\mathbf 1$ e $k$ è un autovalore. L'equazione determina gli altri.

::: theorem thm:srg-three-eigenvalues (Tre autovalori) {lean="none: Mathlib has the matrix equation of a strongly regular graph as `IsSRGWith.matrix_eq`, but not the eigenvalues that follow from it"}
Sia $G$ un grafo fortemente regolare connesso con parametri $(n, k, a, c)$. Allora $G$ ha esattamente tre autovalori distinti: $k$ con molteplicità 1, e le due radici $r > s$ di
$$ x^2 - (a - c)x - (k - c) = 0 . $$ {#eq:srg-quadratic}
Quindi $r$ e $s$ sono $\frac12\big((a - c) \pm \sqrt{\Delta}\big)$ con $\Delta = (a - c)^2 + 4(k - c)$.
:::

::: proof
Per la @prop:gmx-perron-graph, $k$ è un autovalore semplice e il suo autospazio è generato da $\mathbf 1$. Poiché $A$ è simmetrica, esiste una base ortogonale di autovettori (@thm:spectral-real), e ogni vettore $\mathbf x$ della base diverso da $\mathbf 1$ è ortogonale a $\mathbf 1$. Quindi $J\mathbf x = \mathbf 0$. Sia $A\mathbf x = \theta\mathbf x$. Applica l'@eq:srg-matrix a $\mathbf x$:
$$ \theta^2\mathbf x = k\mathbf x + a\theta\mathbf x - c\mathbf x - c\theta\mathbf x . $$
Poiché $\mathbf x \ne \mathbf 0$, si ha $\theta^2 - (a - c)\theta - (k - c) = 0$, quindi $\theta$ è $r$ oppure $s$. Poiché $a < k$ e $c \le k$, risulta $\Delta > 0$ e $r \ne s$. Se comparisse solo uno tra $r$ e $s$, allora $G$ avrebbe esattamente due autovalori distinti e sarebbe completo per l'@exr:gmx-three-eigenvalues. Questo è falso, quindi compaiono entrambi.
:::

Siano $f$ e $g$ le molteplicità di $r$ e $s$. Due equazioni lineari le determinano. In totale ci sono $n$ autovalori e la loro somma è la traccia di $A$, che vale 0:
$$ 1 + f + g = n , \qquad k + fr + gs = 0 . $$
Risolviamo il sistema, con $r - s = \sqrt\Delta$ e $r + s = a - c$.

::: theorem thm:srg-multiplicities (Le molteplicità) {lean="none: rests on thm:srg-three-eigenvalues and a count with traces"}
Gli autovalori $r$ e $s$ del @thm:srg-three-eigenvalues hanno molteplicità
$$ f, \ g = \frac12\left( (n - 1) \mp \frac{2k + (n - 1)(a - c)}{\sqrt\Delta} \right) . $$ {#eq:srg-multiplicities}
:::

::: proof
Dalle due equazioni si ha $f(r - s) = -k - (n - 1)s$ e $g(r - s) = k + (n - 1)r$. Sostituisci $s = \frac12(a - c - \sqrt\Delta)$ e $r = \frac12(a - c + \sqrt\Delta)$ e dividi per $\sqrt\Delta$.
:::

Per il grafo di Petersen, l'@eq:srg-quadratic è $x^2 + x - 2 = 0$, quindi $r = 1$ e $s = -2$. Allora $\Delta = 9$ e l'@eq:srg-multiplicities dà $f = \frac12(9 + 3/3) = 5$ e $g = 4$. Lo spettro è $3^1\, 1^5\, (-2)^4$, lo spettro indicato nella @sec:gmx-matrices. La tabella elenca gli spettri degli esempi, ciascuno scritto nella forma $k^1\, r^f\, s^g$.

| grafo | $(n, k, a, c)$ | $r^f$ | $s^g$ |
| --- | --- | --- | --- |
| $C_5$ | $(5, 2, 0, 1)$ | $\big(\frac{-1 + \sqrt5}{2}\big)^2$ | $\big(\frac{-1 - \sqrt5}{2}\big)^2$ |
| $K_{3,3}$ | $(6, 3, 0, 3)$ | $0^4$ | $(-3)^1$ |
| grafo delle torri, $3 \times 3$ | $(9, 4, 1, 2)$ | $1^4$ | $(-2)^4$ |
| Petersen | $(10, 3, 0, 1)$ | $1^5$ | $(-2)^4$ |
| $T(5)$ | $(10, 6, 3, 4)$ | $1^4$ | $(-2)^5$ |
| $P(13)$ | $(13, 6, 2, 3)$ | $\big(\frac{-1 + \sqrt{13}}{2}\big)^6$ | $\big(\frac{-1 - \sqrt{13}}{2}\big)^6$ |
| Clebsch | $(16, 5, 0, 2)$ | $1^{10}$ | $(-3)^5$ |
| Hoffman-Singleton | $(50, 7, 0, 1)$ | $2^{28}$ | $(-3)^{21}$ |

Il grafo $P(13)$ arriva nella @sec:srg-paley e il grafo di Hoffman-Singleton nella @sec:srg-moore. Il grafo delle torri in generale e $T(m)$ sono nell'@exr:srg-families-spectra.

Vale anche il viceversa del @thm:srg-three-eigenvalues. Un grafo regolare connesso con esattamente tre autovalori distinti è fortemente regolare (@exr:srg-converse). Quindi i grafi fortemente regolari sono i grafi regolari connessi con il minor numero di autovalori dopo i grafi completi.

::: check chk:srg-eigenvalues
1. Trova gli autovalori e le loro molteplicità per il grafo delle torri della scacchiera $4 \times 4$, con parametri $(16, 6, 2, 2)$.
2. Verifica l'@eq:srg-matrix per $C_5$ nell'elemento che corrisponde a due vertici non adiacenti.
3. Calcola $\operatorname{tr} A^2$ a partire dallo spettro del grafo di Petersen e confrontalo con l'@eq:gmx-traces.
:::
