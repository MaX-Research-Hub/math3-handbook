---
title: Aggiunti
source: content/N7-functional-analysis/08-spectrum/02-sptr-adjoint.md
source_hash: "4dac7a55"
translator: agent
reviewed_by: ""
---

In A2 l'aggiunto di un'applicazione lineare tra spazi con prodotto scalare di dimensione finita viene dal vettore di Riesz di un funzionale (@thm:cip-adjoint-exists). La stessa costruzione funziona per un operatore limitato tra spazi di Hilbert, con il teorema di Riesz-Fréchet (@thm:hilb-riesz-frechet) al posto del vettore di Riesz. In questa sezione $H_1$ e $H_2$ sono spazi di Hilbert complessi.

## L'aggiunto nello spazio di Hilbert

Sia $T \in B(H_1, H_2)$ e $y \in H_2$. Il funzionale $x \mapsto \langle y, T x \rangle$ su $H_1$ è lineare e limitato, poiché $|\langle y, T x \rangle| \le \lVert y \rVert \lVert T \rVert \lVert x \rVert$.

::: definition def:sptr-hilbert-adjoint (Aggiunto di Hilbert)
Sia $T \in B(H_1, H_2)$. Per ogni $y \in H_2$, sia $T^* y$ l'unico vettore di $H_1$ tale che
$$ \langle T^* y, x \rangle = \langle y, T x \rangle \quad \text{per ogni } x \in H_1 , $$ {#eq:sptr-adjoint}
che esiste per il @thm:hilb-riesz-frechet. L'applicazione $T^* \colon H_2 \to H_1$ è l'**aggiunto di Hilbert** di $T$.
:::

::: lean def:sptr-hilbert-adjoint
:::

Il coniugato dell'@eq:sptr-adjoint dà la stessa regola con gli argomenti scambiati, $\langle x, T^* y \rangle = \langle T x, y \rangle$. Per l'unicità di $T^* y$, un operatore che soddisfa l'@eq:sptr-adjoint al posto di $T^*$ è uguale a $T^*$.

::: theorem thm:sptr-adjoint (Proprietà dell'aggiunto)
Siano $T, T_1, T_2$ operatori limitati per cui le somme e i prodotti seguenti sono definiti, e sia $c \in \mathbb{C}$.

1. $T^*$ è lineare e limitato, e $\lVert T^* \rVert = \lVert T \rVert$.
2. $(T^*)^* = T$.
3. $(T_1 + T_2)^* = T_1^* + T_2^*$, $(c T)^* = \overline{c} \, T^*$, $(T_1 T_2)^* = T_2^* T_1^*$ e $I^* = I$.
4. $\lVert T^* T \rVert = \lVert T \rVert^2$.
5. Se $T \in B(H_1, H_2)$ è una biiezione con inverso limitato, allora anche $T^*$ lo è, e $(T^*)^{-1} = (T^{-1})^*$.
:::

::: proof
La linearità di $T^*$ e le regole della parte 3 vengono dall'unicità nell'@eq:sptr-adjoint, come in A2 (@eq:cip-adjoint-rules). Per esempio, $\langle y, T_1 T_2 x \rangle = \langle T_1^* y, T_2 x \rangle = \langle T_2^* T_1^* y, x \rangle$, quindi $T_2^* T_1^*$ soddisfa la regola che definisce $(T_1 T_2)^*$.

Per la parte 1, prendi $y \in H_2$. Per la disuguaglianza di Cauchy-Schwarz,
$$ \lVert T^* y \rVert^2 = \langle T^* y, T^* y \rangle = \langle y, T T^* y \rangle \le \lVert y \rVert \lVert T \rVert \lVert T^* y \rVert . $$
Quindi $\lVert T^* y \rVert \le \lVert T \rVert \lVert y \rVert$, e $\lVert T^* \rVert \le \lVert T \rVert$. Per la parte 2, la regola scambiata $\langle T x, y \rangle = \langle x, T^* y \rangle$ dice che $T$ soddisfa la regola che definisce $(T^*)^*$. Allora la parte 1 applicata a $T^*$ dà $\lVert T \rVert = \lVert T^{**} \rVert \le \lVert T^* \rVert$.

Per la parte 4, $\lVert T^* T \rVert \le \lVert T^* \rVert \lVert T \rVert = \lVert T \rVert^2$. Viceversa, per ogni $x \in H_1$,
$$ \lVert T x \rVert^2 = \langle T x, T x \rangle = \langle T^* T x, x \rangle \le \lVert T^* T \rVert \lVert x \rVert^2 , $$
quindi $\lVert T \rVert^2 \le \lVert T^* T \rVert$. Per la parte 5, la parte 3 dà $T^* (T^{-1})^* = (T^{-1} T)^* = I$ e $(T^{-1})^* T^* = (T T^{-1})^* = I$.
:::

::: lean thm:sptr-adjoint
:::

La parte 4 mette in relazione la norma con il prodotto e l'aggiunto. La Sezione 8.6 lo usa per trovare il raggio spettrale di un operatore normale.

## Gli aggiunti dei quattro operatori

Lo shift a destra $S$ su $\ell^2$ ha come aggiunto l'operatore $S^*$ del Capitolo 3, lo shift a sinistra. Per $x, y \in \ell^2$,
$$ \langle y, S x \rangle = \sum_{k \ge 1} \overline{y_{k+1}} \, x_k = \langle S^* y, x \rangle , \qquad S^* y = (y_2, y_3, \ldots) . $$
La moltiplicazione $M$ soddisfa $\langle g, M f \rangle = \int_0^1 \overline{g(x)} \, x f(x) \, dx = \langle M g, f \rangle$, poiché $x$ è reale. Quindi $M^* = M$.

::: example ex:sptr-volterra-adjoint (L'aggiunto di $V$)
Siano $f, g \in L^2[0, 1]$. La funzione $\overline{g(x)} f(y)$ è integrabile sul triangolo $y < x$, poiché $\int_0^1 \!\! \int_0^1 |g(x)| |f(y)| \, dy \, dx = \lVert g \rVert_1 \lVert f \rVert_1 \le \lVert g \rVert \lVert f \rVert$. Per il teorema di Fubini,
$$ \langle g, V f \rangle = \int_0^1 \overline{g(x)} \int_0^x f(y) \, dy \, dx = \int_0^1 \Big( \overline{\int_y^1 g(x) \, dx} \Big) f(y) \, dy . $$
Quindi $(V^* g)(y) = \int_y^1 g(x) \, dx$, l'integrale di $g$ da $y$ a $1$. Allo stesso modo, il nucleo $\min(x, y) - x y$ di $K$ è reale e simmetrico, e $K^* = K$.
:::

L'operatore $V^* V$ era annunciato nel Capitolo 3. Per $f(x) = \cos(\pi x/2)$,
$$ V f(x) = \frac{2}{\pi} \sin \frac{\pi x}{2} , \qquad V^* V f(y) = \frac{2}{\pi} \int_y^1 \sin \frac{\pi x}{2} \, dx = \frac{4}{\pi^2} \cos \frac{\pi y}{2} . $$
Quindi $\cos(\pi x/2)$ è un'autofunzione di $V^* V$ con autovalore $4/\pi^2$. Per la parte 4 del @thm:sptr-adjoint, $\lVert V \rVert^2 = \lVert V^* V \rVert \ge 4/\pi^2$. Con l'@ex:bop-volterra-norm, $\lVert V^* V \rVert = 4/\pi^2$ esattamente.

## Nuclei e immagini

L'aggiunto trasforma le domande sull'immagine di $T$ in domande sul nucleo di $T^*$, che spesso sono più facili.

::: proposition prop:sptr-kernel-range (Nucleo e immagine)
Sia $T \in B(H_1, H_2)$. Allora
$$ \ker T^* = T(H_1)^\perp , \qquad \overline{T(H_1)} = (\ker T^*)^\perp . $$
Lo stesso vale con $T$ e $T^*$ scambiati: $\ker T = T^*(H_2)^\perp$ e $\overline{T^*(H_2)} = (\ker T)^\perp$.
:::

::: proof
Un vettore $y \in H_2$ appartiene a $\ker T^*$ esattamente quando $\langle T^* y, x \rangle = 0$ per ogni $x \in H_1$. Per l'@eq:sptr-adjoint questo significa $\langle y, T x \rangle = 0$ per ogni $x$, cioè $y \in T(H_1)^\perp$. Prendi il complemento ortogonale di entrambi i membri. Per la @prop:hilb-perp-perp, $(T(H_1)^\perp)^\perp$ è la chiusura di $T(H_1)$. Le ultime due formule si ottengono applicando le prime due a $T^*$, poiché $T^{**} = T$.
:::

::: lean prop:sptr-kernel-range
:::

Quindi $T$ ha immagine densa esattamente quando $T^*$ è iniettivo. Per lo shift a destra, $\ker S^*$ è formato dalle successioni $(x_1, 0, 0, \ldots)$, e infatti l'immagine di $S$ è il sottospazio chiuso $\{ x : x_1 = 0 \}$, il cui complemento ortogonale è generato da $e_1$. Per $V$, $V^* g = 0$ dà $\int_y^1 g = 0$ per ogni $y$, quindi $g = 0$. Così $V$ ha immagine densa, come la @prop:bop-volterra-range aveva trovato per approssimazione.

## L'aggiunto nello spazio di Banach

Uno spazio di Banach non ha un prodotto scalare, ma ha un duale. L'applicazione duale di A2 (@def:dual-map) dà un aggiunto per ogni operatore limitato.

::: definition def:sptr-banach-adjoint (Aggiunto nello spazio di Banach)
Siano $X$ e $Y$ spazi di Banach, e sia $T \in B(X, Y)$. L'**aggiunto nello spazio di Banach** di $T$ è l'applicazione $T' \colon Y^* \to X^*$ con $T' g = g \circ T$, cioè $(T' g)(x) = g(T x)$.
:::

::: lean def:sptr-banach-adjoint
:::

Il funzionale $g \circ T$ è lineare e limitato, con $\lVert g \circ T \rVert \le \lVert g \rVert \lVert T \rVert$. Quindi $T'$ è un operatore limitato, e $\lVert T' \rVert \le \lVert T \rVert$. Infatti $\lVert T' \rVert = \lVert T \rVert$. Sia $x \in X$ con $T x \ne 0$. I funzionali normanti della Sezione 4.3, nella loro versione complessa (@exr:hahn-complex-real), danno un $g \in Y^*$ con $\lVert g \rVert = 1$ e $g(T x) = \lVert T x \rVert$. Allora $\lVert T x \rVert = |(T' g)(x)| \le \lVert T' \rVert \lVert x \rVert$.

Le regole per $T'$ sono quelle dell'applicazione duale: $(T_1 + T_2)' = T_1' + T_2'$, $(T_1 T_2)' = T_2' T_1'$, e $(c T)' = c \, T'$ senza coniugato. Su uno spazio di Hilbert $H$ i due aggiunti differiscono per l'applicazione $J y = \langle y, \cdot \rangle$ del @cor:hilb-dual. Per $y \in H$ e $x \in H$,
$$ (T' J y)(x) = \langle y, T x \rangle = \langle T^* y, x \rangle = (J T^* y)(x) , $$
quindi $T' J = J T^*$.

::: example ex:sptr-shift-ell1 (Lo shift a destra su $\ell^1$)
Sia $S$ lo shift a destra su $\ell^1$. Per il @thm:bop-dual-ell1, ogni $g \in (\ell^1)^*$ è della forma $g(x) = \sum_k b_k x_k$ per un $b \in \ell^\infty$. Allora
$$ (S' g)(x) = g(S x) = \sum_{k \ge 1} b_{k+1} x_k . $$
Quindi $S'$ è lo shift a sinistra su $\ell^\infty$, $(b_1, b_2, \ldots) \mapsto (b_2, b_3, \ldots)$.
:::

::: check chk:sptr-adjoint
1. Trova gli aggiunti di $i S$ e di $S^2$ su $\ell^2$.
2. Calcola $V^* 1$ e $V^* V 1$.
3. Sia $T \in B(H_1, H_2)$ iniettivo. L'immagine di $T^*$ è per forza densa?
:::
