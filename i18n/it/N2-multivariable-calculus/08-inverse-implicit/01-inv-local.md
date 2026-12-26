---
title: Invertibilità locale
source: content/N2-multivariable-calculus/08-inverse-implicit/01-inv-local.md
source_hash: "28d9c31c"
translator: agent
reviewed_by: ""
---

Cominciamo dalle applicazioni lineari, dove la risposta è completa. Sia $T \colon \mathbb{R}^n \to \mathbb{R}^n$ lineare, con matrice $A$. Per il teorema della matrice invertibile di A1 (@thm:invertible-matrix), questi enunciati sono equivalenti: $T$ è iniettiva, $T$ è suriettiva, $A$ è invertibile, $\det A \ne 0$. Allora l'applicazione inversa è lineare, con matrice $A^{-1}$. Un'applicazione affine $\mathbf{x} \mapsto \mathbf{c} + A\mathbf{x}$ è invertibile nelle stesse condizioni, e la sua inversa è $\mathbf{y} \mapsto A^{-1}(\mathbf{y} - \mathbf{c})$.

Per un'applicazione lineare, la condizione è globale: se $A$ è invertibile, allora $T$ è una biiezione dell'intero spazio $\mathbb{R}^n$ su se stesso. Un'applicazione soltanto differenziabile è vicina a un'applicazione lineare in un punto, e possiamo aspettarci un'inversa solo vicino a quel punto. Questa sezione dà un nome a tale inversa locale e trova una condizione necessaria perché esista.

## Diffeomorfismi

L'inversa di un'applicazione differenziabile non è sempre differenziabile. La funzione $x \mapsto x^3$ è una biiezione di $\mathbb{R}$ su $\mathbb{R}$, e la sua inversa $y \mapsto y^{1/3}$ non ha derivata in $0$. Vogliamo inverse buone quanto l'applicazione stessa.

::: definition def:local-diffeomorphism (Diffeomorfismo locale)
Siano $V$ e $W$ insiemi aperti di $\mathbb{R}^n$. Un'applicazione $\mathbf{f} \colon V \to W$ è un diffeomorfismo di $V$ su $W$ quando $\mathbf{f}$ è una biiezione, $\mathbf{f}$ è di classe $C^1$, e l'applicazione inversa $\mathbf{f}^{-1} \colon W \to V$ è di classe $C^1$.

Sia $U \subseteq \mathbb{R}^n$ aperto, sia $\mathbf{f} \colon U \to \mathbb{R}^n$ di classe $C^1$, e sia $\mathbf{a} \in U$. L'applicazione $\mathbf{f}$ è un **diffeomorfismo locale** in $\mathbf{a}$ quando esistono insiemi aperti $V \subseteq U$ e $W$ con $\mathbf{a} \in V$ e $\mathbf{f}(\mathbf{a}) \in W$, tali che $\mathbf{f}$ ristretta a $V$ sia un diffeomorfismo di $V$ su $W$.
:::

::: lean def:local-diffeomorphism
:::

L'inversa di $\mathbf{f}$ ristretta a $V$ è un'inversa locale di $\mathbf{f}$ vicino a $\mathbf{a}$. Un'applicazione affine invertibile di $\mathbb{R}^n$ è un diffeomorfismo di $\mathbb{R}^n$ su se stessa, poiché sia l'applicazione sia la sua inversa hanno matrici jacobiane costanti. La funzione $x^3$ è una biiezione di classe $C^1$, ma non è un diffeomorfismo di $\mathbb{R}$ su $\mathbb{R}$, e non è un diffeomorfismo locale in $0$.

## Una condizione dalla regola della catena

Se $\mathbf{f}$ ha un'inversa differenziabile $\mathbf{g}$, allora $\mathbf{g} \circ \mathbf{f}$ è l'identità, e la regola della catena trasforma ciò in un'equazione per le matrici jacobiane. Questa è la regola $(f^{-1})'(f(a)) = 1/f'(a)$ di N1 (@thm:inverse-derivative), ora con le matrici.

::: proposition prop:inverse-derivative-rn (La derivata di un'inversa)
Siano $V$ e $W$ insiemi aperti di $\mathbb{R}^n$, e sia $\mathbf{f} \colon V \to W$ una biiezione con inversa $\mathbf{g} \colon W \to V$. Sia $\mathbf{a} \in V$ e $\mathbf{b} = \mathbf{f}(\mathbf{a})$. Se $\mathbf{f}$ è differenziabile in $\mathbf{a}$ e $\mathbf{g}$ è differenziabile in $\mathbf{b}$, allora la matrice $D\mathbf{f}(\mathbf{a})$ è invertibile, e
$$ D\mathbf{g}(\mathbf{b}) = D\mathbf{f}(\mathbf{a})^{-1} . $$ {#eq:inv-inverse-derivative}
:::

::: proof
Per ogni $\mathbf{x}$ in $V$ si ha $\mathbf{g}(\mathbf{f}(\mathbf{x})) = \mathbf{x}$. L'applicazione $\mathbf{f}$ è differenziabile in $\mathbf{a}$, e $\mathbf{g}$ è differenziabile in $\mathbf{f}(\mathbf{a})$, quindi la regola della catena (@thm:chain-rule-rn) dà $D\mathbf{g}(\mathbf{b}) \, D\mathbf{f}(\mathbf{a}) = I$, la matrice jacobiana dell'identità. Allo stesso modo $\mathbf{f}(\mathbf{g}(\mathbf{y})) = \mathbf{y}$ su $W$ dà $D\mathbf{f}(\mathbf{a}) \, D\mathbf{g}(\mathbf{b}) = I$. Dunque le due matrici quadrate sono inverse l'una dell'altra.
:::

::: lean prop:inverse-derivative-rn
:::

Quindi un'applicazione può avere un'inversa locale differenziabile vicino a $\mathbf{a}$ solo quando $\det D\mathbf{f}(\mathbf{a}) \ne 0$. Questo determinante è il determinante jacobiano del Capitolo 5. Per $x^3$ in $0$ la derivata è $0$, e l'inversa non può essere differenziabile in $0$. La proposizione non dice che la condizione sia sufficiente. Il teorema della funzione inversa della @sec:inv-inverse dice che lo è per applicazioni di classe $C^1$.

## Esempi nel piano

Gli esempi seguenti mostrano che cosa dice il determinante, e che cosa non dice.

::: example ex:inv-square-map (L'applicazione quadrato)
Sia $\mathbf{f}(x, y) = (x^2 - y^2, \ 2xy)$. Con $z = x + iy$ questa è l'applicazione $z \mapsto z^2$, poiché $(x + iy)^2 = x^2 - y^2 + 2ixy$. La sua matrice jacobiana e il suo determinante sono
$$ D\mathbf{f}(x, y) = \begin{bmatrix} 2x & -2y \\ 2y & 2x \end{bmatrix}, \qquad \det D\mathbf{f}(x, y) = 4(x^2 + y^2) . $$
Il determinante è zero solo nell'origine. Vicino a ogni altro punto, la @fig:inv-local-inverse mostra un'inversa locale. Un quadratino $V$ attorno a $\mathbf{a} = (1, 0.5)$ va in modo biunivoco su una regione curva $W$ attorno a $\mathbf{f}(\mathbf{a}) = (0.75, 1)$. Ma $\mathbf{f}(-x, -y) = \mathbf{f}(x, y)$, quindi il quadrato $-V$ va sulla stessa regione $W$. L'applicazione $\mathbf{f}$ non è iniettiva sul piano, e non ha inversa globale. Ha due inverse locali vicino a $(0.75, 1)$: le due radici quadrate di un numero complesso.
:::

::: figure fig:inv-local-inverse {fig=n2-local-inverse width=0.95}
L'applicazione quadrato $\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$. (a) Un quadratino $V$ attorno a $\mathbf{a} = (1, 0.5)$ e il quadratino opposto $-V$. (b) L'applicazione manda ciascuno di essi in modo biunivoco sulla stessa regione curva $W$ attorno a $\mathbf{f}(\mathbf{a}) = (0.75, 1)$. Quindi $\mathbf{f}$ ammette un'inversa locale vicino a $\mathbf{a}$, ma nessuna inversa sull'intero piano.
:::

L'applicazione polare $\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$ del Capitolo 5 (@def:polar-map) si comporta allo stesso modo. Il suo determinante jacobiano è $r > 0$, ma $\mathbf{P}(r, \theta + 2\pi) = \mathbf{P}(r, \theta)$, quindi non è iniettiva.

::: example ex:inv-fold (La piega)
Sia $\mathbf{f}(x, y) = (x^2, y)$. Il suo determinante jacobiano è $2x$, che è zero sulla retta $x = 0$. Vicino a un punto con $x > 0$, l'applicazione ha l'inversa locale $(u, v) \mapsto (\sqrt{u}, v)$, e vicino a un punto con $x < 0$ ha l'inversa locale $(u, v) \mapsto (-\sqrt{u}, v)$. Vicino a un punto $(0, b)$ della retta, non c'è inversa locale: ogni disco attorno a $(0, b)$ contiene i due punti $(\pm t, b)$ per $t > 0$ piccolo, e $\mathbf{f}$ manda entrambi in $(t^2, b)$. La @fig:inv-fold-map mostra come $\mathbf{f}$ piega il piano lungo la retta $x = 0$ sul semipiano $u \ge 0$.
:::

::: figure fig:inv-fold-map {fig=n2-fold-map width=0.9}
La piega $\mathbf{f}(x, y) = (x^2, y)$. (a) Il piano, con la retta $x = 0$ (tratteggiata) dove $\det D\mathbf{f} = 2x$ è zero. (b) L'immagine è il semipiano $u \ge 0$. Le rette $x = \pm\tfrac12$ vanno entrambe sulla retta $u = \tfrac14$, le rette $x = \pm 1$ vanno entrambe su $u = 1$, e la retta $x = 0$ va sul bordo $u = 0$.
:::

Un determinante nullo non significa sempre che non esista un'inversa locale. L'applicazione $(x, y) \mapsto (x^3, y)$ è una biiezione del piano, con inversa continua $(u, v) \mapsto (u^{1/3}, v)$, ma il suo determinante jacobiano $3x^2$ è zero sulla retta $x = 0$. Per la @prop:inverse-derivative-rn, l'inversa non è differenziabile nei punti di questa retta.

::: pitfall pit:inv-local-global
Un determinante jacobiano diverso da zero in ogni punto non rende un'applicazione iniettiva. L'applicazione quadrato senza l'origine, l'applicazione polare e l'applicazione $(x, y) \mapsto (e^x \cos y, e^x \sin y)$ dell'@exr:inv-exp-map sono diffeomorfismi locali in ogni punto dei loro domini, e nessuna di esse è iniettiva. Il determinante dà informazioni locali. Per dimostrare che un'applicazione è iniettiva su un insieme grande, serve un altro ragionamento, per esempio il calcolo esplicito dell'inversa, o il ragionamento sulla convessità dell'@exr:inv-global-lipschitz. In una variabile la situazione è diversa, come mostra l'@exr:inv-one-variable.
:::

::: check chk:inv-local
1. Trova i punti dove l'applicazione $\mathbf{f}(x, y) = (x + y, \ xy)$ ha determinante jacobiano zero. Dimostra che $\mathbf{f}(x, y) = \mathbf{f}(y, x)$, e spiega perché $\mathbf{f}$ non ha inversa locale vicino a un punto della retta $y = x$.
2. L'applicazione $\mathbf{f}$ è una biiezione di $V$ su $W$, è differenziabile in $\mathbf{a}$ con $D\mathbf{f}(\mathbf{a}) = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$, e la sua inversa $\mathbf{g}$ è differenziabile in $\mathbf{f}(\mathbf{a})$. Calcola $D\mathbf{g}(\mathbf{f}(\mathbf{a}))$.
:::
