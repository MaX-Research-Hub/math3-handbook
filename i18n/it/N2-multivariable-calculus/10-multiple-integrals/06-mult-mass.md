---
title: Area, volume e massa
source: content/N2-multivariable-calculus/10-multiple-integrals/06-mult-mass.md
source_hash: "fab94364"
translator: agent
reviewed_by: ""
---

L'integrale su una regione somma piccoli contributi $f(\mathbf{x}) \, v(R)$, uno per ogni piccola scatola $R$. Ogni grandezza costruita in questo modo a partire da pezzi piccoli è un integrale. Con $f = 1$ si ottiene l'area di una regione piana o il volume di un solido. Con $f$ densità si ottiene una massa.

Consideriamo una lastra sottile che occupa una regione $D$ del piano, e sia $\rho(x, y) > 0$ la sua densità, la massa per unità di area. Un piccolo rettangolo $R$ attorno al punto $(x, y)$ ha una massa prossima a $\rho(x, y) \, v(R)$. La somma di queste masse è una somma di Riemann di $\rho$, quindi la massa della lastra è $m = \iint_D \rho \, dA$. Lo stesso vale per un solido in $\mathbb{R}^3$, con la massa per unità di volume.

## Il centro di massa

Una lastra resta appoggiata sulla punta di un ago senza cadere quando l'ago si trova sotto il suo centro di massa. Per due masse $m_1$ e $m_2$ nei punti $x_1$ e $x_2$ di una barra, il punto di equilibrio $\bar x$ soddisfa $m_1 (x_1 - \bar x) + m_2 (x_2 - \bar x) = 0$, quindi $\bar x = (m_1 x_1 + m_2 x_2)/(m_1 + m_2)$. Per una lastra, la somma diventa un integrale.

::: definition def:centre-of-mass (Centro di massa)
Sia $D \subseteq \mathbb{R}^n$ di Jordan misurabile con $v(D) > 0$ e sia $\rho$ continua e positiva sulla chiusura di $D$. La massa di $D$ con densità $\rho$ è $m = \int_D \rho$. Il **centro di massa** di $D$ è il punto $\bar{\mathbf{x}}$ con le coordinate
$$ \bar x_i = \frac{1}{m} \int_D x_i \, \rho(\mathbf{x}) \, d\mathbf{x} , \qquad i = 1, \dots, n . $$
Quando $\rho$ è costante, $\bar{\mathbf{x}}$ non dipende da $\rho$ ed è il baricentro di $D$.
:::

::: lean def:centre-of-mass
:::

La definizione dice che $\int_D (x_i - \bar x_i) \rho(\mathbf{x}) \, d\mathbf{x} = 0$ per ogni $i$: la lastra è in equilibrio su ogni retta passante per $\bar{\mathbf{x}}$ e parallela a un asse. L'integrale $\int_D x_i \rho$ è il momento della lastra rispetto al piano $x_i = 0$. Un baricentro è una media: $\bar x_i$ è il valore medio $\frac{1}{v(D)} \int_D x_i$ della coordinata $x_i$ su $D$.

La simmetria semplifica il lavoro. Supponiamo che $D$ e $\rho$ non cambino rispetto alla riflessione $x_1 \mapsto -x_1$. Allora i contributi di $\mathbf{x}$ e del suo punto speculare a $\int_D x_1 \rho$ si annullano a vicenda, quindi $\bar x_1 = 0$. Per una regione del secondo tipo, questo è il fatto che l'integrale di una funzione dispari su $[-q, q]$ è 0, applicato all'integrale interno.

::: example ex:mult-half-disc (Il centro di un semidisco)
Sia $D = \{(x, y) : x^2 + y^2 \le 1, \ y \ge 0\}$ con densità costante 1. La sua area è $\pi/2$, metà dell'area del disco unitario. È simmetrico rispetto a $x \mapsto -x$, quindi $\bar x = 0$. È del primo tipo con $g = 0$ e $h(x) = \sqrt{1 - x^2}$, quindi
$$ \iint_D y \, dA = \int_{-1}^1 \Big( \int_0^{\sqrt{1 - x^2}} y \, dy \Big) dx = \int_{-1}^1 \frac{1 - x^2}{2} \, dx = \frac23 . $$
Dunque $\bar y = \frac{2/3}{\pi/2} = \frac{4}{3\pi} \approx 0.424$. Il baricentro si trova sotto l'altezza media $\frac12$ del semidisco, perché il semidisco è più largo vicino alla base, come mostra la @fig:mult-centre-of-mass.
:::

::: figure fig:mult-centre-of-mass {fig=n2-centre-of-mass width=0.5}
Il semidisco $x^2 + y^2 \le 1$, $y \ge 0$, e il suo baricentro $(0, 4/(3\pi)) \approx (0, 0.424)$. Una lastra di questa forma è in equilibrio su un filo lungo la linea tratteggiata.
:::

## Momenti d'inerzia

Un corpo che ruota attorno a un asse oppone resistenza a una variazione della sua velocità di rotazione. Un piccolo pezzo di massa $\rho \, v(R)$ alla distanza $r$ dall'asse si muove con velocità scalare $r\omega$ quando il corpo ruota con velocità angolare $\omega$, quindi la sua energia cinetica è $\frac12 \rho \, v(R) \, r^2 \omega^2$. Sommando sui pezzi si ottiene $\frac12 I \omega^2$, dove $I$ è l'integrale seguente.

::: definition def:moment-of-inertia (Momento d'inerzia)
Siano $D$ e $\rho$ come nella @def:centre-of-mass e sia $r(\mathbf{x})$ la distanza da $\mathbf{x}$ a una retta fissa, l'asse. Il **momento d'inerzia** di $D$ rispetto all'asse è
$$ I = \int_D r(\mathbf{x})^2 \, \rho(\mathbf{x}) \, d\mathbf{x} . $$
:::

::: lean def:moment-of-inertia
:::

Per una lastra nel piano $xy$ e per l'asse passante per l'origine e perpendicolare alla lastra, $r^2 = x^2 + y^2$.

::: example ex:mult-rectangle-inertia (Una lastra rettangolare)
Sia $D = [-a, a] \times [-b, b]$ con densità 1, quindi la massa è $m = 4ab$. Rispetto all'asse passante per il centro e perpendicolare alla lastra,
$$ I = \iint_D (x^2 + y^2) \, dA = 2b \int_{-a}^a x^2 \, dx + 2a \int_{-b}^b y^2 \, dy = \frac{4ab}{3} (a^2 + b^2) = \frac{m}{3} (a^2 + b^2) . $$
Per una lastra quadrata con $a = b$, $I = \frac23 m a^2$.
:::

::: check chk:mult-mass
1. Trova il baricentro del triangolo con vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$.
2. Una lastra quadrata $[0, 1]^2$ ha densità $\rho(x, y) = x + y$. Trova la sua massa e il suo centro di massa.
:::
