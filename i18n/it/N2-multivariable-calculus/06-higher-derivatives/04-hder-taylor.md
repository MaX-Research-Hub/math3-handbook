---
title: La formula di Taylor del secondo ordine
source: content/N2-multivariable-calculus/06-higher-derivatives/04-hder-taylor.md
source_hash: "a34fb05b"
translator: agent
reviewed_by: ""
---

La derivata fornisce la migliore approssimazione affine $f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h}$ di $f(\mathbf{a} + \mathbf{h})$. Il passo successivo aggiunge un termine quadratico. Il metodo è quello della @sec:chain-mvt: restringiamo $f$ al segmento da $\mathbf{a}$ a $\mathbf{a} + \mathbf{h}$ e usiamo il teorema di Taylor di N1 per la funzione di una variabile che otteniamo. La @fig:hder-taylor-segment mostra l'idea per una funzione.

::: figure fig:hder-taylor-segment {fig=n2-taylor-segment width=0.95}
La formula di Taylor lungo un segmento, per $f(x, y) = e^x \cos y$, $\mathbf{a} = (0, 0)$ e $\mathbf{h} = (1, 0.8)$. (a) Curve di livello di $f$ e il segmento da $\mathbf{a}$ a $\mathbf{a} + \mathbf{h}$. (b) La funzione $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ su $[0, 1]$ e il suo polinomio di Taylor $\varphi(0) + \varphi'(0) t + \tfrac12 \varphi''(0) t^2 = 1 + t + 0.18 \, t^2$.
:::

Sia $f$ di classe $C^2$ su un insieme aperto $U$ e sia il segmento $[\mathbf{a}, \mathbf{a} + \mathbf{h}]$ contenuto in $U$. Poiché $U$ è aperto, la funzione
$$ \varphi(t) = f(\mathbf{a} + t\mathbf{h}) $$
è definita su un intervallo aperto che contiene $[0, 1]$. Per la regola della catena lungo una curva (@eq:chain-along-curve), con velocità $\mathbf{h}$,
$$ \varphi'(t) = \nabla f(\mathbf{a} + t\mathbf{h}) \cdot \mathbf{h} = \sum_{i=1}^{n} h_i \, \partial_i f(\mathbf{a} + t\mathbf{h}) . $$
Ogni termine è a sua volta una funzione di classe $C^1$ lungo il segmento, e la stessa regola dà
$$ \varphi''(t) = \sum_{i=1}^{n} h_i \sum_{j=1}^{n} h_j \, \partial_j \partial_i f(\mathbf{a} + t\mathbf{h}) = \mathbf{h}^{\mathsf T} H_f(\mathbf{a} + t\mathbf{h}) \, \mathbf{h} . $$ {#eq:hder-second-along-segment}
Quindi la derivata seconda lungo una retta è la forma quadratica della matrice hessiana, valutata nella direzione della retta. La @fig:hder-taylor-segment mostra $\varphi$ per una funzione e un segmento.

::: theorem thm:taylor-second-order-rn (Formula di Taylor del secondo ordine) {lean="none: Mathlib has Taylor's formula with an integral remainder, but not the form with a point c on the segment for a function of several variables"}
Sia $U \subseteq \mathbb{R}^n$ aperto, sia $f \colon U \to \mathbb{R}$ di classe $C^2$ e siano $\mathbf{a}, \mathbf{a} + \mathbf{h} \in U$ con $[\mathbf{a}, \mathbf{a} + \mathbf{h}] \subseteq U$.

1. Esiste un punto $\mathbf{c}$ sul segmento $[\mathbf{a}, \mathbf{a} + \mathbf{h}]$ tale che
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \, \mathbf{h} . $$ {#eq:hder-taylor-lagrange}
2. Quando $\mathbf{h} \to \mathbf{0}$,
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} + o(\lVert \mathbf{h} \rVert^2) . $$ {#eq:hder-taylor-peano}
:::

::: proof
1. La funzione $\varphi$ è due volte derivabile su un intervallo aperto che contiene $[0, 1]$. Per il teorema di Taylor con resto di Lagrange (@thm:taylor-lagrange) con $n = 1$, esiste un $\tau \in (0, 1)$ tale che
$$ \varphi(1) = \varphi(0) + \varphi'(0) + \tfrac12 \varphi''(\tau) . $$
Qui $\varphi(1) = f(\mathbf{a} + \mathbf{h})$, $\varphi(0) = f(\mathbf{a})$ e $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{h}$, e l'@eq:hder-second-along-segment dà $\varphi''(\tau) = \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$ con $\mathbf{c} = \mathbf{a} + \tau\mathbf{h}$.
2. Scegliamo $r > 0$ in modo che $B(\mathbf{a}, r) \subseteq U$. Per $\lVert \mathbf{h} \rVert < r$ il segmento sta nella palla, che è convessa, quindi il punto 1 si applica. La differenza tra i due membri dell'@eq:hder-taylor-peano, senza il termine $o(\lVert \mathbf{h} \rVert^2)$, è
$$ R(\mathbf{h}) = \tfrac12 \, \mathbf{h}^{\mathsf T} \big( H_f(\mathbf{c}) - H_f(\mathbf{a}) \big) \mathbf{h} , $$
con $\mathbf{c}$ sul segmento. Per la disuguaglianza di Cauchy-Schwarz e la norma operatore (@eq:rn-operator-inequality),
$$ |R(\mathbf{h})| \le \tfrac12 \, \lVert H_f(\mathbf{c}) - H_f(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert^2 . $$
La norma operatore è al più la norma di Frobenius (@eq:rn-frobenius-bound), cioè la radice quadrata della somma dei quadrati degli elementi. Ogni elemento di $H_f$ è continuo in $\mathbf{a}$, e $\lVert \mathbf{c} - \mathbf{a} \rVert \le \lVert \mathbf{h} \rVert$. Quindi $\lVert H_f(\mathbf{c}) - H_f(\mathbf{a}) \rVert \to 0$ quando $\mathbf{h} \to \mathbf{0}$, e $|R(\mathbf{h})| / \lVert \mathbf{h} \rVert^2 \to 0$.
:::

Il polinomio di grado 2 in $\mathbf{h}$,
$$ T_2(\mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} , $$
è il polinomio di Taylor del secondo ordine di $f$ in $\mathbf{a}$. In due variabili, con $\mathbf{h} = (h, k)$ e la simmetria $f_{xy} = f_{yx}$,
$$ T_2(h, k) = f + f_x h + f_y k + \tfrac12 \big( f_{xx} h^2 + 2 f_{xy} hk + f_{yy} k^2 \big) , $$ {#eq:hder-taylor-two-variables}
con tutte le derivate valutate in $\mathbf{a}$.

::: example ex:hder-taylor-exp-cos (Un'approssimazione quadratica)
Sia $f(x, y) = e^x \cos y$ e $\mathbf{a} = (0, 0)$. Allora $f = f_x = f_{xx} = 1$, $f_y = f_{xy} = 0$ e $f_{yy} = -1$ nell'origine, quindi
$$ e^x \cos y \approx T_2(x, y) = 1 + x + \tfrac12 (x^2 - y^2) . $$
In $(0.1, 0.2)$ la funzione vale $1.083141$ e il polinomio dà $1.085$. L'errore $0.0019$ è piccolo rispetto a $\lVert \mathbf{h} \rVert^2 = 0.05$, come afferma il punto 2 del teorema. L'approssimazione affine $1 + x = 1.1$ ha errore $0.017$. La @fig:hder-quadratic-approx mostra il grafico di $f$ e il grafico di $T_2$ vicino all'origine.
:::

::: figure fig:hder-quadratic-approx {fig=n2-quadratic-approx width=0.7}
Il grafico di $f(x, y) = e^x \cos y$ (tratto pieno) e il grafico del suo polinomio di Taylor del secondo ordine nell'origine, $1 + x + \tfrac12 (x^2 - y^2)$ (tratteggiato), sul quadrato $|x|, |y| \le 1$. Le due superfici coincidono fino al secondo ordine nell'origine e si allontanano negli angoli.
:::

Il termine quadratico determina la forma del grafico vicino a un punto dove $\nabla f(\mathbf{a}) = \mathbf{0}$. Lì $f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a})$ è $\tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$ a meno di un errore più piccolo. Se la forma quadratica è positiva per ogni $\mathbf{h} \ne \mathbf{0}$, il grafico assomiglia a una coppa; se è negativa, a un cappello; se assume entrambi i segni, a una sella. La @fig:hder-hessian-shapes mostra le tre forme. Il Capitolo 7 trasforma questa immagine nel criterio della derivata seconda.

::: check chk:hder-taylor
1. Trova il polinomio di Taylor del secondo ordine di $f(x, y) = \sin(x + 2y)$ nell'origine.
2. Per $f(x, y) = x^2 y$, scrivi $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ con $\mathbf{a} = (1, 1)$ e $\mathbf{h} = (1, 2)$, e verifica l'@eq:hder-second-along-segment in $t = 0$.
:::
