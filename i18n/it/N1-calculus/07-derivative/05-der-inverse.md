---
title: La derivata di una funzione inversa
source: content/N1-calculus/07-derivative/05-der-inverse.md
source_hash: "b9f30897"
translator: agent
reviewed_by: ""
---

Il grafico di una funzione inversa è l'immagine simmetrica del grafico della funzione rispetto alla retta $y = x$. La simmetria scambia le due coordinate, quindi scambia l'incremento verticale e quello orizzontale di ogni secante. Una secante con pendenza $m \ne 0$ diventa una secante con pendenza $1/m$, e lo stesso vale per le tangenti. La @fig:der-inverse-derivative lo mostra per $x^2$ e $\sqrt x$.

::: figure fig:der-inverse-derivative {fig=n1-inverse-derivative width=0.7}
Il grafico di $f(x) = x^2$ su $[0, 2]$ e quello della sua inversa $\sqrt x$ su $[0, 4]$, immagini simmetriche rispetto alla retta tratteggiata $y = x$. La tangente a $f$ nel punto $(1.5, 2.25)$ ha pendenza 3. La sua immagine simmetrica è la tangente a $\sqrt x$ nel punto $(2.25, 1.5)$, con pendenza $\tfrac13$.
:::

::: theorem thm:inverse-derivative (Derivata di una funzione inversa)
Sia $f$ continua e strettamente monotona su un intervallo aperto $I$, e sia $g : f(I) \to I$ la sua inversa. Sia $f$ derivabile in $a \in I$ con $f'(a) \ne 0$. Allora $g$ è derivabile in $b = f(a)$ e
$$ g'(b) = \frac{1}{f'(a)} = \frac{1}{f'(g(b))} . $$
:::

::: proof
Sia $f$ crescente; per $f$ decrescente la dimostrazione è analoga. Per il @thm:continuous-inverse, $J = f(I)$ è un intervallo e $g$ è continua su $J$. L'intervallo $J$ non ha elemento massimo: se $f(x)$ fosse il massimo, un punto $x' > x$ dell'intervallo aperto $I$ darebbe $f(x') > f(x)$. Allo stesso modo $J$ non ha elemento minimo, quindi $J$ è un intervallo aperto e $g$ è definita in un intorno di $b$.

Sia $Q(h) = \big(f(a + h) - f(a)\big)/h$ per $h \ne 0$ con $a + h \in I$, allora $Q(h) \to f'(a)$ per $h \to 0$. Sia $(k_n)$ una successione con $k_n \ne 0$, $b + k_n \in J$ e $k_n \to 0$. Poniamo $h_n = g(b + k_n) - a$. Allora $h_n \ne 0$ perché $g$ è iniettiva e $g(b) = a$, e $h_n \to 0$ perché $g$ è continua in $b$. Inoltre $f(a + h_n) = b + k_n$, quindi
$$ \frac{g(b + k_n) - g(b)}{k_n} = \frac{h_n}{f(a + h_n) - f(a)} = \frac{1}{Q(h_n)} . $$
Per il @thm:sequential-criterion, $Q(h_n) \to f'(a)$, e poiché $f'(a) \ne 0$, le regole sui limiti danno $1/Q(h_n) \to 1/f'(a)$. Ciò vale per ogni successione $(k_n)$ di questo tipo, quindi il @thm:sequential-criterion dà $g'(b) = 1/f'(a)$.
:::

::: lean thm:inverse-derivative
:::

La condizione $f'(a) \ne 0$ è necessaria. La funzione $x^3$ è continua e strettamente crescente su $\mathbb{R}$, con derivata 0 in 0. La sua inversa $\sqrt[3]{x}$ ha una tangente verticale in 0 e non è derivabile lì (@sec:der-continuity). Nella simmetria una tangente orizzontale diventa verticale.

::: example ex:der-roots (Radici)
Sia $n \ge 2$. La funzione $f(x) = x^n$ è continua e strettamente crescente sull'intervallo aperto $(0, \infty)$, e la sua inversa è $g(y) = \sqrt[n]{y}$ su $(0, \infty)$. Per $a > 0$ si ha $f'(a) = n a^{n - 1} > 0$. Ponendo $a = \sqrt[n]{b}$ il teorema dà
$$ \big(\sqrt[n]{b}\big)' = \frac{1}{n \big(\sqrt[n]{b}\big)^{n - 1}} = \frac1n \, b^{\frac1n - 1} \quad \text{per } b > 0 , $$
dove $b^{1/n - 1} = \sqrt[n]{b} / b$. Per $n = 2$ si ottiene $1/(2\sqrt b)$, come nell'@ex:der-from-definition. Per $n$ dispari la stessa formula vale per $b < 0$, mentre in $b = 0$ non esiste la derivata.
:::

Per $x > 0$ e interi $p$ e $q \ge 1$, poniamo $x^{p/q} = \big(\sqrt[q]{x}\big)^p$. Le proprietà delle potenze mostrano che questo numero dipende solo dalla frazione $p/q$ e non dal modo in cui la si scrive, quindi $x^r$ è definita per ogni $r$ razionale.

::: corollary cor:der-rational-power (Potenze razionali)
Per ogni numero razionale $r$, la funzione $x^r$ è derivabile su $(0, \infty)$, con $(x^r)' = r x^{r - 1}$.
:::

::: proof
Scriviamo $r = p/q$ con interi $p$ e $q \ge 1$. Per $p \ge 1$, la regola della catena con $f(u) = u^p$ e $u = \sqrt[q]{x}$ dà
$$ (x^{p/q})' = p \big(\sqrt[q]{x}\big)^{p - 1} \cdot \frac1q \, x^{\frac1q - 1} = \frac pq \, x^{\frac{p - 1}{q} + \frac1q - 1} = \frac pq \, x^{\frac pq - 1} . $$
Per $p = 0$ entrambi i membri sono 0. Per $p < 0$, la regola del quoziente applicata a $1/x^{-r}$ dà $-(-r)x^{-r - 1}/x^{-2r} = r x^{r - 1}$.
:::

Quindi la regola delle potenze $(x^r)' = r x^{r - 1}$ vale per ogni $r$ razionale su $(0, \infty)$. Il Capitolo 16 definisce $x^r$ per ogni $r$ reale e dimostra la stessa regola.

::: example ex:der-inverse (Inverse senza formula)
1. La funzione $f(x) = x^3 + x$ è strettamente crescente su $\mathbb{R}$, e la sua inversa $g$ non ha una formula semplice. Tuttavia $f(1) = 2$ e $f'(1) = 3 + 1 = 4$, quindi $g'(2) = \tfrac14$.
2. Con la funzione $\exp$ del Capitolo 16, che soddisfa $\exp' = \exp$: la sua inversa $\ln$ ha $\ln'(y) = 1/\exp(\ln y) = 1/y$ per $y > 0$.
3. Con la funzione $\tan$ del Capitolo 16, che soddisfa $\tan' = 1 + \tan^2$ su $(-\pi/2, \pi/2)$: la sua inversa $\arctan$ ha $\arctan'(y) = 1/(1 + y^2)$ per ogni $y$.
:::

::: pitfall pit:der-inverse-point
In $g'(b) = 1/f'(g(b))$ la derivata di $f$ si calcola nel punto $a = g(b)$, non in $b$. Nell'@ex:der-inverse (1), $g'(2) = 1/f'(1) = \tfrac14$, mentre $1/f'(2) = \tfrac1{13}$ è sbagliato. Il punto $(2, 1)$ del grafico di $g$ è il simmetrico del punto $(1, 2)$ del grafico di $f$.
:::

::: check chk:der-inverse
1. Sia $f(x) = x^5 + 2x - 1$ e $g = f^{-1}$. Calcola $g'(2)$.
2. Calcola la derivata di $x^{2/3}$ su $(0, \infty)$ e di $\sqrt[3]{x^2 + 1}$ su $\mathbb{R}$.
3. Perché il @thm:inverse-derivative non si applica a $f(x) = x^2$ su $(-1, 1)$?
:::
