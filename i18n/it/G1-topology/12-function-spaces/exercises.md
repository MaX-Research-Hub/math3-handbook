---
title: Esercizi
source: content/G1-topology/12-function-spaces/exercises.md
source_hash: "f2204014"
translator: agent
reviewed_by: ""
---

::: exercise exr:fsp-neighbourhoods {level=1}
Sia $f = 0$ in $C(\mathbb{R}, \mathbb{R})$. Scrivi un intorno della base di $f$ nella topologia puntuale, uno nella topologia della convergenza compatta e uno nella topologia uniforme. Quale dei tre contiene la funzione $g(x) = x^2/100$?
:::

::: exercise exr:fsp-powers {level=1}
Su $[0, 1)$ sia $f_n(x) = x^n$. La successione $(f_n)$ converge in $C([0, 1), \mathbb{R})$ con la topologia puntuale? Con la topologia compatto-aperta? Con la metrica uniforme?
:::

::: exercise exr:fsp-homotopy-plane {level=1}
Siano $f, g \colon S^1 \to \mathbb{R}^2$ definite da $f(\cos s, \sin s) = (\cos s, \sin s)$ e $g(\cos s, \sin s) = (2 + \cos s, \sin s)$. Scrivi un'omotopia da $f$ a $g$. Ogni applicazione $H_t$ è iniettiva?
:::

::: exercise exr:fsp-pointwise-product {level=2}
Dimostra la @prop:fsp-pointwise-product.
:::

::: exercise exr:fsp-discrete {level=2}
Sia $X$ uno spazio discreto e $Y$ uno spazio. Dimostra che ogni applicazione $X \to Y$ è continua e che la topologia compatto-aperta su $C(X, Y) = Y^X$ coincide con la topologia prodotto.
:::

::: exercise exr:fsp-convex {level=2}
Sia $C \subseteq \mathbb{R}^n$ convesso e $X$ uno spazio. Dimostra che due applicazioni continue qualsiasi $X \to C$ sono omotopiche e che $C(X, C)$ è connesso per archi quando $X$ è di Hausdorff localmente compatto.
:::

::: exercise exr:fsp-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che l'applicazione di valutazione $C(X, Y) \times X \to Y$ è continua per uno spazio localmente compatto $X$, che un'applicazione continua $X \times Y \to Z$ dà un'applicazione continua $X \to C(Y, Z)$, e il viceversa per un $Y$ localmente compatto. Stampa gli assiomi usati nelle dimostrazioni.
:::

::: lean exr:fsp-lean
:::

::: exercise exr:fsp-closure-dense {level=3}
Dimostra che $C([0, 1], \mathbb{R})$ è denso in $\mathbb{R}^{[0, 1]}$ con la topologia puntuale.
:::

::: exercise exr:fsp-eval-rationals {level=3}
Dimostra che l'applicazione di valutazione $C(\mathbb{Q}, \mathbb{R}) \times \mathbb{Q} \to \mathbb{R}$ non è continua in $(0, 0)$ nella topologia compatto-aperta. Suggerimento: un sottoinsieme compatto di $\mathbb{Q}$ ha interno vuoto.
:::

::: exercise exr:fsp-metric-r {level=3}
Per $f, g \in C(\mathbb{R}, \mathbb{R})$ poni
$$ D(f, g) = \sum_{n \ge 1} 2^{-n} \min \Bigl( \sup_{|x| \le n} |f(x) - g(x)|, 1 \Bigr) . $$
Dimostra che $D$ è una metrica completa la cui topologia è quella compatto-aperta.
:::

::: exercise exr:fsp-regular {level=3}
Sia $Y$ uno spazio regolare. Dimostra che $C(X, Y)$ è uno spazio regolare. Suggerimento: dimostra prima che $\{ f : f(K) \subseteq F \}$ è chiuso per $K$ compatto e $F$ chiuso.
:::

::: exercise exr:fsp-ascoli-sin {level=3}
Per $t \in \mathbb{R}$ poni $f_t(x) = \sin(t x)$. Dimostra che la famiglia $\{ f_t : t \in \mathbb{R} \}$ in $C(\mathbb{R}, \mathbb{R})$ non ha chiusura compatta, mentre la famiglia $\{ f_t : |t| \le 1 \}$ è compatta.
:::

::: exercise exr:fsp-fox-paper {level=4 source=fox1945}
Leggi l'articolo di Fox del 1945. Quale proprietà chiede a una topologia su uno spazio di applicazioni, e come la usa per le omotopie? Confronta il suo risultato con il @thm:fsp-exponential-law.
:::

::: exercise exr:fsp-arens-paper {level=4 source=arens1946}
Leggi l'articolo di Arens del 1946. Dimostra che per un $X$ di Hausdorff localmente compatto la topologia compatto-aperta è la topologia più grossolana su $C(X, Y)$ per cui l'applicazione di valutazione è continua, come fece Arens.
:::

::: exercise exr:fsp-ascoli-paper {level=4 source=ascoli1884}
Ascoli nel 1884 e Arzelà nel 1895 [@arzela1895] scrissero di famiglie di curve. Trova nell'articolo di Ascoli la condizione che divenne l'equicontinuità e formulala con il linguaggio di questo capitolo.
:::
