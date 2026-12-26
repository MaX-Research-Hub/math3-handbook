---
title: Riparametrizzazione per lunghezza d'arco
source: content/N2-multivariable-calculus/03-curves/03-cur-arc-parameter.md
source_hash: "5f2b0a78"
translator: agent
reviewed_by: ""
---

Una strada ha una forma che non dipende da quanto velocemente ci si muove lungo di essa. Una curva parametrizzata ha invece una velocità. In questa sezione separiamo le due cose: cambiamo il parametro in modo che la velocità scalare sia 1, e il parametro diventa la distanza lungo la curva.

::: definition def:reparametrization (Riparametrizzazione)
Sia $\boldsymbol{\gamma} \colon I \to \mathbb{R}^n$ una curva di classe $C^1$ e sia $\varphi \colon J \to I$ una biiezione tra intervalli, di classe $C^1$, con $\varphi'(u) \ne 0$ per ogni $u \in J$. La curva $\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi \colon J \to \mathbb{R}^n$ è una **riparametrizzazione** di $\boldsymbol{\gamma}$. Essa mantiene l'orientamento se $\varphi' > 0$ e lo inverte se $\varphi' < 0$.
:::

::: lean def:reparametrization
:::

Le due curve hanno la stessa immagine. Per la regola della catena, la velocità di $\boldsymbol{\delta}$ è $\boldsymbol{\delta}'(u) = \varphi'(u) \, \boldsymbol{\gamma}'(\varphi(u))$, un multiplo della velocità di $\boldsymbol{\gamma}$ nello stesso punto. Quindi la retta tangente non cambia, e una riparametrizzazione di una curva regolare è regolare. Poiché $\varphi'$ è continua e non è mai nulla, essa ha un segno costante su $J$ per il teorema dei valori intermedi.

::: proposition prop:cur-length-invariant (La lunghezza non dipende dal parametro)
Una riparametrizzazione $\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$ di una curva $\boldsymbol{\gamma}$ di classe $C^1$ su un intervallo chiuso ha la stessa lunghezza di $\boldsymbol{\gamma}$.
:::

::: proof
Sia $\varphi \colon [c, d] \to [a, b]$ un'applicazione che mantiene l'orientamento, quindi $\varphi' > 0$, $\varphi(c) = a$ e $\varphi(d) = b$. Per il @thm:arc-length-integral e la regola di sostituzione di N1 (@thm:substitution),
$$ L(\boldsymbol{\delta}) = \int_c^d \lVert \boldsymbol{\gamma}'(\varphi(u)) \rVert \, \varphi'(u) \, du = \int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt = L(\boldsymbol{\gamma}) . $$
Se $\varphi' < 0$ allora $|\varphi'| = -\varphi'$, gli estremi si scambiano di posto, e lo stesso calcolo dà lo stesso risultato.
:::

::: lean prop:cur-length-invariant
:::

## La funzione lunghezza d'arco

Sia $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ una curva regolare. La sua **funzione lunghezza d'arco** misura la distanza lungo la curva a partire dal punto iniziale:
$$ s(t) = \int_a^t \lVert \boldsymbol{\gamma}'(u) \rVert \, du , \qquad a \le t \le b . $$ {#eq:cur-arc-length-function}
Per il @thm:arc-length-integral, $s(t)$ è la lunghezza di $\boldsymbol{\gamma}$ su $[a, t]$. Il primo teorema fondamentale di N1 (@thm:ftc-first) dà $s'(t) = \lVert \boldsymbol{\gamma}'(t) \rVert$, che è positiva poiché la curva è regolare. Quindi $s$ cresce da $s(a) = 0$ fino a $s(b) = L$, la lunghezza della curva.

::: definition def:unit-speed (Velocità unitaria)
Una curva $\boldsymbol{\beta}$ di classe $C^1$ ha **velocità unitaria**, o è parametrizzata per lunghezza d'arco, se $\lVert \boldsymbol{\beta}'(s) \rVert = 1$ per ogni $s$.
:::

::: lean def:unit-speed
:::

Per una curva a velocità unitaria su $[0, L]$, la lunghezza del pezzo da $s_0$ a $s_1$ è $\int_{s_0}^{s_1} 1 \, ds = s_1 - s_0$. Il parametro è quindi la distanza lungo la curva, come i chilometri lungo una strada.

::: theorem thm:arc-length-parametrization (Riparametrizzazione per lunghezza d'arco) {lean="none: the proof needs a C^1 inverse of the arc length function, and it is long"}
Sia $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ una curva regolare di lunghezza $L$, e sia $s$ la sua funzione lunghezza d'arco. Allora $s$ è una biiezione da $[a, b]$ a $[0, L]$ con inversa $t = s^{-1}$ di classe $C^1$, e la riparametrizzazione
$$ \boldsymbol{\beta}(\sigma) = \boldsymbol{\gamma}(t(\sigma)) , \qquad 0 \le \sigma \le L , $$
ha velocità unitaria.
:::

::: proof
La funzione $s$ è continua e crescente, poiché $s' > 0$, quindi è una biiezione da $[a, b]$ su $[0, L]$. Per il teorema sulla funzione inversa (@thm:inverse-derivative), la sua inversa $t$ è derivabile con
$$ t'(\sigma) = \frac{1}{s'(t(\sigma))} = \frac{1}{\lVert \boldsymbol{\gamma}'(t(\sigma)) \rVert} , $$
che è continua come composizione di funzioni continue. Quindi $t$ è di classe $C^1$ e $t' > 0$, e $\boldsymbol{\beta}$ è una riparametrizzazione che mantiene l'orientamento. Per la regola della catena,
$$ \lVert \boldsymbol{\beta}'(\sigma) \rVert = \lVert \boldsymbol{\gamma}'(t(\sigma)) \rVert \, t'(\sigma) = 1 . $$
:::

Il nuovo parametro $\sigma$ è $s(t)$, la distanza dal punto iniziale lungo la curva, e d'ora in poi scriviamo $s$ anche per esso. Una curva regolare ha una parametrizzazione per lunghezza d'arco per ogni scelta del punto iniziale e dell'orientamento: l'@exr:cur-unit-speed-unique mostra che due parametrizzazioni a velocità unitaria della stessa curva differiscono per $s \mapsto \pm s + c$.

::: example ex:cur-arc-length-examples (Curve per lunghezza d'arco)
1. La circonferenza $(r\cos t, r\sin t)$ ha velocità scalare $r$, quindi $s = rt$ e $\boldsymbol{\beta}(s) = (r\cos(s/r), r\sin(s/r))$.
2. L'elica $(r\cos t, r\sin t, ct)$ ha velocità scalare $w = \sqrt{r^2 + c^2}$, quindi $s = wt$ e $\boldsymbol{\beta}(s) = \big( r\cos(s/w), \, r\sin(s/w), \, cs/w \big)$.
3. La spirale $\boldsymbol{\gamma}(t) = (e^t\cos t, e^t\sin t)$ ha velocità scalare $\sqrt{2} \, e^t$, quindi $s(t) = \sqrt{2}(e^t - 1)$ da $t = 0$. L'inversa è $t = \ln(1 + s/\sqrt{2})$, e $\boldsymbol{\beta}(s) = (1 + s/\sqrt{2}) \big( \cos\ln(1 + s/\sqrt{2}), \, \sin\ln(1 + s/\sqrt{2}) \big)$.
:::

::: pitfall pit:cur-arc-length-explicit (Il parametro di lunghezza d'arco è raramente esplicito)
Per la parabola $(t, t^2)$ la funzione lunghezza d'arco è $s(t) = \tfrac{1}{2} t\sqrt{1 + 4t^2} + \tfrac{1}{4}\ln\big(2t + \sqrt{1 + 4t^2}\big)$, e nessuna formula di funzioni elementari la inverte. Per l'ellisse la funzione $s$ stessa non è elementare. Quindi negli esempi calcoliamo con il parametro dato, e usiamo il parametro di lunghezza d'arco nelle definizioni e nelle dimostrazioni. La sezione successiva definisce la curvatura con il parametro di lunghezza d'arco e poi dà formule per un parametro qualsiasi.
:::

::: remark rem:cur-regular-needed (Perché la curva deve essere regolare)
La curva $\boldsymbol{\gamma}(t) = (t^3, t^3)$ su $[-1, 1]$ percorre un segmento della diagonale, e la sua velocità $(3t^2, 3t^2)$ è $\mathbf{0}$ in $t = 0$. La sua funzione lunghezza d'arco da $t = 0$ è $s = \sqrt{2} \, t^3$, quindi $t = (s/\sqrt{2})^{1/3}$, che non è derivabile in $s = 0$. La parametrizzazione a velocità unitaria $(s/\sqrt{2}, s/\sqrt{2})$ esiste comunque qui, ma non è una riparametrizzazione nel senso della @def:reparametrization. Per la cicloide, che si ferma nelle sue cuspidi, il versore tangente salta in tali punti, e nessuna parametrizzazione a velocità unitaria di classe $C^1$ esiste vicino a una cuspide.
:::

::: check chk:cur-arc-parameter
1. Trova la funzione lunghezza d'arco della curva $(3\cos t, 3\sin t, 4t)$ da $t = 0$ e la sua parametrizzazione per lunghezza d'arco.
2. La curva $\boldsymbol{\gamma}(t) = (\cos t^2, \sin t^2)$, $t \ge 0$, è una riparametrizzazione della circonferenza $(\cos u, \sin u)$, $u \ge 0$? È regolare?
:::
