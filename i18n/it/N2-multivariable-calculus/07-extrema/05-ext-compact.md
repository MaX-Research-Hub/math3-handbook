---
title: Estremi globali su insiemi compatti
source: content/N2-multivariable-calculus/07-extrema/05-ext-compact.md
source_hash: "c319deb2"
translator: agent
reviewed_by: ""
---

Un criterio locale non può trovare un estremo globale, e un estremo globale non deve per forza esistere: $x^3 - 3x + y^3 - 3y$ dell'@ex:ext-four-critical non ne ha nessuno. Su un insieme compatto il teorema di Weierstrass (@thm:extreme-value-rn) garantisce un valore massimo e un valore minimo a ogni funzione continua. La regola di Fermat dice poi dove cercarli.

## Interno e bordo

::: proposition prop:ext-candidates (Dove si trovano gli estremi di una funzione su un insieme compatto)
Sia $K \subseteq \mathbb{R}^n$ compatto e non vuoto, e sia $f \colon K \to \mathbb{R}$ continua su $K$ e differenziabile in ogni punto interno di $K$. Allora $f$ assume un valore massimo e un valore minimo su $K$. Ciascun punto in cui assume uno di essi è un punto critico di $f$ nell'interno di $K$, oppure un punto del bordo $\partial K$.
:::

::: proof
I valori esistono per il @thm:extreme-value-rn. Sia $f(\mathbf{q})$ il valore massimo. Se $\mathbf{q}$ è un punto interno di $K$ (@def:interior), esiste una palla $B(\mathbf{q}, r) \subseteq K$. Su questa palla aperta, $f$ ha un massimo locale in $\mathbf{q}$, quindi $\nabla f(\mathbf{q}) = \mathbf{0}$ per il @thm:fermat-rn. Se $\mathbf{q}$ non è un punto interno, ogni palla attorno a $\mathbf{q}$ incontra il complementare di $K$, e contiene $\mathbf{q}$, un punto di $K$. Quindi $\mathbf{q} \in \partial K$ (@def:boundary). Lo stesso ragionamento vale per il valore minimo.
:::

::: lean prop:ext-candidates
:::

Questo fornisce un metodo in tre passi.

1. Troviamo i punti critici di $f$ nell'interno di $K$ e i valori di $f$ in essi.
2. Troviamo il valore massimo e il valore minimo di $f$ sul bordo $\partial K$. Spesso possiamo parametrizzare il bordo e usare l'analisi di una variabile.
3. Confrontiamo tutti questi valori. Il più grande è il massimo di $f$ su $K$, e il più piccolo è il minimo.

Non è necessario classificare i punti critici nel passo 1: il confronto nel passo 3 fa il lavoro.

::: example ex:ext-disc (Una funzione sul disco chiuso)
Sia $f(x, y) = x^2 + 2y^2 - x$ sul disco unitario chiuso $K = \{x^2 + y^2 \le 1\}$.

*Interno.* Il gradiente $(2x - 1, \ 4y)$ è nullo solo in $(\tfrac12, 0)$, che appartiene al disco aperto. Lì $f = \tfrac14 - \tfrac12 = -\tfrac14$.

*Bordo.* Sulla circonferenza, $x = \cos\theta$ e $y = \sin\theta$, quindi
$$ f = \cos^2\theta + 2\sin^2\theta - \cos\theta = 2 - \cos^2\theta - \cos\theta . $$
Con $c = \cos\theta \in [-1, 1]$ si ottiene $p(c) = 2 - c^2 - c$. La sua derivata $-2c - 1$ è nulla per $c = -\tfrac12$, dove $p = \tfrac94$. Agli estremi, $p(1) = 0$ e $p(-1) = 2$. Dunque sulla circonferenza il valore massimo è $\tfrac94$, nei due punti $(-\tfrac12, \pm\tfrac{\sqrt3}{2})$, e il valore minimo è 0, in $(1, 0)$.

*Confronto.* I valori sono $-\tfrac14$, $\tfrac94$ e $0$. Quindi il minimo di $f$ su $K$ è $-\tfrac14$, nel punto interno $(\tfrac12, 0)$, e il massimo è $\tfrac94$, in due punti del bordo. La @fig:ext-compact-extrema mostra il grafico e le curve di livello. Nei due punti di massimo, la curva di livello $f = \tfrac94$ tocca la circonferenza dall'esterno.
:::

::: figure fig:ext-compact-extrema {fig=n2-compact-extrema width=0.95}
La funzione $x^2 + 2y^2 - x$ sul disco unitario chiuso. (a) Il grafico, con le altezze moltiplicate per $1/2$, con la curva del bordo. Il minimo $-\tfrac14$ è in un punto interno, e il massimo $\tfrac94$ è in due punti del bordo. (b) Le curve di livello sono ellissi attorno a $(\tfrac12, 0)$. L'ellisse tratteggiata $f = \tfrac94$ tocca la circonferenza nei due punti di massimo.
:::

Il gradiente in un punto di massimo non è nullo: in $(-\tfrac12, \tfrac{\sqrt3}{2})$ vale $(-2, 2\sqrt3)$, che punta verso l'esterno del disco, lungo il raggio. Il Capitolo 9 trasforma questa osservazione nel metodo dei moltiplicatori di Lagrange.

## Funzioni coercive

Su un insieme non limitato potrebbe non esserci un minimo: $e^x$ non ne ha nessuno su $\mathbb{R}$. Una condizione di crescita all'infinito ne garantisce l'esistenza.

::: definition def:coercive (Funzione coerciva)
Una funzione $f \colon \mathbb{R}^n \to \mathbb{R}$ è **coerciva** quando $f(\mathbf{x}) \to \infty$ quando $\lVert \mathbf{x} \rVert \to \infty$. Cioè, per ogni $M$ esiste un $R$ tale che $f(\mathbf{x}) > M$ per ogni $\mathbf{x}$ con $\lVert \mathbf{x} \rVert > R$.
:::

::: lean def:coercive
:::

::: proposition prop:ext-coercive-min (Una funzione coerciva ammette un minimo)
Sia $f \colon \mathbb{R}^n \to \mathbb{R}$ continua e coerciva. Allora $f$ ha un minimo globale. Se $f$ è differenziabile, ogni punto di minimo è un punto critico.
:::

::: proof
Scegliamo un punto qualsiasi $\mathbf{p}$ e poniamo $M = f(\mathbf{p})$. Scegliamo $R$ tale che $f(\mathbf{x}) > M$ per $\lVert \mathbf{x} \rVert > R$. Allora $\lVert \mathbf{p} \rVert \le R$. La palla chiusa $\overline{B}(\mathbf{0}, R)$ è compatta, quindi $f$ vi assume un valore minimo in un certo $\mathbf{q}$ (@thm:extreme-value-rn). Allora $f(\mathbf{q}) \le f(\mathbf{p}) = M$, e fuori dalla palla $f > M \ge f(\mathbf{q})$. Dunque $f(\mathbf{q})$ è il valore minimo di $f$ su $\mathbb{R}^n$. Un minimo globale è un minimo locale nell'aperto $\mathbb{R}^n$, quindi è un punto critico per il @thm:fermat-rn.
:::

::: lean prop:ext-coercive-min
:::

Dunque per una funzione differenziabile coerciva il minimo globale è il punto critico con il valore più piccolo, e non c'è alcun bordo da esaminare.

::: example ex:ext-coercive (Una funzione coerciva con due minimi)
Sia $f(x, y) = x^4 + y^4 - 4xy$. Poniamo $r = \lVert (x, y) \rVert$. Poiché $(a + b)^2 \le 2(a^2 + b^2)$, si ha $r^4 = (x^2 + y^2)^2 \le 2(x^4 + y^4)$. Inoltre $|4xy| \le 2(x^2 + y^2) = 2r^2$. Quindi $f \ge \tfrac12 r^4 - 2r^2$, che tende a $\infty$, e $f$ è coerciva.

I punti critici soddisfano $4x^3 - 4y = 0$ e $4y^3 - 4x = 0$. Dunque $y = x^3$ e $x = y^3 = x^9$, da cui $x = 0$ oppure $x^8 = 1$, cioè $x \in \{0, 1, -1\}$. I punti critici sono $(0, 0)$, $(1, 1)$ e $(-1, -1)$, con valori rispettivamente $0$, $-2$ e $-2$. Per la @prop:ext-coercive-min il minimo globale è $-2$, in $(1, 1)$ e in $(-1, -1)$. Nell'origine la matrice hessiana è $\begin{bmatrix} 0 & -4 \\ -4 & 0 \end{bmatrix}$, con $D = -16 < 0$, quindi l'origine è un punto di sella tra i due minimi.
:::

La stessa idea funziona su un insieme aperto quando $f$ cresce verso il bordo.

::: example ex:ext-box-global (Ancora la scatola)
La superficie $S(x, y) = xy + 64/x + 64/y$ dell'@ex:ext-box è definita nel quadrante aperto $x, y > 0$. Sia $K = [1, 48]^2$. Fuori da $K$, $S > 48$. Infatti, se $x < 1$ allora $64/x > 64$, e lo stesso vale per $y$. Se $x, y \ge 1$ e $x > 48$, allora $xy > 48$, e lo stesso vale per $y$. Sul bordo di $K$, dove $x$ o $y$ vale 1 oppure 48, le stesse stime danno ancora $S > 48$. Il quadrato $K$ è compatto, quindi $S$ assume su $K$ un valore minimo, che è al più $S(4, 4) = 48$. Dunque il valore minimo non si trova su $\partial K$ e, per la @prop:ext-candidates, è in un punto critico. L'unico è $(4, 4)$. Quindi $S(4, 4) = 48$ è il valore minimo su $K$, e poiché $S > 48$ fuori da $K$, è il minimo globale.
:::

::: check chk:ext-compact
1. Trova il valore massimo e il valore minimo di $f(x, y) = x + y$ sul disco unitario chiuso.
2. È coerciva $f(x, y) = x^2 - y^2$? È coerciva $x^2 + y^2 - 10x$?
:::
