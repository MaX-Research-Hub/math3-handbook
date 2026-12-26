---
title: Curve parametrizzate
source: content/N2-multivariable-calculus/03-curves/01-cur-parametrized.md
source_hash: "c5467c37"
translator: agent
reviewed_by: ""
---

::: definition def:parametrized-curve (Curva parametrizzata)
Una **curva parametrizzata** in $\mathbb{R}^n$ è una funzione continua $\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$ su un intervallo $I$ di $\mathbb{R}$. Le sue coordinate sono le funzioni $\gamma_1, \dots, \gamma_n \colon I \to \mathbb{R}$ con $\boldsymbol{\gamma}(t) = (\gamma_1(t), \dots, \gamma_n(t))$. L'insieme $\boldsymbol{\gamma}(I)$ è l'[immagine]{.idx} della curva.
:::

::: lean def:parametrized-curve
:::

Quando $I = [0, 1]$ una curva parametrizzata è un cammino nel senso della @def:path-connected. Per brevità diciamo «curva». La variabile $t$ è il parametro; in molti esempi è il tempo.

Una curva è più della sua immagine. Le curve $(\cos t, \sin t)$ e $(\cos 2t, \sin 2t)$ per $0 \le t \le 2\pi$ hanno la stessa immagine, la circonferenza unitaria, ma la seconda compie due giri a velocità doppia. La curva $(\cos t, -\sin t)$ percorre il giro in verso opposto.

## Velocità

Per la @prop:coordinatewise-convergence, il limite di punti di $\mathbb{R}^n$ si calcola coordinata per coordinata. Quindi la derivata di una curva è la derivata di N1 (@def:derivative) in ogni coordinata.

::: definition def:cur-velocity (Velocità)
La curva $\boldsymbol{\gamma}$ è derivabile in $t \in I$ se ogni coordinata $\gamma_i$ è derivabile in $t$. Allora la **velocità** di $\boldsymbol{\gamma}$ in $t$ è il vettore
$$ \boldsymbol{\gamma}'(t) = \lim_{h \to 0} \frac{\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t)}{h} = \big( \gamma_1'(t), \dots, \gamma_n'(t) \big) , $$
e la sua norma $\lVert \boldsymbol{\gamma}'(t) \rVert$ è la velocità scalare. La curva è di classe $C^k$ se ogni coordinata è di classe $C^k$ (@def:class-ck).
:::

::: lean def:cur-velocity
:::

Il rapporto $(\boldsymbol{\gamma}(t + h) - \boldsymbol{\gamma}(t))/h$ è il vettore di una corda diviso per il tempo che separa i suoi estremi. Quindi la velocità è diretta lungo la curva, nella direzione del moto, e la sua lunghezza dice quanto in fretta si muove il punto. Le regole di N1 valgono coordinata per coordinata: $(\boldsymbol{\gamma} + \boldsymbol{\delta})' = \boldsymbol{\gamma}' + \boldsymbol{\delta}'$, $(c\boldsymbol{\gamma})' = c\boldsymbol{\gamma}'$, e la regola della catena $(\boldsymbol{\gamma} \circ \varphi)'(u) = \varphi'(u) \, \boldsymbol{\gamma}'(\varphi(u))$ per una funzione reale derivabile $\varphi$. La regola del prodotto vale per il prodotto scalare e il prodotto vettoriale:
$$ (\boldsymbol{\gamma} \cdot \boldsymbol{\delta})' = \boldsymbol{\gamma}' \cdot \boldsymbol{\delta} + \boldsymbol{\gamma} \cdot \boldsymbol{\delta}' , \qquad (\boldsymbol{\gamma} \times \boldsymbol{\delta})' = \boldsymbol{\gamma}' \times \boldsymbol{\delta} + \boldsymbol{\gamma} \times \boldsymbol{\delta}' . $$ {#eq:cur-product-rules}
Ogni coordinata dei due prodotti è una somma di prodotti di coordinate, e la regola del prodotto di N1 (@thm:derivative-rules) si applica a ogni termine.

Una prima applicazione: se $\lVert \boldsymbol{\gamma}(t) \rVert$ è costante, allora $\boldsymbol{\gamma} \cdot \boldsymbol{\gamma}$ è costante, quindi $2\boldsymbol{\gamma} \cdot \boldsymbol{\gamma}' = 0$. Un punto che si muove su una sfera centrata nell'origine ha una velocità ortogonale alla propria posizione.

::: example ex:cur-examples (Rette, circonferenze ed eliche)
1. La retta $\boldsymbol{\gamma}(t) = \mathbf{a} + t\mathbf{v}$ ha velocità costante $\mathbf{v}$.
2. La circonferenza $\boldsymbol{\gamma}(t) = (r\cos t, r\sin t)$ ha velocità $(-r\sin t, r\cos t)$ e velocità scalare costante $r$. La velocità è ortogonale alla posizione, come su ogni sfera.
3. L'elica $\boldsymbol{\gamma}(t) = (r\cos t, r\sin t, ct)$ avvolge l'asse $z$ e sale di altezza $2\pi c$ a ogni giro. La sua velocità è $(-r\sin t, r\cos t, c)$ e la sua velocità scalare è $\sqrt{r^2 + c^2}$.
4. Il grafico di una funzione derivabile $f \colon I \to \mathbb{R}$ è l'immagine di $\boldsymbol{\gamma}(t) = (t, f(t))$, con velocità $(1, f'(t))$.
:::

::: definition def:regular-curve (Curva regolare)
Una curva $\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$ di classe $C^1$ è **regolare** se $\boldsymbol{\gamma}'(t) \ne \mathbf{0}$ per ogni $t \in I$. Allora la retta tangente a $\boldsymbol{\gamma}$ in $t$ è la retta $\{\boldsymbol{\gamma}(t) + u\boldsymbol{\gamma}'(t) : u \in \mathbb{R}\}$, e $\mathbf{T}(t) = \boldsymbol{\gamma}'(t) / \lVert \boldsymbol{\gamma}'(t) \rVert$ è il [versore tangente]{.idx}.
:::

::: lean def:regular-curve
:::

Per il grafico di una funzione la retta tangente è la retta tangente di N1 (@def:tangent-line), poiché la sua direzione $(1, f'(t))$ ha pendenza $f'(t)$. Grafici, rette, circonferenze ed eliche sono curve regolari. Una curva la cui velocità è $\mathbf{0}$ in un dato istante può fermarsi lì e cambiare direzione.

::: example ex:cur-cycloid (La cicloide)
Una ruota di raggio 1 rotola lungo l'asse $x$ senza scivolare. Un punto sul suo bordo parte dall'origine. Quando la ruota ha ruotato dell'angolo $t$, il suo centro è in $(t, 1)$ e il punto si trova in
$$ \boldsymbol{\gamma}(t) = (t - \sin t, \ 1 - \cos t) . $$ {#eq:cur-cycloid}
Questa curva è la [cicloide]{.idx}, disegnata nella @fig:cur-cycloid. La sua velocità è $(1 - \cos t, \sin t)$ e la sua velocità scalare è
$$ \lVert \boldsymbol{\gamma}'(t) \rVert = \sqrt{2 - 2\cos t} = 2 \left| \sin \tfrac{t}{2} \right| , $$
poiché $1 - \cos t = 2\sin^2(t/2)$. La velocità scalare è 0 in $t = 0, 2\pi, 4\pi, \dots$, quando il punto tocca il suolo. Lì l'immagine ha una cuspide, e la cicloide non è regolare. La velocità scalare è massima, 2, nel punto più alto, dove il punto si muove in avanti a velocità doppia del centro.
:::

::: figure fig:cur-cycloid {fig=n2-cycloid width=0.9}
La cicloide dell'@eq:cur-cycloid per $0 \le t \le 4\pi$: due archi con cuspidi sull'asse $x$. La ruota è disegnata in $t = 2.2$ con centro $(2.2, 1)$, il punto $\boldsymbol{\gamma}(2.2)$ sul suo bordo, e la velocità in quel punto.
:::

::: pitfall pit:cur-smooth-corner (Una curva liscia può avere una punta)
La curva $\boldsymbol{\gamma}(t) = (t^2, t^3)$ è un polinomio in ogni coordinata, quindi è di classe $C^k$ per ogni $k$. La sua immagine è l'insieme $y^2 = x^3$, che ha una cuspide nell'origine. Non c'è contraddizione: la velocità $(2t, 3t^2)$ è $\mathbf{0}$ in $t = 0$, quindi la curva non è regolare. Una curva regolare ha una retta tangente in ogni punto, e l'@exr:cur-regular-graph mostra che vicino a ogni istante la sua immagine è il grafico di una funzione $C^1$ di una delle coordinate.
:::

::: check chk:cur-parametrized
1. Calcola la velocità e la velocità scalare di $\boldsymbol{\gamma}(t) = (e^t \cos t, e^t \sin t)$. La curva è regolare?
2. Trova la retta tangente all'elica $(\cos t, \sin t, t)$ in $t = \pi/2$.
:::
