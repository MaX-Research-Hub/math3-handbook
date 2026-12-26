---
title: Valutazione e legge esponenziale
source: content/G1-topology/12-function-spaces/04-fsp-evaluation.md
source_hash: "838fad39"
translator: agent
reviewed_by: ""
---

Uno spazio di applicazioni è utile quando si può calcolare con i suoi punti: valutare un'applicazione in un punto, e passare da un'applicazione di due variabili a una famiglia di applicazioni di una variabile e viceversa.

::: definition def:fsp-evaluation (Applicazione di valutazione)
Siano $X$ e $Y$ spazi. L'**applicazione di valutazione** è $\operatorname{ev} \colon C(X, Y) \times X \to Y$, $\operatorname{ev}(f, x) = f(x)$.
:::

::: lean def:fsp-evaluation
:::

Per ogni $f$ fissata l'applicazione $x \mapsto f(x)$ è continua, e per ogni $x$ fissato l'applicazione $f \mapsto f(x)$ è continua, poiché $V(\{ x \}, U)$ è aperto. La continuità nelle due variabili insieme richiede una condizione su $X$.

::: theorem thm:fsp-evaluation (La valutazione è continua)
Se $X$ è uno spazio di Hausdorff localmente compatto, allora $\operatorname{ev} \colon C(X, Y) \times X \to Y$ è continua per ogni spazio $Y$.
:::

::: proof
Sia $(f, x) \in C(X, Y) \times X$ e sia $W$ un insieme aperto di $Y$ con $f(x) \in W$. L'insieme $f^{-1}(W)$ è aperto e contiene $x$. Per il @lem:cplt-lch-closures esiste un aperto $V \ni x$ con $\overline{V}$ compatto e $\overline{V} \subseteq f^{-1}(W)$. Allora $V(\overline{V}, W) \times V$ è un intorno aperto di $(f, x)$. Se $(g, y)$ appartiene a questo intorno, $g(y) \in g(\overline{V}) \subseteq W$. Quindi $\operatorname{ev}$ manda questo intorno in $W$.
:::

::: lean thm:fsp-evaluation
:::

La condizione serve: per $X = \mathbb{Q}$ e $Y = \mathbb{R}$, la valutazione non è continua (@exr:fsp-eval-rationals). Sia $f \colon X \times Y \to Z$ un'applicazione di due variabili. Per ogni $x$ sia $\hat{f}(x) \colon Y \to Z$ l'applicazione $y \mapsto f(x, y)$. Quindi $\hat{f}$ manda un punto di $X$ in un'applicazione, e $\hat{f}(x)(y) = f(x, y)$.

::: theorem thm:fsp-exponential-law (Legge esponenziale)
Siano $X$, $Y$ e $Z$ spazi e $f \colon X \times Y \to Z$ un'applicazione.

1. Se $f$ è continua, allora ogni $\hat{f}(x)$ è continua e $\hat{f} \colon X \to C(Y, Z)$ è continua.
2. Se $Y$ è uno spazio di Hausdorff localmente compatto e $\hat{f} \colon X \to C(Y, Z)$ è continua, allora $f$ è continua.
:::

::: proof
1. L'applicazione $\hat{f}(x)$ è $f$ composta con l'applicazione continua $y \mapsto (x, y)$. Sia $x \in X$ con $\hat{f}(x) \in V(K, U)$, cioè $f(\{ x \} \times K) \subseteq U$. L'insieme $f^{-1}(U)$ è aperto e contiene $\{ x \} \times K$. Per il lemma del tubo (@thm:tcpt-tube) esiste un aperto $N \ni x$ con $N \times K \subseteq f^{-1}(U)$. Allora $\hat{f}(N) \subseteq V(K, U)$. Quindi la controimmagine di ogni insieme della sottobase è aperta.
2. L'applicazione $f$ è la composizione di $\hat{f} \times \mathrm{id}_Y \colon X \times Y \to C(Y, Z) \times Y$ con $\operatorname{ev}$, e $\operatorname{ev}$ è continua per il @thm:fsp-evaluation.
:::

::: lean thm:fsp-exponential-law
:::

Quindi per $Y$ di Hausdorff localmente compatto l'applicazione $f \mapsto \hat{f}$ è una biiezione da $C(X \times Y, Z)$ a $C(X, C(Y, Z))$. Scrivi $Z^Y$ per l'insieme delle applicazioni: la legge diventa $Z^{X \times Y} = (Z^Y)^X$, come per le potenze dei numeri. Da qui viene il nome (@fig:fsp-curry). L'informatica chiama $\hat{f}$ la forma *curried* di $f$, in onore di Haskell Curry.

::: figure fig:fsp-curry {fig=g1-fsp-curry width=0.75}
La legge esponenziale. Un'applicazione continua $f$ di due variabili dà l'applicazione continua $\hat{f}$ nello spazio delle applicazioni, e $f$ si ritrova da $\hat{f}$ con la valutazione: $f = \operatorname{ev} \circ (\hat{f} \times \mathrm{id}_Y)$. Per tornare indietro serve uno spazio $Y$ di Hausdorff localmente compatto.
:::

## Omotopie come cammini

Scrivi $I = [0, 1]$.

::: definition def:fsp-homotopy (Omotopia)
Siano $f, g \colon X \to Y$ continue. Un'**omotopia** da $f$ a $g$ è un'applicazione continua $H \colon X \times I \to Y$ con $H(x, 0) = f(x)$ e $H(x, 1) = g(x)$ per ogni $x$. Le applicazioni $f$ e $g$ sono **omotopiche** quando esiste un'omotopia da $f$ a $g$.
:::

::: lean def:fsp-homotopy
:::

Le applicazioni $H_t = H(\cdot, t)$ deformano $f$ in $g$ al variare di $t$ da $0$ a $1$ (@fig:fsp-homotopy). Per esempio, due applicazioni qualsiasi $f, g \colon X \to \mathbb{R}^n$ sono omotopiche con $H(x, t) = (1 - t) f(x) + t g(x)$.

::: figure fig:fsp-homotopy {fig=g1-fsp-homotopy width=0.9}
Un'omotopia tra due lacci nel piano disegnata in fotogrammi: le applicazioni $H_t \colon S^1 \to \mathbb{R}^2$ per $t = 0, 1/4, 1/2, 3/4, 1$. Il laccio $f = H_0$ è una circonferenza e $g = H_1$ è un'ellisse più piccola. Il cammino $t \mapsto H_t$ si svolge nello spazio $C(S^1, \mathbb{R}^2)$.
:::

::: proposition prop:fsp-homotopy-paths (Le omotopie sono cammini)
Sia $X$ uno spazio di Hausdorff localmente compatto e $Y$ uno spazio. Due applicazioni $f, g \in C(X, Y)$ sono omotopiche se e solo se c'è un cammino in $C(X, Y)$ che le collega. Quindi le classi di applicazioni omotopiche sono le componenti per archi di $C(X, Y)$.
:::

::: proof
Scambia i fattori: un'applicazione $H \colon X \times I \to Y$ è l'applicazione $(t, x) \mapsto H(x, t)$ su $I \times X$. Per la parte 1 del @thm:fsp-exponential-law un'omotopia $H$ dà il cammino continuo $t \mapsto H_t$ in $C(X, Y)$ da $f$ a $g$. Viceversa, sia $\gamma \colon I \to C(X, Y)$ un cammino da $f$ a $g$. Per la parte 2, con $X$ come fattore localmente compatto, l'applicazione $(t, x) \mapsto \gamma(t)(x)$ è continua, ed è un'omotopia da $f$ a $g$. L'ultima frase viene dalla @def:tcon-path-component.
:::

::: lean prop:fsp-homotopy-paths
:::

La prima metà della dimostrazione non richiede condizioni su $X$. Per $X$ di Hausdorff localmente compatto la proposizione mostra anche che essere omotopiche è una relazione di equivalenza, poiché lo è essere collegati da un cammino. Una dimostrazione diretta incolla le omotopie e vale per ogni $X$. G5 studia le classi di omotopia dei lacci e il gruppo che formano.

::: check chk:fsp-evaluation
1. Per $f(x, y) = x y$ su $\mathbb{R} \times \mathbb{R}$, quanto vale $\hat{f}(2)$?
2. Scrivi un'omotopia dall'identità di $\mathbb{R}^2$ all'applicazione costante $0$.
3. Sia $\gamma(t)(x) = t x$ su $X = \mathbb{R}$. L'applicazione $\gamma$ è un cammino in $C(\mathbb{R}, \mathbb{R})$? È un cammino rispetto alla metrica uniforme?
:::
