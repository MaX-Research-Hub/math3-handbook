---
title: Applicazioni polinomiali
source: content/G7-algebraic-varieties/01-affine-varieties/05-avar-maps.md
source_hash: "123fd248"
translator: agent
reviewed_by: ""
---

L'applicazione $t \mapsto (t^2 - 1, t^3 - t)$ della @sec:avar-opening manda una retta su una curva, e le sue coordinate sono polinomi. Ora studiamo queste applicazioni tra due varietà affini qualsiasi e dimostriamo che corrispondono agli omomorfismi di anelli.

## Applicazioni e pullback

::: definition def:avar-polynomial-map (Applicazione polinomiale e pullback)
Siano $X \subseteq \mathbb{A}^n$ e $Y \subseteq \mathbb{A}^m$ varietà affini. Un'**applicazione polinomiale tra varietà** $\varphi : X \to Y$ è un'applicazione della forma
$$ \varphi(p) = (f_1(p), \dots, f_m(p)) , \qquad f_1, \dots, f_m \in k[X] , $$
tale che $\varphi(p) \in Y$ per ogni $p \in X$. Per $g \in k[Y]$ la funzione $\varphi^*g = g \circ \varphi$ su $X$ è il **pullback di funzioni** lungo $\varphi$. Un'applicazione polinomiale è un isomorfismo se ammette un'inversa che è a sua volta un'applicazione polinomiale.
:::

::: lean def:avar-polynomial-map
:::

La funzione $\varphi^*g$ è $p \mapsto g(f_1(p), \dots, f_m(p))$, un polinomio negli $f_i$, quindi appartiene a $k[X]$. L'applicazione $\varphi^* : k[Y] \to k[X]$ è un omomorfismo di $k$-algebre, poiché le somme e i prodotti di funzioni si formano punto per punto. Va nella direzione opposta (@fig:avar-pullback): l'applicazione $\varphi$ trasporta punti da $X$ a $Y$, mentre $\varphi^*$ trasporta funzioni da $Y$ a $X$. Le funzioni coordinate $y_1, \dots, y_m$ di $Y$ hanno pullback $\varphi^*y_i = f_i$. Per una seconda applicazione polinomiale $\psi : Y \to Z$,
$$ (\psi \circ \varphi)^* = \varphi^* \circ \psi^* . $$ {#eq:avar-composition}

::: figure fig:avar-pullback {fig=g7-avar-pullback width=0.95}
L'applicazione $\varphi(t) = (t^2 - 1, t^3 - t)$ dalla retta alla cubica nodale $C$, e una funzione $g$ su $C$. Il pullback $\varphi^*g$ è una funzione sulla retta, con valore $g(\varphi(t))$ in $t$. I punti vanno da sinistra a destra, mentre $\varphi^*$ manda le funzioni da destra a sinistra.
:::

::: example ex:avar-first-maps (Tre applicazioni)
1. L'applicazione $\varphi : \mathbb{A}^1 \to V(y - x^2)$, $t \mapsto (t, t^2)$, ha l'inversa $(x, y) \mapsto x$. Quindi la parabola è isomorfa alla retta. Il pullback manda $x$ in $t$ e $y$ in $t^2$, ed è l'isomorfismo $k[x, y]/(y - x^2) \cong k[t]$.
2. La proiezione $\varphi : V(xy - 1) \to \mathbb{A}^1$, $(x, y) \mapsto x$, ha immagine $\mathbb{A}^1 \setminus \{0\}$, che non è chiusa. Il pullback $k[x] \to k[x, y]/(xy - 1)$ è iniettivo ma non suriettivo.
3. L'applicazione $\varphi : \mathbb{A}^2 \to \mathbb{A}^2$, $(a, b) \mapsto (a, ab)$, schiaccia la retta $a = 0$ sull'origine. La sua immagine è l'insieme dei punti $(c, d)$ con $c \neq 0$, insieme a $(0, 0)$. Questo insieme non è né aperto né chiuso. Il pullback manda $x$ in $x$ e $y$ in $xy$, ed è iniettivo.
:::

Un'applicazione polinomiale è continua. Per un ideale $J$ di $k[Y]$, un punto $p$ appartiene a $\varphi^{-1}(V(J))$ esattamente quando $g(\varphi(p)) = 0$ per ogni $g \in J$, quindi
$$ \varphi^{-1}(V(J)) = V(\varphi^*(J)) . $$ {#eq:avar-preimage}
Quindi la chiusura di $\varphi(X)$ è irriducibile quando $X$ è irriducibile. Infatti, sia $\overline{\varphi(X)} = Z_1 \cup Z_2$ con insiemi chiusi $Z_i$. Allora $X = \varphi^{-1}(Z_1) \cup \varphi^{-1}(Z_2)$, quindi una delle controimmagini è $X$. Allora $\varphi(X)$ è contenuta in quel $Z_i$, e lo è anche la sua chiusura.

## Le applicazioni sono omomorfismi

::: theorem thm:avar-pullback (Applicazioni polinomiali e omomorfismi) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points, so the bijection with the homomorphisms of coordinate rings has no statement there"}
Siano $X$ e $Y$ varietà affini. L'applicazione $\varphi \mapsto \varphi^*$ è una biiezione dalle applicazioni polinomiali $X \to Y$ agli omomorfismi di $k$-algebre $k[Y] \to k[X]$. Un'applicazione polinomiale $\varphi$ è un isomorfismo esattamente quando $\varphi^*$ è un isomorfismo.
:::

::: proof
Sia $Y \subseteq \mathbb{A}^m$ con funzioni coordinate $y_1, \dots, y_m$. Generano $k[Y]$ come $k$-algebra.

*Iniettività.* Le coordinate di $\varphi$ sono le funzioni $\varphi^*y_i$. Quindi $\varphi^*$ determina $\varphi$.

*Suriettività.* Sia $\alpha : k[Y] \to k[X]$ un omomorfismo di $k$-algebre e poni $f_i = \alpha(y_i)$. Considera l'applicazione $\varphi : X \to \mathbb{A}^m$ con $\varphi(p) = (f_1(p), \dots, f_m(p))$. Mostriamo che $\varphi(X) \subseteq Y$. Sia $G \in k[y_1, \dots, y_m]$ un polinomio in $I(Y)$. Allora $G(y_1, \dots, y_m) = 0$ in $k[Y]$. Poiché $\alpha$ è un omomorfismo di $k$-algebre,
$$ G(f_1, \dots, f_m) = \alpha(G(y_1, \dots, y_m)) = \alpha(0) = 0 \quad \text{in } k[X] . $$
Quindi $G(\varphi(p)) = 0$ per ogni $p \in X$ e ogni $G \in I(Y)$, il che significa $\varphi(p) \in V(I(Y)) = Y$. Quindi $\varphi$ è un'applicazione polinomiale $X \to Y$. Gli omomorfismi $\varphi^*$ e $\alpha$ coincidono sui generatori $y_i$, quindi $\varphi^* = \alpha$.

*Isomorfismi.* Se $\psi$ è un'inversa polinomiale di $\varphi$, allora l'@eq:avar-composition mostra che $\psi^*$ è un'inversa di $\varphi^*$. Viceversa, sia $\varphi^*$ un isomorfismo. La sua inversa $k[X] \to k[Y]$ è $\psi^*$ per un'applicazione polinomiale $\psi : Y \to X$. Allora $(\psi \circ \varphi)^* = \varphi^* \circ \psi^*$ è l'identità, che è il pullback dell'applicazione identità di $X$. Per iniettività, $\psi \circ \varphi$ è l'identità di $X$. Allo stesso modo $\varphi \circ \psi$ è l'identità di $Y$.
:::

Sui punti il teorema si legge nel modo seguente. Per $p \in X$ e $g \in k[Y]$ si ha $(\varphi^*g)(p) = g(\varphi(p))$, quindi
$$ (\varphi^*)^{-1}(\mathfrak{m}_p) = \mathfrak{m}_{\varphi(p)} . $$ {#eq:avar-point-map}
Quindi $\varphi$ è la restrizione dell'applicazione $\operatorname{Spec} k[X] \to \operatorname{Spec} k[Y]$ di A7, @prop:prsp-functorial, ai punti chiusi.

Quindi varietà isomorfe hanno anelli delle coordinate isomorfi, comunque stiano negli spazi affini. Quali anelli compaiono? Ogni $k$-algebra finitamente generata $A$ senza elementi nilpotenti diversi da $0$ è l'anello delle coordinate di una varietà (A7, @sec:nlst-strong): scrivi $A \cong k[x_1, \dots, x_n]/J$ con un ideale radicale $J$, e prendi $V(J)$.

## Leggere un'applicazione dal suo pullback

Un'applicazione polinomiale $\varphi : X \to Y$ si dice dominante se $\varphi(X)$ è densa in $Y$. La proiezione dell'iperbole sulla retta è dominante e non suriettiva.

::: proposition prop:avar-pullback-properties (Pullback iniettivi e suriettivi) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points, so the closure of the image and closed embeddings have no statement there"}
Sia $\varphi : X \to Y$ un'applicazione polinomiale tra varietà affini.

1. La chiusura di $\varphi(X)$ in $Y$ è $V(\ker \varphi^*)$. Quindi $\varphi$ è dominante esattamente quando $\varphi^*$ è iniettivo.
2. $\varphi$ è un isomorfismo da $X$ su una sottovarietà chiusa di $Y$ esattamente quando $\varphi^*$ è suriettivo.
:::

::: proof
1. Una funzione $g \in k[Y]$ si annulla su $\varphi(X)$ esattamente quando $\varphi^*g = g \circ \varphi$ è $0$. Quindi $I_Y(\varphi(X)) = \ker \varphi^*$, e la chiusura è $V(\ker \varphi^*)$ come nell'@eq:avar-closure. È $Y$ esattamente quando $\ker\varphi^* \subseteq I_Y(Y) = 0$.
2. Questa parte è l'@exr:avar-pullback-onto. La dimostrazione lì usa il @thm:avar-pullback.
:::

::: example ex:avar-cusp (Una biiezione che non è un isomorfismo)
Sia $\varphi : \mathbb{A}^1 \to \mathbb{A}^2$, $\varphi(t) = (t^2, t^3)$. L'immagine è la cubica cuspidale $Y = V(y^2 - x^3)$ (@fig:avar-cusp): se $b^2 = a^3$ con $a \neq 0$, allora $t = b/a$ soddisfa $t^2 = a$ e $t^3 = b$, e se $a = 0$, allora $b = 0$ e $t = 0$. Lo stesso calcolo mostra che $\varphi : \mathbb{A}^1 \to Y$ è una biiezione. Funziona in ogni caratteristica.

Il pullback $k[Y] \to k[t]$ è iniettivo, poiché $\varphi$ è suriettiva. La sua immagine è
$$ k[t^2, t^3] = \{ g \in k[t] : \text{il coefficiente di } t \text{ in } g \text{ è } 0 \} . $$ {#eq:avar-cusp-ring}
Infatti i prodotti di $t^2$ e $t^3$ hanno grado $0$ o almeno $2$, e ogni esponente $n \geq 2$ è della forma $2i + 3j$ con $i, j \geq 0$. Quindi $k[t^2, t^3]$ non ha elementi di grado $1$. Il pullback non è suriettivo, e per la @prop:avar-pullback-properties $\varphi$ non è un isomorfismo.

Non esiste nemmeno un altro isomorfismo tra $Y$ e $\mathbb{A}^1$. L'anello $k[t]$ è integralmente chiuso. L'anello $k[t^2, t^3]$ non lo è, poiché $t = t^3/t^2$ è radice di $z^2 - t^2$ e non appartiene all'anello (A7, @exr:intx-cusp).
:::

::: figure fig:avar-cusp {fig=g7-avar-cusp width=0.9}
L'applicazione $t \mapsto (t^2, t^3)$ dalla retta alla curva $y^2 = x^3$. Ogni punto della curva proviene da un singolo valore di $t$. In $t = 0$ tutte e due le coordinate hanno derivata $0$, e la curva ha un punto acuminato.
:::

L'applicazione dell'esempio è addirittura un omeomorfismo, poiché tutti e due gli spazi hanno la topologia cofinita (@sec:avar-dictionary). Quindi una varietà è qualcosa di più di uno spazio topologico: è uno spazio insieme alle sue funzioni.

::: example ex:avar-frobenius (L'applicazione di Frobenius)
Sia $k$ di caratteristica $p > 0$. L'applicazione $\Phi : \mathbb{A}^1 \to \mathbb{A}^1$, $\Phi(a) = a^p$, è una biiezione. È iniettiva, poiché $a^p - b^p = (a - b)^p$, e suriettiva, poiché $k$ è algebricamente chiuso. Il pullback $k[x] \to k[x]$ manda $x$ in $x^p$, e la sua immagine è $k[x^p]$. Quindi $\Phi$ non è un isomorfismo.
:::

::: check chk:avar-maps
1. Trova l'applicazione polinomiale $\varphi : \mathbb{A}^1 \to \mathbb{A}^2$ il cui pullback manda $x$ in $t + 1$ e $y$ in $t^2$. Trova l'equazione della sua immagine.
2. Dimostra che $(x, y) \mapsto (x, y + x^2)$ è un isomorfismo da $\mathbb{A}^2$ a $\mathbb{A}^2$.
3. Sia $\varphi : \mathbb{A}^2 \to \mathbb{A}^2$ l'applicazione $(a, b) \mapsto (a + b, \, a^2 + 2ab + b^2)$. Trova il nucleo di $\varphi^*$ e la chiusura dell'immagine.
:::
