---
title: Il teorema di Lagrange
source: content/N2-multivariable-calculus/09-lagrange/02-lag-theorem.md
source_hash: "8b3482bd"
translator: agent
reviewed_by: ""
---

Ora dimostriamo la regola $\nabla f = \lambda \nabla g$ per un vincolo in $\mathbb{R}^n$. L'insieme del vincolo $g = c$ è allora una superficie di dimensione $n - 1$ vicino a ogni punto dove $\nabla g \ne \mathbf{0}$, e il teorema delle funzioni implicite lo scrive come grafico.

::: theorem thm:lagrange-one-constraint (Lagrange, un vincolo)
Sia $U$ un insieme aperto di $\mathbb{R}^n$, siano $f$ e $g$ funzioni di classe $C^1$ su $U$, sia $c$ un numero e sia $S = \{\mathbf{x} \in U : g(\mathbf{x}) = c\}$. Supponiamo che $f$ abbia un estremo locale su $S$ in $\mathbf{a}$ e che $\nabla g(\mathbf{a}) \ne \mathbf{0}$. Allora esiste esattamente un numero $\lambda$ tale che
$$ \nabla f(\mathbf{a}) = \lambda \, \nabla g(\mathbf{a}) . $$ {#eq:lag-rule}
:::

::: proof
Poiché $\nabla g(\mathbf{a}) \ne \mathbf{0}$, qualche derivata parziale di $g$ in $\mathbf{a}$ non è zero. Numeriamo le variabili in modo che $\partial_n g(\mathbf{a}) \ne 0$ e scriviamo $\mathbf{x} = (\mathbf{u}, v)$ con $\mathbf{u}$ in $\mathbb{R}^{n-1}$ e $v$ in $\mathbb{R}$, e $\mathbf{a} = (\mathbf{b}, a_n)$.

Usiamo il teorema delle funzioni implicite (@thm:implicit-function), che fornisce un insieme aperto $V$ di $\mathbb{R}^{n-1}$ che contiene $\mathbf{b}$, un insieme aperto $W$ di $\mathbb{R}^n$ che contiene $\mathbf{a}$ e una funzione $\varphi \colon V \to \mathbb{R}$ di classe $C^1$ con $\varphi(\mathbf{b}) = a_n$. I punti di $S \cap W$ sono esattamente i punti $(\mathbf{u}, \varphi(\mathbf{u}))$ con $\mathbf{u}$ in $V$. Deriviamo $g(\mathbf{u}, \varphi(\mathbf{u})) = c$ rispetto a $u_i$ per la regola della catena, in $\mathbf{u} = \mathbf{b}$:
$$ \partial_i g(\mathbf{a}) + \partial_n g(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = 0 , \qquad i = 1, \dots, n - 1 . $$ {#eq:lag-implicit-slope}

Sia $h(\mathbf{u}) = f(\mathbf{u}, \varphi(\mathbf{u}))$ per $\mathbf{u}$ in $V$. Consideriamo un massimo locale di $f$ su $S$; il minimo si ottiene allo stesso modo con $-f$. Per $\mathbf{u}$ vicino a $\mathbf{b}$, il punto $(\mathbf{u}, \varphi(\mathbf{u}))$ appartiene a $S$ ed è vicino a $\mathbf{a}$, poiché $\varphi$ è continua. Dunque $h(\mathbf{u}) \le f(\mathbf{a}) = h(\mathbf{b})$ vicino a $\mathbf{b}$: la funzione $h$ ha un massimo locale nel punto $\mathbf{b}$ dell'insieme aperto $V$. Per la regola di Fermat (@thm:fermat-rn) tutte le sue derivate parziali in $\mathbf{b}$ sono nulle e, per la regola della catena,
$$ \partial_i f(\mathbf{a}) + \partial_n f(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = 0 , \qquad i = 1, \dots, n - 1 . $$

Poniamo $\lambda = \partial_n f(\mathbf{a}) / \partial_n g(\mathbf{a})$. Allora $\partial_n f(\mathbf{a}) = \lambda \, \partial_n g(\mathbf{a})$. Per $i < n$, la formula precedente e l'@eq:lag-implicit-slope danno
$$ \partial_i f(\mathbf{a}) = -\partial_n f(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = -\lambda \, \partial_n g(\mathbf{a}) \, \partial_i \varphi(\mathbf{b}) = \lambda \, \partial_i g(\mathbf{a}) . $$
Dunque $\nabla f(\mathbf{a}) = \lambda \nabla g(\mathbf{a})$. Il numero $\lambda$ è unico perché $\nabla g(\mathbf{a}) \ne \mathbf{0}$.
:::

::: lean thm:lagrange-one-constraint
:::

::: definition def:lagrange-multiplier (Moltiplicatore di Lagrange e funzione di Lagrange)
Il numero $\lambda$ dell'@eq:lag-rule è il **moltiplicatore di Lagrange** di $\mathbf{a}$. La **funzione di Lagrange** di $f$ e del vincolo $g = c$ è
$$ L(\mathbf{x}, \lambda) = f(\mathbf{x}) - \lambda \big( g(\mathbf{x}) - c \big) , $$
una funzione delle $n + 1$ variabili $(\mathbf{x}, \lambda)$.
:::

::: lean def:lagrange-multiplier
:::

Le derivate parziali di $L$ rispetto a $x_1, \dots, x_n$ sono le coordinate di $\nabla f - \lambda \nabla g$, e la derivata parziale rispetto a $\lambda$ è $c - g(\mathbf{x})$. Dunque i punti critici di $L$ sono esattamente le soluzioni del sistema di $n + 1$ equazioni
$$ \nabla f(\mathbf{x}) = \lambda \, \nabla g(\mathbf{x}) , \qquad g(\mathbf{x}) = c . $$ {#eq:lag-system}
Il teorema trasforma un problema con un vincolo nella ricerca di punti critici senza vincolo, al prezzo di un'incognita in più.

## Il metodo

Il teorema dà una condizione che ogni punto di estremo deve soddisfare; non dimostra che un punto sia di estremo. Per trovare il valore massimo e il valore minimo di $f$ su $S$:

1. Mostriamo che i valori estremi esistono. Se $S$ è chiuso e limitato, è compatto, e $f$ ha un valore massimo e un valore minimo su $S$ per il @thm:extreme-value-rn.
2. Troviamo i punti di $S$ dove $\nabla g = \mathbf{0}$. Il teorema lì non dice nulla, quindi restano nell'elenco.
3. Risolviamo il sistema dell'@eq:lag-system. Le sue soluzioni sono gli altri candidati.
4. Calcoliamo $f$ in tutti i candidati. Il valore più grande è il massimo e il più piccolo è il minimo.

::: example ex:lag-circle (Il prodotto su una circonferenza)
Sia $f(x, y) = xy$ e $g(x, y) = x^2 + y^2 = 2$. La circonferenza è compatta, quindi $f$ ha un valore massimo e un valore minimo su di essa. Il gradiente $\nabla g = (2x, 2y)$ è nullo solo nell'origine, che non appartiene alla circonferenza. Il sistema dell'@eq:lag-system è
$$ y = 2\lambda x , \qquad x = 2\lambda y , \qquad x^2 + y^2 = 2 . $$
Sostituiamo la prima equazione nella seconda: $x = 4\lambda^2 x$. Se $x = 0$, allora $y = 0$ dalla prima equazione, e $(0, 0)$ non appartiene alla circonferenza. Dunque $x \ne 0$ e $\lambda^2 = \tfrac14$. Per $\lambda = \tfrac12$ si ottiene $y = x$, quindi $2x^2 = 2$ e i punti sono $(1, 1)$ e $(-1, -1)$, con $f = 1$. Per $\lambda = -\tfrac12$ si ottiene $y = -x$ e i punti $(1, -1)$ e $(-1, 1)$, con $f = -1$. Dunque il valore massimo è 1 e il valore minimo è $-1$, come mostrava la parametrizzazione nella @sec:lag-curve.
:::

::: example ex:lag-quartic (Una curva senza parametrizzazione semplice)
Troviamo i valori estremi di $f(x, y) = x^2 + y^2$ sulla curva $x^4 + y^4 = 1$, cioè i quadrati delle distanze dall'origine. La curva è chiusa e limitata, poiché $x^4 \le 1$ e $y^4 \le 1$ su di essa. Il gradiente $\nabla g = (4x^3, 4y^3)$ è nullo solo nell'origine, che non appartiene alla curva. Il sistema è $2x = 4\lambda x^3$, $2y = 4\lambda y^3$, $x^4 + y^4 = 1$.

Se $x = 0$, allora $y^4 = 1$ e i punti sono $(0, \pm 1)$ con $f = 1$; il caso $y = 0$ dà $(\pm 1, 0)$ con $f = 1$. Se $x \ne 0$ e $y \ne 0$, allora $x^2 = y^2 = 1/(2\lambda)$. Dunque $2x^4 = 1$, quindi $x^2 = y^2 = 1/\sqrt2$ e $f = \sqrt2 \approx 1.414$. Il valore massimo di $f$ è $\sqrt2$, nei quattro punti $(\pm 2^{-1/4}, \pm 2^{-1/4})$, e quello minimo è 1, nei quattro punti sugli assi. La curva è un quadrato arrotondato: i suoi vertici distano $2^{1/4} \approx 1.189$ dall'origine e i suoi lati distano 1.
:::

::: pitfall pit:lag-degenerate (Un gradiente del vincolo nullo)
Il teorema richiede $\nabla g(\mathbf{a}) \ne \mathbf{0}$, e il passo 2 del metodo non è una formalità. Prendiamo $f(x, y) = x$ sulla curva $g(x, y) = y^2 - x^3 = 0$ della @fig:lag-failure. Sulla curva $x^3 = y^2 \ge 0$, quindi $x \ge 0$, e il valore minimo di $f$ è 0, nell'origine. Ma $\nabla f = (1, 0)$ e $\nabla g = (-3x^2, 2y)$, e nell'origine $\nabla g = \mathbf{0}$. L'equazione $(1, 0) = \lambda (0, 0)$ non ha soluzione. Infatti il sistema dell'@eq:lag-system non ha proprio soluzione: la seconda equazione $0 = 2\lambda y$ dà $\lambda = 0$ oppure $y = 0$, e in entrambi i casi la prima equazione $1 = -3\lambda x^2$ è falsa. Una ricerca che salta il passo 2 non trova alcun minimo, benché ce ne sia uno.
:::

::: figure fig:lag-failure {fig=n2-lagrange-failure width=0.45}
La curva $y^2 = x^3$ e le curve di livello $x = 0, \tfrac12, 1$ (tratteggiate) di $f(x, y) = x$. Il valore minimo di $f$ sulla curva è nella cuspide, dove $\nabla g = \mathbf{0}$ e la regola $\nabla f = \lambda \nabla g$ non vale. In $(1, 1)$ i gradienti non sono paralleli e $f$ non ha un estremo.
:::

## Che cosa misura il moltiplicatore

Il moltiplicatore è più di uno strumento per la dimostrazione. Facciamo variare il livello $c$ del vincolo e sia $M(c)$ il valore massimo di $f$ sull'insieme $g = c$. Nell'@ex:lag-circle con la circonferenza $x^2 + y^2 = c$, il valore massimo di $xy$ è $M(c) = c/2$, quindi $M'(c) = \tfrac12$, che è il moltiplicatore che abbiamo trovato. Non è un caso.

::: proposition prop:lag-multiplier-rate (Il moltiplicatore come tasso di variazione)
Siano $f$ e $g$ di classe $C^1$ su un insieme aperto $U$ di $\mathbb{R}^n$. Sia $\mathbf{a}(c)$, per $c$ in un intervallo aperto, una curva differenziabile in $U$ con $g(\mathbf{a}(c)) = c$, tale che $\nabla f(\mathbf{a}(c)) = \lambda(c) \nabla g(\mathbf{a}(c))$ per ogni $c$. Allora
$$ \frac{d}{dc} f(\mathbf{a}(c)) = \lambda(c) . $$
:::

::: proof
Per la regola della catena, $\frac{d}{dc} f(\mathbf{a}(c)) = \nabla f(\mathbf{a}(c)) \cdot \mathbf{a}'(c) = \lambda(c) \, \nabla g(\mathbf{a}(c)) \cdot \mathbf{a}'(c)$. Deriviamo $g(\mathbf{a}(c)) = c$: la regola della catena dà $\nabla g(\mathbf{a}(c)) \cdot \mathbf{a}'(c) = 1$.
:::

::: lean prop:lag-multiplier-rate
:::

Dunque $\lambda$ è il tasso con cui cambia il valore ottimo quando si allenta il vincolo. In economia, dove $f$ è un profitto e $g \le c$ è un budget, $\lambda$ è il prezzo di un'unità aggiuntiva di budget, ed è detto prezzo ombra.

::: check chk:lag-theorem
1. Usa il metodo per trovare i valori estremi di $f(x, y) = x + 2y$ sull'ellisse $x^2 + 4y^2 = 8$.
2. Nel punto 1, sostituisci 8 con $c$ nel secondo membro. Trova il valore massimo $M(c)$ e verifica che $M'(8)$ sia il moltiplicatore del massimo.
:::
