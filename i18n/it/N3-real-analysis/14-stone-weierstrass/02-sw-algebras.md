---
title: Algebre di funzioni
source: content/N3-real-analysis/14-stone-weierstrass/02-sw-algebras.md
source_hash: "45e9f29b"
translator: agent
reviewed_by: ""
---

D'ora in poi $K$ è uno spazio metrico compatto e $C(K)$ è lo spazio di Banach delle funzioni reali continue su $K$, con la norma del sup $\lVert f \rVert_\infty$ (@thm:nsp-ck-banach). Somme, prodotti e multipli costanti di polinomi su $[a, b]$ sono polinomi, e il polinomio $x$ assume valori diversi in punti diversi. Marshall Stone si chiese quali insiemi di funzioni su $K$ con queste proprietà siano densi in $C(K)$.

## Sottoalgebre di $C(K)$

::: definition def:sw-subalgebra (Algebra di funzioni)
Un insieme $A \subseteq C(K)$ è un'**algebra di funzioni** su $K$, o una sottoalgebra di $C(K)$, quando è un sottospazio lineare di $C(K)$ e $fg \in A$ per ogni $f, g \in A$.
:::

::: lean def:sw-subalgebra
:::

::: example ex:sw-algebras (Algebre di funzioni)
1. I polinomi, come funzioni su $[a, b]$. I polinomi pari su $[-1, 1]$, che soddisfano $p(-x) = p(x)$.
2. Le funzioni $f \in C[0, 1]$ con $f(0) = 0$. I polinomi senza termine costante.
3. Le funzioni lipschitziane su $K$ (@def:mcont-lipschitz). Per $f$ e $g$ con costanti di Lipschitz $L_f$ e $L_g$,
$$ |f(x) g(x) - f(y) g(y)| \le |f(x)| \, |g(x) - g(y)| + |g(y)| \, |f(x) - f(y)| \le \big( \lVert f \rVert_\infty L_g + \lVert g \rVert_\infty L_f \big) d(x, y) . $$
4. Le funzioni $\sum_{k=0}^{n} c_k e^{-kx}$ su $[0, 1]$, poiché $e^{-jx} e^{-kx} = e^{-(j + k)x}$.
:::

I polinomi dispari su $[-1, 1]$ formano un sottospazio lineare, ma $x \cdot x = x^2$ non è dispari, quindi non formano un'algebra. L'intersezione di algebre di funzioni è un'algebra di funzioni. Perciò per ogni insieme $S \subseteq C(K)$ esiste la più piccola algebra che contiene $S$. È formata dai polinomi senza termine costante in un numero finito di elementi di $S$.

::: proposition prop:sw-closure-algebra (Chiusura di un'algebra)
Se $A$ è una sottoalgebra di $C(K)$, allora la sua chiusura $\overline A$ in $C(K)$ è una sottoalgebra di $C(K)$.
:::

::: proof
Siano $f, g \in \overline A$ e $c \in \mathbb{R}$, e scegliamo $f_n, g_n \in A$ con $f_n \to f$ e $g_n \to g$ uniformemente. Allora $f_n + g_n \to f + g$ e $c f_n \to c f$, quindi $\overline A$ è un sottospazio lineare. Le norme $\lVert f_n \rVert_\infty$ sono limitate, diciamo da $B$, e
$$ \lVert f_n g_n - f g \rVert_\infty \le \lVert f_n \rVert_\infty \lVert g_n - g \rVert_\infty + \lVert g \rVert_\infty \lVert f_n - f \rVert_\infty \le B \lVert g_n - g \rVert_\infty + \lVert g \rVert_\infty \lVert f_n - f \rVert_\infty . $$
Questo tende a $0$, quindi $fg$ è limite di elementi $f_n g_n$ di $A$, e $fg \in \overline A$.
:::

::: lean prop:sw-closure-algebra
:::

## Due condizioni necessarie

Quando una sottoalgebra $A$ è densa in $C(K)$? Supponiamo che due punti distinti $x \ne y$ di $K$ soddisfino $f(x) = f(y)$ per ogni $f \in A$. L'insieme delle funzioni $h$ con $h(x) = h(y)$ è chiuso in $C(K)$, poiché i limiti uniformi conservano questa uguaglianza. Quindi contiene $\overline A$. La funzione $h = d(\cdot, x)$ è continua, con $h(x) = 0 \ne h(y)$, quindi $h$ non appartiene a $\overline A$ e $A$ non è densa. Allo stesso modo, se in qualche punto $x$ si ha $f(x) = 0$ per ogni $f \in A$, allora $\overline A$ contiene solo funzioni che si annullano in $x$, e la costante $1$ non appartiene a $\overline A$.

::: definition def:sw-separates-points (Separazione dei punti)
Un insieme $A$ di funzioni su $K$ **separa i punti** quando per ogni $x \ne y$ in $K$ esiste qualche $f \in A$ con $f(x) \ne f(y)$. L'insieme $A$ **non si annulla in alcun punto** di $K$ quando per ogni $x \in K$ esiste qualche $f \in A$ con $f(x) \ne 0$.
:::

::: lean def:sw-separates-points
:::

Perciò una sottoalgebra densa separa i punti e non si annulla in alcun punto. Il teorema di Stone-Weierstrass della @sec:sw-theorem è il viceversa. Un'algebra che contiene le costanti non si annulla in alcun punto. Un'algebra che contiene una funzione iniettiva separa i punti: per i polinomi su $[a, b]$ basta la funzione $x$.

Che un'algebra separi i punti dipende da $K$. La @fig:sw-separation mostra i polinomi pari. Su $[-1, 1]$ ciascuno di essi assume lo stesso valore in $a$ e in $-a$. Su $[0, 1]$ il polinomio pari $x^2$ è iniettivo, quindi lì i polinomi pari separano i punti.

::: figure fig:sw-separation {fig=n3-sw-separation width=0.85}
(a) Su $[-1, 1]$ i polinomi pari $x^2$ e $x^4 - x^2 + \frac12$ assumono valori uguali in $-a$ e in $a$, come tutti i polinomi pari. Quindi non separano i due punti. (b) Su $[0, 1]$ il polinomio pari $x^2$ è crescente, e assume valori diversi in due punti qualsiasi $x_1 < x_2$.
:::

## Due valori in due punti

::: lemma lem:sw-two-points (Interpolazione in due punti)
Sia $A$ una sottoalgebra di $C(K)$ che separa i punti e non si annulla in alcun punto. Siano $x_1 \ne x_2$ punti di $K$ e siano $c_1, c_2 \in \mathbb{R}$. Allora esiste qualche $f \in A$ con $f(x_1) = c_1$ e $f(x_2) = c_2$.
:::

::: proof
Scegliamo $g, h, k \in A$ con $g(x_1) \ne g(x_2)$, $h(x_1) \ne 0$ e $k(x_2) \ne 0$. Poniamo
$$ u = g k - g(x_1) k , \qquad v = g h - g(x_2) h . $$
Queste funzioni appartengono ad $A$, poiché $A$ è chiusa rispetto a prodotti e combinazioni lineari. Soddisfano $u(x_1) = 0$, $u(x_2) = \big(g(x_2) - g(x_1)\big) k(x_2) \ne 0$, $v(x_2) = 0$ e $v(x_1) = \big(g(x_1) - g(x_2)\big) h(x_1) \ne 0$. La funzione
$$ f = \frac{c_1}{v(x_1)} v + \frac{c_2}{u(x_2)} u $$
appartiene ad $A$ e assume i valori $c_1$ in $x_1$ e $c_2$ in $x_2$.
:::

::: lean lem:sw-two-points
:::

La dimostrazione non richiede costanti in $A$. Per i polinomi senza termine costante su $[1, 2]$, con $g = h = k = x$, si ottengono $u = x^2 - x_1 x$ e $v = x^2 - x_2 x$.

::: check chk:sw-algebras
1. I polinomi in $x^3$ separano i punti di $[-1, 1]$? Questa algebra, senza costanti, non si annulla in alcun punto?
2. Le funzioni $f \in C[0, 1]$ con $f(0) = f(1)$ formano un'algebra? Separano i punti?
3. Usa la dimostrazione del @lem:sw-two-points per trovare un polinomio $f$ senza termine costante con $f(1) = 0$ e $f(2) = 1$.
:::
