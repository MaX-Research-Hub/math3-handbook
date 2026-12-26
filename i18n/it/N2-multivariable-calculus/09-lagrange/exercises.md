---
title: Esercizi
source: content/N2-multivariable-calculus/09-lagrange/exercises.md
source_hash: "ed19f425"
translator: agent
reviewed_by: ""
---

::: exercise exr:lag-practice {level=1}
Usa il metodo della @sec:lag-theorem per trovare il valore massimo e il valore minimo, e i punti in cui vengono assunti.

1. $f(x, y) = x^2 y$ sulla circonferenza $x^2 + y^2 = 3$.
2. $f(x, y, z) = x - 2y + 2z$ sulla sfera $x^2 + y^2 + z^2 = 9$.
3. $f(x, y) = x^2 + y^2$ sulla curva $x^4 + y^4 = 1$. Confronta con l'@ex:lag-quartic.
:::

::: exercise exr:lag-ellipse-distance {level=1}
La curva $x^2 + xy + y^2 = 3$ è un'ellisse. Trova i suoi punti più vicini all'origine e più lontani da essa, e le due distanze.
:::

::: exercise exr:lag-can {level=1}
Una lattina chiusa è un cilindro di raggio $r$ e altezza $h$, con un coperchio e un fondo. Il suo volume è un numero fisso $V$. Dimostra che l'area della sua superficie è minima quando $h = 2r$, cioè quando l'altezza è uguale al diametro. Prima mostra che un'area minima esiste.
:::

::: exercise exr:lag-two-constraints-practice {level=1}
Trova gli estremi di $f(x, y, z) = x + 2y$ sulla curva in cui il piano $x + y + z = 1$ interseca il cilindro $y^2 + z^2 = 4$.
:::

::: exercise exr:lag-weighted-am-gm {level=2}
Siano $w_1, \dots, w_n$ numeri positivi con $w_1 + \dots + w_n = 1$. Dimostra che per tutti i numeri positivi $x_1, \dots, x_n$,
$$ x_1^{w_1} x_2^{w_2} \cdots x_n^{w_n} \le w_1 x_1 + w_2 x_2 + \dots + w_n x_n , $$
con uguaglianza solo quando tutti gli $x_i$ sono uguali. Segui la dimostrazione della @prop:lag-am-gm. Il caso $w_i = 1/n$ è quella proposizione.
:::

::: exercise exr:lag-plane-distance {level=2}
Sia $\mathbf{a} \ne \mathbf{0}$ in $\mathbb{R}^n$, sia $b$ un numero e sia $\mathbf{p}$ un punto. Usa un moltiplicatore per trovare il punto dell'iperpiano $\mathbf{a} \cdot \mathbf{x} = b$ più vicino a $\mathbf{p}$, e mostra che la distanza è $|\mathbf{a} \cdot \mathbf{p} - b| / \lVert \mathbf{a} \rVert$. Confronta con la @prop:rn-distance-hyperplane.
:::

::: exercise exr:lag-snell {level=2}
La luce va dal punto $A = (0, a)$ sopra la retta $y = 0$ al punto $B = (d, -b)$ sotto di essa, con $a, b, d > 0$. La sua velocità è $v_1$ sopra la retta e $v_2$ sotto di essa, ed essa segue il percorso di tempo minimo, rettilineo su ciascun lato. Siano $\theta_1$ e $\theta_2$ gli angoli che i due tratti rettilinei formano con la verticale.

1. Scrivi il tempo $T$ come funzione di $\theta_1$ e $\theta_2$, e scrivi la condizione perché il percorso termini in $B$ come vincolo su $\theta_1$ e $\theta_2$.
2. Mostra con un moltiplicatore che al tempo minimo $\sin\theta_1 / v_1 = \sin\theta_2 / v_2$. Questa è la legge di rifrazione di Snell.
:::

::: exercise exr:lag-entropy {level=2}
Per $p_1, \dots, p_n > 0$ con $p_1 + \dots + p_n = 1$, l'entropia è $H(\mathbf{p}) = -\sum_{i} p_i \ln p_i$.

1. Mostra che l'unico punto in cui $\nabla H = \lambda \nabla g$, con $g = p_1 + \dots + p_n$, è $p_1 = \dots = p_n = 1/n$, e trova $H$ in quel punto.
2. Estendi $H$ all'insieme chiuso dove tutti i $p_i \ge 0$ ponendo $0 \ln 0 = 0$, e mostra che è continua anche lì. Dimostra per induzione su $n$ che il suo valore massimo è $\ln n$. Per il passo induttivo, mostra che il valore massimo non è raggiunto in un punto con qualche $p_i = 0$.
:::

::: exercise exr:lag-multiplier-rate {level=2}
Per ogni problema, trova il valore massimo $M(c)$ come funzione di $c > 0$, trova il moltiplicatore $\lambda(c)$ nel punto di massimo, e verifica la @prop:lag-multiplier-rate, cioè $M'(c) = \lambda(c)$.

1. $f(x, y) = x + y$ sulla circonferenza $x^2 + y^2 = c$.
2. $f(x, y) = xy$ sulla retta $x + y = c$, con $x, y > 0$.
:::

::: exercise exr:lag-disc-practice {level=2}
Trova il valore massimo e il valore minimo di $f(x, y) = x^2 - y^2 + y$ sul disco unitario chiuso. Indica il moltiplicatore in ogni punto del bordo che soddisfa le equazioni, e controlla i segni con la @prop:lag-boundary-sign. Che tipo di punto è il punto critico all'interno?
:::

::: exercise exr:lag-second-eigenvalue {level=3}
Sia $A$ una matrice reale simmetrica $n \times n$ e sia $Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$. Sia $\mathbf{v}_1$ un versore in cui $Q$ assume il suo valore massimo $\lambda_1$ sulla sfera unitaria, come nella @prop:rayleigh-quotient-extremum.

1. Mostra che $Q$ ha un valore massimo $\lambda_2$ sull'insieme $\{\lVert \mathbf{x} \rVert = 1, \ \mathbf{x} \cdot \mathbf{v}_1 = 0\}$, e che i due vincoli hanno gradienti indipendenti lì.
2. Sia $\mathbf{u}$ un punto in cui $\lambda_2$ è raggiunto. Mostra che $A\mathbf{u} = \lambda_2 \mathbf{u}$. Usa $\mathbf{v}_1 \cdot A\mathbf{u} = A\mathbf{v}_1 \cdot \mathbf{u}$.
3. Trova $\lambda_1$, $\mathbf{v}_1$, $\lambda_2$ e $\mathbf{u}$ per
$$ A = \begin{pmatrix} 4 & 1 & 0 \\ 1 & 4 & 0 \\ 0 & 0 & 2 \end{pmatrix} . $$
:::

::: exercise exr:lag-degenerate {level=3}
Siano $f(x, y) = x^2 + y^2$ e $g(x, y) = (x - 1)^3 - y^2$.

1. Mostra che il valore minimo di $f$ sulla curva $g = 0$ è 1, nel punto $(1, 0)$.
2. Mostra che il sistema $\nabla f = \lambda \nabla g$, $g = 0$ non ha alcuna soluzione.
3. Mostra che in $(1, 0)$ esistono numeri $\mu$ e $\lambda$, non entrambi nulli, tali che $\mu \nabla f = \lambda \nabla g$. Dimostra che questa regola più debole vale in ogni estremo locale di $f$ su $\{g = c\}$, per funzioni $f$ e $g$ di classe $C^1$ su un insieme aperto di $\mathbb{R}^n$, sia dove $\nabla g$ è nullo sia dove non lo è.
:::

::: exercise exr:lag-lean {level=3 lean=true}
Mathlib enuncia la regola di Lagrange nella forma debole dell'@exr:lag-degenerate. Per un vincolo è `IsLocalExtrOn.exists_multipliers_of_hasStrictFDerivAt_1d`. Supponi che `f` abbia un estremo locale in `a` sull'insieme `{x | g x = g a}`, e che `f` e `g` abbiano le derivate `f'` e `g'` in `a`. Allora esistono numeri `μ` e `ν`, non entrambi nulli, con `μ • g' + ν • f' = 0`. Qui `f'` e `g'` sono applicazioni lineari dallo spazio `E` a `ℝ`, non gradienti, e `HasStrictFDerivAt` è una forma forte di differenziabilità che ogni funzione di classe $C^1$ possiede. Dimostra in Lean la forma del @thm:lagrange-one-constraint: se inoltre `g' ≠ 0`, allora `f' = c • g'` per un qualche numero reale `c`.
:::

::: lean exr:lag-lean
:::

::: exercise exr:lag-second-order {level=3}
Siano $f$ e $g$ di classe $C^2$ su un insieme aperto di $\mathbb{R}^n$, sia $\mathbf{a}$ un punto con $g(\mathbf{a}) = c$ e $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$, e sia $L = f - \lambda (g - c)$.

1. Sia $\boldsymbol{\gamma}$ una curva di classe $C^2$ a valori in $\{g = c\}$, con $\boldsymbol{\gamma}(0) = \mathbf{a}$ e $\boldsymbol{\gamma}'(0) = \mathbf{v}$. Mostra che
$$ \frac{d^2}{dt^2} f(\boldsymbol{\gamma}(t)) \Big|_{t=0} = \mathbf{v} \cdot H_L(\mathbf{a}) \, \mathbf{v} , $$
dove $H_L$ è la matrice hessiana (@def:hessian) di $L$ come funzione di $\mathbf{x}$, con $\lambda$ fissato. Deriva due volte anche $g(\boldsymbol{\gamma}(t)) = c$.
2. Concludi che se $\mathbf{v} \cdot H_L(\mathbf{a}) \mathbf{v} < 0$, allora $f(\boldsymbol{\gamma}(t))$ ha un massimo locale stretto in $t = 0$.
3. Verifica il punto 1 per $f = xy$ e $g = x^2 + y^2 = 2$ in $(1, 1)$, con $\boldsymbol{\gamma}(t) = \big(\sqrt2 \cos(\pi/4 + t), \sqrt2 \sin(\pi/4 + t)\big)$.
:::

::: exercise exr:lag-isoperimetric-polygon {level=4 source=heath1921}
Zenodoro, un geometra greco del II secolo a.C., dimostrò che tra i poligoni con $n$ lati e un dato perímetro, quello regolare ha la più grande area. La sua opera è perduta, ma Teone di Alessandria e Pappo ne conservarono il contenuto. Questo esercizio dimostra due casi con i moltiplicatori. Sia $n \ge 3$.

1. Un poligono inscritto nella circonferenza unitaria che contiene il centro ha angoli centrali $\theta_1, \dots, \theta_n$ in $[0, \pi]$ con $\theta_1 + \dots + \theta_n = 2\pi$, e la sua area è $A = \tfrac12 \sum_i \sin\theta_i$. Dimostra che $A$ ha un valore massimo su questo insieme di angoli, che tale valore non è raggiunto in un punto con qualche $\theta_i = 0$ o $\theta_i = \pi$, e che lì tutti i $\theta_i$ sono uguali. Dunque l'$n$-agono regolare ha la massima area, $\tfrac{n}{2} \sin(2\pi/n)$.
2. Un poligono con una circonferenza inscritta di raggio $r$ ha area $A = r^2 \sum_i \tan\alpha_i$ e perimetro $p = 2r \sum_i \tan\alpha_i$. Qui $\alpha_i$ è la metà dell'angolo al centro che l'$i$-esimo lato sottende, quindi $0 < \alpha_i < \pi/2$ e $\alpha_1 + \dots + \alpha_n = \pi$. Dimostra che $A = p^2 / (4 \sum_i \tan\alpha_i)$.
3. Dimostra che $F(\boldsymbol{\alpha}) = \sum_i \tan\alpha_i$ ha un valore minimo su questo insieme, in un punto con tutti gli $\alpha_i > 0$, e che allora tutti gli $\alpha_i$ sono uguali. Concludi che $A \le p^2 / (4n \tan(\pi/n))$, con uguaglianza solo per l'$n$-agono regolare.
4. Dimostra che $n \tan(\pi/n) > \pi$, così che ogni poligono di questo tipo ha area minore del cerchio con lo stesso perimetro, e che la maggiorazione tende all'area $p^2/(4\pi)$ di quel cerchio quando $n \to \infty$.
:::
