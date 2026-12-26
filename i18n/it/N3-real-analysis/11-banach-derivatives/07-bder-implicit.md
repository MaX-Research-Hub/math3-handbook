---
title: Il teorema delle funzioni implicite
source: content/N3-real-analysis/11-banach-derivatives/07-bder-implicit.md
source_hash: "f44b36db"
translator: agent
reviewed_by: ""
---

Un'equazione $F(x, y) = 0$ con un parametro $x$ spesso ammette una soluzione $y$ che varia con $x$. Il teorema delle funzioni implicite stabilisce quando le soluzioni vicine a una nota formano il grafico $y = g(x)$ di un'applicazione di classe $C^1$. In questa sezione $X$, $Y$ e $Z$ sono spazi di Banach e $X \times Y$ è dotato della norma $\max(\lVert x \rVert, \lVert y \rVert)$, che ne fa uno spazio di Banach.

## Derivate parziali

Sia $W \subseteq X \times Y$ aperto e sia $F \colon W \to Z$. Le [derivate parziali]{.idx} di $F$ in $(x, y)$ sono le derivate delle applicazioni $x' \mapsto F(x', y)$ e $y' \mapsto F(x, y')$ rispettivamente in $x$ e in $y$. Le scriviamo $D_1 F(x, y) \in L(X, Z)$ e $D_2 F(x, y) \in L(Y, Z)$. Se $F$ è differenziabile in $(x, y)$, allora la regola della catena con le applicazioni $h \mapsto (x + h, y)$ e $k \mapsto (x, y + k)$ dà
$$ DF(x, y)(h, k) = D_1 F(x, y) h + D_2 F(x, y) k . $$ {#eq:bder-partials}
Se $F$ è di classe $C^1$, allora $D_1 F$ e $D_2 F$ sono continue su $W$.

## Il teorema

::: theorem thm:bder-implicit-function (Teorema delle funzioni implicite)
Sia $W \subseteq X \times Y$ aperto, sia $F \colon W \to Z$ un'applicazione di classe $C^1$ e sia $(a, b) \in W$ con $F(a, b) = 0$. Sia $D_2 F(a, b) \in L(Y, Z)$ invertibile. Allora esistono insiemi aperti $U_0 \ni a$ in $X$ e $W_0 \ni (a, b)$ in $X \times Y$, e un'applicazione $g \colon U_0 \to Y$ di classe $C^1$ con $g(a) = b$, tali che per $(x, y) \in W_0$
$$ F(x, y) = 0 \iff x \in U_0 \text{ e } y = g(x) . $$
La derivata di $g$ è
$$ Dg(x) = -D_2 F(x, g(x))^{-1} D_1 F(x, g(x)) . $$ {#eq:bder-implicit-derivative}
:::

::: proof
Sia $\Phi(x, y) = (x, F(x, y))$ da $W$ a $X \times Z$. È di classe $C^1$ e per l'@eq:bder-partials
$$ D\Phi(a, b)(h, k) = \big( h, \; D_1 F(a, b) h + D_2 F(a, b) k \big) . $$
Questa applicazione ha l'inversa limitata $(u, w) \mapsto \big( u, \; D_2 F(a, b)^{-1}(w - D_1 F(a, b) u) \big)$. Per il @thm:bder-inverse-function, $\Phi$ ha un'inversa locale $\Psi \colon V_0 \to W_0$ in $(a, b)$, dove $V_0$ è un insieme aperto che contiene $\Phi(a, b) = (a, 0)$. L'applicazione $\Phi$ conserva la prima coordinata, e lo fa anche $\Psi$: $\Psi(x, z) = (x, \psi(x, z))$ con $\psi$ di classe $C^1$.

Sia $U_0 = \{ x \in X : (x, 0) \in V_0 \}$. È aperto, contiene $a$, e poniamo $g(x) = \psi(x, 0)$. Allora $g$ è di classe $C^1$ e $g(a) = b$. Per $(x, y) \in W_0$, l'equazione $F(x, y) = 0$ significa $\Phi(x, y) = (x, 0)$. Poiché $\Phi$ è una biiezione da $W_0$ su $V_0$ con inversa $\Psi$, ciò vale esattamente quando $(x, 0) \in V_0$ e $(x, y) = \Psi(x, 0)$, cioè quando $x \in U_0$ e $y = g(x)$.

L'insieme degli operatori invertibili è aperto (@prop:bder-inverse-operators) e $x \mapsto D_2 F(x, g(x))$ è continua. Dunque, riducendo $U_0$, $D_2 F(x, g(x))$ è invertibile per $x \in U_0$. La regola della catena applicata a $F(x, g(x)) = 0$ dà $D_1 F(x, g(x)) + D_2 F(x, g(x)) \, Dg(x) = 0$, che è l'@eq:bder-implicit-derivative.
:::

::: lean thm:bder-implicit-function
:::

La formula per $Dg$ è quella che si ottiene derivando $F(x, g(x)) = 0$ e risolvendo rispetto a $Dg$. Il teorema garantisce che $g$ esiste ed è di classe $C^1$, quindi il calcolo è legittimo. Per la circonferenza unitaria $F(x, y) = x^2 + y^2 - 1$ la formula dà $g'(x) = -x/y$. La @fig:bder-implicit mostra i due casi dell'ipotesi.

::: figure fig:bder-implicit {fig=n3-bder-implicit width=0.5}
La circonferenza $x^2 + y^2 = 1$. Nella regione colorata intorno a $(0.6, 0.8)$, dove $D_2 F = 2y = 1.6$, la circonferenza è il grafico di $g(x) = \sqrt{1 - x^2}$ con $g'(0.6) = -0.75$. In ogni regione tratteggiata intorno a $(1, 0)$, dove $D_2 F = 0$, la circonferenza ha due punti sopra ogni $x < 1$ e nessuno sopra $x > 1$.
:::

## Radici di polinomi

::: example ex:bder-polynomial-roots (Le radici si muovono in modo regolare)
Sia $p_c(x) = x^n + c_{n-1} x^{n-1} + \cdots + c_1 x + c_0$ con i coefficienti $c = (c_0, \dots, c_{n-1}) \in \mathbb{R}^n$, e sia $F(c, x) = p_c(x)$. Sia $x_0$ una radice semplice di $p_{c^0}$, quindi $p_{c^0}'(x_0) \ne 0$. Allora $D_2 F(c^0, x_0) = p_{c^0}'(x_0)$ è invertibile. Per il @thm:bder-implicit-function, per $c$ vicino a $c^0$ il polinomio $p_c$ ha esattamente una radice $x(c)$ vicino a $x_0$, e $x(c)$ è una funzione di classe $C^1$ di $c$ con
$$ \frac{\partial x}{\partial c_j} = -\frac{x^j}{p_c'(x)} . $$
La @fig:bder-roots-move mostra le radici di $x^3 - 3x + c$ come funzioni dell'unico coefficiente $c$, con $dx/dc = -1/(3x^2 - 3)$.
:::

::: figure fig:bder-roots-move {fig=n3-bder-roots-move width=0.6}
Le radici reali di $x^3 - 3x + c = 0$, cioè la curva $c = 3x - x^3$ disegnata con $c$ in orizzontale. Per $|c| < 2$ ci sono tre radici semplici, ciascuna delle quali è una funzione di classe $C^1$ di $c$. Per $c = 1$ sono $-1.879$, $0.347$ e $1.532$. Per $c = \pm 2$ due radici si incontrano in una radice doppia, la derivata $3x^2 - 3$ è nulla e la tangente è verticale.
:::

Lo stesso ragionamento vale per le radici complesse di polinomi a coefficienti complessi, con $\mathbb{C} = \mathbb{R}^2$. Una radice semplice si muove in modo regolare, mentre una radice doppia può dividersi in due radici che si allontanano con velocità infinita, come per $c = \pm 2$.

## Un parametro in un'equazione integrale

Sia $G(x, s) = s(1 - x)$ per $s \le x$ e $G(x, s) = x(1 - s)$ per $s \ge x$, e sia $(K v)(x) = \int_0^1 G(x, s) v(s) \, ds$ su $C[0, 1]$. Per ogni $v \in C[0, 1]$ la funzione $u = K v$ è la soluzione di $-u'' = v$ con $u(0) = u(1) = 0$. L'operatore $K$ è limitato, con $\lVert K \rVert = \max_x \int_0^1 G(x, s) \, ds = \max_x x(1 - x)/2 = 1/8$.

::: example ex:bder-integral-equation (Un ramo di soluzioni)
Consideriamo il problema al contorno $-u'' = \lambda e^u$, $u(0) = u(1) = 0$, con un parametro $\lambda \in \mathbb{R}$. In forma integrale si scrive $F(\lambda, u) = 0$, dove
$$ F(\lambda, u) = u - \lambda K(e^u) $$
da $\mathbb{R} \times C[0, 1]$ a $C[0, 1]$. L'applicazione $u \mapsto e^u$ è di classe $C^1$ per la @prop:bder-superposition, quindi $F$ è di classe $C^1$, con $D_2 F(\lambda, u) k = k - \lambda K(e^u k)$. In $(0, 0)$ si ha $F = 0$ e $D_2 F(0, 0) = I$. Per il @thm:bder-implicit-function esiste un ramo $\lambda \mapsto u_\lambda$ di soluzioni, di classe $C^1$, per $|\lambda|$ piccolo, con $u_0 = 0$. Per l'@eq:bder-implicit-derivative la sua velocità in $0$ è
$$ \frac{d u_\lambda}{d\lambda} \Big|_{\lambda = 0} = -I^{-1} \big( -K(e^0) \big) = K 1 = \frac{x (1 - x)}{2} . $$
Per $\lambda = 1$ la stima del primo ordine $u_1 \approx x(1 - x)/2$ ha massimo $0.125$, mentre la soluzione trovata nella @sec:bder-newton ha massimo $0.1405$.
:::

Il ramo prosegue finché $D_2 F(\lambda, u_\lambda)$ resta invertibile. Questo viene meno per $\lambda \approx 3.5138$, dove il ramo torna indietro. Per $0 < \lambda < 3.5138$ il problema ha due soluzioni, e per $\lambda > 3.5138$ non ne ha nessuna. Per $\lambda = 1$ il principio delle contrazioni trova direttamente la soluzione minore (@exr:bder-bratu-contraction).

::: check chk:bder-implicit
1. Sia $F(x, y) = y^3 + y - x$ su $\mathbb{R}^2$. Dimostra che le soluzioni formano il grafico $y = g(x)$ di una funzione di classe $C^1$ su tutto $\mathbb{R}$, e calcola $g'(0)$.
2. Che cosa impedisce di applicare il @thm:bder-implicit-function a $F(x, y) = y^2 - x^3$ nel punto $(0, 0)$? L'insieme delle soluzioni vicino a $(0, 0)$ è un grafico rispetto all'asse $x$?
3. Calcola $dx/dc$ in $c = 1$ per la radice $x = 0.347$ di $x^3 - 3x + c$.
:::
