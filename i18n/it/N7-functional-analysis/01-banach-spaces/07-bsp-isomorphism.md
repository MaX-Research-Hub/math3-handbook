---
title: Isomorfismi
source: content/N7-functional-analysis/01-banach-spaces/07-bsp-isomorphism.md
source_hash: "09a90b91"
translator: agent
reviewed_by: ""
---

Quando due spazi normati sono gli stessi? Due risposte sono naturali. Gli spazi possono avere gli stessi insiemi aperti e le stesse successioni convergenti dopo un cambiamento lineare dei nomi, oppure possono avere anche le stesse distanze.

::: definition def:bsp-isomorphism (Isomorfismo di spazi normati)
Un **isomorfismo di spazi normati** è una biiezione lineare $T \colon X \to Y$ con costanti $0 < a \le b$ tale che
$$ a \lVert x \rVert \le \lVert T x \rVert \le b \lVert x \rVert \quad \text{per ogni } x \in X . $$
Se esiste $T$ di questo tipo, $X$ e $Y$ sono isomorfi. Se $T$ conserva la norma, $\lVert T x \rVert = \lVert x \rVert$, è un isomorfismo isometrico e gli spazi sono isometrici.
:::

::: lean def:bsp-isomorphism
:::

Per il @thm:nsp-bounded-continuous, la disuguaglianza di destra dice che $T$ è continua, e quella di sinistra dice che $T^{-1}$ è continua con $\lVert T^{-1} \rVert \le 1/a$. Quindi un isomorfismo è una biiezione lineare continua nei due versi. In uno spazio di dimensione finita due norme qualsiasi sono equivalenti (@prop:nsp-norms-equivalent), quindi ogni biiezione lineare tra due spazi normati di dimensione $n$ è un isomorfismo (@cor:nsp-finite-dim). Un isomorfismo conserva la completezza, la separabilità e la proprietà di avere una base di Schauder. Un isomorfismo isometrico conserva anche la forma della palla unitaria, per esempio la convessità stretta.

## Gli spazi $c$ e $c_0$

::: proposition prop:bsp-c-c0 (Successioni convergenti e successioni infinitesime)
Lo spazio $c$ delle successioni convergenti è isomorfo a $c_0$, tramite un isomorfismo $T$ con $\lVert T \rVert \le 2$ e $\lVert T^{-1} \rVert \le 2$. I due spazi non sono isometrici.
:::

::: proof
Per $x \in c$ con limite $L$, sia $T x = (L, x_1 - L, x_2 - L, \ldots)$. È lineare, e $T x \in c_0$. Ogni termine ha valore assoluto al più $2 \lVert x \rVert_\infty$, poiché $|L| \le \lVert x \rVert_\infty$. Per $y \in c_0$, la successione $S y$ con termini $(S y)_n = y_{n+1} + y_1$ converge a $y_1$, e $T S y = y$, $S T x = x$. Inoltre $\lVert S y \rVert_\infty \le 2 \lVert y \rVert_\infty$. Quindi $T$ è un isomorfismo con $T^{-1} = S$.

Un punto $u$ di un insieme convesso $K$ è un punto estremo di $K$ se non è il punto medio di due punti distinti di $K$; la Sezione 7.7 studia questi punti. Un isomorfismo isometrico manda la palla unitaria sulla palla unitaria e conserva i punti medi, quindi manda punti estremi in punti estremi. Il punto $\mathbf{1} = (1, 1, \ldots)$ è un punto estremo della palla unitaria di $c$. Infatti, se $\mathbf{1} = \frac12 (y + z)$ con $|y_n|, |z_n| \le 1$, allora $y_n = z_n = 1$ per ogni $n$. La palla unitaria di $c_0$ non ha punti estremi. Se $x$ sta in questa palla, $x_n \to 0$, quindi esiste $N$ con $|x_N| < \frac12$. Allora $x \pm \frac12 e_N$ sono due punti distinti della palla con punto medio $x$.
:::

::: lean prop:bsp-c-c0
:::

La decomposizione che sta dietro a $T$ è $x = (x - L \mathbf{1}) + L \mathbf{1}$, che scrive $c$ come $c_0$ più la retta per $\mathbf{1}$, come nella @sec:bsp-quotient. Quindi $T$ mette la coordinata lungo $\mathbf{1}$ al primo posto di una successione che tende a $0$. Nella base $\mathbf{1}, e_1, e_2, \ldots$ di $c$ (@exr:bsp-basis-c), $T$ elenca i coefficienti di $x$.

::: example ex:bsp-c-c0-attained (Le maggiorazioni sono raggiunte)
Sia $x_n = 1 - \frac2n$, quindi $x = (-1, 0, \frac13, \frac12, \frac35, \ldots)$. Converge a $L = 1$, e $\lVert x \rVert_\infty = 1$, raggiunto in $n = 1$. La sua immagine ha termini $(T x)_{n+1} = x_n - 1 = -\frac2n$:
$$ T x = (1, -2, -1, -\tfrac23, -\tfrac12, -\tfrac25, \ldots) . $$
Quindi $\lVert T x \rVert_\infty = 2 = 2 \lVert x \rVert_\infty$, e $\lVert T \rVert = 2$, raggiunto in $x$. La @fig:bsp-c-c0 mostra $x$ e $T x$. Per l'inversa, $y = (1, 1, 0, 0, \ldots) \in c_0$ ha $T^{-1} y = (y_{n+1} + y_1)_n = (2, 1, 1, \ldots)$. Quindi $\lVert T^{-1} y \rVert_\infty = 2 = 2 \lVert y \rVert_\infty$, e $\lVert T^{-1} \rVert = 2$ è anch'esso raggiunto.
:::

::: figure fig:bsp-c-c0 {fig=n7-bsp-c-c0 width=0.95}
A sinistra: i primi dodici termini della successione convergente $x_n = 1 - 2/n$, che crescono verso il limite $L = 1$ (linea tratteggiata). A destra: i primi tredici termini di $T x$, che tende a $0$. Il primo termine è $L$, e il secondo termine $x_1 - L = -2$ dà $\lVert T x \rVert_\infty = 2 \lVert x \rVert_\infty$.
:::

## La domanda di Banach

Banach chiese nel suo libro quali spazi di Banach separabili di dimensione infinita siano isomorfi tra loro [@banach1932]. Il numero
$$ d(X, Y) = \inf \{ \lVert T \rVert \, \lVert T^{-1} \rVert : T \colon X \to Y \text{ un isomorfismo} \} $$
misura quanto due spazi isomorfi sono lontani dall'essere isometrici. Oggi si chiama distanza di Banach-Mazur. Per la @prop:bsp-c-c0, $d(c, c_0) \le 4$. L'@exr:bsp-c-c0-norms modifica il primo termine di $T$ e migliora la stima in $d(c, c_0) \le 3$, e mostra che $\lVert S \rVert \, \lVert S^{-1} \rVert > 1$ per ogni isomorfismo $S$ di $c$ su $c_0$. Di questa distanza qui diamo solo il nome.

::: check chk:bsp-isomorphism
1. Calcola $T x$ per la successione $x$ con $x_n = 1 + \frac1n$, con $T$ come nella dimostrazione della @prop:bsp-c-c0.
2. Dimostra che $(1, 0, 0, \ldots)$ non è un punto estremo della palla unitaria di $c$.
3. Perché uno spazio di Banach non è mai isomorfo a uno spazio normato non completo?
:::
