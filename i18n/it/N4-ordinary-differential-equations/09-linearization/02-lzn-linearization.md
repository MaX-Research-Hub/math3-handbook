---
title: La linearizzazione
source: content/N4-ordinary-differential-equations/09-linearization/02-lzn-linearization.md
source_hash: "e4bfc0e4"
translator: agent
reviewed_by: ""
---

Vicino a un equilibrio $\mathbf{p}$ il campo $\mathbf{f}$ è piccolo, e la sua migliore approssimazione lineare è data dalla matrice jacobiana. Nelle coordinate $\mathbf{y} = \mathbf{x} - \mathbf{p}$ il sistema diventa un sistema lineare più un errore piccolo. Questa sezione definisce il sistema lineare e mostra che descrive il flusso vicino a $\mathbf{p}$ per ogni tempo fissato.

## La matrice jacobiana in un equilibrio

Sia $\mathbf{p}$ un equilibrio dell'@eq:lzn-system e sia $A = D\mathbf{f}(\mathbf{p})$ la matrice jacobiana di $\mathbf{f}$ in $\mathbf{p}$ (@def:jacobian-matrix). Per il @thm:jacobian-represents-derivative e poiché $\mathbf{f}(\mathbf{p}) = \mathbf{0}$,
$$ \mathbf{f}(\mathbf{p} + \mathbf{y}) = A \mathbf{y} + \mathbf{r}(\mathbf{y}) , \qquad \frac{|\mathbf{r}(\mathbf{y})|}{|\mathbf{y}|} \to 0 \quad \text{as } \mathbf{y} \to \mathbf{0} . $$ {#eq:lzn-remainder}
Quindi $\mathbf{x} = \mathbf{p} + \mathbf{y}$ risolve l'@eq:lzn-system esattamente quando $\mathbf{y}' = A\mathbf{y} + \mathbf{r}(\mathbf{y})$, e per $\mathbf{y}$ piccolo il termine $\mathbf{r}(\mathbf{y})$ è piccolo rispetto ad $A\mathbf{y}$.

::: definition def:lzn-linearization (Linearizzazione)
Sia $\mathbf{p}$ un equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$, con $\mathbf{f}$ di classe $C^1$. Il sistema lineare
$$ \mathbf{y}' = A \mathbf{y} , \qquad A = D\mathbf{f}(\mathbf{p}) , $$ {#eq:lzn-linear}
è la **linearizzazione** del sistema in $\mathbf{p}$.
:::

::: lean def:lzn-linearization
:::

Nel piano il tipo della linearizzazione si deduce dalla traccia e dal determinante di $A$ per il @thm:lsys-classification. Il resto del capitolo si chiede quando questo tipo coincide con quello del sistema non lineare vicino a $\mathbf{p}$.

::: example ex:lzn-pendulum-linear (Il pendolo, linearizzato)
Per il pendolo @eq:lzn-pendulum,
$$ D\mathbf{f}(x_1, x_2) = \begin{pmatrix} 0 & 1 \\ -\cos x_1 & -c \end{pmatrix} . $$
In $(0, 0)$ la matrice ha traccia $T = -c$ e determinante $D = 1$. Per $0 < c < 2$ si ha $D > T^2/4$ e $T < 0$, quindi la linearizzazione è un fuoco stabile. Per $c = \frac12$ gli autovalori sono $-\frac14 \pm i\frac{\sqrt{15}}{4}$. In $(\pi, 0)$ la matrice è $\begin{pmatrix} 0 & 1 \\ 1 & -c \end{pmatrix}$ con $D = -1 < 0$, un punto di sella per ogni $c$, con autovalori $\frac12 \big( -c \pm \sqrt{c^2 + 4} \big)$. Sono i pannelli centrale e destro della @fig:lzn-opening.
:::

::: example ex:lzn-competition-linear (Le specie in competizione, linearizzate)
Per l'@eq:lzn-competition,
$$ D\mathbf{f}(x, y) = \begin{pmatrix} 3 - 2x - 2y & -2x \\ -y & 2 - x - 2y \end{pmatrix} . $$
In $(0, 0)$ è $\operatorname{diag}(3, 2)$, un nodo instabile. In $(3, 0)$ è $\begin{pmatrix} -3 & -6 \\ 0 & -1 \end{pmatrix}$, con autovalori $-3$ e $-1$, un nodo stabile. In $(0, 2)$ è $\begin{pmatrix} -1 & 0 \\ -2 & -2 \end{pmatrix}$, con autovalori $-1$ e $-2$, di nuovo un nodo stabile. In $(1, 1)$ è $\begin{pmatrix} -1 & -2 \\ -1 & -1 \end{pmatrix}$, con $D = -1$, un punto di sella con autovalori $-1 \pm \sqrt2$. Questi tipi vanno d'accordo con la @fig:lzn-competition.
:::

Per il modello SIR la matrice jacobiana di $(S, I) \mapsto (-\beta S I, \beta S I - \gamma I)$ in un equilibrio $(S_0, 0)$ è
$$ \begin{pmatrix} 0 & -\beta S_0 \\ 0 & \beta S_0 - \gamma \end{pmatrix} , $$
con autovalori $0$ e $\beta S_0 - \gamma$. L'autovalore $0$ appartiene alla direzione della retta degli equilibri. L'altro autovalore è positivo esattamente sopra la soglia, $S_0 > \rho$. Una linearizzazione con autovalore $0$ non rientra in nessuno dei quattro tipi del @thm:lsys-classification, e i teoremi di questo capitolo non la trattano.

## La derivata del flusso

Il flusso $\varphi_t$ dell'@eq:lzn-system è di classe $C^1$, e la sua derivata $D\varphi_t(\boldsymbol{\xi})$ risolve l'equazione variazionale lungo la soluzione per $\boldsymbol{\xi}$ (@thm:dep-differentiable). In un equilibrio questa soluzione è costante, e l'equazione variazionale ha coefficienti costanti.

::: proposition prop:lzn-flow-derivative (La derivata del flusso in un equilibrio)
Sia $\mathbf{p}$ un equilibrio dell'@eq:lzn-system e sia $A = D\mathbf{f}(\mathbf{p})$. Per ogni $t \in \mathbb{R}$ l'applicazione al tempo $t$, $\varphi_t$, è definita e di classe $C^1$ in un intorno di $\mathbf{p}$, e
$$ D\varphi_t(\mathbf{p}) = e^{tA} . $$
Quindi $\varphi_t(\mathbf{p} + \mathbf{y}) = \mathbf{p} + e^{tA} \mathbf{y} + o(|\mathbf{y}|)$ per $\mathbf{y} \to \mathbf{0}$, per ogni $t$ fissato.
:::

::: proof
La soluzione per $\mathbf{p}$ è costante ed esiste per ogni $t$, quindi $(t, \mathbf{p})$ appartiene al dominio $\Omega$ del flusso. Questo dominio è aperto per la @prop:dep-flow-continuous, e il flusso è di classe $C^1$ su di esso per il @thm:dep-differentiable. Quindi $\varphi_t$ è definita e di classe $C^1$ in un intorno di $\mathbf{p}$. Per lo stesso teorema $X(t) = D\varphi_t(\mathbf{p})$ risolve l'equazione variazionale @eq:dep-variational lungo $t \mapsto \varphi_t(\mathbf{p}) = \mathbf{p}$, cioè $X' = D\mathbf{f}(\mathbf{p}) X = A X$ con $X(0) = I$. La soluzione di questo sistema lineare è $X(t) = e^{tA}$ per il @thm:lsys-exp-solution. L'ultima affermazione è la definizione di derivata.
:::

Quindi, al primo ordine, il flusso vicino a $\mathbf{p}$ è il flusso della linearizzazione. La @fig:lzn-zoom mostra che cosa significa nella sella $(\pi, 0)$ del pendolo smorzato. In una finestra grande, le curve di punti che tendono alla sella o ne provengono si curvano allontanandosi dalle rette degli autovettori. In finestre sempre più piccole il ritratto non lineare assomiglia sempre più alla sella lineare della @fig:lzn-opening.

::: figure fig:lzn-zoom {fig=n4-lzn-zoom width=1.0}
Il pendolo smorzato @eq:lzn-pendulum con $c = \frac12$ vicino alla sella $(\pi, 0)$, nelle coordinate $(x_1 - \pi, x_2)$, in finestre di semilato $3$, $0.6$ e $0.1$. Le curve in evidenza sono le orbite che tendono alla sella (linea continua) e quelle che la lasciano (linea tratteggiata). Le linee tratteggiate attenuate sono le rette degli autovettori della linearizzazione. Nella finestra più piccola le due immagini non si distinguono.
:::

La proposizione riguarda un solo $t$ alla volta. L'errore $o(|\mathbf{y}|)$ dipende da $t$ e, per una sella, cresce con $t$, poiché anche $e^{tA}$ cresce. Quindi la proposizione non dice di per sé dove va una soluzione per $t \to \infty$. Per questo servono stime valide contemporaneamente per ogni $t \ge 0$. La sezione successiva le fornisce quando tutti gli autovalori di $A$ hanno parte reale negativa.

::: check chk:lzn-linearization
1. Trova la linearizzazione di $x' = \sin x + y$, $y' = x y - y$ nell'origine.
2. Per il pendolo con $c = 3$, che tipo ha la linearizzazione in $(0, 0)$?
3. Per $x' = -x$, $y' = y + x^2$, calcola $D\varphi_t(\mathbf{0})$ con la @prop:lzn-flow-derivative.
:::
