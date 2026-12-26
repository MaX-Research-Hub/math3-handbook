---
title: Il teorema della funzione inversa
source: content/N2-multivariable-calculus/08-inverse-implicit/03-inv-inverse.md
source_hash: "97c6f7fd"
translator: agent
reviewed_by: ""
---

Ora possiamo dimostrare che una matrice jacobiana invertibile dà un'inversa locale. L'idea della dimostrazione sta in una riga. Per risolvere $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ vicino a $\mathbf{a}$, si sostituisce $\mathbf{f}$ con la sua approssimazione lineare, si risolve l'equazione lineare e si corregge l'errore. Con $A = D\mathbf{f}(\mathbf{a})$, l'equazione $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ equivale a
$$ \mathbf{x} = \mathbf{x} + A^{-1}\big(\mathbf{y} - \mathbf{f}(\mathbf{x})\big) , $$
poiché $A^{-1}$ è invertibile. Dunque le soluzioni sono i punti fissi dell'applicazione $\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) = \mathbf{x} + A^{-1}(\mathbf{y} - \mathbf{f}(\mathbf{x}))$. La sua matrice jacobiana è $I - A^{-1} D\mathbf{f}(\mathbf{x})$, che in $\mathbf{x} = \mathbf{a}$ è la matrice nulla. Vicino ad $\mathbf{a}$ essa è piccola, e $\boldsymbol{\varphi}_{\mathbf{y}}$ è una contrazione.

## Il teorema

::: theorem thm:inverse-function (Teorema della funzione inversa)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $\mathbf{f} \colon U \to \mathbb{R}^n$ di classe $C^1$ e sia $\mathbf{a} \in U$ con $D\mathbf{f}(\mathbf{a})$ invertibile. Allora esistono un insieme aperto $V \subseteq U$ con $\mathbf{a} \in V$ e un insieme aperto $W$ con $\mathbf{f}(\mathbf{a}) \in W$ tali che:

1. l'applicazione $\mathbf{f}$ manda $V$ in modo biunivoco su $W$;
2. l'inversa $\mathbf{g} \colon W \to V$ di $\mathbf{f}$ su $V$ è di classe $C^1$, e
$$ D\mathbf{g}(\mathbf{y}) = D\mathbf{f}\big(\mathbf{g}(\mathbf{y})\big)^{-1} \quad \text{per ogni } \mathbf{y} \in W . $$ {#eq:inv-ift-derivative}

Dunque $\mathbf{f}$ è un diffeomorfismo locale in $\mathbf{a}$ (@def:local-diffeomorphism).
:::

::: proof
Poniamo $A = D\mathbf{f}(\mathbf{a})$ e $\mathbf{b} = \mathbf{f}(\mathbf{a})$. Dimostriamo il teorema in cinque passi.

*Passo 1: una palla in cui $D\mathbf{f}$ resta vicina ad $A$.* Gli elementi di $D\mathbf{f}(\mathbf{x})$ sono le derivate parziali di $\mathbf{f}$, che sono continue. Per la @prop:operator-norm-bound, $\lVert D\mathbf{f}(\mathbf{x}) - A \rVert$ è al più la radice quadrata della somma dei quadrati degli elementi di $D\mathbf{f}(\mathbf{x}) - A$, e questa tende a $0$ quando $\mathbf{x} \to \mathbf{a}$. Poiché $U$ è aperto, possiamo scegliere $r > 0$ tale che la palla chiusa $\bar B = \bar B(\mathbf{a}, r)$ sia contenuta in $U$ e
$$ \lVert A^{-1} \rVert \, \lVert D\mathbf{f}(\mathbf{x}) - A \rVert \le \tfrac12 \quad \text{per ogni } \mathbf{x} \in \bar B . $$ {#eq:inv-ift-ball}

*Passo 2: risoluzione per contrazione.* Per $\mathbf{y}$ in $\mathbb{R}^n$, sia $\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) = \mathbf{x} + A^{-1}(\mathbf{y} - \mathbf{f}(\mathbf{x}))$ su $U$. La sua matrice jacobiana è $I - A^{-1}D\mathbf{f}(\mathbf{x}) = A^{-1}\big(A - D\mathbf{f}(\mathbf{x})\big)$, quindi per l'@eq:inv-ift-ball e la @prop:rn-operator-norm-rules,
$$ \lVert D\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) \rVert \le \lVert A^{-1} \rVert \, \lVert A - D\mathbf{f}(\mathbf{x}) \rVert \le \tfrac12 \quad \text{per } \mathbf{x} \in \bar B . $$
Il centro si sposta di $\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) - \mathbf{a} = A^{-1}(\mathbf{y} - \mathbf{b})$. Sia
$$ W = \{ \mathbf{y} \in \mathbb{R}^n : \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert < r/2 \} . $$
La funzione $\mathbf{y} \mapsto \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert$ è continua, quindi $W$ è aperto (@prop:top-preimages) e $W$ contiene $\mathbf{b}$. Per $\mathbf{y}$ in $W$, si applica la @prop:inv-derivative-contraction con $L = \tfrac12$: l'applicazione $\boldsymbol{\varphi}_{\mathbf{y}}$ ha esattamente un punto fisso $\mathbf{x}$ in $\bar B$. Quindi per ogni $\mathbf{y}$ in $W$ l'equazione $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ ha esattamente una soluzione $\mathbf{x}$ in $\bar B$. Questa soluzione appartiene alla palla aperta $B(\mathbf{a}, r)$, perché
$$ \lVert \mathbf{x} - \mathbf{a} \rVert \le \lVert \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) - \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) \rVert + \lVert \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) - \mathbf{a} \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{a} \rVert + \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert , $$
quindi $\lVert \mathbf{x} - \mathbf{a} \rVert \le 2 \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert < r$.

Poniamo $V = B(\mathbf{a}, r) \cap \mathbf{f}^{-1}(W)$, l'insieme dei punti $\mathbf{x}$ della palla aperta con $\mathbf{f}(\mathbf{x})$ in $W$. L'applicazione $\mathbf{f}$ è continua, quindi $V$ è aperto, e $\mathbf{a}$ appartiene a $V$. Ogni $\mathbf{y}$ in $W$ è della forma $\mathbf{f}(\mathbf{x})$ per un punto $\mathbf{x}$ di $B(\mathbf{a}, r)$, e tale punto appartiene a $V$. Dunque $\mathbf{f}$ manda $V$ su $W$. Se $\mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{x}') = \mathbf{y}$ con $\mathbf{x}, \mathbf{x}'$ in $V$, allora entrambi sono punti fissi di $\boldsymbol{\varphi}_{\mathbf{y}}$ in $\bar B$, quindi $\mathbf{x} = \mathbf{x}'$. Questo dimostra il punto 1. Sia $\mathbf{g} \colon W \to V$ l'inversa.

*Passo 3: l'inversa è lipschitziana.* Per $\mathbf{x}, \mathbf{x}'$ in $\bar B$, la stima di contrazione per $\boldsymbol{\varphi}_{\mathbf{y}}$ (in cui $\mathbf{y}$ si elimina) si scrive
$$ \big\lVert \mathbf{x} - \mathbf{x}' - A^{-1}\big(\mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}')\big) \big\rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{x}' \rVert . $$
Per la disuguaglianza triangolare, $\lVert \mathbf{x} - \mathbf{x}' \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{x}' \rVert + \lVert A^{-1} \rVert \, \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert$, quindi
$$ \lVert \mathbf{x} - \mathbf{x}' \rVert \le 2 \lVert A^{-1} \rVert \, \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert . $$ {#eq:inv-ift-lipschitz}
Con $\mathbf{x} = \mathbf{g}(\mathbf{y})$ e $\mathbf{x}' = \mathbf{g}(\mathbf{y}')$ questa diventa $\lVert \mathbf{g}(\mathbf{y}) - \mathbf{g}(\mathbf{y}') \rVert \le 2\lVert A^{-1} \rVert \, \lVert \mathbf{y} - \mathbf{y}' \rVert$. Dunque $\mathbf{g}$ è continua.

*Passo 4: l'inversa è differenziabile.* Anzitutto, $D\mathbf{f}(\mathbf{x})$ è invertibile per ogni $\mathbf{x}$ in $\bar B$. Infatti, se $D\mathbf{f}(\mathbf{x})\mathbf{h} = \mathbf{0}$, allora $\mathbf{h} = A^{-1}\big(A - D\mathbf{f}(\mathbf{x})\big)\mathbf{h}$, e l'@eq:inv-ift-ball dà $\lVert \mathbf{h} \rVert \le \tfrac12 \lVert \mathbf{h} \rVert$, quindi $\mathbf{h} = \mathbf{0}$. Per il @thm:invertible-matrix la matrice è invertibile.

Fissato ora $\mathbf{y}$ in $W$, poniamo $\mathbf{x} = \mathbf{g}(\mathbf{y})$ e $M = D\mathbf{f}(\mathbf{x})$. Per $\mathbf{k} \ne \mathbf{0}$ con $\mathbf{y} + \mathbf{k}$ in $W$, poniamo $\mathbf{h} = \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{x}$. Allora $\mathbf{h} \ne \mathbf{0}$, poiché $\mathbf{g}$ è iniettiva, e $\mathbf{f}(\mathbf{x} + \mathbf{h}) = \mathbf{y} + \mathbf{k}$. Poiché $\mathbf{f}$ è differenziabile in $\mathbf{x}$,
$$ \mathbf{k} = \mathbf{f}(\mathbf{x} + \mathbf{h}) - \mathbf{f}(\mathbf{x}) = M\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h}) , $$
dove $\boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0}$ quando $\mathbf{h} \to \mathbf{0}$ (@def:total-derivative). Moltiplichiamo per $M^{-1}$:
$$ \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{g}(\mathbf{y}) - M^{-1}\mathbf{k} = \mathbf{h} - M^{-1}\mathbf{k} = -\lVert \mathbf{h} \rVert \, M^{-1}\boldsymbol{\varepsilon}(\mathbf{h}) . $$
Per il Passo 3, $\lVert \mathbf{h} \rVert \le 2\lVert A^{-1} \rVert \, \lVert \mathbf{k} \rVert$. Quindi
$$ \frac{\lVert \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{g}(\mathbf{y}) - M^{-1}\mathbf{k} \rVert}{\lVert \mathbf{k} \rVert} \le 2 \lVert A^{-1} \rVert \, \lVert M^{-1} \rVert \, \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert . $$
Quando $\mathbf{k} \to \mathbf{0}$, anche $\mathbf{h} \to \mathbf{0}$ per il Passo 3, e il secondo membro tende a $0$. Quindi $\mathbf{g}$ è differenziabile in $\mathbf{y}$ con $D\mathbf{g}(\mathbf{y}) = M^{-1} = D\mathbf{f}(\mathbf{g}(\mathbf{y}))^{-1}$. Questa è l'@eq:inv-ift-derivative.

*Passo 5: l'inversa è di classe $C^1$.* Per la formula dell'inversa con la matrice aggiunta (@prop:adjugate), ogni elemento di $M^{-1}$ è un polinomio negli elementi di $M$ diviso per $\det M$. Gli elementi di $D\mathbf{f}(\mathbf{g}(\mathbf{y}))$ sono funzioni continue di $\mathbf{y}$, come composizioni delle derivate parziali continue di $\mathbf{f}$ con l'applicazione continua $\mathbf{g}$. Il determinante non è nullo su $W$. Quindi gli elementi di $D\mathbf{g}(\mathbf{y})$, che sono le derivate parziali di $\mathbf{g}$, sono continue su $W$, e $\mathbf{g}$ è di classe $C^1$ (@def:class-c1-rn).
:::

::: lean thm:inverse-function
:::

La dimostrazione dà qualcosa di più di quanto enuncia il teorema. Dà una misura della grandezza di $W$ in termini del numero $r$ dell'@eq:inv-ift-ball. Dà anche un metodo per calcolare $\mathbf{g}(\mathbf{y})$: si itera $\boldsymbol{\varphi}_{\mathbf{y}}$ a partire da $\mathbf{a}$, e ogni passo almeno dimezza l'errore. Il metodo usa la stessa matrice $A^{-1}$ in tutti i passi. Il metodo di Newton nella @sec:inv-newton aggiorna la matrice a ogni passo e converge molto più rapidamente.

La condizione che $\mathbf{f}$ sia di classe $C^1$ è necessaria. Nell'@exr:inv-not-c1, una funzione di una variabile è differenziabile ovunque, con $f'(0) = 1$, e non è iniettiva su alcun intorno di $0$. La sua derivata non è continua in $0$, quindi il Passo 1 non vale.

::: remark rem:inv-ck (Applicazioni più regolari hanno inverse più regolari)
Se $\mathbf{f}$ è di classe $C^k$ per qualche $k \ge 1$, allora l'inversa locale $\mathbf{g}$ è anch'essa di classe $C^k$. Per $k = 1$ questo è il teorema. Supponiamo che valga per $k - 1 \ge 1$ e sia $\mathbf{f}$ di classe $C^k$. Allora $\mathbf{g}$ è di classe $C^{k-1}$. Per l'@eq:inv-ift-derivative, $D\mathbf{g}$ è la composizione di tre applicazioni. La prima è $\mathbf{g}$, di classe $C^{k-1}$. La seconda è l'applicazione $\mathbf{x} \mapsto D\mathbf{f}(\mathbf{x})$, i cui elementi sono di classe $C^{k-1}$. La terza è l'inversione $M \mapsto M^{-1}$, i cui elementi sono quozienti di polinomi negli elementi di $M$, di classe $C^\infty$ dove $\det M \ne 0$. Per la @prop:hder-ck-rules gli elementi di $D\mathbf{g}$ sono di classe $C^{k-1}$, quindi $\mathbf{g}$ è di classe $C^k$ (@def:class-ck-rn). Lo stesso ragionamento funziona per $k = \infty$.
:::

## L'applicazione quadrato con i numeri

::: example ex:inv-square-numbers (Radici quadrate vicino a un punto)
Consideriamo l'applicazione quadrato $\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$ dell'@ex:inv-square-map in $\mathbf{a} = (1, 0.5)$, con $\mathbf{b} = \mathbf{f}(\mathbf{a}) = (0.75, 1)$ e
$$ A = D\mathbf{f}(\mathbf{a}) = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix}, \qquad \det A = 5, \qquad A^{-1} = \frac15 \begin{bmatrix} 2 & 1 \\ -1 & 2 \end{bmatrix} . $$
Per il teorema esiste un'inversa locale $\mathbf{g}$ vicino a $\mathbf{b}$, e $D\mathbf{g}(\mathbf{b}) = A^{-1}$. L'approssimazione lineare dà, per la soluzione di $\mathbf{f}(\mathbf{x}) = (0.8, 1.1)$,
$$ \mathbf{g}(0.8, 1.1) \approx \mathbf{a} + A^{-1} \begin{bmatrix} 0.05 \\ 0.1 \end{bmatrix} = (1, 0.5) + (0.04, 0.03) = (1.04, 0.53) . $$
Infatti $\mathbf{f}(1.04, 0.53) = (0.8007, 1.1024)$, e la soluzione esatta è $(1.0393, 0.5292)$, la radice quadrata del numero complesso $0.8 + 1.1i$ con parte reale positiva.

Quanto è grande $W$ nella dimostrazione? La matrice $A$ è $\sqrt5$ volte una rotazione, quindi $\lVert A\mathbf{h} \rVert = \sqrt5 \lVert \mathbf{h} \rVert$ e $\lVert A^{-1} \rVert = 1/\sqrt5$. Con $(s, t) = \mathbf{x} - \mathbf{a}$, la matrice $D\mathbf{f}(\mathbf{x}) - A$ è $\begin{bmatrix} 2s & -2t \\ 2t & 2s \end{bmatrix}$, che è $2\lVert (s, t) \rVert$ volte una rotazione. Quindi l'@eq:inv-ift-ball chiede $2\lVert \mathbf{x} - \mathbf{a} \rVert/\sqrt5 \le \tfrac12$, e $r = \sqrt5/4 \approx 0.559$ va bene. Allora $W$ è l'insieme dei $\mathbf{y}$ con $\lVert \mathbf{y} - \mathbf{b} \rVert/\sqrt5 < r/2$, cioè il disco di raggio $5/8$ attorno a $\mathbf{b}$. Il raggio $r$ è la metà della distanza $\lVert \mathbf{a} \rVert \approx 1.118$ da $\mathbf{a}$ all'origine, dove $\det D\mathbf{f} = 0$.
:::

::: check chk:inv-inverse
1. Dimostra che $\mathbf{f}(x, y) = (x + y^2, \ y + x^2)$ ammette un'inversa locale $\mathbf{g}$ vicino a $\mathbf{f}(0, 0) = (0, 0)$ e trova $D\mathbf{g}(0, 0)$. Usala per stimare la soluzione di $\mathbf{f}(x, y) = (0.01, 0.02)$ vicino all'origine.
2. Nel Passo 2 della dimostrazione, perché dobbiamo avere la soluzione $\mathbf{x}$ nella palla aperta $B(\mathbf{a}, r)$, e non soltanto nella palla chiusa?
:::
