---
title: Continuità
source: content/N1-calculus/05-continuity/04-cont-continuity.md
source_hash: "20967959"
translator: agent
reviewed_by: ""
---

Per un polinomio $p$ abbiamo trovato, nell'@ex:cont-limit-algebra, che $\lim_{x \to a} p(x) = p(a)$: il limite coincide con il valore. Per la funzione $H$ dell'@ex:cont-no-limit questo non vale in 0, dove il grafico di $H$ ha un salto. A scuola una funzione continua è quella il cui grafico si può disegnare senza staccare la penna. La definizione rende precisa questa idea, un punto alla volta: piccole variazioni di $x$ vicino ad $a$ producono piccole variazioni di $f(x)$ vicino a $f(a)$.

Riprendiamo $f(x) = x^2$ in $a = 1$. Per ottenere $|x^2 - 1| < 0.01$ basta che $|x - 1| < 0.0033$, per la ricetta $\delta = \min(1, \varepsilon/3)$ dell'@ex:cont-limit-proofs. È il rettangolo della @fig:cont-epsilon-delta, ma ora il centro del rettangolo è il punto $(a, f(a))$ del grafico, ed è ammesso il punto $x = a$.

::: definition def:continuous-at (Continuità in un punto)
Sia $f : D \to \mathbb{R}$ e $a \in D$. La funzione $f$ è **continua** in $a$ quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ |f(x) - f(a)| < \varepsilon \quad\text{per ogni } x \in D \text{ con } |x - a| < \delta . $$
Se $f$ non è continua in $a$, si dice che $f$ è discontinua in $a$ e che $a$ è un punto di discontinuità di $f$.
:::

La definizione differisce dalla @def:function-limit in due punti: $a$ deve appartenere a $D$, e $L$ è $f(a)$. Se $a$ è un punto di $D$ attorno al quale ci sono altri punti di $D$ arbitrariamente vicini, le due definizioni coincidono: $f$ è continua in $a$ esattamente quando $\lim_{x \to a} f(x) = f(a)$. Questa è la forma che usiamo più spesso. Se $a$ non ha altri punti di $D$ vicini, come $a = 1$ in $D = \{1, 2, 3\}$, un $\delta$ piccolo lascia solo $x = a$, e ogni $f$ è continua in $a$.

::: definition def:continuous-on (Continuità su un insieme)
Sia $f : D \to \mathbb{R}$ e $S \subseteq D$. La funzione $f$ è continua su $S$ quando è continua in ogni punto di $S$. Una **funzione continua** è una funzione continua in ogni punto del suo dominio.
:::

Grazie al @thm:sequential-criterion, la continuità è un enunciato sulle successioni, ed è così che la usiamo nella maggior parte delle dimostrazioni.

::: corollary cor:cont-sequential (Continuità sequenziale)
Una funzione $f : D \to \mathbb{R}$ è continua in $a \in D$ se e solo se $f(x_n) \to f(a)$ per ogni successione $(x_n)$ in $D$ con $x_n \to a$.
:::

::: proof
I termini con $x_n = a$ hanno $f(x_n) = f(a)$, quindi non cambiano nulla. Per gli altri termini si usa il @thm:sequential-criterion con $L = f(a)$. Se $a$ non ha altri punti di $D$ vicini, ogni successione in $D$ che tende ad $a$ è uguale ad $a$ da un certo indice in poi, ed entrambi gli enunciati sono veri.
:::

::: lean cor:cont-sequential
:::

Quindi una funzione continua commuta con i limiti di successioni: $f(\lim x_n) = \lim f(x_n)$. Le regole della @sec:cont-limit-algebra danno le prime funzioni continue.

::: theorem thm:continuity-algebra (Somme, prodotti e quozienti di funzioni continue)
Siano $f$ e $g$ continue in $a \in D$. Allora $f + g$, $cf$ per ogni numero $c$ e $fg$ sono continue in $a$. Se $g(a) \ne 0$, allora $f/g$ è continua in $a$.
:::

::: proof
Sia $x_n \to a$ in $D$. Per il @cor:cont-sequential, $f(x_n) \to f(a)$ e $g(x_n) \to g(a)$. Allora il @thm:limit-algebra dà $f(x_n) + g(x_n) \to f(a) + g(a)$, e analogamente per $cf$ e $fg$, quindi il @cor:cont-sequential dà la continuità. Per $f/g$, il dominio è l'insieme degli $x \in D$ con $g(x) \ne 0$, e per una successione in questo dominio si ha $g(x_n) \to g(a) \ne 0$, quindi $f(x_n)/g(x_n) \to f(a)/g(a)$.
:::

::: proposition prop:polynomials-continuous (I polinomi sono continui)
Ogni polinomio $p(x) = c_0 + c_1 x + \dots + c_k x^k$ è continuo su $\mathbb{R}$. Ogni funzione razionale $p/q$, con $p$ e $q$ polinomi, è continua in ogni $a$ con $q(a) \ne 0$.
:::

::: proof
Una funzione costante è continua, con qualsiasi $\delta$. La funzione $x \mapsto x$ è continua, con $\delta = \varepsilon$. Per il @thm:continuity-algebra e per induzione su $j$, ogni potenza $x^j = x \cdot x^{j - 1}$ è continua, quindi ogni $c_j x^j$ è continua, e lo è anche la loro somma. L'enunciato su $p/q$ è la parte sui quozienti del @thm:continuity-algebra.
:::

Alcune funzioni non si costruiscono a partire da $x$ con le quattro operazioni. Per queste torniamo alla definizione.

::: example ex:cont-sqrt (Altre due funzioni continue)
1. Il valore assoluto. La disuguaglianza $\big||x| - |a|\big| \le |x - a|$ (che segue dalla disuguaglianza triangolare, @thm:reals-triangle) mostra che $\delta = \varepsilon$ funziona in ogni $a$. Quindi $x \mapsto |x|$ è continua su $\mathbb{R}$.
2. La radice quadrata su $[0, \infty)$. Per $a > 0$,
$$ \left|\sqrt x - \sqrt a\right| = \frac{|x - a|}{\sqrt x + \sqrt a} \le \frac{|x - a|}{\sqrt a} , $$
quindi funziona $\delta = \varepsilon\sqrt a$. Per $a = 0$, si ha $\sqrt x < \varepsilon$ quando $0 \le x < \varepsilon^2$, quindi funziona $\delta = \varepsilon^2$. Il $\delta$ dipende da $a$: vicino a 0 deve essere più piccolo. Il Capitolo 6 riprende la questione con la continuità uniforme.
:::

Passiamo alla composizione. Se $g$ è continua in $a$ e $f$ è continua in $g(a)$, una piccola variazione di $x$ produce una piccola variazione di $g(x)$, che produce una piccola variazione di $f(g(x))$. La @fig:cont-composition mostra i due passi.

::: figure fig:cont-composition {fig=n1-composition-continuity width=0.8}
Continuità di $f \circ g$ in $a$, in due passi. L'obiettivo è l'intervallo di semiampiezza $\varepsilon$ attorno a $f(b)$, con $b = g(a)$. La continuità di $f$ in $b$ dà un intervallo di semiampiezza $\eta$ attorno a $b$ che $f$ manda nell'obiettivo. La continuità di $g$ in $a$ dà un intervallo di semiampiezza $\delta$ attorno ad $a$ che $g$ manda nell'intervallo intermedio.
:::

::: theorem thm:composition-continuous (Composizioni di funzioni continue)
Siano $g : D \to \mathbb{R}$ e $f : E \to \mathbb{R}$, con $g(x) \in E$ per ogni $x \in D$. Se $g$ è continua in $a$ e $f$ è continua in $b = g(a)$, allora $f \circ g$ è continua in $a$.
:::

::: proof
Sia $\varepsilon > 0$. Poiché $f$ è continua in $b$, esiste un $\eta > 0$ tale che $|f(y) - f(b)| < \varepsilon$ per ogni $y \in E$ con $|y - b| < \eta$. Poiché $g$ è continua in $a$, applicando la definizione con $\eta$ al posto di $\varepsilon$, esiste un $\delta > 0$ tale che $|g(x) - b| < \eta$ per ogni $x \in D$ con $|x - a| < \delta$. Per questi $x$ poniamo $y = g(x)$: allora $y \in E$ e $|y - b| < \eta$, quindi $|f(g(x)) - f(g(a))| < \varepsilon$.
:::

Per esempio $\sqrt{1 + x^2}$ è continua su $\mathbb{R}$: è la radice quadrata di un polinomio che assume solo valori positivi. Allo stesso modo $|p(x)|$ è continua per ogni polinomio $p$. Una funzione continua, inoltre, vicino a un punto conserva il segno che ha nel punto; il Capitolo 6 usa questo fatto nella dimostrazione del teorema dei valori intermedi.

::: proposition prop:cont-sign (Le funzioni continue conservano il segno vicino a un punto)
Sia $f$ continua in $a$ con $f(a) > 0$. Allora esiste un $\delta > 0$ tale che $f(x) > f(a)/2 > 0$ per ogni $x \in D$ con $|x - a| < \delta$. Lo stesso vale con tutti i segni invertiti.
:::

::: proof
Applichiamo la @def:continuous-at con $\varepsilon = f(a)/2$. Per $|x - a| < \delta$ si ottiene $f(x) > f(a) - \varepsilon = f(a)/2$.
:::

::: pitfall pit:cont-limit-of-composition
Con i limiti la composizione richiede attenzione: la funzione esterna deve essere continua. Sia $g(x) = 0$ per ogni $x$, e sia $f(y) = 1$ per $y \ne 0$ e $f(0) = 0$. Allora $\lim_{x \to 0} g(x) = 0$ e $\lim_{y \to 0} f(y) = 1$, ma $f(g(x)) = 0$ per ogni $x$, quindi $\lim_{x \to 0} f(g(x)) = 0 \ne 1$. La regola «$\lim f(g(x)) = f(\lim g(x))$» vale quando $f$ è continua nel limite di $g$ (@exr:cont-limit-composition).
:::

::: remark rem:cont-domain-matters (Il dominio conta)
La continuità dipende dal dominio. La funzione $H$ non è continua in 0 come funzione su $\mathbb{R}$. La sua restrizione a $[0, \infty)$ è la costante 1, che è continua. La funzione $1/x$ su $D = \mathbb{R} \setminus \{0\}$ è continua in ogni punto del suo dominio, quindi è una funzione continua, benché il suo grafico abbia due pezzi. Non ha valore in 0, quindi la questione della continuità in 0 non si pone.
:::

::: check chk:cont-continuity
1. Dai un $\delta$ per la continuità di $x^2$ in $a = 3$ con $\varepsilon = 0.1$.
2. In quali punti è continua la funzione $\dfrac{x + 1}{x^2 - 4}$? Indica i risultati che usi.
3. Dimostra con il @cor:cont-sequential che $H$ non è continua in 0, usando una successione.
:::
