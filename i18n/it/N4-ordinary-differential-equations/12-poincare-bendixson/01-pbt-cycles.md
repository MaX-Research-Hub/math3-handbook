---
title: Orbite periodiche e cicli limite
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/01-pbt-cycles.md
source_hash: "745f460b"
translator: agent
reviewed_by: ""
---

In questo capitolo $W$ è un insieme aperto in $\mathbb{R}^2$, $\mathbf{f} \colon W \to \mathbb{R}^2$ è di classe $C^1$ e studiamo il sistema autonomo
$$ \mathbf{x}' = \mathbf{f}(\mathbf{x}) $$ {#eq:pbt-system}
con il suo flusso $\varphi$ (@def:exu-flow). Il Capitolo 11 ha trovato orbite chiuse in famiglie, attorno ai centri dei sistemi conservativi e del sistema di Lotka-Volterra. Questa sezione incontra orbite chiuse di un altro tipo, che attraggono le orbite vicine.

## Orbite periodiche

::: definition def:pbt-periodic-orbit (Orbita periodica)
Una soluzione $\mathbf{x}$ dell'@eq:pbt-system è periodica se è definita su $\mathbb{R}$, non è costante, ed esiste un $T > 0$ tale che $\mathbf{x}(t + T) = \mathbf{x}(t)$ per ogni $t$. Il più piccolo $T$ con questa proprietà è il suo periodo, e la sua orbita è un'**orbita periodica**, o orbita chiusa.
:::

::: lean def:pbt-periodic-orbit
:::

Per l'@exr:exu-periodic, una soluzione non costante che passa per lo stesso punto in due istanti $t_1 < t_2$ è periodica, ed esiste un periodo minimo. Nella notazione del flusso, $\boldsymbol{\xi}$ appartiene a un'orbita periodica di periodo $T$ quando $\varphi_T(\boldsymbol{\xi}) = \boldsymbol{\xi}$ e $\varphi_t(\boldsymbol{\xi}) \ne \boldsymbol{\xi}$ per $0 < t < T$. In Mathlib questo è `Function.IsPeriodicPt` per l'applicazione $\varphi_T$. Un'orbita periodica $\Gamma$ è l'immagine di $[0, T]$, una curva chiusa semplice di classe $C^1$ la cui tangente $\mathbf{f}$ non si annulla mai. Per il @thm:phpl-orbit-encloses il suo interno contiene un equilibrio quando $\mathbf{f}$ è di classe $C^2$ e l'interno è contenuto in $W$.

Le orbite chiuse del Capitolo 11 si presentano in famiglie. Per il pendolo e il sistema di Lotka-Volterra ogni orbita chiusa è una curva di livello di un primo integrale, e le curve di livello vicine sono anch'esse orbite chiuse. Lo stesso vale per un centro lineare. Infatti un sistema lineare $\mathbf{x}' = A\mathbf{x}$ non può mai avere un'orbita chiusa isolata: se $\mathbf{x}(t)$ è periodica, lo è anche $c\,\mathbf{x}(t)$ per ogni $c > 0$.

::: definition def:pbt-limit-cycle (Ciclo limite)
Un'orbita periodica $\Gamma$ è un **ciclo limite** se un intorno di $\Gamma$ non contiene altre orbite periodiche. È *attrattivo* se ha un intorno $U$ tale che $\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \Gamma) \to 0$ per $t \to \infty$ per ogni $\boldsymbol{\xi} \in U$, e *repulsivo* se la stessa proprietà vale per $t \to -\infty$.
:::

::: lean def:pbt-limit-cycle
:::

## Un ciclo limite in coordinate polari

I cicli limite più semplici provengono da sistemi facili da scrivere in coordinate polari $x = r \cos \theta$, $y = r \sin \theta$. Derivando $r^2 = x^2 + y^2$ e $\tan \theta = y / x$ lungo una soluzione con $r > 0$ si ottiene
$$ r r' = x x' + y y' , \qquad r^2 \theta' = x y' - y x' . $$ {#eq:pbt-polar-rules}

::: example ex:pbt-polar (Una circonferenza che attrae)
Consideriamo
$$ x' = x (1 - x^2 - y^2) - y , \qquad y' = y (1 - x^2 - y^2) + x . $$ {#eq:pbt-polar}
Per l'@eq:pbt-polar-rules, $r r' = r^2 (1 - r^2)$ e $r^2 \theta' = r^2$, quindi per $r > 0$
$$ r' = r (1 - r^2) , \qquad \theta' = 1 . $$
Le due equazioni sono disaccoppiate. L'angolo ruota con velocità $1$, e $r$ soddisfa un'equazione logistica in $u = r^2$: $u' = 2u(1 - u)$, con soluzione
$$ r(t) = \big( 1 + (r_0^{-2} - 1) e^{-2t} \big)^{-1/2} , \qquad r(0) = r_0 > 0 . $$ {#eq:pbt-polar-solution}
Per $r_0 = 1$ questa è la soluzione periodica $(\cos(t + \theta_0), \sin(t + \theta_0))$ sulla circonferenza goniometrica $\Gamma$, di periodo $2\pi$. Per $0 < r_0 < 1$ il raggio cresce fino a $1$, e per $r_0 > 1$ decresce fino a $1$. Quindi ogni orbita diversa dall'equilibrio $\mathbf{0}$ va a spirale verso $\Gamma$, come mostra la @fig:pbt-polar. L'unica orbita periodica è $\Gamma$, poiché un'orbita periodica ha un raggio periodico, e il raggio è monotono su ogni orbita diversa da $\Gamma$. Quindi $\Gamma$ è un ciclo limite attrattivo.
:::

::: figure fig:pbt-polar {fig=n4-pbt-polar panels=2 width=1.0}
Il sistema @eq:pbt-polar. (a) Due orbite vanno a spirale verso la circonferenza goniometrica (in colore), una vicino all'origine e una dall'esterno. (b) Il raggio $r(t)$ dell'@eq:pbt-polar-solution per alcuni raggi iniziali: cresce o decresce fino a $1$.
:::

Lo stesso ragionamento vale per $r' = r\,h(r)$, $\theta' = 1$ con una qualsiasi funzione $h$ di classe $C^1$. Ogni zero $\rho > 0$ di $h$ dà un'orbita periodica, la circonferenza $r = \rho$. È attrattiva quando $h$ cambia segno da $+$ a $-$ in $\rho$, e repulsiva quando $h$ cambia segno da $-$ a $+$. Quando $h$ non cambia segno, l'orbita è attrattiva da un lato e repulsiva dall'altro. Per esempio $r' = r(1 - r)(2 - r)$ ha una circonferenza repulsiva in $r = 1$ e una attrattiva in $r = 2$.

Il Capitolo 10 ha incontrato il ciclo limite di $x_1' = x_2$, $x_2' = -x_1 + x_2(1 - x_1^2 - x_2^2)$ tramite il principio di LaSalle (@ex:lyap-lasalle-circle), e il Capitolo 9 ha trovato piccoli cicli limite che nascono quando un fuoco perde la stabilità (@thm:lzn-hopf). In tutti questi esempi il ciclo è una circonferenza, o ci somiglia molto, e lo si conosce in anticipo. Per l'equazione di van der Pol non è così.

## L'oscillatore di van der Pol

Sia $\mu > 0$. L'**equazione di van der Pol** $x'' - \mu (1 - x^2) x' + x = 0$ è il sistema
$$ x' = y , \qquad y' = -x + \mu (1 - x^2) y , $$ {#eq:pbt-van-der-pol}
che il Capitolo 11 ha incontrato come l'@eq:phpl-van-der-pol. Il suo unico equilibrio è $\mathbf{0}$, dove la matrice jacobiana $\begin{pmatrix} 0 & 1 \\ -1 & \mu \end{pmatrix}$ ha traccia $\mu > 0$ e determinante $1$. Entrambi gli autovalori hanno parte reale positiva, quindi $\mathbf{0}$ è repulsivo (@prop:lzn-repelling): un fuoco instabile per $\mu < 2$ e un nodo instabile per $\mu \ge 2$.

L'energia $E = \frac12 (x^2 + y^2)$ dell'oscillatore non smorzato spiega il resto. Lungo le soluzioni
$$ \frac{d E}{dt} = x y + y \big( -x + \mu (1 - x^2) y \big) = \mu (1 - x^2) y^2 . $$
Nella striscia $|x| < 1$ l'attrito immette energia, fuori la toglie. Un'orbita piccola passa la maggior parte del tempo nella striscia e cresce; un'orbita grande passa la maggior parte del tempo fuori dalla striscia e si riduce. Tra le due ci si aspetta un'orbita chiusa su cui il guadagno e la perdita si compensano in un giro. La @fig:pbt-opening la mostra per $\mu = 1$. La @sec:pbt-trapping dimostra che esiste per ogni $\mu > 0$ (@prop:pbt-van-der-pol), e la @sec:pbt-poincare-map afferma che è unica e attrae tutte le altre orbite tranne $\mathbf{0}$.

Per $\mu$ piccolo il ciclo è vicino alla circonferenza di raggio $2$, e il suo periodo è vicino a $2\pi$. Un semplice bilanciamento spiega il perché. Sulla circonferenza $x = R \cos t$, $y = -R \sin t$ l'energia guadagnata in un giro è
$$ \int_0^{2\pi} \mu (1 - R^2 \cos^2 t) R^2 \sin^2 t \, dt = \mu \pi R^2 \Big( 1 - \frac{R^2}{4} \Big) , $$
che si annulla per $R = 2$. I numeri confermano: il ciclo raggiunge $|x| = 2.0001$ per $\mu = 0.1$ e $|x| = 2.009$ per $\mu = 1$. Per $\mu$ grande il ciclo cambia forma, come mostra la @sec:pbt-poincare-map.

::: check chk:pbt-cycles
1. Trova le orbite periodiche di $r' = r (r^2 - 1)(4 - r^2)$, $\theta' = 1$, e di' quali sono attrattive.
2. Perché un sistema lineare $\mathbf{x}' = A\mathbf{x}$ non può avere un ciclo limite?
3. Per il sistema di van der Pol con $\mu = 1$, l'energia $E$ cresce o decresce nel punto $(2, 1)$?
:::
