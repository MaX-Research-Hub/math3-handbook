---
title: Inviluppi
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/03-phj-envelopes.md
source_hash: "88944615"
translator: agent
reviewed_by: ""
---

Per un'equazione lineare sommiamo soluzioni note per costruirne di nuove. Per un'equazione non lineare le somme non servono a niente, ma c'è un altro modo. L'@eq:phj-general contiene solo il valore e la pendenza di $u$ in un punto. Prendi una famiglia di soluzioni. Una funzione che ha in ogni punto lo stesso valore e la stessa pendenza di qualche elemento della famiglia è anche lei una soluzione.

::: proposition prop:phj-envelope (Un inviluppo di soluzioni è una soluzione) {lean="none: needs the chain rule with the condition on the derivative in the parameter, a computation not done here"}
Siano $N \subseteq \mathbb{R}^n$ e $A \subseteq \mathbb{R}^m$ aperti, e sia $u(x; a)$ di classe $C^1$ su $N \times A$. Per ogni $a \in A$ sia $u(\cdot; a)$ soluzione di $F(\nabla u, u, x) = 0$ su $N$. Sia $\phi \colon N \to A$ di classe $C^1$ con
$$ \frac{\partial u}{\partial a_k}(x; \phi(x)) = 0 \qquad (x \in N, \; 1 \le k \le m) . $$ {#eq:phj-envelope}
Allora $v(x) = u(x; \phi(x))$ è una soluzione di classe $C^1$ della stessa equazione. In ogni punto $x$ la funzione $v$ ha lo stesso valore e lo stesso gradiente di $u(\cdot; a)$ con $a = \phi(x)$.
:::

::: proof
Per la regola della catena $v_{x_i}(x) = u_{x_i}(x; \phi(x)) + \sum_k u_{a_k}(x; \phi(x)) \, (\phi_k)_{x_i}(x)$, e la somma è $0$. Quindi $\nabla v(x) = \nabla u(x; a)$ con $a = \phi(x)$, e $F(\nabla v, v, x) = F(\nabla u(x; a), u(x; a), x) = 0$.
:::

La funzione $v$ è un **inviluppo di soluzioni**. Se $u(\cdot; \cdot)$ è di classe $C^2$ e la matrice delle derivate seconde rispetto ad $a$ è invertibile in un punto dove vale l'@eq:phj-envelope, allora il teorema della funzione implicita dà $\phi$ intorno a quel punto.

Dove una famiglia liscia ha un massimo o un minimo rispetto ad $a$ in un punto interno ad $A$, la sua derivata rispetto ad $a$ è $0$. Per esempio, i fronti piani $x_1 \cos \theta + x_2 \sin \theta$ risolvono $|\nabla u| = 1$, e lo risolve anche il loro massimo $|x|$ rispetto a $\theta$ per $x \ne 0$. Quindi il minimo di una famiglia di soluzioni di solito è una soluzione. La formula della @sec:phj-hopf-lax è un minimo di questo tipo.

## L'equazione di Clairaut

L'equazione
$$ u = xu' + f(u') $$ {#eq:phj-clairaut}
per una funzione di una variabile, con $f$ di classe $C^1$, è l'equazione di Clairaut. Per ogni numero $a$ la retta $u = ax + f(a)$ è una soluzione, come si vede subito con $u' = a$. La condizione dell'@eq:phj-envelope è $x + f'(a) = 0$.

::: example ex:phj-clairaut (Tangenti di una parabola)
Sia $f(a) = -\frac{a^2}{4}$. Le rette sono $u = ax - \frac{a^2}{4}$, e la condizione dà $a = 2x$. L'inviluppo è $u = 2x^2 - x^2 = x^2$. Le rette sono le tangenti di questa parabola, come mostra la @fig:phj-envelope. L'equazione $u = xu' - \frac14 u'^2$ è $(u' - 2x)^2 = 4(x^2 - u)$. Quindi vicino a un punto sotto la parabola passano due soluzioni e non di più, le due tangenti. Sopra la parabola non c'è nessuna soluzione.
:::

::: figure fig:phj-envelope {fig=n9-phj-envelope width=0.7}
Le rette $u = ax - \frac{a^2}{4}$ per $a = -3, -\frac52, \dots, 3$, tutte soluzioni di $u = xu' - \frac14 u'^2$, e il loro inviluppo $u = x^2$. Ogni retta ha lo stesso valore e la stessa pendenza dell'inviluppo nel punto $x = \frac a2$.
:::

Una soluzione può anche seguire la parabola per un tratto e poi lasciarla lungo una tangente. Questa funzione è di classe $C^1$ e soddisfa l'equazione ovunque. Quindi il valore in un punto della parabola non determina una sola soluzione di classe $C^1$. Lì non possiamo risolvere l'@eq:phj-clairaut rispetto a $u'$, perché $F_p = x + f'(p)$ è $0$ proprio sull'inviluppo.

Non esistono altre soluzioni di classe $C^2$ oltre alle rette e agli inviluppi. La derivata dell'@eq:phj-clairaut è $(x + f'(u'))u'' = 0$. Dove il primo fattore non è $0$, $u'$ è costante e $u$ è una retta.

In più variabili la famiglia $u(x; a) = a \cdot x + f(a)$ di piani risolve $u = x \cdot \nabla u + f(\nabla u)$, e i suoi inviluppi danno soluzioni curve (@exr:phj-clairaut-plane).

::: check chk:phj-envelopes
1. Trova l'inviluppo delle rette $u = ax + \frac1a$, $a > 0$, per $x > 0$. Quale equazione risolve?
2. Le funzioni $u(x, t; a) = ax - \frac{a^2}{2}t$ risolvono $u_t + \frac12 (u_x)^2 = 0$. Trova il loro inviluppo per $t > 0$.
:::
