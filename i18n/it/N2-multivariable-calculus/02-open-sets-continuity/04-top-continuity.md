---
title: Limiti e continuità
source: content/N2-multivariable-calculus/02-open-sets-continuity/04-top-continuity.md
source_hash: "887834c5"
translator: agent
reviewed_by: ""
---

Sia $D \subseteq \mathbb{R}^n$ e $\mathbf{f} \colon D \to \mathbb{R}^m$. Le definizioni di N1 si estendono con le norme al posto dei valori assoluti. Un punto $\mathbf{a}$ è un [punto di accumulazione]{.idx} di $D$ se ogni palla $B(\mathbf{a}, r)$ contiene un punto di $D$ diverso da $\mathbf{a}$. Il punto $\mathbf{a}$ può non appartenere a $D$. Per esempio, $\mathbf{0}$ è un punto di accumulazione di $\mathbb{R}^2 \setminus \{\mathbf{0}\}$.

::: definition def:top-function-limit (Limite di una funzione di più variabili)
Sia $\mathbf{a}$ un punto di accumulazione di $D$. La funzione $\mathbf{f}$ ha limite $\mathbf{L} \in \mathbb{R}^m$ in $\mathbf{a}$, e scriviamo $\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{L}$, se per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{L} \rVert < \varepsilon$ per ogni $\mathbf{x} \in D$ con $0 < \lVert \mathbf{x} - \mathbf{a} \rVert < \delta$.
:::

::: lean def:top-function-limit
:::

::: definition def:continuous-rn (Continuità in $\mathbb{R}^n$)
La funzione $\mathbf{f}$ è continua in $\mathbf{a} \in D$ se per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{a}) \rVert < \varepsilon$ per ogni $\mathbf{x} \in D$ con $\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$. È continua su $D$ se è continua in ogni punto di $D$.
:::

::: lean def:continuous-rn
:::

In un punto di accumulazione $\mathbf{a}$ di $D$ che appartiene a $D$, la continuità significa $\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{a})$. In termini di palle, $\mathbf{f}$ manda i punti di $D$ in $B(\mathbf{a}, \delta)$ in punti di $B(\mathbf{f}(\mathbf{a}), \varepsilon)$. La @fig:top-surface-continuous lo mostra per una funzione di due variabili, il cui grafico è una superficie.

::: figure fig:top-surface-continuous {fig=n2-surface-continuous width=0.7}
Il grafico $z = f(x, y)$ di una funzione continua di due variabili sul quadrato $[-1, 1]^2$, disegnato come una rete di curve. I punti $\mathbf{x}$ di un piccolo disco attorno a $\mathbf{a}$ nel piano hanno valori $f(\mathbf{x})$ vicini a $f(\mathbf{a})$, quindi la parte del grafico sopra il disco resta vicina al punto $(\mathbf{a}, f(\mathbf{a}))$.
:::

La dimostrazione del criterio sequenziale di N1 (@thm:sequential-criterion) funziona senza cambiamenti con le norme.

::: proposition prop:top-sequential-criterion (Criterio sequenziale in $\mathbb{R}^n$)
La funzione $\mathbf{f} \colon D \to \mathbb{R}^m$ è continua in $\mathbf{a} \in D$ se e solo se $\mathbf{f}(\mathbf{x}_k) \to \mathbf{f}(\mathbf{a})$ per ogni successione $(\mathbf{x}_k)$ in $D$ con $\mathbf{x}_k \to \mathbf{a}$. Allo stesso modo, $\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{L}$ se e solo se $\mathbf{f}(\mathbf{x}_k) \to \mathbf{L}$ per ogni successione in $D \setminus \{\mathbf{a}\}$ che converge a $\mathbf{a}$.
:::

::: lean prop:top-sequential-criterion
:::

::: proposition prop:top-continuity-rules (Costruzione di funzioni continue)
1. Un'applicazione $\mathbf{f} = (f_1, \dots, f_m) \colon D \to \mathbb{R}^m$ è continua in $\mathbf{a}$ se e solo se lo è ogni componente $f_i$.
2. Somme, prodotti e quozienti (dove il denominatore non è 0) di funzioni continue $D \to \mathbb{R}$ sono continui.
3. Se $\mathbf{f}$ è continua in $\mathbf{a}$ e $\mathbf{g}$ è continua in $\mathbf{f}(\mathbf{a})$, allora $\mathbf{g} \circ \mathbf{f}$ è continua in $\mathbf{a}$.
4. Le applicazioni lineari, le funzioni coordinate $\mathbf{x} \mapsto x_i$ e la norma $\mathbf{x} \mapsto \lVert \mathbf{x} \rVert$ sono continue su $\mathbb{R}^n$.
:::

::: proof
I punti da 1 a 3 seguono dal criterio sequenziale con la @prop:coordinatewise-convergence e dall'algebra dei limiti di N1 (@thm:limit-algebra). Le applicazioni lineari sono continue per la @prop:linear-maps-continuous, e $\mathbf{x} \mapsto x_i$ è l'applicazione lineare $\mathbf{x} \mapsto \mathbf{e}_i \cdot \mathbf{x}$. Per la norma, $\big| \lVert \mathbf{x} \rVert - \lVert \mathbf{a} \rVert \big| \le \lVert \mathbf{x} - \mathbf{a} \rVert$, quindi basta prendere $\delta = \varepsilon$.
:::

::: lean prop:top-continuity-rules
:::

Quindi ogni polinomio in $x_1, \dots, x_n$ è continuo su $\mathbb{R}^n$, e ogni quoziente di polinomi è continuo dove il denominatore non è 0. Con le funzioni elementari di N1, come $\exp$ e $\sin$ (@def:exp, @def:sin), composizioni come $f(x, y) = \exp(-x^2 - y^2) \sin(xy)$ sono continue su $\mathbb{R}^2$.

## I limiti lungo le rette non bastano

In una variabile, un punto può essere avvicinato da due lati. Nel piano può essere avvicinato lungo ogni retta passante per esso, e anche lungo curve. Un limite deve valere per tutte queste contemporaneamente.

::: example ex:top-limit-along-lines (Un limite lungo ogni retta, ma nessun limite)
Sia $f(x, y) = \dfrac{x y^2}{x^2 + y^4}$ per $(x, y) \ne (0, 0)$. Sugli assi $f = 0$. Sulla retta $y = mx$ con $m \ne 0$,
$$ f(x, mx) = \frac{m^2 x^3}{x^2 + m^4 x^4} = \frac{m^2 x}{1 + m^4 x^2} \to 0 \quad (x \to 0) . $$
Quindi $f$ tende a 0 lungo ogni retta passante per l'origine. Sulla parabola $x = y^2$, invece, $f(y^2, y) = y^4 / (2y^4) = 1/2$ per ogni $y \ne 0$. I punti $(1/k^2, 1/k)$ tendono a $(0, 0)$ e i loro valori sono $1/2$, mentre i punti $(1/k, 0)$ tendono a $(0, 0)$ con valori 0. Per la @prop:top-sequential-criterion, $f$ non ha limite nell'origine. La @fig:top-limit-along-lines mostra i valori lungo tre rette e lungo la parabola.
:::

::: figure fig:top-limit-along-lines {fig=n2-limit-along-lines width=0.75}
I valori di $f(x, y) = x y^2 / (x^2 + y^4)$ nei punti $(t, mt)$ di tre rette, per $m = 1/2, 1, 2$, come funzioni di $t$. Ogni curva tende a 0 quando $t \to 0$, e ciascuna ha il valore massimo $1/2$. Nei punti $(t^2, t)$ della parabola $x = y^2$, il valore è $1/2$ per ogni $t \ne 0$.
:::

Per dimostrare che un limite esiste, si limita la funzione con qualcosa che tende a 0. Per $g(x, y) = x^2 y / (x^2 + y^2)$ si ha $x^2 \le x^2 + y^2$, quindi $|g(x, y)| \le |y| \le \lVert (x, y) \rVert$. Dunque $\lim_{(x, y) \to (0, 0)} g(x, y) = 0$, con $\delta = \varepsilon$. Le coordinate polari $x = r\cos\theta$, $y = r\sin\theta$ spesso forniscono una tale limitazione: qui $g = r \cos^2\theta \sin\theta$, e $|g| \le r$.

## Insiemi aperti e funzioni continue

Le funzioni continue danno un modo rapido per dimostrare che un insieme è aperto o chiuso.

::: proposition prop:top-preimages (Controimmagini di insiemi aperti e chiusi)
Sia $\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^m$ continua. Se $U \subseteq \mathbb{R}^m$ è aperto, allora $\mathbf{f}^{-1}(U) = \{\mathbf{x} : \mathbf{f}(\mathbf{x}) \in U\}$ è aperto. Se $F \subseteq \mathbb{R}^m$ è chiuso, allora $\mathbf{f}^{-1}(F)$ è chiuso.
:::

::: proof
Sia $\mathbf{a} \in \mathbf{f}^{-1}(U)$. Poiché $U$ è aperto, esiste un $\varepsilon > 0$ con $B(\mathbf{f}(\mathbf{a}), \varepsilon) \subseteq U$. La continuità fornisce un $\delta > 0$ tale che $\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$ implica $\mathbf{f}(\mathbf{x}) \in B(\mathbf{f}(\mathbf{a}), \varepsilon) \subseteq U$. Quindi $B(\mathbf{a}, \delta) \subseteq \mathbf{f}^{-1}(U)$. Per gli insiemi chiusi, il complementare di $\mathbf{f}^{-1}(F)$ è la controimmagine del complementare di $F$, che è aperto.
:::

::: lean prop:top-preimages
:::

Per una funzione continua $g \colon \mathbb{R}^n \to \mathbb{R}$ e un numero $c$, l'insieme $\{g < c\}$ è aperto e gli insiemi $\{g \le c\}$ e $\{g = c\}$ sono chiusi, poiché $(-\infty, c)$ è aperto e $(-\infty, c]$ e $\{c\}$ sono chiusi in $\mathbb{R}$. Con la @prop:top-unions-intersections, l'insieme $\{(x, y) : x^2 + y^2 < 4, \ y > x^2\}$ è aperto, come intersezione di due insiemi di questo tipo. L'insieme $\{g = c\}$ è un [insieme di livello]{.idx} di $g$. Per $n = 2$ è una curva di livello, come in una carta topografica. La @fig:top-level-sets mostra le curve di livello di $x^2 - y^2$. Il Capitolo 5 mostra che il gradiente di $g$ è ortogonale ai suoi insiemi di livello.

::: figure fig:top-level-sets {fig=n2-level-sets width=0.55}
Curve di livello $x^2 - y^2 = c$ per $c = -2, -1, 0, 1, 2$. Per $c \ne 0$ sono iperboli, e per $c = 0$ l'insieme di livello è la coppia di rette $y = \pm x$. Ogni insieme di livello è chiuso, per la @prop:top-preimages.
:::

::: check chk:top-continuity
1. Dove è continua la funzione $f(x, y) = (x + y)/(x - y)$?
2. $\dfrac{x^2 - y^2}{x^2 + y^2}$ ha limite in $(0, 0)$? Confronta lungo i due assi.
:::
