---
title: Valori estremi e continuità uniforme
source: content/N2-multivariable-calculus/02-open-sets-continuity/05-top-extreme.md
source_hash: "2daabe43"
translator: agent
reviewed_by: ""
---

Il teorema di Weierstrass di N1 (@thm:extreme-value) dice che una funzione continua su un intervallo chiuso e limitato ha un valore massimo e un valore minimo. In $\mathbb{R}^n$ l'intervallo chiuso e limitato diventa un insieme compatto, e la dimostrazione con le successioni procede nello stesso modo.

::: theorem thm:extreme-value-rn (Teorema di Weierstrass in $\mathbb{R}^n$)
Sia $K \subseteq \mathbb{R}^n$ un insieme compatto e non vuoto, e sia $f \colon K \to \mathbb{R}$ continua. Allora esistono punti $\mathbf{p}, \mathbf{q} \in K$ tali che $f(\mathbf{p}) \le f(\mathbf{x}) \le f(\mathbf{q})$ per ogni $\mathbf{x} \in K$.
:::

::: proof
Innanzitutto, $f$ è limitata superiormente su $K$. In caso contrario, esistono punti $\mathbf{x}_k \in K$ con $f(\mathbf{x}_k) > k$. Poiché $K$ è compatto, una sottosuccessione $\mathbf{x}_{k_j}$ converge a un punto $\mathbf{x} \in K$. Per la continuità $f(\mathbf{x}_{k_j}) \to f(\mathbf{x})$, ma $f(\mathbf{x}_{k_j}) > k_j \to \infty$, una contraddizione.

Sia $M = \sup_{K} f$. Per ogni $k$ esiste un $\mathbf{x}_k \in K$ con $f(\mathbf{x}_k) > M - 1/k$. Una sottosuccessione converge a un punto $\mathbf{q} \in K$, e allora $f(\mathbf{q}) = \lim f(\mathbf{x}_{k_j}) \ge M$. Quindi $f(\mathbf{q}) = M$. Applichiamo questo a $-f$ per ottenere $\mathbf{p}$.
:::

::: lean thm:extreme-value-rn
:::

::: example ex:top-extreme-sphere (Valori estremi sulla sfera unitaria)
Sia $S = \{\mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} \rVert = 1\}$, la sfera unitaria. È chiusa per la @prop:top-preimages e limitata, quindi è compatta per il @thm:heine-borel. Ogni funzione continua $f \colon S \to \mathbb{R}$ ammette un valore massimo e un valore minimo su $S$. La palla unitaria chiusa $\overline{B}(\mathbf{0}, 1)$ è compatta anch'essa. Dunque per una matrice $A$ di tipo $m \times n$, la funzione $\mathbf{x} \mapsto \lVert A\mathbf{x} \rVert$ ammette un valore massimo. Questo valore è la norma operatore $\lVert A \rVert$ del Capitolo 1, e il teorema mostra che l'estremo superiore nella sua definizione è raggiunto.

L'@exr:rn-norms-compact del Capitolo 1 usa la sfera nello stesso modo: una norma $\nu$ è continua, quindi ha un valore minimo su $S$, e tale valore è positivo. Questo fornisce una seconda dimostrazione che tutte le norme su $\mathbb{R}^n$ sono equivalenti (@thm:norms-equivalent).
:::

Le due condizioni nel @thm:extreme-value-rn sono entrambe necessarie. La @fig:top-compact-not mostra che cosa va storto quando ne manca una.

::: figure fig:top-compact-not {fig=n2-compact-not width=0.9}
Due funzioni continue prive di valore massimo. (a) Sulla striscia chiusa $\{(x, y) : x \ge 0, \ 0 \le y \le 1\}$, che non è limitata, la funzione $x / (1 + x)$ assume i valori $1/2, 2/3, 3/4, 4/5$ nei punti segnati. I suoi valori si avvicinano a 1 molto a destra, ma non raggiungono mai 1. (b) Sul disco unitario aperto, che non è chiuso, la funzione $f(x, y) = x$ assume valori vicini a 1 nei punti vicini a $(1, 0)$ del bordo, ma quel punto non appartiene al disco.
:::

## Continuità uniforme

La definizione di continuità uniforme di N1 (@def:uniformly-continuous) si estende con le norme. Una funzione $\mathbf{f} \colon D \to \mathbb{R}^m$ è uniformemente continua su $D$ se per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert < \varepsilon$ per ogni $\mathbf{x}, \mathbf{y} \in D$ con $\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$. La differenza rispetto alla continuità è che $\delta$ dipende da $\varepsilon$ ma non dal punto. Le applicazioni lineari sono uniformemente continue, poiché $\lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} - \mathbf{y} \rVert$.

::: theorem thm:uniform-continuity-rn (Teorema di Heine-Cantor in $\mathbb{R}^n$)
Una funzione continua $\mathbf{f} \colon K \to \mathbb{R}^m$ su un insieme compatto $K \subseteq \mathbb{R}^n$ è uniformemente continua su $K$.
:::

::: proof
Supponiamo il contrario. Allora esiste un $\varepsilon > 0$ tale che per ogni $k$ esistono punti $\mathbf{x}_k, \mathbf{y}_k \in K$ con $\lVert \mathbf{x}_k - \mathbf{y}_k \rVert < 1/k$ e $\lVert \mathbf{f}(\mathbf{x}_k) - \mathbf{f}(\mathbf{y}_k) \rVert \ge \varepsilon$. Una sottosuccessione $\mathbf{x}_{k_j}$ converge a un punto $\mathbf{a} \in K$. Allora anche $\mathbf{y}_{k_j} \to \mathbf{a}$, poiché $\lVert \mathbf{y}_{k_j} - \mathbf{a} \rVert \le 1/k_j + \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert$. Per la continuità in $\mathbf{a}$, sia $\mathbf{f}(\mathbf{x}_{k_j})$ sia $\mathbf{f}(\mathbf{y}_{k_j})$ tendono a $\mathbf{f}(\mathbf{a})$, quindi la loro distanza tende a 0. Questo contraddice la limitazione $\ge \varepsilon$.
:::

::: lean thm:uniform-continuity-rn
:::

Questa è la stessa dimostrazione del @thm:heine-cantor in N1. Il teorema viene usato nel Capitolo 10 per dimostrare che le funzioni continue su una scatola chiusa sono integrabili.

::: example ex:top-xy-not-uniform (Una funzione continua che non è uniformemente continua)
Sia $f(x, y) = xy$ su $\mathbb{R}^2$. È continua, essendo un polinomio. Prendiamoamo $\mathbf{x}_k = (k, 0)$ e $\mathbf{y}_k = (k, 1/k)$. Allora $\lVert \mathbf{x}_k - \mathbf{y}_k \rVert = 1/k \to 0$, ma $f(\mathbf{y}_k) - f(\mathbf{x}_k) = 1$ per ogni $k$. Quindi nessun $\delta$ funziona per $\varepsilon = 1$, e $f$ non è uniformemente continua su $\mathbb{R}^2$. Su ogni palla chiusa $\overline{B}(\mathbf{0}, R)$ è uniformemente continua, per il @thm:uniform-continuity-rn.
:::

::: check chk:top-extreme
1. La funzione $f(x, y) = x^2 + y^2$ ha un valore massimo sul quadrato chiuso $[0, 1]^2$? Sul quadrato aperto $(0, 1)^2$?
2. La funzione $f(x, y) = \sin(x + y)$ è uniformemente continua su $\mathbb{R}^2$? Usa $|\sin s - \sin t| \le |s - t|$.
:::
