---
title: Quanto è liscia la coniugazione?
source: content/N10-dynamical-systems/02-hartman-grobman/05-hgr-not-smooth.md
source_hash: "39cdce14"
translator: agent
reviewed_by: ""
---

Il teorema di Hartman-Grobman dà un omeomorfismo e niente di più. Questa sezione mostra che una coniugazione più liscia può non esistere, per due motivi. Un omeomorfismo dimentica gli autovalori, un diffeomorfismo no. E anche quando gli autovalori coincidono, una risonanza tra loro può impedire l'esistenza di una coniugazione di classe $C^2$.

## Una coniugazione dimentica gli autovalori

Le applicazioni $f(x) = x/2$ e $g(x) = x/4$ di $\mathbb{R}$ sono topologicamente coniugate. L'omeomorfismo $h(x) = x |x|$ soddisfa
$$ h(f(x)) = \frac{x}{2} \cdot \frac{|x|}{2} = \frac{h(x)}{4} = g(h(x)) . $$
È di classe $C^1$, ma $h'(0) = 0$, e la sua inversa $\operatorname{sign}(y) \sqrt{|y|}$ non è derivabile in $0$. Nessun diffeomorfismo può fare di meglio. Se $k$ è un diffeomorfismo vicino a $0$ con $k(0) = 0$ e $k \circ f = g \circ k$, la regola della catena in $0$ dà $k'(0)/2 = k'(0)/4$, quindi $k'(0) = 0$.

Lo stesso ragionamento funziona in qualsiasi dimensione. Se $k$ è un diffeomorfismo di classe $C^1$ con $k(p) = q$ e $k \circ f = g \circ k$, allora $Dk(p) \, Df(p) = Dg(q) \, Dk(p)$, quindi $Df(p)$ e $Dg(q)$ sono matrici simili. Un omeomorfismo conserva solo le dimensioni degli sottospazi stabile e instabile e, per le applicazioni, se $A$ conserva o inverte l'orientazione su ciascuno di essi. L'@exr:hgr-classify sviluppa questo caso per le applicazioni lineari.

La domanda è quindi se un'applicazione liscia coniuga $f$ proprio a $Df(p)$. Qui compare un nuovo ostacolo.

## Risonanza

::: definition def:hgr-resonance (Autovalori risonanti)
Siano $\lambda_1, \ldots, \lambda_n$ gli autovalori di una matrice $A$, elencati con la loro molteplicità. Una *risonanza di ordine $m$* è una relazione
$$ \lambda_i = \lambda_1^{m_1} \lambda_2^{m_2} \cdots \lambda_n^{m_n} , $$ {#eq:hgr-resonance}
con interi $m_j \ge 0$ e $m_1 + \cdots + m_n = m \ge 2$. Gli autovalori sono **autovalori risonanti** se esiste una risonanza di qualche ordine.
:::

Gli autovalori $2$ e $4$ sono risonanti, poiché $4 = 2^2$. Gli autovalori $\frac12$ e $3$ non soddisfano nessuna risonanza: ogni prodotto $2^{-m_1} 3^{m_2}$ con $m_1 + m_2 \ge 2$ differisce da $\frac12$ e da $3$, per l'unicità della fattorizzazione. Una risonanza è ciò che permette a un termine quadratico in $f$ di sopravvivere a ogni cambio polinomiale di coordinate, come mostra la proposizione seguente.

::: proposition prop:hgr-no-c2 (Un'applicazione risonante senza linearizzazione di classe $C^2$)
Sia $f(x, y) = (2x, \, 4y + x^2)$ e $A = \operatorname{diag}(2, 4)$.

1. L'applicazione $h(x, y) = (x, \, y + g(x))$ con $g(x) = -\dfrac{x^2 \log|x|}{4 \log 2}$ e $g(0) = 0$ è un diffeomorfismo di classe $C^1$ del piano con $h \circ f = A \circ h$.
2. Nessun diffeomorfismo $k$ di classe $C^2$ definito vicino a $0$ con $k(0) = 0$ soddisfa $k \circ f = A \circ k$ vicino a $0$.
:::

::: proof
1. L'equazione $h \circ f = A \circ h$ dice $4y + x^2 + g(2x) = 4y + 4g(x)$, cioè $g(2x) = 4g(x) - x^2$. Con $c = -1/(4 \log 2)$,
$$ g(2x) = 4 c x^2 (\log 2 + \log|x|) = 4 g(x) + 4 c \log 2 \cdot x^2 = 4 g(x) - x^2 . $$
Per $x \ne 0$, $g'(x) = c (2x \log|x| + x)$, che tende a $0$ per $x \to 0$. Inoltre $(g(x) - g(0))/x = c x \log|x| \to 0$, quindi $g'(0) = 0$ e $g$ è di classe $C^1$. L'applicazione $h$ ha inversa di classe $C^1$ data da $(x, y) \mapsto (x, y - g(x))$.

2. Supponi che esista un $k$ di questo tipo. Il teorema di Taylor scrive $k(z) = Lz + Q(z) + o(|z|^2)$ con $L = Dk(0)$ invertibile e $Q$ un'applicazione quadratica. I termini del primo ordine in $k \circ f = A \circ k$ danno $LA = AL$. Poiché $A$ è diagonale con elementi distinti, $L = \operatorname{diag}(a, d)$ con $a d \ne 0$. I termini del secondo ordine danno
$$ L \begin{pmatrix} 0 \\ x^2 \end{pmatrix} + Q(2x, 4y) = A \, Q(x, y) . $$
Scrivi la seconda componente di $Q$ come $\alpha x^2 + \beta x y + \gamma y^2$. La seconda componente dell'equazione è $d x^2 + 4 \alpha x^2 + 8 \beta x y + 16 \gamma y^2 = 4 \alpha x^2 + 4 \beta x y + 4 \gamma y^2$. I coefficienti di $x^2$ danno $d = 0$, e questo è assurdo.
:::

La seconda parte mostra dove entra in gioco la risonanza. Il coefficiente $\alpha$ del cambio di coordinate è moltiplicato per $2^2$ a sinistra, da $Q(Ax)$, e per $4$ a destra, da $AQ$. Questi due numeri sono uguali perché $4 = 2^2$, quindi $\alpha$ si semplifica e non può assorbire il termine $d x^2$. Senza risonanza potremmo ricavare $\alpha$. La @fig:hgr-resonance mostra le coniugazioni di questa sezione.

::: figure fig:hgr-resonance {fig=n10-hgr-resonance panels=2 width=1.0}
(a) La coniugazione $h(x) = x|x|$ da $x/2$ a $x/4$, la cui pendenza in $0$ è $0$. (b) Per l'applicazione risonante $f(x, y) = (2x, 4y + x^2)$, le curve $y = c + x^2 \log_2|x| / 4$ che la coniugazione di classe $C^1$ della @prop:hgr-no-c2 trasforma nelle rette $y = c$. In $0$ si curvano come $x^2 \log|x|$, che non ha derivata seconda in quel punto.
:::

## Linearizzazione liscia

Quando gli autovalori non sono risonanti, i termini polinomiali si possono eliminare uno dopo l'altro, e Sternberg dimostrò che per le applicazioni lisce il risultato converge a una coniugazione liscia [@sternberg1957].

::: theorem thm:hgr-sternberg (Teorema di Sternberg per le contrazioni)
Sia $f$ un'applicazione di classe $C^\infty$ vicino a un punto fisso $p$ tale che gli autovalori di $A = Df(p)$ soddisfano $0 < |\lambda_i| < 1$ e non sono risonanti. Allora esiste un diffeomorfismo $k$ di classe $C^\infty$ vicino a $p$ con $k(p) = 0$ e $k \circ f = A \circ k$.
:::

Non dimostriamo il @thm:hgr-sternberg. Più tardi Sternberg lo estese a ogni punto fisso iperbolico. In una dimensione una risonanza direbbe $\lambda = \lambda^m$ con $m \ge 2$, e questo è impossibile per $0 < |\lambda| < 1$. La @sec:hgr-koenigs dimostra per intero il caso di una dimensione, con una formula per la coniugazione.

::: check chk:hgr-not-smooth
1. Trova un omeomorfismo di $\mathbb{R}$ che coniuga $x \mapsto 2x$ a $x \mapsto 8x$.
2. Gli autovalori $\frac13$ e $\frac19$ sono risonanti? E $\frac12$ e $\frac13$?
3. Dimostra che $f(x, y) = (2x, 3y + x^2)$ è coniugata a $\operatorname{diag}(2, 3)$ con $h(x, y) = (x, y + c x^2)$ per un $c$.
:::
