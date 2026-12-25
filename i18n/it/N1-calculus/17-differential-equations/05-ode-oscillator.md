---
title: L'equazione della molla
source: content/N1-calculus/17-differential-equations/05-ode-oscillator.md
source_hash: "d3710d24"
translator: agent
reviewed_by: ""
---

Una massa $m$ è appesa a una molla. Sia $y(x)$ la sua distanza dalla posizione di quiete al tempo $x$. La molla la riporta indietro con la forza $-\kappa y$, dove $\kappa > 0$ misura la rigidità della molla, quindi la legge di Newton dà $m y'' = -\kappa y$. Con unità in cui $m = \kappa = 1$ questa diventa
$$ y'' + y = 0 . $$ {#eq:ode-oscillator}
Questa equazione ha ordine 2. Una soluzione richiede due numeri iniziali, la posizione $y(0)$ e la velocità $y'(0)$. Per il @thm:sin-cos-derivatives, $\sin'' = -\sin$ e $\cos'' = -\cos$, quindi $a \cos x + b \sin x$ risolve l'@eq:ode-oscillator per tutti i numeri reali $a$ e $b$. Non esistono altre soluzioni.

::: theorem thm:sin-cos-ode (Le soluzioni di y'' + y = 0)
Sia $y : \mathbb{R} \to \mathbb{R}$ due volte derivabile con $y'' + y = 0$ su $\mathbb{R}$. Allora
$$ y(x) = a \cos x + b \sin x, \qquad a = y(0), \quad b = y'(0) . $$
Quindi, assegnati $y(0)$ e $y'(0)$, l'equazione ha esattamente una soluzione su $\mathbb{R}$.
:::

::: proof
Sia $z = y - a \cos - b \sin$. Allora $z'' + z = 0$, $z(0) = y(0) - a = 0$ e $z'(0) = y'(0) - b = 0$. Sia $E = z^2 + (z')^2$. Allora
$$ E' = 2 z z' + 2 z' z'' = 2 z' (z + z'') = 0 , $$
quindi $E$ è costante per la @prop:zero-derivative-constant, e $E = E(0) = 0$. Una somma di due quadrati è 0 solo se entrambi sono 0, quindi $z = 0$ e $y = a \cos + b \sin$.
:::

::: lean thm:sin-cos-ode
:::

La funzione $E$ della dimostrazione è l'energia della molla. Per ogni soluzione $y$ la somma $y^2 + (y')^2$ è costante: l'energia nella molla più l'energia del moto non cambia. Quindi il punto $(y(x), y'(x))$ si muove su una circonferenza centrata nell'origine, come mostra la @fig:ode-harmonic-oscillator.

::: figure fig:ode-harmonic-oscillator {fig=n1-harmonic-oscillator width=0.5}
Soluzioni di $y'' + y = 0$ nel piano con coordinate $(y, y')$. Ogni soluzione percorre in senso orario una circonferenza centrata nell'origine, di raggio $\sqrt{a^2 + b^2}$, e compie un giro completo nell'intervallo di tempo $2\pi$. I punti contrassegnati mostrano la soluzione con $y(0) = 1$, $y'(0) = 0$ (cioè $\cos$) nei tempi $x = k\pi/4$.
:::

Il teorema fornisce una terza descrizione del seno e del coseno, dopo le serie e la circonferenza del Capitolo 16. Il seno è l'unica funzione con $y'' = -y$, $y(0) = 0$ e $y'(0) = 1$, e il coseno è l'unica con $y'' = -y$, $y(0) = 1$ e $y'(0) = 0$. L'unicità dimostra anche identità. Fissa $c$ e poni $y(x) = \sin(x + c)$. Allora $y'' + y = 0$, $y(0) = \sin c$ e $y'(0) = \cos c$, quindi per il @thm:sin-cos-ode
$$ \sin(x + c) = \sin c \cos x + \cos c \sin x . $$
Questa è la formula di addizione della @prop:elem-addition, con una nuova dimostrazione.

Ogni soluzione si può scrivere nella forma $a \cos x + b \sin x = R \cos(x - \varphi)$, dove $R = \sqrt{a^2 + b^2}$ è l'ampiezza e la fase $\varphi$ soddisfa $\cos \varphi = a/R$, $\sin \varphi = b/R$. La formula di addizione per il coseno lo mostra. Tutte le soluzioni hanno periodo $2\pi$. Per una molla con massa $m$ e rigidità $\kappa$, le soluzioni di $my'' + \kappa y = 0$ sono $a\cos \omega x + b \sin \omega x$ con $\omega = \sqrt{\kappa/m}$ (@exr:ode-oscillator), quindi il periodo è $2\pi\sqrt{m/\kappa}$. Una massa più grande oscilla più lentamente, e una molla più rigida più rapidamente.

::: check chk:ode-oscillator
1. Risolvi $y'' + y = 0$ con $y(0) = 2$, $y'(0) = -1$.
2. Scrivi $\cos x + \sin x$ nella forma $R \cos(x - \varphi)$.
3. Dimostra che $\sin 2x$ non risolve $y'' + y = 0$. Quale equazione della forma $y'' + cy = 0$ risolve?
:::
