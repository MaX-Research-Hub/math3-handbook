---
title: Punti critici
source: content/N2-multivariable-calculus/07-extrema/01-ext-critical.md
source_hash: "6ac7c12e"
translator: agent
reviewed_by: ""
---

Sia $U \subseteq \mathbb{R}^n$ un insieme aperto e $f \colon U \to \mathbb{R}$. Le nozioni di N1 si estendono con la norma al posto del valore assoluto (@def:local-maximum, @def:local-minimum). La funzione $f$ ha un massimo locale in $\mathbf{a} \in U$ quando esiste un $\delta > 0$ tale che $f(\mathbf{x}) \le f(\mathbf{a})$ per ogni $\mathbf{x} \in U$ con $\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$. Ha un massimo locale stretto quando $f(\mathbf{x}) < f(\mathbf{a})$ per questi $\mathbf{x} \ne \mathbf{a}$. I minimi locali si definiscono con le disuguaglianze invertite, e un estremo locale è un massimo locale o un minimo locale. Un massimo globale è un punto $\mathbf{a}$ tale che $f(\mathbf{x}) \le f(\mathbf{a})$ per ogni $\mathbf{x}$ nel dominio.

## Regola di Fermat in più variabili

Se $f$ ha un massimo locale in $\mathbf{a}$, allora la funzione di una variabile $t \mapsto f(\mathbf{a} + t\mathbf{e}_i)$ ha un massimo locale in $t = 0$. La regola di Fermat di N1 implica allora che la sua derivata è nulla, e questa derivata è una derivata parziale di $f$.

::: theorem thm:fermat-rn (Regola di Fermat in $\mathbb{R}^n$)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $f \colon U \to \mathbb{R}$ e supponiamo che $f$ abbia un estremo locale in $\mathbf{a} \in U$.

1. Se la derivata parziale $\partial_i f(\mathbf{a})$ esiste, allora $\partial_i f(\mathbf{a}) = 0$.
2. Se $f$ è differenziabile in $\mathbf{a}$, allora $\nabla f(\mathbf{a}) = \mathbf{0}$ e la derivata direzionale $D_{\mathbf{u}} f(\mathbf{a})$ è nulla per ogni versore $\mathbf{u}$.
:::

::: proof
Supponiamo che $f$ abbia un massimo locale in $\mathbf{a}$, con il numero $\delta$. Poiché $U$ è aperto, esiste un $r > 0$ tale che $B(\mathbf{a}, r) \subseteq U$, e possiamo scegliere $r \le \delta$. Poniamo $g(t) = f(\mathbf{a} + t\mathbf{e}_i)$ per $|t| < r$. Il punto $\mathbf{a} + t\mathbf{e}_i$ dista $|t|$ da $\mathbf{a}$, quindi $g(t) \le g(0)$ per $|t| < r$. Dunque $g$ ha un massimo locale nel punto interno 0 del suo intervallo. La derivata $g'(0)$ è il limite di $\big(f(\mathbf{a} + t\mathbf{e}_i) - f(\mathbf{a})\big)/t$, cioè $\partial_i f(\mathbf{a})$ (@def:partial-derivative). Per la regola di Fermat (@thm:fermat-extremum), $g'(0) = 0$. Questo dimostra il punto 1.

Se $f$ è differenziabile in $\mathbf{a}$, tutte le derivate parziali esistono in quel punto e sono le componenti di $\nabla f(\mathbf{a})$ (@def:gradient). Per il punto 1 sono tutte nulle. Allora $D_{\mathbf{u}} f(\mathbf{a}) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = 0$. In un minimo locale si applica lo stesso ragionamento a $-f$.
:::

::: lean thm:fermat-rn
:::

Il teorema fornisce un elenco ridotto di candidati per gli estremi locali. Diamo un nome a questi punti, come in N1.

::: definition def:critical-point (Punto critico)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto e sia $f \colon U \to \mathbb{R}$ differenziabile in $\mathbf{a} \in U$. Il punto $\mathbf{a}$ è un **punto critico** di $f$ quando $\nabla f(\mathbf{a}) = \mathbf{0}$. Il valore $f(\mathbf{a})$ è allora un valore critico di $f$.
:::

::: lean def:critical-point
:::

Per trovare i punti critici risolviamo il sistema di $n$ equazioni $\partial_1 f = 0, \dots, \partial_n f = 0$ in $n$ incognite. Il sistema spesso non è lineare e non esiste un metodo generale. Conviene scomporre in fattori dove si può e usare un'equazione per eliminare un'incognita dalle altre.

::: example ex:ext-four-critical (Quattro punti critici)
Sia $f(x, y) = x^3 - 3x + y^3 - 3y$ su $\mathbb{R}^2$. Allora
$$ \nabla f(x, y) = (3x^2 - 3, \ 3y^2 - 3) , $$
che è nullo esattamente quando $x = \pm 1$ e $y = \pm 1$. Quindi $f$ ha quattro punti critici, con i valori
$$ f(1, 1) = -4, \qquad f(-1, -1) = 4, \qquad f(1, -1) = f(-1, 1) = 0 . $$
Qui $f(x, y) = g(x) + g(y)$ con $g(t) = t^3 - 3t$, e $g$ ha un minimo locale $-2$ in $t = 1$ e un massimo locale $2$ in $t = -1$. Intorno a $(1, 1)$ entrambi i termini sono almeno $-2$, quindi $f$ ha un minimo locale $-4$ in quel punto. Allo stesso modo, $f$ ha un massimo locale $4$ in $(-1, -1)$. In $(1, -1)$ la funzione $f(x, -1) = g(x) + 2$ ha un minimo locale in $x = 1$, ma $f(1, y) = -2 + g(y)$ ha un massimo locale in $y = -1$. Quindi intorno a $(1, -1)$ ci sono valori maggiori e minori di $f(1, -1)$, e $f$ non ha un estremo locale in quel punto. Lo stesso vale in $(-1, 1)$. La @fig:ext-critical-points mostra il grafico e le curve di livello.

Nessuno dei quattro punti è un estremo globale: $f(x, 0) = x^3 - 3x$ tende a $\infty$ quando $x \to \infty$ e a $-\infty$ quando $x \to -\infty$.
:::

::: example ex:ext-box (Una scatola di superficie minima)
Una scatola aperta, senza coperchio, ha volume 32. La sua base è $x$ per $y$, e la sua altezza è $z = 32/(xy)$. L'area della base e dei quattro lati è
$$ S(x, y) = xy + 2xz + 2yz = xy + \frac{64}{x} + \frac{64}{y} , \qquad x, y > 0 . $$
I punti critici soddisfano
$$ \frac{\partial S}{\partial x} = y - \frac{64}{x^2} = 0, \qquad \frac{\partial S}{\partial y} = x - \frac{64}{y^2} = 0 . $$
La prima equazione dà $y = 64/x^2$. Sostituiamo nella seconda: $x = 64 x^4 / 4096 = x^4/64$, quindi $x^3 = 64$ e $x = 4$. Allora $y = 4$ e $z = 2$, e $S(4, 4) = 16 + 16 + 16 = 48$. Quindi $(4, 4)$ è l'unico punto critico. La @sec:ext-second-test mostra che è un minimo locale, e la @sec:ext-compact mostra che è il minimo globale.
:::

::: pitfall pit:ext-critical-not-extremum
La regola di Fermat vale solo in un senso. Un punto critico non è sempre un estremo: i punti $(1, -1)$ e $(-1, 1)$ dell'@ex:ext-four-critical sono critici, ma $f$ non ha un estremo locale in quei punti. Inoltre, un estremo non è sempre un punto critico, in due casi. Primo, $f$ potrebbe non essere differenziabile in quel punto: $\lVert \mathbf{x} \rVert$ ha il suo minimo in $\mathbf{0}$, dove non ha derivate parziali. Secondo, il punto potrebbe trovarsi sul bordo del dominio: sul disco unitario chiuso, $f(x, y) = x$ ha il suo massimo in $(1, 0)$, ma $\nabla f = (1, 0)$ in quel punto. Il teorema richiede un insieme aperto $U$, così che si possa confrontare $f$ da entrambe le parti di $\mathbf{a}$ lungo ogni asse.
:::

::: check chk:ext-critical
1. Trova i punti critici di $f(x, y) = x^2 + xy + y^2 - 3y$ e il valore di $f$ in essi.
2. Perché $f(x, y) = 2x - y + 5$ non ha estremi locali su $\mathbb{R}^2$?
:::
