---
title: Applicazioni che conservano le distanze
source: content/N3-real-analysis/01-metric-spaces/07-ms-isometries.md
source_hash: "c9a081f9"
translator: agent
reviewed_by: ""
---

Due spazi metrici possono essere lo stesso spazio in una nuova forma. L'intervallo $[0, 1]$ e l'intervallo $[5, 6]$ sono diversi come insiemi, ma la traslazione $x \mapsto x + 5$ porta ogni distanza del primo nella stessa distanza del secondo. Per le domande di questo volume, che riguardano solo le distanze, i due intervalli sono la stessa cosa.

::: definition def:ms-isometry (Isometria)
Siano $(X, d_X)$ e $(Y, d_Y)$ spazi metrici. Una funzione $f \colon X \to Y$ è un **immersione isometrica** quando
$$ d_Y(f(x), f(x')) = d_X(x, x') \quad \text{per ogni } x, x' \in X . $$
Un'**isometria** è un'immersione isometrica suriettiva su $Y$. Quando esiste un'isometria da $X$ su $Y$, i due spazi sono **isometrici**.
:::

::: lean def:ms-isometry
:::

Un'immersione isometrica è iniettiva: se $f(x) = f(x')$, allora $d_X(x, x') = 0$, quindi $x = x'$. Un'isometria è dunque una biiezione, e la sua inversa è un'isometria da $Y$ su $X$. La composizione di due immersioni isometriche è un'immersione isometrica. Ogni proprietà di uno spazio metrico espressa solo in termini della metrica, come essere limitato o il diametro di un insieme, è la stessa per due spazi isometrici.

Un'immersione isometrica $f \colon X \to Y$ fa di $X$ una copia isometrica del sottospazio $f(X)$ di $Y$. Per l'@exr:ms-kuratowski, ogni spazio metrico è isometrico a un sottospazio di uno spazio $B(X)$ di funzioni limitate.

## Le isometrie della retta

::: example ex:ms-isometries-line (Le isometrie della retta)
Le isometrie di $\mathbb{R}$ in sé sono le applicazioni $x \mapsto x + c$ e $x \mapsto -x + c$ con un numero reale $c$.

Entrambi i tipi conservano le distanze, poiché $|(x + c) - (y + c)| = |x - y|$ e $|(-x + c) - (-y + c)| = |x - y|$. Viceversa, sia $f$ un'immersione isometrica di $\mathbb{R}$ in sé, poniamo $c = f(0)$ e $g(x) = f(x) - c$. Allora $g$ conserva le distanze e $g(0) = 0$, quindi $|g(x)| = |x|$ per ogni $x$. Dunque $g(1) = 1$ oppure $g(1) = -1$.

Supponiamo $g(1) = 1$. Per ogni $x$, il numero $g(x)$ è $x$ oppure $-x$, e $|g(x) - 1| = |x - 1|$. Se $g(x) = -x$ con $x \ne 0$, ciò dà $|x + 1| = |x - 1|$, quindi $x = 0$, il che è falso. Dunque $g(x) = x$ e $f(x) = x + c$. Allo stesso modo $g(1) = -1$ dà $f(x) = -x + c$.
:::

La dimostrazione mostra di più: un'immersione isometrica di $\mathbb{R}$ in sé è già suriettiva. Questo non vale per altri spazi. L'applicazione $x \mapsto x + 1$ è un'immersione isometrica di $[0, \infty)$ in sé, ma la sua immagine $[1, \infty)$ non contiene $0$.

::: example ex:ms-isometric-embeddings (Immersioni isometriche)
1. L'applicazione $x \mapsto (x, 0)$ è un'immersione isometrica di $\mathbb{R}$ nel piano con ciascuna delle metriche $d_1$, $d_2$ e $d_\infty$.
2. L'applicazione $x \mapsto (x_1, x_2, \ldots, x_n, 0, 0, \ldots)$ è un'immersione isometrica di $\mathbb{R}^n$ con $d_2$ in $\ell^2$. Allo stesso modo $\mathbb{R}^n$ con $d_1$ si inserisce in $\ell^1$ e $\mathbb{R}^n$ con $d_\infty$ in $\ell^\infty$.
3. Una successione è una funzione su $\mathbb{N}$. Una successione limitata è dunque un punto di $B(\mathbb{N})$, e la distanza $d_\infty$ di $\ell^\infty$ è la distanza uniforme di $B(\mathbb{N})$. Perciò $\ell^\infty$ e $B(\mathbb{N})$ sono lo stesso spazio metrico.
4. Il piano con $d_1$ e il piano con $d_\infty$ sono isometrici. L'applicazione $f(x_1, x_2) = (x_1 + x_2, x_1 - x_2)$ è un'isometria da $(\mathbb{R}^2, d_1)$ su $(\mathbb{R}^2, d_\infty)$, poiché $\max(|s + t|, |s - t|) = |s| + |t|$ per numeri reali $s$ e $t$. Essa porta i vertici $(\pm 1, 0)$ e $(0, \pm 1)$ del rombo della @fig:ms-opening nei quattro vertici $(\pm 1, \pm 1)$ del quadrato.
:::

## Metriche prodotto

Il piano è il prodotto $\mathbb{R} \times \mathbb{R}$, e le sue tre metriche $d_1$, $d_2$ e $d_\infty$ sono costruite a partire dalla distanza di ciascun fattore. La stessa costruzione funziona per due spazi metrici.

::: definition def:ms-product-metric (Metriche prodotto)
Siano $(X, d_X)$ e $(Y, d_Y)$ spazi metrici. Per punti $p = (x, y)$ e $q = (x', y')$ del prodotto cartesiano $X \times Y$ (@def:cartesian-product), poniamo $a = d_X(x, x')$ e $b = d_Y(y, y')$, e definiamo
$$ d_1(p, q) = a + b , \qquad d_2(p, q) = \sqrt{a^2 + b^2} , \qquad d_\infty(p, q) = \max(a, b) . $$
Queste tre funzioni sono le **metriche prodotto** su $X \times Y$.
:::

::: lean def:ms-product-metric
:::

::: proposition prop:ms-product-metric (Le metriche prodotto sono metriche)
Le funzioni $d_1$, $d_2$ e $d_\infty$ sono metriche su $X \times Y$, e
$$ d_\infty \le d_2 \le d_1 \le 2\, d_\infty . $$ {#eq:ms-product-comparison}
:::

::: proof
La positività e la simmetria derivano da quelle di $d_X$ e $d_Y$: ciascuno dei tre numeri è 0 esattamente quando $a = b = 0$, cioè quando $x = x'$ e $y = y'$. Per la disuguaglianza triangolare, prendiamo un terzo punto $r = (x'', y'')$ e scriviamo $a' = d_X(x', x'')$, $b' = d_Y(y', y'')$, $a'' = d_X(x, x'')$ e $b'' = d_Y(y, y'')$. Le disuguaglianze triangolari nei fattori danno $a'' \le a + a'$ e $b'' \le b + b'$.

Per $d_1$, sommiamo le due disuguaglianze. Per $d_\infty$, osserviamo che $a'' \le a + a' \le \max(a, b) + \max(a', b')$ e lo stesso per $b''$. Per $d_2$, la funzione $\sqrt{s^2 + t^2}$ cresce con $s \ge 0$ e $t \ge 0$, quindi
$$ d_2(p, r) = \sqrt{a''^2 + b''^2} \le \sqrt{(a + a')^2 + (b + b')^2} \le \sqrt{a^2 + b^2} + \sqrt{a'^2 + b'^2} . $$
L'ultimo passaggio è la disuguaglianza triangolare di $d_2$ nel piano (@prop:ms-euclidean-triangle) per i vettori $(a, b)$ e $(a', b')$.

Il confronto vale per due numeri $a, b \ge 0$, come nell'@eq:ms-plane-comparison: $\max(a, b)^2 \le a^2 + b^2 \le (a + b)^2$, e $a + b \le 2 \max(a, b)$.
:::

::: lean prop:ms-product-metric
:::

Il prodotto con una qualsiasi delle tre metriche rende le applicazioni $x \mapsto (x, y_0)$ immersioni isometriche di $X$ in $X \times Y$, per ogni $y_0 \in Y$ fissato. La costruzione si estende a $n$ fattori con le stesse formule, $\sum a_i$, $(\sum a_i^2)^{1/2}$ e $\max a_i$, e il confronto diventa $d_\infty \le d_2 \le d_1 \le n\, d_\infty$.

## Metriche con le stesse palle, a meno di un fattore

Le tre metriche prodotto danno palle diverse, ma ogni palla di una contiene una palla dell'altra con lo stesso centro. Per l'@eq:ms-product-comparison, per ogni punto $p$ e ogni $r > 0$,
$$ B_1(p, r) \subseteq B_2(p, r) \subseteq B_\infty(p, r) \subseteq B_1(p, 2r) , $$
dove l'indice indica la metrica della palla. Una distanza maggiore dà una palla più piccola, quindi l'ordine delle palle è inverso rispetto all'ordine delle metriche. Nel piano, questo è il rombo dentro il disco dentro il quadrato della @fig:ms-opening, e il quadrato dentro il rombo di dimensioni doppie.

In generale, si dicono metriche confrontabili a meno di fattori due metriche $d$ e $d'$ su un insieme $X$ quando esistono costanti $c > 0$ e $C > 0$ tali che
$$ c\, d(x, y) \le d'(x, y) \le C\, d(x, y) \quad \text{per ogni } x, y \in X . $$ {#eq:ms-comparable}
Allora $B_d(x, r/C) \subseteq B_{d'}(x, r) \subseteq B_d(x, r/c)$ per ogni punto $x$ e ogni $r > 0$. Dunque un insieme è limitato rispetto a $d$ esattamente quando è limitato rispetto a $d'$. Il Capitolo 2 mostra che metriche di questo tipo hanno anche gli stessi insiemi aperti, le stesse successioni convergenti e gli stessi limiti. Molte affermazioni su $\mathbb{R}^n$ possono così essere dimostrate scegliendo tra $d_1$, $d_2$ e $d_\infty$ quella che fornisce la dimostrazione più breve.

Non ogni coppia di metriche su un insieme è confrontabile in questo senso. Su $\mathbb{R}$, la metrica usuale e la metrica $|\arctan x - \arctan y|$ dell'@ex:ms-metric-from-injection non lo sono: la prima rende $\mathbb{R}$ illimitato e la seconda lo rende limitato. La metrica $\min(|x - y|, 1)$ dell'@exr:ms-truncated-metric è anch'essa limitata, ma ha le stesse palle piccole della metrica usuale. Il Capitolo 2 chiama equivalenti le metriche con gli stessi insiemi aperti, e questa è una condizione più debole dell'@eq:ms-comparable.

::: check chk:ms-isometries
1. L'applicazione $x \mapsto 2x$ è un'immersione isometrica di $\mathbb{R}$ in sé? L'applicazione $x \mapsto (\cos x, \sin x)$ è un'immersione isometrica di $\mathbb{R}$ nel piano con $d_2$?
2. Calcola $d_1$, $d_2$ e $d_\infty$ tra i punti $(0, 000)$ e $(3, 110)$ del prodotto $\mathbb{R} \times \{0, 1\}^3$, dove $\{0, 1\}^3$ ha la distanza di Hamming.
3. Trova costanti $c$ e $C$ con $c\, d_2 \le d_1 \le C\, d_2$ su $\mathbb{R}^2$, e dimostra che nessun $C$ più piccolo funziona.
:::
