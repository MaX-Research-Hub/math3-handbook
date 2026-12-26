---
title: Cambiare il parametro
source: content/N2-multivariable-calculus/12-line-integrals/03-li-reparametrization.md
source_hash: "ad094b4a"
translator: agent
reviewed_by: ""
---

La circonferenza $(\cos t, \sin t)$ per $0 \le t \le 2\pi$ e la circonferenza $(\cos 2u, \sin 2u)$ per $0 \le u \le \pi$ percorrono la stessa immagine nello stesso verso, ma a velocità diverse. Un integrale di linea non vede la velocità, e vede il verso solo attraverso un segno.

## Riparametrizzazione

Ricordiamo dalla @def:reparametrization che una riparametrizzazione di $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ è una curva $\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$, dove $\varphi \colon [c, d] \to [a, b]$ è una biiezione di classe $C^1$ con $\varphi'(u) \ne 0$ per ogni $u$. Poiché $\varphi'$ è continua e non è mai nulla, ha un segno costante su tutto $[c, d]$.

- Se $\varphi' > 0$, allora $\varphi$ è crescente, $\varphi(c) = a$ e $\varphi(d) = b$. Diciamo che $\varphi$ conserva il verso.
- Se $\varphi' < 0$, allora $\varphi$ è decrescente, $\varphi(c) = b$ e $\varphi(d) = a$. Diciamo che $\varphi$ inverte il verso.

La curva inversa $-\boldsymbol{\gamma}$ della @sec:li-integrals è la riparametrizzazione con $\varphi(t) = a + b - t$, che inverte il verso. Per una curva liscia a tratti, $\varphi$ manda i punti di partizione di $\boldsymbol{\delta}$ nei punti di partizione di $\boldsymbol{\gamma}$, e $\boldsymbol{\delta}$ è di nuovo liscia a tratti.

::: theorem thm:line-integral-reparametrization (Integrali di linea e riparametrizzazione)
Sia $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ liscia a tratti, sia $\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$ una riparametrizzazione, e siano $\mathbf{F}$ e $f$ continui su un insieme aperto che contiene l'immagine.

1. Se $\varphi$ conserva il verso, allora $\int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$.
2. Se $\varphi$ inverte il verso, allora $\int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = -\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$. In particolare $\int_{-\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = -\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$.
3. In entrambi i casi $\int_{\boldsymbol{\delta}} f \, ds = \int_{\boldsymbol{\gamma}} f \, ds$.
:::

::: proof
È sufficiente dimostrare il teorema per un tratto liscio, e poi sommare i tratti. Sia dunque $\boldsymbol{\gamma}$ di classe $C^1$ su $[a, b]$. Per la regola della catena $\boldsymbol{\delta}'(u) = \boldsymbol{\gamma}'(\varphi(u)) \, \varphi'(u)$, quindi
$$ \int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_c^d \mathbf{F}(\boldsymbol{\gamma}(\varphi(u))) \cdot \boldsymbol{\gamma}'(\varphi(u)) \, \varphi'(u) \, du . $$
Sia $g(t) = \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$, una funzione continua su $[a, b]$. L'integrale è $\int_c^d g(\varphi(u)) \, \varphi'(u) \, du$ e per la regola di sostituzione (@thm:substitution) è uguale a $\int_{\varphi(c)}^{\varphi(d)} g(t) \, dt$.

Se $\varphi$ conserva il verso, gli estremi di integrazione sono $a$ e $b$, e si ottiene $\int_a^b g(t) \, dt = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$. Se $\varphi$ inverte il verso, gli estremi sono $b$ e $a$, e si ottiene $\int_b^a g(t) \, dt = -\int_a^b g(t) \, dt$. Questo dimostra i punti 1 e 2.

Per il punto 3 l'integrando è $f(\boldsymbol{\gamma}(\varphi(u))) \, \lVert \boldsymbol{\gamma}'(\varphi(u)) \rVert \, |\varphi'(u)|$, con il valore assoluto di $\varphi'$. Se $\varphi' > 0$, la sostituzione dà $\int_a^b f(\boldsymbol{\gamma}(t)) \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$. Se $\varphi' < 0$, allora $|\varphi'| = -\varphi'$, e la sostituzione dà $-\int_b^a$ della stessa funzione, che è di nuovo $\int_a^b$.
:::

::: lean thm:line-integral-reparametrization
:::

Quindi l'integrale di linea di un campo vettoriale dipende dall'immagine e da un verso, che chiamiamo orientazione della curva. L'integrale di linea di una funzione dipende solo dall'immagine. La @fig:li-reversal mostra perché: quando il verso cambia, ogni vettore velocità si inverte e ogni prodotto scalare $\mathbf{F} \cdot \boldsymbol{\gamma}'$ cambia segno, ma la velocità scalare $\lVert \boldsymbol{\gamma}' \rVert$ resta la stessa.

::: figure fig:li-reversal {fig=n2-reversal width=0.85}
Il campo di rotazione $\mathbf{F}(x, y) = (-y, x)$ lungo la semicirconferenza superiore, percorso nei due versi. In tre punti la velocità (corta, nera) e il campo (lunga, colorata) hanno origine sulla curva. A sinistra la curva va in senso antiorario da $(1, 0)$ a $(-1, 0)$, ogni velocità è diretta come $\mathbf{F}$, e l'integrale di linea è $\pi$. A destra la stessa semicirconferenza è percorsa in senso orario, ogni velocità ha verso opposto a $\mathbf{F}$, e l'integrale di linea è $-\pi$.
:::

::: example ex:li-speed-free (La velocità non conta)
Sia $\mathbf{F}(x, y) = (-y, x)$ e sia $\boldsymbol{\delta}(u) = (\cos u^2, \sin u^2)$ per $0 \le u \le \sqrt{\pi}$. La curva percorre la semicirconferenza superiore con velocità scalare $2u$, lenta all'inizio e veloce alla fine. Allora $\boldsymbol{\delta}'(u) = 2u(-\sin u^2, \cos u^2)$ e $\mathbf{F}(\boldsymbol{\delta}(u)) \cdot \boldsymbol{\delta}'(u) = 2u$, quindi
$$ \int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_0^{\sqrt{\pi}} 2u \, du = \pi , $$
lo stesso valore di $(\cos t, \sin t)$ con $0 \le t \le \pi$ nella @fig:li-reversal.
:::

## Cammini orientati e somme

Grazie al @thm:line-integral-reparametrization possiamo definire una curva tramite la sua immagine e il suo verso. «Il segmento da $\mathbf{p}$ a $\mathbf{q}$» significa qualsiasi parametrizzazione in quel verso, come $\boldsymbol{\gamma}(t) = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$ per $0 \le t \le 1$. «La circonferenza unitaria in senso antiorario» significa $(\cos t, \sin t)$ per $0 \le t \le 2\pi$, oppure qualsiasi parametrizzazione che la percorre una volta nello stesso verso. Per una curva chiusa scriviamo talvolta $\oint_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$.

Con la @prop:li-rules, l'integrale lungo un cammino formato da tratti è la somma degli integrali lungo i singoli tratti, ciascuno con il proprio verso. Un cammino che va lungo un tratto e poi torna indietro lungo lo stesso tratto non aggiunge nulla, per il punto 2 del teorema.

::: example ex:li-square (Attorno a un quadrato)
Sia $\boldsymbol{\gamma}$ la curva che percorre in senso antiorario il bordo del quadrato $[0, 1]^2$, e sia $\mathbf{F}(x, y) = (-y, x)$. I quattro lati e i loro integrali sono i seguenti.

- Lato inferiore, $(t, 0)$ per $0 \le t \le 1$: $\mathbf{F} = (0, t)$ e $\boldsymbol{\gamma}' = (1, 0)$, quindi l'integrale è 0.
- Lato destro, $(1, t)$ per $0 \le t \le 1$: $\mathbf{F} = (-t, 1)$ e $\boldsymbol{\gamma}' = (0, 1)$, quindi l'integrale è 1.
- Lato superiore, da $(1, 1)$ a $(0, 1)$, che è la curva inversa di $(t, 1)$ per $0 \le t \le 1$. Su $(t, 1)$, $\mathbf{F} = (-1, t)$ e la velocità è $(1, 0)$, quindi l'integrale è $-1$, e sul lato superiore è $+1$.
- Lato sinistro, da $(0, 1)$ a $(0, 0)$, la curva inversa di $(0, t)$. Su $(0, t)$, $\mathbf{F} = (-t, 0)$ e la velocità è $(0, 1)$, quindi l'integrale è 0.

La somma è 2, che è il doppio dell'area del quadrato. La @sec:li-winding e il capitolo successivo spiegano questo fatto.
:::

::: pitfall pit:li-not-reparametrization
Due curve con la stessa immagine non sono sempre riparametrizzazioni l'una dell'altra. La curva $(\cos t, \sin t)$ per $0 \le t \le 4\pi$ percorre due volte la circonferenza, e l'integrale di linea di $(-y, x)$ lungo di essa è $4\pi$, non $2\pi$. L'applicazione $t \mapsto 2t$ da $[0, 2\pi]$ a $[0, 4\pi]$ non rende uguali le due curve. La regola «l'integrale dipende solo dall'immagine e dal verso» vale per curve che percorrono una sola volta la loro immagine.
:::

::: check chk:li-reparametrization
1. Sia $\boldsymbol{\gamma}$ il segmento da $(0, 0)$ a $(1, 1)$ e sia $\mathbf{F}(x, y) = (y^2, x)$. Usa l'@ex:li-two-paths per trovare l'integrale di linea lungo il segmento da $(1, 1)$ a $(0, 0)$.
2. L'integrale di linea di $f(x, y) = x^2$ rispetto alla lunghezza d'arco lungo il segmento da $(1, 0)$ a $(0, 1)$ è lo stesso di quello lungo il segmento da $(0, 1)$ a $(1, 0)$?
3. Sia $\boldsymbol{\gamma}$ una curva chiusa. Un punto iniziale diverso sulla stessa curva chiusa, con lo stesso verso, dà lo stesso integrale di linea. Perché?
:::
