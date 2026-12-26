---
title: Estremi su una curva
source: content/N2-multivariable-calculus/09-lagrange/01-lag-curve.md
source_hash: "aea8a36b"
translator: agent
reviewed_by: ""
---

Nel Capitolo 7 abbiamo trovato il valore massimo e il valore minimo di una funzione su un insieme aperto. Lì ogni punto ha attorno a sé una palla contenuta nell'insieme, e da un punto di estremo ci si può muovere in ogni direzione, quindi il gradiente è nullo. Molti problemi invece obbligano i punti a stare su una curva o su una superficie: la lattina più economica a un dato volume, il punto di un'orbita più vicino al sole, il reddito massimo a un dato budget. L'insieme dei punti ammissibili allora non ha punti interni, e nel punto ottimale il gradiente non è per forza nullo.

::: definition def:constrained-extremum (Estremo vincolato)
Sia $S$ un sottoinsieme di $\mathbb{R}^n$, sia $f$ una funzione reale definita su un insieme che contiene $S$, e sia $\mathbf{a}$ un punto di $S$. Allora $f$ ha un massimo locale su $S$ in $\mathbf{a}$ se esiste un $r > 0$ tale che $f(\mathbf{x}) \le f(\mathbf{a})$ per ogni $\mathbf{x}$ in $S \cap B(\mathbf{a}, r)$. Un minimo locale su $S$ ha invece $f(\mathbf{x}) \ge f(\mathbf{a})$. Entrambi sono **estremi vincolati**. Quando $S$ è l'insieme $\{\mathbf{x} : g(\mathbf{x}) = c\}$, chiamiamo $g(\mathbf{x}) = c$ il vincolo.
:::

::: lean def:constrained-extremum
:::

Le parole locale e globale mantengono il loro significato del Capitolo 7. Un massimo globale su $S$ ha $f(\mathbf{x}) \le f(\mathbf{a})$ per ogni $\mathbf{x}$ in $S$, ed è anche un massimo locale su $S$.

## Quando la curva ha una parametrizzazione

Troviamo i valori estremi di $f(x, y) = xy$ sulla circonferenza $x^2 + y^2 = 2$ della @fig:lag-tangency. La circonferenza è l'immagine di $\boldsymbol{\gamma}(t) = (\sqrt2 \cos t, \sqrt2 \sin t)$, e
$$ f(\boldsymbol{\gamma}(t)) = 2 \cos t \sin t = \sin 2t . $$
Questa è una funzione di una variabile. Il suo valore massimo 1 è raggiunto in $t = \pi/4$ e $t = 5\pi/4$, i punti $(1, 1)$ e $(-1, -1)$. Il suo valore minimo $-1$ è raggiunto in $t = 3\pi/4$ e $t = 7\pi/4$, i punti $(-1, 1)$ e $(1, -1)$.

Questo metodo ha due punti deboli. La maggior parte dei vincoli non ha una parametrizzazione semplice: basta pensare a $x^4 + y^4 = 1$ o con $x^3 + y^3 - 3xy = 1$. E anche quando c'è una parametrizzazione, dobbiamo comunque calcolare la derivata di $f(\boldsymbol{\gamma}(t))$, che la regola della catena esprime in termini di $\nabla f$. La prossima proposizione compie questo ultimo passo una volta per tutte.

::: proposition prop:lag-curve-velocity (Estremi lungo una curva)
Sia $U$ un insieme aperto di $\mathbb{R}^n$, sia $f \colon U \to \mathbb{R}$ differenziabile, e sia $S \subseteq U$. Supponiamo che $f$ abbia un estremo locale su $S$ in $\mathbf{a}$. Sia $\boldsymbol{\gamma} \colon (-\delta, \delta) \to \mathbb{R}^n$ una curva a valori in $S$ derivabile in 0, con $\boldsymbol{\gamma}(0) = \mathbf{a}$. Allora
$$ \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 . $$ {#eq:lag-velocity}
:::

::: proof
Prendiamo un massimo locale; per un minimo usiamo $-f$. Scegliamo $r > 0$ con $f(\mathbf{x}) \le f(\mathbf{a})$ per $\mathbf{x}$ in $S \cap B(\mathbf{a}, r)$. La curva è continua in 0, quindi esiste un $\eta$ in $(0, \delta)$ tale che $\boldsymbol{\gamma}(t)$ sta in $B(\mathbf{a}, r)$ per $|t| < \eta$. Allora $\varphi(t) = f(\boldsymbol{\gamma}(t))$ soddisfa $\varphi(t) \le \varphi(0)$ per $|t| < \eta$, quindi $\varphi$ ha un massimo locale in 0. Per la regola della catena (@thm:chain-rule-rn), $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0)$. Per la regola di Fermat in una variabile (@thm:fermat-extremum), $\varphi'(0) = 0$.
:::

::: lean prop:lag-curve-velocity
:::

## I gradienti sono allineati

Ora sia il vincolo $g(x, y) = c$ nel piano, con $g$ di classe $C^1$. Sia $\boldsymbol{\gamma}$ una curva nell'insieme $g = c$ passante per $\mathbf{a}$, con $\boldsymbol{\gamma}(0) = \mathbf{a}$ e $\boldsymbol{\gamma}'(0) \ne \mathbf{0}$. Allora $g(\boldsymbol{\gamma}(t)) = c$ per ogni $t$, e la regola della catena dà
$$ \nabla g(\mathbf{a}) \cdot \boldsymbol{\gamma}'(0) = 0 . $$
Quindi $\nabla g(\mathbf{a})$ è ortogonale al vettore tangente $\boldsymbol{\gamma}'(0)$, e se $f$ ha un estremo locale sulla curva in $\mathbf{a}$, allora anche $\nabla f(\mathbf{a})$ gli è ortogonale per l'@eq:lag-velocity. Nel piano i vettori ortogonali a un vettore non nullo formano una retta. Se $\nabla g(\mathbf{a}) \ne \mathbf{0}$, questa retta è generata da $\nabla g(\mathbf{a})$, e
$$ \nabla f(\mathbf{a}) = \lambda \, \nabla g(\mathbf{a}) \quad \text{per un numero } \lambda . $$

La @fig:lag-gradients mostra i due casi per $f = xy$ e $g = x^2 + y^2$. In $\mathbf{a} = (1, 1)$ i gradienti $\nabla f = (y, x) = (1, 1)$ e $\nabla g = (2x, 2y) = (2, 2)$ stanno su una stessa retta, con $\lambda = \tfrac12$. In $\mathbf{b} = (\sqrt2, 0)$ sono $(0, \sqrt2)$ e $(2\sqrt2, 0)$, a angolo retto. Lì $\nabla f$ è diretto lungo la circonferenza, quindi $f$ cresce se ci si muove verso l'alto lungo la circonferenza da $\mathbf{b}$, e $f$ decresce se ci si muove verso il basso. Dunque $\mathbf{b}$ non è un punto di estremo. In generale, la parte di $\nabla f$ lungo la retta tangente indica in quale senso lungo la curva $f$ cresce. In un punto di estremo questa parte deve essere nulla.

::: figure fig:lag-gradients {fig=n2-lagrange-gradients width=0.55}
I gradienti di $f = xy$ e $g = x^2 + y^2$ in due punti della circonferenza $g = 2$, ridotti a metà della loro lunghezza. In $\mathbf{a} = (1, 1)$ stanno su una retta, e la curva di livello $xy = 1$ (tratteggiata) tocca la circonferenza. In $\mathbf{b} = (\sqrt2, 0)$ sono ad angolo retto, e $\nabla f$ punta lungo la circonferenza, verso valori maggiori di $f$.
:::

Questo ragionamento richiede una curva $\boldsymbol{\gamma}$ nell'insieme $g = c$ passante per $\mathbf{a}$ con velocità non nulla. Il teorema delle funzioni implicite del Capitolo 8 ne fornisce una ogni volta che $\nabla g(\mathbf{a}) \ne \mathbf{0}$: vicino ad $\mathbf{a}$ l'insieme $g = c$ è il grafico di una funzione di classe $C^1$ di $x$ o di $y$ (@thm:implicit-function-two-variables). La sezione seguente trasforma questo in una dimostrazione, in $\mathbb{R}^n$.

::: check chk:lag-curve
1. Trova il valore massimo e il valore minimo di $f(x, y) = x + y$ sulla circonferenza $x^2 + y^2 = 1$ tramite la parametrizzazione $(\cos t, \sin t)$.
2. Nel punto $(1, 0)$ di questa circonferenza, calcola $\nabla f$ e $\nabla g$ per $g = x^2 + y^2$. Stanno su una retta? In quale direzione, lungo la circonferenza, $f$ cresce?
:::
