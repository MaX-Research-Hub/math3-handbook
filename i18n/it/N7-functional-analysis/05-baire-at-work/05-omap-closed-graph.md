---
title: Il teorema del grafico chiuso
source: content/N7-functional-analysis/05-baire-at-work/05-omap-closed-graph.md
source_hash: "2cf73946"
translator: agent
reviewed_by: ""
---

Per dimostrare che un'applicazione lineare $T$ è limitata, dobbiamo mostrare che $x_n \to x$ implica $T x_n \to T x$. Il teorema del grafico chiuso ci permette di supporre che $T x_n$ converga, e allora ci basta identificare il limite. Molti operatori dell'analisi agiscono solo su un sottospazio, quindi ammettiamo un dominio più piccolo dello spazio.

## Operatori chiusi

Siano $X$ e $Y$ spazi normati. Il prodotto $X \times Y$ ha la norma $\lVert (x, y) \rVert = \lVert x \rVert + \lVert y \rVert$. Una successione converge in $X \times Y$ esattamente quando convergono entrambe le coordinate, e se $X$ e $Y$ sono spazi di Banach, anche $X \times Y$ lo è.

::: definition def:omap-closed-operator (Operatore chiuso)
Siano $X$ e $Y$ spazi normati, sia $\operatorname{dom} T$ un sottospazio di $X$, e sia $T \colon \operatorname{dom} T \to Y$ lineare. Il grafico di $T$ è $\Gamma_T = \{ (x, T x) : x \in \operatorname{dom} T \} \subseteq X \times Y$. L'operatore $T$ è un **operatore chiuso** se $\Gamma_T$ è chiuso in $X \times Y$.
:::

::: lean def:omap-closed-operator
:::

Quindi $T$ è un operatore chiuso quando ha questa proprietà: se $x_n \in \operatorname{dom} T$, $x_n \to x$ e $T x_n \to y$, allora $x \in \operatorname{dom} T$ e $T x = y$. Un operatore limitato su tutto $X$ è un operatore chiuso. La continuità richiede che $T x_n$ converga e abbia il limite giusto. Per un operatore chiuso basta che il limite, se esiste, sia quello giusto.

La norma del grafico di $T$ è $\lVert x \rVert_T = \lVert x \rVert + \lVert T x \rVert$ su $\operatorname{dom} T$. L'applicazione $x \mapsto (x, T x)$ è un'isometria di $\operatorname{dom} T$ munito della norma del grafico su $\Gamma_T$. Quindi se $X$ e $Y$ sono spazi di Banach, $T$ è un operatore chiuso esattamente quando la norma del grafico rende $\operatorname{dom} T$ completo. Per questa norma $T$ ha norma al più $1$, poiché $\lVert T x \rVert \le \lVert x \rVert_T$. Quindi un operatore chiuso diventa un operatore limitato quando si dà al suo dominio la norma più forte.

::: theorem thm:omap-closed-graph (Teorema del grafico chiuso)
Siano $X$ e $Y$ spazi di Banach, e sia $T \colon X \to Y$ un'applicazione lineare su tutto $X$. Se $T$ è un operatore chiuso, allora $T$ è limitato.
:::

::: proof
Il grafico $\Gamma_T$ è un sottospazio chiuso dello spazio di Banach $X \times Y$, quindi è uno spazio di Banach. L'applicazione $\Pi (x, T x) = x$ è lineare da $\Gamma_T$ su $X$, iniettiva e limitata, poiché $\lVert x \rVert \le \lVert x \rVert + \lVert T x \rVert$. Quindi il @thm:omap-bounded-inverse dà una costante $C$ per la norma della sua inversa $x \mapsto (x, T x)$. Allora $\lVert x \rVert + \lVert T x \rVert \le C \lVert x \rVert$, e $\lVert T x \rVert \le C \lVert x \rVert$.
:::

::: lean thm:omap-closed-graph
:::

Questo è il **teorema del grafico chiuso**. La @fig:omap-closed-graph mostra la dimostrazione nel piano.

::: figure fig:omap-closed-graph {fig=n7-omap-closed-graph width=0.5}
La dimostrazione del teorema del grafico chiuso. Il grafico $\Gamma_T$ è un insieme chiuso in $X \times Y$, quindi contiene il limite $(x, T x)$ dei suoi punti, e $\Gamma_T$ è uno spazio di Banach. La proiezione $\Pi$ manda $\Gamma_T$ su $X$ in modo iniettivo, e la sua inversa $x \mapsto (x, T x)$ è un operatore limitato.
:::

## La derivata

La derivata è il primo esempio di operatore chiuso non limitato.

::: proposition prop:omap-derivative-closed (La derivata è chiusa)
Sia $D f = f'$ con $\operatorname{dom} D = C^1[0, 1]$, come operatore da $C[0, 1]$ a $C[0, 1]$, entrambi con la norma del sup.

1. $D$ è un operatore chiuso.
2. $D$ non è un operatore limitato.
3. La restrizione di $D$ ai polinomi non è un operatore chiuso.
:::

::: proof
1. L'@exr:omap-derivative-closed chiede di dimostrare questa parte.
2. Sia $f_n(x) = \sin(n x)/n$. Allora $\lVert f_n \rVert_\infty \le 1/n$, e $\lVert D f_n \rVert_\infty = \lVert \cos(n x) \rVert_\infty = 1$.
3. Sia $p_n(x) = \sum_{k=0}^n x^k / k!$. Allora $p_n \to e^x$ e $p_n' = p_{n-1} \to e^x$ uniformemente su $[0, 1]$, ma $e^x$ non è un polinomio.
:::

::: lean prop:omap-derivative-closed
:::

Per la parte 1, la norma del grafico $\lVert f \rVert_\infty + \lVert f' \rVert_\infty$ di $D$ rende completo $C^1[0, 1]$, come abbiamo usato nella Sezione 5.3. La @fig:omap-graph mostra le funzioni della parte 2. Funzioni piccole possono avere derivate grandi, quindi $D$ non è un operatore limitato. Ma per la parte 1, $D$ è un operatore chiuso. Il teorema del grafico chiuso mostra ora che il dominio conta. Nessun operatore chiuso su tutto $C[0, 1]$ estende $D$, poiché il teorema del grafico chiuso darebbe una costante per l'estensione, e quindi per $D$. La parte 3 mostra che un dominio più piccolo può far perdere questa proprietà. La chiusura del grafico di $D$ sui polinomi è il grafico di $D$ su $C^1[0, 1]$. Infatti, per $f \in C^1[0, 1]$, il @thm:sw-weierstrass dà polinomi $q_n \to f'$ uniformemente, e $p_n(x) = f(0) + \int_0^x q_n$ soddisfa $p_n \to f$ e $p_n' = q_n \to f'$. Un operatore si dice chiudibile se la chiusura del suo grafico è il grafico di un operatore, la sua chiusura.

::: figure fig:omap-graph {fig=n7-omap-graph width=0.95}
Le funzioni $f_n(x) = \sin(n x)/n$ su $[0, \pi]$ per $n = 1, 4, 16$ (a sinistra) tendono a $0$ uniformemente. Le loro derivate $\cos(n x)$ (a destra) hanno sempre norma $1$. La figura usa $[0, \pi]$ al posto di $[0, 1]$ per mostrare l'intero arco di $\sin x$ per $n = 1$.
:::

## Matrici su $\ell^2$

Il teorema del grafico chiuso dimostra spesso che una formula definisce un operatore limitato. Sia $(a_{ij})$ una matrice reale infinita le cui righe $r_i = (a_{i1}, a_{i2}, \ldots)$ appartengono a $\ell^2$, e sia
$$ (A x)_i = \sum_{j=1}^\infty a_{ij} x_j = \langle r_i, x \rangle , \qquad x \in \ell^2 . $$
Supponi che $A x \in \ell^2$ per ogni $x \in \ell^2$. Allora $A$ è un operatore limitato su $\ell^2$.

Per mostrare che $A$ è un operatore chiuso, siano $x_n \to x$ e $A x_n \to y$ in $\ell^2$. Per ogni $i$, la coordinata $(A x_n)_i = \langle r_i, x_n \rangle$ tende a $\langle r_i, x \rangle = (A x)_i$. Tende anche a $y_i$, poiché $|z_i| \le \lVert z \rVert$ per ogni $z \in \ell^2$. Quindi $y = A x$, e il @thm:omap-closed-graph mostra che $A$ è un operatore limitato. Una dimostrazione diretta dovrebbe stimare $\sum_i \langle r_i, x \rangle^2$ per tutti gli $x$ contemporaneamente. Il teorema del grafico chiuso guarda una coordinata alla volta, e non dà una costante per $\lVert A \rVert$. La stessa dimostrazione vale per un'applicazione lineare $T \colon X \to Y$ tra spazi di Banach quando $f \circ T$ è un funzionale limitato per ogni $f$ in una famiglia di funzionali limitati che separa i punti di $Y$.

## Operatori simmetrici

Sia $H$ uno spazio di Hilbert reale. Un'applicazione lineare $T \colon H \to H$ è simmetrica se $\langle T x, y \rangle = \langle x, T y \rangle$ per ogni $x, y \in H$.

::: theorem thm:omap-hellinger-toeplitz (Teorema di Hellinger-Toeplitz)
Un'applicazione lineare simmetrica $T$ definita su tutto uno spazio di Hilbert $H$ è limitata.
:::

::: proof
Mostriamo che $T$ è un operatore chiuso. Siano $x_n \to x$ e $T x_n \to z$. Per ogni $y \in H$,
$$ \langle z, y \rangle = \lim_n \langle T x_n, y \rangle = \lim_n \langle x_n, T y \rangle = \langle x, T y \rangle = \langle T x, y \rangle . $$
Quindi $z = T x$, e il @thm:omap-closed-graph mostra che $T$ è un operatore limitato.
:::

::: lean thm:omap-hellinger-toeplitz
:::

Questo è il **teorema di Hellinger-Toeplitz**. Un operatore simmetrico limitato è [[self-adjoint-operator|autoaggiunto]]. Il teorema ha una conseguenza per la fisica. Nella meccanica quantistica l'operatore posizione $(M f)(x) = x f(x)$ su $L^2(\mathbb{R})$ è simmetrico sulle funzioni con $x f \in L^2(\mathbb{R})$, e non è un operatore limitato. Per il teorema, nessun operatore simmetrico su tutto $L^2(\mathbb{R})$ lo estende. Quindi gli operatori della meccanica quantistica agiscono solo su sottospazi densi. N12, *Teoria spettrale*, studia questi operatori: gli operatori chiusi con dominio denso, i loro aggiunti e il loro spettro.

::: check chk:omap-closed-graph
1. Dimostra che il nucleo di un operatore chiuso è un sottospazio chiuso. Un'applicazione lineare $T \colon \ell^2 \to \ell^2$ con nucleo $\{0\}$ è sempre un operatore chiuso?
2. Su $\ell^2$ sia $M x = (k x_k)$, con dominio formato dagli $x$ tali che $(k x_k) \in \ell^2$. Dimostra che $M$ è un operatore chiuso e non limitato.
3. Dove si usa, nella dimostrazione del @thm:omap-hellinger-toeplitz, che il dominio di $T$ è tutto $H$?
:::
