---
title: Operatori di Fredholm e indice
source: content/N7-functional-analysis/09-compact-fredholm/07-fred-index.md
source_hash: "04d4c478"
translator: agent
reviewed_by: ""
---

Sia $F$ un'applicazione lineare da $\mathbb{K}^m$ a $\mathbb{K}^n$, di rango $r$. Il suo nucleo ha dimensione $m - r$ e la sua immagine ha codimensione $n - r$. La differenza $(m - r) - (n - r) = m - n$ non dipende da $F$. È la stessa per tutte le applicazioni tra i due spazi, e quindi resta uguale comunque cambi $F$. In dimensione infinita, la stessa differenza è definita per una classe di operatori, e non cambia per piccole perturbazioni né per perturbazioni compatte. Lo shift a destra $S$ ha nucleo $\{0\}$ e immagine di codimensione $1$, quindi la differenza è $-1$. La @fig:fred-index mostra $S$ e il suo aggiunto $S^*$.

::: figure fig:fred-index {fig=n7-fred-index width=0.95}
A sinistra: lo shift a destra $S$ manda $e_n$ in $e_{n+1}$. Il suo nucleo è $\{0\}$, e alla sua immagine manca la direzione $e_1$, quindi il suo cokernel ha dimensione $1$. A destra: lo shift a sinistra $S^*$ manda $e_{n+1}$ in $e_n$ ed $e_1$ in $0$. Il suo nucleo è generato da $e_1$, ed è suriettivo.
:::

## L'indice

::: definition def:fred-operator (Operatore di Fredholm)
Siano $X$ e $Y$ spazi di Banach. Un operatore $F \in B(X, Y)$ è un **operatore di Fredholm** se il suo nucleo $\ker F$ ha dimensione finita e la sua immagine $\operatorname{ran} F$ ha codimensione finita in $Y$.
:::

::: lean def:fred-operator
:::

::: definition def:fred-index (Indice)
Il cokernel di $F \in B(X, Y)$ è lo spazio quoziente $\operatorname{coker} F = Y / \operatorname{ran} F$. L'**indice di un operatore di Fredholm** $F$ è
$$ \operatorname{ind} F = \dim \ker F - \dim \operatorname{coker} F . $$
:::

::: lean def:fred-index
:::

La codimensione nella definizione è la dimensione del cokernel come spazio vettoriale, senza topologia. Il lemma seguente mostra che l'immagine è allora chiusa.

::: lemma lem:fred-closed-range (Un'immagine di codimensione finita è chiusa)
Siano $X$ e $Y$ spazi di Banach, e sia $F \in B(X, Y)$ con immagine di codimensione finita. Allora $\operatorname{ran} F$ è chiusa.
:::

::: proof
Siano $y_1, \dots, y_c \in Y$ le cui classi formano una base di $Y / \operatorname{ran} F$. Il nucleo di $F$ è chiuso, quindi $X / \ker F$ è uno spazio di Banach (per il @thm:bsp-quotient-banach), e $F$ induce su questo spazio un operatore limitato e iniettivo $\tilde F$, con $\tilde F(x + \ker F) = F x$. Definisci $\Phi \colon (X / \ker F) \times \mathbb{K}^c \to Y$ ponendo $\Phi(\xi, a) = \tilde F \xi + \sum_i a_i y_i$, con la norma $\lVert \xi \rVert + \sum_i |a_i|$ sul prodotto. $\Phi$ è limitata, lineare e biiettiva. Per il @thm:omap-bounded-inverse la sua inversa è limitata. Quindi $\operatorname{ran} F = \Phi \big( (X / \ker F) \times \{0\} \big)$ è la controimmagine di un insieme chiuso tramite l'applicazione limitata $\Phi^{-1}$, ed è chiusa.
:::

::: lean lem:fred-closed-range
:::

Quindi il cokernel di un operatore di Fredholm è uno spazio normato di dimensione finita. Ecco i primi esempi.

1. Un operatore invertibile ha indice $0$. Un operatore tra spazi di dimensione finita è di Fredholm, con indice $\dim X - \dim Y$.
2. Sia $T \in B(X)$ compatto, e sia $z \ne 0$. Per il @thm:fred-riesz e la @prop:fred-solvability, $z - T$ è un operatore di Fredholm, e il suo indice è $0$.
3. Sia $X_1$ un sottospazio chiuso di codimensione finita $c$ in $X$. L'inclusione di $X_1$ in $X$ è un operatore di Fredholm con indice $-c$.

::: proposition prop:fred-shift-index (L'indice degli shift)
Su $\ell^p$, con $1 \le p \le \infty$, lo shift a destra $S$ è un operatore di Fredholm con $\operatorname{ind} S = -1$, e lo shift a sinistra $S^*$ è un operatore di Fredholm con $\operatorname{ind} S^* = 1$.
:::

::: proof
$S$ è iniettivo, e la sua immagine è l'insieme degli $x$ con $x_1 = 0$. Questa immagine è il nucleo dell'applicazione $x \mapsto x_1$, quindi ha codimensione $1$. $S^*$ è suriettivo, poiché $S^* S = I$, e il suo nucleo è l'insieme degli $x$ con $x_k = 0$ per $k \ge 2$, generato da $e_1$.
:::

::: lean prop:fred-shift-index
:::

## Il prodotto e le piccole perturbazioni

::: proposition prop:fred-index-product (Indice di un prodotto)
Siano $X$, $Y$ e $Z$ spazi di Banach, e siano $F \in B(X, Y)$ e $G \in B(Y, Z)$ operatori di Fredholm. Allora $G F$ è un operatore di Fredholm, e $\operatorname{ind} (G F) = \operatorname{ind} F + \operatorname{ind} G$.
:::

::: proof
Sia $d = \dim(\ker G \cap \operatorname{ran} F)$. Il nucleo di $G F$ è l'insieme degli $x$ con $F x \in \ker G$. L'applicazione $F$ lo manda su $\ker G \cap \operatorname{ran} F$, con nucleo $\ker F$. Quindi $\dim \ker (G F) = \dim \ker F + d$. Per l'immagine, $Z / \operatorname{ran} (G F)$ ha dimensione $\dim \operatorname{coker} G + \dim \big( \operatorname{ran} G / G(\operatorname{ran} F) \big)$. L'applicazione $G$ induce una biiezione di $Y / (\operatorname{ran} F + \ker G)$ su $\operatorname{ran} G / G(\operatorname{ran} F)$. Lo spazio $(\operatorname{ran} F + \ker G) / \operatorname{ran} F$ ha dimensione $\dim \ker G - d$. Quindi
$$ \dim \operatorname{coker} (G F) = \dim \operatorname{coker} G + \dim \operatorname{coker} F - \dim \ker G + d . $$
Tutte e due le dimensioni sono finite, e la differenza è $\operatorname{ind} F + \operatorname{ind} G$.
:::

::: lean prop:fred-index-product
:::

::: proposition prop:fred-open (Gli operatori di Fredholm formano un insieme aperto)
Siano $X$ e $Y$ spazi di Banach, e sia $F \in B(X, Y)$ un operatore di Fredholm. Esiste un $\delta > 0$ tale che ogni $G \in B(X, Y)$ con $\lVert G - F \rVert < \delta$ è un operatore di Fredholm con $\operatorname{ind} G = \operatorname{ind} F$.
:::

::: proof
Scrivi $X = \ker F \oplus X_1$ con $X_1$ chiuso (per la @prop:hahn-finite-complemented), e $Y = \operatorname{ran} F \oplus Y_1$ con $\dim Y_1 = \dim \operatorname{coker} F$. Per $G \in B(X, Y)$ definisci $\Phi_G \colon X_1 \times Y_1 \to Y$ ponendo $\Phi_G(x, y) = G x + y$. L'applicazione $\Phi_F$ è limitata e biiettiva, quindi ha un'inversa limitata per il @thm:omap-bounded-inverse. Inoltre $\lVert \Phi_G - \Phi_F \rVert \le \lVert G - F \rVert$. Come nella dimostrazione del @cor:cmap-invertible-open, $\Phi_G = \Phi_F \big( I - \Phi_F^{-1} (\Phi_F - \Phi_G) \big)$ è invertibile se $\lVert G - F \rVert < \delta = 1 / \lVert \Phi_F^{-1} \rVert$. Fissa un $G$ di questo tipo, e sia $\iota$ l'inclusione di $X_1$ in $X$. Allora $G \iota$ è iniettiva, e la sua immagine $G(X_1) = \Phi_G(X_1 \times \{0\})$ ha come complementare $Y_1$. Quindi $G \iota$ è di Fredholm con indice $-\dim Y_1 = -\dim \operatorname{coker} F$. L'immagine di $G$ contiene $G(X_1)$, quindi ha codimensione finita. Il nucleo di $G$ incontra $X_1$ solo in $0$, quindi $\dim \ker G \le \dim \ker F$. Dunque $G$ è di Fredholm. Per il punto 3 dell'elenco qui sopra, $\iota$ ha indice $-\dim \ker F$. Per la @prop:fred-index-product, $\operatorname{ind} G = \operatorname{ind} (G \iota) - \operatorname{ind} \iota = \operatorname{ind} F$.
:::

::: lean prop:fred-open
:::

::: theorem thm:fred-index-stable (Le perturbazioni compatte conservano l'indice)
Siano $X$ e $Y$ spazi di Banach, sia $F \in B(X, Y)$ un operatore di Fredholm, e sia $T \in B(X, Y)$ compatto. Allora $F + T$ è un operatore di Fredholm, e $\operatorname{ind} (F + T) = \operatorname{ind} F$.
:::

::: proof
Siano $X_1$ e $Y_1$ come nell'ultima dimostrazione. L'applicazione $F$ manda $X_1$ biiettivamente sullo spazio di Banach $\operatorname{ran} F$ (chiuso per il @lem:fred-closed-range), quindi qui ha un inverso limitato. Sia $Q$ la proiezione di $Y$ su $\operatorname{ran} F$ lungo $Y_1$, limitata per il @thm:omap-complemented, e poni $G = (F|_{X_1})^{-1} Q \in B(Y, X)$. Allora
$$ G F = I - P_1 , \qquad F G = I - P_2 , $$
dove $P_1$ è la proiezione di $X$ su $\ker F$ lungo $X_1$, e $P_2 = I - Q$. Entrambi hanno rango finito. Quindi $G (F + T) = I - T_1$ e $(F + T) G = I - T_2$, con $T_1 = P_1 - G T$ e $T_2 = P_2 - T G$ compatti (per la @prop:fred-ideal). Ora $\ker (F + T) \subseteq \ker (I - T_1)$, che ha dimensione finita per il @thm:fred-riesz. Inoltre $\operatorname{ran} (F + T) \supseteq \operatorname{ran} (I - T_2)$, che ha codimensione finita per la @prop:fred-solvability. Quindi $F + T$ è di Fredholm.

Lo stesso vale per $F + t T$ con $0 \le t \le 1$. La funzione $t \mapsto \operatorname{ind} (F + t T)$ è localmente costante su $[0, 1]$, per la @prop:fred-open, poiché $\lVert (F + s T) - (F + t T) \rVert = |s - t| \lVert T \rVert$. L'insieme dei $t$ per cui assume il valore $\operatorname{ind} F$ è allora aperto e chiuso in $[0, 1]$, e contiene $0$. Poiché $[0, 1]$ è connesso, coincide con tutto $[0, 1]$.
:::

::: lean thm:fred-index-stable
:::

La dimostrazione contiene le due metà del teorema di Atkinson: un operatore $F \in B(X, Y)$ è di Fredholm esattamente quando esiste $G \in B(Y, X)$ tale che $G F - I$ e $F G - I$ siano compatti. Il primo paragrafo costruisce $G$ per un operatore di Fredholm $F$, e poi mostra, con $T = 0$, che se esiste un $G$ di questo tipo, allora $F$ è di Fredholm. Con $F = I$, il teorema dà di nuovo che $I - T$ ha indice $0$.

::: check chk:fred-index
1. Sia $P$ la proiezione ortogonale di $\ell^2$ sullo spazio generato da $e_1$. $P$ è un operatore di Fredholm? E $I - P$? Trova l'indice dove esiste.
2. Sia $F \in B(X)$ un operatore di Fredholm iniettivo con indice $0$. $F$ è invertibile?
3. Sia $F \in B(X, Y)$ un operatore di Fredholm, e sia $X_1 \subseteq X$ un sottospazio chiuso di codimensione finita $c$. La restrizione di $F$ a $X_1$ è un operatore di Fredholm? Qual è il suo indice?
:::
