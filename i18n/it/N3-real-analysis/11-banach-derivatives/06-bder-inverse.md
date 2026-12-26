---
title: Il teorema della funzione inversa
source: content/N3-real-analysis/11-banach-derivatives/06-bder-inverse.md
source_hash: "096f4056"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare limitata $A$ con inversa limitata è una biiezione di $X$ su $Y$. Un'applicazione di classe $C^1$ è vicina alla sua derivata vicino a un punto. Il teorema della funzione inversa afferma che vicino al punto c'è ancora una biiezione, quando $Df(a)$ ha un'inversa limitata. Risolviamo $f(x) = y$ con il principio delle contrazioni del Capitolo 8, e la dimostrazione dà raggi espliciti.

## Inverse locali

::: definition def:bder-local-inverse (Inversa locale)
Sia $U \subseteq X$ aperto, sia $f \colon U \to Y$ e sia $a \in U$. Sia $U_0 \subseteq U$ un insieme aperto che contiene $a$, e sia $V_0 \subseteq Y$ un insieme aperto che contiene $f(a)$, tali che $f$ sia una biiezione di $U_0$ su $V_0$. L'inversa $g \colon V_0 \to U_0$ di questa biiezione è un'**inversa locale** di $f$ in $a$.
:::

::: lean def:bder-local-inverse
:::

Un'inversa locale descrive tutte le soluzioni $x \in U_0$ dell'equazione $f(x) = y$ per $y \in V_0$: ce n'è esattamente una, ed è $g(y)$. Altre soluzioni possono trovarsi fuori da $U_0$.

## Il teorema

L'idea della dimostrazione è nella @fig:bder-contraction-inverse. Sia $A = Df(a)$. Per risolvere $f(x) = y$ sostituiamo $f$ con la sua parte lineare e correggiamo: $x_{k+1} = x_k + A^{-1}(y - f(x_k))$. Questa è l'iterazione dell'applicazione $\varphi_y(x) = x + A^{-1}(y - f(x))$, i cui punti fissi sono le soluzioni. La sua derivata $I - A^{-1} Df(x)$ è piccola vicino ad $a$, quindi lì $\varphi_y$ è una contrazione.

::: figure fig:bder-contraction-inverse {fig=n3-bder-contraction-inverse width=0.9}
La contrazione per $f(x) = x^3 + x$ vicino ad $a = 1$, dove $f(a) = 2$ e $A = f'(1) = 4$. (a) Il grafico di $f$ e la retta all'altezza $y = 2.3$, che interseca il grafico nella regione colorata. (b) L'applicazione $\varphi(x) = x + (2.3 - f(x))/4$ su $[0.6, 1.4]$, dove $|\varphi'| \le 0.72$. Le iterate da $0.6$ convergono al punto fisso $1.0712$, la soluzione di $f(x) = 2.3$.
:::

::: theorem thm:bder-inverse-function (Teorema della funzione inversa)
Siano $X$ e $Y$ spazi di Banach, sia $U \subseteq X$ aperto e sia $f \colon U \to Y$ un'applicazione di classe $C^1$. Sia $a \in U$ e supponiamo che $Df(a)$ sia invertibile. Allora $f$ ammette un'inversa locale $g \colon V_0 \to U_0$ in $a$. L'applicazione $g$ è di classe $C^1$ e
$$ Dg(y) = Df(g(y))^{-1} \qquad \text{per } y \in V_0 . $$ {#eq:bder-inverse-derivative-g}
:::

::: proof
*Passo 1: il raggio.* Sia $A = Df(a)$ e $\beta = \lVert A^{-1} \rVert$. Poiché $Df$ è continua e $U$ è aperto, esiste $r > 0$ tale che la palla chiusa $\bar B = \bar B(a, r)$ è contenuta in $U$ e
$$ \lVert Df(x) - A \rVert \le \frac{1}{2\beta} \qquad \text{per } x \in \bar B . $$ {#eq:bder-inverse-radius}

*Passo 2: la contrazione.* Per $y \in Y$ sia $\varphi_y(x) = x + A^{-1}(y - f(x))$ su $U$. Poiché $A^{-1}$ è iniettiva, $\varphi_y(x) = x$ esattamente quando $f(x) = y$. La derivata è $D\varphi_y(x) = I - A^{-1} Df(x) = A^{-1}(A - Df(x))$, di norma al più $\beta / (2\beta) = \frac12$ su $\bar B$. La palla è convessa, quindi per il @thm:bder-mean-value si ha
$$ \lVert \varphi_y(x) - \varphi_y(x') \rVert \le \tfrac12 \lVert x - x' \rVert \qquad \text{per } x, x' \in \bar B . $$

*Passo 3: una stima dal basso.* Per $x, x' \in \bar B$ si ha $x - x' = \varphi_y(x) - \varphi_y(x') + A^{-1}(f(x) - f(x'))$, quindi $\lVert x - x' \rVert \le \frac12 \lVert x - x' \rVert + \beta \lVert f(x) - f(x') \rVert$. Dunque
$$ \lVert x - x' \rVert \le 2 \beta \, \lVert f(x) - f(x') \rVert \qquad \text{per } x, x' \in \bar B . $$ {#eq:bder-inverse-lower}
In particolare $f$ è iniettiva su $\bar B$.

*Passo 4: le soluzioni.* Sia $V_0 = B(f(a), r / (2\beta))$ e sia $y \in V_0$. Per $x \in \bar B$,
$$ \lVert \varphi_y(x) - a \rVert \le \lVert \varphi_y(x) - \varphi_y(a) \rVert + \lVert \varphi_y(a) - a \rVert \le \tfrac12 r + \beta \lVert y - f(a) \rVert < r . $$
Quindi $\varphi_y$ manda $\bar B$ nella palla aperta $B(a, r)$. La palla chiusa $\bar B$ è un sottoinsieme chiuso di uno spazio di Banach, quindi è completa, e il @thm:cmap-banach fornisce un punto fisso $x \in \bar B$. Appartiene a $B(a, r)$, poiché $x = \varphi_y(x)$. Dunque ogni $y \in V_0$ è uguale a $f(x)$ per un unico $x \in \bar B$, e questo $x$ appartiene a $B(a, r)$. Sia $U_0 = B(a, r) \cap f^{-1}(V_0)$. È aperto, poiché $f$ è continua, e contiene $a$. L'applicazione $f$ è una biiezione di $U_0$ su $V_0$ e indichiamo con $g \colon V_0 \to U_0$ la sua inversa. Per l'@eq:bder-inverse-lower, $\lVert g(y) - g(y') \rVert \le 2\beta \lVert y - y' \rVert$, quindi $g$ è continua.

*Passo 5: la derivata di $g$.* Sia $y \in V_0$ e $x = g(y)$. Per l'@eq:bder-inverse-radius e la @prop:bder-inverse-operators, $B = Df(x)$ è invertibile con $\lVert B^{-1} \rVert \le 2\beta$. Per $k$ piccolo sia $h = g(y + k) - x$, così che $f(x + h) = y + k$ e $\lVert h \rVert \le 2\beta \lVert k \rVert$. Sia $r_x$ il resto di $f$ in $x$. Allora
$$ g(y + k) - g(y) - B^{-1} k = h - B^{-1}\big( f(x + h) - f(x) \big) = -B^{-1} r_x(h) . $$
Sia $\varepsilon > 0$. Per $k$ piccolo, $h$ è piccolo, $\lVert r_x(h) \rVert \le \varepsilon \lVert h \rVert$, e il secondo membro ha norma al massimo $2\beta \varepsilon \cdot 2\beta \lVert k \rVert$. Quindi $g$ è differenziabile in $y$ con $Dg(y) = B^{-1}$, il che è l'@eq:bder-inverse-derivative-g.

*Passo 6: continuità.* L'applicazione $Dg$ è la composizione di $g$, di $Df$ e dell'inversione $B \mapsto B^{-1}$. Tutte e tre sono continue, quest'ultima per la @prop:bder-inverse-operators. Dunque $g$ è di classe $C^1$.
:::

::: lean thm:bder-inverse-function
:::

La dimostrazione fornisce i raggi a partire da due numeri: la norma $\beta$ di $A^{-1}$ e un raggio su cui $Df$ resta entro $1/(2\beta)$ da $A$. La @fig:bder-inverse-balls li mostra per il quadrato complesso.

::: figure fig:bder-inverse-balls {fig=n3-bder-inverse-balls width=0.8}
I raggi della dimostrazione per $f(z) = z^2$ su $\mathbb{C} = \mathbb{R}^2$ in $a = 1 + 0.5i$. Qui $Df(p) h = 2 p h$, $\beta = 1/|2a| = 1/\sqrt5$ e $\lVert Df(p) - Df(a) \rVert = 2 |p - a|$, quindi $r = \sqrt5 / 4$. (a) La palla $B(a, r)$ e, colorato, l'insieme $U_0$. (b) L'immagine $f(B(a, r))$ e la palla $V_0$ di raggio $r/(2\beta) = 5/8$ centrata in $f(a) = 0.75 + i$, tratteggiata.
:::

Il teorema dà un'inversa locale, non globale, anche quando $Df(x)$ è invertibile per ogni $x$.

::: pitfall
L'esponenziale $f(z) = e^z$ su $\mathbb{C} = \mathbb{R}^2$ ha derivata $h \mapsto e^z h$, che è invertibile in ogni $z$. Dunque $f$ ha un'inversa locale in ogni punto, un ramo del logaritmo. Ma $f$ non è iniettiva, poiché $e^{z + 2\pi i} = e^z$. Un'inversa globale richiede condizioni aggiuntive. Per esempio, se $f$ è di classe $C^1$ su tutto $X$ e $\lVert Df(x) - A \rVert \le 1/(2 \lVert A^{-1} \rVert)$ per ogni $x$ e per un'applicazione invertibile $A$, allora $f$ è una biiezione di $X$ su $Y$ (@exr:bder-global-inverse).
:::

## Un'equazione differenziale

Il teorema vale per applicazioni tra spazi di funzioni. Risolve un'equazione non lineare vicino a una soluzione nota quando l'equazione linearizzata ha un'inversa limitata.

::: example ex:bder-riccati (Un'equazione di Riccati)
Sia $X = \{ u \in C^1[0, 1] : u(0) = 0 \}$ con la norma $\lVert u \rVert_{C^1} = \lVert u \rVert_\infty + \lVert u' \rVert_\infty$. È un sottospazio chiuso dello spazio di Banach $C^1[0, 1]$ della @prop:nsp-derivative-limit, quindi è completo. Sia $Y = C[0, 1]$ e sia
$$ F(u) = u' + u^2 . $$
L'applicazione $u \mapsto u'$ è lineare e limitata, e $u \mapsto u^2$ è il prodotto bilineare limitato dell'@ex:bder-linear-bilinear. Dunque $F$ è di classe $C^1$ con $DF(u) h = h' + 2 u h$. In $u = 0$ la derivata $DF(0) h = h'$ ha inversa $c \mapsto \int_0^x c$, e $\lVert \int_0^x c \rVert_{C^1} \le 2 \lVert c \rVert_\infty$. Per il @thm:bder-inverse-function, per ogni $c \in C[0, 1]$ con norma del sup abbastanza piccola il problema
$$ u' + u^2 = c , \qquad u(0) = 0 $$
ha esattamente una soluzione $u$ vicina a $0$ in $X$, e $u$ dipende da $c$ come applicazione di classe $C^1$. Per una costante $c > 0$ la soluzione è $u(x) = \sqrt{c} \tanh(\sqrt{c} \, x)$. Per una costante $c < 0$ è $u(x) = -\sqrt{|c|} \tan(\sqrt{|c|} \, x)$, che esiste su $[0, 1]$ solo per $c > -\pi^2/4$. Per $c \le -\pi^2/4$ non esiste soluzione su $[0, 1]$. Dunque il teorema è locale anche in $c$.
:::

::: check chk:bder-inverse
1. Sia $f(x) = x^3 + x$ vicino ad $a = 1$, come nella @fig:bder-contraction-inverse. Calcola $g'(2)$ per l'inversa locale $g$.
2. Sia $f(x) = x^2$ su $\mathbb{R}$. Dove il teorema fornisce un'inversa locale? Esiste un'inversa locale in $0$?
3. Per l'applicazione di Riccati $F$ dell'@ex:bder-riccati, calcola $DG(0)$ per l'inversa locale $G$ di $F$ in $0$.
:::
